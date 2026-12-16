# Fase 4 — Notificaciones y Scheduler — avisos de WhatsApp que no se pudieron entregar (TASK-250)

## Contexto

La propuesta de pantallas del panel de administración (TASK-232) incluía un
listado de avisos que no le llegaron al paciente. Hasta esta tarea, un envío
fallido por WhatsApp sólo quedaba en los registros del servidor: la
administración no se enteraba de que un paciente no recibió, por ejemplo, el
pedido de confirmación o su código de acceso, y no podía llamarlo. El ticket
pidió un listado con paciente, teléfono, tipo de aviso, fecha y motivo en
palabras simples; marcar un aviso como resuelto dejando registrado quién lo
hizo; la cantidad de pendientes en la pantalla Inicio; sólo avisos de la
propia organización, y que el listado nunca muestre códigos de acceso ni el
contenido de las conversaciones. El chat manual con el paciente desde el
panel quedó fuera de alcance.

## Qué se implementó

Backend (repo `back`):

- Modelo nuevo `WhatsappNotification` (AVISO_WHATSAPP) con su migración: una
  fila por cada mensaje que el sistema le inicia a un paciente (confirmación,
  recordatorio, cancelación, reprogramación, oferta de lista de espera,
  códigos de acceso), con estado `SENT` o `FAILED`, el id que WhatsApp le
  asignó al mensaje, el motivo clasificado, el código de error original,
  fechas de envío, falla y resolución, y quién lo resolvió.
- `NotificationDeliveryService.send`, el único lugar por donde salen esos
  mensajes desde TASK-219, registra cada intento: el que salió, con su id, y
  el que falló por los dos caminos (plantilla y texto libre), con su motivo.
  Ahora recibe el paciente además del teléfono; se ajustaron los cinco
  servicios que lo llaman.
- `MessagingPort` devuelve el id del mensaje que asignó el proveedor, y
  `MessagingDeliveryError` lleva el código de error de WhatsApp y el status
  HTTP. El adaptador de WhatsApp Cloud lee ambos de la respuesta y envuelve
  también la falla de conexión (sin respuesta) en el mismo error.
- `whatsapp-failure-reason.ts`: función pura que traduce el código de error
  de WhatsApp (y, si no alcanza, el status HTTP) a siete categorías: número
  sin WhatsApp, fuera de la ventana de 24 horas, problema de plantilla,
  límite de envíos, problema de la cuenta de la clínica, WhatsApp no
  disponible y desconocido.
- El webhook (`POST /webhook`) lee ahora los estados `failed` que envía Meta
  para un mensaje que había aceptado, resuelve la organización por el número
  de la clínica que lo recibió y marca el aviso correspondiente como fallido.
- `GET /admin/avisos-no-entregados?state=PENDING|RESOLVED` (paginado) y
  `POST /admin/avisos-no-entregados/:id/resolver`, sólo ADMIN. La resolución
  escribe un asiento `RESOLVE_UNDELIVERED_NOTIFICATION` en la auditoría, en
  la misma transacción.
- Entradas en la colección de Postman.

Panel web (repo `front`):

- Solapa nueva **Avisos no entregados** (`src/admin/Undelivered.tsx`), sólo
  ADMIN, con pendientes y resueltos: fecha, paciente (enlace a su ficha),
  teléfono (enlace para llamar), tipo de aviso y motivo en una frase, y el
  botón "Marcar resuelto" con confirmación. En resueltos se ve cuándo y
  quién lo resolvió.
- Indicador "Avisos de WhatsApp sin entregar" en Inicio, con enlace a la
  solapa (sólo ADMIN).
- El paginador de la pantalla Cerradura pasó a `ui.tsx` para reutilizarlo.

## Decisiones y su porqué

- **Se registran también los envíos exitosos.** WhatsApp rechaza muchos
  mensajes *después* de aceptarlos (el caso típico es un número sin
  WhatsApp): la respuesta al envío es correcta y la falla llega más tarde
  por el webhook, con el id del mensaje como único dato. Sin una fila
  guardada al enviar no hay forma de saber de qué paciente ni de qué aviso
  se trataba. Registrar sólo los rechazos inmediatos habría dejado afuera
  justamente el caso más común.
- **Nunca se guarda el texto ni los parámetros del aviso.** El código de
  acceso viaja en los parámetros; guardando sólo la clave del aviso, el
  listado no puede mostrarlo aunque quisiera. Hay un test que lo verifica
  sobre el registro y otro, de punta a punta, sobre la respuesta del
  listado.
- **No se copia el teléfono.** El panel muestra el número actual del
  paciente, que es al que hay que llamar, y una supresión de datos (Ley
  25.326) anonimiza al paciente sin dejar una copia de su número en esta
  tabla.
- **El registro nunca cambia el resultado del envío.** Si escribir la fila
  falla, el aviso igual salió (o igual falló) y quien llama se entera de eso
  y no de un problema del registro. Importa porque el servicio de
  confirmación revierte su marca ante un error: revertirla por un registro
  fallido haría que el paciente reciba el mismo pedido dos veces.
- **Patrón multi-tenant 3.** La fila tiene dos padres de la organización:
  el paciente y el usuario que la resolvió. `organizationId` queda porque es
  la columna que obliga a los dos a pertenecer a la misma organización, con
  claves foráneas compuestas; además, la extensión de Prisma filtra solo
  cada consulta por organización.
- **Motivo como categoría, código guardado aparte.** La administración no
  puede actuar sobre "131026", pero sí sobre "el número no tiene WhatsApp";
  el código original queda en la fila para quien tenga que investigar. Las
  frases viven en el panel y el contrato JSON queda en inglés, como el resto
  de la API.
- **Resolver es idempotente frente a dos administradores.** La actualización
  está condicionada a que el aviso siga sin resolver; el segundo recibe 409
  y queda registrado el primero.
- **La cantidad en Inicio es el `total` del mismo listado** (con `limit=1`),
  en vez de un endpoint de conteo aparte.

## Alternativas descartadas

- Registrar sólo los rechazos inmediatos de la API: no cubre los rechazos
  que WhatsApp informa después por el webhook.
- Leer el estado de un mensaje del webhook sin guardar nada al enviar,
  buscando al paciente por el número: no permite saber qué aviso falló, y un
  número puede repetirse entre organizaciones.

## Limitaciones

- Un paciente sin teléfono cargado no recibe aviso y tampoco aparece en el
  listado: no es un rechazo de WhatsApp. Cada flujo lo sigue registrando en
  los logs como antes.
- La tabla guarda también los avisos que salieron bien; no hay todavía una
  política de depuración para ellos.
- Las respuestas del chatbot (mensajes que contestan al paciente) no se
  registran: no son avisos que el sistema inicie.

## Entidades y componentes tocados

- Backend: `WhatsappNotification` (modelo, enums `WhatsappNotificationStatus`
  y `WhatsappFailureReason`, migración `20261212224250_whatsapp_notifications`),
  `MessagingPort`, `MessagingDeliveryError`, `WhatsAppCloudAdapter`,
  `NotificationDeliveryService`, `WhatsappNotificationsService`,
  `UndeliveredNotificationsController`, `WhatsappWebhookController`,
  `extractFailedStatuses`, y los cinco llamadores de `send`
  (`AccessCodeService`, `AppointmentConfirmationService`,
  `AppointmentReminderCron`, `AppointmentsService`,
  `WaitlistReassignmentService`).
- Panel: `Undelivered.tsx` (nueva), `App.tsx`, `Home.tsx`, `Lock.tsx`,
  `ui.tsx`, `types.ts`, `admin.css`.

## Tests y verificación

- Unitarios nuevos: clasificación de motivos
  (`whatsapp-failure-reason.spec.ts`); registro de cada intento en
  `notification-delivery.service.spec.ts` (envío por plantilla y por texto
  con su id, falla clasificada que igual se propaga, nunca se guarda el
  PIN, un registro fallido no convierte un envío en error);
  `whatsapp-cloud.adapter.spec.ts` (id del mensaje, código y status del
  rechazo, falla de conexión); `extractFailedStatuses`; y el webhook
  (registra un estado `failed` sin responder al paciente, ignora
  `delivered`/`read`, responde 200 sin el número en los logs si el registro
  falla). Suite unitaria completa: 1441 tests pasando.
- E2E nuevo `test/undelivered-notifications.e2e-spec.ts`, contra Postgres:
  un rechazo inmediato aparece en el listado con motivo y paciente y sin el
  PIN; un envío aceptado no aparece hasta que el webhook (con firma real)
  lo informa fallido, y un estado repetido no lo duplica; resolver lo saca
  de pendientes, guarda quién y cuándo, escribe el asiento de auditoría y un
  segundo intento da 409; otra organización no lo ve ni puede resolverlo
  (404); PROFESIONAL recibe 403 y sin sesión 401; parámetros inválidos dan
  400.
- Se corrieron además las diez suites e2e que envían mensajes de WhatsApp
  (156 tests, todos pasando), el lint del back, y `astro check`, `tsc` y el
  build del panel.
- No se probó la pantalla en el navegador contra el backend con estos
  cambios.

## Figuras pendientes

- Diagrama de secuencia de los dos caminos por los que un aviso queda como
  no entregado (rechazo inmediato frente a estado `failed` del webhook).
- Captura de la solapa Avisos no entregados del panel.

## Componente y referencia

- Componentes: backend y panel web.
- Branches: `feature/TASK-250-failed-whatsapp-deliveries` en `back` (desde
  `development`) y en `front` (desde `main`).
