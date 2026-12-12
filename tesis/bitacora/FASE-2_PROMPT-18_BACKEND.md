# Fase 2 — Pacientes (backend) — búsqueda de recepción y consentimiento en el listado (TASK-245)

## Contexto

Al revisar los endpoints que usa el panel de administración (TASK-232) se
vio que `GET /pacientes` sólo filtraba por DNI exacto. Para buscar por
nombre o teléfono, el panel traía el padrón completo, página por página, y
filtraba en el navegador. Además, el listado no decía si cada paciente
había dado el consentimiento, así que el panel hacía una consulta a
`GET /pacientes/:id/consentimiento` por cada fila visible.

## Qué se implementó

- `GET /pacientes` acepta `search`: un texto que se parte en palabras, y
  cada palabra tiene que aparecer en el nombre, el apellido, el DNI o el
  celular. Nombre y apellido se comparan sin mayúsculas ni acentos; DNI y
  celular, sólo por sus dígitos. "juan gonz" encuentra a Juan González, y
  "5551234" a quien tiene cargado "264 555-1234".
- Cada paciente de la respuesta trae `consent: { accepted, createdAt }`, el
  mismo estado que responde el endpoint del consentimiento.
- El filtro `pendingConsent`, que ya existía desde TASK-232, se combina con
  la búsqueda, con `includeInactive` y con la paginación.
- Migración `20261212120000_unaccent_for_patient_search`: habilita la
  extensión `unaccent` de PostgreSQL.
- Panel web: la pantalla Pacientes busca en el servidor (con una espera de
  300 ms entre teclas), pagina en el servidor, muestra el consentimiento
  que trae el listado y suma la casilla "Sólo sin consentimiento".

## Decisiones y su porqué

- **La búsqueda devuelve ids, no pacientes.** Una consulta SQL devuelve los
  ids de los pacientes de la organización que coinciden con el texto, y el
  listado de siempre (Prisma) aplica sobre ellos el resto: lo que puede ver
  un profesional, la baja lógica, el consentimiento pendiente, el orden, la
  página y el total. Así la búsqueda no repite ninguna de esas reglas, y el
  total y la paginación salen de la misma consulta que antes.
- **SQL crudo con el inquilino filtrado a mano.** Prisma no expone
  `unaccent`, por eso la búsqueda va en SQL crudo. El SQL crudo no pasa por
  la extensión que filtra por organización (TASK-15), así que la consulta
  filtra `organizationId` explícitamente, tomado del contexto del pedido, y
  falla con el mismo error que la extensión si no hay organización en
  contexto. Se agregó la regla a CLAUDE.md para que una consulta cruda
  futura siga el mismo esquema.
- **Todas las palabras tienen que coincidir.** Una recepcionista escribe
  nombre y apellido juntos, o parte de cada uno; exigir todas las palabras
  achica la lista en lugar de agrandarla.
- **DNI y celular por dígitos.** El celular se carga a mano con cualquier
  separador, así que se comparan sólo los dígitos del dato y de la palabra.
  Una palabra sin dígitos no se busca en esos campos. No se usa la
  normalización completa del teléfono de TASK-228, que sirve para comparar
  números enteros, no partes.
- **Los comodines de LIKE se escapan.** Un "%" o un "_" escrito en el
  buscador es texto.
- **Topes anti-abuso**: 100 caracteres y 5 palabras. No son reglas de
  negocio; sólo acotan el costo de una consulta.
- **El consentimiento se deriva con el mismo presenter que el endpoint**
  (`toConsentResponse`), a partir del último registro, que se carga junto
  con el paciente. El listado y el endpoint no pueden contestar distinto.
- **El filtro de consentimiento pendiente no cambió.** Sigue siendo "nunca
  aceptó". Coincide con "el último registro no es una aceptación" mientras
  la tabla sólo reciba aceptaciones; si M8 agrega la revocación, el filtro
  tiene que pasar a mirar el último registro. Quedó escrito en un
  comentario.

## Alternativas descartadas

- **Seguir filtrando en el navegador.** Obliga a traer todo el padrón en
  cada visita a la pantalla, y la paginación y el total dependen de cuántos
  pacientes haya.
- **Una columna normalizada para buscar**, escrita en cada alta, edición e
  importación. Son varios caminos de escritura que mantener sincronizados,
  y la misma razón por la que TASK-228 compara teléfonos sin guardar una
  copia normalizada.
- **Una columna generada por PostgreSQL.** `unaccent` no está declarada
  inmutable y Prisma no maneja bien columnas generadas en sus migraciones.
- **Resolver todo el listado en SQL crudo.** Duplicaría en SQL el filtro de
  acceso del profesional, la baja y el consentimiento.

## Entidades, puertos y adaptadores tocados

`Patient` (lectura) y `Consent` (lectura del último registro junto al
paciente). `PatientResponse` suma el campo `consent`. Sin cambios en
puertos ni adaptadores. Migración: sólo la extensión `unaccent`.

## Tests y qué validan

- Unitarias nuevas: `patient-search.spec.ts` (4) sobre cómo se parte el
  texto, y 3 en `patients.service.spec.ts`: la búsqueda se combina con el
  filtro de acceso, la baja, el consentimiento y la página, y el total usa
  el mismo filtro; un texto en blanco no busca; sin organización en
  contexto no se busca.
- Integración nueva `test/patients-search.e2e-spec.ts` (14): parte del
  apellido con y sin mayúsculas y acentos, nombre con y sin tilde, varias
  palabras, parte del teléfono escrito con o sin separadores, parte del
  DNI con y sin dados de baja, aislamiento entre organizaciones (otra
  organización con el mismo nombre y DNI), un profesional sólo ve los
  suyos, combinación con el consentimiento pendiente, paginación con el
  total correcto, comodines como texto, texto en blanco, 400 por exceso de
  largo, y que el consentimiento del listado coincide con el del endpoint.
- Se ajustaron los datos de prueba de tres specs que arman un paciente a
  mano (exportación de datos, derechos del titular y herramienta del
  chatbot) para incluir el consentimiento.
- Que el listado no hace una consulta por paciente se comprobó contando
  las consultas SQL emitidas: para seis pacientes, Prisma trae los
  consentimientos en una única consulta (`patientId IN (...)`).
- Ejecución: 1389 unitarias (113 suites) en verde, lint y `tsc` sin
  errores. Suites de integración de pacientes, consentimiento, derechos del
  titular y chatbot: 102 tests en verde. Suite completa de integración: 56 de 59 archivos (759 de 766 tests) en verde; los tres restantes son los fallos ya conocidos —fechas fijas vencidas en `appointment-engine-integration` y `patients-import`, y un DNI del tenant de desarrollo local en `patients-entities`— y ninguno toca este cambio. El panel
  pasa `tsc` y `astro build` sin errores; no se recorrió en un navegador.

## Figuras pendientes

Ninguna nueva.

## Componente y referencia

- Componente: backend (con su pantalla en el panel web).
- Branch: `feature/TASK-245-patient-search`, desde `development` (back) y
  `main` (front).
