---
titulo: "Procesos y sistemas: BPM, BPMN y la automatización"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 06 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Procesos y sistemas: BPM, BPMN y la automatización

*El martes 9 de noviembre de 2027, Lorena Vidal, la analista de procesos del equipo de TI de Alimentos Ejemplo, se sienta dos horas con Sebastián Prieto y cuatro compradores y dibuja en una pared el proceso de compras. En el papel hay seis pasos; en la pared aparecen once. Este capítulo explica qué es un proceso, cómo se modela con BPMN, qué es la gestión por procesos, qué hacen los motores de flujo y la automatización robótica, cuándo conviene cada una y por qué primero se entiende el proceso y después se automatiza.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html.

Es el martes 9 de noviembre de 2027, y **Lorena Vidal** ha pedido la sala grande. Es la analista de procesos y arquitectura del equipo de TI (tecnologías de la información) de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados de un país latinoamericano. Cuatro días antes, el inventario cerró en 58 aplicaciones. **Ricardo Sandoval**, el jefe de TI, le explicó el siguiente paso: «Ya sabemos qué sistemas hay. Ahora hay que ver qué procesos sostienen. Empieza por compras: el 12 de octubre el director aprobó ampliar el asistente de cotizaciones a los 20 compradores, y antes de meterlo a todos hay que saber en qué proceso lo estamos metiendo».

En la sala están **Sebastián Prieto**, el gerente de compras y dueño del proceso, y cuatro compradores. Lorena pega un rollo de papel en la pared y reparte notas adhesivas de dos colores. El proceso está escrito en el manual de compras, y son seis pasos: solicitud, cotizaciones, evaluación de proveedores, orden de compra, recepción y pago. Les pide que cada uno cuente **lo que hizo ayer**, no lo que dice el manual. Dos horas después, la pared tiene once notas. Las cinco que no estaban en el manual son las más interesantes: las cotizaciones llegan por correo y se pegan a mano en `cotizaciones_compras.xlsx`; Sebastián aprueba las órdenes grandes por correo o por chat y el registro en el ERP (*Enterprise Resource Planning*, el sistema integrado de la empresa) se hace después; si un comprador está de vacaciones, nadie toma sus solicitudes; las solicitudes urgentes se saltan la evaluación; y los reclamos por mercadería recibida incompleta se resuelven por teléfono, sin dejar rastro.

Todos los datos del curso son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar. Este capítulo sigue lo que Lorena hizo con esa pared.

## Qué es un proceso: entradas, actividades, salidas, dueño y cliente

> **Imagínalo así.** Una receta de cocina es un proceso: tiene ingredientes que entran (huevos, harina), pasos que se hacen en cierto orden (mezclar, hornear), un resultado que sale (un pastel), alguien que se hace cargo de que salga bien (el cocinero) y alguien que se lo come (el cliente). Si la receta se escribe distinta en el libro que en la cocina, el pastel sale como en la cocina, no como en el libro.

Un **proceso** (*business process*) es un conjunto de actividades relacionadas que, a partir de unas entradas, produce un resultado de valor para un cliente. Cinco elementos lo describen:

- **Entradas** (*inputs*): lo que necesita para empezar: una solicitud de materiales, datos, dinero, un pedido.
- **Actividades** (*activities*): los pasos que transforman las entradas, hechos por personas, por sistemas o por ambos.
- **Salidas** (*outputs*): lo que entrega: una orden de compra, una factura, un producto despachado.
- **Dueño del proceso** (*process owner*): la persona que responde por su resultado de punta a punta, tenga o no autoridad sobre cada paso.
- **Cliente del proceso** (*customer*): quien recibe la salida y juzga si está bien. Puede ser externo (un supermercado) o interno (la planta que espera la materia prima).

Una herramienta muy usada para describir un proceso en una página es el **SIPOC** (*Suppliers, Inputs, Process, Outputs, Customers*), que viene de la mejora de calidad (Six Sigma): proveedores, entradas, proceso, salidas y clientes. Para el proceso de compras, el SIPOC dice que los proveedores son las áreas que necesitan materiales y los proveedores externos; las entradas, la solicitud de compra y el presupuesto; el proceso, los seis pasos; la salida, el material recibido y pagado; y los clientes, la planta y las áreas que lo pidieron. El dueño es Sebastián Prieto.

*Diagrama: **Un proceso en una página: el SIPOC de compras.** Cinco columnas de izquierda a derecha: proveedores (las áreas que piden y los proveedores externos), entradas (solicitud de compra, presupuesto aprobado, catálogo de productos), proceso (los seis pasos en una fila: solicitud, cotizaciones, evaluación de proveedores, orden de compra, recepción y pago), salidas (material recibido, factura pagada, orden registrada en el ERP) y clientes (la planta y las áreas solicitantes). Encima de la fila del proceso, un recuadro con el dueño: Sebastián Prieto. Debajo, una franja con las medidas del proceso: 400 solicitudes al mes, 20 compradores. Para leerla, sigue la flecha larga y fíjate que el cliente es el que decide si el proceso funcionó.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html#06-diagrama-1))

Hay cuatro ideas que conviene tener claras antes de dibujar nada:

1. **Un proceso cruza áreas.** Compras involucra a quien pide, al comprador, a quien aprueba, al almacén y a finanzas. Por eso los organigramas no los muestran: un organigrama dibuja quién manda, y un proceso dibuja cómo fluye el trabajo.
2. **Hay un proceso «como debería ser», otro «como está escrito» y otro «como se hace».** La pared de Lorena sirvió para ver el tercero. El mayor valor de modelar está en la distancia entre los tres.
3. **El proceso es lo que se repite.** Si cada caso es distinto, es un proyecto. Un proceso se puede medir porque se repite: 400 solicitudes al mes.
4. **Un sistema soporta un proceso, no lo reemplaza.** El ERP guarda la orden de compra; el proceso incluye también la conversación por correo con el proveedor, la decisión de Sebastián y la revisión de la mercadería. Un sistema que solo mira su pantalla ve la mitad.

## BPMN: eventos, tareas, compuertas y carriles

> **Imagínalo así.** Los planos de una casa se dibujan con símbolos que cualquier arquitecto, constructor o electricista entiende: una puerta es un arco, una ventana una línea doble, un enchufe un círculo con rayas. Sin ese lenguaje común, cada dibujo se parece a un cuadro distinto y nadie se pone de acuerdo. BPMN hace lo mismo con los procesos: unos pocos símbolos que cualquiera, de compras, de finanzas o de TI, lee de la misma manera.

**BPMN** (*Business Process Model and Notation*, modelo y notación de procesos de negocio) es la notación gráfica estándar para dibujar procesos. La mantiene el *Object Management Group* (OMG), una organización internacional de estándares de software, que publicó la versión 2.0 en 2011; en 2013 la adoptó también la ISO como ISO/IEC 19510. Tiene un sitio informativo en [bpmn.org](https://www.bpmn.org/). Su ventaja es que el mismo dibujo lo entienden las personas de negocio y lo pueden **ejecutar** los programas, como se verá más adelante. Se aprende con cinco familias de símbolos:

- **Eventos** (*events*), círculos: algo que ocurre. Un círculo de línea fina es el **inicio**; uno de línea gruesa, el **fin**; uno de doble línea, un evento **intermedio**, como esperar un mensaje o un plazo. Dentro pueden llevar un sobre (mensaje) o un reloj (tiempo).
- **Tareas** (*tasks*), rectángulos de esquinas redondeadas: una actividad que alguien o algo hace. Llevan un verbo en infinitivo y un objeto: «Evaluar proveedores». Pueden ser tareas de una persona, de un sistema o manuales.
- **Compuertas** (*gateways*), rombos: lugares donde el camino se divide o se junta. La más usada es la **exclusiva** (con una X): se elige un solo camino según una condición, por ejemplo «¿el monto supera US$5.000?». La **paralela** (con un +) abre varios caminos a la vez, y la **inclusiva** (con un círculo) permite uno o varios.
- **Flujos** (*flows*), flechas: la de línea continua es el **flujo de secuencia** (qué sigue a qué); la de línea punteada es el **flujo de mensaje** (una comunicación entre participantes distintos, como el pedido de cotización a un proveedor).
- **Piscinas y carriles** (*pools* and *lanes*): una **piscina** representa a un participante (la empresa, un proveedor) y los **carriles** la dividen por rol o área (solicitante, comprador, aprobador). El carril responde a la pregunta «¿quién lo hace?».

*Diagrama: **Los símbolos de BPMN que se usan en el 90 % de los dibujos.** Cuatro bloques de leyenda. Eventos: un círculo de línea fina (inicio), uno de línea gruesa (fin), uno doble (intermedio) y dos con símbolo dentro, un sobre (mensaje) y un reloj (plazo). Tareas: un rectángulo redondeado con un verbo («Evaluar proveedores») y una variante con un ícono de persona (tarea de usuario) y otra con un engranaje (tarea de servicio). Compuertas: tres rombos, exclusiva (X), paralela (+) e inclusiva (O), con la pregunta «¿monto mayor a US$5.000?» y sus dos salidas rotuladas Sí y No. Flujos y carriles: una flecha continua (secuencia), una punteada (mensaje) y una piscina con dos carriles rotulados. Para leerla, úsala como acordeón la primera vez que dibujes un proceso.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html#06-diagrama-2))

Cuatro reglas de buen estilo, que Lorena repite en cada taller:

1. **Un solo inicio y un fin claro** (o varios, si hay resultados distintos, como «orden aprobada» y «solicitud rechazada»).
2. **La tarea lleva un verbo y un objeto**: «Aprobar orden», no «Aprobación».
3. **Cada compuerta lleva su pregunta, y cada salida su respuesta** («Sí», «No», «Más de US$5.000»).
4. **El diagrama cabe en una página.** Si no cabe, hay subprocesos: un recuadro con un «+» abajo que esconde otro diagrama. Un modelo que no se puede leer de un vistazo no lo lee nadie.

### Práctica (en el navegador): Dibuja un proceso de tu área en BPMN con una herramienta gratuita

Abre [demo.bpmn.io](https://demo.bpmn.io/), el modelador BPMN gratuito del proyecto bpmn.io, que corre en tu navegador, sin registro y sin instalar nada. Lo que dibujes se queda en tu navegador y no sale de tu computador. Elige un proceso real y corto de tu área, de 6 a 10 pasos: por ejemplo, «aprobar una solicitud de vacaciones», «responder un reclamo» o «cerrar el mes».

1. Al abrir, la página ofrece «Open or create a BPMN diagram» (abrir o crear un diagrama BPMN). Elige la opción de crear un diagrama nuevo: ya trae un evento de inicio en el lienzo.
2. Con la **paleta** de la izquierda puedes arrastrar más elementos. Selecciona el círculo de inicio que ya está en el lienzo: al hacerlo aparece un menú contextual: el rectángulo redondeado agrega una tarea ya conectada. Haz clic sobre cada tarea y escribe su nombre con verbo y objeto.
3. Agrega una **compuerta**: en el menú contextual, el rombo. Escribe en ella la pregunta, y dos tareas o finales con las respuestas sobre cada flecha.
4. Agrega **carriles**: primero arrastra de la paleta una piscina (*pool/participant*, «Create pool/participant») y ponle un nombre. Después selecciónala y, en su menú contextual, elige «Add lane above» (agregar un carril arriba), «Add lane below» (abajo) o «Divide into two lanes» (dividirla en dos carriles), y ponles nombre por rol (por ejemplo «Solicitante» y «Jefe»). La llave inglesa («Change type») solo cambia el tipo de un elemento. Arrastra cada tarea al carril de quien la hace.
5. Cierra con un evento de fin. Si tu proceso tiene más de un resultado, usa más de un fin.
6. Al final, abajo a la izquierda de la página hay botones de descarga: uno guarda el diagrama como archivo `.bpmn` y otro como imagen SVG. Descarga el segundo si quieres conservarlo.

**Qué observar:** si cada tarea tiene verbo y objeto, si cada compuerta tiene su pregunta y sus respuestas, y si todas las tareas caben en el carril de la persona que de verdad las hace. Cuenta además cuántos pasos dibujaste y cuántos habrías escrito en un manual: los pasos extra, las excepciones y los «esto lo hace Pedro por costumbre» son los hallazgos. Si una tarea no cabe en ningún carril, nadie es dueño de ella.

## La gestión por procesos (BPM) y la mejora continua

La **gestión por procesos** (*Business Process Management*, BPM) es la disciplina de tratar los procesos como un activo que se descubre, se modela, se mide, se mejora y se mantiene, con dueño y con indicadores. Se parece a la gestión de un edificio: no se construye una sola vez, se le hace mantenimiento. Un libro de referencia, *Fundamentals of Business Process Management* (Dumas, La Rosa, Mendling y Reijers, segunda edición de 2018), la describe como un ciclo con seis fases:

1. **Identificar**: cuáles son los procesos de la empresa y cuáles importan más. Alimentos Ejemplo tiene unos 60.
2. **Descubrir**: dibujar el proceso **como es** (la pared de Lorena).
3. **Analizar**: medir cuánto tarda, cuánto cuesta, dónde se atasca y dónde se repite trabajo.
4. **Rediseñar**: proponer el proceso **como debería ser**, quitando pasos que no agregan valor.
5. **Implantar**: cambiar las reglas, la formación y, si hace falta, los sistemas (la automatización es solo una de las formas).
6. **Monitorear**: medir de nuevo, y volver a empezar.

*Diagrama: **El ciclo de la gestión por procesos.** Seis recuadros dispuestos en círculo, unidos por flechas en el sentido del reloj: identificar, descubrir, analizar, rediseñar, implantar y monitorear, y de monitorear vuelve a identificar. En el centro, «Dueño del proceso e indicadores». Junto a cada fase, un ejemplo de compras: identificar («compras es un proceso con 400 solicitudes al mes»), descubrir (la pared de Lorena), analizar (1,5 h por comparación, un solo aprobador), rediseñar (aprobación solo sobre un umbral), implantar (el asistente de cotizaciones y el nuevo flujo) y monitorear (el tiempo de ciclo cada mes). Para leerla, nota que automatizar es solo una parte de una de las seis fases.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html#06-diagrama-4))

La **mejora continua** (*continuous improvement*) es la idea japonesa del *kaizen* (cambio para mejor): pequeñas mejoras constantes, hechas por quienes conocen el trabajo, en lugar de grandes reformas cada diez años. Su ciclo es el **PDCA** o ciclo de Deming (*Plan, Do, Check, Act*: planificar, hacer, verificar, actuar). Dos corrientes más se mezclan con BPM. **Lean** busca eliminar el desperdicio (esperas, trabajo repetido, traslados innecesarios). **Six Sigma** reduce la variación y los errores con estadística. Y el **rediseño radical** (*reengineering*) propuesto por Michael Hammer en 1990 y por Hammer y James Champy en 1993 pide partir de una hoja en blanco, a veces con más fracasos que éxitos, porque exige cambiar a la vez procesos, personas y sistemas (es la lección del capítulo 4).

Tres ideas útiles para mirar un proceso:

- **Tiempo de ciclo y tiempo de trabajo.** El **tiempo de ciclo** (*cycle time*) es lo que pasa desde que entra un caso hasta que sale. El **tiempo de trabajo** es lo que alguien está trabajando en él. En casi todos los procesos de oficina el trabajo es una fracción pequeña del ciclo, y el resto es espera. Una solicitud de compras típica tarda unos 8 días en recorrer el proceso y se trabaja en ella unas 4 horas: el resto es espera, y el cuello de botella no es la velocidad de las personas.
- **Cuello de botella** (*bottleneck*). En un proceso con pasos en serie, el flujo total lo manda el paso más lento. Eliyahu Goldratt lo explicó en la novela de gestión *La meta* (1984), y su **teoría de las restricciones** (*theory of constraints*) dice que mejorar cualquier paso que no sea el cuello no mejora el resultado. En compras, acelerar la comparación de cotizaciones no ayuda si Sebastián es el único que aprueba y las órdenes esperan su firma. Los dos laboratorios de este capítulo lo muestran. La matemática de las filas está en [«Investigación de operaciones»](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html).
- **Minería de procesos** (*process mining*): en lugar de preguntarle a la gente cómo es el proceso, se leen los **registros de eventos** que el ERP ya guarda (quién hizo qué y cuándo) y un programa reconstruye el proceso real, con sus rodeos y sus tiempos. Es la manera de encontrar la distancia entre «escrito» y «hecho» sin una pared de notas. Ejemplos públicos del mercado: Celonis, Disco, Apromore y la biblioteca de código abierto PM4Py. Wil van der Aalst, de la universidad RWTH Aachen, es la referencia académica.

## Motores de flujo de trabajo y orquestación

> **Imagínalo así.** Un director de orquesta no toca ningún instrumento. Su trabajo es decir quién entra, cuándo, y esperar a que el cuarto violín termine antes de dar paso a las trompetas. Un motor de flujo hace eso con las tareas de un proceso: cuando termina una, decide cuál sigue, la entrega a quien le toca, espera la respuesta y no pierde el hilo si pasan tres días.

Un **motor de flujo de trabajo** (*workflow engine*) es un programa que **ejecuta** un proceso modelado: crea una instancia por cada caso (cada solicitud de compra), sabe en qué paso va, le avisa a la persona que le toca, llama a otros sistemas, mide los tiempos y guarda toda la historia. Con **BPMN** como lenguaje, el mismo dibujo del analista es el programa que corre, y por eso los motores tienen una enorme ventaja: **el proceso modelado y el proceso ejecutado son el mismo**. Un motor guarda el estado de cada caso por días o semanas (a esto se le llama *proceso de larga duración*, *long-running process*), maneja **tareas humanas** (formularios y bandejas de entrada), **plazos** (si Sebastián no aprueba en dos días, se le avisa o escala) y **errores** (si el ERP no responde, reintenta).

La **orquestación** (*orchestration*) es el estilo en que un coordinador central dirige el orden: el motor llama a cada sistema, uno tras otro. Su opuesto es la **coreografía** (*choreography*), en que no hay director: cada sistema reacciona a los eventos que otros publican. La orquestación se entiende mejor y se audita más fácil; la coreografía es más flexible y resiste mejor las fallas. Se verá en el capítulo de integración.

Los motores de flujo aparecen en tres formas en el mercado:

- **Dentro del ERP o del CRM** (*Customer Relationship Management*, gestión de la relación con los clientes)**.** Casi todos traen **flujos de aprobación** (*workflows*): una solicitud, una orden o un descuento pasa por una cadena de aprobadores. Es lo primero que conviene explotar, porque ya está pagado, y suele cubrir el caso de la aprobación de las compras grandes.
- **Plataformas de proceso y de bajo código** (*low-code*). Ejemplos públicos: Microsoft Power Automate, ServiceNow, Appian y Pega, con formularios y flujos que se arman casi sin programar.
- **Motores BPMN.** Ejemplos públicos: Camunda y Flowable, que ejecutan directamente diagramas BPMN y se integran con otros sistemas por API (*Application Programming Interface*, interfaz de programación de aplicaciones: la puerta por la que un programa le pide datos o acciones a otro). Los diagramas de [Camunda sobre BPMN](https://camunda.com/bpmn/) son una buena introducción visual.

Qué elegir depende del proceso: si es una aprobación simple dentro del ERP, el flujo del ERP; si cruza varios sistemas y áreas y debe auditarse, un motor BPMN o una plataforma de proceso. La integración con los otros sistemas es el tema del capítulo siguiente sobre datos y, más adelante, del de integración; para integrar sistemas con APIs, el curso [«Backend y APIs»](https://aaramirez.github.io/backend/21-patrones-de-integracion.html) cuenta los patrones.

## La automatización robótica de procesos (RPA) y sus límites

> **Imagínalo así.** Un empleado temporal al que le muestras, una vez, cómo se hace una tarea mirando la pantalla: «abres esta ventana, copias este número, vas a esa otra ventana, lo pegas y haces clic aquí». Y la repite mil veces, sin cansarse y sin equivocarse, mientras nada cambie. Si alguien mueve un botón de lugar o aparece una ventana nueva, el empleado se queda parado mirando la pantalla, porque no entiende la tarea, solo recuerda los movimientos.

La **automatización robótica de procesos** (*Robotic Process Automation*, RPA) usa programas llamados **robots** o *bots* que **imitan lo que hace una persona frente a la pantalla**: abrir aplicaciones, hacer clic, copiar y pegar, leer correos, llenar formularios. No cambia los sistemas: usa sus mismas pantallas, como lo haría un usuario. Ejemplos públicos del mercado: UiPath, Automation Anywhere, Blue Prism y Microsoft Power Automate (con su modo de escritorio). Su atractivo es la rapidez: se pone en marcha en semanas, sin tocar los sistemas, sobre todo cuando el sistema es viejo y **no tiene API**.

Sus límites son los de la analogía:

- **Frágil.** Si el proveedor cambia la pantalla, el bot se rompe. Un robot necesita mantenimiento, como un empleado que hay que entrenar de nuevo cada vez que se actualiza el programa.
- **Solo repite.** Sirve para tareas estables, de reglas claras y con datos estructurados. No decide, no entiende un correo ambiguo y no maneja excepciones que no se le enseñaron.
- **No arregla el proceso.** Si el proceso tiene pasos de más, el bot los hace más rápido. Es el argumento de Hammer: automatizar un desorden produce desorden más rápido.
- **Es una deuda.** Una RPA sobre una pantalla es un parche que oculta que falta una integración de verdad. Cuando el sistema tiene API, conviene usarla.
- **Tiene seguridad propia.** Un robot tiene credenciales y accesos a sistemas como un empleado: debe tener su identidad, sus permisos mínimos y su registro de lo que hizo.

Una regla práctica, que Lorena escribe como árbol de decisión: **primero se pregunta si el paso hace falta**; después, si hay un API, se integra; si hay personas que deciden o aprueban, se pone un flujo; si hay una pantalla vieja, sin API, con trabajo repetitivo y estable, se usa RPA (de manera transitoria, con fecha de retiro); y si hay un trabajo que requiere leer y redactar con criterio, se evalúa un **agente de IA** (*AI agent*), que se verá en el capítulo de la IA en los sistemas. Los agentes de una empresa se gobiernan en [«Plataforma agéntica empresarial»](https://aaramirez.github.io/plataforma-agentica-empresarial/).

*Diagrama: **Tres maneras de hacer que un proceso avance sin que una persona lo empuje.** Tres columnas. Motor de flujo: un coordinador central con un diagrama BPMN que llama a personas (formularios), a sistemas (por API) y espera respuestas, con historia y plazos. Integración por API: dos sistemas que se hablan directamente, sin pasar por la pantalla. RPA: un robot que usa la pantalla del sistema viejo como lo haría una persona. Debajo de cada columna, tres líneas: cuándo conviene, qué tan frágil es y un ejemplo de Alimentos Ejemplo (la aprobación de compras, el EDI (*Electronic Data Interchange*, intercambio electrónico de datos) que entra al ERP, un robot que copia el inventario del WMS (*Warehouse Management System*, sistema de gestión de almacenes) a la tienda en línea mientras no exista una integración). Para leerla, compara la fila «qué tan frágil es»: la pantalla es lo que más cambia.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html#06-diagrama-5))

*Diagrama: **Primero entender, después automatizar.** Una matriz de dos por dos: en el eje horizontal, el proceso (confuso o claro); en el vertical, la herramienta (manual o automática). Abajo a la izquierda, «confuso y manual»: lento y caro, pero se puede arreglar. Arriba a la izquierda, «confuso y automático»: el mismo desorden, más rápido y más difícil de ver; la casilla se marca con un aviso de alerta. Abajo a la derecha, «claro y manual»: el punto de partida correcto. Arriba a la derecha, «claro y automático»: la meta. Una flecha gruesa va de «confuso y manual» a «claro y manual» y de ahí a «claro y automático»; una flecha delgada tachada va directo a «confuso y automático». Para leerla, sigue la flecha gruesa: se pasa por la derecha antes de subir.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html#06-diagrama-6))

## El proceso de compras de Alimentos Ejemplo en BPMN

Con la pared de notas, Lorena Vidal dibuja el proceso **como es** en una hoja de BPMN. Después, con Sebastián, lo ordena en el proceso **como debería ser**. Tiene seis pasos, los del manual, y cuatro carriles: el **solicitante** (quien necesita el material), el **comprador**, el **aprobador** (Sebastián Prieto) y el **almacén y finanzas**. El cuadro resume el recorrido:

| Paso | Carril | Qué ocurre | Sistema |
|---|---|---|---|
| 1. Solicitud | Solicitante | Pide el material, con cantidad, fecha y centro de costo | ERP |
| 2. Cotizaciones | Comprador | Pide ofertas a los proveedores (mensajes con el proveedor) | Correo, `cotizaciones_compras.xlsx` |
| 3. Evaluación de proveedores | Comprador | Compara precio, plazo, calidad y condiciones; 1,5 h a mano, 0,7 h con el asistente | Asistente de cotizaciones |
| (compuerta) ¿Más de US$5.000? |  | Hasta US$5.000 decide el comprador; si es más, la orden espera la aprobación de Sebastián (hasta US$50.000; más arriba, Valeria Saavedra y, sobre US$250.000, Ricardo Benavides) |  |
| 4. Orden de compra | Comprador | Emite y envía la orden al proveedor | ERP |
| 5. Recepción | Almacén y finanzas | Registra lo que llegó contra la orden; si no coincide, reclama | WMS y ERP |
| 6. Pago | Almacén y finanzas | Cruza orden, recepción y factura (el **emparejamiento de tres vías**, *three-way match*) y paga | ERP |

En BPMN, el proceso empieza con un evento de inicio («necesidad de material»), sigue por las tareas en el orden del cuadro, y tiene una **compuerta exclusiva** después de la evaluación: «¿Monto mayor a US$5.000?». La rama «Sí» pasa por el carril de Sebastián («Aprobar orden de compra»); la rama «No» sigue directo. Un flujo de mensaje punteado sale hacia la piscina del proveedor (la orden) y vuelve (la mercadería y la factura). Termina con un evento de fin: «Compra pagada».

*Diagrama: **El proceso de compras de Alimentos Ejemplo en BPMN.** Una piscina con cuatro carriles (solicitante, comprador, aprobador Sebastián Prieto, almacén y finanzas) y debajo la piscina del proveedor. De un círculo de inicio («Necesidad de material») sale el flujo: «Crear solicitud» (solicitante), «Pedir cotizaciones» (comprador), «Evaluar proveedores» (comprador), una compuerta exclusiva «¿Más de US$5.000?»; la rama «Sí» baja al carril del aprobador a «Aprobar orden de compra» y vuelve al comprador; la rama «No» sigue directo. Luego, «Emitir orden de compra» (comprador), «Recibir mercadería» (almacén), «Pagar al proveedor» (finanzas) y un círculo grueso de fin («Compra pagada»). Dos flechas punteadas conectan con la piscina del proveedor: el pedido de cotización y la orden hacia él, y la mercadería y la factura de vuelta. Para leerla, sigue el camino «No» y después el «Sí»: la diferencia es el recorrido por el carril de Sebastián.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html#06-diagrama-3))

Con el diagrama delante, Lorena y Sebastián hacen tres hallazgos, y cada uno se convierte en un cambio:

1. **La aprobación está fuera del sistema.** Sebastián aprueba por correo o chat y el registro en el ERP llega después. Decisión: la aprobación pasa a un flujo del ERP, con plazo (si no se aprueba en dos días hábiles, se avisa), y con delegado cuando Sebastián no está. En BPMN es un evento de plazo sobre la tarea.
2. **Hay un único aprobador.** La política de la empresa deja al comprador las órdenes de hasta US$5.000; de ahí a US$50.000 aprueba Sebastián (las pocas más grandes suben a Valeria Saavedra o a Ricardo Benavides). Con la distribución de montos de la compañía, eso es casi una de cada tres solicitudes: unas 120 al mes, 6 por día hábil. Aprobar toma casi una hora y Sebastián dedica unas dos horas al día, así que no alcanza: aprueba en lotes, por correo, con días de atraso, y la fila crece. Decisión: un delegado por categoría de compra, con el mismo tope. El segundo laboratorio lo muestra.
3. **El asistente cambia una sola tarea.** Pasa de 1,5 h a 0,7 h la **evaluación**. Con 400 solicitudes al mes son 320 horas liberadas de los compradores (600 h a mano contra 280 h). Pero ni el pedido de cotizaciones, ni la aprobación, ni el pago se ven afectados. Si el cuello de botella está en otro paso, el ciclo de la compra casi no cambia.

> **Laboratorio interactivo: Modela el proceso**
>
> El proceso de compras de Alimentos Ejemplo en BPMN, con 400 solicitudes al mes. Cambia el umbral de aprobación, decide si el asistente evalúa las cotizaciones, si se exige un mínimo de tres cotizaciones y si todas las órdenes pasan por Sebastián. El diagrama muestra, sobre cada flecha, cuántos casos pasan por ahí, y la lectura calcula el tiempo de ciclo y el trabajo de cada carril.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html#06-lab-1

> **Laboratorio interactivo: Cuello de botella**
>
> Cambia el tiempo que toma cada tarea, el número de aprobadores y el umbral, y mira cómo se acumulan los casos en cada carril durante 40 días hábiles. Con el umbral de US$5.000 de la política, Sebastián no alcanza. Prueba primero el asistente de cotizaciones: libera horas a los compradores y no cambia el flujo. Después, cambia al paso que sí manda.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html#06-lab-2

### Con qué se hace hoy

Para modelar y dibujar, herramientas gratuitas como demo.bpmn.io (que se usa en la práctica), Camunda Modeler y bpmn.io, y herramientas comerciales de arquitectura que incluyen BPMN. Para ejecutar procesos, un motor BPMN (Camunda, Flowable) o una plataforma de procesos y bajo código (Power Automate, ServiceNow, Appian, Pega); para automatizar pantallas viejas, una herramienta de RPA (UiPath, Automation Anywhere, Blue Prism); para descubrir cómo es el proceso real a partir de los registros del ERP, la minería de procesos (Celonis, Disco, Apromore, PM4Py). Las marcas son ejemplos públicos de diciembre de 2026, no recomendaciones: lo que dura es el modelo del proceso, que se puede llevar de una herramienta a otra porque BPMN es un estándar.

> **Un caso real.** Michael Hammer abre su artículo de 1990 con un caso público: el de las cuentas por pagar de Ford. A comienzos de los años ochenta, el departamento de América del Norte empleaba a más de 500 personas, dedicadas sobre todo a resolver diferencias entre la orden de compra, el recibo de la mercadería y la factura del proveedor. La gerencia pensaba que, con procesos más ordenados y sistemas nuevos, reduciría el personal en un 20 %. Entonces miró a Mazda, que hacía lo mismo con cinco personas. Ford rediseñó el proceso: el comprador registra la orden en una base de datos en línea y no envía copias; cuando llega la mercadería, quien la recibe verifica contra esa base y, si coincide, el pago sale sin esperar ninguna factura («pago sin factura»). La reducción fue del 75 % del personal, no del 20 %. Ford no automatizó la comparación de papeles: eliminó el paso. Antes de automatizar un paso, hay que preguntar si debe existir.

> **En la práctica.** Antes de aprobar cualquier proyecto de automatización, Ricardo Sandoval le pide a Lorena que lo pase por cuatro preguntas, en este orden: **¿el proceso está modelado como es?** (si nadie lo ha dibujado, todavía no hay de qué hablar); **¿tiene dueño y una medida?** (tiempo de ciclo, errores o costo); **¿qué pasos sobran?** (se eliminan antes de automatizar); y **¿qué se automatiza y con qué herramienta?** (flujo del ERP, motor, API o, en último caso, RPA). Casi siempre, el trabajo termina en la segunda o en la tercera pregunta.

La idea clave: **Primero se entiende y se mejora el proceso; después se automatiza.**

### Pruébate

- **¿Cuáles son los cinco elementos que describen un proceso?**
  Respuesta: Entradas, actividades, salidas, dueño del proceso y cliente del proceso.
- **¿Qué significan las letras de SIPOC?**
  Respuesta: Proveedores (*Suppliers*), entradas (*Inputs*), proceso (*Process*), salidas (*Outputs*) y clientes (*Customers*).
- **¿Cuál es la diferencia entre un carril y una piscina en BPMN?**
  Respuesta: La piscina representa a un participante (la empresa, un proveedor); los carriles dividen una piscina por rol o área y responden a «¿quién lo hace?».
- **¿Qué símbolo de BPMN se usa para «si el monto supera US$5.000, pide aprobación» y qué nombre tiene?**
  Respuesta: Un rombo: la compuerta exclusiva, con la pregunta escrita y una salida por cada respuesta.
- **¿Por qué se dice que automatizar un desorden produce un desorden más rápido?**
  Respuesta: Porque la automatización repite el proceso tal como es, con sus pasos innecesarios y sus errores. Primero hay que entender y rediseñar el proceso.
- **¿Qué dice la teoría de las restricciones sobre mejorar un paso que no es el cuello de botella?**
  Respuesta: Que no mejora el resultado total: el flujo lo manda el paso más lento.
- **¿Cuál es la ventaja de un motor BPMN sobre dibujar el proceso en una presentación?**
  Respuesta: Que el mismo diagrama que el analista dibuja es el que se ejecuta, así que el proceso modelado y el proceso real son el mismo, con estado, plazos e historia.
- **Un sistema viejo no tiene API y alguien copia datos de su pantalla a otro cada día. ¿Qué herramienta conviene y con qué precaución?**
  Respuesta: RPA, de forma transitoria: es frágil si cambia la pantalla, necesita mantenimiento y acceso con credenciales propias y debe tener fecha de retiro para reemplazarla por una integración.
- **En compras, la evaluación pasa de 1,5 h a 0,7 h con 400 solicitudes al mes, ¿cuántas horas se liberan al mes?**
  Respuesta: 320 horas (600 h a mano contra 280 h con el asistente).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una auditoría de segregación de funciones en compras y qué riesgo busca prevenir?
   Pista: busca «segregación de funciones compras control interno».
2. ¿Qué diferencia hay entre BPMN, DMN (*Decision Model and Notation*) y CMMN (*Case Management Model and Notation*), los tres estándares de OMG para procesos y decisiones?
   Pista: busca «BPMN DMN CMMN diferencia».
3. ¿Qué es el tiempo takt y qué es la ley de Little en un proceso con flujo continuo?
   Pista: busca «Little's law work in progress cycle time throughput».
4. ¿Qué es una cola de mensajes y en qué se diferencia de llamar directamente a la API de otro sistema?
   Pista: busca «message queue asincrónico vs API síncrona».
5. ¿Qué significa «3,4 defectos por millón» en Six Sigma?
   Pista: busca «Six Sigma 3,4 defectos por millón DPMO».

### Para saber más

- [bpmn.org](https://www.bpmn.org/) · el sitio informativo del estándar BPMN (en inglés)
- [demo.bpmn.io](https://demo.bpmn.io/) · el modelador BPMN gratuito del navegador que se usa en la práctica (en inglés)
- [Camunda: BPMN, la referencia](https://camunda.com/bpmn/reference/) · cada símbolo, con ejemplos (en inglés)
- [Hammer (1990): Reengineering Work: Don't Automate, Obliterate](https://hbr.org/1990/07/reengineering-work-dont-automate-obliterate) · el artículo del rediseño de procesos (en inglés)
- [Wikipedia: Business process management](https://en.wikipedia.org/wiki/Business_process_management) · el ciclo y las corrientes (en inglés)
- [Wikipedia: Theory of constraints](https://en.wikipedia.org/wiki/Theory_of_constraints) · Goldratt y el cuello de botella (en inglés)
- [Wikipedia: Process mining](https://en.wikipedia.org/wiki/Process_mining) · descubrir procesos a partir de registros (en inglés)
- [Wikipedia: Robotic process automation](https://en.wikipedia.org/wiki/Robotic_process_automation) · qué es y para qué se usa (en inglés)
- [Curso «ERP»: de la compra al pago](https://aaramirez.github.io/sistemas-erp/04-de-la-compra-al-pago.html) · de la misma biblioteca: el proceso de compras dentro del ERP
