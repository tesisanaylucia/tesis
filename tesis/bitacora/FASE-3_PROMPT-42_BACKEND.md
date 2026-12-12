# Fase 3 — Motor de Turnos — reportes de ausentismo, cancelaciones y ocupación (TASK-248)

## Contexto

La propuesta de pantallas del panel de administración (TASK-232) incluía
reportes para que la administración sepa cómo viene funcionando la clínica
y cada profesional. El ticket pedía, por período y por profesional, los
turnos dados, atendidos, ausencias sin aviso y cancelaciones por motivo; la
ocupación (horas reservadas sobre horas disponibles); la comparación con el
período anterior y la descarga en CSV. Sólo para ADMIN y sólo con datos de
la propia organización. Los reportes clínicos y de facturación quedaron
fuera de alcance.

## Qué se implementó

Backend (repo `back`):

- Módulo nuevo `src/reports/` con `GET /admin/reportes/turnos?from&to`
  (opcionales `professionalId` y `format=json|csv`), sólo ADMIN.
- La respuesta trae el período pedido y el anterior de igual cantidad de
  días (por ejemplo, del 1 al 31 de marzo se compara con el 29 de enero al
  28 de febrero). Cada período tiene los totales de la organización y una
  fila por profesional con: turnos dados, atendidos, ausencias sin aviso,
  cancelados (y por motivo: a pedido, sin confirmación, ausencia del
  profesional, feriado), pendientes, minutos reservados, minutos
  disponibles y ocupación.
- Las reglas de conteo están en una función pura
  (`appointments-report.rule.ts`), probada sin base de datos; el servicio
  sólo carga los datos.
- `AvailabilityService` expone `getHabitualGrid`, la misma grilla de turnos
  que ya usaba para ofrecer horarios (horarios de atención sin feriados ni
  ausencias), antes de restar lo reservado.
- `?format=csv` devuelve una tabla con una fila por profesional y una de
  total para cada período.
- Rango máximo de 366 días.
- Entrada en la colección de Postman.

Panel web (repo `front`):

- Solapa nueva **Reportes** (`src/admin/Reports.tsx`), sólo para ADMIN, con
  vista por semana, por mes u otro rango, filtro por profesional y botón
  "Descargar CSV".
- Cinco indicadores (turnos dados, atendidos, ausencias sin aviso,
  cancelados y ocupación), cada uno con la diferencia respecto del período
  anterior escrita en texto.
- Dos gráficos: el resultado de los turnos de cada profesional (barra
  dividida en atendidos, ausencias, cancelados y pendientes) y la ocupación
  de cada profesional con una marca en la del período anterior.
- Dos tablas: el detalle por profesional con total y las cancelaciones por
  motivo con la diferencia.
- Un período sin turnos muestra un mensaje.

## Decisiones y su porqué

- **Se cuenta por sesión.** La primera sesión de un paciente nuevo se
  guarda como dos turnos contiguos. El ticket pide que cuente como una
  sola. Las dos mitades se reconocen con el mismo criterio que ya usaba el
  backend para el bot (mismo paciente, profesional y día, ambas marcadas
  como primera sesión), y además deben tener el mismo estado: si una mitad
  se canceló y la otra no, son dos hechos distintos y se cuentan aparte.
- **"Turnos dados" es la suma de las demás categorías.** Turnos dados =
  atendidos + ausencias + cancelados + pendientes, con todos los turnos
  cuya fecha cae en el período, en cualquier estado. Así los totales
  cuadran con la agenda del mismo período, que es el primer criterio de
  aceptación.
- **Un turno reasignado cuenta como cancelado.** Sólo se llega a ese estado
  desde cancelado, y el turno que ocupó su lugar es otra fila que se cuenta
  por su cuenta.
- **Motivo "a pedido".** La cancelación común (la pide el paciente, el
  profesional o la administración) se guarda sin motivo; los otros tres
  motivos ya existían en el modelo. El reporte la muestra como "a pedido".
- **Ocupación sobre la grilla habitual.** Las horas disponibles son los
  turnos de la grilla (horarios de atención menos feriados y ausencias) por
  la duración de la sesión, la misma grilla que se ofrece para reservar.
  Las horas reservadas suman la duración de cada turno que ocupa la
  agenda; una ausencia sin aviso cuenta como reservada, porque el lugar
  estuvo tomado. Medir sobre turnos de la grilla, y no sobre las horas de
  reloj del horario, hace que una agenda completa dé 100 % aunque haya un
  intervalo entre sesiones (por ejemplo, sesiones de 45 minutos cada hora).
- **Un turno fuera de la grilla suma también a lo disponible.** La franja
  extra de primera sesión antes o después del horario, o un turno dado con
  un horario que después cambió, quedan fuera de la grilla. Esa hora
  existió porque se dio, así que se suma a reservadas y a disponibles, y la
  ocupación nunca pasa de 100 %.
- **Ocupación vacía en vez de 0 %.** Un profesional sin horarios cargados
  no tiene horas disponibles. El reporte devuelve la ocupación vacía (y el
  panel muestra "Sin horas disponibles"), porque 0 % diría que tuvo horario
  y nadie reservó.
- **Profesionales listados.** Siempre los activos. Los dados de baja sólo
  aparecen si tuvieron turnos en alguno de los dos períodos, marcados como
  tales, para que los totales cuadren. La lista es la misma en los dos
  períodos, para poder compararlos fila a fila.
- **Totales con la ocupación recalculada.** La ocupación total se calcula
  sobre los minutos sumados, no como promedio de porcentajes, que pesaría
  igual a quien atiende un día que a quien atiende cinco.
- **Sin auditoría.** El reporte sólo devuelve cantidades, ningún dato de un
  paciente; la traza de auditoría registra acciones sobre datos de
  pacientes y de acceso, no lecturas de estadísticas.
- **Aislamiento entre organizaciones.** Todas las lecturas pasan por el
  cliente acotado por inquilino, como el resto del sistema; un profesional
  de otra organización responde 404.
- **CSV con encabezados en español y BOM.** El contrato JSON sigue en
  inglés, como toda la API. El CSV lo abre una persona de la administración
  en una planilla, por eso sus encabezados están en español. Lleva BOM
  porque, sin él, Excel abre un CSV UTF-8 con las tildes rotas.
- **Gráficos accesibles.** Cada gráfico tiene su tabla equivalente. Ninguno
  depende sólo del color: hay leyenda, los segmentos que tienen lugar
  llevan su número, cada barra tiene una descripción en texto para lectores
  de pantalla y un tooltip, y las diferencias con el período anterior se
  escriben con signo ("+3", "−2", "Sin cambios"). La paleta (violeta,
  naranja, aguamarina y amarillo) se validó con un verificador de contraste
  y de separación para daltonismo.

## Alternativas descartadas

- **Calcular los totales en el panel con `GET /turnos`.** El ticket pide un
  endpoint con los totales calculados, y en el panel habría hecho falta un
  pedido por profesional, más la grilla de cada uno.
- **Ocupación sobre las horas de reloj del horario de atención.** Con un
  intervalo entre sesiones, una agenda completa nunca llegaría a 100 %.
- **Promediar la ocupación de los profesionales** para el total, descartado
  por lo explicado arriba.
- **Generar el CSV en el navegador.** El backend ya tenía un escritor de CSV
  y la exportación de datos de un paciente ya seguía el patrón
  `?format=csv`.

## Limitaciones

- Las horas disponibles se calculan con los horarios de atención actuales
  de cada profesional. Si un profesional cambió su horario, un período
  pasado se mide con el horario nuevo. El sistema no guarda el historial de
  horarios.

## Entidades y componentes tocados

Backend: módulo nuevo `src/reports/` (controlador, servicio, regla de
conteo, presentador CSV, DTO, constantes), `AvailabilityService`
(`getHabitualGrid`), `AppModule` y la colección de Postman. Sin cambios en
el modelo de datos ni migraciones.

Panel: `src/admin/Reports.tsx` (nuevo), `App.tsx`, `types.ts` y
`admin.css`.

## Tests y verificación

- `appointments-report.rule.spec.ts` (10 tests): la primera sesión contada
  una vez; mitades con distinto resultado contadas aparte; sesiones de
  distintos pacientes o días no se juntan; clasificación por estado y
  motivo con turnos dados igual a la suma; horas reservadas sin cancelados;
  las dos mitades como tiempo reservado; un turno fuera de la grilla
  mantiene la ocupación en 100 %; ocupación vacía sin disponibilidad;
  totales con la ocupación recalculada.
- `reports.service.spec.ts` (7 tests): período anterior de igual duración;
  profesionales dados de baja sólo con turnos; grilla pedida por período;
  filtro por profesional; 404 fuera de la organización; rangos inválidos y
  tope de 366 días.
- `test/reports.e2e-spec.ts` (15 tests, Postgres real): 401 sin token, 403
  para PROFESSIONAL, validaciones (400 y 404), totales que coinciden con
  `GET /turnos` del mismo período, primera sesión contada una vez,
  ocupación sin el feriado, período anterior, filtro por profesional,
  aislamiento entre organizaciones, período sin turnos y el CSV.
- Suite unitaria completa: 115 suites, todas pasan. Suite e2e completa:
  57 de 61 suites pasan. Las cuatro que fallan fallan igual sin los
  cambios de esta tarea: tres son fallas ya conocidas (fechas fijas
  vencidas y un DNI del inquilino de desarrollo) y la cuarta
  (`appointments-rescheduling`, reorganización por lote) se verificó
  corriéndola sin los cambios.
- Panel: `astro check` y `tsc` sin errores. La pantalla se recorrió en un
  navegador headless, en escritorio y en un ancho de celular, con el
  backend local. El estado vacío se vio con los datos reales de
  desarrollo; los gráficos y las tablas, con una respuesta de ejemplo
  inyectada en el navegador, porque la base de desarrollo casi no tiene
  turnos.

## Figuras pendientes

- Captura de la pantalla de Reportes del panel (sección 4.4).

## Componente y referencia

- Componentes: backend y panel web.
- Branches: `feature/TASK-248-reports` en `back` (desde `development`) y en
  `front` (desde `main`).
