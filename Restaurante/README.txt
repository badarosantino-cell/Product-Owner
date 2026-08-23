===============================================================================
QUICKBITE — DOCUMENTACIÓN DE PROYECTO
Gestión ágil de producto sobre un tablero Jira Scrum
===============================================================================


QUÉ ES ESTE REPOSITORIO
-------------------------------------------------------------------------------

Este repositorio contiene la documentación completa de QuickBite, un proyecto
Scrum gestionado en Jira desde el rol de Product Owner. El entregable principal
es un documento de 54 páginas que reconstruye el proyecto de punta a punta: la
visión del producto, las épicas, el backlog, las historias de usuario con sus
criterios de aceptación, la ejecución de los tres sprints, las métricas del
tablero y las lecciones aprendidas.

No es la documentación técnica de un software. Es la documentación del proceso
de producto: qué se decidió construir, en qué orden, con qué criterio, y qué
pasó cuando se ejecutó.


EL PRODUCTO: QUICKBITE
-------------------------------------------------------------------------------

QuickBite es una aplicación de pedidos de delivery pensada para que un
restaurante venda directamente a sus clientes, sin intermediar por un agregador.

El problema que ataca es concreto. Hoy el delivery se reparte entre dos canales:
los agregadores, que traen volumen pero cobran entre 20 % y 30 % de comisión y
se quedan con el dato del cliente; y el canal propio del restaurante —teléfono,
WhatsApp, un formulario— que conserva el margen pero funciona a fuerza de
trabajo manual y errores de transcripción.

QuickBite se ubica en el segundo canal y lo profesionaliza: es la app de pedidos
del restaurante, con su marca y su menú, donde el comensal pide sin que el local
tenga que ceder comisión ni perder de vista quién le compra.

El recorrido del usuario se dividió en cinco épicas, una por cada paso del flujo:

    1. Registro y acceso          -> crear cuenta e iniciar sesión
    2. Restaurantes y menú        -> descubrir dónde pedir y qué hay
    3. Carrito                    -> armar y editar el pedido
    4. Checkout y pedido          -> dirección, resumen y confirmación
    5. Seguimiento del pedido     -> de "en preparación" a "entregado"

Esa decisión —organizar por recorrido del usuario y no por capa técnica— es la
que permite que al cerrar cada sprint exista un tramo del producto que alguien
puede usar de punta a punta.


NÚMEROS DEL PROYECTO
-------------------------------------------------------------------------------

    Work items totales .................. 21  (5 épicas + 16 historias)
    Completados (Done) .................. 15
    Pendientes (To Do) ..................  6  -> 11 story points en backlog
    Sprints ejecutados ..................  3
    Velocity por sprint ................. 8 -> 9 -> 11 story points
    Story points estimados .............. 39
    Prioridad High / Medium ............. 14 / 7

Estado funcional: QuickBite ya puede tomar un pedido completo —registro, menú,
carrito, dirección y confirmación— pero todavía no puede informarle al usuario
qué pasó con él después de confirmarlo. Toda la épica de Seguimiento sigue en el
backlog. Con la velocity actual, el proyecto está a poco más de un sprint de
estar funcionalmente completo.


QUÉ CONTIENE EL DOCUMENTO
-------------------------------------------------------------------------------

    Resumen ejecutivo
    1. Contexto y visión del producto
    2. Arquitectura ágil del proyecto (épicas, matriz épica/sprint, backlog)
    3. Historias de usuario y estimación (criterios de aceptación, DoR y DoD)
    4. Ejecución por sprints (tableros Kanban, resultados, retrospectivas)
    5. Backlog futuro (MoSCoW, RICE, roadmap)
    6. Métricas y dashboards (created vs. resolved, estado, prioridad, velocity)
    7. Conceptos ágiles aplicados
    8. Reflexión y lecciones aprendidas
    Apéndices: glosario, plantillas y capturas originales del tablero

Incluye índice automático, índice de tablas (40) e índice de figuras (14),
gráficos generados a partir de los datos reales del dashboard y notas al pie con
las definiciones metodológicas.


POR QUÉ ES IMPORTANTE
-------------------------------------------------------------------------------

1. Documenta decisiones, no solo resultados.

   Un tablero de Jira muestra qué se hizo. No muestra por qué se hizo en ese
   orden, qué alternativa se descartó ni qué se resignó en el camino. Este
   documento registra las cuatro decisiones de Product Owner que dieron forma al
   proyecto, cada una con su contexto, su alternativa descartada y su resultado.
   Esa es la información que se pierde primero y la que más cuesta reconstruir
   seis meses después.

2. Muestra el criterio detrás de la priorización.

   El backlog pendiente se prioriza con dos métodos —MoSCoW y RICE— y el
   documento explica dónde coinciden, dónde no, y con cuál quedarse en cada
   caso. Priorizar no es ordenar una lista: es hacer explícitos los supuestos
   que llevaron a ese orden, para poder revisarlos cuando cambien.

3. Lee las métricas en lugar de mostrarlas.

   Cada gráfico va acompañado de qué mide, qué muestra en este proyecto y qué
   decisión habilita. Un gráfico sin interpretación es un adorno. La lectura
   crítica incluye señalar dónde el propio dashboard engaña: el gráfico de
   estado informa 71 % de avance cuando el avance real en historias es 62 %.

4. Sirve como material de estudio de Scrum aplicado.

   El capítulo 7 explica los conceptos —el tablero Kanban dentro de Scrum, los
   story points y la estimación relativa, las ceremonias, el refinamiento— y
   muestra en cada caso su evidencia concreta en el tablero de QuickBite. No es
   teoría suelta: es teoría contrastada contra un proyecto inspeccionable.

5. Es reutilizable.

   La estructura, las plantillas de historia y de retrospectiva, la Definition
   of Ready y la Definition of Done funcionan como punto de partida para
   documentar cualquier otro proyecto ágil.


HALLAZGOS QUE SALIERON DEL ANÁLISIS
-------------------------------------------------------------------------------

Documentar en serio obliga a cruzar números, y ese cruce encontró seis cosas que
el tablero no mostraba a simple vista:

    - Las cinco épicas figuran como Done, incluida una que no tiene ninguna
      historia entregada. El dashboard sobreestima el avance del proyecto.
    - La historia QB-11 está en el backlog sin épica padre y sin estimación:
      no cumple la Definition of Ready y es trabajo invisible.
    - Dos de los tres sprints no tienen fechas cargadas, con lo cual no se puede
      medir duración real, lead time, cycle time ni construir un burndown.
    - El Sprint 2 duró cuatro semanas, el doble de la cadencia nominal.
    - La columna In Review nunca se usó en ninguna de las capturas disponibles.
    - El 67 % de los work items está marcado como High y ninguno como Low: una
      escala que no discrimina deja de servir para ordenar.

Cada hallazgo tiene una acción de mejora asociada, con responsable y sprint
objetivo, en el capítulo 8.


ORIGEN DE LOS DATOS
-------------------------------------------------------------------------------

El documento distingue explícitamente tres capas de contenido, y lo aclara en su
primera página:

    DATO DE JIRA      Títulos de historia, story points, prioridades, estados,
                      fechas de sprint, objetivo del Sprint 2 y los criterios de
                      aceptación de QB-13. Transcripción literal de las capturas.

    RECONSTRUCCIÓN    Identificadores que no eran legibles en las capturas,
                      inferidos por continuidad de la numeración QB-1 a QB-21.
                      Aparecen entre corchetes, por ejemplo [QB-5].

    ANÁLISIS          Contexto de negocio, visión, valor de las épicas, criterios
                      de aceptación de las historias sin documentar, priorización
                      RICE, retrospectivas y acciones de mejora. Redactado a
                      partir de los datos disponibles.

QuickBite es un proyecto Scrum simulado, construido como ejercicio de gestión
ágil de producto. Los datos del tablero son reales dentro de esa simulación; el
contexto de negocio es la propuesta que les da sentido.


CONTENIDO DEL REPOSITORIO
-------------------------------------------------------------------------------

    QuickBite_Documentacion_Proyecto.docx    Documento principal, 54 páginas
    README.txt                               Este archivo


CÓMO LEERLO
-------------------------------------------------------------------------------

Al abrir el .docx, Word puede ofrecer actualizar los campos: aceptar recalcula
el índice y la numeración de tablas y figuras. Si se declina, el documento igual
muestra el índice completo con los números de página ya resueltos.

Para una lectura rápida, el Resumen ejecutivo y el capítulo 8 (Reflexión y
lecciones aprendidas) concentran lo esencial en unas pocas páginas.

===============================================================================
