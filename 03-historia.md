---
titulo: "De la tarjeta perforada a la nube: la historia de los sistemas de información"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 03 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/03-historia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De la tarjeta perforada a la nube: la historia de los sistemas de información

*El jueves 28 de octubre de 2027, Ernesto Benavides, el fundador de Alimentos Ejemplo, pasa por el área de tecnología de la información (TI) con un libro contable de los años ochenta y le pregunta a Ricardo Sandoval por qué la empresa tiene tantos sistemas. La respuesta está en más de un siglo de historia: cada época cambió quién usa los sistemas, cuánto cuestan y cómo se conectan, y cada una dejó una capa de aplicaciones que sigue funcionando. Este capítulo recorre esas épocas, de las tabuladoras a los agentes de IA, y muestra qué cambió y qué se repite.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/03-historia.html.

El jueves 28 de octubre de 2027, a media mañana, **Ernesto Benavides** entra a la oficina de **TI** (*information technology*, tecnología de la información) de **Alimentos Ejemplo**. Tiene 73 años, fundó la empresa en 1978 y es presidente honorario de la junta. Trae bajo el brazo un libro contable de empastado verde, de los años ochenta, y lo deja sobre el escritorio de **Ricardo Sandoval**. «Aquí llevábamos las facturas y la nómina», dice. «Me contó mi hijo Ricardo que estás haciendo un plan de sistemas y que nadie sabe cuántas aplicaciones hay. Yo recuerdo cuando todo cabía en este libro. ¿Cómo llegamos a esto?»

La pregunta es mejor de lo que parece. Para el comité de tecnología, la respuesta determina cómo se lee el inventario de aplicaciones que viene: un **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales) local de 2016, un **WMS** (*Warehouse Management System*, sistema de gestión de almacenes) de 2014, una suite de oficina de 2020 y un **CRM** (*Customer Relationship Management*, gestión de la relación con clientes) de 2021 no son decisiones desordenadas. Son capas de épocas distintas, cada una con las ideas de su tiempo. Entender cada época explica por qué está ahí, por qué cuesta tanto cambiarla y qué problemas se repiten en todas. Todos los datos de la empresa son **sintéticos**; las fechas de la historia general son verificables en las fuentes públicas del final del capítulo. Los productos y empresas que se nombran son solo ejemplos históricos.

*Diagrama: **Siete épocas de los sistemas de información y la empresa en cada una.** Una línea de tiempo vertical con siete recuadros: tabuladoras y lotes (el censo de 1890, LEO I y UNIVAC I en 1951; en la empresa, libros a mano de 1978 a 1985 y lotes en un centro externo desde 1986); mainframes y sistemas en línea (System/360 en 1964, el modelo relacional en 1970; la empresa trabaja a mano); PC, hoja de cálculo y cliente-servidor (VisiCalc 1979, IBM PC 1981, Excel 1985; en la empresa, la red de PC de 1993); el ERP (el término de 1990, SAP R/3 en 1992; ERP de 2004 y de 2016); la web (1991, Amazon y eBay en 1995; punto de venta 2018 y tienda 2019); la nube, el móvil y los datos (AWS, *Amazon Web Services*, la nube de Amazon, en 2006; iPhone 2007; siete aplicaciones nuevas entre 2019 y 2024); la inteligencia artificial (IA, *artificial intelligence*) generativa (ChatGPT 2022, el protocolo MCP, *Model Context Protocol*, de 2024; 11 pilotos en 2027).* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/03-historia.html#03-diagrama-1))

## Las tabuladoras y el procesamiento por lotes

En 1890, el censo de Estados Unidos tenía que contar a más de sesenta millones de personas. Herman Hollerith, un ingeniero que había trabajado en la Oficina del Censo, inventó una **máquina tabuladora** (*tabulating machine*): cada persona se registraba en una **tarjeta perforada** (*punched card*), con agujeros en posiciones fijas, y la máquina leía las tarjetas y sumaba. La idea convenció a la Oficina: en la competencia de 1888 para elegir el método del censo, la máquina de Hollerith preparó los datos para tabularlos en 5,5 horas, mientras que sus competidores necesitaron 44,5 y 55,5. La empresa de Hollerith se fusionó con otras en 1911 y en 1924 tomó el nombre de IBM (*International Business Machines*). Las tarjetas perforadas fueron durante décadas el medio de entrada de las computadoras de las empresas.

Las primeras computadoras de uso comercial llegaron en los años cincuenta. UNIVAC I fue entregada a la Oficina del Censo de Estados Unidos en 1951, y la cadena británica de cafeterías J. Lyons puso a trabajar a LEO I en 1951 en tareas de oficina. En 1954 General Electric usó una UNIVAC I para la nómina, uno de los primeros usos de negocio. El patrón de trabajo era el de la tabuladora: el **procesamiento por lotes** (*batch processing*), que consiste en **acumular** muchas transacciones y procesarlas todas juntas, sin intervención de nadie, cuando la máquina está libre.

> **Imagínalo así.** La carta y la llamada. Un sistema por lotes es como el correo postal: escribes la carta hoy, el correo la recoge en la tarde, la clasifica de noche y la entrega mañana; sabes la respuesta días después. Un sistema en línea es como una llamada telefónica: preguntas y obtienes la respuesta en el momento. Los dos existen hoy: la nómina quincenal se procesa por lotes; el saldo de una cuenta se consulta en línea.

Esta forma de trabajar marcó a Alimentos Ejemplo cuando se fundó en 1978. De 1978 a 1985 la empresa llevó la contabilidad en libros a mano y las facturas en máquina de escribir, con copias en papel carbón. En **1986** contrató un **centro de cómputo externo**: cada día, la oficina llenaba hojas de captura con los datos de las facturas y los pagos, un mensajero las llevaba, el centro las capturaba y las procesaba por la noche, y al día siguiente volvía un listado impreso. La contabilidad y la nómina funcionaron así hasta 1993. Fue el primer sistema de información automatizado de la empresa, y mucho más lento que el siguiente.

## Los mainframes, los sistemas en línea y las bases de datos

En los años sesenta, el computador central, el **mainframe** (*mainframe*), se volvió la columna de las grandes empresas. El hito es la familia **IBM System/360**, anunciada en 1964: una línea de máquinas compatibles entre sí, de modo que una empresa podía crecer sin reescribir sus programas. Para los negocios apareció un lenguaje pensado para ellos, **COBOL** (1959), cuyos programas siguen corriendo en bancos y aseguradoras más de sesenta años después.

El segundo cambio fue pasar del lote al **sistema en línea** (*online system*): terminales conectadas al computador central que responden en segundos. El caso más citado es **SABRE**, el sistema de reservas que American Airlines e IBM empezaron a operar en los años sesenta, con terminales en las oficinas de reservas. Por primera vez, un empleado preguntaba y el sistema contestaba al instante con datos al día.

*Diagrama: **Por lotes y en línea.** A la izquierda, por lotes (la contabilidad de Alimentos Ejemplo en 1986): los documentos del día en papel pasan a hojas de captura que lleva un mensajero, esperan en una cola hasta la noche, se procesan juntos en el centro de cómputo externo y el listado impreso llega al día siguiente. A la derecha, en línea (desde los años sesenta): una persona frente a una terminal, el sistema procesa al instante y responde en segundos con la base de datos ya actualizada.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/03-historia.html#03-diagrama-2))

El tercer cambio es el más importante y menos visible: la **base de datos** (*database*). Antes, cada programa guardaba sus propios archivos, y los datos se repetían en cada uno. En 1970, Edgar Codd, investigador de IBM, publicó «A relational model of data for large shared data banks» (*Communications of the ACM*, junio de 1970), donde propuso guardar los datos en **tablas** relacionadas entre sí, y consultarlas con un lenguaje declarativo. De ahí salió el **SQL** (*Structured Query Language*, lenguaje de consulta estructurado) y, a finales de los años setenta, los primeros productos comerciales, entre ellos Oracle (1979). Todas las bases «relacionales» de hoy son descendientes de esa idea. Las **bases de datos relacionales** y la diferencia entre las que registran transacciones y las que sirven para analizar son el tema del capítulo [7](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html).

Alimentos Ejemplo no tuvo mainframe propio: era una empresa pequeña y esos equipos costaban muchísimo. Usó el del centro externo, y por eso esta época aparece en su historia solo como un servicio que se paga.

## La computadora personal, el cliente-servidor y la hoja de cálculo

En 1979 salió **VisiCalc**, la primera hoja de cálculo para computadoras personales (creada por Dan Bricklin y Bob Frankston para la Apple II). En 1981, IBM lanzó el **IBM PC**; en 1983 llegó Lotus 1-2-3, y en 1985 salió Excel, primero para Macintosh y luego, en 1987, para Windows. Por primera vez, una persona de finanzas podía hacer su propio modelo sin pedírselo a un programador ni esperar la noche. Fue una revolución de poder: el **usuario final** (*end user*) dejaba de depender del área de sistemas.

El efecto secundario fue la aparición masiva de lo que el capítulo [1](https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html) llamó sistemas informales: las hojas que cada área arma por su cuenta. Estas hojas son rápidas, flexibles y, con el tiempo, una fuente de riesgo cuando cargan procesos críticos.

La otra novedad fue el **cliente-servidor** (*client-server*), una arquitectura en que el programa que ve el usuario (el **cliente**) corre en su computadora personal y los datos viven en una computadora central más pequeña que un mainframe, el **servidor** (*server*). Era más barata que el mainframe y más rápida de cambiar, pero tenía un costo escondido: había que instalar y actualizar el programa en cada computadora, una por una.

*Diagrama: **Cuatro arquitecturas y dónde corre cada capa.** Mainframe con terminales (años 60 a 80): la pantalla es una terminal sin proceso propio; la lógica y los datos están en el mainframe de la empresa. Cliente-servidor (años 90): la pantalla y la lógica están en la PC, los datos en un servidor de la empresa. Web de tres capas (años 2000): el navegador en el equipo del usuario, un servidor de aplicaciones y un servidor de base de datos de la empresa. Nube y SaaS (*Software as a Service*, software como servicio; años 2010): navegador o app móvil, y lógica y datos en la nube del proveedor. Con cada arquitectura más trabajo sale de la sala de cómputo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/03-historia.html#03-diagrama-3))

En **1993**, Alimentos Ejemplo armó una **red de computadoras personales** en la oficina, empezó a usar hojas de cálculo y adoptó un **sistema administrativo cliente-servidor** que reemplazó al centro externo: contabilidad, facturación y nómina ya se capturaban en pantalla, sin mensajero. Ese fue el primer salto grande de velocidad de la empresa, y también el origen de las primeras hojas «paralelas».

> **Un caso real.** Un patrón que se repite en muchas empresas, contado de forma genérica: una hoja de cálculo que alguien armó en los años noventa para calcular comisiones o inventarios sigue viva treinta años después, ha pasado por cuatro dueños, no tiene documentación y es la única fuente de un dato que usa finanzas. Nadie la retira porque «funciona». Los equipos que sí la retiran empiezan por escribir qué hace, quién la usa y qué decisiones apoya, antes de reemplazarla. La lección: lo que es viejo y funciona se vuelve invisible hasta que falla.

## El ERP y la integración de los procesos en los noventa

A comienzos de los años noventa, una empresa mediana solía tener un sistema para contabilidad, otro para inventarios, otro para nómina, y ninguno hablaba con los demás. Cada pedido se tecleaba varias veces, y cerrar el mes requería reconciliar listados. La respuesta vino de la fabricación: en los años sesenta y setenta se desarrolló la **planificación de requerimientos de materiales** (*Material Requirements Planning*, MRP; el libro de Joseph Orlicky es de 1975), que calcula qué materiales hay que comprar para fabricar lo planeado. En los ochenta se amplió a la capacidad y las finanzas (MRP II), y en 1990 la firma de análisis Gartner acuñó el término ERP para el sistema que une todas las áreas con **una sola base de datos**.

Los productos que marcaron la época fueron SAP, que lanzó su sistema R/3 en 1992, Oracle, PeopleSoft, Baan y JD Edwards. Dos fuerzas empujaron su adopción: la promesa de «un solo dato» para toda la empresa y el **efecto 2000** (*Y2K*), el temor de que los sistemas viejos fallaran al pasar del año 1999 al 2000 porque guardaban el año con dos cifras. Muchas empresas aprovecharon para reemplazar todo de golpe. El ERP tuvo también un costo: implantarlo tomaba meses o años, obligaba a que los procesos de la empresa se adaptaran al programa, y fracasó más de una vez (el capítulo [14](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html) cuenta algunos casos públicos).

Alimentos Ejemplo llegó con retraso: adoptó su primer ERP en **2004**, local, en servidores propios. En 2014 sumó el WMS y en **2016** reemplazó el primer ERP por el actual, con el que hoy se facturan unas 8.000 cajas por día. El curso [«Sistemas ERP»](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) cuenta esa evolución a fondo. El laboratorio de la factura compara una misma factura a lo largo de cuatro épocas, con tiempos ilustrativos:

> **Laboratorio interactivo: La misma factura en cuatro épocas**
>
> Elige una época (1982, 1988, 1995 o 2027) y mueve el número de facturas por día. Verás en un cronograma cada paso de la factura y cuánto tarda, cuántas personas harían falta solo para facturar y cuánto pasa desde que el pedido está listo hasta que el cliente tiene la factura. Los tiempos son ilustrativos del curso; las 4.000 facturas por día son la escala de hoy de Alimentos Ejemplo.
>
> Los tiempos son ilustrativos del curso, no mediciones de una empresa real. Elige la época y mueve el número de facturas por día (hoy Alimentos Ejemplo emite unas 4.000 por día hábil, a partir de los 250.000 pedidos de un trimestre). Mira cuántas personas harían falta y cuánto tarda la factura desde que el pedido está listo para entregarse.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/03-historia.html#03-lab-2

## La web, el comercio electrónico y los servicios

En 1989, Tim Berners-Lee, un ingeniero del laboratorio europeo CERN, propuso un sistema para compartir documentos enlazados; la primera página funcionó en 1991 y en 1993 el CERN dejó la tecnología abierta para todos. En pocos años, empresas como **Amazon** y **eBay** (ambas de 1995) mostraron que se podía vender por la web. Para las empresas, la web significó tres cosas: una vitrina abierta a clientes, un canal nuevo de venta y, sobre todo, una forma común de conectarse con terceros.

La integración con terceros tenía ya una historia: el **EDI** (*Electronic Data Interchange*, intercambio electrónico de datos), el intercambio de pedidos y facturas entre computadoras de empresas con formatos acordados, se había estandarizado en las décadas de 1970 y 1980 (X12 en Estados Unidos y UN/EDIFACT en el mundo). Con Internet, el EDI se abarató, y aparecieron los **servicios web** (*web services*), una forma de que un programa llame a otro por la red. En el año 2000, Roy Fielding describió en su tesis doctoral el estilo de arquitectura **REST** (*Representational State Transfer*, transferencia de estado representacional), que está detrás de la mayoría de las **API** (*Application Programming Interface*, interfaz de programación de aplicaciones: la «puerta» con que un programa ofrece sus funciones a otros) de hoy; el curso [«Backend y APIs»](https://aaramirez.github.io/backend/13-rest-de-verdad.html) lo trata a fondo. Para ordenar tantas conexiones nació, a mediados de los años 2000, el **bus de servicios empresarial** (*Enterprise Service Bus*, ESB), tema del capítulo [8](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html).

En Alimentos Ejemplo la web llegó tarde y por partes: en 2018 abrió un punto de venta en sus dos tiendas de fábrica y en 2019 lanzó la **tienda en línea**, que relanzó en julio de 2025 con nuevo diseño. Las cuatro cadenas grandes piden por EDI desde 2023.

*Diagrama: **Cuatro formas de conectar sistemas, una por época.** Archivos por lotes: un sistema deja un archivo de noche para que otro lo lea, uno por cada par de sistemas. ERP con una sola base: los módulos de ventas, compras, finanzas y almacén comparten una base común dentro de la empresa. EDI y servicios web: la empresa y su cliente intercambian mensajes con un formato acordado. APIs y eventos: varios sistemas se conectan a una capa de integración que pregunta o avisa en tiempo real.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/03-historia.html#03-diagrama-4))

### Práctica (en el navegador): Mira cómo se veía el comercio electrónico hace veinticinco años

La **Wayback Machine** (*máquina del tiempo*) del Internet Archive es un archivo público y gratuito de versiones antiguas de páginas web, sin necesidad de registro.

1. Abre [archive.org/web](https://archive.org/web/) (la Wayback Machine) y escribe `amazon.com` en el buscador. Elige un año del calendario (por ejemplo 1999) y un día con una captura.
2. Navega por la página como lo haría un cliente de la época: busca un producto, mira cómo se presenta y si se puede comprar.
3. Repite con el sitio de una empresa de tu país que existiera entonces (un banco, una aerolínea o un supermercado) y con el mismo sitio hoy.
4. Anota qué se podía hacer entonces en línea y qué no, y qué parte hoy la hace un sistema (pago, inventario, seguimiento del pedido).

**Qué observar:** cuántas funciones que hoy damos por hechas (seguimiento del envío, recomendaciones, pago con un clic) no existían o eran muy básicas; que las páginas ya tenían un catálogo, un carrito y un pago, es decir, la misma idea que hoy; y cuántas de las cosas «modernas» de la web de hoy solo cambiaron de forma. Si no hay capturas de la fecha que buscas, prueba con otra.

## La nube, el SaaS, el móvil y los datos masivos

Si el ERP unió los procesos dentro de la empresa y la web la conectó con afuera, la tercera ola sacó los sistemas de la sala de cómputo. El término que lo describe es **computación en la nube** (*cloud computing*), que el Instituto Nacional de Estándares y Tecnología de Estados Unidos (NIST) definió en 2011 en su publicación SP 800-145: acceso por red, bajo demanda, a un conjunto compartido de recursos de cómputo que se pueden asignar y liberar rápido, con tres modelos de servicio (infraestructura, plataforma y software como servicio). Antes de eso, en 1999, Salesforce había mostrado el modelo **SaaS**: en vez de comprar el CRM e instalarlo, se alquila y se usa desde el navegador. En 2006, Amazon lanzó los primeros servicios de su nube, **AWS**: S3, para guardar archivos, y EC2, para alquilar servidores por hora; y en 2007, el iPhone abrió la era del **móvil**: el sistema dejó de estar en el escritorio.

La otra tendencia fueron los **datos masivos** (*big data*): volúmenes tan grandes que ya no cabían en una base de datos común. En 2004, Google publicó el artículo sobre **MapReduce** y en 2006 nació Hadoop, una herramienta abierta para procesar datos en muchos computadores. Con el tiempo se pasó del almacén de datos clásico al **lago de datos** (*data lake*, un depósito de datos de todo tipo, sin ordenar de antemano) y al *lakehouse* (un lago que además ofrece el orden y las consultas de un almacén), que verás en el capítulo [7](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html). La nube y los datos masivos cambiaron la economía de los sistemas: de comprar servidores para el pico máximo el **gasto de capital** (*capital expenditure*, CAPEX) a pagar por lo que se usa, el **gasto operativo** (*operating expenditure*, OPEX); el capítulo [15](https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html) lo desarrolla.

Entre 2019 y 2024, Alimentos Ejemplo hizo casi todo de nuevo: preventa en 2019 (40 vendedores con el celular), suite de oficina en 2020, CRM en 2021, **TMS** (*Transportation Management System*, sistema de gestión del transporte) en 2022, EDI en 2023, almacén de datos y **BI** (*Business Intelligence*, inteligencia de negocios) en 2024 (con autoservicio desde enero de 2027). Siete aplicaciones en seis años, casi todas contratadas por las áreas dueñas, la mayoría como SaaS. Esa velocidad es una causa directa de por qué hoy nadie sabe cuántas aplicaciones hay.

## La IA generativa y los agentes: lo que empieza ahora

La cuarta ola, la de la **inteligencia artificial** (IA) generativa, es la que Alimentos Ejemplo vive hoy. En 2017, un equipo de Google publicó «Attention is all you need», el artículo que propuso la arquitectura **Transformer**, base de los modelos de lenguaje actuales. El 30 de noviembre de 2022, OpenAI lanzó ChatGPT, y el interés de las empresas pasó de curiosidad a presupuesto en pocos meses. Los asistentes de lenguaje natural se integraron en las herramientas de oficina, en el ERP y en el CRM. Después llegó la idea de los **agentes de IA** (*AI agents*), programas que, además de contestar, **usan** otras aplicaciones para hacer tareas, y de los estándares para conectarlos: en noviembre de 2024, Anthropic presentó el **MCP** (*Model Context Protocol*, protocolo de contexto para modelos), una forma abierta de conectar modelos de IA con las herramientas y datos de una empresa. El capítulo [16](https://aaramirez.github.io/sistemas-de-informacion/16-ia-en-los-sistemas.html) lo explica.

En Alimentos Ejemplo, 2027 es el año de la IA: el piloto del asistente de cotizaciones corrió de julio a septiembre, el martes 12 de octubre Ricardo Benavides decidió ampliarlo a los 20 compradores (DEC-COM-003) y hay **11 pilotos** de IA en la empresa. Casi todos nacieron en las áreas, como en la ola anterior. La historia se repite: una tecnología nueva, entusiasmo, aplicaciones que aparecen por todos lados y un día alguien pregunta cuántas hay.

La línea de tiempo muestra cómo avanzaron las tres cosas que cambian en cada época: quién usa los sistemas, cuánto cuesta empezar y cómo se conectan. Mueve el control y mira, para cada época, qué sistemas tenía Alimentos Ejemplo y cuáles ya habían sido reemplazados:

> **Laboratorio interactivo: La línea de tiempo**
>
> Recorre las siete épocas, desde las tabuladoras hasta la IA generativa. En cada una verás tres barras (quién los usa, cuánto cuesta empezar y qué tan conectados están) y los sistemas que tenía Alimentos Ejemplo, con los reemplazados tachados. Activa «Mostrar lo que se repite» para ver el problema que se arrastra de una época a otra.
>
> Recorre las siete épocas. Las tres barras son una escala cualitativa del curso (de 1 a 5), no una medición. Los sistemas de Alimentos Ejemplo (empresa ficticia, nombres sin marca) muestran que la empresa llegó a cada época con retraso y que los sistemas viejos se fueron reemplazando.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/03-historia.html#03-lab-1

Mirando todas las épocas juntas aparece un patrón. En cada una, **más gente usa los sistemas** (de operadores especializados a cualquier persona con un celular), **empezar cuesta menos** (de una sala de computadoras a una suscripción mensual) y **los sistemas se conectan mejor** (de llevar cintas a llamarse por API). Pero cinco problemas se repiten en cada cambio: los datos se duplican, la empresa depende de un proveedor, las áreas arman herramientas paralelas, la integración se deja para después y la gente no adopta lo nuevo. Los siguientes capítulos del curso tratan esos cinco problemas.

*Diagrama: **Lo que cambió y lo que se repite.** Tres filas (quién usa, cuánto cuesta empezar, cómo se conectan) y cuatro columnas (lotes y mainframes, PC y cliente-servidor, ERP y web, nube, móvil e IA). Quién usa va de especialistas y operadores a cualquier persona con un celular o un asistente. El costo de empezar va de una sala y un equipo de operadores a una suscripción mensual con uso medido. La conexión va de llevar cintas a APIs, eventos y conectores. Debajo, lo que se repite en todas las épocas: datos duplicados, dependencia del proveedor, hojas paralelas, integración que se deja para después y personas que no adoptan.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/03-historia.html#03-diagrama-5))

Cuando Ricardo Sandoval le explica esto a Ernesto, el fundador se queda un rato mirando el libro verde. «Entonces los problemas de ahora son los mismos de siempre», dice, «pero más grandes y más rápidos». Es una buena síntesis. La tecnología cambia cada diez años; las preguntas de fondo (quién es dueño del dato, cómo se enteran los demás cuando cambia, quién se acostumbra a trabajar distinto) cambian mucho menos. Por eso la segunda parte del curso estudia procesos, datos e integración antes que cualquier producto.

La idea clave: **Cada época cambió quién usa los sistemas, cuánto cuestan y cómo se conectan; los problemas de fondo se repiten.**

### Pruébate

- **¿Qué diferencia hay entre el procesamiento por lotes y el procesamiento en línea?**
  Respuesta: En un lote se acumulan muchas transacciones y se procesan juntas, de noche o a una hora fija; la respuesta llega horas o días después. En línea el sistema procesa y responde en segundos, mientras la persona espera.
- **¿Qué aportó la hoja de cálculo y qué problema trajo?**
  Respuesta: Dio poder al usuario final (hacer su propio modelo sin esperar a sistemas), pero también las hojas paralelas, sin control de versiones ni dueños claros: un riesgo cuando cargan procesos críticos.
- **¿Por qué se adoptó el ERP en los noventa?**
  Respuesta: Por la promesa de «un solo dato» en una base común para todas las áreas, y por el efecto 2000, que llevó a muchas empresas a reemplazar sus sistemas viejos.
- **¿Qué cambió con la nube desde el punto de vista del costo?**
  Respuesta: Se pasa de comprar servidores para el pico (gasto de capital) a pagar por lo que se usa (gasto operativo), y empezar cuesta casi nada.
- **Menciona dos problemas que se repiten en todas las épocas.**
  Respuesta: Los datos duplicados, la dependencia de un proveedor, las herramientas paralelas, la integración que se deja para después y la gente que no adopta lo nuevo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona **MapReduce** y qué significan «map» y «reduce»?
   Pista: busca «MapReduce explicación sencilla ejemplo contar palabras».
2. ¿Qué es la **arquitectura Transformer** y qué es el mecanismo de «atención»?
   Pista: busca «Attention is all you need explicación sencilla».
3. ¿Qué es un **sistema heredado** (*legacy system*) y por qué es difícil retirarlo?
   Pista: busca «legacy system qué es modernización».
4. ¿Qué es el **estilo REST** de las API y en qué se diferencia de los servicios web SOAP?
   Pista: busca «REST vs SOAP diferencias».
5. ¿Qué es un **modelo de lenguaje grande** (*Large Language Model*, LLM) y cómo se «entrena»?
   Pista: busca «qué es un modelo de lenguaje grande explicación sencilla».

### Para saber más

- [La máquina de Hollerith (Oficina del Censo de EE. UU., inglés)](https://www.census.gov/about/history/bureau-history/census-innovations/technology/hollerith-machine.html) · historia
- [Codd (1970): el modelo relacional (inglés, PDF)](https://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf) · artículo original
- [IBM: la historia del sistema SABRE (inglés)](https://www.ibm.com/history/sabre) · historia
- [La propuesta original de la web de Berners-Lee, 1989 (W3C, inglés)](https://www.w3.org/History/1989/proposal.html) · documento histórico
- [NIST SP 800-145: la definición de computación en la nube (inglés, PDF)](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf) · estándar
- [Historia de la informática (Wikipedia)](https://es.wikipedia.org/wiki/Historia_de_la_inform%C3%A1tica) · artículo de referencia
