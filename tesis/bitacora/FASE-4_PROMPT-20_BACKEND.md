# Fase 4 — Notificaciones y Scheduler (backend) — pedir la confirmación a todo turno RESERVADO a menos de 25 h, sin importar por qué camino llegó (TASK-252, corrección a P4.2 y a TUR-5)

## Contexto

Hasta esta tarea, la solicitud de confirmación de un turno se pedía en dos
lugares: el trabajo programado horario (P4.2), para los turnos que estaban
entre 23 y 25 horas por delante, y la propia reserva (TUR-5), cuando el turno
ya nacía a menos de 25 horas. Quedaban dos caminos que podían dejar un turno
RESERVADO a menos de 23 horas sin que nadie pidiera la confirmación:

- **La reasignación desde la lista de espera** (`WaitlistReassignmentService`):
  crea el turno nuevo en RESERVADO y no pedía confirmación. Como un turno se
  puede cancelar hasta 4 horas antes, el turno reasignado suele quedar a pocas
  horas, que es justamente el caso típico.
- **La reprogramación de un turno RESERVADO**: la escritura vacía
  `confirmationRequestedAt` (TASK-95), pero si la fecha nueva queda a menos de
  23 horas, el trabajo horario ya no la alcanza nunca.

En los dos casos el turno nunca se confirmaba, de modo que **nunca recibía
código de acceso**: el paciente llegaba y la puerta no abría. La cancelación
automática por falta de respuesta (P4.3) tampoco lo cancelaba, porque sólo
actúa sobre turnos con `confirmationRequestedAt` cargado.

## Qué se implementó

- **El disparo inmediato pasó al servicio de confirmación.** El método
  `requestImmediateConfirmationsIfDue`, que hasta ahora era privado de
  `AppointmentsService` y sólo lo usaba la reserva, se movió a
  `AppointmentConfirmationService`. Recibe los turnos que un camino de
  escritura acaba de dejar en RESERVADO, pide la confirmación en el momento
  para los que ya están a 25 horas o menos y deja los demás al trabajo
  horario. Sigue siendo de mejor esfuerzo: si falla, no convierte en error una
  escritura que ya se confirmó en la base.
- **Un módulo propio para ese servicio** (`AppointmentConfirmationModule`).
  `AppointmentsModule` ya importa `WaitlistModule` (por `REASSIGNMENT_PORT`),
  así que la lista de espera no podía importar `AppointmentsModule` sin crear
  un ciclo. El servicio pasó a un módulo chico que importan los dos y que no
  depende de ninguno de ellos.
- **Tres caminos lo llaman después del commit:**
  - la reserva (`AppointmentsService.book`), igual que antes;
  - la reasignación (`WaitlistReassignmentService.reserveForCandidate`), con el
    turno recién creado, después del aviso al profesional;
  - la escritura de la reprogramación (`applyRescheduleWrite`), sólo si el
    turno sigue RESERVADO, después del aviso de reprogramación al paciente.
- **El trabajo horario pasó a ser la red de seguridad.** En
  `AppointmentConfirmationCron`, el límite inferior de la consulta pasó de
  `now + 23h` a `now` (exclusivo), manteniendo `status: RESERVED`,
  `confirmationRequestedAt: null` y el límite superior de 25 horas.
- Se actualizaron los comentarios de TUR-5, de
  `CONFIRMATION_DETECTION_WINDOW_START_HOURS` y del tope del recordatorio en
  `clinic-settings.constants.ts`, que describían una ventana fija de 23 a 25
  horas.

## Decisiones y por qué

- **El enganche de la reprogramación está en `applyRescheduleWrite` y no en
  `rescheduleCore`**, aunque el ticket nombra este último. `rescheduleCore`
  sólo escribe en el camino inmediato (SYSTEM); cuando la reprogramación
  necesita la aceptación del paciente, la escritura real la hace
  `acceptRescheduleOffer`, que pasa por el mismo `applyRescheduleWrite`.
  Ponerlo ahí cubre los dos caminos con una sola llamada, y además es el punto
  donde efectivamente se vacía `confirmationRequestedAt`.
- **Sólo si el turno sigue RESERVADO.** Un turno CONFIRMADO conserva su estado
  al reprogramarse y en la misma escritura recibe su código nuevo (CER 1,
  TASK-166). Pedirle otra confirmación sería preguntar algo que el paciente ya
  respondió.
- **El pedido sale después del aviso de reprogramación**, para que el paciente
  lea primero la hora nueva y después la pregunta de si asiste.
- **El trabajo horario barre desde `now` y no desde `now + 23h`.** Así,
  cualquier camino, actual o futuro, que deje un turno RESERVADO sin pedido se
  recupera en menos de una hora, y un envío que falló y se deshizo (TUR-10) se
  sigue reintentando hasta la hora del turno, no sólo mientras siga en la
  banda de 23 a 25 horas. El límite es exclusivo (`gt`), así que un turno cuya
  hora ya llegó no recibe la pregunta.
- **`CONFIRMATION_DETECTION_WINDOW_START_HOURS` se conservó.** Ya no filtra la
  consulta, pero sigue marcando el borde cercano de la banda donde cae el
  pedido habitual de un turno reservado con anticipación, y el tope del
  recordatorio (`MAX_REMINDER_HOURS_BEFORE`, TUR-6) se deriva de él para que
  el recordatorio no caiga en la misma hora que la confirmación.
- **Consecuencia que conviene registrar:** con la ventana ampliada, la primera
  corrida del trabajo después del despliegue va a pedir la confirmación de
  todo turno RESERVADO que esté entre ahora y 25 horas y que hasta entonces
  haya quedado sin pedido. Es el comportamiento buscado: son justamente los
  turnos que hoy quedarían sin código.

## Entidades, puertos y adaptadores tocados

- `src/appointments/appointment-confirmation.module.ts` (nuevo).
- `AppointmentConfirmationService`: gana `requestImmediateConfirmationsIfDue`
  (resuelve el usuario SYSTEM del inquilino con `resolveSystemActor`).
- `AppointmentConfirmationCron`: límite inferior de la consulta.
- `AppointmentsService`: `book` delega en el servicio de confirmación;
  `applyRescheduleWrite` gana el enganche; se quitaron el método privado y las
  importaciones que quedaron sin uso.
- `AppointmentsModule` y `WaitlistModule`: importan el módulo nuevo.
- `WaitlistReassignmentService`: inyecta `AppointmentConfirmationService` y lo
  llama al final de `reserveForCandidate`.
- Sin cambios de esquema ni migraciones. Sin puertos nuevos.

## Tests agregados o modificados

- `appointment-confirmation.service.spec.ts`: suite nueva para
  `requestImmediateConfirmationsIfDue` (trasladada desde
  `appointments.service.spec.ts`): pide en el momento a 10 h y a 24 h, deja al
  trabajo horario uno a 3 días (sin resolver siquiera el usuario SYSTEM), de
  una mezcla sólo pide por los que corresponde, no lanza si falla la
  resolución del usuario SYSTEM y una falla no corta a los demás.
- `appointments.service.spec.ts`: la suite TUR-5 se reduce a verificar que
  `book` entrega los turnos creados después de escribirlos.
- `appointments-rescheduling.service.spec.ts`: un turno que sigue RESERVADO se
  entrega después de la escritura y del aviso; uno CONFIRMADO no; una
  reprogramación pendiente de aceptación no pide nada; la aceptación diferida
  también lo entrega.
- `waitlist-reassignment.service.spec.ts`: el turno reasignado se entrega
  después del commit; si la reserva no se concreta (feriado declarado durante
  la oferta), no se pide nada.
- `appointment-confirmation.cron.spec.ts`: el filtro simulado pasa a `gt`;
  toma un turno a 10 h sin pedido; entre uno a un minuto, uno en el pasado y
  uno exactamente ahora, sólo toma el primero; no toma uno a 10 h ya pedido.
- E2E contra Postgres:
  - `appointment-reassignment.e2e-spec.ts`: un turno reasignado a pocas horas
    queda con `confirmationRequestedAt` cargado, el mensaje
    `confirmacion_turno` enviado y el asiento `CONFIRMATION_SENT`; al
    confirmarlo por `PATCH /turnos/:id/confirmar` se genera el código de
    acceso (con un `LOCK_PORT` simulado y configuración TTLock de prueba).
  - `appointments-rescheduling.e2e-spec.ts`: un turno RESERVADO reprogramado a
    unas 10 h recibe el pedido en el momento; uno reprogramado a 3 días no; uno
    CONFIRMADO reprogramado no recibe un segundo pedido.
  - `appointment-confirmation.e2e-spec.ts`: un turno RESERVADO a 10 h con
    `confirmationRequestedAt` nulo es tomado por el trabajo; uno en el pasado
    no.
- Suite unitaria completa: 1476 tests pasando. Suite e2e completa
  (`--runInBand`): 803 de 814 pasando. Los 11 que fallan también fallan sin
  los cambios de esta tarea (verificado sobre `origin/development`): 7 de
  `appointment-engine-integration` (fechas fijas de noviembre de 2026 que ya
  pasaron), 1 de `patients-import`, 1 de `patients-entities` (un DNI del
  inquilino de desarrollo) y los 2 de `appointment-reassignment` descriptos
  a continuación.
- Hallazgo no relacionado: dos pruebas existentes de
  `appointment-reassignment.e2e-spec.ts` (MANUAL que reasigna a mano y
  AUTOMATIC que rechaza la asignación directa) fallan según la hora del día,
  también sin los cambios de esta tarea. El turno de prueba se ubica a "ahora +
  5 h" redondeado a la media hora, y cuando eso cae a las 23:30 queda fuera de
  la grilla (el horario de atención termina a las 23:30).

## Figuras pendientes

- Diagrama de los tres caminos que dejan un turno RESERVADO (reserva,
  reprogramación y reasignación) convergiendo en el pedido inmediato, con el
  trabajo horario como red de seguridad.

## Referencia

- Componente: backend.
- Branch: `feature/TASK-252-confirmation-any-path` en `back` (desde
  `origin/development`).
