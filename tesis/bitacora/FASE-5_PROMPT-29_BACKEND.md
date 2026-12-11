# Fase 5 — Capa conversacional y WhatsApp (backend) — límite de tiempo de las pruebas con el modelo real (TASK-230, corrección a P5.9)

## Contexto

TASK-230, hallazgo de TASK-225. Las pruebas de
`chatbot-conversation-e2e.e2e-spec.ts` pueden correr contra OpenAI con
`USE_REAL_AI=true`, pero usaban el límite de cinco segundos de Jest. La prueba
del "si" en minúsculas había fallado 1 de 9 veces en ese modo, sin que se
conservara el detalle.

## Qué se implementó

Con `USE_REAL_AI=true` el límite del archivo pasa a 60 segundos. Con el modelo
simulado no cambia. Las pruebas que ya tenían un límite propio de 30 segundos
lo conservan. No se modificó código de producción.

## Decisiones y su porqué

- **Un único límite para el archivo**, condicionado al modo, en lugar de uno
  por prueba: cubre también a las que se agreguen después.
- **60 segundos.** La prueba más lenta medida tardó 22; el margen contempla
  los reintentos del adaptador, que en el peor caso llevan una llamada a unos
  31 segundos.

## Tests y qué validan

- Antes del cambio, cuatro corridas completas con el modelo real: entre 3 y 6
  pruebas cortadas a los cinco segundos en cada una. En una de ellas la
  respuesta tardía de una prueba cortada llegó durante la siguiente, la de
  urgencia, y la hizo fallar.
- Después del cambio, cuatro corridas: ningún corte por tiempo; 14 pruebas en
  verde y una falla en cada una (ver "Hallazgos derivados").
- Prueba del "si" en minúsculas: 20 repeticiones aisladas, sin fallas. Tres
  tardaron más de cinco segundos (máximo 5,2), por lo que habrían fallado con
  el límite anterior. Es compatible con que esa fuera la causa de la falla
  original, aunque no la demuestra, porque de ella no quedó registro.
- Modo simulado: 17 de 17. Tipos y análisis estático sin errores.

## Hallazgos derivados

La prueba de cancelación falla con el modelo real por una razón ajena al
tiempo: exige el texto literal del ofrecimiento de reprogramación, pero el
modelo suele pedir antes una confirmación, o hace el ofrecimiento con sus
palabras, lo que el sistema admite. Queda sin corregir, fuera del alcance.

## Entidades, puertos y adaptadores tocados

Ninguno.

## Figuras pendientes

Ninguna nueva.

## Componente y referencia

- Componente: backend.
- Branch: `feature/TASK-230-real-ai-e2e-timeout`, desde `development`.
