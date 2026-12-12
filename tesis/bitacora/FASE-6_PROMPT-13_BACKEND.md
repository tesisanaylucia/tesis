# Fase 6 — Cerradura TTLock (backend) — listado y revocación de códigos e historial de la cerradura (TASK-243)

## Qué se implementó

Tres rutas nuevas, sólo para el rol administrador, en `AccessCodesController`:

- `GET /cerradura/codigos`: los códigos emitidos por la organización, de turno
  y ad-hoc, del más reciente al más antiguo, paginados y filtrables por
  estado (`status`) y por tipo (`kind`: `APPOINTMENT` o `ADHOC`). Cada
  elemento informa vigencia, estado, tipo, el turno (fecha, paciente y
  profesional) o el usuario que pidió el código ad-hoc. Nunca el PIN.
- `POST /cerradura/codigos/:id/revocar`: revoca un código vigente.
- `GET /cerradura/historial`: aperturas remotas, códigos ad-hoc,
  revocaciones y errores de la cerradura, con quién realizó cada acción,
  paginado y filtrable por días `from`/`to`.

En el panel de administración (repo `front`), la pantalla Cerradura muestra
ambas listas, con la acción de revocar (previa confirmación) en cada código
vigente, filtros por estado y por fechas y paginación.

## Decisiones y por qué

**Estado efectivo.** Un código `ACTIVE` cuya ventana ya cerró se presenta
como `EXPIRED` aunque `AccessCodeExpirationCron` (cada 15 minutos) todavía no
lo haya marcado. El filtro por estado usa el mismo criterio, para que el
filtro y la respuesta no se contradigan y para no invitar a revocar algo que
la cerradura ya no acepta.

**El PIN no sale por construcción.** La consulta del listado nombra columna
por columna (`accessCodeListSelect`), sin `pin` ni `ttlockPasscodeId`; ninguno
de los dos puede colarse en la respuesta por un `include` o un spread.

**Revocación manual con el contrato inverso al de la revocación por turno.**
`revokeForAppointment` marca el código como anulado aunque TTLock falle,
porque acompaña una cancelación que no puede trabar. Acá revocar es todo el
pedido y el ticket exige lo contrario ("si el proveedor de la cerradura
falla, el código no figura como revocado"): primero se borra de la
cerradura, y sólo si eso sale bien se actualiza la fila y se escribe
`ACCESS_CODE_REVOKE` en la misma transacción. Si TTLock falla: 503, el código
sigue `ACTIVE` y se registra `ACCESS_CODE_ERROR` en `LockLog` y en la
auditoría, de modo que el error aparece en el historial.

**Errores claros sin efectos.** Un código ya revocado o vencido responde 409
con un mensaje que dice cuál de los dos, sin llamar a la cerradura. La
actualización final se condiciona a `status: ACTIVE`; si otro pedido o el
cron cambiaron el código mientras se hablaba con TTLock, también es 409 y no
se escribe una segunda auditoría.

**El historial sale de `AuditLog`, no de `LockLog`.** `LockLog` no registra
quién hizo cada cosa, que es lo que el ticket pide ver ("quién abrió la
puerta"), y la apertura remota no deja fila en `LockLog` (no tiene código ni
turno al cual colgarse). `AuditLog` ya está acotado por organización y tiene
al actor. Se incluyen `LOCK_REMOTE_UNLOCK`, `ACCESS_CODE_ADHOC_OPENING`,
`ACCESS_CODE_REVOKE` y `ACCESS_CODE_ERROR`; la generación y el vencimiento de
los códigos de turno quedan afuera por ser rutina (ya se ven en el listado).
Del `detail` de un error sólo se expone el mensaje, porque puede traer el
identificador del passcode en TTLock.

**Fechas del filtro en el reloj de la clínica.** `AuditLog.timestamp` es un
instante real, no la hora de pared rotulada como UTC de
`Appointment.scheduledAt`; un día pedido empieza a la medianoche de la
clínica (03:00 UTC).

**Sólo administración.** El ticket habla de "la administración"; el
`@Roles(Role.ADMIN)` del método reemplaza al de la clase, que admite también
al profesional para las aperturas.

## Alternativas descartadas

- Leer el historial de `LockLog` con el `join` por turno/código que describe
  su comentario en el esquema: no tiene actor ni registra la apertura
  remota.
- Reutilizar `revokeForAppointment` para la revocación manual: su contrato
  ("anular igualmente") es justo el que el ticket prohíbe.
- Consultar a TTLock su propio registro de aperturas por teclado: requería
  un método nuevo en `LockPort` y la respuesta del proveedor incluye el PIN
  tecleado. No se hizo; el historial cubre lo que el sistema mismo registra.

## Entidades / puertos / adaptadores tocados

- `AccessCodeService`: `findAll`, `revoke`.
- `LockHistoryService` (nuevo).
- `access-code.presenter.ts`, `access-codes.constants.ts`, dos DTO de
  consulta nuevos, `AccessCodesController`, `AccessCodesModule`.
- Colección de Postman y `CLAUDE.md`.
- Sin cambios de esquema ni migraciones. `LockPort` sin cambios (se usa
  `deleteCode`).
- Front: `src/admin/Lock.tsx`.

## Tests agregados o modificados y qué validan

- `access-code-manual-revoke.spec.ts` (unitario, 9 casos): borra de la
  cerradura y luego revoca y audita sin PIN; código ad-hoc sin turno ni
  paciente; 404; 409 sin tocar nada para revocado, vencido y activo con la
  ventana cerrada; con TTLock caído no actualiza y registra el error; 409 si
  el código dejó de estar activo durante la llamada.
- `access-code-admin.e2e-spec.ts` (7 casos, Postgres real): el listado trae
  códigos de turno y ad-hoc sin PIN ni handle; las tres rutas son sólo
  ADMIN; revocar dos veces da 409 y una sola auditoría; un código vencido no
  se puede revocar y aparece en el filtro de vencidos; con el proveedor
  caído el código queda activo y el error figura en el historial con su
  autor; el historial reúne las cuatro acciones, filtra por fecha y rechaza
  rangos inválidos; otra organización no ve ni puede revocar los códigos.
- Suite unitaria completa: 111 suites, 1373 pruebas en verde. Lint limpio.
- Suite de extremo a extremo completa: 704 de 732 pruebas en verde. Las fallas
  son de disponibilidad, reprogramación y pacientes, ninguna de cerradura:
  las cinco suites afectadas dan las mismas 26 fallas sobre `development`
  sin este cambio (las 2 restantes de la corrida completa fueron fallas de
  limpieza de `availability` que no se repitieron al aislar la suite).

## Figuras pendientes

Figura 61: secuencia de la revocación manual, contrastada con la Figura 57.

## Componente y referencia

Backend (rama `feature/TASK-243-access-codes-list-revoke-history`, desde
`origin/development`) y panel web (rama `feature/TASK-243-lock-codes-and-history`
del repo `front`, desde `main`).
