# Fase 5 — Capa conversacional y WhatsApp (backend) — reconocimiento del paciente con el celular en otro formato (TASK-228, corrección a P5.5)

## Contexto

TASK-228, hallazgo de TASK-225. El chatbot buscaba al paciente comparando el
celular de la ficha con el número de WhatsApp como textos idénticos. Las altas
y la importación de planillas guardan el celular como venga, de modo que una
diferencia de formato ("+", "9", "0"/"15", espacios, guiones) alcanzaba para no
reconocerlo: se le volvía a pedir el DNI y un "si" a un pedido de confirmación
no se asociaba a su turno.

## Qué se implementó

- **`canonicalPhone`** (`src/common/phone/canonical-phone.ts`): lleva un
  teléfono a una única forma para compararlo, o devuelve nulo si no se puede
  interpretar.
- **`findActivePatientIdsByPhone`** (`src/patients/patient-phone.ts`): los
  pacientes activos del inquilino que tienen ese número.
- Lo usan `CallerIdentityService`, `PendingConfirmationService` y
  `AppointmentsService.listOpenRescheduleOffers`. El tercero no figuraba en el
  ticket: lo agregó TASK-227 con la misma comparación exacta.

## Decisiones y su porqué

- **Normalizar al comparar, no al guardar.** Cubre las fichas ya cargadas y
  cualquier vía de alta, sin migración ni una copia del celular que pueda
  desactualizarse. El costo es leer los celulares del padrón en cada mensaje,
  aceptable para una sola clínica.
- **`libphonenumber-js`.** El "15" va después de la característica, que tiene
  de dos a cuatro dígitos; quitarlo exige conocer las características
  existentes. La biblioteca ya estaba instalada como dependencia de
  class-validator; pasa a ser directa.
- **Se descarta el "9" de los celulares**, porque la ficha puede traerlo o no.
- **Sin prefijo se lee primero como argentino**, que es como los anota la
  clínica, y después como extranjero, que WhatsApp informa sin "+".
- **No se supone la característica.** Un número local sin ella no coincide con
  ningún paciente: suponerla podría identificar a otra persona.

## Alternativas descartadas

- Columna normalizada e indexada: obliga a mantenerla en cada escritura y a
  repetir la regla en SQL para migrar los registros existentes.

## Entidades, puertos y adaptadores tocados

Ninguno; sin migraciones.

## Tests y qué validan

- Unitarios: los formatos contemplados, características de dos a cuatro
  dígitos, un "15" que es parte del número, números extranjeros y números que
  no se pueden interpretar.
- E2E (`chatbot-conversation-e2e.e2e-spec.ts`): un paciente cargado como
  "0264 15 ..." es reconocido por el número que informa WhatsApp. Dos archivos
  e2e usaban teléfonos de ocho o nueve dígitos y pasaron a diez.
- Resultado: 1358 de 1359 pruebas unitarias y 701 de 708 e2e en verde.

## Límite conocido

El envío de mensajes sigue usando el celular tal como está guardado.

## Figuras pendientes

Ninguna nueva.

## Componente y referencia

- Componente: backend.
- Branch: `feature/TASK-228-phone-normalization`, desde `development`.
