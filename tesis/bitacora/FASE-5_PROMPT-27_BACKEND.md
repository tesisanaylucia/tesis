# Fase 5 — Capa conversacional y WhatsApp (backend) — respuesta del paciente a la reprogramación propuesta por el profesional (TASK-227, corrección a P3.6/P5.5)

## Contexto

TASK-227, hallazgo de TASK-225. Cuando un profesional propone mover un turno,
el paciente recibe "¿Aceptás? Respondé SI o NO.", pero su respuesta no llegaba
a ningún lado: aceptar y rechazar sólo se invocaban desde pruebas, el chatbot
no tenía herramienta para hacerlo, el mensaje no figuraba en el historial que
lee el modelo y la propuesta no vencía nunca.

## Qué se implementó

- **Herramientas `accept_reschedule_offer` y `reject_reschedule_offer`**, sobre
  `AppointmentsService.answerRescheduleOffer`.
- **Propuestas pendientes en el prompt.** `PendingConfirmationService` agrega
  una sección con las propuestas abiertas del número que escribe. Con más de
  una pregunta pendiente, sumando confirmaciones y reprogramaciones, el bot
  pregunta a cuál se responde.
- **Control en código.** `declinedToolError` rechaza la aceptación cuando el
  mensaje es una negativa, y también `reschedule_appointment` ante una
  negativa simple, porque con ella el modelo podría mover el turno igual.
- **Vencimiento.** `RescheduleOfferTimeoutCron` vence la propuesta a las 24
  horas, o antes si llega el horario original o el propuesto. El turno no se
  mueve.
- **Aviso al profesional.** Si el paciente rechaza o no responde, el
  profesional recibe una notificación en la app (`RESCHEDULE_NOT_ACCEPTED`),
  con texto configurable por organización. Dos migraciones: el valor del
  enumerado y la restricción que liga cada tipo con su turno, separadas porque
  PostgreSQL no permite usar un valor nuevo en la transacción que lo agrega.
- **Reemplazo.** Una propuesta nueva para el mismo turno vence a la anterior.

## Decisiones y su porqué

- **24 horas de plazo.** El SRS no fija ninguno; el ticket pedía definirlo. El
  plazo evita que un mensaje enviado de noche venza antes de ser leído.
- **Dos herramientas y no una con un parámetro booleano.** El control decide
  por el nombre de la herramienta cuál no puede ejecutarse ante un "no".
- **La propuesta debe pertenecer al número que escribe.** El identificador lo
  elige el modelo, de modo que no alcanza con que exista.
- **Error explícito si la propuesta ya no está abierta.** El método previo no
  hacía nada en silencio, y el bot habría confirmado un cambio inexistente.
- **Negativa más amplia para aceptar que para confirmar.** Aceptar mueve un
  turno que el paciente no pidió mover; un rechazo de más sólo cuesta volver a
  preguntar.

## Entidades, puertos y adaptadores tocados

- `RescheduleOffer`: el estado `EXPIRED`, ya existente, pasa a escribirse, sin
  migración.
- `Notification`: tipo `RESCHEDULE_NOT_ACCEPTED`, con migración.
- `RescheduleResponsePort`: sin cambios en su contrato.

## Tests y qué validan

- Unitarios: aceptación, rechazo, horario ocupado, propuesta ajena o cerrada,
  negativas reconocidas, ambigüedad, vencimiento y reemplazo.
- E2E (`chatbot-conversation-e2e.e2e-spec.ts`): un "si" mueve el turno; un "no"
  no lo mueve aunque el modelo intente aceptar; otro número no puede responder;
  la propuesta vence a las 24 horas.
- Resultado: 1296 pruebas unitarias en verde; 672 de 679 e2e en verde. Las 7
  restantes fallan igual sin estos cambios.

## Figuras pendientes

Ninguna nueva.

## Componente y referencia

- Componente: backend.
- Branch: `feature/TASK-227-reschedule-reply`, desde `development`.
