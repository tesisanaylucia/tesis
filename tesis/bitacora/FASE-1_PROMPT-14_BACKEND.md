# Fase 1 — Profesionales (backend) — listado de profesionales dados de baja (TASK-242)

## Contexto

La reactivación de un profesional ya existía, pero el listado devolvía sólo
los activos: desde el panel no había forma de llegar a uno dado de baja.

## Qué se implementó

- `GET /profesionales` acepta `status` (`ACTIVE` por defecto, o `INACTIVE`).
- El panel web incorpora la vista "Dados de baja", con la fecha de la baja y
  el botón Reactivar.

## Decisiones y su porqué

- **Los dados de baja sólo los lista un administrador**, que es quien puede
  reactivarlos; otro rol recibe 403. La regla vive en el servicio, porque
  depende del valor del filtro y no de la ruta.
- **El chatbot conserva su propia consulta**, `findAllActive`, que no admite
  filtro. Así no puede llegar a ofrecer un profesional dado de baja.
- **No se agregaron campos a la respuesta**: `deletedAt` ya informaba si el
  profesional está de baja y desde cuándo.

## Entidades, puertos y adaptadores tocados

`Professional` (sólo lectura). Sin migraciones ni cambios en los puertos.

## Tests y qué validan

- Integración nuevas en `professionals-abm.e2e-spec.ts`: el administrador ve
  sólo los dados de baja de su organización, la respuesta sin filtro sigue
  trayendo sólo activos, el reactivado vuelve a los activos, 403 para un
  profesional y 400 ante un estado desconocido.
- Ejecución: 1365 unitarias y 118 de integración (ocho suites relacionadas)
  en verde. No se corrió la suite de integración completa.
- La baja y la reactivación se recorrieron en un navegador contra el
  servidor real, con datos ficticios.

## Figuras pendientes

Ninguna nueva.

## Componente y referencia

- Componente: backend (con su vista en el panel web).
- Branch: `feature/TASK-242-list-deactivated-professionals`, desde
  `development` (back) y `main` (front).
