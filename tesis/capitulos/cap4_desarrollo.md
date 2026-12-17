# Capítulo 4: Desarrollo e Implementación

> Documento en construcción. Las subsecciones se completan de forma
> incremental a medida que la skill `documentacion-tesis` integra el
> trabajo validado de cada fase. Este capítulo cubre exclusivamente la
> implementación del backend (4.1–4.7, 4.9); no hay implementación de la
> app móvil aquí — su diseño de prototipo se documenta en el Capítulo 3
> (§3.7) y su desarrollo queda como trabajo futuro (Capítulo 5). La
> presentación de la solución (4.10) se redacta aparte cuando corresponda.

## 4.1 Fundaciones

El desarrollo del backend de PSIQUE comenzó por establecer una base
arquitectónica capaz de sostener, desde el primer módulo de negocio, los
requisitos transversales del sistema: aislamiento estricto entre
organizaciones, trazabilidad de las acciones sobre datos sensibles, y una
frontera clara entre la lógica de negocio y los proveedores externos que
el sistema eventualmente integraría. En lugar de posponer estos requisitos
a una etapa de "endurecimiento" posterior, se los incorporó en la fase
inicial del proyecto, dado que introducirlos una vez que existen múltiples
módulos de negocio construidos sobre supuestos distintos resulta
significativamente más costoso que diseñarlos desde el inicio.

El aislamiento multi-tenant se resolvió a nivel del cliente de acceso a
datos en lugar de delegarlo a la disciplina de cada desarrollador al
escribir una consulta. Se extendió el cliente de Prisma para que, ante
cualquier operación sobre un modelo que incluye `organizationId` en su
esquema, inyecte automáticamente el identificador de la organización activa
—propagado mediante un almacenamiento de contexto asincrónico
(`AsyncLocalStorage`) poblado al inicio de cada solicitud— y rechace la
operación si no hay una organización en contexto. Esta decisión traslada el
riesgo de omitir el acotamiento por tenant desde una fuga silenciosa de
datos entre organizaciones hacia un error explícito y detectable en tiempo
de ejecución, lo cual se consideró preferible dado que una fuga de datos
entre organizaciones —en un sistema que maneja información de pacientes de
salud mental— constituye una falla de cumplimiento normativo (Ley 25.326),
no solamente un defecto funcional.

Sobre esa base se incorporaron, también como parte de las fundaciones, la
autenticación basada en JWT con autorización por rol aplicada de forma
global (en lugar de ruta por ruta, para que una ruta nueva quede protegida
por omisión), un registro de auditoría desacoplado de las entidades de
negocio para poder reconstruir quién hizo qué acción sobre qué entidad y
cuándo, y tres puertos de integración (mensajería, cerradura inteligente y
procesamiento de IA conversacional) resueltos por inyección de dependencias
contra adaptadores *stub*. Definir estos puertos antes de contar con
credenciales o acceso a los proveedores reales permitió avanzar el
desarrollo del resto del sistema de forma independiente de esas
integraciones, y deja como trabajo de una fase posterior únicamente la
tarea de reemplazar cada adaptador *stub* por su contraparte real, sin
tocar la lógica de negocio que los consume.

La autorización por rol se revisó posteriormente contra el diagrama
entidad-relación de la base de datos, que define tres valores posibles
para el rol de un usuario —`profesional`, `admin` y `sistema`— mientras
que la implementación inicial solo contemplaba los dos primeros. El tercer
valor, incorporado al enum como `SYSTEM`, se reservó para procesos
automatizados que necesitan actuar sobre la base de datos sin que exista
un usuario humano en el contexto de la solicitud: los trabajos programados
de recordatorio y expiración (confirmación a 24 horas, cancelación
automática a 4 horas, vencimiento de códigos de acceso temporal) y, más
adelante, el orquestador de la capa conversacional. Sin un rol dedicado
para estos actores, cualquier acción automatizada sobre datos de pacientes
—incluida su propia traza de auditoría— carecería de un identificador de
usuario válido y consistente para atribuirla. Al mismo tiempo, se decidió
excluir explícitamente a `SYSTEM` de la vía de autenticación manual: el
endpoint de inicio de sesión rechaza con un código de prohibido cualquier
intento de ingresar con una cuenta de ese rol, verificación que se realiza
después de validar la contraseña para no exponer, a través del código de
respuesta, si una cuenta con esas credenciales existe o qué rol tiene antes
de que la autenticación sea exitosa.

El registro de auditoría se revisó, a su vez, contra el mismo diagrama
entidad-relación que había motivado la corrección del rol `SYSTEM`. Ese
diagrama define, para la entidad de auditoría, un campo propio que la
vincula directamente con la entidad turno, además de los campos genéricos
de entidad y acción con los que se había implementado originalmente. Sin
ese vínculo directo, reconstruir el historial de cambios sobre un turno
puntual requería filtrar por el identificador genérico de entidad, en
lugar de contar con una columna dedicada para esa consulta. Se incorporó
entonces un campo opcional que referencia al turno afectado, sin agregarle
todavía una relación formal de clave foránea a nivel de esquema: la
entidad turno en sí pertenece a una fase posterior del desarrollo (el
motor de turnos), de modo que el campo queda por ahora como una columna
simple, a la espera de que esa fase incorpore la entidad y permita
declarar la relación completa. Esta secuencia —introducir un campo que
anticipa una relación futura sin bloquear el trabajo actual a que esa
relación exista— se adoptó de forma análoga a como los puertos de
integración se definieron antes de contar con los adaptadores reales:
en ambos casos se prioriza dejar preparado el punto de extensión sin
imponerle una dependencia dura a una pieza que todavía no se construyó.

Una revisión posterior del mismo registro de auditoría, contra el
documento de requisitos y el diagrama entidad-relación en conjunto,
identificó que la tabla combinaba, en la práctica, tres categorías de
eventos de naturaleza distinta: acciones humanas sobre un turno (ya
resueltas mediante el campo dedicado descripto en el párrafo anterior),
acciones humanas sobre un paciente sin turno asociado —como la
exportación o la supresión de sus datos, propias del módulo de
cumplimiento normativo— y eventos operativos generados por el adaptador
de la cerradura inteligente, que no son decisiones de una persona sino
registros de una integración de hardware. Para la segunda categoría se
incorporó un campo opcional que referencia al paciente afectado, siguiendo
el mismo tratamiento que el campo de turno: sin relación de clave foránea
todavía, a la espera de que la fase de pacientes incorpore esa entidad al
esquema. Se aprovechó además la aparición de esta segunda categoría para
corregir el campo de acción del registro de auditoría, que hasta entonces
estaba restringido a un conjunto cerrado de tres valores (creación,
modificación, eliminación): dado que las acciones de cumplimiento sobre
pacientes no se conocen de antemano como un conjunto fijo, se convirtió
ese campo a texto libre, evitando así tener que sostener dos columnas de
acción distintas —una por conjunto cerrado y otra por texto libre— en el
mismo registro.

Para la tercera categoría, en cambio, se optó por una tabla y un servicio
completamente separados del registro de auditoría, en lugar de distinguir
el origen del evento dentro de la misma tabla mediante una columna
adicional. Mezclar en una sola tabla la trazabilidad de decisiones humanas
sobre datos de pacientes con el volumen operativo de una integración de
hardware —reintentos, errores de comunicación, expiraciones de código—
contaminaría una traza pensada para sustentar responsabilidad sobre datos
sensibles con registros de diagnóstico técnico, de cardinalidad y
propósito distintos. La tabla resultante replica, para el alcance
multi-tenant, el mismo mecanismo de acotamiento automático por
organización que ya usaban el registro de auditoría y la configuración por
tenant, y se implementó como módulo independiente, sin que el módulo de
auditoría dependa de él ni viceversa. Ni este servicio de eventos de
cerradura ni el campo de paciente del registro de auditoría se conectaron
todavía a ningún llamador real: el adaptador de la cerradura inteligente y
los endpoints administrativos sobre pacientes pertenecen a fases
posteriores del desarrollo que, al momento de esta corrección, no existían
en el código.

Una revisión posterior del esquema, esta vez centrada en los catálogos
auxiliares incorporados junto con la configuración por tenant, encontró un
modelo que no correspondía a ninguna fuente de verdad vigente del
proyecto: un catálogo de diagnósticos con códigos CIE-10, agregado a
partir de una mención aislada del documento de requisitos a "tablas
auxiliares" pero ausente del diagrama entidad-relación de la base de
datos. Ninguna entidad de dominio implementada o planificada declaraba una
clave foránea hacia ese catálogo, y la capa conversacional excluye
explícitamente los diagnósticos de su alcance. Se optó por eliminar el
modelo por completo en lugar de conservarlo sin uso: una tabla en el
esquema que no responde a ningún requisito ni relación real introduce una
discrepancia entre el código y su especificación que resulta más costosa
de sostener que el trabajo ya invertido en crearla. Si un módulo de
diagnósticos resulta necesario más adelante, queda documentado que deberá
diseñarse desde cero con su propio diagrama entidad-relación, en lugar de
recuperar este modelo descartado.

Cerrado el primer módulo de negocio y antes de abordar los siguientes, se
revisó el esquema completo contra tres criterios explícitos —integridad,
normalización y relaciones lógicas— con el objeto de asentar sobre una base
correcta el trabajo restante. La revisión encontró que el esquema satisfacía
el aislamiento entre organizaciones en tiempo de ejecución pero no lo
sostenía en la base de datos misma: ninguna de las referencias a la
organización era una clave foránea real, sino un identificador universal sin
restricción alguna. La base aceptaba, en consecuencia, filas que apuntaban a
organizaciones inexistentes. Que la carencia no fuera hipotética se comprobó
al declarar las restricciones: una suite de pruebas existente creaba usuarios
contra un identificador de organización inventado, sin fila que lo
respaldara, y venía pasando en verde.

La segunda observación afectó a una decisión de diseño previa. El esquema
replicaba deliberadamente el identificador de organización en las entidades
hijas —horarios de atención y ausencias, que pertenecen a un profesional que
ya lo lleva— con el argumento de que así toda consulta se acota sin unir
tablas. Se revirtió ese criterio. El costo de la réplica es un valor capaz de
discrepar del de su padre, y esa discrepancia constituye una corrupción que
ninguna consulta puede detectar, puesto que la fila pertenece a una
organización según su propia columna y a otra según su padre. El beneficio,
en contrapartida, es una unión evitada sobre una tabla indexada, en un
sistema cuyo volumen previsto es el de una clínica. Se adoptó, por tanto, el
criterio de que el identificador de organización reside en las entidades que
pertenecen al inquilino de forma directa y carecen de padre por el cual
alcanzarse, y nunca en aquellas que sí lo tienen, las cuales se consultan
anclando la operación en la verificación de pertenencia de su padre. Queda
consignado que una desnormalización controlada podrá evaluarse ante un
problema de rendimiento medido, y no de forma preventiva.

El caso en que el identificador de organización debe permanecer se resolvió
mediante claves foráneas compuestas: cuando una entidad lo conserva y además
referencia a otra entidad acotada por inquilino, la clave se declara sobre el
par formado por la organización y el identificador destino, contra una
restricción de unicidad equivalente en el destino. La base rechaza entonces
por sí misma todo vínculo entre organizaciones distintas —un profesional con
una especialidad ajena, una cuenta vinculada a un profesional ajeno, una
entrada de auditoría atribuida a un usuario ajeno— en lugar de confiar en que
cada camino de servicio recuerde comprobarlo. Esta construcción es lo que
vuelve segura, y no meramente cómoda, la permanencia del identificador donde
resulta necesaria: el registro de auditoría, cuya referencia a la entidad
auditada es polimórfica y por ello irreconstruible mediante uniones.

La revisión corrigió, por último, un error de modelado en el catálogo de
obras sociales, que estaba acotado por organización. Una organización no
tiene obras sociales: estas existen con independencia de ella, y lo propio
del dominio es qué obras sociales acepta cada profesional. El catálogo
almacenaba así la misma entidad una vez por organización y dejaba, aun así,
sin responder la pregunta relevante. Se lo convirtió en catálogo global con
nombre único y se incorporó una relación opcional de muchos a muchos entre
profesional y obra social. El catálogo de especialidades, en cambio, se
mantuvo acotado por organización, dado que la nomenclatura de especialidades
sí es propia de cada clínica.

La corrección del esquema dejó, sin embargo, esa relación sin ninguna vía de
acceso desde la API. Se cerró el hueco en la misma intervención, exponiendo el
catálogo global mediante un endpoint de solo lectura independiente del módulo
de Profesionales, y la aceptación por profesional mediante un recurso anidado
que sigue el mismo patrón de reemplazo completo ya usado para la grilla de
horarios: un `PUT` idempotente que declara el conjunto entero de obras
sociales aceptadas, con el arreglo vacío como valor válido para un profesional
que solo atiende de forma particular. A diferencia de la grilla de horarios,
la validez del conjunto nuevo no depende del estado anterior, por lo que el
reemplazo no requiere aislamiento serializable. El conjunto aceptado se
incorporó además a la respuesta del profesional, por la misma razón que ya
llevó a incluir la grilla de horarios: evitar que la capa conversacional, al
filtrar profesionales por obra social, deba resolver una consulta N+1.

Una segunda revisión sistemática de código, realizada al cerrar la
implementación de los módulos de Profesionales y Pacientes, reforzó las
fundaciones en cuatro puntos. El más relevante afecta a la extensión que aplica
el filtrado por organización a cada consulta: no contemplaba dos operaciones que
la biblioteca de acceso a datos ofrece —la actualización y la creación múltiples
con retorno de filas—, y la primera no falla de forma segura ante la ausencia de
filtro, de modo que una consulta de ese tipo habría podido leer y modificar filas
de todas las organizaciones. Como la extensión es la barrera única sobre la que
descansa la garantía de aislamiento, la corrección se aplicó allí y no en cada
consumidor, cubriendo además el caso de una consulta sin argumentos que provocaba
un error en tiempo de ejecución en vez de devolver el resultado ya filtrado. En
el inicio de sesión se cerró un canal lateral de tiempo que permitía distinguir un
correo registrado de uno inexistente por la latencia de la respuesta, igualando el
trabajo de ambos caminos aun cuando el mensaje de error ya era idéntico. Se
rediseñó el contrato del puerto que abstrae la cerradura electrónica: identificaba
cada código por el valor del PIN y no permitía indicar sobre qué cerradura operar,
por lo que no habría permitido invalidar el código anterior al reprogramar o
cancelar un turno —lo que la especificación del control de acceso exige—; el
contrato revisado devuelve un identificador opaco junto con el PIN y recibe el
identificador de la cerradura en cada operación, corregido mientras el único
implementador es todavía el adaptador de prueba y antes de construir la
integración real. Por último, se conciliaron la convención de nomenclatura del
repositorio y el código: los métodos de los puertos de integración se nombran en
inglés, como el resto de los identificadores, y el término del glosario en español
se conserva en un comentario sobre cada puerto.

Un repaso posterior de tres campos del esquema, motivado por preguntas sobre su
sentido, consolidó dos convenciones transversales del modelo de datos. La primera
atañe a la tabla de auditoría: identifica el registro afectado por cada acción con
un puntero genérico —el nombre del tipo de entidad como texto y el identificador de
la fila—, porque una sola tabla registra acciones sobre entidades de tipos distintos
y no puede sostener una clave foránea real hacia cada una; además de ese puntero,
cuando la acción concierne a un paciente se guarda también una clave foránea real
hacia el paciente. Esa duplicación es deliberada y quedó documentada como tal: el
puntero genérico obligaría a la consulta central de cumplimiento —reconstruir todo lo
actuado sobre un paciente, exigido por la protección de datos personales— a
interpretar cadenas de texto a través de todos los tipos de entidad, mientras que la
clave foránea real la resuelve como una unión indexada que la base valida y acota a la
misma organización. La segunda convención unifica la forma de la baja lógica: en
lugar de un indicador booleano de actividad, profesionales y pacientes llevan una
marca temporal anulable cuya ausencia significa activo y cuyo valor registra el
instante de la baja, de modo que la traza conserva no sólo que un registro fue dado de
baja sino cuándo, y la reactivación se expresa como el borrado de esa marca; se
descartó el par booleano-más-fecha por requerir una coherencia entre dos columnas que
una sola marca temporal vuelve imposible de violar. La migración correspondiente
preserva el estado previo, convirtiendo cada fila inactiva en una marca temporal para
no perder ninguna baja registrada.

Una auditoría posterior de la base de datos encontró una invariante del
modelo `User` que ninguna restricción expresaba: una cuenta con rol
profesional debe estar siempre vinculada a un profesional, y una cuenta con
rol administrador o de sistema nunca debe estarlo, pero la columna que
sostiene ese vínculo era simplemente anulable. La omisión no tenía todavía
consecuencia observable, dado que la gestión de usuarios no cuenta aún con
ningún endpoint de creación o edición más allá del sembrado inicial, pero
dejarla pendiente para el momento en que ese endpoint se construyera
arriesgaba perderla de vista. Se agregó una restricción `CHECK` que expresa
la invariante con una sola condición de igualdad, válida para los tres
roles a la vez: el rol profesional exige el vínculo, y los otros dos lo
prohíben. Al aplicar la restricción se descubrió que la propia rutina de
sembrado la infringía al retirar del roster a un profesional dado de baja,
pues desvinculaba la cuenta asociada sin degradar su rol; se corrigió
eliminando la cuenta en ese caso, ya que ningún otro rol corresponde a un
inicio de sesión cuyo profesional fue eliminado.

Una auditoría de código posterior, centrada esta vez en contrastar el
código de notificaciones, capa de IA, seguridad y aspectos legales contra
el documento de requisitos, señaló que el servicio de usuarios era la
única pieza del sistema que seguía consultando la base a través del
cliente de Prisma sin extender, en lugar de hacerlo a través de la
extensión de acotamiento por tenant descripta al comienzo de esta sección.
No existía una fuga real en ese momento —el único método que leía varios
usuarios a la vez recibía el identificador de la organización de su único
invocador, pasado a mano y correcto—, pero esa corrección dependía
enteramente de que ese invocador siguiera pasándolo bien, exactamente la
disciplina manual que la extensión se había construido para no requerir.
Un método nuevo que se agregara a ese servicio sin recordar filtrar por
organización habría expuesto usuarios y contraseñas cifradas de otras
organizaciones sin que ningún mecanismo lo impidiera, ni en tiempo de
desarrollo ni en tiempo de ejecución. Se migró el servicio al cliente
acotado por tenant, y de paso se retiró el parámetro de identificador de
organización que el único método de lectura múltiple recibía: una vez que
el filtro lo aplica la extensión a partir del contexto de la solicitud,
sostener además un parámetro explícito con el mismo propósito no aporta
nada y reabre la posibilidad de que ambos valores diverjan, que es
precisamente el riesgo que la migración buscaba cerrar.

Dos de los tres métodos del servicio, sin embargo, no pudieron migrarse:
ambos se invocan desde el inicio de sesión, antes de que exista un token
válido y, por lo tanto, antes de que haya una organización en el contexto
de la solicitud que la extensión pueda leer —intentarlo simplemente habría
provocado que la propia extensión rechazara la consulta—. Se los dejó
deliberadamente sobre el cliente sin extender, documentando en el código
por qué cada uno es seguro sin un filtro manual de todos modos: la
búsqueda por correo electrónico, porque esa columna es única en toda la
base y no solo dentro de una organización, de modo que no hay ninguna fila
de otra organización con la que pueda confundirse; y la verificación de si
el profesional vinculado a una cuenta sigue activo, porque el identificador
de profesional es una clave primaria única en toda la base y una clave
foránea compuesta ya vigente garantiza, a nivel de esquema, que el
profesional vinculado a una cuenta solo puede pertenecer a la misma
organización que esa cuenta. Esta excepción quedó incorporada al documento
de convenciones del repositorio como una categoría propia, distinta de las
que ya reconocía para el diseño de un modelo (pertenencia directa, hijo de
un padre acotado por tenant, vínculo entre dos padres acotados por tenant):
un método de servicio, no un modelo, puede justificar por sí mismo evitar
el cliente acotado, pero solo con el mismo tipo de argumento —qué otra
propiedad de la consulta ya limita el resultado a una única organización—
dejado por escrito.

La prueba de que un método nuevo hipotético queda automáticamente acotado
sin depender de que quien lo escriba recuerde filtrar ya existía, de forma
genérica para todo modelo con identificador de organización, en la
suite de extremo a extremo de la extensión de acotamiento: una consulta sin
ningún filtro explícito de organización, emitida a través del cliente
acotado, solo devuelve filas de la organización activa en el contexto. Se
sumó cobertura unitaria propia del servicio de usuarios, que verifica cuál
de los dos clientes usa cada método —y en particular que el método migrado
no recibe ni necesita ningún argumento de organización—, dejando la prueba
de aislamiento real, contra una base de datos de verdad, a la suite ya
existente.

Una tercera auditoría de código, esta vez contrastando el mismo documento
de requisitos contra la aplicación de sus propias convenciones internas,
encontró que la regla según la cual una entrada de auditoría nombra los
campos modificados y nunca sus valores —fijada al construir la traza
misma, más arriba en esta sección— se cumplía de forma desigual entre
servicios que realizan operaciones estructuralmente equivalentes. El
reemplazo completo de las obras sociales que acepta un profesional y el de
su grilla de horarios habituales son la misma operación —borrado y
recreación del vínculo completo— pero solo la segunda registraba la
cantidad de filas escritas; la primera guardaba la lista íntegra de
identificadores nuevos. La configuración del umbral de inactividad de
pacientes por tenant guardaba, junto con la clave modificada, el valor
numérico nuevo, cuando la clave ya identifica qué cambió sin necesidad del
valor. El alta, la edición y la baja de un feriado guardaban la fecha del
recurso en las tres operaciones, incluida la edición, donde la fecha ni
siquiera es el campo que cambia —solo la descripción lo es—, mientras que
la baja sí registraba correctamente, junto a esa fecha redundante, la
cantidad de turnos afectados por la liberación del día. Ninguna prueba ni
regla de análisis estático hacía cumplir la convención de forma
transversal, así que cada servicio la había seguido o no según el criterio
de quien lo escribió en su momento.

La corrección alineó los cuatro puntos señalados con el patrón ya
correcto, sin modificar la regla ni el servicio de auditoría que la
aplica: la sustitución de obras sociales pasó a registrar una cantidad,
igual que la de horarios; la configuración del umbral de inactividad dejó
de registrar el valor nuevo, conservando solo la clave; y las tres
operaciones sobre feriados se revisaron por separado en lugar de aplicarles
una corrección uniforme, porque cada una necesitaba algo distinto —el alta
no tenía ningún campo no sensible que registrar aparte del identificador
ya presente como entidad afectada, así que dejó de escribir `detail`; la
edición pasó a nombrar el campo que efectivamente cambia, siguiendo el
mismo patrón ya usado en el resto del código para actualizaciones
parciales; la baja conservó la cantidad de turnos afectados, ya un conteo
legítimo, y solo perdió la fecha redundante con el identificador de la
entidad.

Una auditoría de código multi-agente posterior, contrastando nuevamente el
código contra el documento de requisitos, señaló que ninguna ruta permitía
en realidad dar de alta el login de un profesional: el cifrado de
contraseñas solo aparecía en el script de siembra y en las pruebas, el
alta de un profesional creaba únicamente su registro sin ninguna cuenta
vinculada, y el controlador de usuarios exponía solo una lectura. El
hallazgo se marcó inicialmente como de prioridad baja y a confirmar, no
como un hueco a resolver, porque una revisión anterior del documento de
requisitos sugería que la administración de usuarios podía estar delegada
a un sistema de seguridad corporativo externo. Al revisar la revisión
vigente de ese documento se confirmó lo contrario: el "Módulo Seguridad –
Gestión de Roles de Usuarios" —perfiles, roles, facultades y usuarios,
estructurados dentro de la propia plataforma— pasó a figurar entre los
módulos que el sistema sí administra. Con esa confirmación, la ausencia de
una acción administrativa para dar de alta un login dejó de ser una
decisión de alcance pendiente de confirmar y pasó a resolverse como la
funcionalidad faltante que la auditoría había detectado, evitando que
poner en producción el login de un profesional nuevo siguiera dependiendo
de un acceso directo a la base de datos.

Se agregó una ruta de creación de usuarios, restringida al rol
administrador, que da de alta una cuenta de acceso para un profesional ya
existente —vinculándola a su identificador— o para otro administrador. El
rol solicitado se restringe a administrador o profesional; el rol
reservado para procesos internos queda excluido de esta vía, igual que ya
lo estaba del inicio de sesión manual. El identificador de profesional se
exige cuando el rol es profesional y se prohíbe en cualquier otro caso,
reproduciendo a nivel de aplicación la misma restricción que ya ataba
ambos campos en la base de datos. La verificación de que ese profesional
pertenece a la misma organización que quien hace la solicitud se resolvió
consultando directamente la tabla de profesionales a través del cliente
acotado por tenant, en lugar de delegarla al servicio de profesionales:
ese módulo ya depende del de usuarios —lo necesita para revocar tokens al
dar de baja a un profesional—, así que una dependencia en sentido inverso
habría cerrado un ciclo entre ambos. Tampoco se exigió que el profesional
estuviera activo para poder crear una cuenta a su nombre, porque esa
condición ya la aplica el inicio de sesión de forma independiente, sin que
exigirla de nuevo en el alta aporte una protección adicional. La
contraseña se cifra con el mismo mecanismo y factor de costo que usa el
resto del código, y un correo electrónico duplicado se tradujo en un
código de conflicto en lugar de una solicitud mal formada, con el mismo
criterio que ya distinguía, en el resto del sistema, una colisión de una
clave natural única —el documento de identidad de un paciente— de una
violación de unicidad que ocurre enteramente dentro de una única
solicitud.

Se consideró incorporar la creación de la cuenta directamente en el alta
del profesional, de modo que una única solicitud creara ambas cosas a la
vez. Se descartó porque el alta de un profesional y el alta de su cuenta
de acceso resultaron ser, en la práctica ya observada en el propio código
señalado por la auditoría, dos decisiones administrativas independientes
con su propio momento, sin que nada en el documento de requisitos ni en el
código existente sujetara la segunda a la primera.

La construcción del panel web de administración mostró que el ciclo de vida de
las cuentas estaba incompleto: podían crearse, pero no modificarse ni darse de
baja (TASK-232). Se incorporaron la edición del correo, el restablecimiento de
la contraseña, la baja y la reactivación, todas reservadas a un administrador y
registradas en la auditoría. Como el sistema no envía correo electrónico, se
descartó una recuperación autónoma de la contraseña: quien la olvida recurre a
un administrador, y cada usuario puede luego cambiar la propia confirmando la
actual. Esa confirmación también se exige a los administradores, dado que sin
ella una sesión robada bastaría para apropiarse de la cuenta. La baja se
resolvió como un borrado lógico, porque los registros de auditoría referencian
a la cuenta que los originó. Tanto la baja como el cambio de contraseña
revocan las sesiones abiertas mediante el mecanismo de versión del token ya
descripto. Se impidió además que un administrador se dé de baja a sí mismo, y
la operación se ejecuta en una transacción serializable, de modo que la
organización no pueda quedar sin ninguna cuenta administradora.

La misma revisión mostró que las reglas de funcionamiento guardadas como
configuración por inquilino no se podían consultar, y que sólo los meses de
inactividad podían modificarse sin editar la base de datos (TASK-244). Se
incorporaron una lectura y una edición parcial de los cuatro parámetros
vigentes (horas mínimas para cancelar, horas del recordatorio, edad mínima de
atención y meses de inactividad), reservadas a un administrador. Ambas
operaciones recorren una única lista que asocia cada campo con su clave de
configuración y su valor por defecto, de modo que ningún parámetro pueda
quedar legible pero no editable. La lectura informa el valor que el sistema
efectivamente aplica: pasa por el mismo control que usan los módulos que
consumen cada regla, por lo que una organización que nunca fijó un parámetro,
o que guarda un valor mal formado, ve el valor por defecto. Cada parámetro
admite un rango justificado. El del recordatorio, por ejemplo, se deriva de
las ventanas de los dos procesos programados, para que el recordatorio no
coincida con el pedido de confirmación del día anterior, un choque que ya
había obligado a corregir el valor por defecto. Un valor fuera de rango se
rechaza con un mensaje que nombra el campo, la unidad y los límites. Todas las
escrituras de un pedido y su registro de auditoría se confirman en una misma
transacción, y el registro nombra los campos modificados sin sus valores.
Como cada módulo lee la configuración en el momento de usarla, el cambio rige
desde la consulta siguiente sin reiniciar el servidor.

La misma revisión detectó que el token de acceso, de una hora de duración, no
se renovaba, por lo que la sesión se cortaba aunque el panel estuviera en uso
(TASK-246). Se incorporó una operación que, a partir de un token todavía
vigente, emite uno nuevo para la misma cuenta, organización y rol. Se descartó
un esquema de tokens de renovación guardados en el servidor, ya desestimado al
diseñar la revocación: como la renovación exige un token válido, pasa por el
mismo control de versión que cualquier otro pedido, de modo que una cuenta dada
de baja, con la contraseña cambiada o que cerró sesión no puede renovarla. El
token registra además el momento del ingreso, que cada renovación conserva, y
la sesión no se renueva una vez cumplida su duración máxima (doce horas por
defecto); ningún token renovado vence después de ese límite. La inactividad
sigue a cargo del panel, que renueva el token sólo si hubo actividad reciente
y mantiene su cierre tras treinta minutos sin uso; un token que nadie renueva
simplemente vence. Los tokens emitidos antes del cambio, que no registran el
momento del ingreso, cuentan la sesión desde su fecha de emisión, por lo que
los clientes existentes siguen funcionando.

## 4.2 Profesionales

El primer módulo de negocio construido sobre las fundaciones fue el de
Profesionales, y su punto de partida fue el modelado de las entidades de
dominio a partir del diagrama entidad-relación que actúa como fuente de
verdad de la base de datos. Se incorporaron al esquema cinco entidades: el
profesional, su especialidad, sus matrículas, sus horarios de atención y
sus ausencias. Esta primera tarea se acotó deliberadamente al esquema y su
migración, sin endpoints ni servicios, de modo que el modelo de datos
quedara estabilizado y verificado antes de construir sobre él la lógica de
gestión, la configuración de agenda y los filtros de asignación que
abordan las tareas siguientes de la fase.

El modelado reafirmó dos convenciones ya adoptadas en las fundaciones. La
primera es que las entidades y sus columnas se nombran en inglés, pese a
que el vocabulario de dominio del proyecto es el castellano de la clínica:
la traza de esa decisión es la migración temprana que renombró al inglés
los catálogos originalmente escritos en español, y las nuevas entidades se
sumaron a esa convención (`Specialty`, `Professional`, `License`,
`WorkingHour`, `Absence`). La segunda es el acotamiento por organización,
que aquí se aplicó de forma matizada: cuatro de las cinco entidades
declaran `organizationId` y quedan, por ese solo hecho, sujetas al
acotamiento automático de la extensión de Prisma; la matrícula, en cambio,
se dejó deliberadamente sin ese campo. La razón es que una matrícula nunca
se consulta de manera independiente sino como colección de un profesional
que ya está acotado por tenant, de modo que agregarle un `organizationId`
propio sería redundante y podría incluso introducir la posibilidad de una
inconsistencia entre el tenant de la matrícula y el de su profesional. El
aislamiento de la matrícula queda así garantizado por la relación, no por
un campo replicado.

Varias reglas del dominio se ubicaron conscientemente fuera del esquema.
El máximo de tres matrículas por profesional que fija el requisito se dejó
como validación de la capa de servicio y no como restricción de base de
datos, tanto porque el propio ticket lo sitúa allí como porque ese tope no
se deriva naturalmente de la combinación de tipos de matrícula posibles y
forzarlo en el esquema habría expresado la regla de forma artificiosa. Del
mismo modo, los atributos que otras tareas de la fase configuran más
adelante —la duración de la consulta y la franja horaria extra para
pacientes nuevos— se declararon opcionales, para que el alta de un
profesional no dependa de valores que todavía no se definen en esta etapa,
mientras que los indicadores de comportamiento recibieron valores por
defecto razonables. La baja de un profesional se modeló como lógica, a
través de un indicador de actividad, nunca como borrado físico, en línea
con el diagrama y con la necesidad de preservar la trazabilidad histórica.

La especialidad se modeló como un catálogo acotado por tenant, con nombre
de texto libre y unicidad por organización, replicando el patrón ya usado
para el catálogo de obras sociales. Se descartó representarla como un
enumerado cerrado —pese a que el diagrama menciona valores concretos—
porque ello fijaría en el esquema la nomenclatura de una organización
particular, en conflicto con el diseño para marca blanca que persigue el
sistema. Los horarios de atención, por su parte, guardan las horas de
inicio y fin como texto en formato de reloj de pared de veinticuatro
horas, sin fecha ni huso asociados; se prefirió esta representación al tipo
temporal nativo porque este último se expone como una fecha completa con un
día artificial, semántica engañosa para un horario recurrente semanal que
carece de fecha.

La verificación se concentró en los criterios de aceptación del modelo: que
la migración se aplicara sin dejar pendientes y que las relaciones fueran
utilizables de extremo a extremo. Una prueba de integración inserta un
profesional junto con su especialidad y sus matrículas y lo vuelve a leer,
comprobando que la clave foránea a la especialidad resuelve, que la
relación uno-a-muchos con las matrículas devuelve las filas esperadas y que
los valores por defecto se aplican. Otras dos pruebas confirman que el
acotamiento por tenant se extiende a las nuevas entidades: una consulta sin
organización en contexto es rechazada, y una organización no accede a los
profesionales de otra a través del cliente acotado.

Estabilizado el modelo de datos, se construyó sobre él la capa de negocio
del módulo: los servicios y los endpoints REST para el alta, la consulta, la
modificación y la baja lógica de profesionales, junto con la gestión de sus
matrículas. El módulo no reintroduce infraestructura propia sino que se
apoya en las fundaciones ya descritas: el cliente de datos acotado por
tenant, el registro de auditoría, los guards de autenticación y rol, y el
interceptor que propaga la organización del request. Cada mutación —alta,
edición, baja, y las operaciones sobre matrículas— deja su rastro en la
traza de auditoría, reutilizando el servicio existente sin acoplarse a su
implementación.

La decisión de diseño más relevante de esta etapa fue cómo expresar los tres
niveles de acceso que exige el módulo. Algunas operaciones son exclusivas
del rol administrativo (crear un profesional, darlo de baja); otras puede
ejercerlas también el propio profesional sobre su registro (editar sus
datos y sus matrículas); y las consultas quedan disponibles para cualquier
usuario autenticado del tenant, dado que el listado alimenta al chatbot. Los
dos primeros niveles se resolvieron de forma declarativa y complementaria:
el decorador de rol ya existente para las rutas exclusivas del administrador,
y un guard de propiedad nuevo para las rutas de tipo "administrador o
dueño", que compara el profesional asociado al usuario autenticado con el
profesional referido en la ruta y admite incondicionalmente al
administrador. Se prefirió un guard reutilizable antes que incrustar la
comprobación en cada método de servicio, porque la propiedad es una
preocupación de autorización transversal a varias rutas; centralizarla evita
repetir la lógica, la mantiene junto a la ruta que protege y la deja
verificable de forma aislada. Para que un mismo guard sirviera a la edición
del profesional y a las tres operaciones de matrículas, estas últimas se
modelaron como sub-recurso anidado bajo el profesional, exponiendo su
identificador con el mismo nombre de parámetro.

El tratamiento de las matrículas heredó la consecuencia de haberlas dejado,
en P1.1, sin identificador de organización propio: al no estar sujetas al
acotamiento automático, el servicio nunca las resuelve de forma aislada por
su identificador, sino que primero verifica —a través del servicio de
profesionales— que el profesional padre pertenece al tenant del request, y
solo entonces opera sobre la matrícula filtrando además por ese profesional.
El aislamiento se deriva así del profesional ya acotado, en coherencia con
el modelo. El tope de tres matrículas por profesional se validó en dos
planos que comparten una única constante: el DTO de alta, para las cargadas
en línea junto con el profesional, y el servicio, para el alta incremental,
que cuenta las existentes antes de insertar; superar el límite produce un
error de validación. Finalmente, las respuestas no devuelven la entidad de
persistencia en crudo sino que pasan por una función de presentación que
fija su forma y omite el identificador de organización, para que ese dato
interno no cruce la frontera de la interfaz; la definición de qué relaciones
se cargan se comparte entre las consultas y el tipo de la respuesta, de modo
que ambas no puedan divergir.

La verificación de esta capa se realizó atravesando la interfaz HTTP con
credenciales reales. Las pruebas end-to-end ejercitan el alta por el
administrador con matrículas en línea y su registro de auditoría, el rechazo
del alta a un rol no administrativo, el listado con nombre y matrículas, el
aislamiento por tenant —una organización recibe una respuesta de no
encontrado ante un profesional de otra—, la edición del propio registro por
su dueño y el rechazo al editar el de un tercero, el tope de matrículas y la
baja lógica exclusiva del administrador, que retira al profesional del
listado activo pero lo conserva en la base con su indicador de actividad en
falso. Una prueba unitaria adicional aísla la lógica del guard de propiedad.

Estabilizado el módulo de profesionales, se lo completó con dos capacidades
de su agenda: la grilla semanal de horarios de atención y la gestión de
ausencias. Ambas se modelaron como sub-recursos anidados bajo el profesional,
en coherencia con las matrículas, y reutilizan sin cambios el guard de
propiedad, el registro de auditoría y el anclaje en el profesional padre ya
descritos. Como las tablas de horario y ausencia se habían creado en el
modelado inicial, esta etapa aportó únicamente la capa de negocio sobre
ellas.

La grilla de horarios se gestiona mediante un reemplazo total e idempotente:
un único endpoint recibe el conjunto completo de bloques y sustituye con él
toda la grilla del profesional, borrando los bloques previos e insertando los
nuevos dentro de una misma transacción, de modo que un fallo no deje un
estado parcial y que reenviar el mismo contenido produzca siempre el mismo
resultado. Se prefirió este esquema de reemplazo frente a un alta y baja
individual de bloques porque coincide con la forma en que una interfaz de
agenda edita una grilla semanal y porque simplifica la validación de
solapamientos, que puede realizarse sobre el conjunto entrante completo sin
contrastarlo contra el estado ya persistido. Esa validación es una regla de
negocio y se ubicó en el servicio, no en el DTO: aprovechando que las horas
se guardan como texto de reloj de pared con cero a la izquierda —decisión
tomada en el modelado—, los bloques se comparan por orden de cadena sin
necesidad de convertirlos a un tipo temporal; se verifica que en cada bloque
el inicio preceda al fin y que, agrupados por día y ordenados por hora, dos
bloques del mismo día no se superpongan, admitiéndose como válidos los que
apenas se tocan para permitir modelar mañana y tarde contiguas. El DTO, por
su parte, solo valida el formato de cada hora. Una violación de cualquiera de
estas reglas produce un error de validación.

La gestión de ausencias —registro, consulta y cancelación— introdujo el
requisito de dejar preparado un punto de extensión: al registrarse una
ausencia debe emitirse un evento para que un módulo posterior dispare la
reasignación de los turnos afectados, sin que esa lógica de reasignación se
implemente todavía aquí. Para no acoplar el dominio de profesionales a ese
futuro consumidor, el evento se publica a través de un puerto de dominio
propio, análogo a los puertos de integración externa ya presentes: el
servicio de ausencias depende de una abstracción de publicación por
inyección y, tras persistir y auditar la ausencia, emite el evento con los
identificadores del profesional, del tenant y de la ausencia, y el rango de
fechas. El adaptador por defecto se limita a registrar la emisión, sin
exponer datos sensibles, y será sustituido más adelante por un suscriptor
real sin tocar este módulo. Se prefirió este puerto enfocado a incorporar un
bus de eventos genérico, porque el único evento que la fase necesita es el de
ausencia registrada y un contrato explícito y tipado resulta más claro, evita
sumar una dependencia y es coherente con el mecanismo de extensión que el
resto del sistema ya emplea. En línea con el requisito, registrar una
ausencia bloquea el período pero no altera la grilla de horarios habituales:
el servicio de ausencias nunca toca los horarios. La emisión del evento
representa el punto de extensión hacia la reasignación de turnos que
abordará un módulo posterior, y se dejó registrada como figura pendiente.

La autorización de estas dos capacidades reprodujo el criterio del ABM: la
consulta de la grilla y de las ausencias queda abierta a cualquier usuario
autenticado del tenant, porque alimentará a las capas de agenda y de chatbot,
mientras que el reemplazo de la grilla y el alta y la cancelación de
ausencias se restringen, con el mismo guard de propiedad reutilizado, al
propio profesional o al administrador. La verificación volvió a realizarse de
extremo a extremo sobre la interfaz HTTP, sustituyendo el puerto de eventos
por un doble que captura las publicaciones para comprobar su contenido. Las
pruebas ejercitan el reemplazo idempotente de la grilla, el rechazo de
bloques solapados, de un bloque con inicio no anterior al fin y de una hora
mal formada, la aceptación de bloques contiguos, el aislamiento por tenant y
el rechazo al modificar la grilla ajena; y, para las ausencias, el registro
con emisión y auditoría del evento, el rechazo de un rango de fechas
invertido sin emitir evento, la conservación de la grilla al registrar una
ausencia, el listado y la cancelación, y el rechazo al operar sobre otro
profesional.

El módulo se completó, por último, con la configuración que cada profesional
define para sí mismo, abordada en dos etapas sucesivas. La primera de ellas
introdujo la configuración de agenda: la duración de sus turnos y la franja
horaria extra destinada a la primera sesión de un paciente nuevo, que por ser
más larga ocupa dos turnos consecutivos. Dos de los campos involucrados —la duración de la consulta, en
minutos, y la franja extra, en horas— ya se habían declarado opcionales en el
modelado inicial, difiriendo su configuración a esta etapa; a ellos se sumó un
tercer atributo, ausente del diagrama entidad-relación original, que registra
dónde se ubica esa franja extra respecto de la agenda habitual. Este último se
incorporó como un enumerado nuevo con tres valores tomados literalmente de la
fuente de requisitos: la franja extra como primer turno del día, agregada antes
de la franja habitual; como último turno del día, agregada después; o dentro de
la franja habitual, ocupando dos turnos consecutivos de la agenda. Se lo modeló
en inglés y nullable, en coherencia con los demás enumerados de persistencia y
con los otros dos campos de configuración, dejando en comentarios del esquema el
mapeo de cada valor a su semántica en castellano. Es importante subrayar el
límite del alcance: esta etapa únicamente almacena la configuración; la lógica
que la aplica al generar los turnos de la agenda, el cupo de un paciente nuevo
por día y el aviso de la duración de la sesión al paciente corresponden a
módulos posteriores.

La edición de esta configuración se resolvió con un endpoint dedicado, separado
del que modifica los datos generales del profesional. Se prefirió esa
separación por cohesión —los datos identitarios y la configuración de agenda son
preocupaciones distintas, con validaciones propias—, pero, a diferencia de los
horarios y las ausencias, no se introdujo un controlador ni un servicio nuevos:
como la configuración son campos de la propia entidad profesional y no una
entidad aparte, el método se sumó al controlador y al servicio ya existentes,
reutilizando la verificación de pertenencia al tenant, el registro de auditoría
y el guard de propiedad. La operación respeta la semántica de una modificación
parcial: solo se escriben los campos presentes en la petición y los omitidos se
dejan intactos, de modo que un profesional pueda ajustar un único parámetro sin
reenviar el resto de su configuración. Las validaciones de los criterios de
aceptación —duración estrictamente positiva y franja extra no negativa, con el
cero admitido como ausencia de tiempo extra, y modalidad restringida a los tres
valores del enumerado— se ubicaron en el DTO por tratarse de restricciones de
forma sobre campos aislados, en coherencia con el criterio ya adoptado para
distinguir la validación de forma de la regla de negocio. La verificación
combinó una prueba unitaria del servicio, que aísla la persistencia de los tres
valores de modalidad y la semántica de modificación parcial con el cliente de
datos simulado, con pruebas end-to-end que ejercitan sobre la interfaz HTTP la
configuración y persistencia de las tres modalidades, el rechazo de una
duración no positiva, de una franja negativa, de una duración no entera y de una
modalidad desconocida, y las reglas de autorización y aislamiento por tenant ya
habituales en el módulo.

La segunda etapa incorporó los tres atributos de política que gobiernan a qué
pacientes atiende cada profesional y qué ocurre con sus turnos liberados: el
filtro de edad, que restringe la atención a personas adultas; el indicador de
apertura o cierre de la admisión de pacientes nuevos; y la modalidad de
reasignación de un turno cancelado, que puede ser automática —el sistema ofrece
la franja liberada a los pacientes en lista de espera según un orden de
prioridad— o manual —la franja queda reservada para que el profesional la
asigne—. A diferencia de la etapa anterior, esta no requirió modificar el
esquema de datos: los tres campos, junto con el enumerado de modalidad de
reasignación, se habían incorporado ya en el modelado inicial del módulo con sus
valores por defecto —sin filtro de edad, admisión abierta y reasignación
automática—, de modo que el modelo de persistencia ya reflejaba la fuente de
verdad y lo que restaba era habilitar su edición. El trabajo se concentró, por
tanto, íntegramente en la capa de entrada.

La decisión de diseño de esta etapa fue consolidar esos atributos en el endpoint
de configuración ya existente en lugar de exponer uno nuevo para la política de
admisión. Se prefirió la consolidación porque los tres campos son, igual que los
de agenda, atributos de la propia entidad profesional que su titular ajusta
desde la aplicación y que se rigen por el mismo criterio de acceso; abrir una
ruta por subconjunto temático de campos habría fragmentado una operación única
—el profesional ajusta su configuración— y obligado a duplicar el guard de
propiedad, el acotamiento por tenant y el registro de auditoría sin ganancia de
cohesión. Se mantuvo, en cambio, la separación ya establecida entre los datos
identitarios del profesional y su configuración, que continúan en endpoints
distintos. Las validaciones siguieron el criterio del módulo: los dos
indicadores se validan como booleanos y la modalidad como uno de los dos valores
de su enumerado, todo en el DTO por tratarse de restricciones de forma sobre
campos aislados.

La semántica de modificación parcial, ya adoptada en la etapa anterior, adquirió
aquí una relevancia adicional. Como el indicador de admisión de pacientes nuevos
tiene por defecto el valor verdadero, resulta imprescindible que un valor falso
explícito se distinga de la ausencia del campo en la petición: los campos no
enviados se propagan a la capa de persistencia como indefinidos, interpretados
como ausencia de cambio, mientras que los presentes se escriben con su valor. De
ese modo, cerrar la admisión de pacientes nuevos no obliga a reenviar la
duración de la consulta ni la franja extra, y no puede confundirse con no haber
enviado nada.

Cabe subrayar, como en la etapa precedente, el límite del alcance: esta etapa
únicamente persiste y expone la configuración. La validación de la edad del
paciente durante la conversación —que solicita documento y fecha de nacimiento
solo a quienes no están registrados y reutiliza la fecha ya almacenada para los
demás— y la lógica de reasignación que da sentido a cada modalidad, con las
ventanas de espera que cada una implica, corresponden a módulos posteriores.

La verificación incorporó, junto a las pruebas unitarias de persistencia de cada
modalidad y de los dos indicadores, y a las pruebas end-to-end de los criterios
de aceptación —modificación con filtro de edad activo, admisión cerrada y cada
modalidad de reasignación, rechazo de una modalidad desconocida y de valores no
booleanos, y las reglas de autorización y aislamiento ya habituales—, una prueba
específica para el requisito de que el cierre de la admisión surta efecto de
forma inmediata. Dado que la capa conversacional obtiene los profesionales
disponibles a través del listado del módulo antes de ofrecer turnos, la prueba
modifica el indicador y verifica que la lectura siguiente del listado ya lo
refleja, comprobando lo propio al reabrir la admisión; se traduce así un
requisito enunciado sobre el comportamiento de un módulo futuro en una garantía
verificable sobre la interfaz que ese módulo consumirá.

El módulo se cerró con dos tareas de consolidación: la carga de datos de
desarrollo que reproduce el plantel del piloto y el completamiento de la
cobertura de pruebas. La fuente de requisitos indica que la clínica cuenta
actualmente con cuatro psiquiatras y una psicóloga, y que no incorpora nuevos
profesionales con frecuencia; ese plantel es el que reproduce el sembrado de
datos, con cada profesional acompañado de su especialidad, sus dos matrículas
—provincial y profesional, tal como el chatbot las exhibe—, una grilla semanal
de horarios de atención y la configuración base completa de las dos etapas
anteriores. Todos los datos son ficticios y deliberadamente reconocibles como
tales, a la espera de que el cliente provea los reales. La configuración se
distribuyó de forma heterogénea a lo largo del plantel —duraciones de consulta
que reproducen los dos ejemplos de la fuente de requisitos, franjas extra de una
y dos horas, las tres modalidades de ubicación de esa franja, las dos
modalidades de reasignación, y profesionales con la admisión cerrada y con el
filtro de edad activo—, de modo que una base recién sembrada ejercite todas las
ramas que los módulos de agenda y de conversación deberán manejar, en lugar de
un único caso homogéneo que ocultaría errores en las ramas no representadas.

El requisito de idempotencia del sembrado se satisfizo con una garantía más
fuerte que la enunciada. No basta con que una segunda ejecución no duplique
filas: como ninguna de las entidades involucradas posee una clave de negocio
natural sobre la que insertar o actualizar, los identificadores deben fijarse
explícitamente, y al cambiar ese esquema de identificadores —situación que se
produjo en esta misma tarea— las filas de la versión anterior sobrevivirían
junto a las nuevas, duplicando la colección de cada profesional. Se optó por un
sembrado convergente: además de insertar o actualizar cada fila sobre un
identificador estable, se elimina todo lo que el sembrado creó antes y ya no
declara. El sembrado converge así siempre al mismo estado, incluso después de
que sus propios datos cambien.

Conviene dejar constancia de que esa convergencia se alcanzó en dos pasos, y que
el primero fue incompleto. La reconciliación se aplicó inicialmente solo a las
colecciones hijas de cada profesional, de modo que retirar a un profesional del
plantel declarado dejaba su registro activo en la base mientras sus matrículas y
horarios sí desaparecían: un profesional que la capa conversacional ofrecería
sin disponibilidad, resultado peor que el de no reconciliar nada. La revisión
posterior del módulo lo detectó y la corrección extendió la reconciliación a los
profesionales, acotándola al espacio de identificadores y al rango de secuencia
que el propio sembrado utiliza, para que un profesional creado a través de la
interfaz durante el desarrollo no resulte nunca eliminado. El episodio ilustra
un riesgo específico de la documentación técnica escrita junto con el código: la
afirmación de convergencia se redactó a partir de la intención del diseño y no
de su alcance efectivo, y sobrevivió sin ser cuestionada hasta que una revisión
independiente contrastó el texto con la implementación.
Los identificadores, por su parte, se derivan de un espacio de nombres por
entidad y un número de secuencia en lugar de enumerarse literalmente, decisión
que resultó necesaria al incorporar una grilla semanal de horarios por
profesional, cuyo volumen vuelve impracticable la enumeración explícita.

El completamiento de la cobertura se abordó relevando primero lo ya verificado.
Ese relevamiento mostró que la mayor parte de los casos enunciados —alta,
consulta, edición y baja lógica de profesionales, tope de matrículas,
aislamiento por tenant en la consulta individual y reglas de rol y propiedad— ya
estaba ejercitada desde la construcción de la capa de negocio del módulo, de
modo que se prefirió no duplicar pruebas equivalentes y concentrar el esfuerzo
en los huecos reales. Estos resultaron ser la edición y la eliminación de una
matrícula, el rechazo por falta de propiedad sobre las tres rutas de matrículas,
y el aislamiento por tenant del listado, complemento de la garantía ya
verificada sobre la consulta individual. La idempotencia del sembrado, en
cambio, se verificó manualmente y no mediante una prueba automatizada, dado que
ejecutarlo desde el conjunto de pruebas introduciría un efecto colateral sobre
la base de datos compartida que las demás pruebas —que crean sus propias
organizaciones aisladas— no controlan.

Una revisión integral del módulo, realizada una vez completadas sus tareas,
puso de manifiesto una decisión de diseño que convenía revisar. La consulta de
profesionales devolvía la especialidad y las matrículas, pero no la grilla de
horarios de atención, accesible únicamente a través de su sub-recurso dedicado.
Dado que el motor de agenda y la capa conversacional necesitan esa grilla para
determinar qué turnos ofrecer, la separación los habría obligado a consultar el
listado y luego, por cada profesional, su grilla, incurriendo en el patrón de
consulta conocido como N+1. Se optó por incorporar la grilla a la definición
compartida de las relaciones que acompañan al profesional, ordenada por día de
la semana y hora de inicio para que los consumidores puedan confiar en ese
orden. El criterio que sostiene la decisión es el volumen: la grilla es acotada
—unos pocos bloques semanales—, de modo que transportarla resulta más económico
que la consulta adicional que evita; el sub-recurso dedicado se conserva, pues
sigue siendo la vía para reemplazarla.

Esa corrección puso al descubierto una segunda, de naturaleza distinta. Los
servicios de los recursos anidados anclaban cada operación en el profesional
padre invocando el método que lo carga junto con todas sus relaciones, cuando
únicamente necesitaban la garantía de que existe y pertenece al tenant del
solicitante; las relaciones cargadas se descartaban. La ineficiencia era
tolerable mientras se limitaba a la especialidad y las matrículas, pero al
sumarse la grilla de horarios toda operación sobre una matrícula o una ausencia
habría pasado a cargarla sin usarla. Se introdujo entonces una verificación de
pertenencia liviana, con idéntica semántica de no encontrado pero sin cargar
relación alguna, y se la adoptó en los puntos donde la entidad completa no se
utilizaba. El episodio ilustra un riesgo propio del trabajo incremental: una
mejora local puede convertir una ineficiencia latente en un problema efectivo si
no se revisa el efecto conjunto sobre el resto del módulo.

Cerrado el módulo, se lo sometió a una revisión más exhaustiva, conducida por
varios revisores independientes con enfoques deliberadamente distintos: el
aislamiento entre organizaciones y la autorización, la conformidad con las
convenciones arquitectónicas declaradas, la correctitud funcional y la calidad de
las pruebas. El procedimiento resultó productivo precisamente por la diversidad
de enfoques: los defectos hallados no se solapan entre sí, y ninguno de ellos era
detectable desde la perspectiva de los demás.

El más grave era de validación de entrada. La biblioteca empleada para validar
los datos recibidos omite todas las restricciones de un campo cuando su valor es
nulo, y no únicamente cuando el campo está ausente; combinado con una tubería de
validación que descarta solo las propiedades no declaradas, ello permitía que un
campo enviado explícitamente en nulo atravesara la validación intacto y alcanzara
la capa de persistencia, que lo rechazaba contra una columna no nulable con un
error no controlado. Lo notable del caso es que la corrección no podía ser
uniforme: ese mismo comportamiento constituía la única vía por la que podía
restablecerse a nulo un parámetro de agenda ya configurado, capacidad que
funcionaba de manera accidental y no declarada. Suprimir el nulo de forma global
la habría eliminado sin que nada lo advirtiera. Se optó por obligar a cada campo
opcional a declarar explícitamente cuál de los dos casos representa —si admite el
nulo como instrucción de borrado o si debe rechazarlo—, con lo que una ambigüedad
del comportamiento por defecto se convirtió en una decisión visible en el código.

Dos invariantes que abarcan una lectura seguida de una escritura resultaron
además desprotegidos frente al acceso concurrente. El nivel de aislamiento
transaccional por omisión admite que dos peticiones simultáneas lean un estado
que autoriza la escritura y ambas escriban, produciendo un estado que ninguna de
las dos habría permitido individualmente. En el reemplazo de la grilla semanal
ello persistía la unión de dos grillas, solapada, que es justamente lo que la
validación de solapamientos existe para impedir; en el tope de matrículas,
permitía superar el máximo. Ambos se resolvieron elevando el aislamiento de la
transacción a serializable, de modo que la operación perdedora se aborta y el
conflicto se informa explícitamente en lugar de corromper los datos en silencio.
En la misma línea, las entradas de la traza de auditoría se escribían fuera de la
transacción de la mutación que documentan, de manera que un fallo posterior a la
confirmación del cambio dejaba ese cambio sin registrar —y, tratándose de
eliminaciones, sin posibilidad de reconstruir su autoría—. Dado que la traza
responde a una obligación legal, se incorporó el registro a la misma transacción
que la mutación.

La revisión alcanzó también a la documentación. Se constató que la separación en
capas de dominio, aplicación e infraestructura que declaraban las convenciones
del repositorio no la implementa ningún módulo del sistema: el directorio
destinado al dominio contiene únicamente puertos de integración y el de
infraestructura únicamente sus adaptadores. La porción del patrón que sí se
aplica de manera consistente es la de puertos y adaptadores en los límites de
integración externa, que es donde aporta valor efectivo. Se resolvió corregir el
documento antes que reestructurar el código: con una única tecnología de
persistencia y sin previsión de sustituirla, introducir entidades de dominio y
sus conversores constituiría costo sin beneficio, mientras que un documento de
convenciones que describe una realidad inexistente induce a desatenderlo por
completo, incluidas las prescripciones que sí resultan críticas, como el
acotamiento por organización de toda consulta.

El hallazgo funcionalmente más grave, sin embargo, afectaba a las ausencias, y
resulta ilustrativo de cómo una decisión de modelado aparentemente inocua puede
anular una funcionalidad completa. Las fechas de la ausencia se habían modelado
como marcas temporales, de modo que una ausencia de un solo día se almacenaba
con el mismo instante como inicio y como fin: un intervalo de longitud nula. Un
consumidor que preguntara si un turno cae dentro de ese intervalo no bloquearía
ninguno, con lo que el profesional declaraba un día libre y su agenda permanecía
intacta. A ello se sumaba que, por corresponder la clínica a la zona horaria
UTC-3, toda fecha se representaba un día antes de la declarada.

La corrección consistió en aplicar a las ausencias el mismo criterio que el
propio sistema ya había adoptado para los horarios de atención, y por idéntica
razón: una ausencia es un hecho de calendario, no un instante. Las fechas pasaron
a expresarse como días de calendario inclusivos, almacenados sin hora ni zona
horaria, de manera que una ausencia de un día bloquea efectivamente ese día. Se
descartó la alternativa de normalizar las marcas temporales al comienzo y al fin
del día en la zona horaria de la clínica, por requerir aritmética de husos
horarios y dejar el valor expuesto a la misma clase de error. La coherencia con
la convención previa no es casual: ambos casos son valores de reloj o de
calendario tal como los lee la institución, y el proyecto ya había aprendido, al
modelar los horarios, que atarles un instante introduce una precisión que el
dominio no posee y una ambigüedad que sí padece.

Al redactar las pruebas de esa corrección se descubrió un defecto adicional que
ninguna de las revisiones había anticipado: la validación del formato de fecha
verificaba la forma de la cadena pero no la existencia del día, de modo que una
fecha imposible como el 31 de febrero superaba la validación y la conversión
posterior la desplazaba en silencio al 3 de marzo, registrando un día que el
solicitante nunca había pedido. La observación es metodológicamente relevante:
la prueba escrita para verificar una corrección terminó revelando un defecto
distinto y preexistente, lo que refuerza el valor de acompañar cada corrección
con su verificación automatizada antes que confiar en la inspección del código.

Antes de avanzar hacia los módulos posteriores se sometió el código ya construido
a una revisión sistemática, contrastándolo desde varios ángulos independientes
—el modelo de datos, la conformidad funcional con la especificación, y la calidad,
la seguridad y la concurrencia del código— contra las fuentes de verdad del proyecto
y contra los tres pilares del modelo de datos. La revisión confirmó que el esquema
satisface la integridad, la normalización y las relaciones lógicas sin cambios
estructurales, y produjo un conjunto acotado de correcciones de comportamiento y de
contrato en el módulo de Profesionales, cada una acompañada de su verificación
automatizada. La primera unifica el tratamiento de la fecha de confirmación de la
incorporación del profesional con el del resto de las fechas de calendario del
sistema: se la había modelado como un instante con marca temporal, lo que reintroduce
el desplazamiento de un día en la zona horaria de la clínica que la convención de
fechas del proyecto evita, de modo que se la llevó al tipo fecha sin hora, con la misma
validación de día existente y la misma conversión canalizada por el único módulo
autorizado a cruzar esa frontera. La conversión de una fecha de calendario opcional y
anulable se encapsuló, además, en una función que preserva la distinción entre el valor
ausente —que no modifica la columna— y el nulo —que la limpia—, una diferencia que la
expresión ingenua de conversión colapsaría, dejando de ser posible borrar la fecha.

La segunda corrección extiende al alta de ausencias la misma disciplina de concurrencia
ya adoptada para el reemplazo de la grilla de horarios. La verificación de que una
ausencia no se solapa con otra ya registrada es un invariante de lectura seguida de
escritura que corría bajo el nivel de aislamiento por defecto, de modo que dos altas
concurrentes con rangos solapados podían verificar cada una la ausencia de conflicto
antes de que la otra confirmara, y ambas persistir; se elevó la operación al nivel de
aislamiento serializable, con la verificación de solapamiento dentro de la misma
transacción que la inserción, de manera que la transacción perdedora de la carrera aborta
y se traduce en una respuesta de conflicto en lugar de una corrupción silenciosa. La
misma revisión motivó una tercera corrección menor —acotar la franja horaria extra para
pacientes nuevos a un máximo de dos horas, en correspondencia con los valores que la
especificación ejemplifica— y una cuarta, transversal al almacén de configuración por
inquilino, donde la secuencia de buscar y luego crear un parámetro se reemplazó por una
única operación atómica de alta-o-actualización sobre la restricción de unicidad de la
clave, eliminando un fallo interno que dos escrituras concurrentes de una misma clave
nueva podían provocar. Estas correcciones se acompañaron de pruebas de concurrencia que
someten cada invariante a una carrera real y afirman su estado final consistente —una
sola grilla, una sola ausencia por período, nunca más de tres matrículas— antes que un
desenlace temporalmente determinista, dado que cuál transacción gana la carrera depende
del planificador y no del comportamiento que se prueba.

Una revisión posterior, ya al cierre de la etapa, completó la configuración de agenda
del profesional con un dato que hasta entonces faltaba y reconsideró la cota fijada más
arriba. La especificación distingue dos parámetros que la configuración inicial colapsaba
en uno solo: la cadencia con que se abren los turnos en la agenda —cada cuánto tiempo hay
un horario ofrecible— y la duración de la sesión, que es la información que el asistente
comunica al paciente al confirmar el turno. Colapsarlos impedía expresar el propio ejemplo
de la fuente de verdad —atención cada una hora con sesiones de cuarenta y cinco minutos—,
por lo que se agregó la cadencia como un dato propio de cada profesional, distinto de la
duración, nulo hasta que se configura y destinado a alimentar la futura generación de
agenda. En cuanto a la franja horaria extra para pacientes nuevos, la cota de dos horas
introducida por la revisión anterior se revisó a la baja de exigencia: la especificación
enumera esos valores a modo de ejemplo y deja la magnitud abierta, de modo que el límite
dejó de interpretarse como una regla de negocio y pasó a ser una cota amplia de contención.
La misma revisión unificó una definición duplicada de la representación de una obra social,
que existía por partida doble en la capa de presentación de Profesionales y en la de Obras
Sociales, importándola desde su lugar canónico para que ambas vistas no puedan divergir.

Un ajuste posterior retiró por completo la fecha de confirmación de la incorporación del
profesional, cuyo tratamiento como día de calendario se describió más arriba. El campo se
almacenaba y se devolvía en la respuesta, pero ninguna regla de negocio llegó a consumirlo,
de modo que se lo eliminó del esquema, de los objetos de transferencia y de la respuesta,
por no aportar función alguna en el estado actual del sistema; la disciplina de fechas de
calendario que aquel tratamiento ilustra sigue vigente para el resto de las fechas del
dominio —ausencias, fecha de nacimiento del paciente—, sólo que ya no se aplica a un campo
que dejó de existir. La representación de la baja lógica del profesional, por su parte, pasó
a la marca temporal anulable descripta en 4.1, común a profesionales y pacientes.

Una revisión posterior, ya con el motor de turnos en desarrollo, encontró una
inconsistencia entre P1.1/P1.2 y el criterio de aceptación del chatbot que da
origen a la entidad matrícula: la fuente de verdad exige que el asistente pueda
mostrar "sus dos matrículas" de un profesional, pero el ABM nunca había exigido
un mínimo, de modo que un profesional podía quedar sin matrícula alguna o con
varias del mismo tipo. La corrección se limitó deliberadamente a un único punto
de escritura en lugar de exigir el mínimo en toda alta o edición del
profesional: la aceptación de pacientes nuevos —el indicador que P1.5 agregó a
la configuración y que el asistente conversacional consulta antes de ofrecer un
profesional— no puede activarse, ni permanecer activa tras una edición de esa
configuración, si el profesional no cuenta con al menos una matrícula
provincial y una nacional. Exigir el mínimo en el alta misma se descartó
porque contradice el propio diseño de P1.2, que permite cargar las matrículas
de forma incremental después de crear el profesional, y porque habría exigido
adaptar la numerosa batería de pruebas de otros módulos que crean un
profesional sin matrículas por no ser su objeto de prueba y dependen del valor
por defecto del indicador. Por la misma razón se dejó deliberadamente sin
cerrar un resquicio simétrico: nada impide retirarle a un profesional que ya
acepta pacientes nuevos la matrícula que lo habilitaba, lo que lo dejaría por
debajo del mínimo sin que ninguna verificación lo advierta; cerrarlo habría
exigido extender la misma condición a la edición y a la baja de matrículas, y
esa extensión resultó incompatible con una prueba preexistente que edita la
única matrícula de un profesional para cambiarle el tipo, ajena por completo a
este invariante. La inconsistencia queda documentada como una limitación
conocida en lugar de resuelta a costa de una prueba que no la motivó. Por
tratarse, igual que el tope de tres matrículas, de un invariante de lectura
seguida de escritura —se cuentan las matrículas vigentes y solo entonces se
permite activar el indicador—, la verificación se incorporó a una transacción
con aislamiento serializable, de modo que una eliminación de matrícula
concurrente con la activación no pueda dejar pasar a ambas.

Una última revisión, ya cerrada la fase, encontró que la matrícula carecía de
toda restricción de unicidad: nada impedía cargar dos veces la misma
combinación de tipo y número para un mismo profesional, un dato redundante
sin significado adicional que el mínimo introducido por la corrección
anterior no llegaba a cubrir, por regir sobre la cantidad y no sobre el
contenido de las matrículas. La corrección agregó una restricción de
unicidad compuesta por profesional, tipo y número al esquema, en reemplazo
del índice simple preexistente sobre el profesional —al que la nueva
restricción ya sirve de cobertura, por compartir su columna inicial—, y
tradujo la violación de esa restricción a un error de validación legible en
los dos puntos de escritura del servicio de matrículas, en lugar de dejar
propagarse el error interno de la base de datos. Se prefirió tratar la
violación como un error de validación antes que como un conflicto de
concurrencia, a diferencia del criterio ya adoptado para otras restricciones
de unicidad del sistema: no se trata de dos escrituras que compiten por un
recurso todavía inexistente, sino de una entrada rechazada por ser
redundante con datos que ya existen y son perfectamente visibles para quien
la envía. La restricción, al ser una propiedad de la base de datos y no una
verificación de la capa de servicio, protege por igual el alta y la edición
de una matrícula sin necesitar el aislamiento serializable que otros
invariantes de lectura seguida de escritura de este módulo sí requirieron.

Una revisión de paridad entre módulos, ya avanzado el desarrollo del motor de
turnos, notó que la baja lógica del profesional carecía de camino de vuelta:
el módulo de Pacientes, descrito en 4.3, expone desde su propia auditoría de
código un punto de acceso de reactivación que anula la marca temporal de baja,
mientras que un profesional desactivado por API solo podía recuperarse
accediendo directamente a la base de datos. La corrección agregó el punto de
acceso simétrico, replicando el mismo método de servicio del módulo de
Pacientes: reservado al rol administrativo, envuelto en una transacción única
que anula la marca de baja y dentro de la misma escritura deja su rastro en la
traza de auditoría. A diferencia de la baja, que en este módulo revoca además
los tokens de sesión vigentes del profesional para que uno ya desactivado no
conserve acceso de escritura hasta el vencimiento natural de su credencial
—una decisión de seguridad descrita más arriba en esta sección—, la
reactivación no restituye ningún token: se trató la readmisión como una nueva
decisión de autorización y no como la reversión exacta de la baja, de modo que
el profesional reactivado simplemente vuelve a iniciar sesión. La verificación
reutilizó la misma composición de pruebas end-to-end que el resto del módulo:
el rechazo del punto de acceso a un rol no administrativo, la reactivación
exitosa por el administrador con el profesional de vuelta en el listado activo
y su marca de baja anulada en la base, y el aislamiento por tenant ante el
intento de un administrador de otra organización.

Una auditoría automatizada del código contra las fuentes de verdad, corrida
tras cerrarse la reactivación, encontró que el método de verificación de
pertenencia al inquilino que ancla los recursos anidados del profesional
—sus matrículas, sus horarios de atención, sus ausencias, las obras
sociales que acepta— era también el que usaban, fuera de este módulo, el
cálculo de disponibilidad y la reserva de turnos, y que ninguno de esos
puntos filtraba la marca de baja lógica introducida más arriba en esta
sección: solo el listado de profesionales activos y el inicio de sesión la
respetaban en todo el sistema. La consecuencia observable era que un
profesional recién desvinculado seguía teniendo una agenda plenamente
operable —se le podía consultar disponibilidad y reservarle turnos nuevos—
pese a que la baja debía haberlo retirado de circulación. La corrección no
se limitó a agregar el filtro faltante en el método único, porque ese mismo
método es el que usa la reactivación descripta en el párrafo anterior para
encontrar al profesional que necesita reactivar: filtrar ahí la baja habría
dejado a la reactivación sin poder hallar su propio objeto. Se introdujo en
cambio un segundo método de verificación, que agrega el filtro de baja al
ya existente, y se reservó su uso a los puntos que representan un
compromiso nuevo contra el profesional —la disponibilidad, la reserva y la
reorganización de turnos, la incorporación a una lista de espera, la
vinculación de un paciente nuevo, y la totalidad de las operaciones de
matrículas, horarios, ausencias y obras sociales, que el propio hallazgo
señaló como igualmente desprotegidas—, mientras que las lecturas de un
historial ya comprometido, como el listado de turnos o de una lista de
espera ya existente, se dejaron sobre el método original: un administrador
conserva la posibilidad de revisar lo ya ocurrido con un profesional después
de desvincularlo, de la misma manera en que su ficha completa sigue siendo
consultable.

Dos auditorías automatizadas independientes, corridas contra las mismas
fuentes de verdad, coincidieron en un mismo hallazgo sobre la edición
general del profesional: la entrada de auditoría que ese método deja no
registraba qué campos había cambiado la petición, a diferencia del resto
del sistema —la edición de un paciente, la edición del vínculo entre un
paciente y un profesional, el importador de pacientes y, dentro de este
mismo capítulo, la edición de un feriado—, que ya construye ese detalle a
partir de la utilidad compartida `changedFields`. Dos ediciones distintas
sobre el mismo profesional, por ejemplo cerrar la aceptación de pacientes
nuevos frente a cambiar el filtro de edad, dejaban entradas idénticas e
indistinguibles entre sí. La corrección conectó el método al mismo
mecanismo compartido, sin escribir lógica nueva, replicando la forma en
que ya lo hace la edición del feriado por ser la más cercana en el código
existente: el cálculo de los campos cambiados se pasa directamente al
detalle de la llamada de auditoría dentro de la misma transacción. El
otro método de escritura del módulo, la edición de la configuración de
agenda y admisión, quedó deliberadamente fuera de esta corrección pese a
compartir una carencia parecida —su propio detalle distingue que se trató
de un cambio de configuración pero tampoco nombra el campo puntual—,
porque ninguna de las dos auditorías lo señaló y extender el alcance sin
un hallazgo propio habría sido una corrección no solicitada.

La misma auditoría automatizada que originó el hallazgo anterior encontró
también que la restricción de unicidad de la matrícula, introducida más
arriba en esta sección, solo estaba traducida a un error legible en los dos
puntos de escritura del servicio dedicado a matrículas —el alta y la edición
incremental sobre un profesional ya existente—, no en el alta del propio
profesional, que admite una lista inicial de matrículas dentro del mismo
cuerpo de la petición. Dos matrículas repetidas en esa lista inicial chocaban
igual contra la restricción, pero al no estar envuelta esa escritura en
particular, el error crudo de la base de datos se propagaba como un `500`
interno en lugar del `400` que la misma violación ya recibía por el otro
camino. La corrección extrajo el chequeo —hasta entonces un método privado
del servicio de matrículas— a una función compartida sin estado, y envolvió
también la transacción de alta del profesional con el mismo patrón. La
extracción, y no la reutilización directa del servicio de matrículas, fue
necesaria porque ese servicio depende del de profesionales para anclar cada
operación al profesional propietario: hacerlo depender también en sentido
inverso habría cerrado un ciclo entre ambos. Se mantuvo el mismo criterio ya
adoptado para la restricción —un `400` y no un `409`, por tratarse de una
entrada redundante y no de una concurrencia entre escrituras—, de modo que
los dos caminos de alta de una matrícula, incremental e inline, respondieran
igual ante la misma violación.

El catálogo de especialidades, del que depende todo profesional, solo podía
cargarse hasta entonces desde la base de datos, por lo que una clínica nueva no
tenía forma de registrar a su primer profesional desde la interfaz (TASK-232).
Se incorporaron su consulta, abierta a cualquier usuario autenticado, y su
alta, edición y baja, reservadas a un administrador. Se siguió el diseño del
catálogo de obras sociales, con la diferencia de que las especialidades
pertenecen a cada organización. La baja de una especialidad en uso la rechaza
la propia restricción referencial de la base de datos, que se informa como un
conflicto.

La reactivación de un profesional dado de baja, por su parte, estaba disponible
pero resultaba inalcanzable desde el panel, porque el listado devolvía
únicamente los activos (TASK-242). Se le incorporó un filtro de estado que
permite consultar los dados de baja, reservado a un administrador por ser quien
puede reactivarlos. El chatbot mantuvo su consulta propia, que no admite ese
filtro, de modo que un profesional dado de baja no pueda ofrecerse a un paciente.

## 4.3 Pacientes

El segundo módulo de negocio siguió el mismo criterio de apertura que el
anterior: antes de construir la gestión, se estabilizó el modelo de datos. Se
incorporaron al esquema cuatro entidades tomadas del diagrama entidad-relación
y del documento de especificación de requisitos: el paciente, el vínculo entre
un paciente y cada profesional que lo atiende, el consentimiento de tratamiento
de datos y la solicitud de receta. La tarea se acotó nuevamente al esquema y su
migración, sin endpoints ni servicios, que corresponden a las tareas siguientes
de la fase.

La primera decisión de modelado atiende a un requisito explícito: el sistema
identifica al paciente por su número de documento. La unicidad se declaró, sin
embargo, sobre el par formado por la organización y el documento, y no sobre el
documento solo. En un sistema diseñado para marca blanca la misma persona puede
ser paciente de dos organizaciones distintas, y cada una debe poder mantener su
propio registro; una unicidad global habría hecho que el alta en una impidiera
el alta en la otra, convirtiendo una coincidencia legítima en un conflicto.

La segunda atiende a la ubicación de los datos que varían según quién observe
al paciente. El diagrama sitúa en la tabla de vínculo la prioridad, las
observaciones de uso interno, el correo, el contacto de emergencia, el
indicador de primera sesión, el tipo de paciente y la fecha de última consulta,
y esa ubicación se respetó porque expresa un hecho del dominio y no una
comodidad de implementación: una misma persona puede ser paciente nuevo para un
profesional y recurrente para otro, con prioridad y observaciones distintas en
cada caso. Alojar esos campos en el paciente habría obligado a elegir
arbitrariamente cuál de las descripciones prevalece.

La tercera obligó a precisar la regla de normalización que el proyecto había
adoptado en la revisión del modelo de datos, según la cual el identificador de
organización no se replica en ninguna entidad alcanzable a través de un padre
que ya lo posee. El vínculo entre paciente y profesional no tiene un padre sino
dos, ambos acotados por organización, y ese caso no estaba contemplado. El
criterio adoptado es que la columna se conserva cuando restringe algo que
ningún padre determina por sí solo. Con un único padre la columna es una
réplica pura y se omite, como en el consentimiento. Con dos padres, en cambio,
esa única columna es lo que obliga a que ambos pertenezcan a la misma
organización, restricción que ningún par de claves foráneas independientes
puede expresar; y, al ser leída por las dos claves foráneas compuestas en cada
escritura, tampoco puede divergir de ninguno de los dos padres, que era
precisamente el riesgo invocado para prohibir la réplica. La base de datos
rechaza así por sí misma el estado en que un paciente de una organización
aparece tratado por un profesional de otra, sin depender de que cada camino de
servicio recuerde verificarlo.

El mismo razonamiento se aplicó a la solicitud de receta, con una consecuencia
que se aparta de la letra del diagrama. Éste dibuja dos claves foráneas
independientes, hacia el paciente y hacia el profesional; se optó en cambio por
una única clave foránea compuesta contra el vínculo, que resuelve a la vez tres
cuestiones que las dos flechas dejaban abiertas: que ambas filas pertenezcan a
una organización, que pertenezcan a la misma, y que el paciente esté
efectivamente en tratamiento con el profesional a quien pide la receta, que es
el único caso que los requisitos describen. Como efecto derivado, la solicitud
no necesita identificador de organización propio, porque el del vínculo al que
apunta lo determina.

El consentimiento de tratamiento de datos, exigido por la Ley 25.326, se modeló
como una tabla de solo agregado: carece de columna de última modificación, y una
revocación se registra como una fila nueva en lugar de editar la anterior, de
modo que el historial de qué se aceptó y cuándo permanece íntegro. La marca
temporal del consentimiento se mantuvo en esta instancia separada de la de
creación de la fila, con el propósito de admitir consentimientos firmados en
papel sin falsear la fecha del acto; la tarea que implementó el comportamiento
del consentimiento revisó esa previsión y la revirtió, según se detalla más
adelante en esta misma subsección.

La tarea salda además una deuda que el propio esquema venía declarando. La traza
de auditoría reservaba desde su creación una columna para referenciar al
paciente, que hasta ahora era un identificador sin clave foránea porque la tabla
destino no existía; al existir, se la convirtió en clave foránea compuesta real.
La elección del comportamiento ante el borrado del paciente resultó
significativa: una clave foránea compuesta no admite anular la referencia,
porque anularía también el identificador de organización, que es no nulable, y
propagar el borrado destruiría la traza que documenta lo actuado sobre ese
paciente. Se optó por restringirlo, con la consecuencia deliberada de que un
paciente con historial de auditoría no puede eliminarse físicamente. Lejos de
constituir una limitación, ésa es la forma adecuada para datos de salud bajo la
norma citada: un pedido de supresión se atiende anonimizando el registro del
paciente, mientras la traza que acredita que la supresión ocurrió debe
sobrevivirle.

Por último, el carácter obligatorio de cada campo se decidió por la realidad del
dato y no por su deseabilidad. Sólo el documento, el nombre y el apellido son
obligatorios; la clave tributaria, la fecha de nacimiento y el teléfono celular
se declararon opcionales porque la migración de pacientes preexistentes
importará registros que hoy viven en planillas de cálculo y en papel, donde esos
datos suelen faltar. La exigencia de documento, fecha de nacimiento y contacto
de emergencia que fijan los requisitos es una regla del flujo de reserva de
turnos, no una razón para rechazar un registro histórico incompleto. La edad,
que los requisitos enumeran entre los datos filiatorios, no se almacena sino que
se deriva de la fecha de nacimiento, de modo que no puede quedar desactualizada.
Las fechas de nacimiento y de última consulta se modelaron como fechas de
calendario, sin hora ni huso horario, siguiendo la convención adoptada para las
ausencias, mientras que el consentimiento y la solicitud de receta se modelaron
como instantes, porque la norma se interesa por el momento del consentimiento y
porque los requisitos restringen el pedido de recetas al horario laboral, donde
la hora del día forma parte del hecho.

La verificación se realizó mediante pruebas de integración contra la instancia
local de PostgreSQL, planteadas de modo que cada garantía declarada en el
esquema quede demostrada como restricción efectiva de la base de datos y no como
intención documentada. Se comprueba el rechazo de un documento repetido dentro
de una organización junto con su admisión en otra, la independencia de las
observaciones y la prioridad entre dos vínculos del mismo paciente, el rechazo
del vínculo que cruza organizaciones reclamando la organización de cualquiera de
los dos lados, el rechazo de una solicitud de receta dirigida a un profesional
que no trata al paciente, el carácter acumulativo del historial de
consentimientos y la propagación en cascada del borrado del paciente sobre sus
entidades dependientes. El diagrama entidad-relación acotado a este subdominio
queda pendiente de incorporación como figura.

Estabilizado el modelo, la tarea siguiente construyó sobre él la gestión
propiamente dicha: el alta, la modificación, la baja y la consulta de pacientes,
la búsqueda por número de documento dentro de la organización, la administración
del vínculo con cada profesional tratante y un punto de consulta que responde
las dos reglas que los requisitos imponen antes de reservar un turno. El módulo
expone los datos que el flujo de reserva necesitará; la conversación que los
usará pertenece a fases posteriores.

La baja exigió una columna que el diagrama no contempla. Los requisitos piden
que sea lógica, y el diagrama no asigna al paciente ningún atributo de ciclo de
vida, de modo que se agregó una marca de estado activo con el mismo criterio ya
aplicado al profesional. La alternativa de eliminar la fila resultaba inviable
por dos razones convergentes, y ambas provienen del propio esquema: los vínculos
de tratamiento y los consentimientos se eliminarían en cascada, y la traza de
auditoría restringe por sí misma el borrado de un paciente que menciona. El
esquema, en otras palabras, ya había decidido que un paciente no se elimina; la
columna se limita a darle al módulo la forma de expresarlo. La reactivación se
resolvió como una modificación ordinaria de esa marca y no como un alta nueva,
porque un paciente que regresa tras años es la misma persona con el mismo
historial, y un alta chocaría además con la unicidad del documento.

La construcción del módulo obligó, además, a revisar una ubicación heredada del
diagrama entidad-relación. El contacto de emergencia y el correo electrónico
estaban modelados en el vínculo paciente-profesional, tal como el diagrama los
dibuja, y la tarea anterior los había respetado por fidelidad a esa fuente. Al
implementar la gestión se hizo evidente que la ubicación era incorrecta: se trata
de datos de la persona, que el propio documento de requisitos enumera entre los
datos de contacto del paciente y que una reserva exige con independencia del
profesional con quien sea. Sostener una copia por profesional tratante dejaba la
pregunta por el contacto de emergencia de un paciente con tantas respuestas
posibles como profesionales lo atendieran, y sin ninguna regla para elegir entre
ellas —exactamente el defecto que las restantes decisiones de modelado se habían
ocupado de evitar—. Ambos campos se trasladaron a la entidad Paciente mediante
una migración que copia los valores existentes antes de eliminar las columnas,
conservando, cuando hay varios vínculos con dato cargado, el del vínculo
modificado más recientemente. En el vínculo permanece únicamente aquello que sí
varía según quién observe al paciente: la prioridad que ese profesional asigna,
sus observaciones de uso interno, el tipo de paciente que es para él, el
indicador de primera sesión y la fecha de la última consulta. La divergencia
respecto del diagrama es deliberada y queda documentada como tal, tanto en el
esquema como en la bitácora de la tarea.

Como consecuencia de ese traslado, los tres datos que los requisitos exigen para
reservar —documento, fecha de nacimiento y contacto de emergencia— son atributos
del paciente y se validan en un único lugar, el alta. Sus columnas siguen
admitiendo nulos para que la migración de registros preexistentes pueda importar
legajos incompletos: la obligatoriedad reside en el contrato del endpoint
interactivo y no en la columna, asimetría que se documentó de forma explícita
para que no se interprete como un descuido. La vinculación con un profesional
queda entonces identificada por completo por la dirección del recurso, sin
cuerpo obligatorio.

La vinculación de un paciente con un profesional se definió como idempotente. El
vínculo queda identificado por completo por la dirección del recurso, y quien
más necesita esa operación, el asistente conversacional que toma una reserva, no
puede saber de antemano si el paciente ya estaba vinculado. Bajo la lectura
estricta del verbo de creación, ese desconocimiento obligaría a consultar antes
de vincular y a tratar el conflicto como caso corriente, siendo que para un
paciente recurrente es precisamente la situación normal. Una segunda invocación,
por tanto, no falla: aplica lo que el cuerpo haya traído y devuelve el vínculo
existente, respondiendo con el código de éxito ordinario en lugar del de
creación, porque la respuesta describe el estado del vínculo y no afirma haberlo
creado en esa invocación. El indicador de primera sesión conserva el valor por
defecto de la columna al crearse y no se altera al repetir la operación: ese
valor por defecto es, precisamente, la regla según la cual el sistema debe
validar si es la primera vez que el paciente se atiende con ese profesional, y
reafirmarlo desde el servicio le daría un segundo lugar desde el cual divergir.
La traza de auditoría sí distingue creación de actualización, de modo que la
diferencia que la respuesta deliberadamente no expone no se pierde.

El plazo de un año tras el cual el sistema solicita al paciente la actualización
de sus datos de contacto se trató como configuración de la organización y no
como una constante del código, en continuidad con el criterio de reglas de
negocio como datos adoptado en las fases anteriores. Se optó por una única clave
de configuración, aun cuando gobierna dos reglas distintas —la actualización de
datos y la reclasificación del paciente como nuevo, esta última correspondiente
a la tarea siguiente—, porque dos claves independientes admitirían valores
divergentes y producirían un paciente al que se le piden datos actualizados
mientras se lo sigue tratando como recurrente. Un valor configurado que no sea un
número entero positivo se descarta en favor del valor por defecto, dado que la
configuración se almacena como documento JSON y ninguna otra verificación se
interpone entre un error de tipeo y una fecha de corte carente de sentido.

La fila con el valor por defecto se crea mediante una migración de datos y no
únicamente en el seed, distinción que resultó relevante y que quedó incorporada
como convención del proyecto. El seed es dato de desarrollo y del piloto, y no se
ejecuta en un entorno real: una regla sembrada sólo allí existiría en producción
exclusivamente como constante del código, y la fila que un operador buscaría en
la tabla de configuración no estaría. La migración la inserta para toda
organización existente, el seed cubre las que se creen con posterioridad y el
servicio conserva el mismo valor como respaldo cuando la fila falta; los tres
caminos leen una única constante, de modo que no pueden discrepar entre sí.
Ninguno de ellos sobrescribe un valor ya modificado por la clínica: ambos
mecanismos de alta son idempotentes y respetan la decisión registrada.

La visibilidad de los datos incorporó una restricción más estrecha que la de
organización. Sobre el aislamiento por organización, que el sistema ya garantiza
en toda consulta, se añadió que el rol profesional alcance únicamente a los
pacientes con los que tiene vínculo de tratamiento. La restricción se
implementó como filtro del camino de lectura y no como verificación posterior,
de modo que un paciente que el profesional no atiende resulta indistinguible de
uno inexistente: responder que el acceso está prohibido confirmaría que el
registro existe, lo que constituye ya una revelación. Del mismo modo, cuando dos
profesionales comparten un paciente, cada uno recibe solamente su propio
vínculo, puesto que la prioridad, el contacto y —cuando la tarea correspondiente
las incorpore— las observaciones de uso interno son juicio de ese profesional y
no del colega; el personal administrativo, en cambio, sigue viendo el legajo
completo.

Toda mutación se audita dentro de la misma transacción que la produce y con la
referencia real al paciente que la clave foránea agregada en la tarea anterior
hizo posible, de modo que una consulta de cumplimiento pueda establecer qué se
hizo sobre un paciente sin interpretar identificadores genéricos. El detalle de
una modificación enumera qué campos cambiaron y nunca su contenido, porque el
contenido es dato personal y la traza no es el lugar donde deba replicarse. La
implementación reveló un matiz digno de mención: enumerar las claves del objeto
recibido no produce esa lista, porque la biblioteca de transformación instancia
todas las propiedades declaradas en el tipo, de modo que una modificación de un
único campo generaba una entrada que declaraba haber cambiado todos. Una traza
que sobredeclara cambios es peor que una sin detalle, ya que es contra ella que
se audita; la corrección se factorizó en una función propia con su prueba
unitaria y la regla se incorporó a las convenciones del repositorio.

La tarea aprovechó además para consolidar tres piezas que se repetían. La
conversión entre fechas de calendario y los valores que la biblioteca de acceso
a datos expone, que vivía dentro del servicio de ausencias, se extrajo a un
único lugar y se amplió con el desplazamiento por meses —ajustado al último día
del mes destino, para que un año antes del 31 de marzo sea el 28 o el 29 de
febrero y no el 3 de marzo— y con el cálculo de edad a partir de la fecha de
nacimiento. La verificación de que un profesional actúa sobre su propio registro
se generalizó para leer el identificador del parámetro de ruta que cada ruta
declare, ya que en este módulo el parámetro principal designa al paciente. Y la
validación de identificadores contra el catálogo de obras sociales se centralizó
en el servicio del catálogo, del que ahora dependen tanto el módulo de
profesionales, que registra cuáles acepta cada uno, como el de pacientes, que
registra cuál cubre a cada paciente.

La verificación se realizó nuevamente por la capa HTTP, con credenciales reales
de cada rol, cubriendo el ciclo completo de gestión, el rechazo con error de
validación de cada dato obligatorio ausente o mal formado, el conflicto ante un
documento repetido dentro de la organización junto con su admisión en otra, la
independencia de los vínculos de un mismo paciente con dos profesionales, el
alcance de cada rol sobre los datos, la obediencia al umbral de inactividad
configurado y la baja lógica con su recuperación posterior. Se incluyó
deliberadamente una prueba de que las observaciones de uso interno no aparecen
en ninguna respuesta del módulo, para que la restricción de acceso que la tarea
correspondiente diseñará no quede anticipadamente vulnerada. El mapa de
endpoints del módulo con sus permisos por rol queda pendiente de incorporación
como figura.

La tarea siguiente incorporó las reglas que gobiernan el vínculo entre paciente
y profesional: la clasificación del paciente como nuevo o recurrente, el
registro de su última consulta y la consulta de la prioridad que el profesional
mantiene. Las columnas correspondientes ya existían desde la primera tarea de la
fase, de modo que lo aportado aquí es la lógica y no el esquema. Los requisitos
establecen que un paciente es nuevo en su primera sesión con un profesional
determinado y pasa a recurrente una vez completada, que si deja de concurrir por
más de un año vuelve a marcarse como nuevo, y que la prioridad la define y carga
el profesional para que el motor de turnos la consuma al reasignar.

La reclasificación por inactividad se resolvió como evaluación en la lectura y
no mediante un proceso programado periódico, según indican las fuentes. Sobre
esa base quedaba abierta una segunda decisión: si la reclasificación debía
además escribirse en la base o recalcularse en cada lectura sin tocar la fila. Se
optó por escribirla. Calcularla sin persistirla dejaría la columna almacenada en
desacuerdo permanente con lo que los puntos de consulta informan, de modo que
cualquier lector ajeno a esos puntos —una consulta directa a la tabla, un
informe, el propio motor de turnos— observaría un valor que el sistema ya
considera caduco. La escritura se realiza mediante una única sentencia que nombra
exactamente los vínculos leídos, y no con una condición general sobre la tabla,
para que la lectura de un paciente no altere en silencio filas que quien
consulta nunca solicitó.

La regla misma se ubicó en una función pura, aislada del acceso a datos, y el
servicio que la rodea se limita a resolver las fechas que necesita y a persistir
lo que decide. La separación responde a la naturaleza de lo que debe validarse:
un límite entre dos días del calendario se comprueba mejor sin base de datos,
mientras que las consecuencias que ninguna función pura puede exhibir —que la
regla efectivamente se ejecute al leer, que la reclasificación quede escrita y
que todos los puntos de consulta coincidan— se verifican por separado mediante
pruebas de integración.

El límite temporal exigió una decisión explícita, por discrepancia entre las
fuentes. El documento de requisitos habla de "más de un año", expresión que en
sentido estricto excluye el aniversario exacto, mientras que el criterio de
aceptación de la tarea sitúa la reclasificación a los trescientos sesenta y
cinco días cumplidos; la tarea anterior, además, había implementado el mismo
umbral para la solicitud de actualización de datos con el límite excluyente. Se
adoptó el límite inclusivo para ambas reglas, unificándolas en una única función
compartida. El criterio que ordenó la elección fue la consistencia: los
requisitos enuncian las dos reglas con la misma frase, de manera que dos
comparaciones separadas por un día producirían un paciente considerado nuevo al
que sin embargo no se le solicitan datos actualizados, precisamente la clase de
divergencia silenciosa que el diseño del esquema se había ocupado de evitar. El
costo asumido es un desplazamiento de un día en el comportamiento previamente
entregado, que se juzgó preferible a sostener dos versiones de una misma regla.

El registro de la última consulta se definió como monótono: una sesión antigua
cargada con posterioridad no retrasa la fecha almacenada, puesto que el dato
existe para responder cuánto hace que el paciente no concurre y una carga tardía
no vuelve más lejana la última asistencia. La condición se expresó dentro de la
propia sentencia de actualización y no como comparación previa en el servicio,
dado que leer el valor y decidir después permitiría que dos turnos completados de
forma concurrente leyeran ambos la fecha anterior y que el último en escribir la
retrasara, patrón de lectura seguida de escritura que el nivel de aislamiento
predeterminado no protege.

Completar la primera sesión determina dos hechos simultáneos: que el paciente
deja de ser nuevo para ese profesional y que su primera sesión deja de estar
pendiente. Se resolvió escribir ambos campos en el mismo momento, en lugar de
diferir el segundo a la fase de turnos como preveía una anotación previa, porque
un indicador de primera sesión activo junto a un paciente ya recurrente
constituye un estado internamente contradictorio, y porque de ese indicador
dependerá el cálculo de la duración del turno: la primera sesión ocupa dos turnos
consecutivos, de modo que un valor caduco no sería un detalle cosmético sino una
agenda mal calculada. Ambos campos se escriben sin condicionarlos a la fecha,
porque registrar una sesión antigua sigue constituyendo constancia de
asistencia; si esa sesión resulta anterior al umbral, la regla de inactividad la
reclasifica en la lectura siguiente, de manera que ambas reglas se componen en
lugar de contradecirse.

El registro de la consulta se expuso como servicio interno y no como operación
del contrato HTTP. La única evidencia de asistencia que el sistema posee es un
turno que pasó a completado, y admitir la carga directa de la fecha equivaldría
a aceptar una afirmación sobre asistencia que ningún turno respalda. El servicio
admite que quien lo invoca le entregue la transacción en curso, de modo que un
turno confirmado como completado y una consulta nunca registrada no puedan
ocurrir por separado. Se optó por una dependencia directa entre módulos y no por
un puerto con su adaptador, en aplicación del criterio ya fijado: los puertos
existen para las integraciones externas y para los casos en que el módulo
productor no debe conocer a su consumidor, mientras que aquí la dirección es la
inversa —el módulo de turnos depende del de pacientes, que ya existe—, de modo
que no hay nada que invertir y un puerto sólo agregaría indirección.

El diagrama de estados del tipo de paciente, con las transiciones que lo
gobiernan, queda pendiente de incorporación como figura.

La última tarea de la fase incorporó el consentimiento del paciente para el
tratamiento de sus datos personales, exigido por la Ley 25.326. La entidad ya
existía desde la primera tarea, de modo que lo aportado aquí es su
comportamiento: el registro de la aceptación con fecha y hora, la consulta de si
está otorgada y desde cuándo, y un servicio interno de verificación que la capa
conversacional consultará antes de tomar una reserva. Los requisitos enuncian la
regla en una sola frase —el sistema guarda el consentimiento con fecha y hora y
solo lo solicita si no se registró previamente su aceptación—, de la que se
desprenden las dos propiedades que la implementación debía garantizar: que quede
constancia temporal del acto y que no se vuelva a pedir una vez otorgado.

El registro se definió idempotente, con el mismo razonamiento aplicado a la
vinculación con un profesional: quien más necesita la operación es el asistente
conversacional en medio de una conversación, que no puede saber si el paciente
aceptó meses atrás, y volver a preguntárselo es precisamente lo que la regla
prohíbe. Una segunda invocación devuelve entonces el consentimiento existente sin
agregar una fila y responde con el código de éxito ordinario, ya que la respuesta
describe el estado del consentimiento y no afirma haberlo creado. Consultar y
registrar comparten así una única forma de respuesta.

Impedir la duplicación exigió una decisión sobre concurrencia. Comprobar que no
existe aceptación previa e insertar a continuación es una lectura seguida de
escritura, que el nivel de aislamiento predeterminado no protege. La solución
habitual —una restricción de unicidad que la base rechazara— resultaba
inaplicable: la tabla es de solo agregado por diseño y debe admitir una segunda
fila cuando la fase de cumplimiento incorpore la revocación, de modo que la
restricción impediría aquello para lo cual la tabla fue concebida. Se recurrió
por tanto al mecanismo ya adoptado en el proyecto para esta clase de invariante,
ejecutando comprobación e inserción en una única transacción serializable, de
manera que la invocación perdedora reintente sobre la rama idempotente.

La marca temporal se tomó del reloj del sistema y el punto de acceso no admite
cuerpo alguno. Aceptar una fecha informada por el cliente equivaldría a admitir
una afirmación sobre cuándo se prestó el consentimiento sin respaldo, siendo este
el registro que la clínica exhibiría ante un organismo de control.

Este punto obligó además a revisar una decisión de la primera tarea de la fase.
La entidad se había modelado con dos marcas temporales, la del acto y la de
creación de la fila, previendo un consentimiento firmado en papel e incorporado
con posterioridad conservando su fecha real. Consultada la clínica, se estableció
que ese caso no existe: todo paciente, tanto los ya registrados como los nuevos,
presta el consentimiento a través del asistente conversacional. Desaparecido el
único escenario que las distinguía, ambas columnas sólo podían contener el mismo
valor, y una segunda copia de un instante es una copia que puede discrepar sin
que consulta alguna lo advierta, que es el mismo argumento con el que el esquema
rechaza replicar el identificador de organización. Se eliminó en consecuencia una
de las dos mediante una migración —sin pérdida de información, puesto que por
construcción ambas contenían el mismo valor—, junto con el índice que la usaba.
Se conservó la marca de creación de la fila, que es la que todas las demás
entidades ya llevan y cuyo valor por defecto proviene del reloj de la base de
datos; la alternativa de conservar la columna con nombre de dominio propio, por
su trazabilidad al diagrama entidad-relación, se descartó porque el alta de la
fila es el momento del consentimiento y un nombre distinto para el mismo instante
sólo agrega vocabulario, mientras que el término del diagrama se preserva como
comentario del glosario sobre la columna. El episodio ilustra un
criterio que el proyecto viene sosteniendo: una columna se conserva mientras
exista algo que sólo ella pueda expresar, y se elimina apenas ese algo deja de
existir, aun cuando conservarla parezca inofensivo.

Como la tabla es de solo agregado, el estado del consentimiento no es una
bandera sino la entrada más reciente, obtenida ordenando por la fecha del acto,
ordenamiento que el índice existente resuelve. Esa derivación se ubicó en un
único lugar, del que también lee el servicio de verificación en lugar de
recalcularla, de modo que la respuesta que ve el cliente y la compuerta que
consultará el asistente conversacional no puedan discrepar sobre qué significa
que el consentimiento esté aceptado. Aunque la revocación corresponde a la fase
de cumplimiento y quedó fuera de alcance, la lógica no supone que la última
entrada sea siempre una aceptación: si lo último registrado fuese una
revocación, el estado informado es la ausencia de consentimiento y una nueva
aceptación se registra como acto nuevo.

El recurso se modeló en singular, con una única dirección y sin entradas
direccionables individualmente, puesto que lo que un cliente pregunta es siempre
si el paciente consiente y desde cuándo; exponer el identificador de cada fila
habría sugerido operaciones de modificación o borrado incompatibles con una
tabla de solo agregado. Los permisos se repartieron según de quién es el acto:
registran el personal administrativo y el proceso automatizado, que es donde el
paciente efectivamente lo presta, y se excluyó al rol profesional, porque el
consentimiento es acto del paciente y el clínico no tiene nada que declarar en su
nombre; la consulta, en cambio, queda abierta a todos los roles bajo la
restricción ya vigente en el módulo, de manera que un profesional alcanza
únicamente el consentimiento de los pacientes que atiende y para los demás
obtiene la misma respuesta que para un paciente inexistente.

Al no llevar el consentimiento identificador de organización —por tratarse de
una entidad con un único padre que ya lo determina—, ninguna fila se alcanza por
su identificador y toda operación se ancla en el paciente. El camino de lectura
requería además la restricción por profesional tratante, que la verificación
existente no aplicaba, de modo que se incorporó una segunda verificación junto a
la anterior y se extrajo a un método común la consulta y el mensaje de error que
ambas comparten, dejando como única diferencia entre ellas el filtro de alcance.

El diagrama de secuencia del consentimiento, con la verificación previa, la
solicitud únicamente ante la ausencia de registro y el comportamiento
idempotente ante una aceptación ya existente, queda pendiente de incorporación
como figura.

La última tarea del módulo abordó el campo de observaciones de la relación de
tratamiento, que los requisitos describen como de uso interno y de manejo
exclusivo del profesional: sólo él lo carga y lo visualiza, no se utiliza en la
conversación con el asistente y no se revela nunca al paciente. El campo ya
existía en el modelo, incorporado con las entidades del módulo; lo que esta
tarea debía construir era la restricción de acceso, y la dificultad no estaba en
impedir una lectura sino en impedir todas las que el sistema ya ofrecía, presentes
y futuras, sobre una relación que se devuelve anidada en cada consulta de
paciente.

La restricción se resolvió, en consecuencia, en la propia forma en que se lee la
relación y no en el momento de responder. Hasta entonces las consultas
recuperaban la fila completa y la función de presentación decidía qué campos
exponer, de modo que la única barrera entre la observación y una respuesta era
el cuidado de quien escribiera cada presentador; un campo agregado por descuido a
esa función, o un presentador nuevo, habrían bastado para publicarla. Se pasó
entonces a enumerar explícitamente las columnas que cada lectura recupera, y la
enumeración compartida por todos los caminos del módulo no incluye las
observaciones. El efecto es doble: la columna no se trae siquiera desde la base
de datos en ninguna consulta general, y el tipo que el compilador deriva de esa
enumeración carece de la propiedad, de manera que ningún presentador puede
reenviarla aunque se lo proponga. Una segunda enumeración, definida como
extensión de la primera para que ambas no puedan divergir en los campos que
comparten, agrega la observación y la utilizan únicamente los dos caminos
autorizados a verla. La alternativa —seguir recuperando la fila entera y omitir
el campo al presentar— se descartó por ser exactamente la disciplina manual que
el requisito no puede permitirse.

Sobre esa base, la autorización quedó expresada en el enrutamiento. El proyecto
ya contaba con una comprobación que permite al personal administrativo actuar
sobre cualquier profesional y al profesional únicamente sobre sí mismo, que es la
regla adecuada para los datos que la administración legítimamente gestiona en su
nombre. Las observaciones exigen una regla más estrecha, en la que ni siquiera el
rol administrativo queda exento, por lo que se incorporó una segunda comprobación
que sólo admite al profesional nombrado en la dirección del recurso. Ambas
comparten todo salvo esa exención, de modo que se extrajo la parte común a una
clase base y cada una declara únicamente si el rol administrativo la evade; así,
la comprobación estricta no puede perder ninguna de las cautelas que la otra ya
tenía —entre ellas la de denegar cuando falta el identificador, que es el modo de
fallo obligatorio en una comprobación de acceso—. La comparación de identificadores
que ambas realizan se extrajo también a una función propia, que es hoy el único
lugar donde el sistema decide si dos identificadores designan al mismo
profesional.

La escritura se expuso como un subrecurso de la relación, con su propio cuerpo de
solicitud, y no como un campo más del punto de acceso que edita la prioridad.
Separarlos es precisamente lo que permite protegerlos de manera distinta: el
personal administrativo mantiene la prioridad de cualquier relación y queda
excluido de las observaciones, sin que ningún servicio deba recordar ignorar un
campo que le fue entregado. La validación por lista blanca ya vigente descarta
además el campo si se lo intenta introducir por el punto de acceso permitido, lo
que quedó verificado por una prueba. La lectura, en cambio, no recibió una
dirección propia: la relación ya se consulta por su dirección natural, y allí se
resolvió que la observación acompañe la respuesta únicamente cuando quien
consulta es el profesional de esa relación, mientras que el personal
administrativo obtiene la misma relación sin el campo. Se evaluó publicar
también una lectura específica del subrecurso y se descartó, por constituir un
segundo lugar donde la misma restricción podría implementarse mal.

La traza de auditoría se sujetó a la regla ya vigente en el proyecto, según la
cual una entrada nombra los campos modificados y nunca sus valores. Aquí esa
regla deja de ser una convención de higiene para volverse parte de la
restricción: registrar el contenido escrito trasladaría a la tabla de auditoría
—consultada con fines de rendición de cuentas— exactamente aquello que la tarea
mantiene fuera de toda respuesta. La escritura del campo y su entrada de
auditoría comparten transacción con el resto de las ediciones de la relación,
para lo cual se factorizó el envoltorio común que ambas operaciones repetían.

Las pruebas se orientaron a demostrar la ausencia del campo tanto como su
presencia: que el profesional de la relación lo escribe y lo recupera, que otro
profesional, el personal administrativo y el proceso automatizado reciben un
rechazo por falta de permisos, y que ninguna de las respuestas generales del
módulo —el detalle del paciente, su listado, la vinculación con un profesional y
la edición de la prioridad— contiene el valor almacenado, verificado buscándolo
en la respuesta serializada completa y no sólo en los campos esperados.

Una revisión posterior del esquema, ya con el motor de turnos construido y
consumiendo este campo, encontró que la prioridad —hasta entonces un entero
libre entre 1 y 999 que el profesional cargaba a mano, sin una escala
definida— excedía lo que el algoritmo de reasignación por prioridad
realmente necesitaba: distinguir quién tiene prioridad sobre quién, no un
ranking numérico fino. Se la convirtió en un enumerado de cuatro niveles
(bajo, medio, alto y urgente), nulo con el mismo significado de "sin
prioridad asignada" que antes tenía el entero ausente. El desempate entre
dos pacientes del mismo nivel pasó a depender enteramente del orden de la
lista de espera y de la fecha de creación del registro correspondiente, ya
que un enumerado de cuatro valores no admite, dentro de un mismo nivel, el
desempate más fino que sí permitía el rango numérico anterior.

La última tarea de la fase atendió el requisito de carga de pacientes
preexistentes, cuyos registros la clínica conserva hoy en planillas de cálculo y,
en algunos casos, únicamente en papel. La particularidad de esta funcionalidad no
está en la escritura sobre la base, que reutiliza las entidades ya construidas,
sino en la naturaleza de su entrada: es el único punto de acceso del sistema cuyo
cuerpo de solicitud es un archivo y no un documento estructurado, y ese archivo lo
escribió una persona a lo largo de años, de manera que un archivo sin ninguna fila
defectuosa no existe. De allí la decisión que gobierna todo el diseño: la
importación es parcial por naturaleza, intenta todas las filas, persiste las
válidas y responde con un informe que enumera las rechazadas indicando el número
de fila, el campo y el motivo. Una carga de todo o nada habría significado que la
clínica no puede migrar hasta que la planilla sea perfecta, es decir, que no puede
migrar.

La identidad de una fila se hizo coincidir con la que el modelo de datos ya
declaraba para un paciente: su número de documento dentro de la organización. La
importación resulta así idempotente, y ejecutar dos veces el mismo archivo
actualiza los mismos registros en lugar de duplicarlos. Esa propiedad no es un
refinamiento sino la condición que vuelve seguro el ciclo natural de trabajo
—cargar, leer el informe, corregir en la planilla las filas señaladas y volver a
cargarla entera—, y se complementó con una segunda regla: sólo se escriben las
celdas que el archivo trae. Una celda vacía significa ausencia de información y
nunca orden de borrar, porque la planilla es una fotografía incompleta del pasado
y no la verdad sobre el presente; por la misma razón la marca de baja lógica queda
enteramente fuera del alcance de la importación, ya que un archivo que enumera a
todos los pacientes que la clínica alguna vez atendió no constituye un pedido de
dar de alta nuevamente a quienes fueron dados de baja.

La lectura del archivo se separó del dominio y quedó como componente común: recibe
la carga, resuelve el formato por la extensión —el tipo declarado en la solicitud
varía según el cliente y el software instalado, y no identifica nada de manera
confiable— y devuelve un encabezado normalizado junto con filas de texto numeradas
tal como las numera la aplicación de planillas, de modo que un error pueda
señalarse por la fila que la persona verá al abrir su archivo. Esa capa no sabe
nada de pacientes; qué significa cada columna y qué valores son admisibles
pertenece a quien pidió el archivo. Dos decisiones de detalle merecen mención por
tratarse de errores frecuentes en este tipo de funcionalidad. La primera es que
toda celda es texto y sigue siéndolo hasta que un cuerpo de solicitud la juzgue:
una planilla no tiene tipos, y una conversión automática transforma un documento
escrito con cero inicial en un número que pierde ese cero, y una fecha en un
instante situado en la zona horaria del servidor; la única excepción es la celda
con formato de fecha, que se convierte a día calendario por el mismo módulo con
que el proyecto realiza todos sus cruces entre instante y día. La segunda es que
el separador se detecta en lugar de suponerse, contando candidatos fuera de las
comillas en la primera fila: un archivo exportado desde una hoja de cálculo con
configuración regional en español está separado por punto y coma, y suponer la
coma habría significado rechazar justamente el archivo que la funcionalidad existe
para leer.

Las columnas se reconocen por un catálogo de nombres alternativos, sobre
encabezados normalizados a minúsculas y sin acentos ni puntuación, de manera que
una misma columna se identifique cualquiera sea la forma en que la clínica la
escribió. La coincidencia es del nombre completo y no de una parte, para que
"nombre completo" no sea leído como el nombre de pila, y una columna que el
sistema no modela —un importe, una anotación administrativa— se ignora en lugar de
provocar un rechazo, porque toda planilla real trae algunas. La obra social y el
profesional llegan por nombre, nunca por identificador interno, y se resuelven
contra la base; cuando un nombre no coincide con ninguno, o coincide con más de
uno, se informa como error de la fila en lugar de adivinar, ya que dos
profesionales homónimos son una posibilidad real y elegir entre ellos adosaría la
historia de un paciente al profesional equivocado. La resolución incluye
deliberadamente a los profesionales dados de baja, porque una planilla es historia
y un paciente atendido durante años por alguien que ya no trabaja en la clínica no
dejó de haber sido atendido por esa persona.

La validación de cada fila se apoyó en los mismos validadores del alta
interactiva, que hasta entonces cada cuerpo de solicitud del módulo declaraba por
separado; se extrajeron a un módulo común que hoy comparten el alta, la edición,
la búsqueda y la importación, de modo que un valor que la importación acepta es
uno que el alta habría aceptado también. La única asimetría es deliberada y va en
sentido contrario: la importación exige menos campos obligatorios, porque la fecha
de nacimiento y el contacto de emergencia son requisitos de la reserva de un turno
y no del registro de una persona, y rechazar por ellos dejaría fuera del sistema a
los pacientes más antiguos de la clínica. El punto de acceso que informa qué datos
le faltan a un paciente, construido en una tarea anterior de esta misma fase, es
lo que después señala esa carencia cuando el paciente vuelve a atenderse. La
validación se invoca de forma explícita sobre cada fila en lugar de delegarse en
la tubería global, porque su resultado no debe ser un rechazo de la solicitud sino
una entrada del informe, y se emite una entrada por campo y no una por restricción
incumplida, ya que tres líneas sobre una misma celda producen un informe que hay
que filtrar antes de poder leerlo. Se admitió además la fecha escrita en orden
día-mes-año, que es la forma usual en el país, con la precaución de no reparar en
silencio ningún otro valor: lo que no responde a esa forma pasa intacto al
validador, que lo rechaza e informa la fila. Esa tolerancia quedó confinada a las
planillas, mientras la interfaz de programación conserva un formato único, porque
un cliente se escribe una vez contra un contrato y una planilla la escribe una
persona.

Cada fila se aplica dentro de su propia transacción, de manera que el fallo de una
no deshaga las anteriores y que, dentro de ella, la escritura del paciente, el
vínculo con su profesional y las entradas de auditoría se confirmen como una
unidad. El requisito de marcar como recurrentes a los pacientes importados que
tengan historial de consultas se resolvió reutilizando el método que ya traducía
una asistencia en un tipo de paciente, una marca de primera sesión y una fecha,
escrito para el momento en que un turno se completa; la fecha de última consulta
que trae la planilla es ese historial, y reutilizar el método evita que la regla
tenga un segundo lugar donde divergir. Esa reutilización obligó a una
reorganización menor de los servicios de la relación paciente–profesional: tanto
ese método como el que crea el vínculo comprobaban la pertenencia del paciente
sobre el cliente exterior a la transacción, comprobación que fallaría sobre un
paciente recién creado dentro de la transacción de la importación y todavía sin
confirmar, de modo que en cada uno se separó el trabajo transaccional de las
comprobaciones previas, quedando el método público como punto de entrada de las
rutas y el trabajo disponible para un llamador que ya estableció ambos extremos.
La fecha de última consulta queda así escrita únicamente por dos caminos: el turno
completado y esta migración.

El punto de acceso se reservó al rol administrativo. Cargar una planilla es
trabajo administrativo que se realiza una vez durante la migración, con una
persona leyendo el informe que devuelve; el proceso automatizado que atiende la
conversación registra pacientes de a uno por el punto de acceso ya existente, y un
profesional queda excluido por la misma razón por la que no da de alta pacientes y
porque una importación escribe sobre toda la organización y no sólo sobre los
suyos. Los registros se cargan bajo la organización del usuario autenticado, de
modo que la misma planilla puede importarse de forma independiente en
organizaciones distintas. Las entradas de auditoría, además de nombrar los campos
escritos y nunca sus valores, indican que la escritura provino de una
importación: un registro cargado desde una planilla y uno escrito por una persona
responden de manera distinta ante una consulta de rendición de cuentas, y la traza
es donde esa distinción debe sobrevivir.

El cierre del módulo agregó los datos de ejemplo del catálogo de obras sociales y
verificó la cobertura de pruebas de todo el subdominio, sin cambios de esquema. El
seed del inquilino del piloto crea las obras sociales de ejemplo, entre ellas la
provincial, la única que la clínica acepta para las consultas. Se la sembró como un
nombre genérico de fantasía, como todo otro nombre del seed, ya que la entidad real
se carga con los datos de la clínica, y se la ubicó primero en la lista por ser la
que la especificación singulariza; la regla que distingue la consulta de la receta
—sólo la provincial para las consultas, cualquiera para las recetas y la
medicación— pertenece al motor de turnos y a la capa conversacional, y queda fuera
de esta fase. El catálogo se siembra de forma global y no bajo la organización del
piloto, en coherencia con la conversión de la obra social en catálogo global
descripta en las fundaciones: el seed la crea una sola vez y el piloto la alcanza a
través de ese catálogo compartido, apoyándose el alta en el nombre único de la obra
social de modo que dos corridas sucesivas no la dupliquen. La entidad no se
modificó: lo que en una primera lectura del diagrama entidad-relación podía tomarse
por atributos de cobertura de la obra social resultó corresponder a verbos de
relación del diagrama y no a columnas, de manera que la obra social conserva el
nombre como único dato propio y el seed la puebla tal como está.

La cobertura de pruebas del módulo se verificó y se completó sin reproducir lo ya
cubierto. Los siete escenarios que el requisito enumera —el alta, la baja y la
modificación del paciente y su vínculo con el profesional; los campos que una
reserva exige; la regla del año que alterna el tipo del paciente entre nuevo y
recurrente; el consentimiento que no se reitera una vez aceptado; las observaciones
accesibles sólo al profesional del vínculo; el importador con archivos válidos e
inválidos; y el aislamiento entre inquilinos— ya quedaban cubiertos de extremo a
extremo por las tareas previas de esta misma fase, cada una con su prueba.
Reescribirlos habría duplicado esa cobertura, contra la disciplina de no
redundancia del proyecto; se verificó su vigencia y se agregó sólo lo que esta
tarea introduce de nuevo: la prueba del propio seed, que comprueba que la obra
social provincial se crea y que una segunda ejecución no la duplica.

La revisión sistemática de código que precedió al inicio de los módulos posteriores
—descrita en la subsección de Profesionales— no halló defectos de comportamiento en
el módulo de Pacientes, cuyo filtrado por vínculo de tratamiento, restricción de las
observaciones al profesional del vínculo, auditoría dentro de la transacción e
idempotencia del consentimiento estaban correctamente implementados. Identificó, en
cambio, un vacío de verificación: dos invariantes que el código garantiza no contaban
con una prueba que los ejercitara. El primero es la unicidad del consentimiento bajo
concurrencia; la regla de que el consentimiento se solicita sólo si no fue registrado
antes se protege registrándolo en una transacción de aislamiento serializable con una
rama idempotente, y se agregó una prueba que somete ese invariante a una carrera real
—dos registros simultáneos del mismo paciente— y afirma que deja exactamente una fila y
una única entrada de auditoría, cualquiera sea el entrelazado que el planificador
imponga. El segundo es la rama de denegación del filtro de acceso del profesional: una
cuenta con rol de profesional que carece de profesional asociado es una cuenta rota que
debe rechazarse antes de consultar la base de datos, en lugar de degradar a un acceso
sin restricción, y como esa cuenta no puede construirse a través de la interfaz pública
—el inicio de sesión no la emite—, se la verificó con una prueba unitaria que ejercita
las dos ramas del filtro y, en particular, esa denegación previa a toda consulta. Ambas
adiciones son exclusivamente de verificación: no modifican el comportamiento del módulo,
sino que fijan por prueba una garantía que hasta entonces sólo el código sostenía.

Una revisión más amplia, que confrontó el conjunto de lo implementado con las dos fuentes
de verdad del proyecto, introdujo dos correcciones de comportamiento en este módulo. La
primera atañe al estado de actividad del paciente: era un campo editable del punto de
modificación general, alcanzable por el rol administrativo y por el proceso automático, de
modo que este último podía dar de baja a un paciente deslizando el atributo dentro de una
modificación ordinaria, y la baja quedaba registrada como una modificación genérica de
campos en lugar de la baja que era. Se retiró el atributo de ese punto de acceso y se
separaron el alta y la baja en puntos propios, ambos restringidos al rol administrativo,
convirtiendo la restricción en un hecho de enrutamiento —qué rol alcanza cada punto— en vez
de una comprobación dispersa que hay que recordar mantener, y logrando que cada operación se
audite con la semántica que le corresponde. La segunda corrige la precisión de la traza de
auditoría ante operaciones sin efecto: el registro de una consulta atendida nombraba siempre
los mismos tres campos como modificados aun cuando la fecha de última consulta no avanzaba, y
una modificación de cuerpo vacío dejaba una entrada de una operación que no cambiaba nada. Se
optó por derivar los campos efectivamente modificados y por omitir la escritura y su entrada
cuando la operación no cambia ningún campo, porque una traza que afirma cambios inexistentes
degrada el valor del registro contra el cual se rinde cuentas en materia de protección de
datos personales.

La misma revisión automatizada contra las fuentes de verdad que introdujo
el estado ausente del turno en el módulo de Turnos (más adelante en este
capítulo) encontró aquí que el profesional no tenía forma de registrar
datos faltantes de sus propios pacientes, pese a que el documento de
requisitos lista esa acción entre las que la aplicación móvil del
profesional debe permitir: el punto de edición del paciente estaba
restringido a administración y al proceso automatizado. Se resolvió
habilitando el mismo rol profesional sobre el mismo punto de acceso y el
mismo cuerpo de solicitud que ya usa administración, en vez de construir
uno más angosto limitado a los datos faltantes que ninguna fuente
describe así, acotado a los pacientes con los que el profesional tiene un
vínculo de tratamiento vigente —la misma restricción que ya rige el resto
de sus lecturas— y con la respuesta recortada a ese vínculo, en lugar de
traer los de todos los profesionales que atienden al mismo paciente.

Una revisión posterior, de prioridad baja, agregó a la respuesta del
paciente una proyección de conveniencia: la fecha de su última consulta,
calculada como el máximo entre las fechas de última consulta de todos sus
vínculos con profesionales. El diseño por vínculo no se cuestionó ni se
modificó —una sesión sigue perteneciendo a la relación con un profesional
determinado, no a la persona en abstracto, como ya fundamenta la
introducción de esa columna más arriba en esta misma subsección— pero el
documento de requisitos habla de la última consulta del paciente en
singular, un dato que hasta entonces sólo se obtenía con una llamada aparte
al punto de estado de datos o calculando el máximo del lado cliente. Se
extrajo el cálculo, ya existente para ese punto de estado de datos, a una
función compartida, de modo que la nueva proyección y la respuesta que ya la
ofrecía no puedan llegar a calcular el máximo de dos maneras distintas. El
campo se resuelve sobre los mismos vínculos que la respuesta del paciente ya
trae, de modo que hereda sin código adicional el recorte por vínculo que un
llamante con rol profesional ya tenía: no se introdujo ninguna comprobación
de autorización propia. No hubo cambios de esquema.

Una auditoría posterior del código encontró que la configurabilidad del plazo
de inactividad, decidida en la tarea que introdujo la regla del año, nunca
había sido efectivamente alcanzable: el servicio la leía correctamente desde
la tabla de configuración por inquilino, pero ningún punto de acceso permitía
escribirla, de modo que toda organización quedaba fija en el valor por
defecto. Se encontró además que la lectura no aplicaba ningún límite
superior al valor configurado, pese a que el documento de requisitos enuncia
expresamente "un año máximo". Se agregó en consecuencia un punto de acceso
administrativo que valida el nuevo valor como un entero entre uno y doce
meses antes de persistirlo, y se incorporó el mismo tope como una segunda
comprobación en la lectura ya existente, de modo que una fila que llegara a
superarlo por una vía distinta al punto de acceso —una fila anterior a esta
corrección, o una escritura directa sobre la base— quede igualmente acotada.
Ambas comprobaciones leen una única constante compartida, para que el tope no
pueda actualizarse en un lugar y quedar desactualizado en el otro. Un valor
que exceda el tope se recorta a doce en la lectura en lugar de descartarse
como hace un valor sin sentido —no numérico o no positivo—, distinción
deliberada entre un dato inválido y un dato válido pero excesivo. La
escritura, al tratarse de la primera invocación real del método de
configuración por inquilino desde que existe, deja además una entrada de
auditoría con la clave y el nuevo valor, siguiendo el mismo criterio que el
proyecto ya aplica a otros cambios de configuración administrativa. El
inquilino sobre el que se escribe nunca es un parámetro de la solicitud sino
que se deriva del token de quien administra, de modo que el aislamiento entre
organizaciones no requirió una comprobación adicional a la del rol.

Una auditoría posterior, esta vez sobre la propia escritura que la tarea
anterior había agregado, encontró que el cambio de umbral y la entrada de
auditoría que lo describe no compartían ninguna garantía de todo-o-nada: el
método de configuración por inquilino escribía el nuevo valor sobre el
cliente de base de datos directo, y la entrada de auditoría se generaba
recién después, sin ningún `$transaction` que envolviera a ambas. Una falla
del proceso, o de la propia escritura de auditoría, justo después de una
configuración ya confirmada dejaba el umbral de inactividad de la
organización modificado sin ningún rastro de quién lo había cambiado ni
cuándo, un vacío de cumplimiento significativo porque esa regla reclasifica
pacientes y dispara los recordatorios de actualización de contacto que una
fase posterior construye sobre ella. La corrección adaptó el método de
configuración por inquilino para aceptar, además del cliente por defecto, el
handle de una transacción en curso, el mismo mecanismo que el registro de
auditoría ya ofrecía desde su creación, y envolvió la escritura del umbral y
su entrada de auditoría en una misma transacción, siguiendo el patrón ya
aplicado en esta misma subsección y, más adelante, en la de notificaciones y
trabajos programados, para el resto de las escrituras acompañadas de
auditoría.

Una tercera auditoría, esta vez orientada a las convenciones de nomenclatura
del propio proyecto, encontró que el punto de acceso administrativo del
umbral de inactividad rompía una regla explícita: el idioma de una ruta HTTP
en este sistema se decide por la superficie a la que pertenece, y toda ruta
que empieza con el segmento de configuración administrativa se mantiene en
español de punta a punta, salvo esta, cuyo segmento final había quedado en
inglés desde que se escribió. La inconsistencia no afectaba ningún
comportamiento observable —la validación, el cálculo del corte de fecha y el
resto de la lógica no se vieron tocados— pero sí el patrón del que una
persona que se incorpore al proyecto infiere la convención, ya que una única
excepción sin justificar debilita la regla para todas las rutas que la
respetan. La corrección reemplazó el segmento final por su forma en español,
sin abrir un período de convivencia entre ambas rutas: el propio relevamiento
que originó la tarea constató que el único consumidor de la ruta anterior era
la suite de pruebas del propio proyecto, de modo que mantener un alias en
inglés habría reintroducido la misma inconsistencia que se buscaba eliminar.

Una auditoría más sobre el importador de pacientes preexistentes encontró
que la lectura de un archivo separado por comas no contemplaba más que una
codificación. El lector decodifica todo `.csv` como UTF-8 sin ningún
resguardo, y una planilla histórica exportada por un Excel en español como
"CSV (delimitado por comas)" —el caso de uso exacto que esta funcionalidad
existe para migrar— se escribe en Windows-1252/ANSI, donde una letra
acentuada o una ñ ocupa un único byte que no es UTF-8 válido. Ante ese byte,
la decodificación no falla: lo reescribe en silencio como el carácter de
reemplazo Unicode, de modo que "José María" se convertía en "Jos� Mar�a" y la
fila se persistía igual, porque ese texto corrompido sigue siendo una cadena
no vacía y ningún validador de forma puede distinguirlo de un nombre real. La
corrección agregó, en la capa de lectura, un chequeo posterior a la
decodificación de cada fila —el mínimo que la propia auditoría proponía como
aceptable frente a una detección de codificación en sentido estricto, que
tendría que adivinar el origen de una información que la decodificación ya
perdió— y evalúa cualquier celda de la fila, no sólo las que el importador de
pacientes reconoce: si una columna que el importador ignora aparece
corrompida, el resto de la fila se decodificó con el mismo problema, aunque
"nombre" y "apellido" no tuvieran acentos en ese registro puntual y por eso no
lo delataran por sí solos. La validación de la fila corta antes de construir
el registro cuando esa marca está presente, de modo que la fila se rechaza
—nombrada en el informe, con la fila y el archivo señalados como el resto de
los rechazos del importador— en lugar de reintentarse con otra codificación
supuesta, opción descartada porque reintentar siempre produce algún
resultado, correcto o no, y arriesgaría introducir un nombre plausible pero
equivocado si el archivo estuviera en una tercera codificación distinta.

La misma auditoría señaló, sobre el mismo módulo, un punto que no calificó
como defecto sino como pregunta abierta: desde la tarea que incorporó la
prioridad del vínculo paciente-profesional, su edición admite tanto al
profesional del vínculo como a cualquier ADMIN, comportamiento documentado y
deliberado desde su origen —la misma comprobación que ya regía la lectura—
pero sobre el que no constaba si coincidía con la intención del documento de
requisitos, que atribuye la carga de la prioridad específicamente al
profesional. Antes de decidir, se releyó la fuente de verdad: el documento de
Especificación de Requisitos vigente enumera, sin mencionar ninguna vía
administrativa, que la prioridad "la define y carga el profesional desde la
app". La verificación resolvió la pregunta a favor de la exclusividad, y la
corrección restringió únicamente la escritura —dejando la lectura
administrativa intacta, ya que el texto verificado no dice nada sobre quién
puede leer la prioridad, a diferencia de la frase que rige las observaciones
de uso interno y que sí nombra explícitamente la lectura— reemplazando, sólo
en ese punto de acceso, la comprobación permisiva por la estricta que la
tarea de las observaciones ya había introducido para un caso hermano dentro
del mismo controlador. La corrección no agregó código de autorización nuevo:
reutilizó el par de comprobaciones existente, cambiando únicamente cuál de
las dos protege la escritura de la prioridad.

La misma auditoría del 26 de agosto de 2026 que ya había producido los
hallazgos SEC 7 y SEC 8 sobre otros módulos señaló, en este, una
inconsistencia entre los dos listados generales del sistema: el de turnos
ya aceptaba `limit`/`offset` desde su propia tarea de listado, mientras que
el de pacientes no tenía ninguna cota y devolvía el padrón completo del
inquilino, con sus relaciones anidadas, en cada llamada sin filtro por DNI
— el listado con más riesgo de crecer sin límite, dado que la baja de un
paciente es lógica y nunca hay una eliminación física del registro. La
corrección espejó al detalle el DTO de turnos —los mismos validadores, el
mismo criterio de resolver el valor por defecto en el servicio y no en la
validación de entrada— y llevó el propio método de listado al mismo patrón
de `skip`/`take` más `count` en paralelo que ya usan la agenda de turnos,
la lectura de auditoría de un paciente y el feed de notificaciones in-app.
A diferencia de esas tres, el método siguió devolviendo entidades
completas en un sobre propio, no la forma que expone la API: un segundo
llamador interno —la identificación del paciente por DNI que ejecuta el
chatbot antes de cada reserva— depende de recibir la entidad cruda de ese
mismo método, y mapearla a la respuesta pública dentro del servicio, como
hacen los otros tres listados, le habría quitado el campo que ese llamador
necesita. Al escribir la prueba de paginación de esta misma tarea se
encontró, además, un defecto latente en el ordenamiento que el listado ya
tenía desde antes: sin una columna única como desempate final, dos
pacientes con el mismo nombre y apellido —una coincidencia común, no
hipotética— no tienen ningún orden garantizado entre dos llamadas
paginadas separadas, lo que podía hacer que una fila se repitiera o se
omitiera al cruzar el límite entre una página y la siguiente. Se agregó el
identificador del paciente como tercer criterio de ordenamiento, sin
alterar el criterio de negocio —apellido y después nombre— que el listado
ya aplicaba. La misma falta de desempate es teóricamente posible en los
otros dos listados paginados del sistema (turnos, ordenados por fecha y
hora del turno; auditoría de un paciente, ordenada por su marca de
tiempo), pero corregirlos quedó fuera del alcance de este hallazgo, que
nombraba únicamente el listado de pacientes, y se deja señalado como un
hallazgo colateral para una auditoría futura.

Con el panel de administración en uso apareció una limitación del mismo
listado: sólo buscaba por DNI exacto, y la recepción no busca así. Busca
por apellido, por parte del nombre o por el teléfono que el paciente dicta.
El panel lo resolvía trayendo el padrón completo y filtrando en el
navegador, y además consultaba el consentimiento de cada fila visible por
separado. La corrección llevó ambas cosas al servidor. El listado acepta
un texto de búsqueda que se parte en palabras, y cada palabra tiene que
aparecer en el nombre, el apellido, el DNI o el celular. Nombre y apellido
se comparan sin distinguir mayúsculas ni acentos, mediante la extensión
`unaccent` de PostgreSQL; DNI y celular, sólo por sus dígitos, porque el
celular se carga a mano con cualquier separador. Como Prisma no expone esa
extensión, la búsqueda es una consulta SQL directa, y eso tiene una
consecuencia sobre el aislamiento entre inquilinos: una consulta directa no
pasa por la extensión del cliente que filtra por organización (sección
4.1), así que filtra la organización explícitamente y se niega a ejecutarse
sin una en contexto. Para que esa excepción no se extienda al resto de las
reglas, la consulta sólo devuelve los identificadores que coinciden, y el
listado de siempre aplica sobre ellos la restricción del profesional a sus
propios pacientes, la baja lógica, el filtro de consentimiento pendiente,
el orden y la paginación. El total y las páginas siguen saliendo de una
única consulta, cualquiera sea la combinación de filtros. Se descartó
guardar una columna normalizada para buscar, por el mismo motivo por el que
la comparación de teléfonos de la capa conversacional (sección 4.6)
normaliza al comparar: cada alta, edición e importación tendría que
mantenerla al día. Cada paciente del listado informa, además, su
consentimiento, derivado del último registro con la misma función que usa
el endpoint del consentimiento, de modo que ambos no pueden contestar
distinto. Prisma trae esos registros en una sola consulta para toda la
página, lo que se comprobó contando las consultas emitidas.

Sobre esas lecturas se construyó en el panel la ficha del paciente: una
pantalla con sus datos personales y su cobertura, el estado del
consentimiento, los profesionales que lo atienden con su tipo y su
prioridad, sus próximos turnos y su historial, con el estado y el pago de
cada uno, y, para el administrador, el historial de cambios. No requirió
ningún endpoint nuevo. La lectura del paciente, el listado de turnos
filtrado por paciente y la auditoría ya existían, y cada uno ya aplicaba
la restricción del profesional a sus propios pacientes, de modo que la
pantalla no repite esa regla. Tampoco puede mostrar información clínica,
porque ninguna lectura de pacientes incluye las observaciones del
profesional, y la auditoría guarda los nombres de los campos modificados,
no sus valores. Una decisión de la pantalla se desprende del derecho de
acceso descrito en la sección 4.9: consultar la auditoría de un paciente
queda registrado en esa misma auditoría. Si el historial se cargara al
abrir la ficha, cada visita dejaría una entrada aunque nadie lo hubiera
leído, así que se carga sólo cuando el administrador lo pide. La ficha
tiene una dirección propia que se puede guardar, y como la sesión del
panel termina al cerrar la pestaña, el ingreso devuelve a esa ficha
después de autenticarse. Para eso acepta sólo la forma de una sección del
panel, nunca una dirección cualquiera.

## 4.4 Motor de Turnos

El módulo de Turnos comenzó, igual que Profesionales y Pacientes antes que él, por
incorporar al esquema las entidades base del dominio antes de construir servicio o
lógica alguna sobre ellas: el turno, el feriado y la lista de espera, tomados del
diagrama entidad-relación y del documento de requisitos, módulo Turnos. El turno
agrega, además de sus datos propios, un enumerado de cinco estados —reservado,
confirmado, cancelado, reasignado y completado— y dos claves foráneas compuestas,
una hacia el paciente y otra hacia el profesional, siguiendo la misma forma que la
tarea de Pacientes había fijado para el vínculo paciente-profesional: con dos
padres acotados por organización, el identificador de organización propio del turno
es lo que obliga a que ambos padres pertenezcan a la misma organización, restricción
que ningún par de claves foráneas independientes puede expresar por sí solo. La
lista de espera, que enlaza igualmente un paciente y un profesional, recibió la
misma forma y el mismo razonamiento.

El feriado ilustra una tensión entre el diagrama y el diseño multi-tenant del
sistema: el diagrama lo declara con la fecha como clave primaria, pero esa clave
sólo es única dentro de una organización, ya que dos organizaciones observan
legítimamente el mismo feriado nacional cada una con su propia fila. Se le dio
entonces un identificador propio, como al resto de las entidades del esquema, y la
clave natural del diagrama se expresó como una restricción de unicidad acotada por
organización en lugar de como clave primaria literal — el mismo tratamiento que ya
había recibido el documento del paciente.

Dos campos del turno se poblaron deliberadamente por copia al momento de la
reserva y no por lectura en vivo de su origen: la duración, que puede diferir de la
configurada en el profesional para una primera sesión y que no debe cambiar si la
configuración del profesional cambia después de reservado el turno; y el indicador
de primera sesión, copiado del vínculo paciente-profesional por la misma razón. El
estado "reasignado" se modeló únicamente como un valor del enumerado, sin relación
ni lógica que vincule un turno reasignado con el que lo reemplaza, porque el
documento de requisitos atribuye esa creación al algoritmo de reasignación de una
fase posterior y no a esta entidad.

La tarea saldó además una deuda declarada desde las Fundaciones: la traza de
auditoría reservaba, desde su creación, una columna sin clave foránea para
referenciar al turno, porque la tabla destino no existía todavía. Al quedar creada
la entidad, la columna se convirtió en clave foránea compuesta real mediante un
renombrado —no un borrado y recreación— para no perder las referencias ya
registradas, con la misma restricción sobre el borrado que ya regía la referencia
al paciente: una entrada de auditoría no puede quedar huérfana, de modo que un
turno con historial de auditoría no puede eliminarse físicamente. La referencia
equivalente del registro operativo de la cerradura hacia el turno se dejó sin
conectar: esa columna está documentada como parte de un par junto con el futuro
código de acceso, y conectar sólo una de las dos no habilita ningún camino de
lectura por organización mientras la otra siga sin existir.

Sobre esa base de entidades se construyó el servicio de disponibilidad, que
calcula las franjas libres de la agenda de un profesional entre dos fechas
siguiendo el procedimiento del documento de requisitos: toma el horario de
atención del profesional para los días de la semana del rango, genera
franjas desde el inicio hasta el fin de cada bloque con paso igual a la
duración de consulta configurada, y descarta las que caen en un feriado del
inquilino, en una ausencia del profesional o en un turno ya reservado o
confirmado. El paso de generación se fijó en esta etapa en la duración de la
consulta y no en la cadencia de apertura de franjas —una configuración
distinta del profesional, agregada al modelo poco antes y todavía sin
consumidor—, en el entendido de que así lo especificaba el documento de
requisitos para este cálculo puntual; una revisión posterior, descrita al
cierre de esta subsección, encontró que esa lectura no era correcta y que la
cadencia debía ser el paso. La
ausencia de una duración de consulta configurada se trata como un pedido mal
formado y no como una lista vacía, para distinguir "no hay franjas hoy" de
"falta configurar la agenda del profesional", dato que el cliente necesita
para actuar. El cálculo hereda además la misma simplificación de huso
horario que ya rige los horarios de atención y las ausencias del sistema:
combina el día calendario y la hora de reloj de pared del bloque como si
ambos fueran directamente UTC, en lugar de introducir aquí, de forma
aislada, una conversión de huso horario real que ningún otro componente
todavía tiene.

A diferencia del horario de atención y las ausencias, que viven anidados en
el módulo de Profesionales aunque su ruta cuelga del mismo prefijo, el
servicio de disponibilidad se organizó en un módulo propio: lee además el
feriado y el turno, entidades de otro subdominio, y está pensado para ser
inyectado más adelante tanto por el algoritmo de reasignación (M3/M4) como
por la capa conversacional del chatbot (M5), que ofrecerá al paciente las
mismas franjas que calcula este servicio. Deliberadamente no incorpora
todavía la regla de doble franja para paciente nuevo: el documento de
requisitos la asigna a una tarea posterior de la misma fase, que consumirá
este servicio y aplicará esa restricción por encima de las franjas
calculadas aquí.

Sobre el servicio de disponibilidad se construyó la reserva de turno, que
aplica en orden las cuatro validaciones previas que fija el documento de
requisitos antes de crear el turno: que el paciente tenga consentimiento
registrado, que tenga cargados los datos obligatorios para una reserva
(fecha de nacimiento y contacto de emergencia — el documento nacional de
identidad no se verifica aparte porque la columna que lo guarda ya es no
anulable), que el slot esté libre, y que el paciente no tenga ya otro turno
reservado o confirmado en el mismo instante con otro profesional. La
verificación del slot libre no reimplementa el criterio de "ocupado": se
agregó como un método nuevo del propio servicio de disponibilidad, para que
el cálculo de franjas y la reserva no puedan llegar a discrepar sobre qué
cuenta como un turno que ya ocupa un horario. Las dos últimas validaciones
—slot libre y no simultaneidad del paciente— son invariantes de
lectura-y-escritura, de modo que se ejecutan dentro de una transacción
serializable junto con la creación del turno, siguiendo la misma técnica
que ya usa el repositorio para el tope de matrículas y el reemplazo del
horario semanal; el consentimiento y los datos obligatorios, al no competir
con ninguna escritura concurrente, se verifican antes de abrir esa
transacción.

El turno creado hereda el mismo patrón de copia al momento de la reserva
que ya había fijado el modelado de la entidad: la duración se toma de la
configuración del profesional en ese instante, y el indicador de primera
sesión se copia del vínculo entre el paciente y el profesional. Cuando ese
vínculo todavía no existe, la reserva lo crea en el momento en lugar de
exigir un paso de vinculación previo: la primera reserva de un paciente con
un profesional es, por definición, su primera sesión con él, de modo que la
ausencia del vínculo es en sí misma la respuesta a la pregunta que el
sistema debe validar, y no un caso de error. Cierra la operación una entrada
en la traza de auditoría, con un motivo de texto libre propio de la reserva
en lugar de los motivos genéricos de alta, modificación y baja que usa el
resto del sistema — el mismo mecanismo que ya usan el consentimiento y el
vínculo paciente-profesional para sus propios eventos de cumplimiento
normativo.

La fase se cerró con la regla de primera sesión que el servicio de
disponibilidad había dejado pendiente: cuando la reserva es la primera
sesión de un paciente con un profesional, se aplican cuatro controles
adicionales antes de crear el turno. Dos son interruptores de
configuración del profesional que ya existían en el esquema desde
Profesionales sin uso hasta este punto — si el profesional dejó de aceptar
pacientes nuevos, o si solo atiende adultos, en cuyo caso la edad se
deriva de la fecha de nacimiento con la misma función que ya usa el resto
del sistema para ese cálculo — y se verifican como precondiciones
ordinarias, de la misma manera que el consentimiento y los datos
obligatorios de la reserva. Un tercero limita a un paciente nuevo por
jornada por profesional, y por ser una invariante sobre el estado de la
agenda se revalida dentro de la misma transacción serializable que ya
protegía el slot libre y la no simultaneidad, con el mismo razonamiento:
dos reservas concurrentes de dos pacientes nuevos distintos podrían, sin
esa revalidación, leer ambas "todavía no hay ninguno" y escribir ambas.

El cuarto control es la franja extra que el profesional puede configurar
en tres modalidades — que el doble turno de la primera sesión solo pueda
empezar en el primer turno libre de la jornada, que solo pueda terminar en
el último, o que pueda ubicarse en cualquier posición con dos turnos
consecutivos libres — y que, cuando está configurada, hace que la primera
sesión reserve dos turnos consecutivos en lugar de uno, cada uno con la
duración de consulta del profesional. El cálculo de qué instantes son un
inicio válido de doble turno se agregó como una capa sobre el cálculo de
franjas existente, no como una modificación de su algoritmo: la agenda que
ve un paciente que ya está en tratamiento debía seguir siendo exactamente
la misma. Los dos primeros modos exigieron distinguir el primer o el
último turno *real* de la jornada, según la grilla de horario configurada,
del primero o el último turno que *todavía* está libre — un profesional
cuyo primer turno del día ya fue tomado por otro paciente no ofrece esa
modalidad corriéndose al segundo turno disponible, sino que directamente
no la ofrece ese día, porque la regla existe justamente para reservarle a
la primera sesión el comienzo de la jornada. Cuando el profesional
todavía no configuró la franja extra, la primera sesión se reserva como
un turno único, sin restricción de colocación: no se convirtió en un
requisito bloqueante como sí lo es la duración de consulta, porque impedir
la atención de pacientes nuevos hasta que se configure una modalidad de
franja habría sido una exigencia que el documento de requisitos no
plantea, y porque así ya se venía comportando el sistema antes de esta
regla. El mismo cálculo que decide qué instantes son un inicio válido de
doble turno se expone también por consulta directa, para que el turno que
se le ofrece al paciente y el que finalmente reserva no puedan discrepar;
y como una primera sesión bajo una franja configurada crea dos turnos en
lugar de uno, la respuesta de la reserva pasó a tener siempre la forma de
una lista, con un único elemento en el caso ordinario, en lugar de cambiar
de forma según el caso.

La fase continuó con la máquina de estados del turno: reservado a
confirmado, reservado a cancelado, confirmado a completado, confirmado a
cancelado, y cancelado a reasignado, tal como los enumera el documento de
requisitos. La tabla de transiciones válidas se extrajo a una función
pura, separada del servicio y sin dependencias de infraestructura, con el
mismo criterio que ya había fijado la regla de inactividad de pacientes —
una tabla de datos fácil de agotar por completo con una prueba unitaria
por cada par de estados posible, en lugar de una cadena de condicionales
dispersa en el servicio. La transición de cancelado a reasignado quedó
declarada válida en esa tabla, pero ningún método del servicio la ejecuta
todavía: el documento de requisitos atribuye esa escritura al algoritmo de
reasignación de una fase posterior, que decide a qué paciente de la lista
de espera se reasigna el turno liberado, una decisión que esta tarea no
tiene información para tomar.

Sobre la tabla de transiciones se construyeron tres operaciones. La
confirmación registra la fecha de confirmación y quedó reservada a los
mismos roles que la propia reserva —administrador o el proceso
automatizado del chatbot—, porque el documento de requisitos describe la
confirmación como una acción que el paciente realiza por WhatsApp, no algo
que un profesional haga en su nombre. La cancelación admite tanto un turno
reservado como uno confirmado, sujeta a una anticipación mínima respecto
de la fecha y hora del turno: si el pedido llega con menos anticipación
que la configurada, se rechaza con un mensaje que indica que el paciente
debe contactar directamente a la clínica. Esa anticipación mínima se
modeló como configuración por organización y no como una constante del
código, con el mismo valor por defecto de cuatro horas que fija el
documento de requisitos, siguiendo exactamente el patrón que ya había
usado el umbral de inactividad de pacientes: una fila sembrada tanto en
una migración, para que una organización ya existente la reciba sin
depender del seed de desarrollo, como en el seed mismo, con el servicio
cayendo al mismo valor por defecto si la fila todavía no existe. El
completado de un turno confirmado, por último, actualiza dentro de la
misma transacción el vínculo entre el paciente y el profesional a través
del método que la tarea de tipo de paciente ya había dejado preparado
para este momento: el tipo pasa a recurrente, el indicador de primera
sesión se apaga, y la fecha de última consulta avanza si corresponde. Las
tres operaciones protegen la transición con una escritura condicionada al
estado de origen, en lugar de una transacción serializable completa: dos
transiciones concurrentes sobre el mismo turno hacen que la segunda no
encuentre ninguna fila que igualar y se traduzca en un conflicto, el mismo
mecanismo que ya usa el vínculo paciente-profesional para no retroceder la
fecha de última consulta ante dos completados simultáneos.

La autorización de "administrador o el profesional dueño del turno", que
exige tanto la confirmación como la cancelación, el completado y los dos
registros administrativos descritos a continuación, se resolvió en el
servicio y no con el guard de propiedad ya existente en Profesionales: ese
guard lee el identificador del profesional directamente de un parámetro de
la URL, y en estas rutas el parámetro nombra al turno, no al profesional,
de modo que la propiedad solo puede conocerse después de leer la fila. Se
aplicó la misma comparación que ya usa el vínculo paciente-profesional
para el mismo problema, dejando la verificación de organización —que sigue
resolviendo el filtrado automático por inquilino— como lo que en verdad
contiene el pedido.

La fase continuó, tras la máquina de estados, con dos registros
administrativos del turno sin restricción de estado —si se cobró la
consulta y si el paciente trajo la orden médica que exige la obra
social—, y con el método que expone, sin combinarlos, el tipo del vínculo
(nuevo o recurrente) y la prioridad que el profesional le asignó al
paciente: los dos datos que el algoritmo de reasignación de una fase
posterior necesitará leer para decidir, ante un turno liberado, a qué
paciente de la lista de espera ofrecérselo primero.

La fase cerró, por ahora, con los tres flujos de reprogramación que
completan el ciclo de vida administrativo del turno: la reprogramación
individual por su propio identificador, la reorganización manual de
varios turnos de una misma agenda en un solo pedido, y la cancelación
automática de los turnos afectados cuando se registra una ausencia del
profesional. Las dos primeras comparten la misma operación interna —slot
destino libre según el mismo servicio de disponibilidad que ya usa la
reserva, fecha futura, y, cuando el turno es una primera sesión,
revalidación de la aceptación de pacientes nuevos y de la restricción de
solo adultos— dentro de una transacción serializable con su propia entrada
de auditoría, siguiendo la misma técnica que ya fija la reserva para las
invariantes de lectura y escritura. No se revalida en cambio la
colocación de la franja extra de primera sesión: el documento de
requisitos describe la reprogramación como el movimiento de un turno por
su propio identificador, no como una nueva ubicación del par de turnos que
lo acompañó en la reserva original. La reorganización manual, además, no
se ejecuta como una única transacción de base de datos sobre todo el
lote: el documento de requisitos exige que un movimiento fallido se
informe sin abortar los que sí pudieron aplicarse, lo que exige que cada
uno persista con independencia del resultado de los demás.

La cancelación masiva por ausencia le dio, a su vez, su primer consumidor
real al punto de extensión que la gestión de ausencias había dejado
preparado desde la fase de Profesionales: el servicio de turnos implementa
`AbsenceEventsPort` en un adaptador propio que, ante el evento de ausencia
registrada, cancela todo turno reservado o confirmado del profesional
dentro del período informado, lo marca con un nuevo motivo de cancelación
específico para distinguirlo de una cancelación ordinaria, y publica un
segundo punto de extensión, `ReassignmentPort`, una vez por cada turno que
efectivamente cancela — un puerto enfocado y separado del de ausencias,
para no mezclar bajo un mismo contrato el registro de una ausencia con la
liberación puntual de un turno, y con el mismo adaptador *stub* que ya usa
el resto de los puertos de integración, a la espera del algoritmo de
reasignación de una fase posterior. Esa cancelación masiva se ejecuta de
forma sincrónica dentro del mismo pedido HTTP que registra la ausencia, y
por eso mismo no queda sujeta a la anticipación mínima que sí exige la
cancelación ordinaria — no es una decisión discrecional sujeta a un plazo
de aviso, sino la consecuencia obligada de que el profesional dejó de
estar disponible —, y cada turno del período se cancela en su propia
transacción, con su propio registro de error si algo falla, para que un
conflicto de concurrencia sobre un turno cualquiera no convierta en una
respuesta de error el registro de una ausencia que ya se persistió y
auditó correctamente, ni deje sin cancelar el resto del período.

Darle al puerto de eventos de ausencia su primer consumidor real expuso
además una restricción de composición que las fases anteriores no habían
enfrentado: el servicio de ausencias, alojado hasta entonces dentro del
módulo de Profesionales, pasó a depender del módulo de Turnos para
resolver ese puerto, mientras que el módulo de Turnos ya dependía del de
Profesionales para verificar la pertenencia de cada turno — proveer el
puerto directamente dentro de Profesionales habría cerrado un ciclo de
importación entre ambos. La solución fue extraer el servicio y el
controlador de ausencias a un módulo propio, ubicado por encima de los
otros dos, que importa a cada uno para lo que necesita sin que ninguno
necesite importarlo de vuelta — la misma clase de reorganización que ya
había exigido, en Fundaciones, la revisión de integridad y normalización
del esquema, aplicada esta vez al grafo de módulos de Nest en lugar de al
modelo de datos.

La fase continuó con el algoritmo de reasignación que el punto de
extensión `ReassignmentPort` había dejado preparado sin consumidor real:
qué hacer con un turno que acaba de quedar liberado por una cancelación.
Según la modalidad de reasignación que el profesional tiene configurada
—un interruptor que ya existía en el esquema desde la fase de
Profesionales, sin uso hasta este punto—, el turno liberado se ofrece por
orden de prioridad a la lista de espera del profesional, o simplemente
queda disponible sin que se contacte a nadie. El recorrido de la lista de
espera en modalidad automática ordena a los candidatos por la prioridad
que el profesional les asignó individualmente —el mismo campo que la fase
de estados y prioridad había dejado expuesto sin consumidor—, luego por el
orden de llegada a la lista y luego por la fecha de solicitud; un
candidato que todavía no tiene vínculo registrado con el profesional se
trata como de prioridad nula en lugar de interrumpir el recorrido completo.
Para cada candidato se envía una oferta a través del puerto de mensajería
ya existente y se espera una respuesta de aceptación: si acepta, el turno
original pasa al estado "reasignado" —la transición que la máquina de
estados de la fase anterior ya había declarado válida sin que ningún
método la ejecutara—, se crea un turno nuevo para ese paciente en el mismo
horario y con la misma duración, y el paciente se retira de la lista de
espera; si rechaza, se continúa con el siguiente candidato; si la lista se
agota sin que nadie acepte, o si está vacía, el turno simplemente queda
liberado, sin error.

Como todavía no existe un canal real de contacto por WhatsApp ni el
temporizador de espera que el documento de requisitos atribuye a fases
posteriores, la aceptación del paciente se resolvió detrás de un puerto de
dominio nuevo y separado del de mensajería, cuyo adaptador *stub* responde
siempre que nadie aceptó —una respuesta negativa por defecto, para que
ninguna reserva ocurra a partir de una aceptación que nadie emitió
realmente mientras ese canal no exista—, en lugar de mezclar esa pregunta
dentro de un puerto de mensajería cuyos métodos son de una sola vía. El
gancho de reasignación, que la fase anterior solo disparaba desde la
cancelación masiva por ausencia, se conectó también a la cancelación
ordinaria de un turno: el documento de requisitos describe el servicio de
reasignación como algo que se invoca en general cuando un turno pasa a
cancelado, sin acotarlo a una única vía de llegar a ese estado, y dejarlo
conectado solo a la cancelación por ausencia habría dejado sin cubrir el
caso más frecuente, la cancelación voluntaria del paciente o del
profesional.

El nuevo módulo que implementa el algoritmo se organizó de manera que no
dependiera del módulo de Turnos, pese a proveer la implementación real de
un puerto que ese módulo consume: de haber necesitado el servicio de
turnos para crear el turno de reemplazo y transicionar el original, se
habría cerrado un ciclo de importación, ya que el módulo de Turnos
necesita a su vez importar el nuevo módulo para obtener esa implementación
real. El algoritmo opera en cambio directamente sobre la tabla de turnos a
través del cliente de Prisma acotado por inquilino — la misma clase de
restricción de composición que ya había resuelto, en la fase anterior, la
extracción del módulo de ausencias, aplicada esta vez en la dirección
opuesta. Por la misma razón por la que no existe un usuario de sistema
sembrado en el sistema, las entradas de auditoría que una reasignación
automática genera se atribuyen al mismo actor humano que canceló el turno
que la disparó, dato que ambas vías de cancelación ya tenían disponible en
el momento en que publican el evento.

La fase continuó con la gestión de la lista de espera que el
algoritmo anterior consume: alta de un paciente con su obra social
opcional y con la posición siguiente asignada automáticamente, listado
ordenado, reordenamiento manual por el profesional —reemplazo completo del
orden a partir de la secuencia de identificadores que este envía, con la
misma técnica de reemplazo idempotente que ya usa la grilla de horario
semanal— y baja, con la misma restricción de "administrador o profesional
dueño" que ya rige el resto de los recursos acotados a un profesional. El
criterio de anteponer un paciente recurrente a uno nuevo, que el documento
de requisitos deja a criterio del profesional, se resolvió enteramente a
través del campo de prioridad numérica ya existente, sin agregar un
interruptor de configuración adicional: un profesional que quiere
anteponer a sus pacientes recurrentes lo expresa subiéndoles la prioridad
individualmente, el mismo mecanismo que ya usa para cualquier otro
paciente al que quiere anteponer.

La fase se cerró, sin agregar entidades ni endpoints nuevos, con una suite
de tests de extremo a extremo que ejercita el motor de turnos completo tal
como lo describen en conjunto las tareas anteriores, en lugar de cada regla
por separado: disponibilidad, reserva, confirmación, cancelación,
reasignación y completado encadenados sobre un mismo turno, contra una base
de datos real y con los puertos sin canal externo todavía —mensajería y
respuesta de lista de espera— sustituidos por dobles configurables. A
diferencia de las suites de módulo, que sustituyen también el puerto de
reasignación por un espía para aislar la prueba de cancelación de la de
reasignación, esta suite deja conectado el adaptador real de ese puerto,
porque su objetivo es precisamente comprobar que una cancelación real
dispara una reasignación real, no una versión simulada de ella. Además del
recorrido completo, la suite aloja dos escenarios que ninguna suite de
módulo cubre por sí sola: las tres modalidades de franja extra para
paciente nuevo ejercitadas juntas, y un escenario con dos organizaciones
simultáneas cuyos profesionales y pacientes comparten nombre y documento
—un caso válido, porque la unicidad del documento está acotada por
organización y no es global—, para comprobar que el acotamiento por
inquilino sostiene a la vez la reserva, la cancelación, la reasignación y
la lista de espera. Los candidatos de lista de espera que usa la suite se
crean sin los datos obligatorios de una reserva ni consentimiento
registrado, porque el algoritmo de reasignación crea su turno directamente
y no pasa por esas validaciones. Ejecutada en serie, la suite end-to-end
completa del backend corre en verde; en el modo paralelo por defecto,
algunas pruebas de esta suite y de otras ya existentes fallan de forma
intermitente por conflictos de una transacción serializable al compartir
todos los archivos una misma base de datos local — una condición
preexistente del entorno de pruebas que esta tarea deja señalada como
pendiente de una fase de endurecimiento posterior, en lugar de resolverla
aquí.

El feriado, cuya entidad y consumo por el algoritmo de disponibilidad ya
había resuelto esta fase, todavía carecía de una vía para que un
administrador gestionara su propio calendario sin intervenir la base de
datos directamente: una tarea posterior cerró ese faltante con cuatro
endpoints de administración —alta, baja, edición de la descripción y
listado por año— restringidos al rol administrador y resueltos, como el
resto del sistema, mediante el acotamiento automático por inquilino del
cliente de Prisma; un feriado de otra organización resulta así
tan inexistente para estas operaciones como uno que nunca se creó, con
la misma respuesta de "no encontrado" que ya recibe cualquier otro
recurso ajeno al inquilino, en lugar del código de "prohibido" que
describe literalmente el documento de requisitos. La eliminación de un
feriado no bloquea su ejecución ante la presencia de turnos ya
reservados o confirmados en esa fecha —ningún turno existente deja de
ser válido porque la fecha deje de estar marcada como feriado—, pero
informa en la propia respuesta cuántos turnos coexisten con la fecha
recién liberada, a modo de advertencia para una eventual acción manual
del administrador.

Una revisión posterior del esquema completo del módulo, sin agregar
funcionalidad nueva propia, corrigió cuatro puntos concretos. Confirmó,
en primer lugar, que la lista de espera debe conservar su propio
identificador de organización: aunque tanto el paciente como el
profesional que enlaza ya lo llevan de forma directa, la lista de espera
tiene dos padres acotados por organización, y ese único campo es lo que
obliga a ambos a pertenecer a la misma, mediante las dos claves foráneas
compuestas que ya la vinculan a cada uno —el mismo caso, ya razonado en
esta fase, del turno y del vínculo paciente-profesional—. Retiró, en
segundo lugar, dos campos de la lista de espera que ninguna ruta de
lectura ni el propio algoritmo de reasignación consumían: la obra social
opcional que se había incorporado junto con el alta del recurso, y la
fecha de solicitud, duplicado exacto de la fecha de creación de la fila
—el registro de la lista de espera se crea en el mismo instante en que
el paciente pide el turno, de modo que ambas columnas sólo podían
contener siempre el mismo valor—. Retiró, con el mismo razonamiento, la
fecha de solicitud de la solicitud de receta del módulo de Pacientes,
duplicada de la misma manera respecto de su propia fecha de creación.

Agregó, en tercer lugar, un nuevo estado al turno —ausente— para el caso
en que el paciente no se presenta, distinto de completado, alcanzable
únicamente desde confirmado y con la misma restricción de origen que ya
regía la transición a completado desde la fase anterior: recién en ese
estado el profesional puede efectivamente distinguir si la sesión
ocurrió o no. Junto con el nuevo estado se incorporó una tarea
programada semanal que resuelve, como completado y nunca como ausente,
todo turno reservado o confirmado cuyo horario ya pasó sin que el
profesional lo haya marcado de una forma o de la otra —marcar una
ausencia es una decisión que el sistema no puede inferir por sí solo,
mientras que asumir que la sesión ocurrió es la opción conservadora que
el propio pedido de la revisión estableció como comportamiento por
omisión—.

Esa tarea programada expuso, en cuarto lugar, un vacío que ninguna
funcionalidad anterior había necesitado llenar: el rol reservado para
procesos automáticos, declarado desde la corrección de Fundaciones que
lo agregó, nunca había sido sembrado como una fila real, porque hasta
entonces toda entrada de auditoría se atribuía al actor humano o
conversacional de la solicitud que la originaba, y una tarea programada
no tiene una solicitud detrás. Se sembró entonces, por organización, el
usuario de ese rol que el propio rol ya anticipaba —con un correo
determinístico derivado del identificador de la organización, para que
la tarea programada pueda ubicarlo por organización y rol sin necesitar
almacenar ni propagar un identificador propio—, en una migración de
datos para las organizaciones ya existentes y en el mismo script de
siembra de desarrollo para las que se crean después, siguiendo el mismo
patrón de doble siembra que ya usa el umbral de inactividad de
pacientes. La alternativa de debilitar la traza de auditoría para
admitir una mutación sin actor se descartó por introducir, sólo para
este caso, una excepción a una regla que hasta entonces no tenía
ninguna.

Una revisión automatizada del código completo contra el anteproyecto de
tesis y el documento de requisitos, ejecutada con varios agentes en
paralelo y triada punto por punto por la usuaria, encontró seis brechas
concretas entre lo construido hasta ese momento y lo que esas fuentes
describen, y las cerró sin agregar entidades nuevas al esquema salvo una.
Encontró, primero, que el camino de escritura de turnos —la reserva y la
reprogramación— nunca consultaba el calendario de feriados, a diferencia
del cálculo de franjas libres que sí lo hacía desde la fase de
disponibilidad: un turno podía reservarse o reprogramarse directamente a
una fecha feriada sin pasar por las sugerencias que sí la excluían. Se
resolvió incorporando esa consulta al método que ambas rutas de escritura
ya comparten para decidir si un instante está libre, en vez de repetirla
en cada una por separado, para que las dos no puedan llegar a definir
"libre" de manera distinta entre sí.

Encontró, segundo, que un turno recién liberado por una cancelación era
inmediatamente reservable por cualquiera, tanto en la modalidad manual de
reasignación —donde el documento de requisitos pide una retención de
veinticuatro horas antes de que el bot pueda volver a ofrecerlo— como en
la automática, mientras el algoritmo todavía recorre la lista de espera
ofreciéndolo a sus candidatos. La retención se modeló con una única marca
de tiempo sobre el propio turno cancelado en lugar de una tabla aparte,
que alcanza para expresar los dos casos: en la modalidad manual es un
plazo real de veinticuatro horas que no necesita liberarse explícitamente,
porque el turno cancelado simplemente deja de contarse como ocupado en
cuanto el reloj supera esa marca; en la automática es sólo un techo de
seguridad ante una caída del proceso a mitad del recorrido, y la retención
real se libera explícitamente en cuanto ese recorrido concluye, sea porque
alguien aceptó la oferta o porque la lista se agotó sin que nadie
aceptara. La duración de ese techo se dejó como una constante aparte,
explícitamente distinta de la ventana real de "cuánto tiempo tiene un
candidato para responder", que pertenece a una fase posterior y todavía
no existe.

Encontró, tercero, que la reprogramación individual y la reorganización
manual de la agenda aplicaban el nuevo horario y recién después avisaban
al paciente, sin esperar ninguna respuesta suya, pese a que el documento
de requisitos pide que el sistema le pregunte si acepta el cambio antes
de aplicarlo. Se resolvió con un puerto de dominio nuevo que reproduce
deliberadamente la forma del que ya resuelve la aceptación de una oferta
de lista de espera: se pregunta antes de escribir, y el adaptador de
reemplazo —mientras no exista un canal real de WhatsApp— siempre responde
que no, para que ninguna reprogramación se dé por aceptada sin que nadie
realmente la haya aceptado. Esa confirmación sólo se exige cuando
administración o el propio profesional reprograman por su cuenta, nunca
cuando lo hace el proceso automatizado en nombre del paciente, porque en
ese caso el pedido del propio paciente ya es su aceptación; la
reorganización manual de la agenda, en cambio, la exige siempre, porque a
esa ruta nunca llega el proceso automatizado. Con el único adaptador
disponible respondiendo siempre que no, toda reprogramación unilateral
queda hoy efectivamente bloqueada hasta que una fase posterior conecte el
canal real — la misma situación, ya aceptada, en la que se encuentra la
reasignación automática de turnos desde que se implementó su propio
puerto de respuesta.

Encontró, cuarto, que un profesional no tenía forma de registrar datos
faltantes de sus propios pacientes, pese a que el documento de requisitos
lista esa acción entre las que la aplicación móvil del profesional debe
permitir: el punto de acceso de edición del paciente estaba restringido a
administración y al proceso automatizado. Se resolvió reutilizando
exactamente el mismo cuerpo de solicitud y el mismo servicio que ya usa
administración, en lugar de construir un formulario más angosto limitado
a los datos faltantes que el documento de requisitos no describe, con el
alcance acotado a los pacientes con los que el profesional tiene un
vínculo de tratamiento vigente —la misma restricción que ya rige el resto
de sus lecturas— y la respuesta recortada a su propio vínculo.

Encontró, quinto, que no existía ningún punto de acceso de backend para
la agenda propia del profesional, la fuente que las vistas diaria,
semanal y mensual de la aplicación móvil necesitan: sólo existía la
consulta de franjas libres, que responde una pregunta distinta. Se
agregó como un punto de acceso nuevo, separado de la disponibilidad y
restringido al propio profesional o a administración —a diferencia de la
disponibilidad y las ausencias, abiertas a cualquier usuario autenticado
del inquilino—, porque un turno nombra a un paciente concreto y "qué
pacientes ve este profesional y cuándo" no es información de agenda
pura.

De los dieciséis hallazgos que arrojó esa revisión, los seis anteriores
son los que se resolvieron de inmediato; el resto quedó explícitamente
marcado para otra etapa —ya sea por tratarse de una decisión de diseño ya
tomada y confirmada, ya sea por corresponder a un cimiento (precios y
copago, distinción de la obra social provincial, código de acceso y su
ventana de validez, orquestación de la cerradura electrónica,
notificación al profesional) que el propio anteproyecto ubica en una fase
posterior del proyecto.

Una auditoría posterior del código sobre `main`, hecha al preparar el
trabajo de la aplicación móvil del profesional (fase 7 del anteproyecto,
que da por existente un punto de acceso `GET /turnos` con filtros por
profesional y por rango de fechas) y el alta y baja de turnos desde
administración, encontró que ese punto de acceso general nunca se había
implementado: el quinto hallazgo de la revisión anterior había agregado
la agenda propia del profesional, acotada a un identificador de
profesional nombrado en la propia ruta y sin más filtro que el rango de
fechas, pero ningún ticket del módulo había expuesto la lectura de
turnos por paciente ni por estado, ni una que admitiera filtrar por
cualquier profesional del inquilino en una sola ruta. Se agregó entonces
`GET /turnos`, con cuatro filtros —profesional, paciente, rango de
fechas y estado— combinables entre sí, cada resultado acompañado de los
datos mínimos del paciente (nombre y apellido) que el documento de
requisitos pide para esta lectura en particular, y con la respuesta
paginada, a diferencia de la agenda propia del profesional, ya que aquí
el conjunto de resultados no está acotado de antemano por un único
identificador de profesional y un rango de fechas con tope.

El punto de acceso general reutiliza, para el acotamiento por rol, el
mismo criterio que ya aplican las transiciones de estado de un turno
individual: un profesional que nombra explícitamente el identificador de
otro recibe prohibido (403), no "no encontrado", porque ya conoce su
propio identificador y negarlo no revela nada nuevo; en cambio, cuando el
filtro es por paciente, se aplicó el criterio contrario —"no
encontrado" ante un paciente con el que el profesional no tiene vínculo
de tratamiento—, siguiendo la distinción ya fijada para el resto de las
lecturas de pacientes, porque en ese caso el profesional no tiene
conocimiento previo de a quién trata otro. Cuando ni un profesional ni un
paciente se nombran en la consulta, se exige al menos uno de los dos por
parte de administración —el propio documento de requisitos lo recomienda
para evitar un recorrido sin acotar de los turnos del inquilino—,
exigencia que nunca llega a manifestarse para un profesional porque su
propia identidad ya cumple ese rol de forma incondicional, se la nombre o
no en la consulta.

El segundo hallazgo de esa misma revisión —que un turno liberado por una
cancelación quedaba inmediatamente reservable por cualquiera, tanto en
modalidad manual de reasignación, donde el documento de requisitos exige
una retención de veinticuatro horas antes de que el sistema pueda volver a
ofrecerlo, como en la automática, mientras el algoritmo todavía recorre la
lista de espera— dio lugar más adelante a un ticket formal de corrección
sobre la tarea original del algoritmo de reasignación por prioridad. Al
retomar ese ticket se confirmó que la implementación ya estaba hecha,
fijada por la propia revisión el mismo día: una columna de fecha y hora en
el turno que expresa el plazo de retención, leída por el servicio de
disponibilidad como parte de su misma definición de "ocupado". Lo que
faltaba era la prueba directa de los tres criterios de aceptación que el
ticket fijaba en términos de ese servicio de lectura —un turno retenido
hace una hora no debe ofrecerse, uno retenido hace veinticinco sí, y la
modalidad automática no debe verse afectada—, cobertura que hasta entonces
sólo existía indirectamente, sobre el estado del turno cancelado o sobre
el chequeo interno de un instante puntual, nunca contra el propio cálculo
de franjas libres con una base de datos real. La corrección quedó así
acotada a tests: dos casos que fijan la marca de retención directamente en
los dos extremos del plazo de veinticuatro horas y verifican el resultado
de la consulta de disponibilidad, y una verificación del flujo de
cancelación real que confirma que la modalidad automática libera la
retención en cuanto concluye su propio recorrido de la lista de espera.

Una tercera auditoría automatizada, corrida el mismo día sobre `main`,
señaló un hallazgo de naturaleza distinta a los anteriores: no un
requisito sin implementar, sino la ausencia total de una funcionalidad ya
dada por cerrada. Reportó que el ABM administrativo del calendario de
feriados —controlador, servicio y las cuatro rutas de alta, consulta,
edición y baja— no existía en el código de `main`, pese a que el ticket
correspondiente figuraba como terminado; sólo encontró el modelo de datos
del feriado y su lectura de sólo lectura desde el cálculo de
disponibilidad. Se abrió un ticket formal para determinar con certeza el
estado real de esa funcionalidad antes de decidir cualquier acción sobre
el ticket original —reabrirlo, fusionar una rama pendiente o corregir un
cierre prematuro—, en lugar de confiar directamente en el hallazgo de la
auditoría. La verificación, hecha sobre una copia recién actualizada del
repositorio, encontró el controlador, el servicio y las cuatro rutas
presentes en `main`, incorporados por una fusión registrada el mismo día
en que corrió la auditoría; el ticket original no se cerró de forma
prematura ni quedó código huérfano en una rama sin fusionar; simplemente
la auditoría se ejecutó, con toda probabilidad, contra una copia del
repositorio anterior a esa fusión. No hizo falta entonces ningún cambio de
código ni de estado en Jira, sólo dejar registrada la verificación. El
episodio es afín a la lección ya dejada al implementar la máquina de
estados del turno —que una rama en curso debe compararse contra
`origin/main` recién traído y no contra una referencia local que no
avanza sola—, aplicada aquí no a un chequeo de conflictos antes de fusionar
sino a la interpretación de un hallazgo de auditoría: un reporte de
ausencia de código es tan dependiente de la frescura de la copia auditada
como un chequeo de conflictos, y merece la misma verificación explícita
antes de actuar sobre él, en particular antes de revertir el estado de un
ticket ya dado por terminado.

Una cuarta auditoría, dirigida esta vez puntualmente a la regla de
franja extra para paciente nuevo, encontró un hallazgo del primer tipo: un
campo de configuración que se persistía y se exponía sin que ninguna
lógica lo leyera. El diagrama de base de datos y la tarea que declaró la
configuración del profesional habían modelado la franja extra con dos
campos separados —una cantidad de horas y una modalidad de tres valores—,
pero al implementarse la regla de paciente nuevo la cantidad de horas
nunca se incorporó al cálculo: sólo la modalidad terminó gobernando dónde
se ubica el doble turno, exactamente como se describe más arriba en esta
misma sección. La auditoría no dio por sentado cuál de las dos lecturas
posibles correspondía —aplicar la cantidad de horas al cálculo, o
reconocerla como diseño descartado— y dejó la decisión, junto con su
justificación, a cargo de quien retomara el ticket. Releer el propio
documento de requisitos que dio origen a la regla de paciente nuevo
resolvió la pregunta: describe la franja extra únicamente en términos de
las tres modalidades de ubicación, y define el turno adicional con la
misma duración de consulta del profesional, sin ninguna referencia a una
cantidad de horas que ensanche o desplace ese turno. La cantidad en horas
no había quedado sin conectar por un olvido de implementación; había
quedado obsoleta en el momento en que la regla efectivamente
implementada resolvió el posicionamiento con las tres modalidades. Se
retiró entonces la columna con una migración que deja registrado el
motivo en su propio comentario, siguiendo el mismo criterio ya aplicado al
retirar el campo de diagnóstico agregado fuera de alcance en Plataforma
base, y se actualizaron en consecuencia el punto de configuración, la
respuesta que expone los datos del profesional y los datos de ejemplo
sembrados para el ambiente piloto.

Una quinta auditoría, de tipo multi-agente y con foco declarado en
multi-tenancy y seguridad, encontró un hallazgo distinto a los anteriores:
no un requisito sin implementar ni un dato huérfano, sino un chequeo de
autorización incompleto en un endpoint ya en producción. La consulta de
lista de espera por profesional aplicaba el chequeo de inquilino —que la
lista pedida pertenezca a la misma organización de quien pregunta— pero no
el chequeo de pertenencia dentro de ese inquilino, que sí aplicaban las
otras tres operaciones del mismo servicio (alta, reordenamiento y baja de
una entrada). La consecuencia era que un profesional autenticado podía
pedir la lista de espera de un colega de su propia clínica y recibir el
listado completo de pacientes en espera de ese colega, con quienes no
tenía ningún vínculo de tratamiento —una fuga de datos de pacientes entre
profesionales de la misma organización, distinta en naturaleza de las
fugas entre organizaciones que el chequeo de inquilino ya impedía. La
corrección reusó el mismo mecanismo de pertenencia que ya centralizaban
las otras tres operaciones del servicio, en vez de introducir un segundo
mecanismo de control de acceso —un guardián de ruta— para la misma regla
dentro del mismo módulo: la consulta ahora recibe también la identidad de
quien pregunta y aplica esa verificación antes de tocar la base de datos,
de modo que un profesional ajeno recibe una respuesta de acceso denegado
sin que la lista llegue siquiera a leerse. Se revisaron además el resto de
los accesos de lectura a la lista de espera dentro del módulo para
descartar el mismo hueco en otro lugar; los únicos otros puntos de lectura
resultaron ser internos al propio motor de reasignación, disparados por
eventos del sistema y no por un identificador de profesional que un
llamador externo pueda elegir, por lo que no compartían el problema.

Una sexta auditoría, dirigida esta vez al ángulo motor de turnos/crons,
encontró un hallazgo de una tercera naturaleza distinta a las cinco
anteriores: no un requisito sin implementar, un dato huérfano ni un
chequeo de autorización incompleto, sino dos operaciones del sistema —una
de este módulo, la reprogramación de turnos, y dos del módulo de
Notificaciones y Scheduler— que dejaron de coordinarse entre sí a medida
que se implementaron por separado. La reprogramación actualiza la fecha
de un turno sin tocar dos marcas de tiempo que sólo tienen sentido para
los trabajos programados: cuándo se le pidió confirmación al paciente y
cuándo se le envió el recordatorio. Mientras esas dos marcas existieron
en aislamiento no había ningún problema visible; el defecto sólo se
manifiesta en la intersección de ambos módulos, cuando un turno al que ya
se le pidió confirmación —o ya se le envió recordatorio— se reprograma
antes de que ese ciclo termine: el trabajo de auto-cancelación por falta
de respuesta cancelaba el turno reprogramado sin haber preguntado nunca
por la fecha nueva, y el de recordatorio se saltaba en silencio el aviso
de la fecha nueva por creer, con la marca de la fecha vieja todavía
puesta, que ya lo había enviado. La corrección resetea ambas marcas en el
mismo punto de escritura que cambia la fecha del turno, dentro de la
misma transacción, en vez de repartir la responsabilidad de mantener esa
invariante entre el punto que reprograma y cada uno de los trabajos que la
consumen — la propia guarda de idempotencia que cada trabajo ya usaba para
no repetirse dos veces es lo que, puesta de nuevo en su valor inicial,
hace que cada uno vuelva a tratar la fecha nueva como si nunca la hubiera
procesado.

La misma sexta auditoría encontró, dentro del mismo módulo de lista de
espera, un segundo hallazgo también nacido en la intersección de dos
módulos que se implementaron por separado: la baja de una entrada de la
lista de espera podía fallar con un error de integridad referencial sin
manejar en vez de completarse. Cuando un candidato recibe una oferta
automática de un turno liberado y la rechaza, o la oferta vence sin
respuesta, el registro de esa oferta queda en la base con su estado
final pero sigue apuntando a la entrada de lista de espera que la
originó —solo el camino de aceptación de una oferta limpiaba esa
referencia antes de borrar la entrada correspondiente, porque hasta
entonces era el único lugar del sistema que borraba una entrada de lista
de espera—. Una baja explícita posterior sobre esa misma entrada, pedida
por quien administra la lista, chocaba entonces con la restricción de
integridad que impide borrar un registro todavía referenciado, y el
candidato quedaba sin ninguna vía para salir de la lista de espera. La
corrección generaliza al camino de baja explícita el mismo mecanismo que
ya usaba el de aceptación: limpiar esa referencia dentro de la misma
transacción, inmediatamente antes de borrar la entrada, de modo que los
dos únicos puntos del sistema que borran una entrada de lista de espera
mantienen la invariante de la misma manera.

Una séptima auditoría, dirigida esta vez al ángulo de las convenciones
documentadas en el propio archivo de reglas del repositorio, encontró un
hallazgo distinto a los anteriores: no una omisión funcional ni una
integridad referencial rota, sino una traza de auditoría que registraba
más de lo que la propia regla del proyecto permite. La entrada que deja
la reprogramación de un turno anotaba, en su campo de detalle, los dos
timestamps involucrados —el horario anterior y el nuevo—, mientras que la
regla del repositorio es explícita en que ese campo debe nombrar qué
cambió, nunca el valor que tomó. El camino hermano de escritura de
campos sueltos del turno, usado por ejemplo al registrar el pago o la
orden de derivación, ya seguía la regla correctamente, de modo que la
reprogramación resultó ser el único punto de mutación de turnos que se
había apartado de ella. El motivo por el que importa: una exportación de
cumplimiento pensada para responder "qué cambió en este turno" terminaba
revelando, de paso, el propio dato personal —el horario de agenda del
paciente— que la regla existe para mantener fuera de esa columna. La
corrección reemplaza los dos timestamps por el nombre del único campo
que este flujo modifica, siguiendo el mismo patrón ya usado en el camino
hermano, sin alterar la lógica de reprogramación en sí.

La misma séptima auditoría, en su ángulo de reuso y simplificación,
encontró un hallazgo relacionado en cuatro puntos distintos del motor de
turnos y de la lista de espera: el aviso de que un turno fue
reprogramado, el pedido de confirmación previo a un reagendado
unilateral, el aviso de cancelación masiva por ausencia de un profesional
y la oferta de un turno liberado a un candidato de la lista de espera
armaban su texto a mano, en inglés, en vez de pasar por el motor de
plantillas de mensajes construido en la fase de notificaciones y
scheduler (sección 4.5). Dos de las cinco claves de ese motor —el aviso
de cancelación y la oferta de lista de espera— ya existían con su texto
en español y ya eran configurables por organización, pero sin ningún
punto del código que realmente las usara: sólo los dos trabajos
programados de confirmación y recordatorio pasaban efectivamente por el
motor, un desvío que sólo se nota leyendo en paralelo ambos módulos. El
efecto concreto es que una clínica que personalizara el texto de
cualquiera de estos cuatro mensajes en su configuración no veía ningún
cambio, y el texto en inglés incumplía además la convención del proyecto
de que el contenido cara al paciente debe estar en español. La corrección
agrega al catálogo las dos claves que todavía no existían —el aviso de
reprogramación y su pedido de confirmación previo— y hace que los cuatro
puntos rendericen su texto a través del motor antes de enviarlo, en vez
de construirlo por su cuenta.

Una octava auditoría, dirigida al ángulo de auditoría, fechas y reglas de
negocio tratadas como dato, encontró un hallazgo del mismo tipo que ya
había motivado la ventana mínima de cancelación configurable por
organización: la edad mínima de la modalidad "solo mayores", con la que
un profesional puede restringir la aceptación de pacientes nuevos a
adultos, estaba fijada como una constante de dieciocho años dentro del
código, comparada directamente contra la edad calculada del paciente en
dos puntos —la reserva de un turno y la revalidación de esas mismas
reglas al reprogramar el turno de un paciente nuevo—. A diferencia de un
tope anti-abuso, se trata de una regla de negocio real, la mayoría de
edad vigente, que un tenant white-label o uno radicado en una
jurisdicción con otra mayoría de edad no podía ajustar sin modificar el
código y volver a desplegar. La ventana mínima de cancelación, que vive
en el mismo archivo, ya resolvía exactamente este mismo problema para
otra regla: leer el valor desde la configuración de la organización, con
una constante como resguardo si la fila todavía no existe. La corrección
replica ese mecanismo sin variaciones para la edad mínima —misma clave
de configuración por organización, misma validación de que el valor
configurado sea un entero positivo antes de confiar en él, mismo
resguardo de dieciocho años— y reemplaza ambas comparaciones
hardcodeadas por una consulta a esa configuración. Una migración de
datos siembra el valor vigente para toda organización ya existente, con
el mismo razonamiento que la migración equivalente de la ventana de
cancelación: los datos de siembra del entorno de desarrollo no corren en
un entorno productivo, de modo que sin esa migración la regla sólo
seguiría existiendo como constante de código para cualquier organización
creada antes del cambio.

Una novena auditoría, dirigida esta vez al ángulo de completitud de
módulos respecto del anteproyecto, encontró un hallazgo de una naturaleza
distinta a las ocho anteriores: no un requisito sin implementar, un dato
huérfano, un chequeo de autorización incompleto ni una regla de negocio
hardcodeada, sino un cambio de esquema ya fusionado a la rama principal
sin ningún ticket ni entrada de bitácora que lo respaldara —un hueco de
trazabilidad documental, no funcional—. Una revisión previa del propio
esquema, la que dio origen a las restricciones de integridad reflejadas
más arriba en esta sección, había agregado tres restricciones `CHECK`
—sobre la duración de un turno, el rango de fechas de una ausencia y la
posición en la lista de espera— y había eliminado tres índices de una
sola columna sobre el identificador de organización que resultaban
redundantes frente a un índice compuesto ya existente en cada uno de los
tres modelos afectados. El cambio en sí es correcto y ya estaba verificado
contra la base de datos viva desde su fusión; lo que faltaba era
exclusivamente su documentación. La corrección consistió en escribir esa
documentación en forma retroactiva —tanto la entrada de bitácora
correspondiente como esta misma ampliación del capítulo—, sin modificar,
rehacer ni revertir el cambio de esquema en sí.

La misma novena auditoría examinó además por qué el mecanismo de captura
automática de la tesis, pensado precisamente para que un caso así no
ocurra, no lo había detectado. El hook de cierre de sesión que actúa como
red de seguridad de ese mecanismo compara dos marcas de tiempo: la del
último cambio de código y la de la entrada de bitácora más reciente del
componente, bloqueando el cierre cuando la primera es posterior a la
segunda. Esa comparación detecta que la bitácora quedó desactualizada en
términos de reloj, pero no si la entrada más reciente efectivamente
describe el cambio de código puntual que se acaba de hacer —dos
propiedades que el hook trataba, hasta este hallazgo, como si fueran la
misma—. En el caso del cambio de esquema, esto significó que el hueco dejó
de ser detectable en cuanto se escribió cualquier otra entrada de
bitácora del backend posterior a esa fusión, sin que el hook llegara nunca
a verificar que el cambio de esquema específicamente hubiera quedado
documentado. Corregir esa comparación para que evalúe cobertura en lugar
de sólo recencia es un cambio de diseño no trivial, ajeno al alcance
puramente documental de esta corrección, por lo que quedó registrado como
un ticket de seguimiento propio en lugar de resolverse dentro de esta
misma tarea.

Una décima auditoría, dirigida esta vez al ángulo de reuso,
simplificación y eficiencia, encontró un hallazgo de rendimiento en el
algoritmo de ranking de la lista de espera: por cada candidato de una
lista, el código consultaba por separado su vínculo con el profesional y
aplicaba sobre él, de a uno, la regla que actualiza el tipo de paciente
según su inactividad —pese a que esa regla ya estaba escrita para recibir
muchos vínculos de una sola vez y aplicarse sobre el conjunto completo
con una única escritura. El efecto práctico es que rankear una lista de
N candidatos costaba un número de consultas secuenciales proporcional a
N, y ese ranking se repite en cada paso del recorrido automático de la
lista —la cancelación original de un turno, y de nuevo cada vez que un
candidato rechaza una oferta o esta expira sin respuesta—, de modo que el
costo total de una reasignación con varios candidatos rechazando en
cadena crecía más rápido de lo necesario. La corrección reemplaza la
consulta y la aplicación de la regla por candidato con una carga
batcheada de todos los vínculos de la lista en una sola consulta y una
única aplicación de la regla sobre el conjunto, sin alterar el criterio
de ranking en sí ni el resultado que produce para una lista dada.

La misma décima auditoría encontró, en el mismo módulo, un segundo
hallazgo de eficiencia: la operación que reordena manualmente la lista de
espera de un profesional escribía la nueva posición de cada entrada una
por una, esperando la respuesta de la base de datos antes de emitir la
siguiente escritura, aun cuando esas N escrituras son independientes
entre sí —cada una toca una fila distinta identificada por su propio
identificador— y toda la operación corre dentro de una única transacción
con aislamiento serializable. Con el tope máximo de doscientas entradas
que ya regía este endpoint, un reordenamiento completo podía llegar a
serializar hasta doscientos viajes de red sucesivos en vez de solaparlos,
extendiendo sin necesidad cuánto tiempo permanece abierta esa transacción
—y con ella, el conjunto de bloqueos que retiene— en un endpoint
administrativo de uso frecuente. La corrección lanza las N escrituras en
paralelo dentro de la misma transacción en vez de esperarlas una por una,
sin alterar ni el resultado final del reordenamiento ni el manejo de un
conflicto de serialización, que sigue resolviéndose exactamente igual que
antes.

Una undécima auditoría, esta vez de contraste entre el comportamiento
implementado y el texto del SRS, encontró que la retención de veinticuatro
horas de la modalidad manual de reasignación —descrita más arriba— tenía un
alcance mayor que el que la regla admite. El SRS define esa ventana como una
restricción sobre el bot: ante una cancelación, la franja *queda libre en la
agenda del profesional para que la asigne al paciente que desee*, y lo único
que la ventana impide es que el bot la ofrezca durante ese lapso, dándole
tiempo al profesional de asignarla por su cuenta. La implementación, en
cambio, registraba de la retención únicamente su vencimiento, y el predicado
que decide si un instante está ocupado —compartido, deliberadamente, entre el
listado de disponibilidad y los caminos de escritura, para que ambos no
puedan discrepar sobre qué significa "libre"— trataba cualquier turno
cancelado bajo retención vigente como ocupado sin distinguir quién estaba
preguntando. El resultado invertía el propósito de la regla: la ventana
pensada para reservarle la franja al profesional era exactamente lo que le
impedía usarla, y el rechazo se le presentaba además afirmando que ya tenía
un turno reservado o confirmado en un horario que su agenda mostraba libre.

El hallazgo señala un límite del principio de predicado compartido tal como
estaba aplicado. Compartir la definición de "ocupado" entre lectura y
escritura es correcto y sigue siéndolo —es lo que impide ofrecer un horario
que la reserva luego rechazaría—, pero presupone que "ocupado" es una
propiedad del instante y no de la relación entre el instante y quien
pregunta. Una retención no es una propiedad del instante en ese sentido: es
una restricción dirigida a un actor concreto. El diseño anterior no podía
expresar esa dirección porque la retención se representaba con un único dato,
su vencimiento, que dice cuánto dura pero no a quién alcanza.

La corrección introduce ese segundo dato. Cada retención pasa a registrar
también su motivo —reasignación manual, u oferta automática en curso—, y el
predicado compartido pasa a recibir de quién proviene la consulta: la oferta
del bot, o una asignación directa en la que el profesional o un administrativo
nombran ellos mismos el instante. La oferta del bot sigue viendo ocultas
ambas clases de retención, que es lo que la regla del SRS exige. La
asignación directa queda bloqueada únicamente por una retención de oferta
automática, y la razón por la que esa sí bloquea es simétrica a la anterior:
un recorrido automático en curso tiene un candidato que puede estar aceptando
en ese mismo momento, y una reserva manual por encima dejaría a dos pacientes
creyendo tener el mismo horario. Es decir, la distinción no consiste en que
las retenciones dejen de bloquear escrituras, sino en que cada una bloquee a
quien fue creada para bloquear.

El parámetro que identifica al llamador se declaró obligatorio en lugar de
asumir un valor por omisión. Un valor por defecto habría reintroducido en
silencio el mismo defecto: un camino de código que no declara de qué lado de
la distinción está la obtendría mal sin que nada lo señalara. La consecuencia
práctica es que, cuando la capa conversacional reserve turnos en nombre del
paciente sobre la agenda que el propio bot ofrece, ese camino deberá
declararse como oferta del bot y no como asignación directa, o el chatbot
ocuparía justamente el horario que el SRS reserva para la mano del
profesional.

Los dos datos que describen una retención —vencimiento y motivo— quedan
además atados entre sí por una restricción de integridad en la base de datos,
que obliga a que se escriban y se limpien juntos. La elección no es
cosmética: una fila con vencimiento y sin motivo dejaría de emparejar con el
filtro por motivo, y el turno que el bot no debe ofrecer volvería a ser
ofrecible —es decir, la inconsistencia de datos se manifestaría exactamente
como el defecto que esta corrección elimina. Se prefirió declarar el motivo
como dato propio de la retención antes que derivarlo de la modalidad
configurada en el profesional, porque esa modalidad es su configuración
actual y puede cambiar después de colocada una retención: lo que hace falta
registrar no es cómo está configurado el profesional hoy, sino qué originó la
retención que está en vigor.

La corrección cierra el defecto en el backend, pero su consecuencia alcanza
a una capa que todavía no se construyó, y conviene dejarla asentada aquí
porque se decidió junto con ella. La ruta que publica los horarios libres de
un profesional responde hoy con el acceso del bot para todos los llamadores
por igual, de modo que un horario retenido queda oculto también para la
aplicación del profesional. Eso es correcto para el chatbot y no lo es para
la aplicación, por el mismo motivo que originó esta corrección: la ventana de
veinticuatro horas existe para darle tiempo al profesional de asignar ese
horario a mano, y un selector que no se lo muestra anula la ventana
exactamente como lo hacía el rechazo, una capa más arriba. Como la reserva
directa ya funciona, el horario queda reservable pero no listado —el peor de
los dos estados, porque sólo lo aprovecha quien ya sabe que debe escribir la
hora—. Queda registrado, entonces, como requisito de la fase de la aplicación
móvil y no como alternativa a evaluar: el selector debe ofrecer ese horario,
pidiéndolo con el acceso de asignación directa que el servicio ya sabe
responder. Ese requisito arrastra dos condiciones que no son preferencias.
La primera es que la variante debe negarse al rol bajo el cual corren los
procesos automáticos y correrá el chatbot, porque concedérsela le devolvería
justamente el horario que el SRS reserva para la mano del profesional —y la
ruta está hoy abierta a cualquier usuario autenticado de la organización, de
modo que la restricción hay que agregarla y no se hereda—. La segunda es que
la respuesta debe poder indicar que un horario está retenido, para que la
aplicación lo distinga de una hora libre cualquiera: un profesional que no
puede diferenciarlos podría suponer que el bot se lo quitará, que es
precisamente la incertidumbre que la ventana existe para evitar.

La misma auditoría encontró un defecto de naturaleza distinta a los
anteriores, no en una regla mal aplicada sino en una configuración que nunca
llegaba a aplicarse. La fuente de verdad distingue dos parámetros de agenda
del profesional y los ilustra con dos ejemplos que nombran ambos: atención
cada una hora con sesiones de cuarenta y cinco minutos, o cada treinta
minutos con sesiones de veinte. Cada ejemplo separa cada cuánto se abre un
horario ofrecible —la cadencia— de cuánto dura la sesión que lo ocupa. La
etapa de configuración del profesional ya había separado ambos datos en el
modelo, tras detectar que el diseño inicial los colapsaba en uno solo, y la
había dejado registrada como configuración destinada a la futura generación
de agenda. Esa generación se construyó después, y avanzó siempre con la
duración de la sesión: la cadencia quedó como un dato que el profesional
podía guardar y que no cambiaba nada de lo que veía.

La corrección hace de la cadencia el paso entre inicios de turno
consecutivos, dejando la duración de la consulta como longitud de la sesión y
como valor informado en cada franja —es el dato que el asistente comunica al
paciente al confirmar, de modo que la cadencia no debía filtrarse a la
respuesta—. La condición de corte de cada bloque de atención sigue exigiendo
que entre la sesión completa y no la cadencia, de manera que un bloque de
09:00 a 17:00 con cadencia de sesenta minutos y sesiones de cuarenta y cinco
ofrece hasta las 16:00 y no un inicio a las 17:00. Un profesional sin cadencia
configurada conserva exactamente la agenda anterior, porque el paso vuelve a
caer en la duración.

Lo que hizo que el defecto sobreviviera no fue una fórmula equivocada sino
una duplicación. Existían dos recorridos que producían instantes de turno
—el de la agenda ordinaria y el de la grilla sobre la que se apoya la regla
de doble franja para paciente nuevo—, cada uno con su propia copia del paso,
de modo que la cadencia tenía que ser incorporada dos veces y no lo fue en
ninguna. La corrección los unificó en un único recorrido que devuelve la
grilla completa de instantes por día: la agenda ordinaria es esa grilla menos
lo que ya está ocupado, y la regla de doble franja necesita la grilla sin esa
resta, porque debe distinguir "el primer turno del día está tomado" —caso en
que no ofrece nada— de "ese turno no existe en la grilla", distinción que la
lista de franjas libres no puede hacer, ya que ambos casos se le presentan
igual, como ausencia. La lectura e interpretación del par de configuraciones
se concentró además en un módulo compartido que consumen tanto el servicio de
disponibilidad como el de turnos, de modo que los instantes que la agenda
ofrece y los que una reserva ocupa provienen de una única definición.

Esa segunda propiedad no es un refinamiento sino una condición de corrección,
y lo ilustra el punto donde el defecto tenía su consecuencia más seria. La
reserva de una primera sesión validaba el instante de inicio contra la grilla
de paciente nuevo y luego derivaba el segundo turno del par sumando la
duración de la sesión. Con cadencia de sesenta y sesiones de cuarenta y
cinco, eso habría escrito el segundo turno en un instante que la agenda no
ofrece y que ninguna consulta de disponibilidad vuelve a mostrar, solapado
además con el horario siguiente, que sí continúa ofreciéndose porque la
verificación de ocupación compara instantes exactos y no intervalos. Es
decir, hacer efectiva la cadencia sin corregir también ese punto habría
abierto un camino de doble reserva que antes no existía —no porque el cálculo
fuera correcto, sino porque la cadencia no llegaba a producir la
discrepancia—. Por el mismo motivo el emparejamiento de la regla de doble
franja pasó a exigir que los dos turnos disten una cadencia y no una
duración: la fuente de verdad pide "dos turnos consecutivos de su agenda", y
en una agenda con cadencia el turno siguiente empieza una cadencia después.

Hacer efectiva la configuración obligó por último a acotarla. Mientras la
cadencia no se usaba, el par no podía contradecirse en ningún efecto
observable; al usarse, una cadencia menor que la duración de la sesión abre
el turno siguiente mientras la sesión anterior todavía transcurre, y la
agenda pasa a ofrecer dos horarios solapados que —de nuevo por comparar
instantes exactos— son ambos reservables. Se agregó entonces la invariante de
que la cadencia no sea menor que la duración, con valores iguales admitidos,
que son la agenda consecutiva de siempre. La comprobación se ubicó en el
servicio y no en la validación del cuerpo del pedido porque abarca el par tal
como quedará almacenado: la actualización de configuración es parcial y puede
traer una sola de las dos columnas, de modo que una validación que sólo
mirara el pedido se satisfaría enviando las dos mitades por separado. Eso la
convierte en una invariante de lectura y escritura, y se ejecuta dentro de la
transacción serializable que ese punto de acceso ya abría por otra
comprobación, para que dos actualizaciones concurrentes —una fijando la
duración, otra la cadencia— no puedan leer cada una un estado que permite su
propia escritura y dejar entre ambas un par que ninguna habría aceptado. Se
descartó expresarla como restricción de integridad en la base de datos:
ambas columnas son anulables hasta que la configuración las fija, la mitad no
configurada no puede contradecir a la otra, y una comprobación de tabla
debería tolerar los estados intermedios sin poder distinguir después cuál de
las dos mitades el operador acaba de mover.

Otra revisión del motor de turnos, parte de la misma auditoría, expuso que la regla de feriados, que
el servicio de disponibilidad aplica tanto al construir la agenda ofrecible
como al verificar un instante puntual, no alcanzaba al motor de reasignación
de la lista de espera. La causa es la misma decisión de arquitectura que se
describió al presentar ese motor: para evitar un ciclo de importación con el
módulo de turnos, el motor escribe directamente sobre la tabla de turnos, y
por esa vía quedaba fuera de la única verificación que aplica la regla. El
escenario que ello habilita se apoya en un segundo hecho del sistema, a
saber, que dar de alta un feriado no cancela los turnos ya reservados en esa
fecha: un turno agendado con anticipación puede quedar sobre una fecha
declarada feriado después y, si el paciente original lo cancela, la
reasignación automática podía asignárselo a un integrante de la lista de
espera sobre un día en que la clínica no atiende.

La corrección introduce la verificación en dos momentos distintos, con
respuestas deliberadamente distintas. En el paso de ofrecimiento la
condición se comprueba una vez por recorrido, antes de contactar a nadie:
que la fecha sea feriado es una propiedad de la franja liberada y no del
candidato, idéntica para toda la lista, de modo que comprobarla por candidato
sólo multiplicaría las consultas y llevaría a ofrecer sucesivamente a cada
integrante un turno que la clínica no podría honrar, reteniendo entretanto
una franja inutilizable durante toda la ventana de respuesta de cada uno.
Verificada la condición, si la fecha es feriado no se registra oferta alguna
y la retención sobre la franja se libera de inmediato. En el paso de reserva
la condición se comprueba nuevamente, esta vez dentro de la misma transacción
que crea el turno, porque el alta del feriado puede ocurrir mientras una
oferta ya emitida espera respuesta; allí la operación falla de forma
explícita y libera la retención, en lugar de reservar en silencio.

Dos aspectos de esa corrección merecen constancia por no ser evidentes. El
primero es que no se reutilizó la verificación de franja libre, que es la que
aplican las demás rutas de escritura y la que la formulación literal del
requerimiento sugería emplear. Esa verificación considera ocupada una franja
tanto cuando existe un turno vivo sobre ella como cuando existe un turno
cancelado bajo una retención de reasignación vigente; ahora bien, el turno
que el motor está reasignando es exactamente eso, una fila cancelada que el
propio motor retuvo al iniciar el recorrido, de modo que la comprobación lo
haría colisionar consigo mismo y devolvería "ocupada" de manera determinista.
Emplearla habría inutilizado por completo la reasignación automática en lugar
de corregir el defecto. Se extrajo entonces la mitad pertinente —la consulta
al calendario de feriados— a un método propio del servicio de
disponibilidad, que la verificación de franja libre pasa a consumir
internamente; se descartó replicar la consulta en el módulo de lista de
espera, pese a estar admitido, porque una tercera definición de la misma
regla es precisamente la divergencia que el criterio de definición única
busca evitar.

El segundo aspecto concierne al tratamiento de la falla en el paso de
reserva. Consignar la oferta como rechazada y avanzar al siguiente candidato
resultaría cómodo, pero introduciría en el registro de auditoría un rechazo
que el paciente nunca expresó, cuando en rigor aceptó y fue la franja la que
dejó de existir; dado que la trazabilidad exigida por la Ley 25.326 se apoya
en que ese registro refleje lo ocurrido, la oferta permanece aceptada y la
falla se propaga como excepción. Por análoga razón, la liberación de la
retención se acotó mediante un tipo de error específico a la causa de
feriado: un cambio de estado concurrente indica que la franja pertenece a
quien la tomó, y liberarla allí la expondría además a la agenda del
asistente, mientras que un fallo de escritura del registro de auditoría no
debe quedar enmascarado.

Cabe señalar que esta corrección impide que la reasignación agregue turnos
nuevos sobre un feriado, pero no altera la situación de los turnos ya
agendados sobre una fecha declarada feriado con posterioridad, que
permanecen en la agenda. Esa carencia del alta de feriados queda registrada
como observación pendiente.

La misma revisión expuso una segunda omisión en el motor de reasignación,
esta vez en el orden mismo en que recorre la lista de espera. La
especificación del algoritmo fijó dos criterios de prioridad: la que el
profesional carga a mano sobre su relación con un paciente determinado, y el
tipo de vínculo, que distingue al paciente recurrente del nuevo y que el
sistema deriva por sí mismo de las consultas registradas. La implementación
cargaba ambos datos —la estructura que representa a un candidato del ranking
declara los dos campos y la consulta los resuelve juntos—, pero el comparador
que ordena a los candidatos leía únicamente la prioridad explícita y, tras
ella, el orden de llegada a la lista. El tipo se escribía y no se volvía a
leer en ninguna parte. Como la prioridad explícita es opcional y se asigna a
mano, el caso ordinario es que ningún candidato la tenga, y en ese caso la
lista quedaba ordenada sólo por orden de llegada: un paciente recurrente de
años no obtenía ventaja alguna sobre uno nuevo que se hubiera anotado antes.
El criterio quedaba incumplido sin que nada fallara.

La corrección incorpora el tipo como escalón intermedio del comparador, entre
la prioridad explícita y el orden de llegada. Esa ubicación no es arbitraria:
la prioridad que el profesional asigna es una decisión deliberada sobre un
paciente concreto, mientras que el tipo es una condición general que el
sistema infiere, de modo que anteponer el tipo subordinaría lo específico a lo
automático y dejaría a un paciente nuevo marcado como urgente detrás de
cualquier recurrente sin prioridad. El orden resultante queda entonces en
cuatro escalones —prioridad, tipo, orden de llegada y fecha de creación del
registro—, cada uno desempatando al anterior, y se expresó como una función
pura con nombre, extraída del ordenamiento, junto a la que ya traducía la
prioridad a un peso comparable.

Un aspecto de esta corrección merece constancia por no ser evidente en el
punto donde se compara: el tipo que el comparador lee no es el almacenado en
la relación sino el vigente. Los vínculos de los candidatos se cargan por la
vía que aplica antes la regla de inactividad descripta en el módulo de
Pacientes, de manera que un vínculo registrado como recurrente cuya última
consulta es anterior al umbral del inquilino ya fue degradado a nuevo cuando
llega al ranking. Sin ese orden, la corrección habría otorgado ventaja en la
lista de espera a pacientes que el resto del sistema ya considera nuevos, es
decir, habría hecho que el motor de reasignación contradijera a las demás
lecturas del mismo dato.

Corresponde señalar, por último, cómo se resolvió una ambigüedad de la
formulación original del requerimiento, que enunciaba la regla como que los
pacientes recurrentes tienen prioridad sobre los nuevos *si el profesional así
lo configuró*. El sistema no contaba con ningún parámetro que activara o
desactivara esa preferencia, de modo que la condición no correspondía a nada
existente y admitía dos lecturas: agregar la configuración faltante, o
entender la regla como incondicional. Consultada la dueña del producto, se
confirmó lo segundo. Se descartó por lo tanto agregar la columna, en una
decisión que conviene distinguir del criterio general adoptado en este
trabajo, según el cual las reglas de negocio se expresan como datos
configurables antes que como condicionales fijos en el código: ese criterio
rige sobre aquello que la clínica efectivamente decide, y una opción que nadie
va a modificar no es configuración sino un parámetro muerto —una columna, un
campo del punto de acceso de configuración, un campo de la respuesta y las
pruebas de todos ellos— sosteniendo una decisión ya tomada.

La misma auditoría alcanzó también a la franja extra para paciente nuevo
descrita más arriba en esta misma sección, con un hallazgo que contradice de
raíz la razón de ser de la regla: el cálculo de los dos primeros modos
—primer turno del día, último turno del día— anclaba el doble turno al
primer o al último turno *real* de la grilla de horario habitual, tal como se
explicó al presentarlos, pero "real" ahí significaba únicamente "el turno que
la grilla habitual efectivamente ofrece", no "un turno agregado por fuera de
ella". Con un horario de nueve a once y sesiones de treinta minutos, el modo
primer turno del día terminaba ofreciendo las nueve en punto —el mismo
horario que cualquier paciente que ya está en tratamiento podía reservar—, en
lugar de una franja anterior a las nueve que nadie más disputa; la propia
prueba unitaria escrita para el modo lo confirmaba sin que nadie lo advirtiera
como error, devolviendo las nueve y no las ocho. El defecto invertía
exactamente el propósito documentado de la regla, que existe para que una
primera sesión —más propensa a extenderse— no le coma capacidad al resto de
la jornada.

La corrección calcula, para estos dos modos exclusivamente, un par de
instantes por fuera de la grilla habitual: para primer turno del día, el par
que termina exactamente donde empieza el primer bloque de horario
configurado; para último turno del día, el que empieza exactamente donde
termina el último. Ambos separados entre sí por la misma cadencia que separa
a cualquier par de turnos consecutivos de la agenda —el mismo criterio de
espaciado que ya había fijado la corrección de la cadencia, más arriba en
esta sección—, de modo que el tamaño del bloque extra sigue siendo el que ya
se había decidido, dos veces la duración de la consulta, ahora efectivamente
ubicado fuera de la franja habitual y no reutilizándola. El efecto colateral
de la implementación anterior —negar el doble turno por completo si el
cálculo de disponibilidad habitual no tenía nada libre ese día, porque el
cálculo de los dos modos dependía de ese resultado para todo lo demás—
también se corrigió: como el par ya no depende de ningún turno de la grilla
habitual, sigue ofreciéndose aun en una jornada completamente reservada, que
es justamente el escenario para el que la regla existe.

Una revisión posterior de las cuatro rutas de administración del calendario
de feriados expuso que la restricción al rol administrador, razonable para
las tres escrituras, alcanzaba también a la lectura sin ninguna excepción, y
que ninguna otra ruta del sistema exponía el calendario a un profesional: ni
la disponibilidad ni el listado general de turnos devuelven una marca de "día
feriado". El documento de requisitos prevé que la futura vista de agenda de
la aplicación móvil del profesional —todavía no implementada— marque los
feriados con color, precondición que sin una ruta de lectura accesible no
podía cumplirse. La corrección amplía el rol de la lectura mediante un
decorador de roles declarado sobre el propio método, que se resuelve antes
que el del controlador; las tres escrituras conservan el rol administrador
exclusivo. Al tratarse de una anulación puramente de autorización, no hizo
falta tocar el servicio: el listado ya resolvía sus resultados a través del
cliente de Prisma acotado por inquilino, de modo que un profesional, igual
que un administrador, sólo alcanza a ver los feriados de su propia
organización. La alternativa de incorporar el feriado a la respuesta de
disponibilidad o de turnos, que el propio requerimiento contemplaba, se
descartó por acoplar una preocupación administrativa a dos contratos ya
probados con otro propósito; también se descartó exponer el listado bajo una
ruta nueva sin el prefijo administrativo, por no haber en el sistema
precedente de un mismo recurso bajo dos rutas según el rol que lo consulta,
cuando el patrón ya establecido para un recurso que ambos roles comparten es
una única ruta con el rol declarado por operación.

Una auditoría posterior sobre el ciclo de vida del turno confirmó que el
bloqueo del adaptador provisorio de confirmación de reprogramación, descrito
más arriba como una situación transitoria equivalente a la que en su momento
tuvo la reasignación automática, nunca llegó a resolverse con la misma
oportunidad: mientras el puerto de la lista de espera ya había sido
rediseñado para dejar de bloquear, el de reprogramación seguía
respondiendo que no de forma incondicional, de modo que tanto la
reprogramación individual por administración o por el propio profesional
como la reorganización manual de la agenda fallaban siempre, sin
excepción, sobre un punto de acceso que el sistema ya exponía como
disponible. La corrección aplicó al puerto de reprogramación exactamente el
mismo rediseño asíncrono que la lista de espera ya tenía: en lugar de
preguntar y esperar la respuesta dentro del mismo pedido HTTP, el punto de
acceso registra la oferta de reprogramación —con la fecha anterior y la
nueva, y el turno y el paciente a los que se refiere— y devuelve de
inmediato una respuesta que declara explícitamente el turno como pendiente
de confirmación, sin tocar todavía su fecha. Un método nuevo, separado de la
escritura que aplica el cambio, resuelve la oferta cuando la confirmación
finalmente llega; ese método hoy sólo lo invocan las pruebas, porque el
canal real de respuesta del paciente por WhatsApp continúa sin existir,
exactamente la misma situación en la que se encontraba el método
equivalente de la lista de espera antes de que un trabajo posterior le
conectara un webhook real.

La diferencia deliberada respecto del rediseño de la lista de espera es que
éste no incorporó ningún trabajo programado que expire una oferta de
reprogramación no respondida. La lista de espera sí tiene ese trabajo,
porque el documento de requisitos fija en cuatro horas el tiempo que un
candidato tiene para responder antes de que la oferta pase al siguiente; la
reprogramación, en cambio, no tiene en el documento de requisitos ningún
plazo equivalente, así que la corrección no inventó uno. Una oferta de
reprogramación queda entonces pendiente indefinidamente hasta que el canal
real la resuelva o hasta que un trabajo futuro decida, con un requisito que
hoy no existe, cuánto tiempo es razonable esperar. Esa es precisamente la
alternativa que el propio hallazgo de la auditoría contemplaba —un estado
explícito de "confirmación pendiente" en lugar de un fallo inmediato— y la
que se adoptó: un turno que nunca recibe respuesta queda visiblemente sin
reprogramar, nunca con una reprogramación fingida ni con un pedido que el
llamante deba interpretar como un error del sistema.

Una revisión posterior retomó la carencia que había quedado señalada como
observación pendiente al describir la corrección del motor de reasignación,
más arriba en esta misma sección: dar de alta un feriado no cancelaba los
turnos RESERVADO o CONFIRMADO que ya existían sobre esa fecha, para ningún
profesional de la organización. Aquella corrección impedía que la
reasignación agregara turnos nuevos sobre un feriado ya declarado, pero
dejaba intacta la otra mitad del problema: un turno agendado con semanas de
anticipación permanecía en la agenda del profesional aunque la fecha se
declarara feriado después, disparaba el recordatorio y el pedido de
confirmación de los trabajos programados correspondientes, y el paciente
terminaba presentándose un día en que la clínica no atendía.

La corrección reutiliza el patrón que ya resolvía el caso análogo de la
ausencia de un profesional, con una diferencia de alcance: mientras que la
ausencia cancela los turnos de un único profesional dentro de un rango de
fechas, el feriado cancela los de todos los profesionales de la organización
sobre una única fecha, porque el calendario de feriados es una propiedad del
inquilino entero y no de un profesional en particular. Cada turno afectado se
cancela en su propia transacción, con su propio bloque de manejo de errores,
de modo que un conflicto de concurrencia sobre uno de ellos no impide que el
resto de la fecha se cancele ni hace fallar el alta del feriado que lo
dispara. Se agregó un motivo de cancelación nuevo al enumerado existente
—hasta entonces distinguía sólo la ausencia del profesional y la falta de
confirmación— para que la auditoría y los reportes puedan distinguir también
esta causa, y la cancelación dispara el mismo aviso al paciente y el mismo
enganche hacia el motor de reasignación que dispara una cancelación
ordinaria. Sobre este último punto la decisión fue deliberada, no heredada
por omisión: desde que el motor de reasignación aprendió a reconocer un
feriado, en la corrección descrita más arriba, dispararlo sobre una fecha que
ya es feriado es inocuo —el motor libera la retención sin ofrecérsela a
nadie—, de modo que mantenerlo evita construir un mecanismo de aviso y
reasignación propio para este tercer origen de cancelación en lugar de
reutilizar el que ya sirve a los otros dos.

A diferencia de la ausencia, publicar la cancelación a través de un puerto de
extensión propio no era aquí indispensable para evitar un ciclo de
importación: el módulo de turnos no depende del de feriados por ningún otro
motivo, de modo que este último podría haber importado directamente el
primero sin cerrar ningún ciclo. Se mantuvo, sin embargo, la misma forma de
extensión que ya usa la ausencia, por la razón que motivó esa decisión de
arquitectura desde el principio: que un módulo señale un hecho propio sin
conocer ni depender de la lógica de quien reacciona a él. El módulo de
feriados sigue así sin saber qué hace el de turnos con la fecha que declara.

Quedaron deliberadamente fuera de esta corrección dos preguntas que el propio
hallazgo planteaba. La primera es qué ocurre al eliminar un feriado: los
turnos que su alta canceló no se restauran solos, la misma decisión ya
tomada para la ausencia por la razón simétrica —reclamar el mismo horario
podría ya no ser posible—, documentada explícitamente en lugar de asumida
por omisión. La segunda es si un feriado declarado sobre una fecha pasada
debía tratarse distinto: no fue necesario decidirlo aparte, porque el filtro
por estado RESERVADO/CONFIRMADO ya excluye por sí solo cualquier turno que el
paciente haya completado o al que haya faltado, de modo que un alta
retroactiva sólo alcanza a turnos que nadie resolvió de una forma u otra.

Una revisión posterior de la misma auditoría encontró que ambas cascadas de
cancelación —la de la ausencia y, ya extendida por la corrección anterior, la
del feriado— compartían un mismo punto ciego: las dos se disparan después de
que la propia transacción que registra la ausencia o declara el feriado ya
confirmó, en la misma petición HTTP. Si ese disparo fallaba antes de leer
siquiera qué turnos están afectados —un error transitorio de conexión a la
base de datos—, la cascada completa no llegaba a ejecutarse, la petición
terminaba en un error que contradecía el alta ya persistida, y no existía
ninguna forma de volver a pedirla: reintentar la misma petición fallaba por
el propio chequeo que prueba que la ausencia o el feriado ya existen.

La corrección introduce, por primera vez en este código base, un patrón de
*outbox transaccional*: una fila que registra "esta cascada de cancelación
queda pendiente" se escribe dentro de la misma transacción que crea la
ausencia o el feriado, de modo que ese hecho no puede perderse en un corte
entre esa escritura y el disparo del evento que la desencadena. El camino
habitual, de baja latencia, sigue intacto: apenas la transacción confirma, se
publica el evento y la cascada corre de inmediato como antes. La novedad es
que, si esa ejecución inmediata falla, el error queda registrado sobre esa
misma fila en lugar de propagarse a la petición original —que no debe
fallar por un problema posterior a su propio éxito—, y un trabajo programado
nuevo, con la misma cadencia de quince minutos que el resto de los trabajos
de este módulo, barre periódicamente las filas que quedaron pendientes y
vuelve a intentar exactamente la misma cascada. El reintento es seguro sin
necesidad de un mecanismo adicional de idempotencia: ambas cascadas sólo
tocan turnos que siguen reservados o confirmados, así que un turno que una
ejecución anterior ya canceló deja de aparecer en la siguiente.

Se descartó deliberadamente la otra alternativa que el propio hallazgo
proponía, mover la cancelación a la misma transacción que registra la
ausencia: hacerlo habría exigido que el módulo de profesionales (y el de
feriados) conocieran directamente la lógica de cancelación de turnos,
rompiendo el límite que el uso de un puerto de extensión existe justamente
para sostener —que un módulo señale un hecho propio sin depender de la
lógica de quien reacciona a él—. La fila de outbox resuelve el mismo
problema de durabilidad sin ese acoplamiento: quien la escribe conoce sólo
los mismos datos que ya lleva el evento, nunca la cancelación en sí.

Aprovechando que las dos cascadas —ausencia y feriado— resultaron ser, en la
práctica, casi el mismo código con una única diferencia real de alcance (un
profesional frente a todos los de la organización), la corrección extrajo
primero su lógica común a un único método compartido antes de envolverlo con
la protección de reintento, de modo que esa protección se escribe una sola
vez y no se duplica entre ambas cascadas.

Una tercera revisión de la misma auditoría encontró dos carencias más,
independientes entre sí, sobre estos mismos dos módulos. La primera afectaba
a la edición y a la baja de un feriado: ambas resolvían la fila con una
lectura previa a cualquier transacción y recién después abrían una
transacción propia para escribir sobre el identificador ya leído, en lugar de
tratar la lectura y la escritura como una única operación atómica. Dos
peticiones concurrentes sobre la misma fecha —dos bajas, o una edición y una
baja— podían pasar esa lectura antes de que la otra confirmara y competir
después por la escritura: la que llegaba en segundo lugar encontraba la fila
ya borrada y el error de Prisma correspondiente, sin capturar, se propagaba
como un error interno del servidor en lugar de responder que el recurso ya no
existe o que hubo un conflicto que amerita reintentar. La corrección movió la
lectura adentro de la misma transacción serializable que ya envuelve la
escritura, reutilizando el mismo mecanismo que ya protege la creación de una
ausencia o el reemplazo de la grilla horaria: con la lectura y la escritura
como una sola unidad, una fecha ya inexistente al momento en que la
transacción toma su fotografía es simplemente un recurso no encontrado, y un
conflicto genuino con otra transacción concurrente sobre la misma fila es el
error de reintento que ese mecanismo ya sabe traducir — nunca más un error
interno sin explicar.

La segunda carencia afectaba a la ausencia: no existía ninguna forma de
editarla, solo de darla de alta o de baja. Extender una ausencia un solo día
—el caso concreto que motivó el hallazgo— exigía darla de baja y volver a
darla de alta, lo que además de perder el motivo original descartaba los
turnos que la cascada de la ausencia original ya había cancelado —retirar una
ausencia, por decisión ya tomada y documentada, no restaura lo que su alta
canceló— y volvía a barrer el rango completo nuevo en busca de turnos por
cancelar, en lugar de acotarse a los días que la edición realmente agrega. La
corrección agregó una operación de edición que acepta cualquier subconjunto
de fecha de inicio, fecha de fin y motivo, reutilizando el mismo chequeo de
solapamiento que ya usa el alta —ahora excluyendo la propia fila que se
edita— dentro de la misma clase de transacción serializable, por la misma
razón: que ninguna ausencia se superponga con otra es un invariante de
lectura y escritura que una transacción ordinaria no alcanza a proteger bajo
concurrencia.

El punto no evidente de esta segunda corrección es cómo decide qué cascada de
cancelación disparar. En lugar de repetir el disparo del alta sobre el rango
completo de la ausencia ya editada, se calcula primero el sub-rango de días
que el rango nuevo cubre y el anterior no —ninguno si la edición solo achica
el rango o lo deja igual, uno si lo agranda por un único extremo, dos si lo
agranda por ambos extremos a la vez, o el rango completo si la edición lo
traslada a un período que no toca en absoluto al anterior— y solo por esos
días efectivamente nuevos se dispara la misma cascada que ya dispara el alta,
a través del mismo evento y el mismo adaptador, sin necesidad de un tercer
mecanismo. Un recorte del rango no restaura los turnos que ya se habían
cancelado, la misma decisión, ahora extendida, que ya regía para la baja
completa de una ausencia.

Una cuarta revisión de la misma auditoría volvió sobre la verificación de
franja libre y sobre el motor de reasignación automática, señalando que
ninguno de los dos alcanzaba a la ausencia del profesional, la misma omisión
que antes se había corregido para el feriado. El servicio de disponibilidad
ya excluía la ausencia al construir la agenda ofrecible, de modo que un
profesional ausente no aparecía disponible en el calendario que consulta un
paciente o la aplicación; pero esa exclusión no alcanzaba a la verificación
de instante puntual que las rutas de escritura consultan cuando reciben una
fecha y hora ya elegidas, de modo que un administrador o el propio
profesional podían reservar, o reprogramar, directamente sobre un día de
ausencia con solo nombrarlo. La segunda mitad del hallazgo reproducía el
escenario ya corregido para el feriado, ahora con la ausencia como causa: la
cascada de cancelación que una ausencia dispara sobre los turnos ya
reservados en su rango (descrita más arriba en esta misma sección) libera
esas franjas, y el motor de reasignación, que sólo comprobaba el feriado
antes de reofrecerlas a la lista de espera, podía ofrecer —y dejar aceptar—
exactamente esas franjas dentro del mismo rango que la ausencia acababa de
vaciar.

La corrección extiende a la ausencia el mismo mecanismo de dos verificaciones
ya descrito para el feriado, en los mismos dos puntos. Se agregó al servicio
de disponibilidad un método propio para la ausencia, con la misma razón de
ser que ya tiene el método equivalente del feriado: el motor de reasignación
no puede pasar por la verificación de franja libre completa para su propio
chequeo, porque el turno que está reasignando es la fila cancelada que él
mismo retiene, y colisionaría consigo mismo. La verificación de franja libre
pasa a consultar también ese método nuevo, de modo que la reserva directa y
la reprogramación —las dos rutas de escritura que ya comparten esa única
verificación— heredan la corrección sin tocarlas por separado. El motor de
reasignación incorpora el mismo chequeo en sus dos momentos ya establecidos
para el feriado: una vez por recorrido, antes de ofrecer la franja a nadie, y
de nuevo dentro de la transacción que reserva el turno para quien acepta, por
si la ausencia se registra mientras una oferta ya emitida espera respuesta.
La excepción que señala esa segunda falla, hasta ahora nombrada únicamente
por el feriado, se generalizó para nombrar cualquiera de las dos causas, sin
duplicar el mecanismo de liberación de retención y de propagación que ya la
acompañaba.

Un aspecto de esta corrección no es evidente y merece constancia: una prueba
de extremo a extremo ya existente, escrita para el módulo de ausencias,
verificaba precisamente el defecto que esta corrección elimina. La prueba
registraba una ausencia sobre la fecha de un turno ya reservado, con un
candidato en la lista de espera, y afirmaba como resultado esperado que la
cascada de cancelación liberaba la franja y que el candidato la aceptaba de
inmediato dentro del mismo rango de ausencia —el propio comportamiento que el
hallazgo describe como incorrecto, codificado hasta entonces como si fuera el
correcto—. La corrección reescribió esa prueba para afirmar lo contrario, que
la franja liberada por la ausencia no se ofrece a nadie y que el candidato
conserva su lugar en la lista, y agregó cobertura equivalente, en ambos
niveles (con Prisma simulado y de extremo a extremo contra una base real), a
la ya existente para el feriado.

Una quinta revisión de la misma auditoría encontró un desfase horario
sistemático de tres horas entre la hora real y la hora que el motor de
turnos guarda para cada uno. El servicio de disponibilidad construye la
grilla de horarios ofrecibles escribiendo la hora de pared de la clínica
directamente en los campos UTC de un objeto de fecha —una simplificación
deliberada, ya documentada en el propio código desde su implementación
original, en ausencia de una configuración de huso horario por tenant— que
es internamente consistente mientras todo lo que se compara contra un turno
guardado se construya de la misma forma. El defecto aparece en cualquier
comparación contra el reloj real: la diferencia horaria de la clínica
(Argentina, UTC-3, sin horario de verano) queda sin restar, y el resultado
de la comparación se desplaza exactamente esas tres horas del resultado
correcto. El caso más severo señalado por la auditoría era el cron semanal
de completado automático: un turno agendado dos horas en el futuro, hora de
la clínica, podía quedar marcado como completado antes de haber ocurrido,
pisando la fecha de última consulta del paciente y dejando al profesional
sin la posibilidad de marcarlo ausente.

La corrección agregó un único punto de conversión —una función que
reexpresa el instante real en la misma codificación que ya usa la hora
guardada de un turno— y lo sustituyó en cada comparación de producción que
antes usaba el reloj real directamente: el propio cron de completado
automático, las dos bandas horarias de detección de los crons de
confirmación y de recordatorio, el chequeo de "la nueva fecha debe ser
futura" de una reprogramación, el corte de anticipación mínima para
cancelar un turno, y los dos pisos de "turnos todavía por ocurrir" que
comparten el listado de turnos activos de un paciente y la regla que
bloquea la baja lógica o la supresión de datos mientras existan turnos
pendientes. Deliberadamente quedó fuera de esta corrección la ventana de
vigencia del código de acceso temporal de la cerradura, cuya columna tiene
hoy dos orígenes distintos —uno derivado de la hora del turno y otro,
para la apertura ad-hoc, derivado directamente del reloj real— que no
comparten la misma codificación; unificar esa comparación sin antes
unificar el origen del dato habría corregido un caso rompiendo el otro, y
se dejó registrado como corrección pendiente y dedicada.

El punto no evidente de esta corrección es que ninguna prueba, unitaria ni
de extremo a extremo, verificaba explícitamente que estos puntos ignoraran
el desfase horario de la clínica —la propia ausencia de esa prueba explica
cómo el defecto llegó a producción sin que la suite lo detectara—. Corregir
la comparación exigió, en cambio, corregir el supuesto incorrecto que ya
usaban varias de las fixtures existentes, que construían "un turno N horas
antes o después de ahora" a partir del reloj real en lugar de la hora ya
reexpresada. Una de ellas —un turno agendado una hora en el futuro, bajo el
mínimo de cuatro horas de anticipación para cancelar— coincidía
numéricamente con el desfase mismo de la clínica y quedaba exactamente en
el límite de la comparación corregida; se detectó porque la prueba
correspondiente pasó a fallar de forma intermitente al ejecutarse, y se
resolvió construyendo la fixture sobre la misma conversión que ya usa el
código de producción.

Una sexta revisión de la misma auditoría encontró dos defectos
relacionados en la verificación de franja libre, el chequeo que la reserva
directa y la reprogramación comparten para decidir si un instante puede
recibir un turno. El primero: solo la reserva de la primera sesión de un
paciente nuevo, bajo una franja extra configurada, validaba el instante
elegido contra la grilla real de horario laboral, cadencia y duración del
profesional; la reserva de un paciente recurrente y toda reprogramación
pasaban exclusivamente por la verificación de franja libre, que solo
comprueba ocupación —otro turno, un feriado, una ausencia, una retención en
curso— sin exigir en ningún momento que el instante elegido coincida con
algún inicio real de esa grilla. El segundo, independiente del primero: la
propia verificación de ocupación, y el cálculo de la agenda que ofrece la
disponibilidad, comparaban por igualdad exacta de instante en vez de por
solapamiento de intervalo. El escenario que la auditoría citó como ejemplo
concreto: reconfigurar la cadencia de turnos de sesenta a noventa minutos
con un turno ya reservado a las diez de la mañana —de cuarenta y cinco
minutos de duración, hasta las diez y cuarenticinco— hace que la grilla
recalculada ofrezca las diez y media como instante libre, un horario que en
los hechos se solapa con la sesión ya reservada porque ninguno de los dos
instantes coincide literalmente con el otro.

La corrección del segundo defecto reemplazó, en los tres lugares del
servicio de disponibilidad que decidían ocupación cada uno a su manera, la
comparación por igualdad exacta por una única función que compara rangos
—el inicio de un turno más su propia duración, nunca la duración *actual*
configurada para el profesional, que puede haber cambiado desde que ese
turno se reservó—. La corrección del primer defecto extrajo la
construcción de la grilla habitual, ya compartida internamente por el
cálculo de disponibilidad, a un método propio que responde únicamente si un
instante es un inicio real de esa grilla, sin mirar ocupación, y lo conectó
en los dos puntos que hasta entonces carecían de él: la reserva de un
paciente recurrente, o de un paciente nuevo sin franja extra configurada
todavía, y toda reprogramación, sin excepción según el tipo de turno que se
mueve.

Dos decisiones de esta corrección merecen constancia porque se apartan de
la letra literal del hallazgo, sin apartarse de su intención. La primera:
el hallazgo sugería conectar el nuevo control de grilla directamente dentro
de la propia verificación de franja libre, de modo que todo llamador quedara
sujeto a él por igual. Eso habría sido incorrecto, porque las dos
modalidades de franja extra que colocan la primera sesión de un paciente
nuevo antes o después de la jornada habitual lo hacen deliberadamente
*fuera* de la grilla habitual —esa es la razón de ser de esa regla,
descrita ya en una revisión anterior de este mismo capítulo— y conectar el
control allí habría rechazado toda reserva bajo esas dos modalidades, un
defecto nuevo al corregir uno viejo. El control de grilla se conectó, en
cambio, como una verificación explícita y separada, aplicada exactamente
donde la validación específica de la franja extra no se aplica ya. La
segunda: se decidió exigir el control de grilla en toda reprogramación sin
excepción, incluida la que mueve la primera sesión de un paciente nuevo
colocada originalmente por una franja extra, aunque eso le impide moverse a
otra posición igualmente fuera de la grilla habitual. Se descartó eximirla,
porque la reprogramación mueve un turno a la vez y no tiene ningún
mecanismo que mueva junto con él la otra mitad de su turno doble, de modo
que permitir esa reprogramación ya dejaba a la pareja desincronizada por una
razón ajena a esta corrección.

El punto no evidente de esta corrección, otra vez, está en las pruebas: la
validación de grilla, correcta pero antes inexistente, expuso que varias
pruebas de extremo a extremo ya existentes reservaban o reprogramaban
turnos contra profesionales sin ningún horario laboral configurado, o hacia
instantes construidos a partir del reloj real sin redondear a un múltiplo
de media hora —instantes que la comparación por igualdad exacta nunca exigió
que fueran reales, pero que la grilla sí exige ahora—. Corregir esas
fixtures expuso, a su vez, una colisión latente ya presente en su propio
diseño: varias pruebas de un mismo archivo comparten un profesional sin
limpieza entre pruebas, y confiaban en la resolución de milisegundos del
reloj real para no chocar entre sí al elegir un instante "arbitrario"; una
vez que ese instante se redondea a la grilla de media hora, dos pruebas
independientes podían terminar eligiendo, por pura coincidencia temporal,
el mismo instante ya ocupado por otra. Se resolvió introduciendo, en el
archivo afectado, un contador de horas monotónico compartido por todas sus
pruebas, que le da a cada instante usado en el archivo su propio bloque de
media hora sin colisión posible.

Una séptima revisión de la misma auditoría encontró dos defectos
relacionados: ni la reserva directa de un turno ni el recorrido de
reasignación automática de la lista de espera verifican que el instante
elegido siga siendo futuro al momento de escribir. La reprogramación ya
tenía, desde su implementación original, un chequeo explícito de "la nueva
fecha debe ser futura"; la reserva directa nunca lo tuvo, pese a apoyarse en
la misma agenda de disponibilidad —que, por construcción, puede seguir
ofreciendo un instante que el reloj de la clínica ya alcanzó, ya que su
grilla de horarios es deliberadamente ajena a "ahora"—. El recorrido de
reasignación de la lista de espera presentaba una variante más sutil del
mismo problema: cada candidato recibe hasta cuatro horas de ventana para
responder una oferta, así que un recorrido que alcanza a varios candidatos
sucesivos, o un candidato que acepta cerca del cierre de su propia ventana,
puede terminar reservando —o incluso confirmando— un turno cuyo instante
original ya pasó, o que ya empezó.

La corrección agregó, en la reserva directa, el mismo chequeo que ya tiene
la reprogramación, aplicado antes de cualquier otra validación sobre el
instante recibido; en el servicio de disponibilidad, un filtro equivalente
que excluye de la agenda ofrecida todo instante ya alcanzado, tanto en su
cálculo habitual como en la franja extra que coloca la primera sesión de un
paciente nuevo fuera de esa grilla; y en el motor de reasignación de la
lista de espera, dos chequeos —uno al comienzo de cada avance del
recorrido, antes incluso de comprobar feriados o ausencias, que termina el
recorrido sin ofrecer nada si el instante ya no es futuro; y otro, repetido
dentro de la misma transacción que crea el turno de reemplazo, por la misma
razón ya documentada para la reprogramación: el primer chequeo corre contra
un "ahora" que puede quedar obsoleto para cuando el candidato finalmente
responde. Deliberadamente se dejó sin tocar la construcción de la grilla
habitual en sí misma, que también respalda la verificación de pertenencia a
esa grilla usada al validar un turno ya existente —una comparación que debe
seguir aceptando un instante pasado—, de modo que el nuevo filtro se aplicó
únicamente donde la agenda ofrece un instante nuevo, no donde se valida uno
ya dado.

El punto no evidente de esta corrección repite, una vez más, el patrón ya
señalado en revisiones anteriores de este mismo capítulo: varias pruebas,
tanto unitarias como de extremo a extremo, fijaban el instante de un turno a
una fecha calendario concreta en lugar de construirlo en relación con el
reloj de la clínica, y el simple paso del tiempo real las había dejado en el
pasado sin que nada lo notara hasta que estos chequeos nuevos empezaron a
rechazarlas. Se corrigieron ancladas al mismo mecanismo de conversión que
ya usa el código de producción, salvo en el caso de las pruebas cuya fecha
también determina el día de la semana —y, con él, qué horario laboral
aplica—, donde se optó por fijar el reloj de la prueba a un instante muy
anterior a sus propias fechas en vez de reescribirlas, para no perder esa
dependencia deliberada del día. La ejecución completa de ambas suites quedó
en verde salvo una prueba de extremo a extremo preexistente y ajena a esta
corrección, intermitente en una ventana acotada de tiempo real por
coincidir con el límite de cierre de una jornada de prueba —reproducida sin
ninguno de los cambios de esta corrección, y documentada como tal en lugar
de forzada a pasar.

Una octava revisión de la misma auditoría encontró que la consulta de
candidatos del cron de auto-cancelación por falta de confirmación no
acotaba en absoluto el horario de los turnos que consideraba: un proceso
detenido durante varias horas —un despliegue, un reinicio, una caída— podía,
al reanudarse, encontrar turnos cuyo plazo de respuesta de cuatro horas ya
estaba vencido según el cálculo de la fecha límite, sin que importara si el
turno mismo ya había empezado o estaba a punto de empezar. El caso extremo
que la propia auditoría describe: el proceso cae un domingo por la noche y
se recupera el lunes por la mañana con un turno a solo una hora de
distancia, paciente ya en camino; al reanudarse, el cron lo cancela y
dispara la cascada de reasignación de lista de espera sobre un horario que,
por tener apenas una hora de margen, no le da tiempo a la primera oferta de
esa cascada —con su propia ventana de cuatro horas— para cerrarse antes de
que el turno original ya haya pasado.

La corrección agregó un piso explícito a la consulta de candidatos —el
horario del turno debe seguir siendo futuro respecto del reloj de la
clínica— en vez de un tope adicional sobre el plazo ya calculado: un turno
que la consulta excluye por completo deja de ser candidato sin importar
cuán vencido esté su plazo de no-respuesta, mientras que un tope sobre el
resultado del cálculo solo desplazaría el momento en que la comparación en
memoria lo descarta, sin resolver el caso de un turno cuyo plazo se evalúa
por primera vez varias horas después de que su propio horario ya llegó. Un
turno excluido de este modo no queda sin resolución: se apoya en el mismo
barrido semanal de completado automático que ya existe desde una fase
anterior de este mismo módulo, que termina marcándolo completado una vez
que efectivamente finaliza —el mismo desenlace que recibe cualquier turno
que nadie resolvió a tiempo por cualquier otro motivo—, en lugar de crear un
mecanismo de revisión manual nuevo sin precedente en el código para un caso
que el mecanismo existente ya cubre. Como consecuencia directa de este piso,
el tope que una corrección anterior de este mismo capítulo había agregado
sobre el plazo calculado —capándolo al propio horario del turno, para no
vencerlo después de empezado— quedó sin ningún camino de ejecución posible,
ya que todo candidato que la nueva consulta deja pasar cumple por
construcción que su horario todavía no llegó; se eliminó ese tope en la
misma corrección en lugar de dejarlo como código sin efecto observable.

Una novena revisión de la misma auditoría señaló una brecha entre la
reorganización manual de agenda, tal como quedó implementada en su
versión original, y el propio documento de requisitos: éste describe la
capacidad como la "posibilidad de reprogramar todos los turnos de un
período de tiempo", pero la operación solo aceptaba un lote explícito de
pares turno/nuevo horario, lo que obligaba a quien la invocara a traer
primero todos los turnos del período y armar ese lote por su cuenta. La
corrección agregó una ruta declarativa alternativa: el llamador indica un
período por fecha de inicio y fin y un corrimiento firmado en horas —un
día calendario es simplemente 24—, y el servicio resuelve por sí mismo qué
turnos reservados o confirmados de ese período mover, sin exigir su
enumeración explícita. Un turno completado, cancelado o ausente dentro del
período se deja sin tocar en lugar de reportarse como un movimiento
fallido bajo un identificador que nadie nombró; el lote resuelto queda
sujeto al mismo cupo máximo por pedido que ya regía la enumeración
explícita, rechazando el pedido si el período resuelve a más turnos que
ese cupo en lugar de aplicar solo una parte sin avisar.

La nueva ruta reutiliza, sin ninguna duplicación, el mismo camino que ya
recorría cada movimiento de la enumeración explícita: la misma
verificación de pertenencia al profesional de la agenda, las mismas
validaciones de la reprogramación individual (grilla habitual, fecha
futura, elegibilidad de paciente nuevo), el mismo contrato de falla
parcial y la misma exigencia de confirmación del paciente que ya
introdujo la corrección del puerto de reprogramación descripta más
arriba. Para lograrlo, el cuerpo del recorrido por movimiento que antes
vivía dentro de la operación de reorganización explícita se extrajo a un
método privado compartido entre ambas formas, de modo que una futura
corrección sobre ese contrato —como ya ocurrió una vez con el puerto de
confirmación— se aplique automáticamente a las dos en lugar de arriesgar
que solo alcance a una.

Una corrección posterior, originada en el uso real del bot y narrada por
completo en 4.6, dejó una consecuencia dentro de este módulo que conviene
registrar acá: desde que la primera sesión de un paciente nuevo se le
informa como un único turno, el identificador que el paciente puede nombrar
es siempre el de la mitad más temprana del doble turno, de modo que las
operaciones que él inicia tuvieron que pasar a tomar la sesión completa.
Confirmar y cancelar arrastran ahora a la otra mitad —con un único código
de acceso y un único mensaje de PIN por sesión, anclados en la mitad que
marca el comienzo, que es cuando el paciente efectivamente llega, mientras
la reasignación del lugar liberado sigue disparándose por mitad, ya que dos
medias horas liberadas son dos lugares reales de la grilla y pueden
ofrecerse a dos pacientes distintos de la lista de espera—, y la
reprogramación de media sesión pasó a rechazarse por completo. Este último
punto convirtió en error explícito una limitación que el código ya
documentaba: la reprogramación mueve un turno a la vez y no tiene mecanismo
alguno para mantener emparejada la otra mitad, por lo que hasta esta
corrección partía la sesión en dos en silencio. Mover el doble turno
completo —validando el nuevo comienzo contra la grilla de pacientes nuevos
y reubicando ambas mitades— es la solución completa y quedó registrada como
trabajo pendiente: exige una variante emparejada de la escritura de
reprogramación, con su reemisión de código de acceso, su aviso al paciente
y el camino diferido de la confirmación, un alcance propio frente a un
hallazgo cuyo objeto era lo que el bot dice. Mientras tanto el paciente
tiene un camino que funciona de punta a punta, que el manual de flujos le
ofrece: cancelar la primera sesión, que ahora se cancela entera, y
reservarla de nuevo, que la vuelve a colocar como par.

El mismo panel puso en evidencia dos limitaciones de la reprogramación
propuesta por la clínica, que requiere la aceptación del paciente (TASK-232).
La primera es que esa aceptación solo podía llegar por WhatsApp, de manera que
un paciente sin teléfono registrado nunca podía darla. Se agregó entonces la
posibilidad de que el personal consulte las propuestas sin responder y registre
la respuesta obtenida por otro medio; cada profesional accede únicamente a las
de su propia agenda. La respuesta recorre el mismo camino que la del paciente,
incluida la comprobación de que el turno efectivamente cambió de horario. La
segunda es que un fallo en el envío del mensaje interrumpía la operación antes
de registrar la propuesta. Se invirtió el orden, registrando primero y avisando
después, y la respuesta informa si el aviso pudo enviarse, para que la clínica
sepa cuándo debe comunicarse por teléfono.

El último agregado a este módulo no cambia ninguna regla de la agenda: la
lee para informar cómo viene funcionando la clínica (TASK-248). Se agregó un
reporte, sólo para la administración, que para un período y para cada
profesional cuenta los turnos dados, los atendidos, las ausencias sin aviso,
las cancelaciones por motivo y los pendientes, junto con la ocupación,
entendida como las horas reservadas sobre las horas disponibles. Cada
reporte incluye también el período anterior de igual duración, para
compararlos, y puede descargarse como planilla. El panel lo presenta en una
pantalla con indicadores, dos gráficos y sus tablas equivalentes, pendiente
de incorporar como Figura 62.

La regla central del conteo es que la unidad es la sesión y no la fila. La
primera sesión de un paciente nuevo, que el motor guarda como dos turnos
contiguos, se cuenta una sola vez, reconocida con el mismo criterio que ya
usaba la capa conversacional para informarla como un único turno. Todo
turno con fecha dentro del período entra en exactamente una categoría, de
modo que los turnos dados son siempre la suma de las demás y los totales
coinciden con la agenda del mismo período. La ocupación se mide sobre la
misma grilla con la que el motor ofrece horarios —los horarios de atención
sin feriados ni ausencias—, contada en turnos y no en horas de reloj, para
que una agenda completa con intervalos entre sesiones dé el cien por
ciento. Un turno dado fuera de esa grilla, como la franja extra de una
primera sesión, suma a la vez a lo reservado y a lo disponible, porque esa
hora existió por haberse dado. El cálculo quedó en una función pura,
separada de la lectura de datos, para poder verificar cada regla sin base
de datos. Queda una limitación: las horas disponibles se calculan con los
horarios actuales de cada profesional, porque el sistema no guarda su
historial, de modo que un período pasado se mide con el horario vigente.

La reasignación de turnos liberados recibió después el mismo tratamiento que
las reprogramaciones (TASK-259). Una oferta de lista de espera sólo podía
terminar de dos maneras: vencida por el job a las cuatro horas, o aceptada
mediante una operación que únicamente invocaban las pruebas. No existía el
rechazo explícito ni una forma de registrar la respuesta del candidato. Se
agregó el rechazo al servicio de reasignación, por el mismo camino que el
vencimiento: la oferta queda rechazada y el turno se ofrece de inmediato al
siguiente candidato, o se libera la retención si no queda ninguno. Sobre
esa operación y la de aceptación se expusieron tres rutas: una que lista
las ofertas de un turno liberado o de un profesional con su estado, y dos
que registran la aceptación o el rechazo. Las puede usar la administración
o el profesional dueño del turno, nunca un colega. La aceptación recorre
exactamente el camino que antes sólo ejercitaban las pruebas: reserva el
turno, quita al candidato de la lista de espera y genera los avisos. Una
oferta que ya no está pendiente se responde con un conflicto (409) y no con
un error interno, y esa condición se verifica dos veces, antes de escribir
y en la propia escritura, para cubrir el caso en que el job la venza en el
mismo instante. Como en las reprogramaciones, un fallo en el aviso por
WhatsApp posterior a la respuesta ya registrada no se informa como error,
porque la respuesta ya quedó guardada y auditada, y repetirla no tendría
efecto. La regla de acceso de la lista de espera, que hasta entonces
vivía dentro del servicio de entradas, pasó a una función compartida para
que las entradas y las ofertas no puedan aplicar reglas distintas. El
rechazo queda así disponible también para la respuesta del paciente por
WhatsApp, que es un ticket aparte (TASK-226).

Con esas rutas disponibles se construyó una herramienta para recorrer el
flujo completo en el entorno de desarrollo (TASK-260). Preparar a mano un
profesional con la agenda llena y una lista de espera con candidatos válidos
resultaba lento y propenso a errores, porque el ranking descarta sin aviso a
quien no cumple las reglas. Se escribió entonces un script que, operando
únicamente a través de la API, deja al profesional en reasignación
automática, reserva todos los turnos libres de un rango de días y carga la
lista de espera. Se descartó escribir directamente en la base, como hace la
carga de datos del piloto, porque el objetivo era justamente ejercitar las
reglas de negocio, la auditoría y los envíos reales. Esa misma decisión
obligó a tratar la seguridad como requisito central: con la integración de
WhatsApp activa, cada reserva y cada oferta llega a un teléfono real. Por
eso las ofertas debían recaer sólo en pacientes cuyo número controla el
equipo, y aquí apareció una sutileza. El orden de carga de la lista de
espera no basta para garantizarlo, porque el ranking pondera primero la
prioridad y el tipo de paciente y recién después la posición. El script
reproduce entonces esa misma comparación y excluye a cualquier paciente no
controlado que pudiera quedar por delante; si uno así ya figuraba en la
lista, se detiene en lugar de borrarlo. La condición se exige para todos los
controlados y no sólo para el primero, ya que cada rechazo traslada la
oferta al siguiente candidato. Se sumaron otras salvaguardas: el script se
niega a operar contra una dirección que no figure en una lista explícita de
entornos permitidos, muestra su plan y pide confirmación antes de escribir,
y es idempotente, porque los turnos ya reservados dejan de aparecer como
libres y los pacientes ya cargados no se vuelven a agregar. La lógica de
decisión quedó separada de las llamadas HTTP y cubierta por pruebas
unitarias. La corrida completa contra el entorno de desarrollo queda
pendiente de ejecución.

## 4.5 Notificaciones y Scheduler

El módulo de Notificaciones y recordatorios se abrió con el motor de
plantillas de mensajes, el componente sobre el que se apoyan tanto los
trabajos programados de este mismo módulo —confirmación de turno,
recordatorio, aviso de cancelación— como el chatbot de la capa
conversacional en una fase posterior, sin que ninguno de los dos exista
todavía: la tarea se acotó deliberadamente a producir el texto final de
un mensaje a partir de una clave y un conjunto de parámetros, sin enviar
nada, dejando el envío efectivo para cuando el puerto de mensajería se
integre con un proveedor real.

El documento de requisitos nombra las cinco plantillas base y su clave en
español —confirmación de turno, recordatorio de turno, aviso de
cancelación, aviso de reasignación y solicitud de consentimiento—, pero
esa nomenclatura se tradujo a identificadores en inglés siguiendo la
misma convención de renombrado ya aplicada en tareas anteriores del
Motor de Turnos: el texto en español del ticket describe la
funcionalidad que el requisito pide, no un contrato literal sobre el
nombre del símbolo. La clave de reasignación se nombró además reutilizando
el vocabulario ya existente para ese mismo evento en el puerto de
respuesta de lista de espera, en lugar de introducir un segundo nombre
para el mismo concepto. El texto de cada plantilla, en cambio, se dejó en
español sin traducir: a diferencia de un identificador de código, es
contenido que el paciente lee directamente por WhatsApp, y por lo tanto
sigue el idioma del dominio y no el de la implementación.

El almacenamiento de las plantillas siguió el mismo mecanismo de
configuración por inquilino ya construido para las reglas de negocio del
Motor de Turnos y de Pacientes: cada plantilla vive bajo una clave propia
en la configuración de la organización, y el servicio recurre al texto
base del sistema únicamente cuando el inquilino no definió el suyo. Esa
misma configuración es la que permite, sin cambios de código, que cada
organización redacte sus mensajes con un tono propio —el requisito de
marca blanca que el documento de requisitos plantea para el sistema en su
conjunto—. Siguiendo el criterio ya fijado para toda regla de alcance
tenant —que la fila por defecto debe existir desde el principio en la
configuración de cada organización y no aparecer recién la primera vez
que alguien la personaliza—, las cinco plantillas base se sembraron
también mediante una migración de datos, además de en el script de
siembra de desarrollo, con la misma condición de no sobrescribir nunca un
texto que la clínica ya hubiera modificado.

La validación del motor de renderizado se ajustó estrictamente a los
criterios de aceptación del ticket: una clave de plantilla inexistente y
un parámetro faltante son, cada uno, un error descriptivo y no un
resultado parcial. En particular, se descartó devolver el texto con el
marcador de posición sin reemplazar ante un parámetro faltante —un
mensaje que llegara al paciente con una llave literal en su texto sería
peor que no enviar ningún mensaje—, de modo que la ausencia de un
parámetro requerido interrumpe el renderizado antes de producir ningún
texto. La extracción de los nombres de parámetro que exige una plantilla
se hizo a partir del propio texto de la plantilla, y no de una lista
declarada aparte para cada clave, para que la plantilla personalizada de
un inquilino —con sus propios parámetros, potencialmente distintos de los
de la plantilla base— no pudiera quedar en desacuerdo con lo que el
servicio efectivamente exige.

Con el motor de plantillas disponible, la segunda tarea del módulo puso
en marcha el primer trabajo programado que efectivamente lo consume: un
job que corre cada hora y detecta los turnos reservados que entran en la
ventana de 24 horas antes de la cita, tal como lo pide el documento de
requisitos. La ventana de detección no se definió como un instante
puntual sino como un rango —entre 23 y 25 horas de anticipación—, ancho
suficiente para que un turno no pudiera atravesar sin ser detectado la
brecha entre dos corridas horarias consecutivas del job. Para cada turno
que entra en esa ventana, el job renderiza la plantilla de confirmación
con los datos del paciente, del profesional y de la cita, y entrega el
texto resultante al puerto de mensajería —hoy el adaptador de prueba, ya
construido en la fase de Fundaciones, hasta que la integración real con
WhatsApp se incorpore en una fase posterior— y dejó registrado el intento
en la auditoría del sistema, con el mismo mecanismo ya usado en el resto
del proyecto para dejar constancia de quién hizo qué y sobre qué recurso.

La condición de no reenvío que exige el documento de requisitos —que un
turno ya procesado no vuelva a recibir el mensaje en una corrida
posterior— se resolvió con una columna nueva en el turno, dedicada
exclusivamente a registrar el momento en que se envió la solicitud de
confirmación, en lugar de reutilizar la columna que ya existía para
registrar la respuesta del paciente. Esa columna previa, incorporada
durante el desarrollo del Motor de Turnos, tiene un significado distinto
y ya construido —se completa únicamente cuando el paciente responde que
confirma su asistencia—, de modo que superponerle también el significado
de "ya se envió la pregunta" habría hecho ambigua la columna y, además,
no habría resuelto el problema real: con una ventana de detección de dos
horas y un job que corre cada hora, un turno sin respuesta habría vuelto
a aparecer como candidato en la corrida siguiente y recibido el mensaje
por segunda vez. El texto del documento de requisitos, que describe la
condición de no reenvío en términos de esa columna anterior, se
interpretó como la descripción funcional del requisito de idempotencia y
no como un contrato literal sobre qué campo debía usarse —el mismo
criterio ya aplicado al traducir los nombres de las claves de plantilla a
identificadores en inglés, más arriba en esta misma sección.

Un turno cuyo paciente no tiene un número de celular registrado se deja
sin marcar en lugar de tratarse como procesado, siguiendo el mismo
criterio de tolerancia ya adoptado en el motor de reasignación de lista
de espera: el sistema simplemente no puede contactar a ese paciente, y
dejarlo sin marcar permite que una corrida posterior lo intente de nuevo
si el dato llegara a completarse mientras el turno sigue dentro de la
ventana. La respuesta del paciente al mensaje de confirmación —si acepta
o no— quedó deliberadamente fuera del alcance de esta tarea: su
procesamiento corresponde a la capa conversacional que se incorporará en
una fase posterior, que es quien efectivamente invoca la operación de
confirmar o cancelar el turno ya existente en el Motor de Turnos.

Con la solicitud de confirmación ya en marcha, la tercera tarea del módulo
cerró el otro extremo de ese mismo flujo: un segundo trabajo programado
que, cada 15 minutos, cancela automáticamente todo turno reservado cuya
solicitud de confirmación lleva 4 horas o más sin respuesta, tal como lo
exige el documento de requisitos, y dispara el mismo mecanismo de
reasignación que ya usa una cancelación pedida por una persona, para que
el turno liberado pueda ofrecerse a la lista de espera del profesional.
El documento de requisitos original pedía además "contemplar que el
mensaje puede haberse enviado en fin de semana"; esa condición se
interpretó, siguiendo una aclaración explícita del propio ticket, no como
una extensión del plazo de 4 horas sino como una exigencia sobre el propio
trabajo programado: que siga corriendo también los fines de semana para
detectar a tiempo los casos que cruzan ese límite, sin ninguna rama de
código adicional más allá de la comparación de marcas de tiempo que el
job ya hace. El motivo de la cancelación se registró extendiendo el mismo
enumerado que ya distinguía la cancelación masiva por ausencia del
profesional de una cancelación ordinaria, en lugar de introducir un
mecanismo paralelo, con un valor nuevo agregado mediante una migración
escrita a mano —Prisma no soporta, en la versión usada por este proyecto,
declarar el agregado de un valor a un enumerado de PostgreSQL de forma
automática—, el mismo procedimiento ya empleado para incorporar el rol
reservado a procesos automatizados en una fase anterior. La escritura de
la transición de estado no pasa por la ventana de aviso mínimo que sí
rige una cancelación pedida por una persona, porque esa ventana existe
para desalentar una cancelación de último momento sin avisar y no tiene
sentido aplicada a una cancelación que el propio sistema dispara al no
recibir respuesta; y queda protegida contra condiciones de carrera con la
misma técnica que el resto del proyecto —la actualización solo afecta al
turno si su estado sigue siendo el esperado en el momento de escribir—,
de modo que un turno que el paciente confirma o cancela mientras el job
está corriendo simplemente deja de ser candidato en lugar de competir con
esa decisión.

La cuarta tarea del módulo cerró el tercer trabajo programado del flujo de
notificaciones, el recordatorio de turno, y dejó además el andamiaje del
futuro trabajo de expiración de códigos de acceso de la cerradura
inteligente, que se completa recién en una fase posterior. A diferencia
del job de confirmación, cuya ventana de 24 horas es una regla fija del
documento de requisitos, el recordatorio se pidió explícitamente
configurable por inquilino —"por defecto X horas antes del turno,
configurable por tenant"—, de modo que la cantidad de horas de
anticipación se incorporó como una fila más de la configuración de
organización, con el mismo mecanismo de valor por defecto y siembra por
migración ya usado para las demás reglas de negocio de alcance
organizacional del proyecto. El valor por defecto elegido, 24 horas,
coincide con la ventana que ya usa el job de confirmación y con el propio
texto de la plantilla base del recordatorio, que anuncia el turno para
"mañana". El job solo selecciona turnos en estado confirmado, no
reservado —el recordatorio es una cortesía para un turno que el paciente
ya confirmó, un paso distinto de la solicitud de confirmación misma—, y
reutiliza la misma técnica de banda de detección de dos horas alrededor
del valor configurado que ya usa el job de confirmación, para que un
turno no pueda atravesar sin ser detectado la brecha entre dos corridas
horarias consecutivas. La condición de no reenvío se resolvió de la misma
manera que en el job de confirmación: una columna nueva y dedicada en el
turno, distinta de la que registra la respuesta del paciente, que solo
registra que el recordatorio ya se envió.

El segundo trabajo programado que exige el ticket, la expiración de
códigos de acceso temporales de la cerradura TTLock, no pudo
implementarse todavía en su forma real porque la entidad que representa
esos códigos no existe aún en el modelo de datos: su incorporación está
planificada para una fase posterior, cuando se integre el proveedor de
cerradura inteligente. El ticket pide explícitamente, para esta tarea,
solo el andamiaje: un trabajo programado real, con su firma definitiva,
que se ejecute sin errores y no produzca ningún efecto todavía. Se
construyó como un módulo nuevo y separado, pensado como el lugar donde
esa futura entidad y su lógica de expiración van a vivir, con un
comentario en el código que documenta la consulta que el trabajo va a
resolver una vez que la entidad exista. Se programó con una frecuencia de
ejecución distinta a la del recordatorio —cada quince minutos en lugar de
cada hora—, tanto para dejar documentada la independencia entre ambos
trabajos que pide el ticket como porque un código de acceso vigente más
allá de lo debido es una exposición de acceso físico, de una naturaleza
distinta a una demora en el envío de un mensaje.

Ambos trabajos se cubrieron con pruebas unitarias, sin agregar pruebas de
extremo a extremo nuevas: la lógica de selección, ventana e idempotencia
del recordatorio es enteramente reproducible con un cliente de Prisma
simulado y un reloj controlado, siguiendo el mismo criterio ya aplicado a
los otros trabajos programados del módulo, y el trabajo de expiración,
al no tener todavía ninguna lógica real que ejercitar, se probó
únicamente en que se ejecuta sin lanzar errores y no produce ningún
efecto observable más allá del mensaje de registro que declara su propio
estado de placeholder.

La última pieza de este módulo cerró una limitación que había quedado
declarada desde que se construyó el algoritmo de reasignación automática
en el módulo de Turnos (sección 4.4): la pregunta "¿el candidato de la
lista de espera aceptó el turno liberado que se le ofreció?" se resolvía
detrás de un puerto —`WaitlistResponsePort`— cuyo único adaptador
existente respondía "no" en el mismo instante en que se lo llamaba,
porque todavía no existían ni el canal real de conversación por WhatsApp
ni una ventana de tiempo real dentro de la cual esperar una respuesta. El
propio código dejaba constancia de esa limitación como una decisión
deliberada, a la espera de que ambas piezas llegaran.

La ventana de tiempo llegó con esta tarea, aunque el canal de WhatsApp
siga sin existir. El requisito de negocio es el mismo que ya gobierna la
autocancelación por falta de confirmación (sección 4.4): un candidato
tiene cuatro horas para responder a la oferta de un turno liberado antes
de que el sistema la dé por vencida y continúe con el siguiente candidato
de la lista, en el mismo orden de prioridad ya establecido. Sostener esa
espera obligó a reemplazar el mecanismo por el que el algoritmo de
reasignación recorría la lista: donde antes recorría a todos los
candidatos uno tras otro dentro de una única operación —viable solo
porque la respuesta llegaba al instante—, ahora ofrece el turno a un
único candidato, dentro de una tabla nueva que registra esa oferta y su
estado, y se detiene; avanzar al candidato siguiente, o reservar el turno
para quien acepta, quedó como una operación separada que cualquier
disparador externo puede invocar en el momento en que corresponda. Hoy el
único disparador es un trabajo programado nuevo, que corre cada quince
minutos con la misma infraestructura por inquilino que los demás trabajos
de este módulo y vence las ofertas que llevan más de cuatro horas sin
respuesta; el día que el canal real de WhatsApp exista, la respuesta
efectiva del paciente va a invocar la misma operación de aceptación por
el mismo camino, sin que el algoritmo de recorrido en sí —ya construido en
el módulo de Turnos— necesite cambiar de nuevo.

Esta tarea también resolvió, aunque de forma incidental, un caso que el
mecanismo anterior dejaba sin cubrir con precisión: un candidato sin
número de celular registrado no tiene ninguna vía real por la que
recibir ni responder una oferta, así que se sigue tratando, como ya
ocurría antes de esta tarea, como un rechazo inmediato en lugar de
ocupar cuatro horas de la ventana de reasignación sin ninguna
posibilidad real de respuesta.

El módulo cierra, por ahora, con un canal de notificaciones distinto de los
anteriores: no un mensaje saliente hacia el paciente por WhatsApp, sino un
aviso dentro de la propia aplicación, dirigido al profesional. Dos eventos
que el sistema ya sabía reconocer —la cancelación de uno de sus turnos, ya
sea individual o por la cancelación masiva que dispara su propia ausencia,
y la reasignación automática de un turno liberado a un candidato de su
lista de espera— pasaron a dejar, además de todo lo que ya registraban,
una fila en una tabla nueva que el profesional consulta desde su propio
listado, filtrable por leído o no leído y paginado, con operaciones para
marcar una notificación puntual o todas las pendientes como leídas. Un
administrador puede consultar el listado de cualquier profesional del
mismo inquilino, pero un profesional que intenta marcar como leída una
notificación ajena recibe un 403 explícito —una excepción puntual a la
convención general del proyecto de responder 404 ante cualquier intento
fuera del propio alcance, seguida aquí porque el propio documento de
requisitos exige ese código de estado como criterio de aceptación
verificable—.

El documento de requisitos nombra dos orígenes más de notificación —una
solicitud de receta nueva del paciente, y una alerta ante un error de la
cerradura inteligente— que quedaron representados en el tipo de evento sin
ningún disparador real todavía: ninguno de los dos servicios que deberían
dispararlos existe en el código a esta altura del proyecto, uno porque
nunca se construyó pese a que su entidad de datos ya existe desde una fase
muy anterior, y el otro porque su propia entidad está planificada recién
para la fase de integración con la cerradura TTLock. La tabla que sostiene
este canal de notificaciones no lleva columna de organización propia,
siguiendo la misma regla general del esquema ya aplicada a la matrícula o
al horario de atención de un profesional: al tener un único padre acotado
por inquilino —el profesional al que pertenece—, repetir esa columna
introduciría un valor que podría llegar a discrepar del que ya tiene ese
padre, así que cada operación se ancla primero en la comprobación de que
el profesional en cuestión pertenece al inquilino de quien pregunta.

Una auditoría de la base de datos viva, posterior a la incorporación de la
tabla de ofertas de lista de espera descripta más arriba en esta sección,
detectó que dos de sus tres claves foráneas compuestas acotadas por
inquilino tenían el índice de soporte correspondiente, pero la tercera —la
que apunta, de forma opcional, hacia la entrada de lista de espera de
origen— no. PostgreSQL no indexa automáticamente las columnas de una clave
foránea, así que cada operación de escritura sobre una entrada de lista de
espera —en particular, la que el propio trabajo programado de vencimiento
de ofertas dispara al aceptar o expirar una— forzaba un recorrido
secuencial completo de la tabla de ofertas para resolver esa restricción.
La corrección agregó el índice faltante, con la misma forma que sus dos
pares ya existentes, sin ningún cambio de lógica.

Una segunda auditoría, sobre la propia tabla de notificaciones descripta
más arriba en esta sección, encontró un problema análogo al de la
sección de Motor de Turnos: las dos columnas opcionales que enlazan una
notificación con el turno o la solicitud de receta que la originaron
eran claves foráneas simples, sin ningún componente que las atara al
profesional dueño de la notificación. Nada impedía, a nivel de base de
datos, que una notificación de un profesional terminara apuntando a un
turno o una solicitud de otro profesional —incluso de otra
organización—, y ninguna de las dos columnas tenía, además, el índice de
soporte que sí tienen el resto de las claves foráneas opcionales del
esquema. La corrección convirtió ambas en claves foráneas compuestas
contra el mismo profesional que ya identifica a la notificación, y
agregó los dos índices faltantes. A diferencia de los casos anteriores de
este mismo patrón, aquí no había una columna de organización disponible
para componer la clave —la tabla de notificaciones, como ya se explicó,
deliberadamente no lleva una propia—, así que la clave compuesta se
armó, en cambio, contra el profesional: exactamente el dato que el padre
de la notificación ya determina. El borrado de un turno o una solicitud
referenciados ahora arrastra en cascada a la notificación que los
mencionaba, en lugar de dejarla con una referencia rota, una decisión
tomada después de confirmar contra la batería de pruebas existente que
ningún flujo del sistema depende de que esa referencia sobreviva al dato
que describe.

Una tercera auditoría, esta vez centrada en el punto donde se resuelve el
destino de una oferta de turno de lista de espera —aceptada, rechazada o
vencida por el propio trabajo programado de vencimiento descripto más
arriba—, encontró que el cambio de estado de la oferta se escribía sobre
el cliente de base de datos directo, sin transacción, y que la entrada de
auditoría correspondiente se generaba varias líneas después, sin
compartir ninguna garantía de todo-o-nada con esa escritura. Una
auditoría que fallara justo después de una confirmación ya aplicada
dejaba una oferta resuelta sin ningún rastro en la traza de
cumplimiento, el mismo riesgo que ya se había resuelto, en una fase
anterior de esta misma sección, para el trabajo programado de
autocancelación por falta de confirmación. La corrección aplicó
exactamente ese patrón ya existente: la escritura del estado y su
entrada de auditoría pasaron a compartir una misma transacción, mientras
que la lectura posterior del turno asociado —que solo alimenta la
continuación del recorrido de la lista de espera, no la mutación que se
audita— quedó deliberadamente fuera de ella.

Una cuarta auditoría, dirigida específicamente a los dos trabajos
programados que envían mensajes por WhatsApp con base en una ventana de
detección temporal —el de solicitud de confirmación y el de recordatorio,
ambos descriptos más arriba en esta sección—, encontró que los dos
compartían la misma falla de orden de operaciones: el mensaje se enviaba
antes de aplicar la comprobación de idempotencia que registra el intento, y
ninguna de las dos comprobaciones volvía a verificar el estado del turno en
el momento mismo del envío, solo la consulta inicial que había armado el
lote de candidatos algunos segundos antes. Un turno que el paciente
confirmaba, o que se cancelaba, en el intervalo entre esa consulta inicial y
el procesamiento de su turno dentro del lote, igual recibía el mensaje —una
comunicación contradictoria para quien la lee, generada por una ventana de
carrera que la comprobación de idempotencia, tal como estaba escrita, no
alcanzaba a cerrar. La corrección invirtió el orden en ambos trabajos: la
escritura guardada que marca el intento —ahora también condicionada al
estado vigente del turno, no solo a que el campo de idempotencia siguiera
vacío— se ejecuta primero, junto con su entrada de auditoría dentro de la
misma transacción, y el mensaje solo se renderiza y se envía si esa
escritura efectivamente afectó una fila. La contrapartida de este orden,
dejada asentada junto al código, es que un envío que fallara después de ese
punto ya quedaría registrado como intentado y no se reintentaría en la
corrida siguiente —un costo menor y necesario para cerrar la ventana de
carrera que motivó la corrección, frente al riesgo de volver a mensajear un
turno que ya había cambiado de estado.

Una quinta auditoría, esta vez orientada a reuso y simplificación en lugar
de a un defecto de comportamiento, observó que los cinco trabajos
programados de esta sección —el de solicitud de confirmación, el de
autocancelación por falta de respuesta, el de recordatorio, el de
vencimiento de ofertas de lista de espera y el de autocompletado semanal de
turnos vencidos, descripto en la sección del motor de turnos— repetían,
cada uno de forma independiente, el mismo bloque inicial: consultar todas
las organizaciones, recorrerlas abriendo el contexto de inquilino de cada
una, resolver el usuario SYSTEM correspondiente y omitir con una advertencia
la organización que no tuviera ninguno. Cada archivo llevaba, además, una
copia del mismo comentario que explica por qué el callback pasado al
contexto de inquilino debe ser asincrónico y esperar su propio trabajo, bajo
riesgo de perder ese contexto apenas el bucle que lo invoca retorna de
forma síncrona. La duplicación no era solo repetición de código: cualquier
mejora futura a esa forma común —agrupar en una sola consulta la
resolución del usuario SYSTEM, sumar métricas por organización— habría
exigido editar los cinco archivos de manera idéntica, con el riesgo
adicional de que un sexto trabajo programado copiara uno de los cinco en
lugar de reutilizar un mecanismo compartido. La corrección extrajo ese
bloque a una única función, ubicada junto al resto de las utilidades
transversales del backend con la misma forma que ya tenía la que envuelve
una transacción serializable —una función asincrónica que recibe sus
dependencias como parámetros explícitos, no un servicio resuelto por
inyección—, y migró los cinco trabajos programados a usarla, sin modificar
la lógica de negocio particular de ninguno ni el comportamiento observable
del conjunto: la corrida sigue siendo independiente por organización, y una
organización sin usuario SYSTEM se sigue omitiendo con una advertencia en
lugar de abortar el resto del proceso.

Una sexta auditoría, también orientada a reuso, señaló que el trabajo de
solicitud de confirmación y el de recordatorio declaraban, cada uno por su
cuenta, la misma función auxiliar de formateo de hora en reloj de pared que
antepone un cero a un número de un solo dígito. Al revisar el estado real
del código sobre una copia recién actualizada del repositorio —la misma
precaución ya aplicada frente a un hallazgo de auditoría similar en el
Motor de Turnos— esa duplicación resultó ya no existir: una corrección
anterior, hecha al mover los mensajes de reagendado, cancelación por
ausencia y oferta de lista de espera a pasar por el motor de plantillas de
notificaciones, ya había extraído ambas funciones de formateo —y su único
auxiliar de relleno de cero— a ese archivo compartido de formateo de
notificaciones, como efecto colateral de un trabajo con un objetivo
distinto. La auditoría que originó esta observación se había ejecutado, con
toda probabilidad, sobre una copia del repositorio anterior a esa
corrección. No hubo entonces código que modificar: se documentó la
verificación y se cerró la observación dejando constancia de su causa más
probable, para que una auditoría posterior no vuelva a levantar la misma
alarma sin antes refrescar su copia del repositorio.

Una séptima auditoría, esta vez de cotejo entre el código y el documento de
requisitos, señaló una omisión en el contenido del propio mensaje: el
documento pide que la solicitud de confirmación informe al paciente cuánto
dura la sesión, y ni la plantilla base declaraba un marcador de posición
para la duración ni el trabajo programado que la renderiza seleccionaba esa
columna del turno, pese a estar disponible en la misma consulta que ya
recuperaba los datos del paciente y del profesional. La corrección agregó
el marcador al texto base y el dato a la consulta, con dos decisiones de
redacción del mensaje que conviene dejar asentadas. La primera es que el
marcador transporta únicamente el número y la palabra "minutos" quedó en el
texto de la plantilla, la misma separación que ya seguían el marcador de
fecha y hora y el de hora sola, cuyos formateadores compartidos devuelven un
valor y nunca la redacción que lo rodea: un parámetro es un valor, y las
palabras que lo acompañan son justamente lo que cada organización
personaliza bajo el requisito de marca blanca. La segunda es que el
marcador se nombró incluyendo su unidad, porque quien edita ese texto desde
la configuración de la organización es personal administrativo de la
clínica y el nombre del marcador es lo único que declara qué significa el
número. La duración se leyó, además, de la columna del propio turno y no de
la configuración vigente del profesional: un turno conserva la duración con
la que fue reservado —una decisión ya tomada en el Motor de Turnos para que
un cambio posterior de configuración no reescriba turnos ya agendados—, de
modo que la configuración actual no es necesariamente lo que dura ese turno
en particular.

El alcance real de la corrección resultó, sin embargo, mayor que el que
enunciaba la observación. Como el texto base de cada plantilla se siembra
en la configuración de cada organización mediante una migración de datos
—la decisión, descripta más arriba en esta misma sección, de que la fila
por defecto exista desde el principio en lugar de aparecer recién cuando
alguien la personaliza—, y como el motor de plantillas prefiere siempre la
fila del inquilino por sobre el texto base del sistema, modificar la
constante del código habría dejado el mensaje exactamente igual en
cualquier base de datos ya migrada, incluida la del piloto: el criterio de
aceptación se habría cumplido únicamente en las pruebas. Se agregó
entonces una segunda migración de datos que actualiza esa fila, con la
misma condición no destructiva que rige a todas las migraciones de siembra
del proyecto —sólo se reescribe la fila que conserva íntegro el texto base
anterior, es decir, aquella que la clínica nunca editó—, aceptando como
contrapartida que una organización que sí hubiera personalizado su
plantilla siga sin mencionar la duración, porque corregir su redacción es
una decisión de la clínica y no de una migración.

La verificación del criterio de aceptación se hizo sobre el texto final
entregado al puerto de mensajería y no sobre los parámetros pasados a un
doble de prueba del motor de plantillas. El motivo es que un trabajo
programado que enviara un parámetro con un nombre distinto del que la
plantilla declara produce el error de parámetro faltante descripto al
comienzo de esta sección, que el manejo tolerante por turno del propio
trabajo convierte en una advertencia en el registro y descarta para seguir
con el resto del lote: el paciente no recibiría nada y una prueba con el
motor simulado no lo advertiría. La prueba agregada arma por eso el motor
de plantillas real, con únicamente la configuración por inquilino simulada,
y verifica que el mensaje efectivamente enviado contiene la duración de la
sesión.

Una octava auditoría, esta vez de tolerancia a fallas, volvió sobre el
helper compartido descripto en la quinta auditoría de esta misma sección
—el que centraliza, para los cinco trabajos programados del módulo, el
recorrido de organizaciones y la apertura del contexto de inquilino de
cada una— y encontró que ese bucle exterior no tenía ninguna protección
propia contra una excepción: cada trabajo programado protegía únicamente
su propio recorrido interno, uno o dos niveles más adentro, con la técnica
de "mejor esfuerzo por candidato" ya descripta antes en esta sección. Si la
lectura masiva de una organización fallaba —un timeout del pool de
conexiones fue el ejemplo que motivó el hallazgo—, la excepción atravesaba
el bucle exterior sin que nada la detuviera, y ninguna organización
posterior a la que falló se procesaba en esa corrida. Para el trabajo de
autocompletado semanal (sección 4.4), el de menor frecuencia de todo el
sistema, eso equivalía a una semana entera sin procesar para cualquier
clínica que no fuera la primera en la falla, aunque su propia lectura
nunca hubiera fallado. La corrección movió la protección un nivel hacia
afuera: el `try`/`catch` pasó a envolver la iteración completa de cada
organización dentro del helper compartido —tanto la resolución de su
usuario SYSTEM como la llamada al trabajo del cron—, de modo que una
organización cuya iteración lanza una excepción, en cualquiera de esos dos
pasos, queda registrada como error (con su traza, a diferencia del aviso
sin traza que ya recibía la organización sin usuario SYSTEM, un estado
válido y no una falla) y la corrida continúa con la organización
siguiente. Al vivir en el helper compartido y no en cada cron por
separado, la corrección alcanzó a los cinco trabajos programados de esta
sección con un único cambio, la misma ventaja de centralización que ya
había motivado extraer el helper en la quinta auditoría.

Una novena auditoría encontró dos fallas relacionadas en el propio job de
confirmación descripto más arriba en esta sección y en el job de
cancelación automática que depende de él. La primera es que la ventana de
detección, al definirse siempre hacia adelante desde el instante de cada
corrida, nunca podía alcanzar a un turno reservado con menos de 23 horas de
anticipación: si al momento de la reserva ya faltaban menos de 23 horas
para la cita, el turno jamás llegaba a estar dentro del rango de 23 a 25
horas en ninguna corrida futura del job horario, porque el tiempo que falta
hasta la cita sólo puede acortarse con el paso del tiempo, nunca volver a
entrar en un rango que ya quedó atrás. Ese turno quedaba entonces sin
solicitud de confirmación enviada nunca, y por lo tanto también sin la
posibilidad de que el paciente confirmara. La segunda falla estaba en el
orden de las operaciones dentro del propio job: la columna que registra el
envío de la solicitud se escribía, junto con el asiento de auditoría, antes
de renderizar y enviar efectivamente el mensaje. Si ese envío fallaba —una
falla del proveedor de mensajería, o un error de renderizado— la columna
quedaba de todos modos marcada como enviada, y el job de cancelación
automática por falta de confirmación, que sólo mira esa columna para saber
si corresponde iniciar el plazo de cuatro horas de espera, cancelaba el
turno pasado ese plazo por "falta de confirmación" sobre un mensaje que en
los hechos nunca había llegado a salir.

La corrección a la primera falla hace que la propia reserva del turno, y no
únicamente la corrida horaria del job, sea capaz de disparar la solicitud
de confirmación: si al reservarse el turno la anticipación ya es menor o
igual a la cota superior de la ventana de detección, la solicitud se envía
de inmediato como parte de la misma operación de reserva, en lugar de
esperar a una corrida del job que —para ese turno en particular— podría
llegar demasiado tarde o no llegar nunca. La secuencia de guardas, envío y
registro de auditoría se extrajo a un servicio propio, separado del job,
precisamente para que la reserva de turnos y la corrida horaria pudieran
compartir la misma lógica sin duplicarla: la única diferencia entre ambos
casos es quién decide que un turno determinado corresponde procesar ahora,
no cómo se procesa una vez decidido. La corrección a la segunda falla
invirtió el orden de las operaciones dentro de ese servicio compartido: la
columna que marca la solicitud como enviada se escribe primero, para
reservar el turno frente a una corrida concurrente que pudiera estar
procesándolo al mismo tiempo, pero si el renderizado o el envío fallan
después de esa marca, la corrección deshace la escritura y deja la columna
otra vez sin marcar, de modo que una corrida posterior —mientras el turno
siga dentro de la ventana— pueda reintentar el envío en lugar de darlo por
hecho. El asiento de auditoría que certifica el envío se retrasó, en la
misma corrección, hasta después de que el envío efectivamente se
concreta, para que la auditoría del sistema no llegue a registrar un envío
exitoso sobre un mensaje que en los hechos falló.

Una décima auditoría, sobre el propio job de recordatorio descripto más
arriba en esta sección, encontró dos fallas relacionadas. La primera es que
el valor por defecto de la ventana de recordatorio —24 horas, elegido en su
momento precisamente porque coincidía con la ventana del job de
confirmación— junto con el ancho de banda de detección de una hora hacia
cada lado que ese job reutiliza del de confirmación, reproducía exactamente
la misma banda de 23 a 25 horas que ya usa la confirmación. Para cualquier
organización que nunca personalizara esa configuración, el caso esperable y
no un caso extremo, un turno recibía el pedido de confirmación y, dentro de
la misma hora en que el paciente respondía, un recordatorio redundante sobre
algo que acababa de confirmar. La segunda falla estaba en el propio texto de
la plantilla: decía "mañana" de forma fija, aunque la ventana de recordatorio
es explícitamente configurable por inquilino a cualquier cantidad positiva de
horas de anticipación —un inquilino configurado a dos horas recibía "mañana"
el mismo día en que el turno era, y uno configurado a cuarenta y ocho horas
recibía "mañana" sobre un turno que en realidad era pasado mañana.

La corrección al valor por defecto lo bajó de veinticuatro a dos horas,
separando con margen amplio la ventana de recordatorio de la banda fija de
confirmación sin acercarse al otro límite de negocio existente en las
inmediaciones, el umbral de cuatro horas de la cancelación automática por
falta de confirmación. La corrección al texto reemplazó la palabra fija
"mañana" por un marcador nuevo, calculado en el propio job a partir de la
brecha real en días de calendario entre el instante en que el recordatorio
se envía y el horario del turno —no a partir del valor de configuración de
horas de anticipación—, de modo que el texto queda correcto sin importar qué
ventana produjo ese envío en particular: "hoy" si el turno cae el mismo día
de calendario que el envío, "mañana" si cae exactamente un día después, o la
fecha literal para cualquier brecha mayor. Derivarlo de la brecha real y no
de un mapeo fijo sobre el valor configurado evita que el propio margen de
una hora que introduce la banda de detección, o un valor de configuración
atípico, produzcan una palabra equivocada. El formateo de fecha que ese
tercer caso necesita se extrajo, dentro del mismo archivo de formateo
compartido de notificaciones, a una función privada que ya reutiliza el
formateador de fecha y hora completos — la misma clase de duplicación que
una auditoría anterior de esta sección ya había encontrado una vez entre
los dos jobs, ahora evitada dentro de un mismo archivo en lugar de entre dos.

Una undécima auditoría, también de cotejo entre el código y el documento de
requisitos, volvió sobre la migración de datos que siembra el texto base de
cada plantilla en la configuración de cada organización, descripta más
arriba en esta sección, y encontró que esa migración original insertaba
sólo cinco de las siete claves de plantilla que existían para entonces: las
dos correspondientes al aviso y a la solicitud de confirmación de
reprogramación de turno se habían agregado a la lista de plantillas después
de que esa migración ya se hubiera escrito y aplicado, sin que ninguna
migración posterior la completara. El seed de desarrollo sí recorre la
lista completa de claves, de modo que una organización creada después del
hallazgo recibía las dos filas sin problema; una organización ya existente,
en cambio, no tenía fila propia para ninguna de las dos y dependía
enteramente de la constante del código, exactamente el problema que la
propia migración original existe para evitar. La corrección agregó una
migración de datos nueva, con la misma condición de no sobrescribir una
fila que la organización ya hubiera personalizado, que inserta el texto
base de esas dos claves para toda organización existente. No fue necesario
tocar el motor de plantillas ni el seed, porque ninguno de los dos tenía el
defecto: el primero ya prefiere la fila de configuración sobre la constante
cuando existe alguna, y el segundo ya declara la lista de claves recorriendo
el enumerado completo en lugar de una lista propia que hubiera podido
quedar desactualizada de la misma manera que la migración.

Una prueba de uso real como paciente nuevo mostró que los tres jobs
dirigidos al paciente —el pedido de confirmación, el recordatorio y la
cancelación automática por falta de respuesta— no reconocían la primera
sesión de un paciente nuevo como una unidad. Esa sesión se almacena como dos
turnos contiguos, uno por cada bloque de la agenda del profesional (sección
4.4), y la capa conversacional ya la presentaba como un único turno de
duración total (sección 4.6). Los jobs, en cambio, recorrían las filas de a
una, de modo que el paciente recibía dos pedidos de confirmación por dos
supuestos turnos de media hora, después dos recordatorios, y, al no quedar
registrada su respuesta, dos avisos de cancelación. La corrección hizo que
los tres jobs operen sobre la sesión y no sobre la fila. El pedido de
confirmación y el recordatorio reclaman, con una única escritura guardada,
la marca de idempotencia de todas las mitades a la vez y envían un solo
mensaje con la hora de inicio de la sesión —y, en el caso de la
confirmación, su duración completa—; cuando el job llega a la otra mitad ya
no queda nada que reclamar. Se descartó deduplicar los candidatos dentro de
cada corrida porque las dos mitades pueden entrar en la ventana de detección
en corridas distintas, y sólo una marca compartida en la base de datos
garantiza un único envío sin importar en qué corrida, ni en qué orden,
aparezca cada mitad. Esa misma marca compartida es la que permite que la
cancelación automática trate a la sesión como un todo: cada mitad conserva
su propia cancelación, su asiento de auditoría, su reasignación y su aviso
al profesional —su agenda efectivamente liberó dos bloques—, pero el
paciente recibe un único aviso. El criterio para reconocer las dos mitades
quedó expresado una sola vez, como una consulta compartida con el colapso
que ya usaba la capa conversacional, para que lo que un job agrupa en la
base de datos y lo que el chatbot agrupa en memoria no puedan llegar a
diferir.

La corrección que permitió a la reserva disparar su propia solicitud de
confirmación resolvió el problema para un único camino de escritura, y una
revisión posterior encontró otros dos que podían dejar un turno reservado a
menos de 23 horas sin solicitud (TASK-252). El primero es la reasignación
desde la lista de espera: el turno que se le asigna al candidato que acepta
nace reservado y, como una cancelación se admite hasta cuatro horas antes de
la cita, suele quedar a muy pocas horas de distancia. El segundo es la
reprogramación de un turno todavía no confirmado, que vacía la marca de
solicitud enviada para que se pregunte por la fecha nueva, pero que, si esa
fecha queda a menos de 23 horas, la deja fuera del alcance del job horario.
En ambos casos el turno no llegaba nunca a confirmarse y, por lo tanto,
tampoco recibía código de acceso, de modo que el paciente encontraba la
puerta cerrada; ni siquiera la cancelación automática lo alcanzaba, porque
esta sólo actúa sobre turnos cuya solicitud consta como enviada. La
corrección trasladó la decisión de "pedir ahora o dejar al job" al servicio
de confirmación compartido, ubicado en un módulo propio para que la lista de
espera pudiera usarlo sin depender del módulo de turnos, que a su vez ya
dependía de ella. Los tres caminos que pueden dejar un turno reservado —la
reserva, la reasignación y la escritura de una reprogramación— lo invocan
una vez confirmada su transacción. En la reprogramación, el enganche se ubicó
en la escritura misma y no en la validación previa, porque esa escritura es
la que comparten la reprogramación inmediata y la aceptación diferida de una
propuesta, y se limitó a los turnos que siguen reservados: uno ya confirmado
conserva su estado y recibe en la misma operación su código nuevo, de modo
que preguntarle otra vez habría sido pedir una respuesta que el paciente ya
dio. Por último, el job horario pasó a funcionar como red de seguridad: el
límite inferior de su ventana dejó de ser 23 horas por delante y pasó a ser
el instante de la corrida, conservando el superior en 25 horas. Cualquier
camino, presente o futuro, que deje un turno reservado sin solicitud queda así
cubierto en menos de una hora, y un envío fallido cuya marca se revirtió
sigue reintentándose hasta la hora del turno y no sólo mientras este
permanezca en la banda de 23 a 25 horas.

La corrección del valor por defecto del recordatorio, descripta más arriba,
cambió la constante del código pero no los datos ya guardados (TASK-253). La
migración que había sembrado la regla en cada organización existente cargó
24 horas, con el argumento de que coincidía con la ventana del pedido de
confirmación, que es justamente la coincidencia que después se identificó
como falla. Más tarde se limitó la configuración por el panel a un máximo de
21 horas, pero tampoco eso alcanzó a esas filas. En las organizaciones
anteriores a esa corrección, el recordatorio seguía saliendo alrededor de un
día antes y sólo a los turnos ya confirmados, y el job lo aceptaba porque
únicamente verificaba que el valor fuera un entero positivo. La corrección se
hizo en dos niveles. Una migración de datos nueva lleva a dos horas sólo las
filas que valen exactamente 24. Eso no pisa ninguna decisión de la clínica,
porque el endpoint de configuración nunca permitió guardar ese valor: sólo
pudo venir de la migración original. Esa migración no se modificó, porque ya
estaba aplicada y alterarla habría cambiado su suma de verificación en cada
base migrada; la explicación de por qué 24 era un error quedó en la nueva.
Además, el job de recordatorio pasó a descartar cualquier valor por encima
del mismo máximo que aplica el endpoint y a usar el valor por defecto, como ya
hacía con un valor mal formado. Así, un valor cargado a mano en la base no
puede reproducir el problema, y el endpoint y el job aplican una misma regla,
definida una sola vez junto a las demás constantes del recordatorio.

Hasta este punto, un aviso que no llegaba al paciente sólo quedaba en los
registros del servidor, de modo que la administración no se enteraba de que
alguien no había recibido, por ejemplo, su pedido de confirmación o su
código de acceso. La incorporación de un listado de avisos no entregados al
panel de administración (TASK-250) partió de una característica de la
plataforma de mensajería: WhatsApp rechaza muchos mensajes después de
haberlos aceptado —el caso típico es un número que no tiene la aplicación—,
y ese rechazo llega más tarde por el webhook, identificado únicamente por el
id que la plataforma le asignó al mensaje. Por eso no alcanzaba con anotar
los envíos que fallaban en el momento: el servicio de entrega, que desde la
incorporación de las plantillas es el único punto por donde sale un mensaje
iniciado por el sistema, pasó a registrar cada intento en una tabla propia,
con ese id cuando el envío se aceptó y con el motivo cuando se rechazó, y el
webhook pasó a marcar como fallido el aviso cuyo id informa la plataforma.
El puerto de mensajería se amplió en consecuencia para devolver el id del
mensaje y, ante un rechazo, el código de error del proveedor, sin que el
dominio conozca la forma de las respuestas de Meta. La tabla nunca almacena
el texto ni los parámetros del aviso, porque en ellos viaja el código de
acceso, ni una copia del teléfono, que el panel toma del paciente; y
escribirla nunca altera el resultado del envío, ya que el servicio de
confirmación revierte su marca ante un error y lo haría también ante un
registro fallido, enviando dos veces el mismo pedido. El código de error se
traduce, mediante una función pura, a un conjunto reducido de motivos sobre
los que la administración puede actuar, y el código original queda guardado
para su análisis. Marcar un aviso como resuelto queda registrado en la
propia fila y en la traza de auditoría, dentro de una misma transacción
condicionada a que el aviso siga pendiente, de modo que entre dos
administradores que resuelven a la vez prevalece el primero.

## 4.6 Capa conversacional y WhatsApp

El Módulo 5 se abrió con el adaptador de IA (P5.1, TASK-46), la pieza que
conecta el futuro orquestador del chatbot con un modelo de lenguaje real. El
diseño del puerto y del adaptador se apoya en los conceptos de *function
calling* ya introducidos en el Marco Teórico (2.2). El puerto `AIPort`, ya
declarado en la fase de Fundaciones como una interfaz de una sola operación
resuelta por un adaptador *stub*, recibió en esta tarea su primera
implementación real —`OpenAiAdapter`, sobre el SDK oficial `openai`, que
hoy opera contra el modelo GPT-6 Luna (en esta tarea se construyó contra
GPT-4o mini, reemplazado más tarde por deprecación, como se describe al
final de esta sección)— y, con ella, un contrato más completo:
`processMessage` pasó a aceptar el historial completo de la conversación,
el conjunto de herramientas disponibles para ese turno y, opcionalmente, la
instrucción de sistema, devolviendo una respuesta que puede traer texto,
una o más solicitudes de uso de herramienta (*tool_use*), o ambas a la vez.
La ampliación del contrato, más allá de la firma mínima sugerida por el
ticket, fue necesaria porque una interfaz de un solo mensaje sin
herramientas ni instrucción de sistema no habría sido utilizable por el
orquestador que la consumirá en una fase posterior (P5.3, TASK-48): sin
conversación multi-turno no hay chatbot, y sin instrucción de sistema no
hay forma de que el orquestador incorpore el contexto del inquilino, que el
propio ticket reserva explícitamente para esa fase posterior.

La elección de OpenAI como proveedor —con GPT-4o mini como modelo en el
momento de esta tarea— no surgió del texto del ticket
—cuyo título en el tablero, "Adaptador de IA con Sonnet", nombra a Claude
Sonnet de Anthropic— sino del documento de evaluación de tecnologías de
inteligencia artificial conversacional elaborado como insumo del Objetivo
Específico 2 del anteproyecto. Ese documento ubica la tarea que debe cubrir
el modelo de lenguaje en este chatbot como de complejidad conversacional
media —comprensión de intención, conducción del diálogo, invocación de
funciones del backend y redacción de respuestas breves—, sin requerir las
capacidades de razonamiento de frontera de los modelos más costosos, y
prioriza en consecuencia el equilibrio costo–calidad entre los tiers
económicos de cada proveedor. En esa comparación, GPT-4o mini —el tier
económico de OpenAI evaluado entonces— resultó sensiblemente más
económico que el tier equivalente de Anthropic (Claude Haiku 4.5), y el
documento señala además la madurez de su function calling —clave porque el
bot debe invocar de forma confiable las funciones del backend: consultar
grilla, reservar, generar PIN— como una fortaleza distintiva. Esos mismos
criterios son los que sostienen al modelo vigente, GPT-6 Luna, el más
económico y rápido de su familia y con la misma interfaz de herramientas.
Una primera versión de esta tarea, escrita antes de que este proveedor se
verificara contra ese documento, se había implementado por error sobre
Claude Sonnet; la implementación se rehizo por completo sobre GPT-4o mini,
el modelo de OpenAI de entonces, antes de cerrar la tarea, y este pasaje
describe únicamente esa versión final, cuyo modelo fue sustituido después
por GPT-6 Luna.

Las formas de dato del puerto —mensaje, bloque de texto, bloque de uso de
herramienta, bloque de resultado de herramienta, respuesta— se definieron
como tipos propios del dominio en `ai.port.ts`, en vez de reexportar los
tipos de un SDK de proveedor concreto. La decisión sigue el mismo principio
que ya regía a `MessagingPort` y `LockPort` desde Fundaciones: el dominio
no debe conocer el proveedor concreto detrás de un puerto, y usar los tipos
del SDK en la firma del puerto habría filtrado un detalle de
infraestructura —qué forma exacta tiene un bloque de contenido para ese
proveedor— hasta la capa de dominio, acoplando a cualquier futuro
consumidor del puerto (el orquestador, y eventualmente sus pruebas) a esa
forma concreta en lugar de a la abstracción. La traducción entre ambos
mundos —dominio y SDK— se aisló en un módulo de funciones puras
(`openai.mappers.ts`), separado del adaptador, para poder probarla de forma
independiente del cliente HTTP y de la política de reintentos. El cambio de
proveedor a mitad de la propia tarea terminó siendo, de hecho, la prueba de
que esa separación cumple su propósito: `ai.port.ts` no necesitó ningún
cambio de tipos al pasar de Anthropic a OpenAI, sólo el adaptador y su
módulo de mapeo.

El modelo y la clave de API se resuelven como configuración global del
sistema —variables de entorno `OPENAI_MODEL` (con `gpt-6-luna` como valor
por defecto vigente) y `OPENAI_API_KEY`—, nunca por inquilino, siguiendo la
instrucción explícita del ticket de que la marca blanca de este módulo se
resuelve enteramente en la instrucción de sistema que el orquestador arme
por inquilino, no en qué modelo ni qué credencial se usa. La clave se lee
una única vez, al construirse el cliente del SDK, con el mismo criterio de
*fail-fast* que ya aplica `JWT_SECRET` en el módulo de autenticación: si
falta, el arranque de la aplicación falla de inmediato en lugar de fallar
recién en el primer mensaje que un paciente le escriba al chatbot.

El manejo de errores es la parte del ticket con más decisiones de diseño
propias. El SDK `openai` ya reintenta automáticamente errores 429 y 5xx con
backoff exponencial, pero esa política vive dentro del transporte HTTP del
cliente y no es observable ni fácil de ejercitar con un doble de prueba
determinista. Se optó entonces por apagar el reintento incorporado del SDK
(`maxRetries: 0` al construir el cliente) e implementar la política pedida
por el ticket —reintento sólo ante 429/5xx, backoff exponencial, tope de
tres intentos— explícitamente en `OpenAiAdapter`, distinguiendo las clases
de error tipadas que expone el SDK (`RateLimitError`, `InternalServerError`)
de cualquier otro error, que se propaga sin reintentar. Agotado el cupo de
intentos, o ante un error no reintentable, el adaptador lanza
`AIProcessingError` —un `Error` de dominio, no una `HttpException`, con el
mismo criterio ya aplicado a `MissingTenantContextError` y a los errores de
`NotificationTemplateService`: el puerto no está detrás de un controlador
propio, así que no hay una respuesta HTTP concreta a la cual atarse— con un
mensaje descriptivo que nombra el estado y el tipo del error subyacente,
nunca su cuerpo completo ni, por construcción, la clave de API:
`OpenAiAdapter` nunca la recibe directamente, sólo el cliente del SDK ya
construido, inyectado por un token de dependencias separado
(`OPENAI_CLIENT`) que además permitió, en las pruebas, sustituir el cliente
real por un doble sin tocar el resto del cableado de inyección de
dependencias del módulo.

La traducción hacia la API de OpenAI expuso dos diferencias reales frente
al diseño original pensado sobre Anthropic, no sólo cosméticas. La primera
es que Chat Completions no tiene un campo `system` separado del resto de
los mensajes como sí tiene la API de Anthropic: el adaptador antepone la
instrucción de sistema como un mensaje más, con rol `system`, al principio
del historial. La segunda es que un turno de usuario con varios resultados
de herramienta no tiene equivalente de un único mensaje: mientras Anthropic
admite varios bloques `tool_result` dentro de un mismo turno de usuario,
OpenAI exige un mensaje `tool` independiente por cada llamada que se
responde, de modo que el módulo de mapeo traduce con un `flatMap` —un
mensaje de dominio puede convertirse en cero, uno o varios mensajes de
OpenAI— en lugar de una correspondencia uno a uno. Se agregó además un
resguardo defensivo específico de este proveedor: a diferencia de
Anthropic, que entrega los argumentos de una llamada a herramienta ya
parseados, OpenAI los entrega como una cadena JSON cruda que el propio
proveedor advierte que el modelo no siempre genera válida, por lo que un
parseo fallido se envuelve en un `AIProcessingError` descriptivo en lugar
de propagar una excepción de sintaxis sin contexto.

Con el adaptador real reemplazando al stub, el binding de `AI_PORT` en
`IntegrationsModule` deja de ser el único puerto de integración externa sin
implementación real: junto con `WaitlistResponsePort` (P4.5), es el segundo
en dejar de depender de un adaptador de prueba. `MessagingPort` y
`LockPort` siguen detrás de sus stubs, a la espera de las integraciones de
WhatsApp y TTLock de fases posteriores. La definición concreta de las
herramientas que el chatbot podrá invocar (P5.2, TASK-47) y el orquestador
que arme el historial, la instrucción de sistema por inquilino y el ciclo
de ejecución de herramientas (P5.3, TASK-48) quedan fuera del alcance de
esta tarea; ambos consumen el puerto tal como quedó definido aquí, sin
necesitar cambios adicionales de contrato para lo que se conoce hasta el
momento.

La segunda tarea del módulo (P5.2, TASK-47) definió el catálogo completo de
herramientas que el modelo puede invocar —disponibilidad, reserva,
confirmación, reprogramación, cancelación y consulta de turnos; búsqueda o
alta de paciente; registro y verificación de consentimiento; solicitud de
receta; y preguntas frecuentes—, cada una como un adaptador delgado sobre
un servicio de dominio ya construido en los módulos de Turnos y Pacientes,
sin lógica de negocio propia. Dos piezas de dominio no existían todavía y
se agregaron porque las herramientas no tenían a qué delegar sin ellas: el
modelo `Faq` —el diagrama entidad-relación ya lo dibujaba, pero nada antes
del chatbot lo necesitaba— con su propio servicio de lectura, y el servicio
que efectivamente escribe una `PrescriptionRequest`, entidad que existía
sólo como esquema desde el Motor de Turnos sin ningún llamador.

Las once herramientas comparten una única función de ensamblado en lugar de
repetir, once veces, las mismas cuatro partes que el ticket pide de cada
una: validar la entrada, resolver quién ejecuta la escritura, llamar al
servicio de dominio y devolver un resultado estructurado sin nunca lanzar
una excepción al modelo. Esa función compone tres piezas menores y también
reutilizables: la validación por class-validator —el mismo pase que ya
corren los DTO HTTP, y a mano, el importador de pacientes—, la resolución
del actor que ejecuta la escritura, y la conversión de cualquier excepción
en un resultado descriptivo. Esta última reutiliza directamente la
jerarquía de excepciones HTTP de Nest en lugar de inventar un esquema de
error propio: cada servicio de dominio ya lanza `NotFoundException`,
`BadRequestException` o `ConflictException` con un mensaje pensado para
mostrarse a quien hizo el pedido, y ese mismo mensaje —en vez del cuerpo de
una respuesta HTTP que aquí no existe— es el que la herramienta devuelve.

La resolución del actor es la pieza que conecta esta tarea con una decisión
tomada en Fundaciones y hasta ahora sin más consumidor que los trabajos
programados: el rol SYSTEM, sembrado una vez por organización, para
atribuir escrituras que no tienen un usuario humano detrás. Varios métodos
del servicio de turnos —reservar, confirmar, cancelar, reprogramar— ya
distinguían ese rol explícitamente antes de esta tarea, en particular
reprogramar, cuyo comentario nombra al bot como el caso que no debe exigirle
confirmación al paciente porque la propia solicitud del paciente ya es esa
confirmación. Lo único que faltaba era cómo resolver, desde un llamador sin
una petición HTTP detrás, cuál es el usuario SYSTEM de la organización en
curso — y ahí la diferencia con los trabajos programados es la que importa:
un cron no tiene ningún contexto de inquilino todavía y debe recorrer todas
las organizaciones desde afuera, mientras que una herramienta del chatbot
corre dentro de una conversación que ya pertenece a un inquilino. La
función nueva asume entonces que ese contexto ya está abierto —el futuro
orquestador lo abre una vez por turno de conversación, tal como una petición
HTTP lo abre una vez por request— y lee el usuario SYSTEM a través del
cliente ya acotado, sin recibir ni aceptar un identificador de organización
por parámetro. Esa ausencia es, a la vez, la respuesta concreta al
requisito de marca blanca del ticket: ningún `input_schema` declara ese
campo, así que no hay ningún camino por el que una herramienta pueda
terminar actuando para un inquilino distinto del que ya está en curso.

La búsqueda de preguntas frecuentes se resolvió con una similitud de
palabras normalizadas —minúsculas, sin tildes ni puntuación, comparadas
como conjuntos— en lugar de incorporar un motor de búsqueda semántica o una
extensión de base de datos para eso. El conjunto de FAQ de una organización
es, en la escala de este caso de estudio, unas pocas decenas de filas
curadas por la propia clínica, no el volumen para el que existen esas
herramientas, y ninguna de las dos estaba integrada en el proyecto en
ningún otro punto; por debajo de un puntaje mínimo la herramienta responde
que no encontró nada en lugar de forzar una respuesta, dejando en manos del
modelo —no de la herramienta— decidir qué decirle al paciente, en línea con
el resto del diseño: ninguna herramienta decide qué se comunica, sólo
entrega datos.

La herramienta de búsqueda o alta de paciente terminó exigiendo más datos
que los que el ticket enumera en su firma ilustrativa. El DTO de alta de
paciente, construido en el módulo de Pacientes con el comentario explícito
de que lo usan tanto un administrador como el chatbot, exige fecha de
nacimiento y contacto de emergencia además de nombre y apellido, porque el
documento de requisitos los pide como datos obligatorios para poder
reservar un turno; aceptar la firma abreviada del ticket habría creado
pacientes no reservables, pateando el mismo error hacia el momento de la
reserva en lugar de evitarlo en el alta. La herramienta terminó
reutilizando ese DTO completo —no un DTO abreviado propio—, con los cuatro
campos adicionales declarados opcionales en su propio contrato: el chatbot
puede invocarla primero sólo con el documento para verificar si el
paciente ya existe, y una segunda vez con el resto si tiene que darlo de
alta.

La herramienta de solicitud de receta, por último, se acotó deliberadamente
a lo que el ticket pide —dejar la solicitud con estado pendiente en base,
sin generar ninguna receta— y no disparó la notificación al profesional
que el tipo de evento correspondiente ya tiene declarado en el esquema
desde el Motor de Turnos, con un comentario explícito de que todavía no
tiene ningún llamador: conectarla aquí hubiera sido una decisión —a quién y
cuándo notificar— que no le corresponde a esta tarea, sino a la que
construya el flujo conversacional completo alrededor de esta herramienta
en una fase posterior.

La tercera tarea del módulo (P5.3, TASK-48) cerró el círculo entre el
adaptador de IA y el catálogo de herramientas: el orquestador de
conversación, la pieza que efectivamente conduce un turno del diálogo con
el paciente. `OrquestadorService.procesar(sessionId, mensajeEntrante,
organizationId)` recupera el historial de la sesión en curso, arma la
instrucción de sistema del inquilino, llama a `AIPort` con el catálogo
completo de herramientas de la tarea anterior y, si la respuesta trae una o
más solicitudes de uso de herramienta, las ejecuta, agrega cada resultado
al historial como el bloque `tool_result` correspondiente y vuelve a llamar
al modelo — repitiendo el ciclo hasta que la respuesta trae únicamente
texto, o hasta un tope de diez vueltas pensado como resguardo contra un
modelo que entrara en un ciclo de invocación sin fin. Lo primero que hace
`procesar` es abrir el contexto de inquilino para todo el turno con el
identificador de organización recibido por parámetro, exactamente como un
interceptor HTTP lo abre una vez por petición: es la promesa que el propio
comentario de la resolución del actor SYSTEM, escrito durante la tarea
anterior, ya dejaba anotada como pendiente para "el futuro orquestador", y
con ese contexto abierto tanto la configuración del inquilino como cada
herramienta que el modelo invoque durante el resto del turno leen a través
del cliente de Prisma ya acotado, sin necesitar un identificador de
organización propio en ningún punto intermedio.

El historial de la conversación se resuelve con el mismo criterio que ya
gobierna otra regla dependiente del tiempo en el sistema: sin un trabajo
programado dedicado. `ConversationSessionStore` guarda el historial en un
mapa en memoria, de alcance de proceso —suficiente para el despliegue de
instancia única previsto para el piloto, ya que el stack del proyecto no
declara ninguna infraestructura de caché además de Postgres—, y cada
lectura compara la marca de tiempo de la última actividad de esa sesión
contra el umbral de inactividad vigente del inquilino, descartando la
entrada ahí mismo si ya venció en lugar de esperar a que un trabajo
programado la recorra: la misma lógica de "la lectura es lo que nota que el
plazo venció" que ya aplica la regla de inactividad de pacientes del Módulo
2. El umbral, que el ticket da como "configurable, valor por defecto 30
minutos" sin precisar si es una configuración global o por inquilino, se
resolvió como dato por inquilino en `OrganizationConfig`, siguiendo la
misma instrucción general que ya rige el resto de los plazos configurables
del sistema. El identificador de sesión en sí —celular del paciente más
identificador de organización, para que dos inquilinos nunca compartan una
entrada del mapa aunque un paciente les escriba a ambos desde el mismo
número— queda como una función pura exportada (`buildSessionId`),
lista para que el futuro webhook de WhatsApp (P5.8, TASK-53) la use al
recibir cada mensaje entrante, sin que el orquestador necesite conocer ni
imponer ese formato.

El system prompt sigue exactamente el mismo mecanismo de personalización
por inquilino que ya resolvieron las plantillas de mensajes de
notificación: un texto base en el propio módulo, sustituible por el que el
inquilino haya guardado en su configuración, con el nombre de la
organización interpolado sobre el resultado mediante el mismo marcador
`{placeholder}` que esas plantillas ya usan para `{patientName}` o
`{professionalName}`. El texto base declara el rol del bot ("gestiona
únicamente turnos médicos de la organización"), el tono esperado —claro,
cordial, breve, sin jerga médica— y los límites explícitos que el propio
ticket pide como refuerzo de los guardrails de una fase posterior: nunca
revelar observaciones del profesional, nunca informar montos de copago,
nunca derivar a un operador humano, y redirigir directamente al profesional
ante una emergencia. Las dos funciones puras que resuelven la sustitución
de `{placeholder}` se trasladaron a una ubicación compartida bajo
`src/common/`, en lugar de duplicarlas dentro del módulo del chatbot: eran,
literalmente, el mismo mecanismo que ya vivía junto a las plantillas de
notificación de P4.1, así que el módulo de notificaciones pasó a importarlas
desde ahí en vez de conservar su propia copia. Tanto el umbral de
inactividad como el texto base del system prompt se sembraron, además, en
una migración de datos para toda organización ya existente —no sólo en el
seed de desarrollo—, con la misma razón ya documentada para la regla de
inactividad de pacientes y para las propias plantillas de notificación: sin
esa fila sembrada, el requisito de "configurable por inquilino" existiría
únicamente como una constante del código, invisible para cualquier
organización productiva.

Cuatro lugares distintos del código —la regla de inactividad de pacientes,
dos umbrales del Motor de Turnos y la ventana del recordatorio de turno—
repetían ya, con comentarios casi idénticos entre sí, la misma
comprobación: aceptar un valor de configuración sólo si es un número entero
positivo, y devolver una constante de reserva en cualquier otro caso. El
umbral de inactividad de sesión de esta tarea necesitaba exactamente esa
misma lógica, así que en lugar de sumar una quinta copia se generalizó en
un método nuevo del servicio de configuración por inquilino
(`getPositiveInteger`), dejando los cuatro sitios preexistentes sin tocar
—una migración de esos cuatro al método nuevo excede el alcance de esta
tarea— pero disponible ya para cualquier regla futura con esa misma forma.

Un detalle de implementación no evidente hasta que se lo pisó por accidente
fue el manejo del arreglo de mensajes dentro del ciclo. Cada vuelta agrega
el turno del modelo y el resultado de cada herramienta al mismo arreglo en
construcción; pasar ese arreglo por referencia a `AIPort.processMessage` en
cada llamada funciona con el adaptador real —que serializa el pedido antes
de devolver el control—, pero deja una dependencia implícita sobre el
comportamiento de cualquier adaptador futuro que retuviera esa misma
referencia más allá de la llamada. Se optó por pasarle una copia superficial
del arreglo en cada vuelta en lugar del arreglo mutable en construcción, un
costo mínimo que evita esa clase de error para cualquier implementación de
`AIPort` que llegue a existir, no sólo la actual. Agotadas las diez vueltas
sin que el modelo devuelva una respuesta de sólo texto, el orquestador
lanza un error de dominio (`ToolCallLimitExceededError`) en lugar de armar
algún texto de disculpa por su cuenta —este servicio no está todavía detrás
de ningún controlador propio, así que qué llega a leer el paciente ante ese
error queda para cuando el webhook de WhatsApp exista— y deliberadamente no
guarda el historial de ese turno atascado, de modo que el próximo mensaje
del paciente arranca desde el último turno que sí produjo una respuesta, en
vez de repetir el ciclo trabado.

Con el orquestador ya implementado, el Módulo 5 completa el trayecto entre
el adaptador de IA (P5.1) y el catálogo de herramientas (P5.2): las tres
piezas encajan sin que ninguna de las dos anteriores haya necesitado
cambios de contrato para esta tarea, incluido el parámetro `system` que
P5.1 ya había agregado previendo exactamente este uso. Los guardrails que
refuerzan los límites del system prompt sobre la respuesta final del modelo
(P5.4, TASK-49), los flujos de negocio concretos por sobre este ciclo
genérico de herramientas (P5.5, TASK-50) y la integración real con
WhatsApp —incluido quién construye el identificador de sesión y quién
atrapa el error de tope de iteraciones— (P5.8, TASK-53) quedan para fases
posteriores del mismo módulo.

La cuarta tarea del módulo (P5.4, TASK-49) agregó la capa de guardrails que
el system prompt de la tarea anterior ya anticipaba como refuerzo, no como
reemplazo: un conjunto de reglas determinísticas —basadas en palabras clave
y expresiones regulares, no en una segunda llamada al modelo— que revisa la
conversación en dos puntos concretos del ciclo del orquestador. El primero
es el mensaje entrante del paciente, revisado antes de que el orquestador
llame al modelo o a cualquier herramienta: si contiene una palabra clave de
urgencia médica o de crisis de salud mental —el foco explícitamente
psiquiátrico/psicológico de la clínica hizo que este segundo grupo se
incorporara junto al de urgencias médicas generales—, el turno se corta ahí
mismo con el mensaje fijo de fuera de alcance, sin gastar ninguna llamada al
modelo sobre una respuesta que ya está decidida de antemano. El segundo
punto es la respuesta final en texto plano del modelo, revisada antes de
que se guarde en el historial de la sesión o se devuelva al paciente, contra
cuatro reglas independientes entre sí: ninguna mención del campo
observaciones del profesional, ningún monto de copago, ninguna derivación a
un operador humano, y ningún dato —nombre, turno, DNI— de un paciente ajeno
a la conversación en curso. Cualquiera de las cuatro reemplaza la respuesta
completa por uno de tres textos canónicos, nunca sólo el fragmento que la
violó, y ese texto reemplazado —nunca el original generado por el
modelo— es el que efectivamente queda guardado en el historial, para que un
turno bloqueado no reingrese como contexto en el que el propio modelo
"cree" haber dicho ya lo que el guardrail impidió decir.

A diferencia del umbral de inactividad de sesión y del texto del system
prompt (P5.3), las cinco reglas de esta tarea no son configurables por
inquilino: el propio ticket lo exige de forma explícita —los guardrails
son globales y ninguna configuración de organización puede desactivarlos—,
una excepción deliberada al criterio general del proyecto de tratar las
reglas de negocio como datos por inquilino en lugar de como constantes de
código, justificada de la misma forma que ya lo están los topes anti-abuso
del sistema: esto es un piso de seguridad, no una preferencia configurable
de la clínica. La regla sobre datos de otros pacientes resultó la más
limitada de las cinco por esa misma razón de diseño: el ticket la describe
en términos de "el profesional de la sesión activa", pero identificar a qué
paciente y a qué profesional pertenece la conversación en curso es
información que todavía no llega hasta esta capa —el guardrail, por
diseño del propio ticket, sólo analiza el texto ya generado, no los
parámetros con los que el modelo invocó cada herramienta durante el
turno—, y resolverla en esta tarea habría significado adelantar una
decisión de diseño reservada a los flujos de negocio de la fase siguiente
(P5.5, TASK-50). La regla se implementó en su lugar como dos resguardos de
texto deterministas y explícitamente heurísticos: un número suelto de siete
u ocho dígitos, la forma de un documento de identidad argentino, y una
referencia en tercera persona a un paciente nombrado ("el turno de
\<Nombre\>"), dado que una respuesta legítima siempre se dirige al paciente
en segunda persona.


Con el ciclo genérico de herramientas y la capa de guardrails ya en su
lugar, la última tarea de esta sección (P5.5, TASK-50) construyó los cinco
flujos conversacionales que el paciente recorre efectivamente —reservar,
confirmar, reprogramar, cancelar y consultar turnos— junto con los dos
pasos previos comunes a todos ellos: la identificación del paciente por
número de documento y la verificación del consentimiento antes de tomar
una reserva. En una arquitectura de *function calling* como la descripta,
implementar un flujo no consiste en escribir una máquina de estados por
flujo dentro del orquestador: quien conduce la conversación es el propio
modelo, y lo que el sistema aporta son el manual de procedimiento que ese
modelo lee en cada turno, las herramientas sin las cuales el
procedimiento no puede ejecutarse, y la aplicación determinística de
aquellos pasos que el documento de requisitos atribuye al sistema y no al
bot. La alternativa de codificar cada flujo como una máquina de estados
imperativa se descartó por duplicar, en código, la conducción que el
catálogo de herramientas ya delega en el modelo, anulando la razón misma
por la que se eligió esta arquitectura.

El manual de procedimiento se anexa al *system prompt* de cada turno, y
no se incorporó a la plantilla base que el inquilino puede sobrescribir.
La división separa dos cosas de naturaleza distinta: el texto base
describe rol, tono y límites del bot —exactamente la parte que una
implantación de marca blanca tiene razones legítimas para reescribir—,
mientras que el manual describe el procedimiento que imponen las
herramientas del propio sistema, de modo que una clínica que lo
reescribiera no estaría personalizando la reserva sino rompiéndola. Es el
mismo criterio aplicado a los guardrails en la tarea anterior, trasladado
del plano de la seguridad al del procedimiento. Al redactar el manual
apareció además una carencia no prevista en el enunciado de la tarea: la
consulta de disponibilidad recibe un rango de fechas y un modelo de
lenguaje no dispone de reloj, con lo cual ninguna expresión como "la
semana que viene" —que es como un paciente pide un turno por mensajería—
podía traducirse a un rango concreto. El *prompt* pasó entonces a
informar la fecha del día, resuelta en cada turno y no al construir la
constante, para que una conversación sostenida al día siguiente no reciba
la fecha del anterior.

Del lado de las herramientas, el catálogo de P5.2 resultó incompleto para
sostener el flujo de reserva: tanto la consulta de disponibilidad como la
reserva reciben el identificador del profesional, y el modelo no tenía
forma de obtener uno que no fuera inventándolo. Se agregó una herramienta
de listado de profesionales que delega en la misma lectura que ya servía
el listado HTTP del Módulo 1 y que, al resolverse por el cliente de
persistencia acotado por inquilino, queda confinada por construcción a la
organización de la sesión —la respuesta concreta al requisito de marca
blanca de que el chatbot sólo muestre profesionales del inquilino—. La
herramienta no recibe parámetros y devuelve únicamente identificador,
nombre y matrículas: el documento de requisitos establece que la
especialidad no modifica el flujo de reserva y que el paciente elige al
profesional con independencia de ella, y no exponer el dato resulta una
garantía más fuerte que instruir al modelo para que no filtre por él, ya
que un filtro que la herramienta no puede expresar es un filtro que el
modelo no puede aplicar.

El mismo criterio estructural resolvió el dato de contacto del paciente.
El enunciado de la tarea listaba el celular entre los datos que el bot
debía solicitar a quien no estuviera registrado, pero el número ya está en
la conversación: la clave de sesión definida en P5.3 es, precisamente, la
organización más el número desde el que el paciente escribe. Pedírselo
obliga a retipear un dato ya entregado de forma implícita, con la
posibilidad de equivocarse y de que la clínica quede con un número por el
que no puede contactarlo. El parámetro se retiró del esquema de la
herramienta de alta —no sólo de las instrucciones del manual— y el valor
se lee de un contexto de conversación por turno, equivalente del contexto
de inquilino ya existente y abierto por el orquestador dentro de él, de
modo que la herramienta lo obtiene sin que el modelo llegue a conocerlo.
Se descartó tanto sumar un parámetro adicional a la operación del
orquestador, que duplicaría un dato ya transportado por la clave de sesión
con posibilidad de discrepancia, como interpolar el número en el *prompt*
para que el modelo lo reenviara como argumento. El número se escribe
únicamente en el alta y nunca sobre una ficha existente, porque
reescribir el dato de contacto registrado por la clínica con cualquier
número que escriba sería una actualización destructiva silenciosa que el
documento de requisitos no contempla: lo que éste prevé es una
actualización de datos recién tras un año sin concurrir.

La verificación de consentimiento se reformuló para devolver, en el mismo
resultado, el texto que debe enviarse al paciente cuando no hay
aceptación registrada, renderizado con el mismo motor de plantillas —y
por lo tanto con la misma personalización por inquilino— que los avisos
de la sección anterior. La alternativa de exponer esa redacción como una
herramienta separada se descartó porque verificación y solicitud son un
único paso del flujo, y un modelo obligado a pedir la redacción por
separado tarde o temprano la improvisaría; tratándose del consentimiento
que exige la Ley 25.326, la redacción es precisamente lo que no admite
improvisación. La consulta de turnos del paciente, por su parte, pasó de
delegar en el listado general a devolver sólo los turnos activos y
futuros con el nombre del profesional de cada uno, porque los cuatro
flujos que parten de ella —consultar, confirmar, reprogramar y cancelar—
necesitan exactamente el conjunto de turnos sobre los que el paciente
todavía puede actuar, y ofrecerle al modelo un turno ya transcurrido sólo
habilita que el bot proponga cancelarlo. El conjunto de estados
considerados activos no se enumeró de nuevo sino que se deriva de la
máquina de estados del turno introducida en 4.4, como aquellos desde
los que la cancelación sigue siendo alcanzable, para que no pueda
desfasarse de ella en silencio.

El único paso de los cinco flujos que se implementó de forma
determinística, además de pedirse en el manual, es el ofrecimiento de
reprogramación posterior a una cancelación. El documento de requisitos lo
redacta como una acción del sistema —ante una cancelación, el sistema le
pregunta al paciente si desea reprogramar— y no como una sugerencia de
estilo para el bot; dejarlo enteramente en manos del modelo, además,
habría vuelto inverificable el criterio de aceptación correspondiente,
dado que una prueba con el puerto de inteligencia artificial simulado no
puede demostrar nada sobre un texto que la propia prueba redacta. El
ofrecimiento se aplica sobre el texto final del turno, en el mismo punto
y por la misma razón que los guardrails: una regla que debe cumplirse
para todos los pacientes no puede depender de que el modelo haya seguido
el *prompt* en esa ocasión. La condición que lo dispara son las
herramientas que efectivamente tuvieron éxito durante el turno y no el
texto de la respuesta, de modo que una cancelación rechazada por la
ventana mínima de anticipación —regla que ya vivía en el servicio de
turnos desde 4.4 y que deliberadamente no se replicó en esta capa— deja
el turno en pie y no genera ofrecimiento alguno; y una respuesta
bloqueada por un guardrail nunca recibe el agregado, porque anexarle una
pregunta reabriría la conversación que la regla acaba de cerrar. Si el
modelo ya ofreció la reprogramación con palabras propias, esa redacción
se conserva intacta.

La validación de los cinco flujos se hizo con pruebas de conversación
extremo a extremo contra la base de datos real, sustituyendo únicamente
el puerto de inteligencia artificial por un guion de llamadas a
herramientas y dejando reales el orquestador, el catálogo de
herramientas, los servicios de dominio de los Módulos 2 y 3 y el motor de
persistencia. Cada flujo se verifica por el estado que deja en la base y
no por el texto de la respuesta —que, con el modelo simulado, lo escribe
la propia prueba—: la reserva de un paciente nunca visto se comprueba por
el registro del paciente, la fila de consentimiento y el turno
resultantes; la confirmación, por la transición de estado y su marca
temporal; la reprogramación, por el instante actualizado del turno; y la
cancelación por debajo de la ventana mínima, por el turno que permanece
intacto. El doble del puerto verifica además que ninguna herramienta haya
fallado de forma inadvertida, ya que un guion cuyas herramientas fallaran
todas seguiría, de otro modo, dando por buena la conversación.

Sobre esos cinco flujos se incorporaron a continuación tres reglas de
negocio que el documento de requisitos atribuye a la conversación y no al
agendamiento: la validación de la edad del paciente cuando el profesional
elegido atiende únicamente a mayores, la respuesta a consultas sobre la
obra social del profesional, y la respuesta a consultas generales
apoyada en la base de preguntas frecuentes. Ninguna de las tres requirió
modificar el esquema. El indicador de sólo mayores y el tipo de atención
del profesional se habían modelado en 4.2, la fecha de nacimiento del
paciente y la marca de primera sesión del vínculo con cada profesional en
4.3, y la tabla de preguntas frecuentes junto con su búsqueda por
superposición de palabras se habían creado al construir el catálogo de
herramientas. Lo que faltaba no era estructura de datos sino exponer esos
hechos a la conversación en el instante en que el paciente los necesita.

La validación de edad ilustra esa diferencia con precisión. La regla ya
se aplicaba al reservar desde 4.4, de modo que ningún turno podía
crearse en violación de ella; pero se aplicaba al final del recorrido,
cuando el paciente ya había elegido profesional, consultado los horarios
libres y escogido uno, y el resultado era un error tras una conversación
completa. El requisito, en cambio, pide que el bot valide la edad y
finalice allí el flujo de reserva, lo que exige una respuesta antes de
ofrecer cualquier horario. Se agregó por eso una herramienta de
verificación previa, invocada inmediatamente después de que el paciente
elige profesional, que responde si ese profesional puede tomarlo y, si no
puede, por qué.

Incorporar ese tercer punto de aplicación obligó a resolver una
duplicación preexistente. La misma regla estaba escrita dos veces dentro
del servicio de turnos —una en la reserva y otra en la revalidación que
ejecuta la reprogramación—, con redacciones distintas para el mismo
rechazo. Llevarla a tres copias habría producido en una conversación el
peor desenlace posible: que el bot autorice y la reserva rechace a
continuación. La regla se extrajo entonces a un módulo sin estado ni
acceso a la base, que recibe las dos columnas del profesional, la fecha
de nacimiento del paciente y la edad mínima del inquilino, y devuelve el
motivo del rechazo o su ausencia; los tres consumidores leen esa única
definición. Es el mismo tratamiento que ya habían recibido la máquina de
estados del turno en 4.4 y la regla de inactividad del paciente en
4.3. La edad mínima se recibe como parámetro en lugar de leerse dentro
de la regla, porque es un valor de configuración por inquilino y una regla
que fuera a buscarlo necesitaría la base de datos, perdiendo la propiedad
que la vuelve verificable de forma aislada.

El motivo del rechazo se devuelve como un discriminante y no como un
texto redactado. Los casos son tres —el profesional cerró la admisión de
pacientes nuevos, el paciente no alcanza la edad mínima, o no hay fecha de
nacimiento registrada—, y el manual de flujos indica qué decirle al
paciente en cada uno, de modo que el rechazo se formula siempre igual en
lugar de depender de cómo el modelo parafrasee una oración recibida desde
el servidor. La separación del tercer caso respecto del segundo es
deliberada y corrige el tratamiento anterior, que los confundía: la fecha
de nacimiento es opcional en el esquema precisamente porque los registros
históricos incorporados en 4.3 con frecuencia no la traen, y decirle a
un adulto que no alcanza la edad mínima porque su ficha está incompleta
sería un error de información y no una restricción legítima.

Ese tercer caso no termina la conversación sino que la continúa. El
documento de requisitos establece que el chatbot valida la edad
solicitando el documento y la fecha de nacimiento, de modo que una ficha
sin fecha registrada plantea una pregunta y no un rechazo. La herramienta
de identificación del paciente ganó por eso un tercer camino: además de
buscar por documento y de dar de alta cuando no existe, completa los datos
obligatorios de reserva que el registro no tiene y la conversación acaba
de aportar, tras lo cual el manual de flujos indica volver a consultar la
elegibilidad y decidir con el dato recién obtenido. Lo que se escribe está
determinado por lo que falta y no por lo que el modelo envía: si el
registro ya tiene fecha de nacimiento y el modelo aporta otra, no se
escribe nada. Esa distinción es la que permite apartarse de la regla
establecida en el apartado anterior —los datos de contacto de un paciente
registrado son el registro de la clínica y no se reescriben desde la
conversación— sin contradecirla, porque completar un valor nulo agrega un
hecho que la ficha nunca tuvo mientras que sobrescribir uno existente es
la actualización destructiva que aquella regla rechaza. La escritura pasa
por el mismo servicio auditado que usan la aplicación y la API, de modo
que la traza registra qué campos completó la conversación y ninguno más, y
una ficha ya completa no paga escritura ni deja entrada alguna.

La lista de datos que una reserva exige —documento, fecha de nacimiento y
contacto de emergencia, de los cuales sólo los dos últimos pueden faltar,
por ser el documento una columna no nula— quedó también extraída a un
módulo puro compartido. Estaba escrita tres veces: en la lectura de estado
de datos del paciente construida en 4.3, en la validación previa de la
reserva de 4.4 y en esta herramienta que ahora los completa. La
consecuencia de un desfasaje entre esas copias sería la misma que en el
caso de la regla de edad, sólo que un paso más tarde: un bot que completa
lo que se le dijo que faltaba y una reserva que después rechaza por un
campo que nadie le pidió al paciente. El módulo devuelve la lista en orden
fijo, para que la conversación pida los datos siempre en la misma
secuencia, y la herramienta de identificación se la entrega al modelo en
cada respuesta en lugar de dejar que la infiera de qué campos llegan en
nulo, que sería hacerle rederivar en lenguaje natural una regla del
sistema.

Esta verificación es una salida temprana del recorrido conversacional y
no un control: la reserva sigue aplicando la misma regla al recibir el
pedido, y una prueba lo comprueba simulando un modelo que ignora la
verificación y reserva de todos modos, con el turno rechazado igualmente.
El criterio es el mismo que gobierna la relación entre el *system prompt*
y los guardrails: un paso que depende de que el modelo lo ejecute puede
mejorar la conversación, pero nunca puede ser lo que garantiza una regla.
Una consideración análoga determinó qué predicado define a un "paciente
nuevo" a estos efectos. El vínculo entre paciente y profesional lleva
tanto un tipo —nuevo o recurrente— como una marca de primera sesión, y la
regla de inactividad de 4.3 degrada el tipo a "nuevo" cuando el
paciente deja de concurrir durante más de un año, mientras que la marca
de primera sesión permanece en falso una vez que esa sesión ocurrió. Se
adoptó la marca de primera sesión, que es la que ya usaba la reserva:
usar el tipo habría reintroducido por otra vía la discrepancia que toda
la extracción de la regla buscaba evitar, y además habría sometido a la
restricción de admisión de pacientes nuevos a personas que son pacientes
del profesional desde hace años.

La consulta sobre obras sociales se resolvió ampliando el listado de
profesionales que el flujo de reserva ya invoca, en lugar de agregar una
herramienta propia. La lectura que sirve ese listado ya cargaba, con cada
profesional, las obras sociales que acepta —según el modelo de aceptación
descrito en 4.1, donde la obra social es un catálogo global sin dueño y
lo que pertenece a un profesional es su aceptación—, el flujo de reserva
invoca ese listado de todos modos, y la clínica cuenta con un puñado de
profesionales. Una herramienta adicional habría sido un segundo viaje a
la base para releer datos que el modelo ya tenía en contexto. Las obras
sociales se devuelven únicamente por nombre, dado que el identificador
del catálogo es interno y el manual de flujos prohíbe mostrarle
identificadores al paciente: un campo que la herramienta no devuelve es un
campo que el modelo no puede filtrar, la misma garantía estructural que se
aplicó a la especialidad.

El tipo de atención se informa tal como lo modela la fuente de verdad, con
dos valores excluyentes —obra social o particular— y no con la tercera
alternativa combinada que el enunciado de la tarea sugería, que ni el
diagrama entidad-relación ni el esquema implementado respaldan. La
política institucional sobre obras sociales, que sí admite matices —qué
cobertura acepta la clínica en general, o si recibe coseguro—, es
contenido que corresponde a la tabla de preguntas frecuentes, configurable
por inquilino, y el manual de flujos deriva explícitamente ese tipo de
pregunta hacia allí. Los importes de la consulta, que el documento de
requisitos contempla informar reservando únicamente el copago, quedaron
fuera de alcance por decisión de la planificación, que remite al guardrail
monetario introducido previamente; el manual de flujos se lo indica al
modelo de forma explícita, de modo que la instrucción y el guardrail
apuntan en la misma dirección en lugar de contradecirse.

Una auditoría posterior de código contra las fuentes de verdad detectó que
esa decisión había ido más allá de lo que el guardrail monetario en
realidad exige: el ticket original de guardrails describe una única regla
de "no montos", y tanto ella como la instrucción del manual de flujos
bloqueaban cualquier cifra en pesos, incluido el total de la consulta que
el documento de requisitos exige informar. El documento distingue dos
reglas distintas —mostrar el importe total de la consulta (con obra social
provincial, como el valor base más "copago"; particular, como un único
valor) y no revelar nunca el monto del copago en sí— que la implementación
original había fusionado en una sola. La corrección agregó una columna de
importe por profesional (`consultationFee`, en pesos sin centavos, con el
mismo significado dual que ya tenía `careType`: base del cálculo con obra
social o valor particular completo, según el tipo de atención), la expuso
en la misma herramienta que ya entregaba el tipo de atención y las obras
sociales aceptadas, y dividió la regla de guardrail en dos: el
reconocimiento de un monto en pesos dejó de bastar por sí solo para
bloquear una respuesta, y la palabra "copago" —ya no "costo" ni "precio",
que son como se nombra ahora el total permitido— pasó a ser condición
necesaria, salvo cuando el monto aparece exactamente en la forma aditiva
que el documento de requisitos prescribe para el total con obra social
("importe + copago"), reconocida y excluida explícitamente antes de
evaluar la regla. El manual de flujos se reescribió en el mismo sentido:
informa el total según el tipo de atención y remite al copago únicamente
con el texto ya acordado con el guardrail, en lugar de negar cualquier
cifra.

La respuesta a preguntas frecuentes ya existía como herramienta y
devolvía la ausencia de coincidencia como un resultado exitoso —la
clínica simplemente no tiene una fila para esa pregunta— y no como un
fallo. Lo que faltaba era decir qué hacer con esa ausencia. Un modelo que
recibe únicamente "no hubo coincidencia" está a un turno de responder la
pregunta por su cuenta, con lo que sea que crea saber sobre una clínica
que no conoce. El texto que debe enviarse en ese caso se devuelve
entonces dentro del propio resultado de la herramienta, con la
instrucción de enviarlo literalmente: es el mismo tratamiento que recibió
el texto de solicitud de consentimiento, y por la misma razón. Se mantuvo
como constante y no como plantilla configurable, porque es una conducta
del bot y no contenido de la clínica —lo que cada inquilino personaliza
son las filas de la tabla—, y su redacción evita deliberadamente
mencionar a una secretaria, un operador o un número de teléfono, dado que
el guardrail correspondiente bloquea toda derivación a una persona y el
documento de requisitos es explícito en que el bot no deriva a un
operador humano.

La validación de estas tres reglas siguió el esquema de pruebas de
conversación ya descrito, con el puerto de inteligencia artificial
sustituido por un guion y todo lo demás real. El caso de la edad se
verifica en la frontera y por el estado de la base: un paciente cuya
fecha de nacimiento lo deja un día por debajo del umbral recibe el
rechazo y no queda ningún turno creado, mientras que el mismo caso un día
más tarde reserva efectivamente. El de las preguntas frecuentes se
verifica con una fila homónima cargada en otra organización, de modo que
una filtración entre inquilinos se manifestaría como la respuesta
equivocada y no como una ausencia. Esa misma validación reveló, sobre la
herramienta de identificación del paciente, que lo que cruzaba hacia el
modelo era la entidad de la base y no la respuesta presentada: incluía el
identificador de organización —el dato que todos los presentadores del
sistema existen para quitar antes de cruzar un límite— y la fecha de
nacimiento como un instante en tiempo universal, en lugar del día
calendario que la clínica lee. Se aplicó el presentador que ya usan los
endpoints de pacientes, con lo que el modelo recibe además la edad ya
calculada y no necesita hacer aritmética de fechas, que es precisamente
lo que la validación determinística de edad existe para evitar.

La última pieza conversacional del módulo cubre la solicitud de recetas y
el tratamiento de los mensajes que quedan fuera del alcance del sistema.
El documento de requisitos delimita la primera con precisión: ante el
pedido de una receta el chatbot registra la solicitud en una lista que el
profesional consultará desde su aplicación, y es el profesional quien la
elabora por su cuenta, sin que el bot ni la aplicación intervengan en su
confección. El sistema registra, entonces, *que* una receta fue pedida y a
quién, nunca de qué; la entidad correspondiente no tiene dónde guardar
una medicación, el manual de flujos prohíbe explícitamente preguntarla y
la regla de contenido clínico descrita más abajo bloquearía cualquier
respuesta que la mencionara. Es el caso límite que muestra dónde corre la
línea de la restricción de datos clínicos que atraviesa todo el proyecto.

El flujo no requirió herramientas nuevas. Los dos pasos que el análisis
del requisito sugería —comprobar que el paciente tiene al menos un
profesional tratante y, cuando tiene más de uno, preguntarle a cuál va
dirigido el pedido— se resuelven con datos que la conversación ya posee:
la herramienta de identificación por documento devuelve la respuesta
presentada del paciente, que incluye sus vínculos de tratamiento con el
nombre de cada profesional. Agregar una herramienta para releer eso
habría sido un segundo viaje a la base por información ya cargada en el
contexto del modelo, el mismo criterio con el que la consulta de obra
social se resolvió sobre el listado de profesionales existente. Lo que se
agregó fue el procedimiento en el manual de flujos, el texto exacto de la
confirmación —que reúne las dos cosas que el requisito manda decir: que
la solicitud quedó registrada y será atendida en días hábiles, y el
recordatorio de que las recetas se piden en días de semana en horario
laboral— y la reducción del resultado de la herramienta a lo que el
modelo necesita, en lugar de la fila de la base con sus identificadores
internos y sus marcas de tiempo.

Como en el resto del módulo, el paso conversacional aporta que la
conversación termine bien, nunca que la regla se cumpla. El manual indica
detenerse cuando el paciente no tiene ningún profesional asignado, pero
debajo el servicio que registra la solicitud afirma la existencia del
vínculo de tratamiento antes de escribir —lo que la clave foránea
compuesta de la entidad exige de todos modos, al apuntar al vínculo y no
a sus dos extremos—, de modo que un modelo que ignore la instrucción
recibe un fallo descriptivo y nada queda escrito. Esta tarea conectó
además la notificación al profesional que el esquema declaraba desde la
fase de Notificaciones sin ningún emisor: el registro de una solicitud
crea la notificación correspondiente fuera de la transacción y con
tratamiento de mejor esfuerzo, igual que la cancelación y la reasignación
de turnos, porque un fallo al notificar no puede deshacer un registro del
que al paciente ya se le avisó.

El manejo de los mensajes fuera de alcance obligó a separar dos
respuestas que la capa de guardrails había unificado en una sola oración.
Son contestaciones a preguntas distintas: a quien pregunta cuál es su
diagnóstico hay que decirle qué hace este bot, y a quien atraviesa una
urgencia hay que decirle a dónde acudir en ese momento; un texto que dice
ambas cosas dice la mitad equivocada más fuerte en cada caso. Más
relevante que la redacción es dónde se evalúa cada una. La urgencia se
detecta sobre el mensaje entrante y corta el turno antes de llamar al
modelo o a cualquier herramienta, como ya lo hacía. El fuera de alcance,
en cambio, se evalúa sobre la respuesta del bot, y no sobre lo que el
paciente escribió: un paciente puede mencionar un síntoma camino a pedir
un turno —"quiero un turno, hace días que me duele la cabeza"— y una
detección por palabras clave sobre su mensaje rechazaría exactamente la
reserva que el sistema existe para tomar. Lo que dice el bot no tiene esa
ambigüedad, porque no hay conversación en la que corresponda que enuncie
un diagnóstico o una dosis. La regla nueva reemplaza por el texto de
fuera de alcance toda respuesta que enuncie el diagnóstico del paciente,
le atribuya un cuadro, indique una dosis o le pida modificar su
medicación, con expresiones deliberadamente acotadas y no un vocabulario
suelto: palabras como "receta" o "medicación" aparecen legítimamente en
el flujo de solicitud, de modo que lo que dispara la regla es que el bot
enuncie contenido clínico y no que esas palabras ocurran.

El manual de flujos importa esos dos textos del módulo de guardrails en
lugar de reescribirlos. Al modelo se le pide que responda exactamente esas
frases y el guardrail se las impone cuando no lo hace; si cada uno
tuviera su copia, la única evolución posible sería que llegaran a decir
cosas distintas. Importándolos, lo que se le pide al modelo y lo que el
sistema efectivamente envía son la misma cadena, y una prueba de
conversación verifica que ambas aparecen en el prompt de cada turno. La
validación del conjunto siguió el esquema ya descrito, verificando por el
estado de la base los tres casos del flujo —un profesional tratante, dos
profesionales tratantes y ninguno— y, para el manejo fuera de alcance,
tanto el camino en que el modelo responde el texto canónico y éste llega
intacto al paciente como aquel en que produce una respuesta clínica y el
guardrail la reemplaza antes de que salga del sistema.

El módulo se cerró con el adaptador de WhatsApp Cloud API (P5.8, TASK-53),
que conecta por primera vez a `OrquestadorService` con un canal HTTP real:
hasta esta tarea, `procesar` sólo podía invocarse desde una prueba. Se
implementaron las dos direcciones del canal. La saliente reemplaza al
adaptador *stub* de `MessagingPort` que existía desde Fundaciones por
`WhatsAppCloudAdapter`, contra la API Graph de Meta
(`POST /v19.0/{phoneNumberId}/messages`), con las mismas credenciales
globales —no por inquilino— que ya rigen para `OpenAiAdapter`, porque la
firma de `sendMessage` que consumen los cinco llamadores existentes no
lleva ningún identificador de número de origen y la entrega inicial sigue
siendo de una sola clínica. La entrante agrega `WhatsappModule`, con un
controlador de webhook deliberadamente separado de `ChatbotModule` —el
orquestador no necesita saber que el canal es WhatsApp, y una prueba de
conversación no debería arrastrar un servidor HTTP para ejercitarlo—, que
resuelve a qué organización pertenece un número entrante a través de un
modelo nuevo, `WhatsappPhoneNumber`, leído sin acotar por inquilino por la
misma razón que ya documentaba `UsersService.findByEmail`: es la propia
fila la que determina qué contexto de inquilino abrir, así que no puede
exigirse uno que todavía no existe, y es seguro porque el campo que se
busca es único en toda la base y no por organización.

La verificación de la firma de cada mensaje entrante se hace contra los
bytes crudos del cuerpo del pedido y no contra la reserialización de lo
que Nest ya interpretó como JSON, porque Meta firma exactamente los bytes
que envía y una reserialización podría diferir byte a byte sin que el
contenido haya cambiado; la aplicación completa habilitó por eso la
opción `rawBody` de Nest, que conserva el cuerpo crudo junto al ya
interpretado sin afectar ninguna otra ruta. La comparación en sí usa
`timingSafeEqual` en lugar de una comparación de cadenas común, para no
filtrar el resumen verdadero un byte a la vez por el tiempo de respuesta.
Un mensaje válidamente firmado para un número sin fila de mapeo, y una
notificación de estado de entrega —que Meta envía por el mismo webhook,
distinguible porque trae `statuses` en lugar de `messages`— se reconocen y
se descartan sin invocar al orquestador, respondiendo 200 en ambos casos:
ninguno de los dos es un error del cliente que reintentar vaya a resolver.

Conectar un adaptador de mensajería que puede fallar de verdad, donde
antes había uno que nunca fallaba, expuso un defecto latente en uno de los
cinco lugares que ya llamaban a `sendMessage` sin envolver el llamado en
`try/catch`: una prueba de conversación extremo a extremo de reprogramación
pasó a fallar porque el pedido de confirmación que ese flujo envía dejó de
ser un no-operación. La prueba en sí no ejercita el envío, así que se
corrigió simulando el puerto de mensajería en ese caso puntual, con el
mismo mecanismo que ya usaban las pruebas de reprogramación y de
reasignación por lista de espera; quedó registrado, sin corregirse por
quedar fuera del alcance declarado de esta tarea, que ninguno de los cinco
llamadores atrapa hoy una falla real de entrega. Se corrigió, en cambio,
un defecto real y anterior en una migración de datos ya fusionada
(`20260821050000_seed_chatbot_config`, de TASK-48): sembraba el *system
prompt* con `to_jsonb` sobre un literal sin convertir antes a `text`, lo
que PostgreSQL rechaza por no poder resolver el tipo polimórfico, y fallaba
en cualquier base nueva desde que se escribió — no se había detectado antes
porque ninguna sesión anterior había corrido las migraciones contra una
base completamente vacía.

El Módulo 5 se cerró con la suite de pruebas de conversación de punta a
punta que el resto de sus tareas venía dejando pendiente (P5.9, TASK-54):
una conversación entera dirigida por un `POST /webhook` firmado —el mismo
punto de entrada real que atiende `WhatsappWebhookController` desde
TASK-53— y verificada contra el espía de `MessagingPort`, en lugar de
invocar al orquestador directamente o de leer un valor de retorno, para
cada uno de los nueve flujos del ticket: reserva completa, cancelación con
ofrecimiento de reprogramación, confirmación a las 24 horas, FAQ del
inquilino, solicitud de receta, guardrail de copago, urgencia fuera de
alcance, edad mínima y aislamiento entre dos inquilinos que comparten el
mismo número de WhatsApp. El puerto de IA admite dos modos elegidos por una
única variable de entorno —simulado por defecto, con el mismo doble de
prueba que ya usaba `chatbot-flows.e2e-spec.ts`, o real detrás de
`USE_REAL_AI=true`, dejando conectado el `OpenAiAdapter` de
`IntegrationsModule`— sin que el código de las pruebas cambie entre un modo
y otro; sólo quedan condicionadas al modo las aserciones que dependen de la
redacción exacta o de la secuencia exacta de herramientas de un modelo
real, no las que son invariantes del dominio (que nunca se reserva un
turno para un menor con un profesional restringido, o que el corte por
urgencia nunca llega a invocar al puerto de IA), que corren igual en los
dos modos. Un grupo de pruebas aparte reemplaza, un nivel por debajo de los
puertos, tanto el cliente del SDK de `openai` como la función `fetch` de
`WhatsAppCloudAdapter` por dobles que lanzan una excepción si se invocan,
de modo que "el modo simulado no llama a ninguna API externa" queda
comprobado contra el límite real de red.

El modo real reveló más adelante una limitación de la propia suite
(TASK-230): las pruebas conservaban el límite de cinco segundos que Jest
aplica por defecto, insuficiente para conversaciones que encadenan varias
llamadas al modelo. En las mediciones, entre tres y seis pruebas se cortaban
en cada corrida, y la respuesta tardía de una prueba interrumpida llegó a
alterar el resultado de la siguiente. Se elevó el límite a 60 segundos sólo
en ese modo, tras lo cual no volvieron a registrarse cortes; el modo
simulado, que es el que corre en integración continua, no se modificó.

Intentar validar el criterio de aceptación de que la suite corra en
integración continua sin credenciales expuso un defecto anterior a esta
tarea: `openAiClientProvider` y `WhatsAppCloudAdapter` leen sus variables
de entorno con `ConfigService.getOrThrow` al construirse, y todo proveedor
del grafo de módulos de Nest se construye al arrancar la aplicación aunque
su token esté reemplazado por un doble en una prueba puntual —el reemplazo
evita que se llame, no que se construya—, mientras que el flujo de trabajo
de integración continua nunca había declarado esas cinco variables. Sin la
corrección, ninguna suite de integración del repositorio, no sólo la de
esta tarea, habría podido arrancar la aplicación ahí. Por último, tres
piezas que antes vivían duplicadas o a punto de duplicarse —el doble del
puerto de IA, la firma y el armado del cuerpo del webhook de WhatsApp, y
los constructores de profesional/paciente/turno de prueba— se extrajeron a
un directorio de soporte compartido entre los archivos de prueba del
módulo, sin cambiar el comportamiento de ninguno.

Con el Módulo 5 cerrado, quedaba pendiente una pieza administrativa que
ninguna de sus tareas anteriores había cubierto: el propio comentario
dejado en `faq.module.ts` por P5.2 (TASK-47) anotaba explícitamente que no
había controlador porque nada en el alcance de esa tarea pedía un ABM
administrativo sobre `Faq`, la tabla que desde entonces alimentaba
`FaqService.findBestMatch` (P5.6, TASK-51). Esa deuda se saldó agregando
`GET/POST/PATCH/DELETE /admin/faqs` (P5.b, TASK-77), sin ningún cambio de
esquema: el modelo y su acotamiento por `organizationId` ya existían. El
patrón se tomó del ABM administrativo de feriados (P3.b, TASK-78) en lugar
de diseñarse de nuevo —ambos son un ABM simple acotado por inquilino, sin
relación jerárquica con `Professional` o `Patient`, protegido por rol
ADMIN a nivel de clase—, incluida la misma convención de "no encontrado en
vez de prohibido" para el aislamiento entre inquilinos: un `id` de otro
inquilino resuelve exactamente igual que uno inexistente, porque un 403
confirmaría que la fila existe. La diferencia con feriados es la clave: una
`Faq` tiene `id` propio en lugar de una clave natural compuesta con la
fecha, así que el parámetro de ruta se valida con `ParseUUIDPipe` en vez del
`ParseCalendarDatePipe` a medida de feriados.

El contrato JSON de esta tarea usa `question`/`answer`, no
`pregunta`/`respuesta` como sugiere literalmente la redacción del ticket:
el modelo `Faq`, ya implementado desde TASK-47, había elegido esos nombres
en inglés siguiendo la convención del repositorio de mantener el contrato
JSON en inglés y el glosario en español sólo en los comentarios, y la
descripción del ticket describe la entidad en los términos del diagrama
entidad-relación de la SRS, no prescribe el contrato HTTP. Sostener
`question`/`answer` evita que el mismo dato tenga dos nombres distintos
según lo lea el chatbot o este ABM. El `DELETE`, a diferencia del de
feriados, responde `204 No Content` sin cuerpo: borrar una `Faq` no tiene
ningún efecto colateral que valga la pena reportar —el propio ticket pide
explícitamente que el borrado no toque el historial de conversaciones, y
en efecto ninguna fila del chatbot referencia el identificador de la
FAQ—, así que se siguió la convención más simple ya usada por
`LicensesController.remove` en vez de inventar una respuesta para un
efecto que no existe. El `PATCH` admite la pregunta y la respuesta por
separado, ninguna anulable a `null`, porque ambas columnas son `NOT NULL`
y una FAQ sin una de las dos no es un estado parcial válido. Las tres
escrituras —alta, edición y borrado— quedaron auditadas dentro de la misma
transacción interactiva que las ejecuta, con el mismo criterio que ya usa
el ABM de feriados.

Una auditoría multi-agente contra el anteproyecto y el SRS, corrida ya
cerrado el Módulo 5, encontró dos defectos críticos en el propio webhook de
WhatsApp (P5.8, TASK-53) que ninguna de sus pruebas había cubierto
(TASK-183): la extracción del mensaje entrante nunca capturaba el
identificador que Meta asigna a cada mensaje (el "wamid"), así que no había
ningún campo sobre el cual deduplicar una entrega repetida; y el cuerpo del
método no envolvía en `try/catch` ni la invocación al orquestador ni el
envío de la respuesta, de modo que cualquier falla —OpenAI agotando sus
propios reintentos, el tope de iteraciones de herramientas, un error de
entrega— se propagaba sin capturar, Nest respondía 500 y el paciente nunca
recibía ninguna contestación. El propio comentario dejado en
`chatbot.errors.ts` por P5.3/P5.4 anticipaba explícitamente un "futuro
llamador" que atraparía esos errores una vez existiera un controlador HTTP
real; ese llamador no se construyó hasta esta corrección. La consecuencia
concreta que motivó la prioridad máxima del hallazgo: WhatsApp reintenta un
webhook que no respondió 200, así que el reintento volvía a ejecutar el
turno completo —una solicitud de receta reintentada creaba una segunda fila
pendiente, porque nada a nivel de base de datos lo impedía—.

La corrección agregó el wamid a `IncomingTextMessage`, exigido con la misma
disciplina que el resto de los campos requeridos, y un almacén nuevo,
`ProcessedWhatsappMessageStore`, que el controlador consulta antes de
resolver la organización o invocar al orquestador: la primera vez que un
wamid se reclama el turno sigue su curso normal; una repetición dentro de
una ventana corta de minutos se descarta sin volver a ejecutar nada. El
almacén comparte la forma en memoria y de expiración perezosa de
`ConversationSessionStore`, pero no su mecanismo de limpieza: un
`sessionId` se relee cada vez que la misma conversación continúa, así que
la expiración por clave lo mantiene acotado solo; un wamid se reclama una
única vez en el caso normal y nunca se vuelve a leer, así que en su lugar
cada reclamo barre las entradas más viejas que el TTL —barrido que se
mantiene barato precisamente porque, una vez que el propio webhook responde
200 casi siempre, la ventana ya no tiene que cubrir una caída prolongada,
sólo la garantía de entrega "al menos una vez" que WhatsApp sostiene de
forma independiente al reintento por error—. El tramo que invoca al
orquestador y envía la respuesta quedó envuelto en `try/catch`: un error se
registra por log y el método responde 200 igual, ya que un 500 sólo
garantiza un reintento duplicado del mismo fallo, y además se intenta —en
un segundo `try/catch` que nunca propaga— enviar al paciente un mensaje de
respaldo genérico, con el mismo patrón de texto enlatado que ya usan los
guardrails, en lugar de dejarlo sin ninguna respuesta. No se agregó una
restricción de unicidad a nivel de base de datos sobre las solicitudes de
receta como segunda capa de defensa: el hallazgo la nombra como consecuencia
observada, no como corrección sugerida, y habría bloqueado el caso legítimo
de una segunda solicitud genuina en un turno distinto — la corrección real
está en el webhook, que es donde se originaba la repetición.

La misma auditoría del 28 de agosto de 2026 dejó un segundo hallazgo, de
prioridad media, sobre el propio orquestador (P5.3, TASK-48) y no ya sobre
el controlador HTTP que lo invoca: aunque `OrquestadorService.runTools` ya
ejecuta secuencialmente las herramientas *dentro* de un mismo turno, nada
serializaba dos llamadas concurrentes a `procesar()` para el mismo
`sessionId` — un webhook reentregado bajo un wamid distinto al que TASK-183
ya deduplica, o un paciente tocando enviar dos veces bastan para
dispararlo. Ambas ejecuciones leían el mismo historial previo desde
`ConversationSessionStore.history()` antes de que ninguna de las dos
hubiera guardado el suyo, podían ejecutar herramientas con estado de forma
independiente sobre ese mismo turno —por ejemplo, las dos intentando
`book_appointment` o `request_prescription`— y competían en `save()`: la
última escritura ganaba y el turno completo de la otra desaparecía en
silencio del historial de contexto, agravando directamente el propio
hallazgo de idempotencia de TASK-183, que sólo cubre la reentrega del mismo
wamid, no dos mensajes distintos y concurrentes de la misma sesión.

La corrección agregó `SessionTurnQueue`, una cola en memoria de un solo
proceso, indexada por `sessionId`, que `procesar` usa para envolver el
turno completo —apertura del contexto de inquilino, apertura del contexto
conversacional y `runTurn`— antes de que corra, en lugar de serializar sólo
alrededor de `runTurn`: dejar la apertura de contexto fuera de la cola no
habría cerrado la ventana real, ya que ambos turnos habrían seguido
compitiendo por el mismo historial en cuanto `runTurn` arrancara. Cada
llamada encadena su propio turno detrás del último encolado para ese
`sessionId` con `.then(turn, turn)`, no con `.finally`: `.finally` sólo
observa el resultado sin poder decidir qué corre después, mientras que
encadenar `turn` como manejador tanto de éxito como de rechazo es lo que
permite que un turno fallido no deje atascado, indefinidamente, a lo que
está encolado detrás suyo en la misma sesión. A diferencia de
`ConversationSessionStore` y `ProcessedWhatsappMessageStore`, esta cola no
necesita ningún TTL: ninguna clave debe sobrevivir más allá del turno que
la usó, así que la entrada del mapa se libera sola apenas nada queda
encolado detrás. No se introdujo ninguna dependencia externa (por ejemplo,
un mutex de terceros) para resolver la serialización, siguiendo el mismo
criterio de infraestructura mínima que ya documenta `ProcessedWhatsappMessageStore`.

La misma auditoría del 28 de agosto de 2026 dejó un tercer hallazgo, también
de prioridad media, sobre `GuardrailService` (P5.4, TASK-49) en su rol de
detección de urgencia (TASK-193). `checkIncomingMessage` compara el mensaje
entrante, sin diacríticos, contra una lista fija de aproximadamente
dieciocho frases por coincidencia de subcadena, antes de invocar al modelo;
un mensaje de crisis parafraseado que no contuviera literalmente una de esas
frases —el hallazgo cita "no aguanto más", "quiero desaparecer", "ya no
quiero seguir"— salteaba por completo ese camino rápido. El prompt de
sistema sí le pide al modelo responder con el texto de urgencia por su
propio criterio ante angustia, pero no existía ninguna verificación del lado
de la respuesta que confirmara que ese criterio efectivamente se hubiera
aplicado, en el caso que el SRS — Módulo Turnos marca como el más
importante ("mensajes preocupantes").

La corrección combinó dos mecanismos. El primero amplió la lista de
`URGENCY_KEYWORDS` con las paráfrasis coloquiales nombradas por el hallazgo
y variantes cercanas, siguiendo el mismo mecanismo de coincidencia literal
de subcadena que ya tenía la regla. El segundo, estructuralmente más
significativo, agregó una regla nueva —la 4b— dentro de `checkResponse`:
respaldada por `DISTRESS_LANGUAGE_PATTERNS`, un conjunto de expresiones
regulares con conectores flexibles en lugar de frases literales (por
ejemplo, una sola entrada captura "no aguanto más", "no doy más" y "no
puedo más" a la vez), esta regla revisa el mensaje *entrante* del turno
actual y, si coincide con lenguaje de angustia y la respuesta final del
modelo no es ya el mensaje de urgencia, la reemplaza y lo reporta bajo el
nuevo discriminante `no_missed_urgency`. Se decidió que corriera del lado de
la respuesta, no como una segunda regla 4a, con el mismo razonamiento
estructural que ya sostiene a `CLINICAL_ADVICE_PATTERNS` para la regla 1b:
lo que vuelve sospechosa a la situación no es el mensaje del paciente en
sí —ambiguo por definición, ya que es una paráfrasis— sino que el modelo
haya tenido la oportunidad de reconocerlo vía el prompt de sistema y no lo
haya hecho; verificar sólo el mensaje entrante habría convertido cualquier
ampliación de patrones en un segundo camino rápido más agresivo, con el
mismo riesgo de falsos positivos que ya había mantenido fuera de
`URGENCY_KEYWORDS` a frases más ambiguas. La regla 4b corre primero dentro
de `checkResponse`, antes que las cinco reglas preexistentes, de modo que
una crisis no reconocida prevalece incluso si la misma respuesta también
dispara otra regla.

La misma auditoría del 28 de agosto de 2026 dejó todavía un cuarto
hallazgo, de prioridad baja, esta vez sobre el propio flujo "consultas
generales" del manual de procedimiento (P5.6, TASK-51). El SRS nombra
"profesionales disponibles" como uno de los cuatro temas que debe cubrir
esa consulta, junto a dirección, horarios y obras sociales de la clínica,
pero el flujo tal como había quedado escrito sólo llamaba a `answer_faq`
para cualquier pregunta del grupo. La herramienta `list_professionals`
(P5.5) ya devuelve un listado en vivo y siempre actualizado de los
profesionales de la organización, y el propio flujo de reserva la usa como
su primer paso; fuera de una reserva, sin embargo, una pregunta como "¿qué
profesionales atienden?" dependía enteramente de que la clínica hubiera
escrito y mantuviera sincronizada una fila de FAQ para esa pregunta
puntual, cayendo en el texto de "no tengo esa información" aunque el
sistema tuviera la respuesta real a una sola llamada de herramienta de
distancia.

La corrección (TASK-204) fue puramente de instrucción, sin herramienta ni
columna nueva: se agregó un primer paso al flujo que ruteá la pregunta
sobre quiénes atienden —no la de obra social o importe de un profesional
puntual, que ya tenían su propio flujo anterior— a `list_professionals`
antes de considerar la FAQ, con la instrucción explícita de no usar
`answer_faq` para ese subtema. El ruteo va primero y no como comprobación
posterior a un `matched: false`: dejar que el modelo llamara primero a la
FAQ habría seguido dependiendo de que la clínica no tuviera cargada una
fila desactualizada que igual matcheara, que es exactamente el caso que
describe el hallazgo, no sólo el de una fila ausente. Se descartó una
herramienta nueva dedicada a esta pregunta por el mismo motivo que TASK-163
no creó una para importes: `list_professionals` ya carga el dato que hace
falta.

Un último hallazgo de esta fase no provino de una auditoría documental sino
del uso real del bot, y expone una costura entre dos módulos antes que un
defecto dentro de uno. La primera sesión de un paciente nuevo se reserva,
desde el motor de turnos (4.4), como dos turnos contiguos: el doble turno
que crea la regla de franja extra, con cada mitad del largo de una consulta
habitual. Esa partición es un hecho de la agenda del profesional —son dos
bloques realmente ocupados de su grilla, y así los necesita ver su
aplicación— pero estaba llegando sin filtro a la conversación: el bot le
confirmaba al paciente un turno de treinta minutos para una sesión que
ocupa una hora y, al preguntarle después qué turnos tenía agendados, le
respondía que tenía dos, uno a las nueve y otro a las nueve y media. Para
el paciente, en cambio, hay un solo compromiso: eligió un horario y le debe
a la clínica una sesión más larga.

La corrección (TASK-214) colapsa el par en el borde de salida hacia la capa
conversacional, y únicamente ahí. Se descartó la alternativa de fondo
—guardar la primera sesión como una sola fila de duración doble, con lo que
nada habría que colapsar— porque revierte una decisión ya tomada y
documentada en 4.4 y, sobre todo, porque le quitaría al profesional la
vista fiel de su propia ocupación. El colapso se implementó como una regla
pura, del mismo tipo que las otras reglas sin estado del módulo de turnos,
que agrupa los turnos de un paciente en las sesiones que ese paciente
vivió. Reconoce las dos mitades por lo que dicen las filas mismas —igual
profesional, igual día calendario, ambas marcadas como primera sesión— sin
ningún campo de esquema que las vincule, porque no existe: la cota de un
paciente nuevo por jornada y por profesional, ya vigente en la reserva,
vuelve inequívoca esa combinación, de modo que no hizo falta una migración
para expresar algo que las propias filas ya determinan. La duración que la
regla informa es el lapso desde el comienzo de la primera mitad hasta el
final de la última, y no la suma de ambas: con una cadencia de turnos
configurada los dos números difieren, y lo que el paciente tiene que
reservar en su día es el lapso. Con esa regla, la consulta de turnos del
paciente devuelve una entrada por sesión, la reserva responde un único
turno con la duración completa en lugar del arreglo de dos filas que sigue
devolviendo la ruta HTTP equivalente, y el pre-chequeo de elegibilidad pasa
a informar cuántos minutos durará esa primera sesión, para que el bot pueda
decir la hora antes de que se reserve nada: la pregunta por la duración
aparece mientras el paciente todavía está eligiendo. El manual de flujos
fija la misma regla del lado de la instrucción —un horario de inicio, una
duración, nunca dos turnos, y siempre el número que informó la
herramienta—, con la misma división de trabajo que el resto de esta fase
mantiene: el prompt es el control primario y las herramientas son las que
no dependen de que el modelo obedezca, ya que el par le llega colapsado y
no tiene de dónde sacar el segundo horario aunque la instrucción se ignore.
Se descartó corregir sólo el manual de flujos justamente por eso: el ticket
nace de que el modelo ya había dicho lo que no debía, con los dos horarios
a la vista en el resultado de la herramienta.

El último hallazgo de esta fase volvió sobre el transporte mismo de los
mensajes y expuso una capacidad construida y nunca conectada. Un turno
reservado para las nueve de la mañana no recibió el pedido de confirmación
que debe salir veinticuatro horas antes; como el paciente no recibió nada,
tampoco respondió, y en consecuencia el código de acceso que se genera al
confirmar (4.7) no se generó ni se envió. Los dos síntomas, observados por
separado, resultaron efectos de una única causa, y no la que sugerían las
dos primeras hipótesis —los procesos programados de la fase 4 y la
condición de paciente nuevo—, ambas descartadas durante el diagnóstico. La
Cloud API de WhatsApp entrega un mensaje de texto libre únicamente dentro de
la ventana de atención al cliente de veinticuatro horas, contadas desde el
último mensaje *entrante* del paciente; fuera de ella rechaza el envío y la
única manera de reabrir la conversación es una plantilla de utilidad
previamente aprobada, según el modelo de mensajería de la plataforma
introducido en 2.3 y esquematizado en la Figura 4 `[CITA: ventana de
atención al cliente de 24 horas y requisito de plantilla para mensajes
iniciados por la empresa en WhatsApp Business Platform]`. Todo mensaje que
el sistema inicia por su cuenta nace fuera de esa ventana por definición: el
pedido de confirmación sale veinticuatro horas antes del turno, cuando el
paciente reservó días atrás. Enviarlos como texto libre equivalía a
garantizar que no llegaran. La evidencia decisiva estaba en el propio
código: la operación de envío por plantilla del puerto de mensajería, y la
constante que fija el idioma con que esas plantillas se registran, existían
desde la integración inicial de la Cloud API —el comentario de esa constante
nombra incluso la plantilla de confirmación de turno como ejemplo— pero no
tenían un solo llamador, y los seis flujos que las necesitaban usaban todos
la operación de texto libre. La falla era además silenciosa por una decisión
previa acertada: el rechazo de la plataforma se registraba como advertencia
y revertía la marca de idempotencia, lo que evitaba la consecuencia
destructiva —la cancelación automática del turno por falta de respuesta a un
mensaje que nunca se entregó— pero no lograba que el mensaje llegara.

La corrección (TASK-219) introduce un único punto de salida para todo
mensaje iniciado por el sistema, que intenta primero la plantilla aprobada y
recurre al texto libre sólo si esa vía falla. El orden no es
intercambiable: la plantilla es el único transporte que entrega fuera de la
ventana, de modo que debe ir primero, mientras que el texto libre sigue
siendo el que funciona dentro de ella —el PIN que sale inmediatamente
después de que el paciente respondió, por ejemplo— y el único disponible en
un entorno donde las plantillas aún no completaron su aprobación. Se
descartó enviar únicamente por plantilla, que es la opción más fiel al
modelo de la plataforma, precisamente porque habría dejado sin funcionar
todo lo que hasta entonces funcionaba hasta que cada plantilla fuera
aprobada. Un fallo de la plantilla se registra como advertencia y no se
propaga, ya que un nombre mal configurado o una plantilla no aprobada son
problemas operativos y no razones para omitir el otro transporte; si ambos
fallan, el error del segundo se propaga tal como antes, de manera que cada
flujo conserva la decisión que ya tomaba al respecto. Centralizar esa
secuencia en un servicio, en lugar de repetirla en los seis flujos
distribuidos en cuatro módulos, responde al mismo criterio con que el envío
del PIN ya era un único lugar compartido entre la confirmación y la
reprogramación: flujos que replican una secuencia quedan libres de
divergir. Como consecuencia, el método que notifica al paciente dejó de
recibir un texto ya renderizado y pasa a recibir la clave de plantilla y sus
parámetros, porque renderizar antes de la llamada era exactamente lo que
dejaba la decisión de transporte sin un lugar donde vivir.

Dos aspectos del diseño merecen mención por lo que resuelven. El primero es
que el nombre con que cada plantilla queda registrada no está fijo en el
código sino que se resuelve en tres niveles —la configuración del inquilino,
una variable de entorno por mensaje y, finalmente, el nombre por defecto del
catálogo—, con la misma precedencia que ya regía en el motor de plantillas
de mensajes de 4.5 más un escalón intermedio nuevo. La razón del escalón es
que ese nombre no lo elige el sistema sino quien da de alta la plantilla en
la plataforma: en una instalación de un solo inquilino, configurarlo por
entorno es bastante menos ceremonia que escribir una fila de configuración
por cada mensaje. El segundo es el orden posicional de los parámetros. Las
plantillas de la plataforma toman parámetros posicionales, no los
placeholders con nombre que usa el motor de plantillas de mensajes, y la
traducción entre ambos mundos es ese orden, que se declara de forma
explícita en el catálogo en lugar de derivarse del texto por defecto aunque
hoy ambos coincidan: un inquilino puede personalizar el texto libre y
reordenar sus placeholders sin tocar la plantilla aprobada, que es un objeto
aparte, fijo y alojado en la plataforma. Que hoy coincidan no es casualidad
sino el contrato que debe respetar quien registra la plantilla, y por eso se
agregó una prueba que fija esa coincidencia: un orden desalineado no
produce ningún error, sino un mensaje con los valores cruzados, de manera
que esa prueba es el único mecanismo capaz de detectar la divergencia. Por
el mismo motivo, el objeto de parámetros se reconstruye en el orden
declarado antes de entregarlo al adaptador, en vez de confiar en el orden en
que cada flujo armó el suyo.

Queda fuera del alcance de la corrección, y registrado como pendiente, el
consultar si la ventana está abierta antes de elegir el transporte: hoy se
envía una plantilla incluso cuando un mensaje de texto libre habría
alcanzado, lo cual es correcto en cuanto a la entrega pero no en cuanto al
costo, dado que una plantilla de utilidad se tarifa. Optimizarlo exige
persistir la marca temporal del último mensaje entrante por paciente, dato
que el sistema no registra. La aprobación de las plantillas en la plataforma
es, además, un prerrequisito operativo para que la corrección surta efecto,
y por eso se incorporó como ítem del checklist de marcha blanca (4.9) con
una prueba de aceptación que reproduce el caso que originó el hallazgo: con
un turno a más de veinticuatro horas y sin mensajes entrantes del paciente
en ese lapso, el pedido de confirmación debe llegar igual.

Ese registro arrojó un resultado parcial que conviene dejar asentado, porque
expone un límite impuesto por la política de la plataforma antes que por el
diseño. Seis de las ocho plantillas fueron aprobadas sin observaciones; las
dos que transportan el PIN del código de acceso fueron rechazadas, con el
argumento de que corresponden a la categoría de autenticación —la destinada
a códigos que verifican una transacción o un inicio de sesión— y no a la de
servicio. La discrepancia es conceptual y no de redacción: el número que
esos mensajes transportan no verifica identidad alguna, sino que es la clave
de un teclado físico que abre la puerta del consultorio durante el horario
de un turno ya agendado. Se ensayaron dos redacciones sucesivas para
hacerlo explícito, una encabezando por el ingreso físico y otra encabezando
por el turno ya confirmado, con el número relegado a dato secundario de
logística, y ambas fueron rechazadas igual, lo que sugiere que la
clasificación se apoya en la presencia de un número de seis dígitos antes
que en el texto que lo rodea. Adoptar la categoría de autenticación habría
tenido su propio costo —esas plantillas exigen un componente de botón de
copiado que el adaptador no envía, imponen un cuerpo de texto acotado que
llamaría "código de verificación" a la clave de una puerta, y se tarifan de
otro modo—, de manera que se optó por no hacerlo.

La decisión resulta sostenible porque ninguno de los dos mensajes queda sin
camino, y la razón ilumina una propiedad del diseño que no era evidente al
plantearlo. El PIN del turno se envía inmediatamente después de que el
paciente responde por WhatsApp, de modo que la ventana de veinticuatro horas
está abierta justamente en ese instante y el respaldo de texto libre entrega
sin dificultad; solo quedan descubiertos dos casos menos frecuentes, el
turno que confirma un profesional desde su aplicación y la reemisión del
código al reprogramar. El PIN ad-hoc, por su parte, siempre retorna en la
respuesta HTTP a quien lo solicitó, de modo que el personal que lo generó lo
tiene a la vista y puede transmitírselo al paciente: su envío por WhatsApp
era una comodidad y no el canal garantizado, tal como ya lo documentaba esa
función desde su implementación. Dicho de otro modo, el respaldo de texto
libre que se había incorporado para no romper lo que ya funcionaba mientras
las plantillas se aprobaban terminó cubriendo también un caso que la
aprobación nunca va a alcanzar.

Un hallazgo posterior, también sobre el uso real y también en la costura
entre esta fase y el motor de turnos, se refiere a lo que el bot ofrece
antes de reservar. La primera sesión de un paciente nuevo no se coloca en
cualquier hueco libre de la agenda: la regla de franja extra de 4.4 la ubica
donde el profesional la haya configurado —el primer turno del día, el
último, o un par contiguo dentro de la franja habitual— y la reserva valida
el horario elegido contra exactamente esa grilla. El cálculo de esa agenda
especial existía desde esa fase y la ruta HTTP de disponibilidad ya la
exponía bajo un parámetro propio, pero la herramienta de disponibilidad del
catálogo conversacional consultaba siempre la agenda habitual del
profesional, sin conocer al paciente por el que se preguntaba. El resultado
era que el paciente nuevo era llevado a elegir un horario que se le mostraba
libre —y que de hecho lo estaba para cualquier otro paciente— y que la
reserva rechazaba recién después de haber elegido. En las dos modalidades
que ubican la franja extra en el borde de la jornada el desencuentro es
total: ese bloque está fuera de la ventana de atención habitual, de modo que
la lista ofrecida y la lista de lo reservable no tenían un solo horario en
común.

La corrección (TASK-213) hace que la disponibilidad que la conversación
ofrece se calcule para el par paciente/profesional y no para el profesional
solo. La decisión de qué agenda corresponde quedó en el motor de turnos, por
dos razones que conviene separar: la pregunta es sobre el vínculo
paciente/profesional —el que registra si la primera sesión ya ocurrió— y el
servicio de disponibilidad no conoce pacientes, sino que computa grillas de
profesionales; y ubicarla en la herramienta habría contradicho la regla con
que se construyó este catálogo, que ninguna regla de agenda ni de reserva
viva en él. El predicado que decide es el mismo que usa la reserva, lo cual
es lo que impide que las dos listas vuelvan a separarse, y es
deliberadamente el indicador de primera sesión del vínculo y no el tipo de
paciente: los dos se mueven juntos al asistir, pero la regla de inactividad
de 4.3 devuelve el tipo a "nuevo" tras un año sin concurrir mientras el
indicador permanece en falso, y un paciente que vuelve después de años no es
alguien a quien la franja extra deba aplicarse. Dos consecuencias del diseño
previo evitaron agregar código: el profesional que todavía no configuró su
modalidad no necesita un caso especial, porque el propio cálculo de la
franja extra ya responde ahí con la agenda habitual menos los días que ya
tienen un paciente nuevo —exactamente lo que la reserva permite—, y tanto el
profesional que no acepta pacientes nuevos como la cota de un paciente nuevo
por jornada ya forman parte de ese cálculo, de modo que ahora, incluso si el
modelo omitiera el pre-chequeo de elegibilidad de P5.6, recibiría una lista
vacía en lugar de una lista de turnos inalcanzables.

Se descartó corregir únicamente el manual de flujos, por la razón que esta
fase viene sosteniendo en cada regla que importa: el prompt es el control
primario pero no puede ser el único, y en este caso la instrucción sería
además incumplible, ya que el modelo no tiene de dónde deducir cuál es la
franja extra de cada profesional. Se descartó también agregar a la
herramienta un parámetro booleano de "paciente nuevo", como el que tiene la
ruta HTTP equivalente, porque obliga al modelo a sostener un dato que el
sistema ya sabe y porque un valor equivocado en cualquiera de los dos
sentidos reproduce el defecto; la ruta HTTP lo expone así porque su llamador
es la aplicación del profesional, que efectivamente elige qué vista quiere
ver, mientras que la conversación no elige sino que pregunta por un paciente
concreto. Por el mismo criterio, el id del paciente quedó como parámetro
obligatorio de la herramienta: una llamada sin él no puede responderse, y su
valor por omisión razonable —la agenda habitual— es justamente la respuesta
equivocada para el paciente nuevo.

La corrección arrastró un detalle que ilustra cuán específico es el borde
entre ambas agendas. La exclusión del horario recién cancelado, que la
agenda habitual aceptaba desde TUR-14 para no volver a ofrecer el turno que
el paciente acaba de liberar, no llegaba al cálculo de la franja extra; con
este cambio puede llegar, porque un paciente cuyo turno cancelado era su
primera sesión sigue siendo paciente nuevo y es a esta agenda a la que se lo
devuelve al continuar hacia la reprogramación. La exclusión se aplica sobre
los horarios de comienzo que cada modalidad ofrece y no sobre los bloques
libres con que esos comienzos se construyen: si el paciente canceló el turno
de las nueve y media, ese comienzo debe desaparecer, pero el par que empieza
a las nueve —y que ocupa las nueve y las nueve y media— es otro turno a otra
hora, y ese bloque está realmente libre. Lo que la regla prohíbe es volver a
ofrecer el turno cancelado, no todo turno que lo contenga.

Una corrección posterior de la misma familia (TASK-215) llevó ese principio
un paso antes, a la elección del profesional. La herramienta que lista a los
profesionales devolvía siempre la nómina completa, de modo que a un paciente
nuevo se le ofrecían también los profesionales que no toman pacientes nuevos,
y recién el pre-chequeo de elegibilidad de P5.6 lo rechazaba después de que
ya había elegido. La regla se cumplía, pero tarde: se le ofrecía al paciente
una opción que no tenía. La herramienta recibe ahora, de manera opcional, el
id del paciente, y cuando lo recibe deja afuera a los profesionales que no
aceptan pacientes nuevos y con los que la reserva sería su primera sesión.
El parámetro es opcional, a diferencia del de la disponibilidad, porque la
misma herramienta responde preguntas que no son sobre un paciente —quiénes
atienden, qué obra social acepta cada uno— y ahí la respuesta correcta sigue
siendo la nómina completa. El predicado de "paciente nuevo" es otra vez el
indicador de primera sesión del vínculo, el mismo que usa la reserva, y el
filtro aplica solo la compuerta de aceptación de pacientes nuevos y no la de
edad mínima: cuando la ficha no tiene fecha de nacimiento, ese pre-chequeo no
rechaza sino que la pide, y ocultar al profesional habría suprimido ese
diálogo.

La misma herramienta se amplió después en la dirección opuesta (TASK-258): no
para quitar opciones, sino para anticipar la que el paciente probablemente
quiere. Un paciente recurrente de un profesional recibía igualmente la lista
completa y debía elegir de nuevo. Cuando recibe el id del paciente, la
herramienta marca ahora como habituales a los profesionales de los que ese
paciente es recurrente y los devuelve primero; el flujo de reserva le ofrece
entonces directamente turnos con ese profesional y solo le muestra el resto si
pide atenderse con otro. El criterio es el tipo del vínculo y no el indicador
de primera sesión que usa TASK-215, porque el tipo ya incorpora la regla de
inactividad: quien dejó de concurrir durante más tiempo que el umbral vuelve a
ser paciente nuevo de ese profesional, y presentárselo como "su profesional"
contradiría lo que muestra su ficha. El comportamiento es una regla más de la
organización, editable desde la pantalla de configuración del panel junto a
las de TASK-244 y activada por defecto. Lo que cambia según esa regla es el
dato que devuelve la herramienta y no el texto del prompt: con la regla
desactivada nadie queda marcado y el paso del flujo se lee como antes, de modo
que el modelo no puede ofrecer como habitual a un profesional que el sistema
no marcó.

Otro hallazgo de uso real (TASK-217) mostró que el bot ofrecía turnos que ya
habían pasado, del mismo día o de días anteriores, aunque el cálculo de
disponibilidad los excluía desde TUR-9 y la reserva rechazaba un instante
pasado. El defecto no estaba en lo que las herramientas devolvían sino en lo
que el modelo sabía del momento presente y en cómo leía los horarios. El
prompt le informaba solo la fecha, sin la hora, y esa fecha era la del día
UTC, que entre las veintiuna y la medianoche de la clínica ya es la del día
siguiente. Además, los horarios viajan con el sufijo `Z` porque el sistema
escribe la hora de pared de la clínica en campos UTC, y nada le indicaba al
modelo que no debía convertirlos: leído como UTC, un turno de las catorce
pasa a ser uno de las once, que bien puede haber pasado ya. La corrección es
esta vez del prompt y no de una herramienta, porque la herramienta ya
cumplía y la información faltante solo podía llegarle al modelo por esa vía.
El encabezado del manual de flujos informa ahora el día de la semana, la
fecha y la hora de la clínica, tomados de un único instante del reloj de la
clínica para que no queden a uno y otro lado de la medianoche; una regla
explícita indica que las fechas que devuelven las herramientas ya están en
hora local aunque terminen en `Z`; y los flujos de reserva y reprogramación
piden volver a consultar la disponibilidad cada vez que se muestran
horarios, en lugar de reutilizar una lista de un mensaje anterior que pudo
quedar vieja. Se descartó cambiar la forma de los horarios en la respuesta
de las herramientas, porque esa codificación es la de todo el sistema y la
misma que la reserva recibe de vuelta, y la aclaración en el prompt cubre a
la vez a todas las herramientas que devuelven fechas.

Un hallazgo posterior (TASK-223) mostró que cada conversación nueva volvía a
pedirle al paciente el DNI y, si era nuevo, el consentimiento, aunque ambos
ya estuvieran registrados: el alta desde el chatbot guarda como celular el
número de WhatsApp desde el que se escribe, y el consentimiento es una fila
propia que se persiste una sola vez. El defecto estaba en la memoria de la
conversación, que era únicamente el historial de la sesión, mantenido en
memoria y descartado tras el tiempo de inactividad o al reiniciarse el
proceso; vencido ese historial, el manual de flujos indicaba siempre pedir
el DNI como primer paso. La corrección hace que el orquestador consulte, al
comienzo de cada turno, qué pacientes activos del inquilino tienen como
celular el número que escribe, y agregue al final del prompt de sistema una
sección que se lo informa al modelo: con un único paciente, su nombre y su
DNI —para que llame a la herramienta de identificación sin pedirlo— y si ya
aceptó el consentimiento; con varios, como una familia que comparte el
teléfono, la lista para que el modelo pregunte para cuál de ellos es la
consulta. Se optó por leer hechos ya registrados en la base en lugar de
prolongar o persistir el historial, que igualmente terminaría venciendo y
arrastraría contexto ajeno a la consulta en curso, y por conservar la
herramienta de identificación como único camino, de modo que las reglas
que ella aplica —datos obligatorios faltantes, actualización de datos de
contacto, profesionales del paciente— no tuvieran que replicarse. El
número se comparaba inicialmente tal como estaba guardado, lo que cubría a
todo paciente dado de alta por el chatbot, pero no a los registros cargados
con otro formato de teléfono, límite que se resolvió más adelante (TASK-228).

Una corrección posterior (TASK-218) atendió los mensajes que no son texto.
El webhook ya los distinguía, pero solo para descartarlos: respondía 200 a
Meta y no le enviaba nada al paciente, que tras mandar una nota de voz, una
foto o un sticker se quedaba esperando una respuesta que no iba a llegar.
Que el chatbot atienda solo texto se mantiene, porque así lo fija el
alcance del SRS y porque el puerto de IA transporta únicamente texto; lo
que cambia es que el rechazo ahora le llega al paciente. La extracción del
mensaje entrante devuelve ahora una de dos variantes, texto o formato no
soportado, y la segunda recibe la misma deduplicación por wamid y la misma
resolución del inquilino que la primera, de modo que una reentrega no se
contesta dos veces y un número sin mapeo sigue sin respuesta. Después se
le envía una respuesta fija que le pide al paciente escribir su consulta,
sin pasar por el orquestador. Se descartó dejar que el modelo redactara esa
respuesta a partir de un marcador del tipo "el paciente envió un audio":
gastaba una llamada a la IA en algo que siempre se contesta igual. Al no
intervenir el modelo, además, el historial de la sesión queda intacto, así
que el próximo mensaje escrito retoma la conversación donde estaba. Las reacciones con emoji y los avisos de sistema
de Meta quedan fuera y no reciben respuesta, porque no son algo que el
paciente haya dicho. Contestar "no puedo procesar ese formato" a un 👍
sobre la confirmación de un turno sería ruido, no ayuda.

Otra corrección (TASK-220) cerró una vía por la que el modelo cambiaba de
formato a pedido del paciente: ante "respondeme en formato JSON", el bot
contestaba con un objeto JSON. En WhatsApp esa respuesta no le sirve al
paciente, y además es la forma en que el modelo tiende a reproducir tal
cual el resultado de las herramientas, con sus identificadores y nombres de
campo internos. Se resolvió con la misma división de trabajo que el resto
de los guardrails. El control primario es una regla general nueva del
manual de procedimiento, que pide responder siempre en texto común aunque
el paciente pida otro formato. El control que no depende de que el modelo
obedezca es una sexta regla de `GuardrailService`, `no_structured_output`,
que reemplaza por un mensaje fijo toda respuesta que contenga un bloque de
código de Markdown, una clave de objeto JSON (una llave seguida de una
cadena entre comillas y dos puntos) o un arreglo de cadenas. Se eligieron
esas tres formas porque el español conversacional no las produce, lo que
mantiene bajo el riesgo de falsos positivos. Se descartó interpretar el
texto completo como JSON: así no se detecta un objeto incrustado en una
oración, y lo único que esa interpretación agregaría a las tres formas (un
número o un `true` sueltos) no se distingue de una respuesta normal. El
mensaje fijo no reformula en prosa el contenido bloqueado, porque ese
contenido es justamente lo que no debía llegar al paciente: le explica que
el canal es solo de texto y lo invita a repetir su pedido. La regla se
evalúa al final de `checkResponse`, de modo que una respuesta en JSON que
además filtra un DNI o un importe de copago recibe el rechazo específico de
esa otra regla.

Una corrección posterior (TASK-225) resolvió que el bot no interpretara la
respuesta al pedido de confirmación de un turno. El hallazgo se había
atribuido a las mayúsculas, pero el "SI" que el propio mensaje solicita
fallaba igual que el "si". La causa era que el pedido lo envía una tarea
programada, por fuera de toda conversación, y por lo tanto no figuraba en el
historial que recibe el modelo: la respuesta del paciente le llegaba como
primer mensaje de una conversación vacía. La solución sigue la de TASK-223.
Al comienzo de cada turno, `PendingConfirmationService` busca los turnos
futuros y todavía reservados de ese número cuya confirmación ya se pidió, y
el orquestador los agrega al prompt de sistema. Se descartó guardar el
mensaje enviado en el historial de la sesión, que vence por inactividad mucho
antes que el plazo del paciente para contestar; leído del turno, el dato
sobrevive a un reinicio y desaparece solo cuando el turno se confirma o se
cancela. Las pruebas con el modelo real mostraron que la instrucción no
alcanzaba: en una de ellas, un "no" terminó confirmando el turno, acción que
además envía un código de acceso. Se agregó por eso un control que no depende
de que el modelo obedezca: el orquestador rechaza la confirmación cuando el
mensaje del paciente es una negativa simple, y el bot pregunta si se quiere
cancelar o reprogramar. El patrón exige que el mensaje completo sea la
negativa, porque una respuesta como "no hay problema, confirmo" empieza con
la misma palabra y significa lo contrario.

El mismo defecto afectaba a la reprogramación que propone el profesional
(TASK-227): el paciente recibía la pregunta, pero su respuesta no producía
ningún efecto. Se incorporaron dos herramientas, una para aceptar y otra para
rechazar, y las propuestas abiertas se agregaron al prompt de sistema junto a
las confirmaciones, porque un "si" sólo puede interpretarse sabiendo cuántas
preguntas hay pendientes; cuando hay más de una, el bot consulta a cuál se
responde. La propuesta debe pertenecer al número que escribe, ya que su
identificador lo elige el modelo. El control sobre la negativa se extendió a la
aceptación con un criterio más amplio que el de la confirmación: aceptar mueve
un turno que el paciente no pidió mover, mientras que un rechazo de más sólo
cuesta volver a preguntar. Como el SRS no fija un plazo de respuesta, se
definió que la propuesta vence a las 24 horas, o antes si llega alguno de los
dos horarios, y que el turno permanece en el original. En ambos casos, el
rechazo y el vencimiento, el profesional recibe un aviso en la aplicación,
porque de lo contrario no sabría que el cambio que propuso no se realizó.

Estas funciones dependían de reconocer el número que escribe, y la comparación
exacta fallaba ante cualquier diferencia de formato con el celular de la ficha,
que se carga como texto libre (TASK-228). Se definió una única regla que lleva
ambos números a una misma forma antes de compararlos, utilizada en los tres
lugares que identifican al paciente por su teléfono. Se optó por normalizar al
comparar y no al guardar, porque de ese modo quedan cubiertos los registros
existentes sin una migración ni una copia del dato que pueda desactualizarse;
el costo, leer los celulares del padrón en cada mensaje, es aceptable para una
sola clínica. La interpretación se apoya en una biblioteca especializada, dado
que el "15" de los celulares argentinos se ubica después de una característica
de longitud variable y quitarlo exige conocer cuáles existen. Un número que no
se puede interpretar, por ejemplo por carecer de característica, no coincide
con ningún paciente: suponer la que falta podría identificar a otra persona.

El modelo de lenguaje sobre el que se construyó el adaptador también tuvo que
cambiarse. OpenAI anunció el 14 de octubre de 2026 la deprecación de GPT-4o
mini, con retiro de la API el 14 de enero de 2027, y nombró a GPT-6 Luna como
su reemplazo, que es desde entonces el modelo vigente (TASK-210). La
migración no consistió sólo en cambiar el nombre del modelo. Sobre la API de
Chat Completions, GPT-6 Luna admite *function calling* únicamente con el
parámetro `reasoning_effort` en `none`, cuyo valor por defecto es `medium`:
con el nombre del modelo como único cambio, el bot habría perdido todas sus
herramientas y seguido respondiendo con texto verosímil, una falla silenciosa
del chatbot entero. Por eso cada llamada envía ese parámetro de forma
explícita, y el arranque advierte si se lo configura con otro valor. Se
descartó migrar a la API de Responses, que permite combinar herramientas con
un razonamiento mayor, porque exigía reescribir el módulo de mapeo; queda
como alternativa a evaluar si la selección de herramientas resultara inferior
a la del modelo anterior. Cada llamada envía además `store: false`, para que
el proveedor no conserve los mensajes de pacientes de salud mental. La
revisión de la migración sumó tres ajustes de robustez: una respuesta
cortada por el tope de tokens nunca se envía al paciente; las fallas se
distinguen entre las que el paciente puede resolver reformulando y las
técnicas, que lo remiten al teléfono de la clínica; y el historial que se
reenvía en cada turno se acota a un máximo configurable, cortando siempre
donde empieza un turno. Los registros, por último, dejaron de contener
números de celular completos y se correlacionan por el identificador del
mensaje de WhatsApp. El puerto `AIPort` sólo sumó un motivo de corte para las
respuestas rechazadas por el modelo, de modo que el cambio volvió a quedar
contenido en el adaptador y su módulo de mapeo, como en el cambio de
proveedor de TASK-46.

## 4.7 Cerradura TTLock

El Módulo 6 se abrió con el adaptador de la cerradura electrónica (P6.1,
TASK-55), la pieza que conecta el sistema con la plataforma abierta de
TTLock para instalar, verificar y eliminar códigos de acceso temporales. El
puerto `LockPort`, ya declarado desde la fase de Fundaciones (TASK-18) con
sus tres operaciones —crear un código temporal, verificar si quedó
instalado en la cerradura y eliminarlo—, recibió en esta tarea su primera
implementación real, `TTLockAdapter`, reemplazando al adaptador *stub* que
lo resolvía desde el inicio del proyecto. La firma del puerto no cambió: la
descripción del ticket sugería que la creación del código recibiera el PIN
como parámetro, pero el diseño ya vigente delega la generación del PIN en
el propio adaptador —una decisión de una fase anterior que esta tarea
sostuvo en lugar de revisar, porque cambiarla habría alterado el contrato
que ya consumían las pruebas de integración del puerto—; el PIN se genera
con `randomInt` del módulo `node:crypto` y no con `Math.random`, por ser un
valor que habilita el acceso físico a la clínica.

La autenticación contra la TTLock Open Platform sigue el flujo que describe
el propio ticket, una concesión de credenciales de cliente de OAuth 2.0, en
lugar de la concesión de contraseña que usa la plataforma real de TTLock en
producción: el ticket enumera explícitamente `client_id`/`client_secret`
como las únicas credenciales por inquilino, sin usuario ni contraseña de
cuenta TTLock, y esta simplificación queda documentada en el propio código
como una decisión deliberada, no como un vacío. Las credenciales son por
inquilino y no una configuración global del sistema —a diferencia de
`OpenAiAdapter` o del adaptador de WhatsApp, cuyos puertos no llevan ningún
identificador de inquilino del que colgar una credencial—, porque cada
clínica es dueña de su propia cerradura y de su propia cuenta de la
plataforma; se leen mediante `ConfigTenantService` bajo una única clave,
`ttlock_config`, que agrupa `client_id`, `client_secret`, el identificador
de la cerradura y el del gateway en un solo objeto por inquilino en lugar
de cuatro claves sueltas. El token de acceso se cachea en memoria por
organización y se renueva automáticamente antes de expirar; las
credenciales mismas se releen en cada llamada en lugar de cachearse junto
con el token, para que un cambio de secreto por parte de la clínica surta
efecto en la próxima llamada sin esperar un vencimiento. Ni el token, ni el
secreto del cliente, ni el PIN llegan nunca a una línea de log: cada
mensaje de error registra únicamente la operación, el código HTTP y el
mensaje propio de TTLock. El adaptador contempla las dos formas en que la
plataforma de TTLock informa un error —un rechazo a nivel HTTP y un sobre
`{errcode, errmsg}` propio que puede acompañar una respuesta 200— y en
ambos casos lanza un error descriptivo que expone el código HTTP de la
respuesta, tal como pide el criterio de aceptación del ticket.

El modelo de datos `CODIGO_ACCESO` (`AccessCode`), que el diagrama
entidad-relación asocia al turno, no existía todavía al comenzar esta
tarea: la descripción del ticket da por hecho que TASK-34 ya lo había
preparado, pero lo que esa tarea efectivamente dejó listo, según su propio
comentario en el esquema, fue únicamente la existencia de `Appointment`
como destino posible de esa clave foránea, no la tabla en sí. La
documentación acumulada en el propio repositorio —en el modelo `LockLog`,
en el módulo de códigos de acceso y en el tipo de notificación de error de
cerradura— asignaba de forma consistente y explícita la creación de
`AccessCode` a esta misma tarea, así que se resolvió a favor de esa
evidencia interna en lugar de la referencia más superficial del ticket.
`AccessCode` se modela como hijo de `Appointment` y sin columna de
organización propia, el mismo patrón que `License` o `WorkingHour`, porque
tiene un único padre acotado por inquilino del que puede heredar esa
garantía (P6.4/TASK-58, más adelante en esta misma sección, revisó este
diseño: un código sin turno —la apertura ad-hoc— no tiene ningún padre del
que heredar el acotamiento, así que `AccessCode` terminó llevando su propia
columna de organización). Su incorporación resolvió, de paso, el "estado
transicional" que
`LockLog` arrastraba desde TASK-34: las columnas que apuntaban al turno y
al código de acceso eran referencias documentadas a tablas que todavía no
existían, y ahora se cablean como claves foráneas reales al mismo tiempo
—una sin la otra no habilitaba ninguna lectura por inquilino, porque el
inquilino de un evento de cerradura sólo puede resolverse a través del
turno—, con la columna que antes se llamaba `turnoId` renombrada a
`appointmentId` al dejar de ser un marcador de posición. Se prefirió que
ambas relaciones eliminen en cascada en lugar de restringir el borrado,
distinto del criterio que rige la traza de auditoría, porque `LockLog` es
un registro operativo sin la obligación de cumplimiento normativo que sí
pesa sobre `AuditLog`, y porque restringir el borrado habría reproducido el
mismo conflicto de orden de eliminación que TASK-90 debió resolver sobre
`Notification`.

Quedó fuera de esta tarea, tal como el propio ticket lo declara, todo lo
que decide *cuándo* crear o eliminar un código: la integración con el flujo
de turnos es TASK-56, el barrido real de vencimiento es TASK-57, y la
tolerancia a fallos de conectividad con reintentos es TASK-59. El trabajo
de esta tarea cerró, en cambio, dos comentarios que la fase de
Notificaciones y Scheduler (Módulo 4) había dejado pendientes de esta
misma tarea: el *placeholder* de `AccessCodeExpirationCron` (TASK-45) y el
tipo de notificación `LOCK_ERROR` (TASK-76), ambos actualizados para
reflejar que el modelo y el adaptador ya existen aunque su llamador
concreto todavía no.

Figuras pendientes: diagrama de secuencia de la creación de un código
temporal (adaptador → autenticación OAuth 2.0 cacheada por organización →
generación del PIN → alta del passcode en TTLock → persistencia en
`AccessCode`) y diagrama entidad-relación actualizado del subdominio de
cerradura (`AccessCode` como hijo de `Appointment`, y `LockLog` con sus dos
claves foráneas ya reales hacia `Appointment` y `AccessCode`).

La siguiente tarea del módulo (P6.2, TASK-56) cerró la pregunta que TASK-55
había dejado abierta a propósito: *cuándo* se genera un código temporal.
`AccessCodeService.generateForAppointment` se conectó al único punto del
sistema donde un turno pasa a CONFIRMADO —`AppointmentsService.confirm`,
alcanzado tanto desde el endpoint HTTP como desde la herramienta del
chatbot—, siguiendo la fórmula que da el propio ticket: la ventana de
validez del código empieza quince minutos antes de la hora del turno y
termina una hora después de que termina la consulta, calculada sobre la
duración que el turno grabó al reservarse y no sobre la configuración vigente
del profesional. Antes de persistir nada, el servicio llama a
`LockPort.createTemporaryCode` y después a `LockPort.verifyCodeInstalled`,
y sólo si esta segunda llamada confirma que el código efectivamente quedó
instalado en la cerradura se guarda `CODIGO_ACCESO` con estado activo — el
propio ticket es explícito en que no debe enviarse nada al paciente sin
esa confirmación, aunque el envío en sí (P6.4) sea una tarea posterior.

Cuando la verificación falla, o cuando `LockPort` falla antes de llegar a
ese punto, el servicio no persiste ningún código activo ni deja que el
error se propague hacia la confirmación del turno: un problema de la
integración física no puede convertir una confirmación por lo demás válida
en un error de la API. En su lugar, dispara lo único que puede significar
concretamente hoy "el flujo de tolerancia a fallos de TASK-59" —una tarea
que todavía no existe—: un evento operativo en `LockLog`
(`ACCESS_CODE_ERROR`, con su número de intento) que un futuro barrido de
reintentos pueda recorrer, y una notificación al profesional para que un
humano se entere mientras tanto. El literal `ACCESS_CODE_ERROR` no es una
elección nueva de esta tarea: ya estaba fijado, junto con el propio campo
de número de intento, en comentarios y pruebas que TASK-55 había dejado
escritos de antemano, como si ya anticiparan esta implementación. La
verificación de idempotencia —no crear un segundo código activo para un
turno que ya tiene uno— se resuelve con una simple lectura indexada antes
de tocar `LockPort`, sin necesidad de una transacción serializable: la
propia máquina de estados del turno ya impide que la confirmación se
dispare dos veces bajo el flujo normal, así que la única concurrencia real
posible queda, otra vez, del lado de un futuro llamador de TASK-59.

Figura pendiente: diagrama de secuencia de la confirmación del turno con
generación de código (transición de estado y auditoría, ya comprometidas →
verificación de idempotencia → creación y verificación del código vía
`LockPort` → persistencia de `CODIGO_ACCESO` activo, o registro de
`ACCESS_CODE_ERROR` y notificación al profesional sin afectar la
confirmación).

La tercera tarea del módulo (P6.3, TASK-57) cerró el ciclo de vida completo
de `CODIGO_ACCESO`, atando los dos cabos que TASK-56 había dejado
explícitamente pendientes: qué pasa con el código de un turno que se
cancela o se reprograma, y qué pasa con un código que simplemente vence sin
que nadie lo haya tocado. Para lo primero se agregó
`AccessCodeService.revokeForAppointment`, que busca el código activo del
turno, intenta eliminarlo de la cerradura y —sin importar si esa llamada
tuvo éxito— lo marca como anulado; el propio ticket es explícito en que una
falla de la API de TTLock al eliminar el passcode no debe impedir la
anulación, porque el código de todos modos dejará de ser válido cuando
venza su ventana, la misma filosofía de "la integración física nunca
bloquea la operación de negocio" que ya regía la generación desde TASK-56,
ahora aplicada en sentido inverso. Este método se enganchó en los tres
puntos donde un turno puede dejar de tener vigente su horario original:
`AppointmentsService.cancel`, `cancelForAbsence` (la cancelación masiva por
ausencia del profesional) y `rescheduleCore` (compartido por la
reprogramación individual y la reorganización de agenda).

En la reprogramación, la regeneración del código para la nueva fecha no es
incondicional: el propio ticket la redacta como una única rama —"si el
turno tiene un código activo, invalidarlo y generar uno nuevo"—, no como
dos pasos independientes. Un turno que todavía no fue confirmado nunca tuvo
un código activo, porque la única puerta de entrada a la generación sigue
siendo la confirmación (TASK-56); generar uno en ese punto habría sido
prematuro. Para que `rescheduleCore` supiera si correspondía generar sin
repetir la lectura que `revokeForAppointment` ya hacía internamente, este
último se diseñó para devolver un booleano en lugar de `void`, reutilizando
esa única consulta en el punto de llamada.

El barrido de expiración (`AccessCodeExpirationCron`), *placeholder* desde
TASK-45, se completó como una red de seguridad deliberadamente
independiente de `revokeForAppointment`: el propio ticket aclara que, aun
si los enganches de cancelación o reprogramación fallan al eliminar el
código en TTLock, el cron debe eliminarlo cuando venza su ventana de
validez. Eso lo obliga a recorrer `CODIGO_ACCESO` por fecha de vencimiento
en lugar de por turno, y a no generar ningún reemplazo —su única
responsabilidad es limpiar lo vencido—, así que se implementó como una
lectura y una escritura propias en lugar de reutilizar el método de
revocación. Cada código vencido que logra eliminarse (o cuyo intento de
eliminación falla) se marca como expirado igualmente y queda registrado en
la traza de auditoría con la acción `ACCESS_CODE_EXPIRED` —traducción al
inglés del "EXPIRACION_CODIGO" del ticket, siguiendo la misma convención
que ya fijan `WAITLIST_OFFER_EXPIRED` o `REMINDER_SENT` en el resto del
código—, el único punto de este ticket con un criterio de aceptación
explícito de auditoría: la revocación por cancelación o reprogramación no
generó un asiento propio, porque tampoco lo tiene la generación desde
TASK-56 y no había precedente en el módulo para agregarlo unilateralmente.

El método que registra una falla de `LockPort` se generalizó para
distinguir entre una generación y una revocación fallidas en lugar de
duplicar la lógica de registro de errores, y de paso ganó la posibilidad de
referenciar el `CODIGO_ACCESO` concreto que no pudo eliminarse —algo que la
ruta de generación nunca necesitó, porque en ese punto todavía no existe
ninguna fila que referenciar. La resolución del identificador de cerradura
configurado por inquilino, hasta entonces un método privado usado sólo por
la generación, se extrajo a una función compartida en cuanto el cron de
expiración se convirtió en su segundo llamador, en lugar de tolerar una
segunda copia de esa misma lógica.

Figura pendiente: diagrama de estados de `CODIGO_ACCESO` con sus tres
transiciones hacia un estado terminal (activo → anulado por cancelación,
activo → anulado por reprogramación seguido de un nuevo código activo para
la fecha nueva, activo → expirado por el barrido del cron), señalando en
cada una que la eliminación en la cerradura es un intento de mejor
esfuerzo que nunca bloquea la transición de estado.

La cuarta y última tarea declarada del módulo (P6.4, TASK-58) cerró los dos
procesos que el SRS describe para el Módulo Cerradura Electrónica y que
todavía no tenían implementación: la entrega del código al paciente una vez
activo, y la apertura ad-hoc que un profesional o administrador puede
solicitar ante una falla. Para lo primero, el método privado de
`AppointmentsService.confirm` que ya disparaba la generación del código
desde TASK-56 se amplió —sin agregar un segundo punto de enganche— para
renderizar una nueva plantilla del motor de P4.1 (`ACCESS_CODE_DELIVERY`,
con el PIN y la fecha del turno) y enviarla al paciente, reutilizando el
mismo `notifyPatient` que ya usaban la cancelación y la reprogramación. El
criterio "no enviar si el código no quedó activo" no exigió ninguna
verificación propia: `generateForAppointment` ya devuelve `null` para
cualquier desenlace que no termine en una fila activa, así que un resultado
nulo simplemente nunca alcanza el envío. El envío no se repetía cuando
`rescheduleCore` (TASK-57) regeneraba el código para una reprogramación
—los criterios de aceptación de TASK-58 sólo cubrían la confirmación—, una
omisión que quedó sin corregir hasta CER 1/TASK-166 (más adelante en esta
misma sección).

Para la apertura ad-hoc se agregó `AccessCodeService.generateAdhoc`, el
endpoint nuevo `POST /cerradura/abrir-adhoc` (rol profesional o
administrador del propio inquilino, sin ningún concepto de propiedad que
acotar más allá del inquilino, porque cualquiera de los dos puede abrir la
única puerta de la clínica) y un controlador nuevo,
`AccessCodesController`. El flujo genera un código de quince minutos fuera
de cualquier turno, lo verifica instalado igual que el flujo normal, lo
persiste con el turno nulo, dentro de una misma transacción deja el
asiento de auditoría con la acción `ACCESS_CODE_ADHOC_OPENING` (traducción
de "APERTURA_ADHOC", misma convención que `ACCESS_CODE_EXPIRED`) y
devuelve el PIN en la propia respuesta HTTP —el propio ticket ofrece esa
alternativa a enviarlo por `MessagingPort`, y no existe ningún número de
celular registrado para un `Professional` o un `User` en este sistema, así
que la respuesta es el único canal disponible—. A diferencia de
`generateForAppointment`/`revokeForAppointment`, este método no se traga
una falla de `LockPort`: ahí no hay ninguna otra mutación de negocio que
proteger, generar el código *es* todo el pedido, y quien lo solicita —una
persona frente a la puerta— necesita enterarse en el momento, así que la
falla se traduce a un `ServiceUnavailableException` (503) en lugar de un
registro silencioso en `LockLog`.

Que el código ad-hoc no esté asociado a ningún turno obligó a revisar el
diseño de acotamiento por inquilino que TASK-55 le había dado a
`AccessCode` (hijo puro de `Appointment`, ver más arriba en esta misma
sección): un código sin turno no tiene ningún padre del que heredar esa
garantía. En lugar de dejar a `AccessCode` sin acotamiento automático —lo
que habría expuesto sin filtro una tabla que gobierna el acceso físico al
edificio—, se le agregó `organizationId` propio, pasando a un caso híbrido:
acotado por inquilino de forma directa, con una clave foránea compuesta
*opcional* hacia `Appointment` que sólo se puebla para el flujo normal por
turno. La restricción usa el mismo mecanismo que ya prueba
`WaitlistOffer.waitlistEntryId` desde una fase anterior —Postgres no exige
la coincidencia mientras la columna opcional sea nula—, así que un código
ad-hoc queda fuera de su alcance sin ninguna excepción explícita que
mantener. Como efecto secundario correcto de ese cambio,
`AccessCodeExpirationCron` dejó de unirse contra `Appointment` para su
filtro por inquilino —la extensión de Prisma que acota automáticamente por
`organizationId` empezó a alcanzar a `AccessCode` sin ese `join` manual— y
el barrido pasó a recoger también los códigos ad-hoc vencidos sin ningún
caso especial, con la misma consulta por estado activo y ventana vencida
de siempre.

Ese diseño dejaba, sin embargo, una asimetría que se corrigió más adelante
(TASK-241): la organización de un código por turno la verificaba la base de
datos, mientras que la de un código ad-hoc provenía de la sesión de quien lo
pedía, sin ninguna restricción que la respaldara. Se resolvió tomando como
padre del código ad-hoc al usuario solicitante, mediante una columna
`requestedByUserId` y una clave foránea compuesta hacia `User` que obliga a
que ambos pertenezcan a la misma organización. Se prefirió referenciar al
usuario y no al profesional porque un administrador también puede pedir una
apertura ad-hoc y su cuenta no tiene ningún profesional asociado. Una
restricción adicional exige que cada código tenga exactamente un padre, el
turno o el solicitante. La columna de organización se conservó, aun siendo
deducible, porque es la que sostiene el acotamiento automático de las
consultas.

Figuras pendientes: diagrama de secuencia del envío del código al confirmar
(código activo → plantilla `ACCESS_CODE_DELIVERY` → `MessagingPort`, frente
a la rama sin código, que no envía nada); diagrama de secuencia de la
apertura ad-hoc (pedido autenticado → generación y verificación en la
cerradura → persistencia con turno nulo y auditoría, dentro de una
transacción → PIN devuelto en la respuesta, o 503 si la cerradura falla).
La descripción de la Figura 47 (diagrama entidad-relación del subdominio de
cerradura) se corrigió en el propio listado de figuras pendientes para
reflejar este cambio de esquema, ya que el diagrama en sí todavía no se
había dibujado.

La quinta y última tarea del módulo (P6.5, TASK-59) cerró la pregunta que
las cuatro anteriores habían dejado abierta a propósito: qué pasa cuando la
cadena nube → TTLock Open Platform → Gateway WiFi G2 → cerradura falla de
forma transitoria, no definitiva. `TTLockAdapter.createTemporaryCode` y
`.verifyCodeInstalled` —no `.deleteCode`, fuera del alcance del propio
ticket— pasaron a ejecutar toda su operación, resolución de token incluida,
dentro de una política de reintentos con backoff exponencial y un máximo de
tres intentos totales, la misma lectura que ya había fijado TASK-46 sobre
una frase idéntica del ticket del adaptador de IA ("máximo 3 intentos"). El
adaptador ganó además, por primera vez desde TASK-55, un timeout por
pedido: sin él no existía ningún error de "tiempo agotado" que la política
de reintentos pudiera tratar como transitorio. `LockOperationError` ganó un
campo `transient`, fijado en el propio punto donde se lanza cada error
—verdadero para un 429, un 5xx o un timeout/error de red; falso para
cualquier otro 4xx, o para el sobre `{errcode, errmsg}` propio de TTLock
sobre una respuesta 200—, en lugar de que cada punto que captura el error
tuviera que volver a inferirlo.

El ticket pide la política de reintentos "en el TTLockAdapter", pero sólo
`AccessCodeService` conoce el turno al que pertenece cada intento —el
puerto en sí sólo conoce el identificador de la cerradura—, así que el
registro de cada intento no podía vivir dentro del propio adaptador. Se
resolvió agregando un callback opcional a la firma del puerto,
`onAttempt`, que `TTLockAdapter` invoca después de cada intento sin
conocer para qué sirve, y que `AccessCodeService` usa para escribir una
fila `CODE_ATTEMPT` en `LockLog` por cada uno —el mismo evento que el
propio comentario de `LockLog.attemptNumber` ya anticipaba desde TASK-55—,
en lugar de mover el bucle de reintentos al servicio sólo para tener a
mano el contexto que necesitaba registrar.

Cuando los reintentos se agotan, o `LockPort` nunca llega a llamarse por
falta de configuración, el comportamiento seguía siendo el de TASK-56: sin
código activo, sin envío al paciente, turno de todos modos CONFIRMADO. Lo
nuevo es que la falla definitiva pasó a registrarse en dos lugares en
lugar de uno: además de la fila `ACCESS_CODE_ERROR` que `LockLog` ya
recibía desde TASK-56 (ahora con el número de intento real que `LockPort`
hizo, no siempre uno), se agregó un asiento equivalente en
`REGISTRO_AUDITORIA` — el propio ticket nombra esa tabla por su nombre real
en español, distinto de la mención genérica en minúscula que usa para el
registro de cada intento, y esa distinción textual es la que separó qué
falla escribe dónde. La notificación al profesional se mantuvo sobre el
mecanismo ya existente (`InAppNotificationsService`/
`NotificationType.LOCK_ERROR`) en lugar de `MessagingPort`, como pide el
ticket textualmente: ni `Professional` ni `User` tienen un número de
celular en este esquema, la misma limitación que TASK-58 ya había
encontrado para la entrega del PIN ad-hoc.

El asiento nuevo de `AuditLog` se dejó deliberadamente fuera de la
transacción que marca el código anulado, una excepción a la regla general
del proyecto de atar cada asiento de auditoría a la mutación que describe:
se trata de información diagnóstica sobre una falla de la integración
física, de la misma naturaleza de mejor esfuerzo que el `LockLog` con el
que siempre viaja, no el registro de cumplimiento de "qué cambió" — ese ya
queda correctamente atado a su propia transacción en el asiento de la
transición del turno que disparó todo el flujo.

Figuras pendientes: diagrama de secuencia de la política de reintentos de
`TTLockAdapter` (intento → ¿error transitorio? → aviso del intento al
llamador vía `onAttempt` → espera exponencial → siguiente intento, hasta
tres, o error definitivo sin reintentar), contrastado con la Figura 29 del
adaptador de IA; diagrama de secuencia de la falla definitiva de
generación (reintentos agotados → sin código activo ni envío → asiento en
`LockLog` y en `REGISTRO_AUDITORIA` → notificación al profesional → turno
igual CONFIRMADO), contrastado con la Figura 48.

Una auditoría de código contra el SRS, fechada 2026-08-26 (hallazgo CER 1,
severidad crítica), encontró que esa omisión de TASK-58 dejaba al paciente
sin forma de ingresar al consultorio después de una reprogramación: el
propio `rescheduleCore` revocaba el PIN vigente y generaba uno nuevo para
la fecha nueva, pero el único mensaje que efectivamente llegaba al paciente
era el aviso de reprogramación (`APPOINTMENT_RESCHEDULE`), nunca el PIN. El
paciente se enteraba del nuevo horario y quedaba con un código ya anulado,
sin ningún canal automático para conocer el reemplazo —una brecha que
contradice el propósito declarado del módulo, sustituir la apertura manual
por parte de secretaría—. La corrección (TASK-166) extrajo a un método
privado compartido, `sendAccessCodeDelivery`, el armado y envío del mensaje
`ACCESS_CODE_DELIVERY` que hasta entonces sólo usaba la confirmación, y lo
reutilizó desde el método que reemplaza el código al reprogramar (renombrado
`reissueAccessCode`) en lugar de duplicar la lógica de plantilla y envío
entre los dos flujos. El criterio de envío quedó simétrico al de la
confirmación: sólo se notifica cuando efectivamente se generó un código de
reemplazo activo, nunca cuando el turno reprogramado no tenía un código
vigente para empezar —el mismo caso de "regenerar es condicional" que
`rescheduleCore` ya distinguía internamente mediante el valor booleano de
`revokeForAppointment`, reutilizado aquí para no repetir esa misma
consulta—. La reprogramación diferida que resuelve una `RescheduleOffer`
(TASK-115) comparte el mismo método de escritura que la reprogramación
inmediata, así que ambos caminos quedaron cubiertos por la misma
corrección sin un segundo punto de enganche.

La misma auditoría de 2026-08-26 generó, por una ejecución posterior e
independiente sobre el código ya corregido, un segundo hallazgo (TASK-188)
que describe exactamente esta omisión como si siguiera vigente. Verificado
contra `main` —siguiendo el mismo criterio de revisar el remoto real y no
una referencia local desactualizada que ya había evitado un falso positivo
en TASK-81—, la corrección de TASK-166 ya estaba fusionada (PR #130) con
cobertura de prueba dedicada para ambos llamadores de
`reissueAccessCode`, así que TASK-188 no requirió ningún cambio de código
adicional: quedó cerrado como una verificación que confirma un hallazgo de
auditoría duplicado, no como una implementación nueva.

Figura pendiente: ampliar el diagrama de secuencia del envío del código al
confirmar (mencionado más arriba en esta misma sección) para incluir la
rama de reprogramación —código activo revocado → código nuevo generado →
`ACCESS_CODE_DELIVERY` con el PIN nuevo— junto a la rama sin código activo
que previamente reprogramaba en silencio.

Una auditoría de código posterior contra el SRS (TASK-178) encontró que la
distinción entre `LockLog` y `REGISTRO_AUDITORIA` que TASK-59 había fijado
para la *falla* de generación o revocación dejaba un vacío simétrico en el
caso de *éxito*: ni `generateForAppointment` ni `revokeForAppointment`
escribían nunca un asiento propio en `AuditLog` cuando el código
efectivamente se generaba o se revocaba, así que `REGISTRO_AUDITORIA` por sí
sola no podía responder si a un turno se le había otorgado o revocado acceso
físico y cuándo —el asiento `CONFIRM`/`CANCEL`/`RESCHEDULE` que
`AppointmentsService` ya escribe registra que el turno cambió de estado,
nunca que además se generó o se revocó un `CODIGO_ACCESO`—. Se agregaron dos
acciones nuevas, `ACCESS_CODE_GENERATE` y `ACCESS_CODE_REVOKE`, cada una
escrita dentro de la misma transacción que la fila `AccessCode` que
describe: la de generación, dentro de la transacción serializable que ya
persiste el código (CER 5, TASK-170); la de revocación, envolviendo en una
transacción nueva una actualización a `REVOKED` que hasta entonces era una
llamada suelta. La revocación audita el cambio de estado siempre, incluso
cuando la eliminación en TTLock falló y ya generó su propio asiento
`ACCESS_CODE_ERROR` de TASK-59 —ambos asientos describen cosas distintas y
pueden coexistir para el mismo evento—, porque el código de todos modos
termina anulado "igualmente" sin importar la respuesta de la cerradura, la
misma garantía que TASK-57 ya documentaba. Necesitar `patientId` para el
nuevo asiento de revocación —la misma regla de "toda mutación relacionada
con un paciente pasa `patientId`" que ya cumplían `recordFailure` y
`generateAdhoc`— llevó a que `revokeForAppointment` cargue el turno una
única vez al principio del método, en lugar de sólo dentro de la rama de
fallo como hacía hasta entonces.

La misma auditoría de 2026-08-28 que generó el hallazgo duplicado de
TASK-188 produjo un tercer hallazgo, TASK-189, esta vez sobre un vacío
real: cuando `createTemporaryCode` tiene éxito pero la verificación
posterior falla —ya sea porque `verifyCodeInstalled` devuelve `false` de
forma definitiva, ya sea porque esa misma llamada agota sus reintentos de
TASK-59 y lanza un error—, ninguna fila de `CODIGO_ACCESO` llega a
persistirse en ninguna de las dos ramas, así que `AccessCodeExpirationCron`
—que barre por `AccessCode.validUntil` en la base de datos— nunca puede
alcanzar un passcode que, sin embargo, TTLock pudo haber instalado igual:
el propio SRS pide "invocar a la API de la cerradura para eliminarlo,
evitando su reutilización" para exactamente este caso, y hasta esta tarea
esa invocación no ocurría. La propia prueba unitaria que hasta entonces
cubría la rama `verified === false` documentaba el comportamiento vigente
afirmando explícitamente que `deleteCode` nunca se llamaba, evidencia de
que la omisión era un vacío conocido y no un descuido sin probar.

La corrección reutiliza `deleteCodeBestEffort`, el mismo método de mejor
esfuerzo que CER 5 (TASK-170) ya usaba para descartar un candidato con PIN
colisionante, en lugar de duplicar su lógica de captura y registro de
advertencia: `obtainVerifiedUniqueAccessCode` ahora envuelve su propia
llamada a `verifyCodeInstalled` en un `try/catch` que invoca
`deleteCodeBestEffort` antes de relanzar el error tal cual, y la rama
`verified === false` hace la misma llamada antes de lanzar
`UnverifiedLockCodeError`. Ninguna de las dos rutas necesitó una fila de
`AccessCode`/`LockLog` propia para este intento de limpieza —igual que el
caso de colisión que ya cubría `deleteCodeBestEffort`, no existe ninguna
fila que referenciar todavía, así que un registro de advertencia sigue
siendo la única traza—. El error que la eliminación en sí pueda producir
se traga dentro del propio `deleteCodeBestEffort`, de modo que un passcode
que ni siquiera pueda eliminarse no cambia el flujo de `recordFailure` que
se dispara después: el barrido de expiración sigue siendo la red de
seguridad final para ese caso, la misma que ya documentaba
`deleteCodeBestEffort` para la colisión.

Se modificó un único método compartido por los dos únicos llamadores de
`obtainVerifiedUniqueAccessCode` (`generateForAppointment` y
`generateAdhoc`), así que la corrección alcanza ambos flujos sin duplicar
el cambio. La prueba unitaria que antes afirmaba lo contrario se
reescribió para verificar que `deleteCode` sí se invoca en ambas ramas
(verificación fallida y verificación con error), y se agregó una prueba
nueva que confirma que una falla de la propia eliminación no cambia el
resultado reportado al llamador —mismo criterio de mejor esfuerzo que ya
prueba el camino de colisión—; la cobertura extremo a extremo de
generación (`access-code-generation.e2e-spec.ts`) se amplió con la misma
aserción contra un `LOCK_PORT` simulado.

Figura pendiente: ampliar el diagrama de secuencia de la verificación
fallida durante la generación (mencionado más arriba en esta misma
sección, tras P6.2/TASK-56) para incluir el intento de eliminación de
mejor esfuerzo antes de registrar `ACCESS_CODE_ERROR`.

Una restricción material del proyecto, y no un defecto del código, motivó la
última intervención sobre este módulo (TASK-211). El adaptador real estaba
terminado desde P6.1 y endurecido desde P6.5, pero al momento de esta tarea
no existían todavía ni la cerradura física ni el gateway ni una cuenta de la
Open Platform contra la cual apuntarlo, de modo que el flujo completo
—turno confirmado, `CODIGO_ACCESO` activo, PIN entregado al paciente por
WhatsApp— no podía ejercitarse de punta a punta: sin la clave
`ttlock_config` del tenant, `resolveLockId` lanzaba su error,
`generateForAppointment` lo registraba como `ACCESS_CODE_ERROR` y devolvía
un código nulo —el comportamiento correcto ante una configuración ausente—
y ningún PIN llegaba nunca al paciente. Se incorporó por eso un segundo
adaptador del mismo puerto, `HardcodedLockAdapter`, que sortea los códigos
localmente sin hablar con ningún servicio externo, ligado a `LOCK_PORT` en
lugar del real únicamente cuando la variable de entorno `LOCK_ADAPTER` vale
exactamente `hardcoded`. Que esto requiera un adaptador nuevo y ninguna
modificación de la lógica de negocio es precisamente la propiedad que el
patrón de puertos y adaptadores se adoptó para obtener (ver §3.4): el
servicio que genera, verifica y revoca códigos no distingue quién responde
detrás de la interfaz.

El disparador del envío no se movió. El pedido admitía leerse como generar
el código al *solicitarse* un turno, lo que habría adelantado la generación
al momento de la reserva; se mantuvo en cambio la confirmación como único
punto de generación, conforme al propio P6.2, porque adelantarla habría
alterado la máquina de estados del turno y el requisito del SRS para
resolver un problema que es de disponibilidad de hardware y no de diseño
del flujo. La bandera se definió además como variable de entorno global y
deliberadamente no como clave de `OrganizationConfig`, a diferencia de todo
el resto de la configuración de la cerradura, que es por tenant: qué
adaptador está ligado es una propiedad del entorno que se está probando y
no de la configuración de un inquilino, y dejarlo por tenant permitiría que
una clínica pusiera su propia puerta sobre una cerradura falsa. Por la
misma razón, la comprobación exige la cadena exacta y cualquier otro valor
—incluido un error de tipeo o la variable sin definir— deja ligado el
adaptador real: la dirección en que falla una bandera que decide si los
códigos de acceso físico son reales debe degradar hacia la integración
verdadera, que como máximo fallará de forma visible, y nunca hacia una
cerradura falsa que reporta éxito sobre una puerta que no se abrió.

El adaptador imita deliberadamente la forma del real y no su contenido. El
PIN se sortea con el mismo generador criptográfico y la misma longitud de
seis dígitos, en lugar de ser un literal fijo, por dos razones concretas:
un valor constante colisionaría consigo mismo en el segundo turno y
agotaría los reintentos del chequeo de unicidad que CER 5 introdujo, y es
la longitud de seis dígitos la que sostiene el cálculo de rareza de
colisión que esa misma corrección documenta. El identificador opaco se
sortea como UUID y no se reutiliza, igual que el handle de TTLock es global
por construcción, y cada llamada reporta un intento a través del mismo
callback que la política de reintentos de P6.5 usa, de modo que la traza
operativa en `LockLog` conserva su forma en ambos modos. El PIN tampoco
aparece en ninguna línea de registro: una cerradura falsa no es razón para
relajar el criterio de P8.1, dado que las filas y los mensajes al paciente
que este modo produce son por lo demás indistinguibles de los de
producción.

Lo que distingue a este adaptador de los stubs que precedieron a cada
integración real durante las Fundaciones es que aquéllos respondían valores
inertes en entornos sin integración, mientras que éste convive con un flujo
que cree estar operando una puerta: ningún passcode llega a la cerradura, y
la apertura manual que RF-CE-07 nombra como alternativa al código ad-hoc
reporta éxito sin abrir nada. Se lo marcó por eso en tres lugares
simultáneos —una advertencia al ligarse durante el arranque, una
advertencia por cada llamada, y el prefijo `hardcoded-` en todo
`AccessCode.ttlockPasscodeId` que produce, que deja la fila identificable
en la base de datos cuando se vuelva al adaptador real, donde ese handle no
corresponde a ningún passcode eliminable—. El andamiaje es explícitamente
temporal: la tarea que valide la integración real contra la cerradura y el
gateway de la clínica debe retirar el adaptador, la factoría de selección y
la variable de entorno, restituyendo la ligadura directa que existía antes.

La prueba que resguarda esa selección resultó ella misma sensible al
entorno que debía simular (TASK-229). El caso de la variable sin definir se
expresaba suministrando un valor indefinido, que el servicio de
configuración de NestJS no interpreta como ausencia sino como indicación de
seguir buscando en las variables del proceso; en un equipo cuyo archivo de
entorno local activara el adaptador de prueba, la verificación fallaba sin
que hubiera defecto alguno en el código. Se optó por aislar por completo la
configuración del módulo de prueba, en lugar de limpiar sólo esa variable,
y por ejecutar los casos con el entorno deliberadamente puesto en el valor
adverso, de modo que una pérdida futura del aislamiento se detecte también
en integración continua, donde no existe archivo de entorno local.

La última incorporación al módulo atiende a la administración de la clínica
más que al flujo de turnos (TASK-243). Hasta entonces el panel podía generar
un código ad-hoc y abrir la puerta, pero lo emitido no podía consultarse ni
anularse, y no había forma de saber quién había abierto. Se agregaron tres
rutas reservadas al rol administrador: el listado paginado de los códigos
emitidos, la revocación manual de un código vigente y el historial de la
cerradura filtrable por fecha.

El listado distingue los códigos de turno de los ad-hoc y nunca devuelve el
PIN ni el identificador del passcode en TTLock: la consulta nombra columna
por columna lo que lee, de modo que ninguno de los dos campos cifrados puede
llegar a la respuesta por omisión. Informa además un estado *efectivo*: un
código todavía activo en la base cuya ventana ya cerró se presenta como
vencido aunque el barrido periódico aún no lo haya marcado, y el filtro por
estado aplica el mismo criterio, para que lo que se pide y lo que se muestra
no puedan contradecirse.

La revocación manual invierte deliberadamente el contrato de la revocación
asociada a un turno. Aquélla acompaña una cancelación o reprogramación y
marca el código como anulado aunque la cerradura no responda, porque no
puede trabar el cambio del turno. En el panel, en cambio, revocar es todo el
pedido, y lo que el requisito exige es lo contrario: si el proveedor falla,
el código no debe figurar como revocado, ya que seguiría abriendo la puerta
mientras el sistema afirma que no. Por eso primero se elimina el passcode de
la cerradura y sólo después se actualiza la fila, con el asiento
`ACCESS_CODE_REVOKE` en la misma transacción; una falla del proveedor se
informa como 503, deja el código activo y se registra como
`ACCESS_CODE_ERROR`. Un código ya vencido o revocado se rechaza con un 409
antes de llamar a la cerradura, y la actualización final se condiciona a
que el código siga activo, de modo que una revocación concurrente o el
barrido de vencimiento no produzcan un segundo asiento.

El historial se construyó sobre el registro de auditoría y no sobre
`LockLog`, que hasta ahora era la bitácora operativa de la cerradura. La
razón es doble: `LockLog` no guarda quién realizó cada acción, que es
precisamente lo que el requisito pide ver, y la apertura remota no deja
ninguna fila en él, porque no tiene código ni turno al cual asociarse. El
registro de auditoría, en cambio, ya está acotado por organización y
registra al actor de cada asiento. El historial reúne las aperturas remotas,
los códigos ad-hoc, las revocaciones y los errores; la generación y el
vencimiento de los códigos de turno quedan fuera por ser rutina, y ya se
ven en el listado. De cada error se expone sólo su mensaje, ya que el
detalle almacenado puede incluir el identificador del passcode. Las fechas
del filtro se interpretan como días del reloj de la clínica, porque las
marcas de tiempo de la auditoría son instantes reales y no la hora de pared
rotulada como UTC que usan los turnos.

En el panel de administración, la pantalla de cerradura muestra ahora ambas
listas, con la acción de revocar en cada código vigente, y conserva la tabla
de códigos recién generados como el único lugar donde un PIN puede leerse,
sólo durante esa visita.

Una revisión posterior del ciclo de vida del código mostró que una premisa
de P6.3 no se cumplía (TASK-251). Aquella tarea presentaba el barrido de
vencimiento como la red de seguridad de una revocación fallida: si al
cancelar o reprogramar un turno la cerradura no confirmaba el borrado, el
barrido lo eliminaría al cerrarse la ventana. Pero la revocación marcaba el
código como anulado aunque la cerradura hubiera fallado, y el barrido sólo
recorre los códigos activos, de modo que nadie volvía a intentar el borrado.
El PIN seguía abriendo la puerta hasta el final de su ventana, que se
extiende hasta una hora después del turno, y si el horario se reasignaba,
el paciente que había cancelado y el nuevo tenían códigos válidos para la
misma franja.

La corrección agrega un estado intermedio, la baja pendiente
(`REVOKE_PENDING`), para el código cuya revocación la cerradura no confirmó.
La cancelación o reprogramación sigue sin trabarse por la cerradura: el
código deja de ser el vigente del turno, se conservan el asiento de la baja,
el registro del error en `LockLog` y en la auditoría y el aviso al
profesional, pero la fila ya no afirma una anulación que no ocurrió. El
mismo trabajo programado que vence los códigos suma un segundo barrido,
independiente del primero, que reintenta cada quince minutos el borrado de
los códigos pendientes. Si lo logra, el código pasa a anulado y el hecho
queda en `LockLog` y en la auditoría, con una acción propia
(`ACCESS_CODE_REVOKE_COMPLETED`) que el historial de la cerradura muestra
separada de la baja que pidió una persona. Si falla, sólo registra el
intento con su número correlativo y vuelve a probar en la corrida
siguiente, sin repetir el aviso al profesional. Cuando se cierra la ventana
sin haberlo logrado, deja de intentar y marca el código como anulado con un
asiento que lo explica (`ACCESS_CODE_REVOKE_LAPSED`): para entonces la
propia cerradura ya lo deshabilitó, porque cada passcode se crea con la
fecha de fin igual al cierre de su ventana. Cada transición se condiciona a
que el código siga pendiente, como en el resto de los trabajos programados,
para que una revocación manual concurrente no produzca un segundo asiento.

El estado nuevo alcanza a otros dos puntos. El control de unicidad del PIN
de CER 5 cuenta los códigos pendientes igual que los activos, porque siguen
instalados en la cerradura y un código nuevo con el mismo PIN en una franja
superpuesta abriría la puerta a dos personas. Y la revocación manual del
panel los acepta, de modo que la administración puede reintentar el borrado
sin esperar al barrido; si el proveedor vuelve a fallar, el código sigue
pendiente. El listado los muestra como «Baja pendiente» y, al igual que un
código activo con la ventana cerrada se presenta como vencido, uno pendiente
con la ventana cerrada se presenta ya como anulado. Quedaron fuera los
passcodes que se descartan durante la generación, por colisión de PIN o por
verificación fallida: no tienen fila que un barrido pueda encontrar, pero
nadie recibió esos PIN y la cerradura los vence sola, por lo que sólo se
corrigieron los comentarios del código que prometían lo contrario.

## 4.9 Endurecimiento, cumplimiento y piloto

Antes de continuar con los módulos siguientes se realizó una auditoría del
estado real de la base de datos de desarrollo, contrastando tanto el
archivo de esquema como el historial de migraciones efectivamente aplicado
contra el catálogo de PostgreSQL, en lugar de asumir que ambos coincidían.
La revisión se organizó en torno a las tres propiedades que el propio
esquema declara como reglas de diseño desde sus primeras tareas
(integridad referencial, normalización sin duplicación de la columna de
inquilino, y relaciones expresadas mediante claves foráneas compuestas
cuando una entidad depende de dos entidades acotadas por organización a la
vez) y confirmó que el diseño existente ya las sostenía de forma
consistente: cada clave foránea documentada en comentarios existía
efectivamente en la base, y lo mismo ocurría con las restricciones de
verificación (`CHECK`) que PostgreSQL no permite declarar directamente
desde el esquema de Prisma y que el equipo venía añadiendo a mano en
migraciones puntuales.

La auditoría encontró, sin embargo, un vacío concreto en una de esas
relaciones compuestas: la oferta de un turno liberado a un candidato de
lista de espera (`WaitlistOffer`, P4.5) apuntaba a la entrada de la cola
(`WaitlistEntry`) mediante una clave foránea compuesta que sólo garantizaba
que ambas filas pertenecieran a la misma organización, no que se tratara
del mismo paciente —la oferta guarda su propio identificador de paciente,
de forma independiente al que ya determina la entrada de la cola que
referencia—. En la práctica ambos valores siempre habían coincidido, porque
el adaptador que persiste la oferta deriva los dos de un mismo candidato,
pero esa coincidencia sólo la sostenía el código de la capa de aplicación,
exactamente el tipo de garantía que el resto del esquema ya venía
resolviendo con claves foráneas compuestas de tres columnas en lugar de
confiar en que cada punto de escritura la respete. Se corrigió ampliando el
índice único de destino y la clave foránea a las tres columnas
(organización, identificador de la entrada y paciente), sin necesidad de
tocar la capa de aplicación: al no existir todavía datos reales en ninguna
de las dos tablas, la migración pudo aplicarse sin ningún caso existente
que la nueva restricción fuera a rechazar.

La misma revisión expuso un segundo problema, esta vez en el propio
historial de migraciones y no en el esquema: una migración aplicada
semanas antes había fallado en su primer intento por una particularidad de
PostgreSQL al inferir el tipo de un literal de texto sin anotar
explícitamente, el commit siguiente había corregido esa línea y el
reintento sí se había aplicado con éxito, pero el intento fallido nunca se
marcó como resuelto en el registro interno de Prisma. El efecto práctico
era que cualquier sesión de trabajo nueva sobre el entorno de desarrollo
local se encontraba con el flujo de migraciones bloqueado, exigiendo un
reinicio completo de la base para continuar. Se optó por el mecanismo que
la propia herramienta documenta para esta situación —marcar el intento
fallido como revertido en el registro, sin tocar datos ni esquema— en lugar
de aceptar el reinicio sugerido por defecto, precisamente porque ese
reinicio habría sido una pérdida de estado evitable para resolver un
problema que era de contabilidad interna, no de los datos en sí.

Un tercer hallazgo, de higiene de datos más que de diseño, mostró que el
catálogo de obras sociales —deliberadamente la única entidad del esquema
sin organización propia, por tratarse de un catálogo del mundo real que
cada profesional acepta o no— había acumulado filas de prueba dejadas por
corridas anteriores de la suite de pruebas de integración: al no
pertenecer a ninguna organización, ninguna limpieza de datos que borre en
cascada desde ella llega nunca a alcanzarlo. Las filas de prueba se
eliminaron, y la ausencia de un mecanismo de limpieza para catálogos
globales creados por pruebas de integración quedó registrada como algo a
resolver en una tarea futura, sin que fuera indispensable resolverlo para
cerrar esta auditoría.

Sobre esa base ya auditada se implementó el módulo de seguridad propiamente
dicho (P8.1): revisión y completitud de los guards de autorización en todos
los endpoints, límite de tasa de peticiones en los dos puntos que la
especificación identifica como sensibles a abuso, gestión de secretos por
variable de entorno, y cifrado en reposo del identificador de acceso que la
integración con la cerradura inteligente conserva. La revisión de guards,
recorriendo cada controlador del backend, concluyó que la cobertura
existente ya era completa: cada endpoint administrativo exige el rol
correspondiente, cada endpoint de lectura abierta a más de un rol lo
documenta explícitamente en su propio código con la razón por la que esa
apertura es intencional (por ejemplo, la disponibilidad de un profesional
debe poder consultarla cualquier usuario autenticado del mismo tenant,
porque tanto el flujo de reserva como el futuro chatbot la necesitan), y el
aislamiento entre organizaciones no depende de una comprobación por ruta
sino de una propiedad transversal del acceso a la base de datos: la
extensión de Prisma que ya filtra y sella automáticamente cada consulta por
la organización del token autenticado hace que una fila de otra
organización sea, para cualquier ruta, indistinguible de una fila
inexistente. Por esa razón, el acceso entre organizaciones responde con
"recurso no encontrado" y no con "acceso denegado" en todo el sistema —una
decisión de diseño ya tomada en tareas anteriores y aquí simplemente
verificada y dejada documentada como prueba automatizada única y
representativa, en lugar de una comprobación distinta por cada módulo—,
mientras que el intento de acceder con un rol no autorizado a un endpoint
de otro rol sí responde "prohibido", con el propio mecanismo de
autorización basado en roles.

El límite de tasa de peticiones se implementó con una biblioteca dedicada
del ecosistema del framework, aplicada únicamente sobre los dos puntos que
la especificación nombra como sensibles a abuso —el inicio de sesión, por
la fuerza bruta de contraseñas, y el punto de entrada de mensajes de
WhatsApp, por una posible inundación de peticiones— y no de forma global
sobre el resto de la API, que no tiene ese perfil de riesgo y cuyo tráfico
legítimo (la aplicación móvil del profesional, el propio flujo
conversacional) no debía verse limitado sin necesidad. Cada uno de esos dos
puntos queda regulado por un límite y una ventana de tiempo configurables
por variable de entorno, con los valores por defecto que la propia
especificación fija (diez intentos por minuto para el inicio de sesión,
cien peticiones por segundo para el punto de entrada de WhatsApp). Esa
configurabilidad resultó necesaria por una razón práctica detectada durante
la propia validación de la tarea: la suite de pruebas de extremo a extremo
inicia sesión decenas de veces por archivo de prueba —una vez por cada
combinación de organización y rol que cada escenario necesita—, todas
dentro de la misma ventana de un minuto, de modo que el límite de diez
intentos, aplicado sin distinción, interrumpía pruebas que no tenían
ninguna relación con la funcionalidad de límite de tasa en sí. Se optó por
mantener el valor de la especificación como comportamiento por defecto del
código y elevarlo solo en el entorno de pruebas —tanto en el desarrollo
local como en la integración continua—, dejando una prueba de extremo a
extremo aislada, con su propia instancia de la aplicación y el valor real
restablecido para esa instancia únicamente, que sí ejercita el límite
verdadero de la especificación en ambos puntos.

La gestión de secretos no requirió cambios de fondo, porque las tareas
anteriores ya habían establecido la convención de leer cada credencial
desde una variable de entorno, documentada sin valores reales en el
archivo de ejemplo del repositorio, y de que la aplicación falle al
iniciar si falta alguna. Lo que se agregó fue una verificación automática
de esa propiedad en la integración continua, mediante una herramienta de
detección de secretos de uso extendido en la industria en lugar de una
búsqueda de patrones escrita a mano, que recorre el historial completo de
cambios del repositorio en cada ejecución.

El cifrado en reposo se limitó, de forma deliberada, al identificador
opaco que la integración con la cerradura inteligente conserva para poder
eliminar o verificar un código ya instalado —no al código numérico que la
paciente efectivamente digita en el teclado de la cerradura, que ya estaba
excluido de cualquier registro por una decisión de una tarea anterior, y
cuya ventana de validez es corta por diseño—. Ese identificador es, a
diferencia del código numérico, un valor persistente y reutilizable en la
plataforma de la cerradura, por lo que su exposición ante una fuga que no
sea la del propio disco de la base de datos —por ejemplo, el resultado de
una consulta capturado por un componente de registro o un acceso de
soporte— sí representa una credencial vigente contra una puerta física. Se
cifró con un algoritmo autenticado, de forma transparente para el resto del
código: el único componente que persiste y que vuelve a leer esa columna
descifra y cifra en los dos únicos puntos donde el valor se toca. Los
demás datos que la propia especificación menciona como candidatos al
cifrado a nivel de columna —la fecha de nacimiento y el celular de la
paciente, y las observaciones de la relación entre paciente y
profesional— se dejaron sin cifrar a nivel de aplicación, una decisión
explícita y no una omisión: la especificación permite esa alternativa
cuando la base de datos ya cifra a nivel de disco, que es la protección en
la que este sistema se apoya para esas columnas, de lectura y escritura
frecuente en la operación diaria, a diferencia del identificador de la
cerradura, que solo dos componentes tocan.

Una auditoría de código posterior contra el anteproyecto de tesis y la
propia especificación de requisitos (TASK-190) encontró que la exclusión
del código numérico, aceptada en el párrafo anterior por estar ya fuera de
cualquier registro y por su ventana de validez corta, no cubría en
realidad el mismo riesgo que justificaba cifrar el identificador opaco de
la cerradura: una fuga del resultado de una consulta —no del disco en
sí— expone igual de directamente el PIN que el paciente escribe en el
teclado, y de hecho de forma más inmediata, porque ese código abre la
puerta tal cual, sin necesitar ninguna llamada a la plataforma de la
cerradura como sí requiere el identificador opaco. Se extendió el mismo
mecanismo de cifrado autenticado al PIN, con la misma clave de entorno y
el mismo algoritmo, descifrándolo en los mismos puntos donde ya se leía el
identificador opaco desde la base de datos, de modo que el resto del
sistema —el envío del PIN por WhatsApp al confirmar o reprogramar un
turno, la respuesta HTTP de la apertura ad-hoc— sigue viendo el valor en
claro sin conocer el mecanismo de cifrado. El único efecto colateral de
fondo recayó sobre la verificación de unicidad de PIN entre códigos
activos ya introducida por una tarea anterior (CER 5): al dejar de poder
compararse dos PIN por igualdad directamente en la base de datos —el
mismo vector de inicialización aleatorio en cada escritura que ya impedía
comparar por igualdad el identificador opaco— esa verificación pasó de una
consulta con filtro exacto a traer los candidatos activos cuya ventana de
vigencia se superpone y descifrarlos uno a uno en memoria para compararlos
contra el candidato nuevo, un conjunto que la propia tarea anterior ya
documentaba como pequeño por construcción, dado que una colisión real
ocurre, en promedio, una vez cada novecientas mil generaciones.

El propio módulo de seguridad quedó con un vacío sin cubrir al cerrarse,
señalado como tal en un comentario del código: un token JWT ya emitido
seguía siendo válido hasta su expiración natural aunque la cuenta que lo
recibió se desactivara o cerrara sesión de forma explícita, porque la
verificación de que un profesional sigue activo sólo ocurría al iniciar
sesión, nunca en cada petición posterior. Una tarea de corrección
posterior lo cerró agregando una columna de versión a la fila de la
cuenta, copiada dentro del propio token en el momento de firmarlo y
comparada contra el valor vigente en cada petición autenticada: una
discrepancia se rechaza aunque la firma y la expiración del token sigan
siendo válidas. Dos hechos incrementan esa versión —la desactivación de
un profesional, dentro de la misma transacción que ya escribía su baja
lógica, y un cierre de sesión explícito, nuevo endpoint agregado para la
ocasión— y ambos alcanzan también el caso de una sospecha de compromiso de
credenciales, que no recibió un mecanismo aparte: revocar la cuenta propia
es exactamente esa misma operación, aplicada por quien administra el
sistema en lugar de por la propia usuaria. Se prefirió deliberadamente
esta alternativa, la más simple entre las que el propio pedido de
corrección dejaba abiertas, a un segundo tipo de token de refresco con
almacenamiento propio del lado del servidor, aceptando a cambio el costo
de una consulta adicional a la base por cada petición autenticada —una
relación de compromiso razonable dado el volumen de uso esperado del
piloto—. La verificación corre antes de que exista un contexto de
inquilino abierto, la misma restricción que ya afectaba a las dos
comprobaciones previas del inicio de sesión, así que la búsqueda de la
cuenta por su identificador sigue el mismo patrón ya establecido de leer
sin acotar por organización cuando el propio campo consultado —aquí, la
clave primaria— hace ese acotamiento innecesario.

Sobre esa misma base de seguridad se implementó el segundo módulo de
cumplimiento normativo (P8.2): una política de retención de datos, la
verificación de que el registro de auditoría no guarda contenido del
paciente, y —completado en dos etapas, la segunda a partir de un hallazgo
de una auditoría de código posterior (SEC 8)— cuatro endpoints
administrativos que implementan el derecho de acceso, supresión y
rectificación de los Arts. 14 y 16 de la Ley 25.326, el primero de ellos
por partida doble: sobre el propio registro del paciente y, después, sobre
la traza de auditoría que registra qué se hizo con ese registro. Ni la
especificación de requisitos ni el anteproyecto de la tesis fijan un
plazo concreto de retención para ningún tipo de dato, de modo que los
plazos elegidos —cinco años desde cada entrada de auditoría antes de ser
archivada, y cinco años desde la baja o supresión de un paciente antes de
que la fila sea elegible para archivado— son una decisión de diseño de
este sistema y no un mínimo legal transcripto de una fuente; se
documentaron directamente como comentarios de PostgreSQL sobre las tablas
y columnas que gobiernan, aplicados por una migración escrita a mano,
porque Prisma no ofrece sintaxis propia para declarar ese tipo de
comentario en su archivo de esquema. Ningún trabajo automático de
archivado existe todavía: la política documentada es la que ese trabajo,
cuando se construya, deberá seguir. La verificación de que el registro de
auditoría respeta el principio de guardar solo que un recurso fue tocado,
nunca su contenido, no requirió cambios de código —esa disciplina ya
estaba estable desde tareas anteriores, sostenida por la misma función que
calcula qué campos cambiaron en una edición—, sino dejar esa propiedad
registrada explícitamente como regla documentada tras recorrer cada punto
del código que escribe una entrada de auditoría.

Los cuatro endpoints de derechos del titular se organizaron en un módulo
propio, distinto del módulo de pacientes existente, porque la exportación
de datos necesita leer también los turnos y las solicitudes de receta del
paciente —entidades de otros dominios— y el módulo de turnos ya depende
del módulo de pacientes, de modo que la dependencia inversa hubiera
cerrado un ciclo de importación. El nuevo módulo se ubica por encima de
ambos y lee esas tablas directamente con el cliente de base de datos de
alcance por tenant, sin depender del servicio de turnos, siguiendo el
mismo patrón que ya usa el servicio de disponibilidad para leer feriados y
turnos. Las cuatro operaciones se auditan con nombres de acción propios,
distintos de los que ya usa la edición administrativa ordinaria de un
paciente, de modo que una consulta de cumplimiento pueda distinguir una
solicitud formal de derechos de una edición rutinaria. La supresión no es
un borrado físico —una clave foránea ya existente impide eliminar un
paciente mientras exista alguna entrada de auditoría que lo nombre,
precisamente para que el registro que prueba que la supresión ocurrió
sobreviva a la fila que describe—, sino la misma baja lógica administrativa
que el sistema ya tenía, ampliada para reemplazar el documento, el nombre,
el apellido y todo dato de contacto por un valor que no identifica a
ninguna persona real. Antes de anonimizar se verifica que no existan
turnos futuros reservados o confirmados; si existen, la operación se
rechaza nombrándolos en el mensaje de error, y tanto esa verificación como
la escritura posterior corren bajo el nivel de aislamiento serializable de
la base de datos, para que un turno reservado exactamente entre ambos
pasos no quede huérfano bajo una identidad ya anonimizada. La
rectificación, en cambio, reutiliza el mismo método de edición que ya
usaba el endpoint administrativo ordinario —modificado para aceptar el
nombre de la acción de auditoría como parámetro opcional—, sin duplicar su
manejo de conflictos de documento ni el cálculo de campos cambiados. La
exportación, por su parte, no incluye las observaciones internas del
profesional sobre el paciente: una decisión de una tarea anterior ya había
establecido que ese campo es de uso exclusivo de quien lo escribe, y no se
relajó esa restricción para este caso —una nota clínica interna no es un
dato que el derecho de acceso alcance a exponer por un canal
administrativo—, de modo que la propia estructura de datos que arma la
respuesta del paciente lo excluye por construcción. Finalmente, se
reverificó que el consentimiento informado sigue siendo condición
necesaria para reservar un turno, tal como lo habían implementado tareas
anteriores, sin que esta tarea necesitara modificar esa validación.

Una auditoría de código posterior contra la especificación de requisitos
(SEC 8) encontró que el propio comentario del esquema de la base de datos
que justifica la clave foránea `AuditLog.patientId` —"todo lo que se le
hizo a este paciente"— describía una consulta de cumplimiento que ningún
endpoint respondía realmente: el sistema escribía una entrada de
auditoría por cada acción sobre un paciente desde la primera fase, pero
sólo una consulta directa a la base de datos podía leer esa traza. Se
cerró ese hallazgo agregando un cuarto endpoint al mismo módulo,
`GET /admin/pacientes/:id/auditoria`, que devuelve la traza de auditoría
de un paciente paginada y ordenada de la más reciente a la más antigua,
con el mismo esquema `limit`/`offset` que ya usa el listado de
notificaciones. Es, en los mismos términos que ya aplica la exportación,
el derecho de acceso del Art. 14 —pero sobre la traza de acciones, no
sobre el registro del paciente en sí—, así que se sumó al módulo de
derechos del titular ya existente en lugar de crear uno nuevo, con su
propio nombre de acción de auditoría (`VIEW_PATIENT_AUDIT_LOG`) para que
una consulta de cumplimiento pueda distinguir también quién llegó a
consultar el historial completo de un paciente. La especificación de
requisitos, generada automáticamente por la propia auditoría de código
que encontró el hallazgo, sugería literalmente la ruta
`GET /pacientes/:id/auditoria`, sin el prefijo administrativo; se
descartó ese literal a favor de mantener la ruta bajo
`/admin/pacientes/:id`, junto a exportación, supresión y rectificación,
ya que ese hallazgo estaba explícitamente marcado como pendiente de
validación humana antes de implementarse y las tres rutas hermanas ya
establecían la convención real del sistema para esta clase de endpoint.

El tercer y último módulo de esta fase de endurecimiento (P8.3) consolidó
la suite de tests del sistema completo y su cobertura, cerrando lo que
cada tarea de extremo a extremo de los módulos anteriores había construido
por separado. Medir la cobertura de la capa de servicios usando solo la
suite unitaria dio 76% de líneas y 67% de ramas, por debajo del umbral que
la especificación exige — no por falta de pruebas, sino porque una parte
considerable de esa capa (el servicio de pacientes, el de profesionales,
el de matrículas, el de ausencias, entre otros) se valida exclusivamente
mediante pruebas de extremo a extremo contra PostgreSQL real, nunca con
una prueba unitaria sobre un cliente de base de datos simulado, una
práctica ya establecida en tareas anteriores. Se optó por unificar la
configuración de Jest, antes repartida entre `package.json` y un archivo
aparte para las pruebas de extremo a extremo, en dos proyectos de una
misma configuración, y medir el umbral únicamente al ejecutarlos juntos:
Jest combina de forma nativa la cobertura de todos los proyectos que
corrieron en una misma invocación, sin necesitar ninguna herramienta
externa de fusión. Con ambas suites combinadas la cobertura real resultó
97% de líneas y 83% de ramas, ampliamente por encima del umbral, sin
haber escrito ninguna prueba nueva únicamente para satisfacer un número.
El umbral se restringe a la capa de servicios y excluye a los adaptadores
de integración externa aprovechando una convención de nombres que el
código ya seguía — cada servicio de dominio termina en `.service.ts`, cada
adaptador externo en `.adapter.ts` — en lugar de mantener una lista de
exclusión a mano que pudiera desactualizarse. Se descubrió además, al
configurar el umbral, que el mecanismo de Jest para acotarlo a un
subconjunto de archivos no promedia la cobertura del conjunto sino que
exige que cada archivo individual la supere por separado, un
comportamiento distinto al que la documentación de la herramienta sugiere
a primera lectura; se resolvió sin esa clave especial, ya que restringir
de antemano qué archivos se miden hizo que el umbral general operara, de
hecho, como el promedio agregado buscado sobre exactamente esa capa. El
resto de la tarea fue de verificación, no de escritura: se confirmó que
el aislamiento entre organizaciones ya está probado en capas distintas y
complementarias (el mecanismo mismo, el caso literal de un paciente de una
organización inaccesible con el token de otra, el motor de turnos y lista
de espera, y el webhook de WhatsApp cuando dos organizaciones comparten
número), y que las pruebas de seguridad básicas — sin token, con rol
equivocado, límite de tasa sobre el inicio de sesión — ya existían de la
tarea de seguridad anterior, dejando documentado en un solo lugar cuál
prueba cubre cada caso en lugar de duplicar cobertura ya existente. La
integración continua quedó con un paso adicional que ejecuta la suite
combinada con cobertura después de las corridas ya existentes de pruebas
unitarias y de extremo a extremo — la suite de extremo a extremo corre así
dos veces por ejecución, una decisión deliberada para mantener una señal
de fallo rápida y sin instrumentar separada de la corrida, más lenta, que
mide cobertura.

El cuarto y último módulo implementado de esta fase (P8.4) empaquetó el
backend en una imagen Docker de dos etapas y un `docker-compose` de
producción distinto del ya existente para desarrollo local —que solo
levanta la base de datos, para no forzar una reconstrucción de imagen en
cada guardado del ciclo de edición diario—, junto con una guía de
despliegue paso a paso pensada para un tercero sin conocimiento previo del
código. La primera etapa de la imagen instala el proyecto completo,
incluidas sus dependencias de desarrollo —necesarias porque tanto el
compilador de TypeScript como el cliente de línea de comandos de Prisma lo
son—, genera el cliente de Prisma y compila el proyecto, para luego podar
esas dependencias de desarrollo sin perder el cliente ya generado, que
vive dentro de una dependencia de producción a la que esa poda no alcanza;
la segunda etapa parte de una imagen limpia y copia únicamente ese
resultado ya podado, corriendo con un usuario sin privilegios de
administrador en lugar del que la imagen base usa por defecto. Validar ese
flujo de punta a punta contra Docker real, en lugar de asumir que una
compilación sin errores bastaba, expuso un defecto preexistente en el
proyecto: la raíz de la compilación de TypeScript nunca había quedado
fijada explícitamente, de modo que el compilador —al encontrar, además del
código fuente, un script suelto fuera de esa carpeta que ya se ejecuta por
su cuenta con otra herramienta— calculaba esa raíz como el directorio del
proyecto entero, y el archivo de entrada de la aplicación terminaba
compilado un nivel más adentro de lo que el propio comando de arranque de
producción, ya existente desde las primeras tareas del backend, esperaba
encontrar. Nadie lo había detectado hasta ahora porque ese comando nunca
se había ejecutado de punta a punta contra el resultado real de una
compilación de producción; se corrigió fijando esa raíz y excluyendo de
esa compilación en particular al script suelto, sin afectarlo. El
`docker-compose` de producción declara tres servicios —base de datos, un
contenedor de una sola ejecución que aplica las migraciones de Prisma
antes de que el backend arranque, y el backend mismo, el único que expone
un puerto al host— sobre una red interna y un volumen persistente, y
ninguna variable de entorno que el propio código ya trata como obligatoria
recibe un valor de respaldo en ese archivo: si falta alguna en el servidor
de destino, el stack se niega a arrancar nombrándola, en lugar de partir
con un secreto vacío. Las credenciales de la cerradura inteligente
deliberadamente no aparecen entre esas variables, ni siquiera como
ejemplo, porque una decisión de arquitectura ya tomada en una tarea muy
anterior las trata como propias de cada organización y las lee de la base
de datos, no del entorno del proceso — agregarlas aquí hubiera contradicho
esa decisión sin necesidad. Por último, la estrategia de backup de la base
de datos quedó documentada, no implementada, siguiendo el propio alcance
de la tarea y la nota ya dejada en la tarea de retención de datos anterior
de que un trabajo de archivado automático todavía no existe: la guía
describe una copia en frío del volumen y un volcado lógico periódico en
caliente, ejecutables a mano o por una tarea programada del sistema
operativo del servidor, sin agregar ningún servicio nuevo al stack.

El quinto y último módulo de esta fase (P8.5) cierra la implementación
funcional del sistema con dos entregables previos a la validación con la
clínica: un script de siembra de datos realistas para el entorno de
piloto y un checklist de marcha blanca para recorrer junto con el
responsable de la clínica antes de operar con datos reales. El script de
siembra de piloto crea una organización propia, separada de la
organización de desarrollo que el script de siembra original ya crea,
reutilizando de esa función todo lo que ya resolvía —organización,
administrador, usuario de sistema, especialidades, catálogo de obras
sociales, configuración de reglas de negocio del tenant, plantel de
profesionales con sus matrículas y horarios de atención— y agregando
sobre esa base únicamente lo que faltaba: pacientes con vínculos
paciente-profesional de distinto tipo y prioridad y consentimiento ya
aceptado, un calendario de feriados nacionales y provinciales, turnos que
cubren los cuatro estados posibles distribuidos en la semana siguiente a
la carga, una lista de espera, preguntas frecuentes para el chatbot y un
código de acceso activo para el turno confirmado del día siguiente. El
script sigue el mismo criterio de convergencia —actualizar o insertar
según una clave natural cuando el esquema ya ofrece una, o según un
identificador determinístico derivado de un espacio de nombres propio
cuando no la hay— que el script de siembra original ya establecía, de
modo que ejecutarlo más de una vez converge siempre al mismo estado en
lugar de duplicar filas; ese espacio de nombres debió parametrizarse por
organización de destino durante la propia escritura de la prueba de
extremo a extremo del script, tras un primer diseño que lo dejaba fijo a
nivel de módulo y que una organización de prueba descartable exponía como
una colisión de identificadores con la organización de piloto real —el
mismo defecto que la parametrización por organización ya prevenía para
el profesional, la matrícula y el horario de atención heredados de la
función reutilizada. El código de acceso sembrado se escribe
directamente contra la base de datos en lugar de a través del servicio de
dominio que genera códigos en el flujo real, ya que ese servicio depende
de un adaptador de cerradura inteligente y de configuración por tenant
resueltos por inyección de dependencias, contenedor que un script
ejecutado fuera de la aplicación no tiene — reutiliza, en cambio, las
mismas constantes de ventana de validez y la misma función de cifrado de
campo que ese servicio ya usa, para que la fila resultante tenga la misma
forma que la que el flujo real habría producido.

El checklist de marcha blanca traduce las categorías funcional, de
seguridad y de cumplimiento que pide la SRS, agregando una cuarta de
integración —las dos integraciones externas del sistema sólo pueden
validarse contra credenciales y hardware reales, nunca contra la
integración continua—, con dieciocho ítems verificables a mano contra el
conjunto de datos de piloto y una constancia de aceptación con espacio de
firma para el responsable de la clínica y para el responsable técnico.
Ambos entregables se verificaron de punta a punta: el script se ejecutó
dos veces seguidas contra una base de datos real, confirmando que la
segunda ejecución no altera ni duplica lo que la primera ya había creado,
y cada endpoint que el checklist nombra se confirmó existente en el
código antes de incorporarlo al documento.

Una revisión posterior del propio punto de entrada de la aplicación
encontró un vacío que P8.1 no había cubierto: `main.ts` sólo configuraba el
pipe de validación global y llamaba a `app.listen`, sin ninguna cabecera de
seguridad HTTP propia ni una política CORS explícita, dependiendo por
completo de los valores por defecto de Express/Nest. Se cerró agregando
`helmet`, montado antes que cualquier otra configuración, y una lista
blanca explícita de orígenes permitidos para CORS, leída de una variable de
entorno nueva en lugar del valor por defecto permisivo —decisión obligada y
no meramente prudente, dado que cada ruta de la API ya viaja con un JWT en
la cabecera de autorización, y un origen sin restricción podría leer una
respuesta autenticada desde cualquier script de terceros—. La variable de
entorno que la configura es obligatoria al arrancar, con el mismo patrón de
"fallar rápido" que ya
usan el secreto de los tokens o la clave de cifrado en reposo, y su propio
validador rechaza explícitamente el comodín aunque aparezca mezclado con
orígenes reales, para que una lista blanca permisiva sea estructuralmente
imposible en lugar de sólo desalentada por convención. Un origen no
permitido no se responde con un error explícito sino, simplemente, sin la
cabecera que autoriza al navegador a exponerle la respuesta al script que
la pidió —CORS es, en última instancia, un mecanismo que aplica el
navegador y no el servidor, y la petición en sí se sigue completando
normalmente contra el backend—, réplica deliberada de ese mismo
comportamiento en lugar de, por ejemplo, cortar la petición con un error
propio. Tanto el montaje de las cabeceras como la política CORS se
extrajeron a una función propia, separada del punto de entrada, para que la
prueba de extremo a extremo dedicada pudiera aplicar exactamente esa misma
configuración a su propia instancia aislada de la aplicación —el resto de
las pruebas del proyecto arman su instancia directamente sobre el módulo
raíz, sin pasar por el arranque real, así que sin esa extracción la única
forma de probarlo habría sido reconstruir la configuración a mano dentro
del archivo de prueba, con el riesgo de que ambas copias divergieran
silenciosamente. Queda como puerta abierta, fuera del alcance de esta
tarea, que la lista de orígenes es hoy global por despliegue y no por
organización: si en el futuro cada tenant necesita su propio dominio de
frontend, la función de origen que decide qué se permite es el punto de
extensión natural para resolverla por organización en lugar de una única
lista fija.

Una segunda revisión del mismo punto de entrada cerró la mitad restante
de esa misma corrección: el pipe de validación global declaraba
`whitelist: true`, que descarta en silencio cualquier campo que el DTO de
la ruta no declare, pero no `forbidNonWhitelisted: true`, que lo rechaza
en lugar de descartarlo. Con la configuración anterior, un campo sobrante
en el cuerpo de una petición desaparecía sin que quien la envió recibiera
ninguna señal de que fue ignorado; se cerró agregando esa opción, de modo
que ahora la petición completa se rechaza con un error 400 que nombra el
campo no declarado. La construcción del pipe se extrajo a una función
propia, reutilizada tanto por el arranque real de la aplicación como por
cada una de las treinta instancias de aplicación que arman los propios
tests de extremo a extremo —hasta ese momento, cada archivo de prueba
construía su propia copia textual del mismo pipe—, exactamente el mismo
criterio de "un único lugar, reutilizado en todas partes" que ya había
motivado extraer el montaje de helmet y CORS por separado. Revisar la
suite completa antes de asumir compatibilidad hacia atrás expuso una
prueba que dependía a propósito del comportamiento anterior: verificaba
que un campo no declarado, enviado deliberadamente junto a una edición
válida, no llegaba a persistirse porque el pipe lo descartaba en silencio.
Se corrigió para reflejar el comportamiento correcto —la petición entera
se rechaza, y esa misma ausencia de persistencia ahora es consecuencia del
rechazo, no del descarte silencioso—, y se agregó una prueba nueva contra
una ruta pública real que prueba el rechazo 400 de un campo sobrante junto
a un caso de control que sólo envía los campos declarados, para distinguir
el rechazo del campo puntual de un rechazo de la ruta completa.

Una auditoría posterior contra el anteproyecto de tesis y la propia
especificación de requisitos encontró que el límite de diez intentos por
IP por minuto sobre el inicio de sesión, ya implementado y probado de
punta a punta, dejaba de cumplir su propósito exactamente en la topología
de despliegue que el propio proyecto documenta. El mecanismo de límite de
tasa identifica al cliente por `req.ip`, y Express sólo resuelve esa
dirección a partir de las cabeceras que un proxy inverso reenvía —como
`X-Forwarded-For`— cuando se le indica explícitamente cuántos saltos de
proxy confiar; sin esa configuración, `req.ip` es siempre la dirección del
socket que conecta directamente con el proceso de Node, que detrás de
Nginx o Caddy es el propio proxy, no el cliente real. El efecto práctico
era que el límite por IP se convertía, en producción, en un límite
compartido por toda la clínica: un único cliente malicioso podía agotar
el contador con diez peticiones y dejar sin acceso al login a cualquier
usuario legítimo detrás del mismo proxy, precisamente el escenario de
denegación de servicio trivial que el propio límite existía para evitar.
Se corrigió agregando la configuración de confianza de proxy de Express en
el mismo punto de entrada donde ya se montaban las cabeceras de seguridad
y la política CORS, con un número de saltos configurable por variable de
entorno y no un valor fijo, para que un despliegue sin proxy —el caso
minoritario que la propia guía de despliegue nombra como excepción, una
prueba interna contra el contenedor directamente— pueda desactivarlo sin
tocar código; el valor por defecto asume, en cambio, exactamente un salto,
reflejando que la topología recomendada y ya documentada pone siempre un
único proxy inverso delante del backend, de modo que el caso común no
requiere ninguna configuración adicional. Siguiendo el mismo criterio de
"fallar rápido ante una configuración inválida" que ya regía el validador
de la lista blanca de CORS, un valor no entero o negativo de esa variable
se rechaza en el arranque en lugar de degradarse en silencio a un
comportamiento inseguro. La prueba de extremo a extremo de límite de tasa
ya existente se extendió para enviar dos direcciones distintas por
`X-Forwarded-For` contra el mismo endpoint y confirmar que cada una agota
su propio contador sin afectar a la otra —confirmada primero en rojo al
retirar deliberadamente la configuración de confianza de proxy, y luego en
verde con la corrección aplicada, para probar que la prueba efectivamente
detecta la ausencia del fix y no sólo que pasa por casualidad—, en vez de
verificar el mecanismo de Express de forma aislada: la misma razón por la
que las cabeceras de seguridad y la política CORS ya se probaban montando
la función real de arranque sobre una instancia de aplicación aislada, no
una reconstrucción manual de su configuración. Al tocar el mismo archivo
de variables de entorno de despliegue se encontró, además, un defecto
preexistente no relacionado: la lista blanca de CORS nunca se declaraba
ahí, a pesar de ser obligatoria al arrancar desde que se introdujo —un
despliegue real que hubiera seguido únicamente ese archivo habría fallado
al iniciar el servicio de backend—, corregido junto con esta tarea por
tratarse del mismo bloque de configuración.

Una última auditoría de la misma tanda del 28 de agosto de 2026 encontró
que una notificación in-app dirigida al profesional seguía en inglés,
inconsistencia menor pero real frente al resto de los textos que el
sistema le muestra a un usuario de habla hispana. El motor de plantillas
configurable por tenant ya cubría, desde una tarea anterior, el aviso de
cancelación de turno y el de reasignación desde lista de espera al
profesional, ambos migrados desde texto armado a mano en inglés a esa
misma infraestructura; la notificación de una solicitud de receta pendiente
había quedado afuera de esa migración, citando además el identificador
interno del paciente en lugar de su nombre. Se cerró agregando una cuarta
clave al mismo catálogo de plantillas, con el mismo sufijo que distingue un
aviso profesional-facing de una confirmación dirigida al paciente aunque
ambos describan el mismo hecho de negocio, y renderizando el mensaje a
través del motor existente en lugar de interpolar una cadena a mano. Como
era la tercera vez que el sistema necesitaba resolver el nombre de pila de
un paciente para una plantilla —las dos tareas anteriores ya lo hacían,
cada una con su propia copia idéntica de la misma consulta— se aprovechó la
oportunidad para extraer esa lógica a una única función compartida en lugar
de escribir una tercera copia, dejando un solo lugar del que depender si el
criterio de qué mostrar como nombre de un paciente cambia en el futuro.
