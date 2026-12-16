# Fase 5 — Capa conversacional y WhatsApp (backend) — turnos con el profesional habitual del paciente recurrente (TASK-258)

## Contexto

TASK-258, pedido de la usuaria (el ticket no tiene descripción): si un
paciente ya se atiende con un profesional y es recurrente de él, al pedir un
turno el chatbot debe ofrecerle directamente turnos con ese profesional. Si el
paciente prefiere a otro, lo pide él. El comportamiento debe poder activarse o
desactivarse por organización, tanto en el backend como en el panel web.

Hasta esta tarea, el paso 3 del flujo de reserva le mostraba siempre al
paciente la lista de profesionales que podían atenderlo (TASK-215) y le pedía
que eligiera, aunque hiciera años que se atendía con uno solo.

## Qué se implementó

- **Regla por organización.** Nueva clave de `OrganizationConfig`,
  `chatbot_offer_usual_professional` (booleano, activada por defecto). Se lee
  y se edita en `GET/PATCH /admin/configuracion` como
  `offerUsualProfessional`, junto a las cuatro reglas numéricas de TASK-244.
  Se agregó `ConfigTenantService.getBoolean`, equivalente booleano de
  `getPositiveInteger`: sólo un booleano JSON cuenta; cualquier otro valor
  guardado se ignora y rige el valor por defecto.
- **Migración de datos** `20261216120000_seed_chatbot_offer_usual_professional_config`,
  que inserta la fila con `true` para cada organización existente
  (`ON CONFLICT DO NOTHING`), y la misma fila en el seed, según la convención
  del repositorio para toda regla nueva de alcance organizacional.
- **Quién es el profesional habitual.**
  `PatientProfessionalsService.findUsualProfessionalIds` devuelve los
  profesionales cuyo vínculo con el paciente es de tipo `RECURRING`, después
  de aplicar la regla de inactividad, ordenados por última consulta (la más
  reciente primero).
- **Herramienta `list_professionals`.** Cuando recibe el id del paciente y la
  regla está activada, marca a esos profesionales con
  `usualProfessional: true` y los devuelve primero. Sin id de paciente, o con
  la regla desactivada, nadie queda marcado.
- **Prompt del flujo de reserva.** El paso 3 indica que, si algún profesional
  viene marcado, el bot no muestra la lista ni pregunta con quién atenderse:
  le dice al paciente que le busca turno con ese profesional y sigue con
  elegibilidad y disponibilidad. Si hay más de uno marcado, pregunta con cuál
  de ellos. Si el paciente pide a otro profesional, recién ahí le muestra el
  resto de la lista; si al pedir el turno ya nombró a otro, se respeta.
- **Panel web (repo `front`).** La sección "Reglas de la clínica" de la
  pantalla Configuración suma una casilla "Ofrecer turnos con el profesional
  habitual", con una explicación de su efecto. Al guardar se envían sólo las
  reglas que cambiaron, como ya ocurría con las numéricas.

## Decisiones y su porqué

- **La configuración vive en el dato que devuelve la herramienta, no en el
  prompt.** El texto del paso 3 es fijo: con la regla desactivada la
  herramienta no marca a nadie y el paso se lee como antes. Así el prompt no
  se arma de forma distinta según la organización, y el modelo no puede
  ofrecer como habitual a un profesional que el sistema no marcó.
- **Se usa el tipo del vínculo (`RECURRING`) y no el indicador de primera
  sesión.** El pedido habla del paciente "recurrente" de un profesional. El
  tipo, además, ya incorpora la regla de inactividad: quien no concurre hace
  más de `meses_inactividad` vuelve a ser nuevo para ese profesional, y
  ofrecérselo como "su profesional" contradiría lo que muestra su ficha. El
  indicador de primera sesión sigue siendo el que decide las compuertas de
  pacientes nuevos (TASK-215, TASK-233), que es otra pregunta.
- **Activada por defecto.** Es la prioridad de los pacientes recurrentes que
  la clínica ya aplica; una organización que prefiera mostrar siempre la
  nómina completa la desactiva desde el panel.
- **Una lista aparte para las reglas de sí/no** (`CLINIC_FLAGS`) en lugar de
  un campo de tipo en la lista de reglas numéricas, para que cada lista
  conserve un único tipo de valor y su lector no distinga casos.
- **La validación rechaza `"true"` en texto, `0` o `null`** en lugar de
  interpretarlos.

## Entidades, servicios y archivos tocados

- `OrganizationConfig` (nueva clave, sin cambios de esquema).
- `ConfigTenantService`, `ClinicSettingsService`, `UpdateClinicSettingsDto`,
  `clinic-settings.constants.ts`, `chatbot.constants.ts`.
- `PatientProfessionalsService.findUsualProfessionalIds`.
- `ProfessionalTools` (`list_professionals`) y
  `conversation-flows.constants.ts`.
- Migración de datos y `prisma/seed.ts`; colección de Postman.
- Panel web: `Settings.tsx` y `types.ts`.

## Tests y qué validan

- Unitarios: `getBoolean` (valor guardado, ausente o con otro tipo);
  `ClinicSettingsService` (lectura con valor por defecto, valor guardado o mal
  formado; escritura bajo su clave y auditoría con el nombre del campo);
  `findUsualProfessionalIds` (sólo vínculos recurrentes tras la regla de
  inactividad, en el orden de la consulta); `list_professionals` (marca y
  ordena a los habituales; con la regla desactivada no marca ni consulta la
  recurrencia; sin paciente no consulta nada). 116 suites, 1453 pruebas.
- E2E `clinic-settings`: la regla aparece con su valor por defecto, se
  desactiva y se reactiva, queda guardada como booleano y se rechazan
  `"false"`, `0` y `null`.
- E2E `chatbot-flows`: el profesional del que el paciente es recurrente sale
  primero y marcado; un paciente nuevo no tiene ninguno marcado; tampoco quien
  dejó de concurrir más allá del umbral de inactividad; con la regla
  desactivada nadie sale marcado, pero el profesional sigue en la lista.
  69 de 69 en las dos suites.
- Suite e2e completa (`--runInBand`): 59 de 62 suites, 795 de 804 pruebas.
  Fallan solo las tres suites que ya fallaban en `development` antes de este
  cambio (`appointment-engine-integration` y `patients-import` por fechas
  fijas vencidas, `patients-entities` por un dato del tenant de desarrollo).
- Panel web: `astro check` sin errores y compilación correcta.
- Como en el resto de esta suite, el modelo está simulado: las pruebas
  verifican lo que la herramienta le entrega, no que el modelo real siga el
  paso 3 del prompt.

## Figuras pendientes

Ninguna.

## Referencia

Componente backend (más el panel web). Ramas
`feature/TASK-258-usual-professional-offer` en `back` (desde
`origin/development`) y en `front` (desde `origin/main`).
