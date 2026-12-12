# Fase 2 — Pacientes (panel web) — ficha del paciente (TASK-247)

## Contexto

La propuesta de pantallas del panel de administración (TASK-232) incluía
una ficha por paciente. Hasta ahora el panel sólo permitía editar los datos
de un paciente desde un diálogo abierto en el listado; los turnos, los
profesionales que lo atienden y su historial de auditoría no se veían en
ningún lugar del panel.

## Qué se implementó

- Pantalla nueva **Ficha del paciente** (`src/admin/PatientRecord.tsx`), con
  dirección propia `/admin#pacientes/<id>`:
  - Datos personales: DNI, CUIT, nacimiento y edad, celular, email,
    cobertura, contacto de emergencia y estado del consentimiento.
  - Profesionales que lo atienden, con tipo (nuevo o recurrente), prioridad,
    si falta la primera sesión y la fecha de la última consulta.
  - Próximos turnos e historial de turnos, con estado y si están pagos.
  - Historial de cambios (auditoría), sólo para ADMIN, paginado.
  - Acciones: editar, reservar turno, registrar consentimiento, descargar
    sus datos, dar de baja y reactivar.
- Se abre desde el listado de pacientes (el nombre y el botón "Ver ficha")
  y desde el detalle de un turno de la agenda ("Ver ficha del paciente").
  Al dar de alta un paciente se abre su ficha, para registrar el
  consentimiento.
- El diálogo de edición del listado se reemplazó por la ficha.
- Si al abrir una ficha guardada no hay sesión, o la sesión venció, el
  login vuelve a esa misma ficha después de ingresar.
- La ficha se adapta al celular: los bloques pasan a una columna y las
  tablas se desplazan horizontalmente.

## Decisiones y su porqué

- **Sin cambios en el backend.** El ticket preveía que podía hacer falta un
  endpoint con los turnos y la auditoría de un paciente. No hizo falta:
  `GET /pacientes/:id`, `GET /turnos?patientId=` y
  `GET /admin/pacientes/:id/auditoria` ya existían y ya aplican los
  permisos. Un PROFESSIONAL recibe 404 por un paciente que no atiende, y
  en los turnos sólo ve los propios con ese paciente; la ficha no repite
  esas reglas.
- **Sin información clínica.** La ficha muestra sólo lo que traen esos
  endpoints, y el backend nunca incluye las observaciones del profesional
  en las lecturas de pacientes (P2.5). La auditoría muestra los nombres de
  los campos que cambiaron, nunca valores, porque el backend sólo guarda
  nombres.
- **El historial de cambios se carga a pedido.** Consultar la auditoría de
  un paciente queda registrado en esa misma auditoría (acceso del titular,
  TASK-179). Si se cargara al abrir la ficha, cada visita dejaría una
  entrada aunque nadie la hubiera leído. Por eso se carga con el botón
  "Ver historial", y la pantalla avisa que la consulta queda registrada.
- **Dirección en el fragmento (`#pacientes/<id>`).** El panel ya navegaba
  por fragmento (`#pacientes`, `#agenda`); la ficha agrega el identificador.
  Así la dirección se puede guardar y abrir de nuevo sin rutas nuevas en
  Astro.
- **Volver a la ficha después del login.** La sesión vive en
  `sessionStorage` y muere con la pestaña, así que una ficha guardada se
  abre casi siempre sin sesión. El panel pasa la pantalla al login
  (`?volver=`), y el login sólo acepta la forma de una sección del panel
  (una palabra y opcionalmente un identificador), nunca otra dirección. Un
  cierre de sesión pedido no la conserva, porque quien ingrese después
  puede ser otra persona.
- **"Próximo" se decide con la hora de la clínica.** Los turnos viajan con
  la hora de pared de la clínica codificada como UTC; se comparan con la
  hora actual de San Juan en la misma codificación, sin pasar por el huso
  del navegador.
- **El DNI no se envía cuando edita un profesional.** El backend rechaza
  que un PROFESSIONAL cambie el DNI (PAC-12, TASK-147), pero el formulario
  anterior lo mandaba siempre, así que la edición fallaba para ese rol. En
  la ficha el campo queda bloqueado para un profesional y no se envía.
- **Reservar turno reutiliza el diálogo de la agenda** con el paciente ya
  elegido, para que la reserva siga una sola lógica (primera sesión de dos
  turnos, horarios libres calculados por el backend).

## Alternativas descartadas

- **Un endpoint nuevo que junte todo** (paciente, turnos y auditoría). Los
  tres endpoints existentes ya cubren la pantalla con sus permisos; uno
  nuevo duplicaría reglas de acceso.
- **Mostrar la auditoría al abrir la ficha**, descartado por el registro de
  cada consulta explicado arriba.
- **Mantener el diálogo de edición en el listado además de la ficha.** Dos
  lugares para las mismas acciones; el listado ahora lleva a la ficha.

## Pantallas y componentes tocados

Panel web (repo `front`): `src/admin/PatientRecord.tsx` (nuevo),
`Patients.tsx`, `Agenda.tsx`, `App.tsx`, `api.ts`, `format.ts`, `types.ts`,
`admin.css` y `src/pages/auth.astro`.

## Tests y verificación

- El repo `front` no tiene tests automatizados. `astro check` (0 errores,
  0 advertencias) y `astro build` pasan.
- Con el backend local y el proxy del panel se ejecutaron, como ADMIN, los
  mismos pedidos que hace la ficha: paciente (200, con tipo y prioridad de
  cada vínculo y sin observaciones), turnos del paciente (200), auditoría
  (200, entradas con nombres de campo), usuarios (200), descarga en CSV
  (200, `text/csv`) y un paciente inexistente (404).
- No se recorrió la pantalla en un navegador ni se probó con un usuario
  PROFESSIONAL en esta sesión.

## Figuras pendientes

Ninguna nueva.

## Componente y referencia

- Componente: panel web (repo `front`), sin cambios en el backend.
- Branch: `feature/TASK-247-patient-record`, desde `main` (front).
