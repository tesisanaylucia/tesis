# Fase 6 — Cerradura TTLock (backend) — organización del código ad-hoc a partir de quien lo pidió (TASK-241)

## Qué se implementó

Se le dio un padre al código de acceso ad-hoc. Hasta esta tarea, un código
por turno tenía su organización verificada por la base de datos a través de
la clave foránea compuesta hacia `Appointment`, pero uno ad-hoc no
referenciaba a ningún otro registro: su `organizationId` provenía de la
sesión de quien lo solicitaba y ninguna restricción la respaldaba.

`AccessCode` incorpora la columna `requestedByUserId`, con una clave foránea
compuesta `(organizationId, requestedByUserId)` hacia `User`.
`AccessCodeService.generateAdhoc` la completa con el usuario autenticado que
hace el pedido. La organización del código es, por construcción, la de ese
usuario.

## Decisiones y por qué

**El padre es `User` y no `Professional`.** La apertura ad-hoc la puede
pedir tanto un profesional como un administrador, y una cuenta de
administrador no tiene ningún profesional asociado. Con una referencia a
`Professional`, los códigos pedidos por un administrador habrían seguido sin
padre. Para un profesional, la organización de su usuario ya está obligada a
coincidir con la suya por otra clave foránea compuesta.

**Se conservó la columna `organizationId`.** Aunque ahora siempre se puede
deducir del padre, es la que permite que la extensión de Prisma acote
automáticamente las consultas de una tabla que gobierna el acceso físico al
edificio.

**Exactamente un padre.** Una restricción `CHECK`
(`AccessCode_exactly_one_parent`) exige que cada código tenga turno o
solicitante, y nunca ambos ni ninguno.

**El borrado del usuario se restringe.** Un `SET NULL` sobre una clave
foránea compuesta intentaría anular también la organización, que es
obligatoria; además, la baja de una cuenta es lógica.

## Entidades / puertos / adaptadores tocados

- `AccessCode` y `User` en `prisma/schema.prisma`.
- Migración `20261211180000_access_code_adhoc_requester`,
  que completa los códigos ad-hoc existentes a partir de su asiento de
  auditoría `ACCESS_CODE_ADHOC_OPENING`.
- `AccessCodeService.generateAdhoc`.
- `CLAUDE.md`: descripción del caso híbrido de `AccessCode`.

La respuesta de `POST /cerradura/abrir-adhoc` no cambió.

## Tests agregados o modificados y qué validan

- `access-code.service.spec.ts`: el código ad-hoc se persiste con su
  solicitante.
- `access-code-delivery-and-adhoc-opening.e2e-spec.ts`: el solicitante queda
  registrado tanto para un administrador como para un profesional, y la base
  rechaza un código de otra organización, uno sin ningún padre y uno con
  ambos.
- Suite unitaria: 1365 pruebas en verde. Suites de extremo a extremo de
  cerradura: 30 pruebas en verde. El retrocompletado se comprobó contra
  Postgres en una transacción revertida.
- En la suite de extremo a extremo completa fallan pruebas de otros módulos
  (disponibilidad, motor de turnos, pacientes). 26 de ellas fallan de manera
  idéntica sobre `development` sin este cambio.

## Figuras pendientes

Ninguna nueva. Se actualizó la descripción de la Figura 47.

## Componente y referencia

Backend. Rama `feature/TASK-241-adhoc-code-requester`, creada desde
`origin/development`.
