# Fase 3 — Motor de Turnos (backend) — aceptar y rechazar una oferta de lista de espera desde la clínica (TASK-259)

## Contexto

Una `WaitlistOffer` PENDING sólo podía terminar de dos formas: vencida por
`WaitlistOfferTimeoutCron` a las 4 horas, o aceptada con
`WaitlistReassignmentService.acceptOffer`, que sólo llamaban las pruebas. No
existía el rechazo explícito ni ninguna ruta para responder una oferta. Las
ofertas de reprogramación ya tenían ese camino desde TASK-232
(`POST /reprogramaciones/:id/aceptar` y `/rechazar`). El ticket lo pide para
operar la reasignación a mano desde la clínica y para simular el flujo
completo en desarrollo (TASK-260 depende de este).

## Qué se implementó

1. **`WaitlistReassignmentService.rejectOffer(offerId, actorId)`.** Pasa por
   `respondToOffer`, igual que `acceptOffer` y `expireOffer`: marca la oferta
   REJECTED, audita `WAITLIST_OFFER_REJECTED` en la misma transacción y
   avanza el recorrido al siguiente candidato en el momento. Si no queda
   nadie, `advanceWaitlist` libera la retención del turno.
2. **Las tres respuestas devuelven qué pasó** (`WaitlistOfferResolution`):
   `responded` (false si la oferta no existía o ya no estaba PENDING) y
   `reservedAppointmentId` (el turno creado al aceptar, o null). Antes no
   devolvían nada. El cron ignora el valor.
3. **`WaitlistOffersService` y tres rutas** en `WaitlistController`, para
   ADMIN y PROFESSIONAL:
   - `GET /lista-espera/ofertas?appointmentId=&professionalId=&status=`
     paginado (`Paginated<T>`), con el paciente (id, nombre, apellido) y el
     profesional del turno liberado.
   - `POST /lista-espera/ofertas/:id/aceptar` y `/rechazar`, que devuelven
     la oferta resuelta y `reservedAppointmentId`.
4. **Regla de acceso compartida.** `assertOwnerOrAdmin`, privada de
   `WaitlistService`, pasó a `waitlist-access.ts`
   (`assertWaitlistOwnerOrAdmin`) y la usan entradas y ofertas.
5. **Colección de Postman**: tres requests nuevos en la carpeta
   "Lista-espera", agregados a mano (el generador reescribe entradas ajenas).
6. **`CLAUDE.md`**: se documentó la respuesta manual en el párrafo de
   `WaitlistResponsePort`.

## Decisiones y porqué

- **El servicio nuevo delega y no reimplementa.** Aceptar desde la clínica
  tiene que hacer exactamente lo que hacía `acceptOffer` en las pruebas
  (reserva, baja de la entrada, aviso al profesional, pedido de
  confirmación), así que `WaitlistOffersService` sólo decide autorización y
  códigos HTTP y llama al servicio de reasignación.
- **409 verificado dos veces.** Antes de escribir, para devolver un mensaje
  que nombre el estado en que quedó la oferta; y después, con
  `responded: false`, porque `respondToOffer` escribe con
  `where: { status: PENDING }` y el cron puede vencerla entre la lectura y
  la escritura.
- **Un PROFESSIONAL que pide otra oferta recibe 403**, no 404, como el resto
  de `/lista-espera` (`remove`, `findForProfessional`). El ticket pide que
  "no pueda responder" las de otro profesional, y el módulo ya respondía 403
  en ese caso. Otra organización sigue siendo 404 por el scoping de tenant.
- **Un fallo posterior al registro no es un 500.** Al rechazar, el walk le
  envía la oferta al siguiente candidato por WhatsApp; si ese envío falla, la
  respuesta ya está guardada y auditada. Se detectó en el e2e: con las
  credenciales locales de WhatsApp el rechazo devolvía 500 aunque la oferta
  ya estaba REJECTED. Se siguió el criterio de `answerOpenOffer` de las
  reprogramaciones: si la oferta quedó en el estado pedido, se responde 200
  y la falla va al log. Un `HttpException` (turno que dejó de estar
  disponible, carrera) se propaga tal cual. En ese caso tardío
  `reservedAppointmentId` sale null aunque el turno se haya reservado.
- **El profesional se lee del turno.** `WaitlistOffer` no guarda
  `professionalId` (lo determina el `Appointment`), así que el filtro y la
  respuesta lo toman de `appointment.professionalId`.

## Alternativas descartadas

- Devolver 404 para ofertas de otro profesional (criterio de
  `PatientsService.accessFilter`): se descartó para no mezclar dos criterios
  dentro del mismo módulo.
- Correr el generador de la colección de Postman: reescribe unas 150 líneas
  ajenas (lo registró TASK-258).

## Entidades, puertos y adaptadores tocados

- Sin cambios de esquema ni migraciones.
- `WaitlistReassignmentService` (`rejectOffer`, valor de retorno de
  `acceptOffer`/`expireOffer`/`respondToOffer`/`reserveForCandidate`).
- Nuevos: `WaitlistOffersService`, `waitlist-offer.presenter.ts`,
  `ListWaitlistOffersQueryDto`, `waitlist-access.ts`.
- `WaitlistController`, `WaitlistModule`, `WaitlistService`,
  `waitlist.constants.ts` (tamaño de página por defecto y máximo).

## Tests agregados o modificados

- `waitlist-reassignment.service.spec.ts`: rechazo que avanza al segundo
  candidato y audita con el actor; rechazo sin candidatos que libera la
  retención; aceptación que informa el turno reservado; `responded: false`
  para una oferta ya resuelta o inexistente, sin escribir auditoría.
- `waitlist-offers.service.spec.ts` (nuevo): filtros y paginación del
  listado; PROFESSIONAL limitado a lo suyo y 403 al pedir lo ajeno;
  aceptación y rechazo con el actor correcto; 403, 404 y 409 (antes y
  después de escribir); 200 cuando falla un paso posterior al registro;
  propagación de un fallo que dejó la oferta sin responder y de un
  `HttpException`.
- `test/waitlist-offers.e2e-spec.ts` (nuevo, 12 casos, `MESSAGING_PORT`
  simulado): 401; listado con estado y sin `organizationId`; PROFESSIONAL
  limitado a lo suyo; 400 por filtro inválido; aceptación que reserva el
  turno, borra la entrada, deja el turno original REASSIGNED y audita con
  el ADMIN; 409 al responder dos veces; 403 para otro profesional; 404 entre
  organizaciones; rechazo que ofrece el turno al siguiente candidato; rechazo
  con WhatsApp caído que igual responde 200; liberación de la retención sin
  candidatos; respuesta del propio profesional.
- Suite unitaria completa: 117 suites, 1493 tests pasando.
- E2E completo (`--runInBand`): 817 de 826 pasando. Las 9 fallas son las de
  las tres suites que ya fallaban en `development` sin este cambio
  (`appointment-engine-integration`, 7, por fechas fijas vencidas;
  `patients-import` y `patients-entities`, 1 cada una, por datos locales).

## Figuras pendientes

- Ninguna nueva.

## Referencia

- Componente: backend.
- Branch: `feature/TASK-259-waitlist-offer-respond` en `back` (desde
  `origin/development`).
