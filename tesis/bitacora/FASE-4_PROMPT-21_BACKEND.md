# Fase 4 — Notificaciones y Scheduler (backend) — corregir las 24 h de recordatorio que sembró una migración vieja (TASK-253, corrección a TUR-6 y a TASK-244)

## Contexto

La migración `20260812171000_seed_appointment_reminder_hours_before` cargó
`appointment_reminder_hours_before = 24` en todas las organizaciones que
existían en ese momento. Su comentario lo justificaba porque 24 horas era la
misma ventana que ya usaba el pedido de confirmación (P4.2).

Más tarde, TUR-6 (TASK-158) mostró que justamente eso era el problema: con el
recordatorio a 24 horas y una banda de detección de una hora hacia cada lado,
el recordatorio cae en la misma franja de 23 a 25 horas que el pedido de
confirmación. El paciente recibe los dos mensajes casi juntos, y el
recordatorio, que sólo se envía a turnos CONFIRMADOS, apenas alcanza a alguno.
TUR-6 bajó el valor por defecto a 2 horas y TASK-244 limitó la configuración
por el panel a un rango de 1 a 21 horas (`MAX_REMINDER_HOURS_BEFORE`).

Pero ninguna de las dos tocó la fila ya cargada. En las organizaciones que
existían antes de agosto, el recordatorio seguía saliendo cerca de 24 horas
antes, y el job de recordatorio aceptaba ese valor porque sólo comprobaba que
fuera un entero positivo.

## Qué se implementó

1. **Migración de datos nueva**
   (`20261216190000_fix_appointment_reminder_hours_seed`): cambia a `2` la
   fila `appointment_reminder_hours_before` de toda organización que tenga
   exactamente `24`. Una organización con otro valor lo conserva.
2. **El tope pasó a `appointments.constants.ts`.** `MAX_REMINDER_HOURS_BEFORE`
   vivía en `clinic-settings.constants.ts`; ahora vive junto a las demás
   constantes del recordatorio, y `clinic-settings.constants.ts` la vuelve a
   exportar para el DTO y las pruebas del endpoint (el mismo patrón que ya
   usaba con `MAX_PATIENT_INACTIVITY_MONTHS`).
3. **El job de recordatorio aplica el tope.**
   `AppointmentReminderCron.reminderWindowHours` descarta un valor mayor que
   `MAX_REMINDER_HOURS_BEFORE` y usa el valor por defecto, igual que ya hacía
   con un valor que no fuera un entero positivo.
4. **Las constantes de la ventana de confirmación**
   (`CONFIRMATION_DETECTION_WINDOW_START/END_HOURS`) se movieron de
   `appointment-confirmation.service.ts` a `appointments.constants.ts`, porque
   el tope se deriva de ellas.

## Decisiones y por qué

- **Actualizar sólo el valor exacto 24 no pisa una decisión de la clínica.**
  El endpoint `PATCH /admin/configuracion` rechaza cualquier valor mayor que
  21, así que una fila con 24 no puede haberla guardado la clínica: sólo puede
  venir de la migración vieja. Queda dicho en el comentario de la migración
  nueva.
- **No se editó la migración vieja.** Ya está aplicada en las bases existentes,
  y cambiar su texto alteraría el checksum que Prisma guarda de ella. La
  explicación de por qué 24 era un error quedó en la migración nueva, que el
  ticket admite como alternativa.
- **La corrección se hizo en dos lugares a propósito.** La migración arregla
  las filas que ya existen. El tope en el job evita que el problema vuelva si
  alguien carga un valor así a mano en la base: hasta ahora, el endpoint y el
  job no compartían la misma regla, y el job confiaba en cualquier entero
  positivo.
- **Por qué mover las constantes de confirmación.** Para derivar el tope en
  `appointments.constants.ts` hacía falta el borde de la ventana de
  confirmación. Importarlo desde el servicio habría hecho que un archivo de
  constantes dependiera de un servicio de Nest, así que las dos constantes se
  movieron al archivo de constantes y el servicio y su job las importan desde
  ahí.

## Entidades, puertos y adaptadores tocados

- `prisma/migrations/20261216190000_fix_appointment_reminder_hours_seed/`
  (nueva, sólo datos, sin cambios de esquema).
- `src/appointments/appointments.constants.ts`: gana
  `CONFIRMATION_DETECTION_WINDOW_START/END_HOURS` y `MAX_REMINDER_HOURS_BEFORE`.
- `src/appointments/appointment-reminder.cron.ts`: `reminderWindowHours`
  aplica el tope.
- `src/appointments/appointment-confirmation.service.ts` y
  `appointment-confirmation.cron.ts`: importan la ventana desde las constantes.
- `src/clinic-settings/clinic-settings.constants.ts`: vuelve a exportar el
  tope en lugar de calcularlo.
- Sin puertos ni adaptadores nuevos.

## Tests agregados o modificados

- `appointment-reminder.cron.spec.ts`:
  - nuevo: con un 24 configurado, el job usa la ventana por defecto: envía el
    recordatorio al turno a 2 horas y no al turno a 24 horas;
  - nuevo: el propio `MAX_REMINDER_HOURS_BEFORE` (21) se acepta como valor;
  - la prueba de "usa la ventana configurada" pasó de 48 a 6 horas, y la de
    `{relativeDay}` = "mañana" pasó de 26 a 20 horas (de las 09:00 a las 05:00
    del día siguiente), porque los valores anteriores ahora superan el tope;
  - se quitó la prueba de la fecha literal a 50 horas: ese caso ya no se
    alcanza desde el job, y `formatRelativeDay` lo sigue cubriendo en su
    propia prueba.
- Verificación de la migración contra Postgres local, dentro de una
  transacción revertida: con dos organizaciones de prueba, la que tenía `24`
  quedó en `2` y la que tenía `6` siguió en `6`. Después se aplicó con
  `prisma migrate deploy`.
- Suite unitaria completa: 116 suites, 1477 tests pasando. E2E relacionados
  (`clinic-settings`, `appointment-confirmation`): 31 de 31 pasando.

## Figuras pendientes

- Ninguna nueva.

## Referencia

- Componente: backend.
- Branch: `feature/TASK-253-reminder-hours-seed-fix` en `back` (desde
  `origin/development`).
