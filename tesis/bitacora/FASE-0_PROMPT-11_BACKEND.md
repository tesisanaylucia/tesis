# Fase 0 — Fundaciones (backend) — operaciones que faltaban para el panel administrativo (TASK-232)

## Contexto

TASK-232 construyó el panel web de administración. Al recorrer los endpoints
existentes se encontraron tres operaciones que el panel no podía ofrecer. La
tarea es transversal: las cuentas corresponden a 4.1, las especialidades a
4.2 y las reprogramaciones a 4.4.

## Qué se implementó

- **Cuentas.** `PATCH /users/:id` (email), `PUT /users/:id/password`,
  `DELETE /users/:id` (baja lógica), `POST /users/:id/reactivar` y
  `POST /auth/password` (contraseña propia). Columna nueva `User.deletedAt`.
- **Especialidades.** Alta, listado, edición y baja en `/especialidades`.
- **Reprogramaciones.** `GET /reprogramaciones` y
  `POST /reprogramaciones/:id/aceptar` y `/rechazar`. El fallo del aviso por
  WhatsApp deja de interrumpir la operación.
- **Pacientes.** Filtro `pendingConsent` en `GET /pacientes`.

## Decisiones y su porqué

- **La contraseña olvidada la restablece un administrador.** El sistema no
  envía correo, por lo que no hay un canal para una recuperación autónoma.
- **Nadie restablece la propia sin la actual.** De lo contrario, una sesión
  robada alcanzaría para quedarse con la cuenta.
- **Cambiar la contraseña o dar de baja revoca las sesiones**, con el
  `tokenVersion` que ya existía.
- **La baja es lógica**, porque la auditoría referencia a la cuenta. Nadie
  puede darse de baja a sí mismo, y la transacción es serializable para que
  dos administradores no se den de baja mutuamente.
- **El rol no se edita**: cambiaría los permisos de una cuenta con historial.
- **La propuesta se registra antes de avisar al paciente**, y la respuesta
  informa si el aviso salió, para que la clínica sepa a quién llamar.
- **El personal responde por el mismo camino que el paciente**, incluida la
  verificación de que el turno efectivamente se movió.

## Tests y qué validan

- Unitarias: 1365 en verde.
- Integración nuevas: `users-management.e2e-spec.ts` (cuentas y
  especialidades, incluido el aislamiento entre organizaciones), casos de
  `/reprogramaciones` y del filtro de consentimiento.
- El panel se recorrió en un navegador contra el servidor real.

## Hallazgos derivados

Seis pruebas de integración fallan por usar fechas fijas que ya pasaron
(`appointment-engine-integration` y `patients-import`). Fallan igual sin
estos cambios; quedan fuera del alcance. Los demás puntos detectados se
registraron como TASK-242 a TASK-250.

## Entidades, puertos y adaptadores tocados

`User`, `Specialty`, `RescheduleOffer`. Ningún puerto cambió.

## Figuras pendientes

Ninguna nueva.

## Componente y referencia

- Componente: backend.
- Branch: `feature/TASK-232-admin-dashboard-endpoints`, desde `development`.
