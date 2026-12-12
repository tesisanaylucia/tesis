# Fase 0 — Fundaciones (backend) — renovación de la sesión mientras el panel está en uso (TASK-246)

## Contexto

Al revisar los endpoints para el panel de administración (TASK-232) se vio
que el token de acceso dura una hora y no se renueva: la sesión se cortaba a
la hora aunque se estuviera usando el panel, y quien estaba cargando un
formulario perdía lo cargado. El panel ya cerraba la sesión tras 30 minutos
sin actividad.

## Qué se implementó

- `POST /auth/refresh` (protegido, no público): con un token todavía
  vigente devuelve uno nuevo para la misma cuenta, organización y rol.
- Un dato nuevo en el token, `sessionStartedAt`: el instante del login que
  abrió la sesión. Cada renovación lo copia sin cambiarlo.
- Duración máxima de una sesión, `JWT_SESSION_MAX_SECONDS` (12 h por
  defecto, una jornada), contada desde el login. Pasado ese tiempo la
  renovación responde 401 y hay que volver a ingresar. Ningún token
  renovado vence después de ese límite: su vencimiento se recorta a lo que
  le queda a la sesión.
- Panel web: cada 30 segundos, si hubo actividad en los últimos 30 minutos
  y al token le quedan menos de 10, lo renueva. La renovación no cuenta
  como actividad, así que el cierre por inactividad sigue igual. La
  pantalla de ingreso informa ambos límites.
- Variables documentadas en `.env.example` y `docker-compose.prod.yml`;
  la ruta se agregó a las dos colecciones de Postman y a `CLAUDE.md`.

## Decisiones y su porqué

- **Reemitir el token vigente en lugar de un refresh token guardado.** El
  ticket dejaba la elección abierta. La revocación de tokens ya se resuelve
  con la versión del token de cada cuenta (TASK-87), y esa tarea había
  descartado de forma explícita un esquema de refresh tokens rotativos con
  almacenamiento en el servidor. Como la renovación exige un token válido,
  pasa por el mismo control que cualquier otro pedido: una cuenta dada de
  baja, con la contraseña cambiada o que cerró sesión ya tiene el token
  revocado y no puede renovarlo. No hizo falta una tabla nueva ni otra
  regla de revocación.
- **La inactividad la decide el cliente; el servidor sólo garantiza que un
  token sin uso no se renueva.** Si nadie llama a la renovación, el token
  vence a la hora. El panel ya tenía su cierre a los 30 minutos y se
  mantuvo tal cual.
- **La duración máxima se cuenta desde el login, no desde la última
  renovación.** Por eso el inicio viaja en el token y se copia sin cambios.
  Sin ese límite, una sesión renovada sin pausa no vencería nunca.
- **Organización y rol se toman de la fila actual de la cuenta**, no del
  token anterior. Coinciden salvo que alguien los haya cambiado, y en ese
  caso lo correcto es lo vigente.
- **Se repite el control del login sobre el profesional vinculado.** Su
  baja ya revoca el token; el control cubre el caso de que otra vía lo
  desactive sin pasar por ahí.
- **Compatibilidad con tokens ya emitidos (app móvil).** Un token anterior
  a este cambio no trae `sessionStartedAt`: se toma su fecha de emisión en
  su lugar. El login no cambió, así que los clientes que no usan la
  renovación siguen funcionando igual.
- **`GET /auth/me` no expone el inicio de la sesión**, que es un dato
  interno de la renovación.
- **El cambio de contraseña abre una sesión nueva**, porque exige la
  contraseña actual, igual que un login.

## Alternativas descartadas

- **Refresh token rotativo guardado en la base**: más piezas (tabla,
  rotación, detección de reutilización) para el mismo resultado, y ya
  descartado en TASK-87.
- **Renovar en cada pedido** (ventana deslizante en el servidor): cada
  respuesta debería traer un token nuevo, y el servidor no distingue un
  pedido de una persona de uno automático del panel, como la recarga
  periódica de una pantalla, que mantendría viva una sesión sin uso.

## Archivos tocados

- Backend: `src/auth/auth.controller.ts`, `auth.service.ts`,
  `interfaces/jwt-payload.interface.ts`,
  `interfaces/authenticated-user.interface.ts`,
  `strategies/jwt.strategy.ts`; `.env.example`, `docker-compose.prod.yml`,
  `CLAUDE.md`, colecciones de Postman.
- Panel (repo `front`): `src/admin/api.ts`, `src/admin/App.tsx`,
  `src/pages/auth.astro`.

## Tests

- Unitarios (`auth.service.spec.ts`): la renovación conserva el inicio de
  la sesión, la organización, el rol y la versión del token; recorta el
  vencimiento al final de la sesión; rechaza una sesión que pasó la
  duración máxima, una cuenta dada de baja y un profesional desactivado.
- E2E nuevo (`test/session-renewal.e2e-spec.ts`), con Postgres y JWT
  reales, uno por criterio de aceptación: una sesión en uso sigue viva
  pasada la primera hora; sin token o con uno vencido no se renueva; no se
  renueva pasada la duración máxima ni más allá de ella; no se renueva tras
  un logout, un cambio de contraseña ni una baja; un token sin
  `sessionStartedAt` (como los ya emitidos a la app móvil) se renueva.

## Figuras pendientes

Ninguna.

## Referencia

Componente backend (con cambios en el panel del repo `front`), rama
`feature/TASK-246-session-renewal` en ambos repos.
