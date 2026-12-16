# Fase 6 — Cerradura TTLock (backend) — baja pendiente con reintento para códigos que no se pudieron borrar de TTLock (TASK-251)

## Qué se implementó

- Estado nuevo `REVOKE_PENDING` en `AccessCodeStatus` (glosario
  "BAJA_PENDIENTE" en `schema.prisma`), con la migración
  `20261216180000_access_code_revoke_pending` (`ALTER TYPE ... ADD VALUE`).
- `AccessCodeService.revokeForAppointment`: si `LockPort.deleteCode` falla, o
  si no hay cerradura configurada, el código pasa a `REVOKE_PENDING` y no a
  `REVOKED`. Se mantienen el asiento `ACCESS_CODE_REVOKE`, el
  `ACCESS_CODE_ERROR` en `LockLog` y en `AuditLog` y el aviso `LOCK_ERROR` al
  profesional, cuyo texto ahora aclara que el borrado se reintentará solo. Si
  el borrado sale bien, nada cambia (`REVOKED`).
- `AccessCodeExpirationCron` suma un segundo barrido,
  `retryPendingRevocations`, en la misma corrida de cada 15 minutos y por
  organización. Para cada código `REVOKE_PENDING`:
  - si ya pasó `validUntil`, deja de reintentar y lo marca `REVOKED` con el
    asiento `ACCESS_CODE_REVOKE_LAPSED`, cuyo detalle explica que venció en
    la cerradura;
  - si `deleteCode` sale bien, lo marca `REVOKED`, con `CODE_REVOKED` en
    `LockLog` y `ACCESS_CODE_REVOKE_COMPLETED` en `AuditLog`;
  - si falla, sólo agrega un `ACCESS_CODE_ERROR` en `LockLog` con el
    `attemptNumber` siguiente y lo deja para la próxima corrida.
- `hasActivePinCollision` cuenta también los `REVOKE_PENDING` con ventana
  superpuesta.
- `POST /cerradura/codigos/:id/revocar` acepta códigos `REVOKE_PENDING`.
- `GET /cerradura/codigos` devuelve y filtra el estado nuevo, y
  `GET /cerradura/historial` incluye las dos acciones nuevas.
- Se corrigieron los comentarios que presentaban el cron como "red de
  seguridad" de una baja fallida (`access-code-expiration.cron.ts`,
  `deleteCodeBestEffort`, `obtainVerifiedUniqueAccessCode`, el mensaje de
  advertencia de `deleteCodeBestEffort`) y la descripción del contrato en
  `CLAUDE.md`.
- Panel de administración (repo `front`, `src/admin/Lock.tsx`): el estado se
  muestra como «Baja pendiente», tiene su propio filtro, admite la acción
  Revocar (el diálogo aclara que se reintenta el borrado) y el historial
  nombra las dos acciones nuevas.

## Decisiones y por qué

**Por qué hacía falta.** P6.3 (TASK-57) describía el barrido de vencimiento
como la red de seguridad de una revocación fallida, pero la revocación
marcaba `REVOKED` aunque TTLock fallara y el barrido sólo recorre `ACTIVE`:
nadie volvía a intentar el borrado y el PIN seguía abriendo hasta el final
de su ventana (desde 15 minutos antes del turno hasta 60 minutos después de
su fin). Si el turno se reasignaba, dos pacientes tenían códigos válidos para
el mismo horario.

**Segundo barrido dentro del cron existente y no un cron nuevo**, como
recomendaba el ticket. Los dos barridos atrapan cada uno su propio error,
para que una falla de lectura en uno no saltee el otro en esa organización.

**Acciones de auditoría propias para el cierre de la baja.** El ticket pide
que el reintento exitoso quede en `AuditLog` y se vea en el historial, y que
el vencimiento deje una auditoría que lo explique. Se usaron
`ACCESS_CODE_REVOKE_COMPLETED` y `ACCESS_CODE_REVOKE_LAPSED`, con el usuario
`SYSTEM`, en lugar de un segundo `ACCESS_CODE_REVOKE`, para que el historial
distinga la baja que pidió una persona de la que terminó el sistema. Cada
una se escribe en la misma transacción que el cambio de estado.

**Un reintento fallido no vuelve a escribir en `AuditLog` ni a avisar.** El
ticket pide registrar el intento en `LockLog`; repetir el asiento de error y
el aviso al profesional cada 15 minutos sólo taparía el historial, y ambos
ya quedaron registrados en la baja original. El número de intento sigue la
cuenta de los `ACCESS_CODE_ERROR` que el código ya tiene en `LockLog` (el
primero lo escribe la baja original con `attemptNumber` 1). El detalle nunca
incluye el identificador del passcode en TTLock.

**Todas las transiciones van condicionadas a `status: REVOKE_PENDING`**, como
el resto de los crons: si la administración revoca a mano mientras se habla
con TTLock, el cron no escribe nada. Del mismo modo, la revocación manual
pasó a condicionar su actualización al estado leído al principio (antes,
siempre `ACTIVE`).

**Estado efectivo.** Igual que un `ACTIVE` con la ventana cerrada se lista
como `EXPIRED`, un `REVOKE_PENDING` con la ventana cerrada se lista como
`REVOKED` (lo que el cron va a hacer en su próxima corrida, porque TTLock ya
lo deshabilitó), y el filtro aplica el mismo criterio. En consecuencia, la
revocación manual de un pendiente ya vencido responde 409 «ya revocado».

## Alternativas descartadas

- Un cron nuevo dedicado a las bajas pendientes: el ticket recomendaba
  integrarlo al existente, que ya recorre las organizaciones con el usuario
  `SYSTEM` cada 15 minutos.
- Reutilizar `ACCESS_CODE_REVOKE` para el cierre de la baja: dejaba dos
  revocaciones indistinguibles del mismo código en el historial.

## Fuera de alcance (según el ticket)

Los passcodes descartados durante la generación (colisión de PIN o
verificación fallida) no tienen fila en la base. Nadie recibió esos PIN y
TTLock los vence solo; sólo se corrigió el comentario.

## Entidades / puertos / adaptadores tocados

- `prisma/schema.prisma` (`AccessCodeStatus`) y una migración nueva.
- `AccessCodeService` (`revokeForAppointment`, `deleteFromLockBestEffort`,
  `recordFailure`, `hasActivePinCollision`, `revoke`, `effectiveStatusFilter`).
- `AccessCodeExpirationCron`, `access-code.presenter.ts`
  (`effectiveAccessCodeStatus`), `access-codes.constants.ts`.
- Colección de Postman (descripciones de las tres rutas de cerradura) y
  `CLAUDE.md`.
- `LockPort` sin cambios.
- Front: `src/admin/Lock.tsx`.

## Tests agregados o modificados y qué validan

- `access-code.service.spec.ts`: las dos pruebas que verificaban el «anulado
  igualmente» ahora verifican `REVOKE_PENDING` (con falla de TTLock y sin
  cerradura configurada), que no se registra `CODE_REVOKED` y que el aviso
  dice que se reintentará; una prueba nueva verifica que la consulta de
  colisión incluye `ACTIVE` y `REVOKE_PENDING`.
- `access-code-expiration.cron.spec.ts`: siete casos nuevos del segundo
  barrido (reintento exitoso con `LockLog` y `AuditLog`; reintento fallido
  con `attemptNumber` 2 y sin auditoría; el detalle no contiene el handle;
  abandono al pasar `validUntil` con `ACCESS_CODE_REVOKE_LAPSED`; un
  pendiente vencido no se marca `EXPIRED`; sin auditoría si se revocó a mano
  en el medio; el segundo barrido corre aunque falle la lectura del primero).
- `access-code-manual-revoke.spec.ts`: tres casos nuevos (revoca un
  `REVOKE_PENDING` condicionando al mismo estado; sigue pendiente si TTLock
  vuelve a fallar; 409 si su ventana ya cerró).
- `access-code-invalidation-expiration.e2e-spec.ts` (Postgres real): la
  cancelación con TTLock fallando deja `REVOKE_PENDING` con
  `ACCESS_CODE_ERROR` en `LockLog` y `AuditLog`, el asiento de la baja y
  `LOCK_ERROR`; la corrida siguiente del cron lo deja `REVOKED` con
  `CODE_REVOKED` y la acción nueva visible en `GET /cerradura/historial`; los
  reintentos fallidos quedan numerados 1 y 2 y, pasada la ventana, el código
  queda `REVOKED` con la auditoría de vencimiento; un código nuevo para el
  mismo horario no repite el PIN del pendiente; el listado filtra
  `REVOKE_PENDING` y la revocación manual funciona sobre él. El mock de la
  cerradura pasó a devolver un PIN distinto por código: con el PIN fijo de
  antes, el código pendiente que deja una prueba bloqueaba (correctamente)
  la generación en las siguientes, cuyas ventanas se superponen.
- Suite unitaria completa: 116 suites, 1464 pruebas en verde. Lint limpio en
  los archivos tocados.
- Suite de extremo a extremo completa: 799 de 808 pruebas en verde. Las 9
  fallas están en `appointment-engine-integration`, `patients-entities` y
  `patients-import`, las mismas suites que ya fallaban en `development` sin
  este cambio (fechas fijas vencidas y datos del tenant local); ninguna es de
  cerradura.
- Front: `astro build` sin errores.

## Figuras pendientes

Figura 65: diagrama de estados de `CODIGO_ACCESO` con la baja pendiente.

## Componente y referencia

Backend (rama `feature/TASK-251-revoke-pending-retry`, desde
`origin/development`, commit `ef9a34f`) y panel web (rama
`feature/TASK-251-revoke-pending-retry` del repo `front`, desde `main`,
commit `387e98c`).
