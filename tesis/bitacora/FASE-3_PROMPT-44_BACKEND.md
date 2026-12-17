# Fase 3 — Motor de Turnos (backend) — script para simular en desarrollo la reasignación de un turno liberado (TASK-260)

## Contexto

Para probar de punta a punta la reasignación de un turno liberado hace falta
un profesional con la agenda completa y una lista de espera con candidatos
válidos. Armar eso a mano en el entorno de desarrollo es lento y propenso a
errores: el ranking de la lista de espera descarta en silencio a los
candidatos que no cumplen las reglas (por ejemplo, los que todavía tienen
pendiente la primera sesión, TASK-233), y nada en el backend carga pacientes
en la lista de espera por sí solo. Con Meta conectado, además, cada reserva y
cada oferta envía un WhatsApp real, de modo que la prueba sólo es segura si
las ofertas llegan a números controlados por el equipo. Depende de TASK-259,
que expuso la aceptación y el rechazo de una oferta.

## Qué se implementó

1. **`scripts/simulate-waitlist-reassignment/`** en el repo `back`, ejecutable
   con `npm run simulate:waitlist`. Trabaja sólo a través de la API (no toca
   la base ni borra nada), así que las reglas de negocio, la auditoría y los
   envíos son los reales. Pasos: inicia sesión como ADMIN; pone al
   profesional en reasignación `AUTOMATIC` si no lo estaba; lee la
   disponibilidad del rango pedido y reserva cada turno libre; carga en la
   lista de espera a los pacientes que ya tuvieron una sesión con ese
   profesional, primero los de número controlado; imprime los turnos
   reservados, la lista de espera en orden de ranking y los pasos siguientes
   (cancelar un turno, ver la oferta, aceptarla o rechazarla).
2. **Separación entre lógica pura y E/S.** `plan.ts` concentra las reglas
   (quién puede llenar la agenda, quién entra a la lista y en qué orden, si
   el ranking resultante mantiene arriba a los números controlados) sin HTTP
   ni reloj; `api-client.ts` es un cliente mínimo sobre `fetch`; `index.ts`
   es la línea de comandos.
3. **Documentación** en `docs/simulate-waitlist-reassignment.md` (cómo
   correrlo y cómo seguir el flujo oferta → rechazo o vencimiento →
   siguiente candidato → aceptación) y variables `SIMULATION_*` en
   `.env.example`.

## Decisiones tomadas y su porqué

- **El script recalcula el ranking de la API.** El orden de la lista de
  espera no decide por sí solo quién recibe la oferta: la API ordena por
  prioridad, luego por tipo (recurrente antes que nuevo) y recién después
  por posición. Cargar primero a los pacientes controlados, como pedía el
  ticket, no alcanzaba para garantizar que quedaran primeros. Por eso el
  script reproduce la misma comparación y deja afuera a cualquier paciente
  no controlado cuya prioridad o tipo lo pondría por delante. Si ese
  paciente ya estaba en la lista, el script se detiene, porque corregirlo
  exigiría borrar la entrada o cambiar la prioridad, y el ticket prohíbe lo
  primero y la prioridad la define sólo el profesional (TASK-138).
- **Todos los controlados antes que todos los demás, no sólo el primero.**
  Un rechazo o un vencimiento pasa la oferta al siguiente candidato; si el
  segundo fuera un paciente no controlado, recibiría un WhatsApp real apenas
  el primero rechazara. Se agregó además la opción
  `--controlled-only-waitlist`, que carga sólo a los controlados.
- **Los pacientes controlados no se usan para llenar la agenda.** Quedan
  libres para tomar el turno liberado, y así reciben sólo la oferta y no los
  mensajes de cada reserva.
- **Reordenamiento por la API cuando hace falta.** Si la lista ya tenía
  entradas no controladas delante, se usa `PATCH /lista-espera/orden` para
  mover a los controlados al frente; es una operación de reemplazo completo
  del orden, idempotente, y no borra datos.
- **Salvaguardas de entorno.** El script se niega a correr si la URL no
  figura en `SIMULATION_ALLOWED_API_URLS`, y también si esa variable está
  vacía, para que olvidar configurarla no equivalga a permitir cualquier
  destino. Muestra el plan completo y pide confirmación antes de escribir;
  `--dry-run` sólo muestra el plan.
- **Idempotencia sin estado propio.** Una segunda corrida no duplica nada
  porque los turnos ya reservados dejan de figurar como libres en la
  disponibilidad, y los pacientes que ya están en la lista no se vuelven a
  agregar.
- **Identificación de números controlados por sufijo.** Un teléfono se
  compara por sus últimos dígitos (mínimo 8), de modo que un número local
  coincide con el mismo número guardado en formato internacional.
- **Ubicación de los tests.** El proyecto `unit` de Jest sólo buscaba specs
  en `src/`; se agregó `scripts/**/*.spec.ts` para que las reglas de
  seguridad del script se verifiquen con el resto de la suite.

## Alternativas descartadas

- **Escribir directamente en la base** (como `seed-pilot.ts`): descartado por
  el propio ticket, que exige pasar por la API para ejercitar las reglas, la
  auditoría y los envíos reales.
- **Confiar sólo en el orden de carga** de la lista de espera: descartado por
  lo explicado arriba, ya que la prioridad y el tipo pesan más que la
  posición.

## Archivos tocados

- Nuevos: `scripts/simulate-waitlist-reassignment/{index,plan,api-client}.ts`,
  `plan.spec.ts`, `docs/simulate-waitlist-reassignment.md`.
- `package.json` (script `simulate:waitlist`), `jest.config.ts` (specs bajo
  `scripts/`), `.env.example` (variables `SIMULATION_*`) y
  `src/common/deployment/docker-compose-environment.spec.ts` (esas variables
  no son del contenedor del backend).
- No se tocaron entidades, puertos ni adaptadores.

## Tests agregados o modificados

- `plan.spec.ts` (nuevo, 22 casos): coincidencia de teléfonos locales con el
  formato internacional y por id; rechazo de fragmentos cortos; negativa a
  correr sin lista permitida o con una URL fuera de ella; selección de
  candidatos (baja lógica, consentimiento, vínculo, primera sesión);
  controlados primero; exclusión de un paciente que superaría a un
  controlado por prioridad o por tipo; idempotencia; reordenamiento; parada
  ante una entrada existente que los supera; entradas no elegibles
  ignoradas; rotación de pacientes para llenar la agenda.
- Suite unitaria completa: 118 suites, 1515 tests pasando.
- Prueba manual contra la API local en modo `--dry-run` (sólo lectura): el
  script leyó profesionales, pacientes, lista de espera y disponibilidad, y
  se detuvo correctamente al no encontrar pacientes controlados, o al no
  haber pacientes con los que llenar la agenda. La base local tiene un solo
  paciente, así que la corrida completa contra desarrollo, con los criterios
  de aceptación del ticket (agenda sin huecos, al menos tres candidatos,
  oferta PENDING y WhatsApp recibido), queda pendiente de ejecución.

## Figuras pendientes

- Ninguna nueva.

## Referencia

- Componente: backend.
- Branch: `feature/TASK-260-simulate-waitlist-reassignment` en `back`
  (desde `feature/TASK-259-waitlist-offer-respond`, todavía no fusionada).
