# Fase 0 — Fundaciones (backend) — parámetros de la clínica desde el panel (TASK-244)

## Contexto

Al revisar los endpoints para el panel de administración (TASK-232) se vio
que, de las reglas de funcionamiento guardadas como configuración por
inquilino, sólo los meses de inactividad tenían una ruta de escritura, y
ninguna una de lectura. Cambiar cualquier otra regla exigía editar la base
de datos.

## Qué se implementó

- `GET /admin/configuracion`: los cuatro parámetros vigentes de la
  organización (horas mínimas para cancelar, horas del recordatorio, edad
  mínima de atención y meses de inactividad). Si una organización nunca fijó
  uno, se informa su valor por defecto.
- `PATCH /admin/configuracion`: edición parcial; sólo cambian los campos
  enviados. Responde el conjunto completo tras el cambio.
- Módulo nuevo `src/clinic-settings/`, sobre el `ConfigTenantService` de
  TASK-19. La ruta anterior `PATCH .../meses-inactividad-pacientes` se
  mantiene.
- Panel web: la sección "Pacientes inactivos" de Configuración se reemplaza
  por "Reglas de la clínica", que muestra los valores actuales y permite
  editarlos.

## Decisiones y su porqué

- **Una sola lista de parámetros** (`CLINIC_SETTINGS`) recorrida por la
  lectura y por la escritura, con el campo JSON, la clave de
  `OrganizationConfig` y el valor por defecto de cada uno. Así un parámetro
  no puede quedar legible pero no editable, ni escribirse bajo una clave que
  nadie lee.
- **La lectura informa el valor que el sistema aplica, no la fila cruda.**
  Pasa por el mismo control de entero positivo que usan todos los lectores,
  y los meses de inactividad se recortan al año máximo, igual que en
  `PatientInactivityService`. Una fila mal formada se informa con el valor
  por defecto, que es el que efectivamente rige.
- **Límites de cada parámetro**, registrados con su justificación en
  `clinic-settings.constants.ts`:
  - Cancelación: 1 a 168 horas. Más de una semana deja de ser "cancelar con
    aviso" y pasa a ser "no poder cancelar".
  - Recordatorio: 1 a 21 horas. El tope se deriva de las constantes de los
    dos crons, para que la banda de detección del recordatorio (±1 h)
    termine antes de la ventana fija de 23 a 25 h del pedido de
    confirmación. Un valor mayor reproduciría TUR-6: el recordatorio en la
    misma hora que la confirmación. Para derivarlo, el semiancho de la banda
    pasó del cron a `appointments.constants.ts`.
  - Edad mínima: 16 a 21 años. 16 es la edad desde la cual el Código Civil y
    Comercial (art. 26) considera adulta a la persona para decisiones sobre
    su propio cuidado, y 21 es la mayoría de edad más alta vigente.
  - Inactividad: 1 a 12 meses, el "1 año máximo" del documento de
    requisitos, ya aplicado desde TASK-83.
  - Ningún mínimo es 0, porque los lectores descartan un valor no positivo y
    usan el valor por defecto. Aceptarlo guardaría un valor que el sistema
    ignora sin avisar.
- **Mensaje claro ante un valor fuera de rango.** Las tres validaciones de
  cada campo (entero, mínimo y máximo) comparten un mensaje con el campo, la
  unidad y el rango, por ejemplo "minimumAgeYears must be a whole number of
  years between 16 and 21". El panel lo muestra tal cual, precedido de su
  resumen en español.
- **Un cuerpo vacío es un 400**, rechazado en el servicio: "al menos un
  campo" es una regla sobre el objeto entero, que ningún decorador por
  propiedad expresa.
- **Una transacción y una única entrada de auditoría por pedido.** Todas
  las escrituras y la entrada se confirman juntas: un pedido que cambia dos
  parámetros cambia los dos, con registro de quién lo hizo, o ninguno. La
  entrada se asocia a la `Organization` y registra
  `{ fields: changedFields(dto) }`, con los nombres de los campos y nunca
  los valores, como el resto de las modificaciones del sistema.
- **El cambio se aplica sin reiniciar**, porque cada lector consulta
  `OrganizationConfig` en cada uso y no hay caché que invalidar. No hizo
  falta código nuevo para esto; un test lo verifica.
- **El panel envía sólo lo que cambió**, para que la auditoría no registre
  como modificados campos que el administrador no tocó. Los rangos se
  repiten en el formulario para que el navegador marque el error antes de
  enviar, pero quien decide sigue siendo el back.

## Alternativas descartadas

- **Una entrada de auditoría por clave escrita**, sobre cada fila de
  `OrganizationConfig`, como hacía la ruta de los meses de inactividad. Se
  prefirió una por pedido con la lista de campos, que es lo que pide el
  ticket y la forma que tienen las demás modificaciones del sistema.
- **Permitir cualquier entero positivo en el recordatorio.** Se descartó
  por el choque con la ventana de confirmación descripto arriba.

## Entidades, puertos y adaptadores tocados

`OrganizationConfig` (lectura y escritura) y `AuditLog`. Sin migraciones ni
cambios en los puertos. `AppointmentReminderCron` sólo cambió de dónde toma
el semiancho de su banda.

## Tests y qué validan

- Unitarias nuevas en `clinic-settings.service.spec.ts` (9): valores por
  defecto, valores guardados, filas mal formadas, recorte de la
  inactividad, escritura sólo de lo enviado dentro de la transacción, una
  única entrada de auditoría sin valores, rechazo del cuerpo vacío sin
  escribir, y propagación de una falla de auditoría.
- Integración nueva `test/clinic-settings.e2e-spec.ts` (20): 401 sin token,
  403 para un profesional en lectura y escritura, valores por defecto,
  edición parcial, los extremos de cada rango, 400 con el mensaje del rango
  para cada campo (incluidos decimales, texto y `null`), que un campo
  inválido entre varios no escriba nada, cuerpo vacío y campo desconocido,
  la entrada de auditoría tal como queda guardada, que la aplicación en
  ejecución lee el nuevo valor sin reiniciar, y el aislamiento entre
  organizaciones.
- Ejecución: 1374 unitarias (111 suites) en verde, lint y `tsc` sin
  errores. Suite completa de integración: 52 de 57 archivos en verde; de
  los otros cinco, dos pasan al correrlos solos, dos tienen fechas fijas ya
  vencidas (conocido desde TASK-232) y uno choca con un DNI del tenant de
  desarrollo local. Ninguno toca este cambio. El panel pasa `astro check` y `astro build` sin errores; no se
  recorrió en un navegador.

## Figuras pendientes

Ninguna nueva.

## Componente y referencia

- Componente: backend (con su sección en el panel web).
- Branch: `feature/TASK-244-clinic-settings`, desde `development` (back) y
  `main` (front).
