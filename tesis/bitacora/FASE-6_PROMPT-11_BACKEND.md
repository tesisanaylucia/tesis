# Fase 6 — Cerradura TTLock (backend) — aislamiento de la prueba de ligadura de `LOCK_PORT` respecto del entorno (TASK-229)

## Qué se implementó

Se corrigió una prueba unitaria cuyo resultado dependía de la máquina. La
prueba de `integrations.module.spec.ts` que verifica que `LOCK_PORT` queda
ligado a `TTLockAdapter` con la variable `LOCK_ADAPTER` sin definir fallaba
en todo equipo cuyo `.env` local tuviera `LOCK_ADAPTER="hardcoded"`. La
falla venía registrada como conocida en entradas anteriores de esta
bitácora y fue el hallazgo que TASK-225 dejó abierto. No se modificó código
de producción.

La causa está en cómo `@nestjs/config` resuelve una clave: consulta primero
la configuración suministrada por `load` y, si el valor es `undefined`,
continúa con `process.env`, donde `ConfigModule.forRoot` ya volcó el
contenido del `.env`. El caso "sin definir" se expresaba justamente como
`undefined`, de modo que no anulaba el valor del entorno sino que le cedía
la decisión. Los otros dos valores probados, `ttlock` y uno inválido, sí
prevalecían.

## Decisiones y por qué

**Se aisló el módulo de prueba y no el caso puntual.** El `ConfigModule`
de la prueba se configura con `ignoreEnvFile` y `skipProcessEnv`, con lo
que `load` pasa a ser su única fuente de configuración. Ambas opciones son
necesarias: la primera evita que se lea el `.env` y la segunda cubre una
variable ya exportada en la terminal o cargada por otra biblioteca.

**El bloque de pruebas corre con el entorno adverso.** Antes de cada caso
se fija `LOCK_ADAPTER=hardcoded` en `process.env`, restaurándolo al
terminar. Sin ello, quitar el aislamiento no haría fallar nada en
integración continua, donde no existe `.env`.

**Los tres casos se separaron.** El bucle que los recorría dentro de una
única prueba se reemplazó por una prueba parametrizada, de modo que una
falla indique cuál de los tres se rompió.

## Entidades / puertos / adaptadores tocados

Ninguno en producción. Sólo `src/infrastructure/integrations.module.spec.ts`.

## Tests agregados o modificados y qué validan

- La prueba de ligadura pasa a ser tres: variable sin definir, `ttlock` y
  valor inválido.
- Antes del cambio, con el `.env` en `hardcoded`: 1 falla sobre 1359
  pruebas. Después: 1361 pruebas en verde, resultado idéntico con
  `LOCK_ADAPTER` vacío, `ttlock`, `hardcoded` e inválido.
- Se comprobó que, retirando las dos opciones de aislamiento, la suite
  vuelve a fallar. Tipos y análisis estático limpios. No se corrió la suite
  de extremo a extremo, por no haber cambios de producción.

## Figuras pendientes

Ninguna.

## Componente y referencia

Backend. Rama `feature/TASK-229-lock-adapter-test-isolation`, creada desde
`origin/development`.
