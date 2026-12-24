---
titulo: "Tipos de sistemas: transaccionales, de gestión, de apoyo a la decisión y para la dirección"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 02 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/02-tipos-de-sistemas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tipos de sistemas: transaccionales, de gestión, de apoyo a la decisión y para la dirección

*En una sola semana de octubre de 2027, cuatro personas de Alimentos Ejemplo le hacen preguntas muy distintas a «los sistemas»: un asistente de ventas quiere saber si hay cajas para un pedido, un director quiere saber cómo va el trimestre, una directora financiera quiere probar un alza de precios y el director general quiere saber cómo va el plan a cinco años. Ricardo Sandoval se da cuenta de que no se contestan con lo mismo. Este capítulo ordena los sistemas de una empresa por nivel de decisión y por función, enseña qué pregunta contesta cada tipo y explica por qué hoy las fronteras se borran.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/02-tipos-de-sistemas.html.

El lunes 25 de octubre de 2027, **Ricardo Sandoval**, el jefe de **TI** (*information technology*, tecnología de la información) de **Alimentos Ejemplo**, anota en su libreta las preguntas que le llegaron a los sistemas de la empresa durante la semana. Un asistente de ventas: «¿hay cajas de P01 para este pedido?». **Federico Lagos**, el director de operaciones: «¿cuántos pedidos llevan más de un día sin despachar?». **Valeria Saavedra**, la directora financiera: «¿qué pasa con el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, utilidad antes de intereses, impuestos, depreciaciones y amortizaciones) si subimos el precio 5 %?». **Ricardo Benavides**, el director general: «¿cómo vamos frente al plan 2027–2031?». Cuatro preguntas sobre la misma empresa, hechas a aplicaciones distintas. Ninguna se contesta con la misma herramienta, y ese es el punto de partida del capítulo.

Una clasificación de los sistemas no es un ejercicio académico. Cuando Ricardo Sandoval arme en el capítulo [5](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html) el inventario de las aplicaciones de la empresa, necesitará un orden para saber qué hay, qué falta y qué se repite. La clasificación clásica, por nivel de decisión y por función, es ese orden. Es una brújula, no una jaula: al final del capítulo verás por qué los productos de hoy no caben limpiamente en una sola caja. Los datos de la empresa y de sus sistemas son **sintéticos**, y los productos del mercado que se nombran son solo ejemplos públicos, «a diciembre de 2026».

## Los niveles de la organización: operativo, táctico y estratégico

Piensa en una empresa de buses. El **conductor** decide en cada esquina: frenar, abrir la puerta, cobrar. El **despachador** decide cada día: qué bus sale a qué hora, qué hacer si uno se daña. La **junta** decide cada año: a qué ciudades llega la empresa y cuántos buses compra. Son tres tipos de decisión muy distintos: la del conductor es repetitiva y ocurre cientos de veces al día; la de la junta es única, ocurre rara vez y tiene un efecto enorme. Cada una necesita información de otra forma.

> **Imagínalo así.** La empresa de buses. El conductor mira el tablero del bus y la calle: información detallada, al segundo. El despachador mira cuántos buses salieron y cuántos faltan: información resumida, por turno o por día. La junta mira si la empresa crece, gana y sigue siendo viable: pocos indicadores, mensuales o trimestrales, y también lo que pasa afuera. Los sistemas de información se parecen: cada nivel de decisión usa uno distinto.

La clasificación más citada es de Robert Anthony, que en 1965 (*Planning and Control Systems: A Framework for Analysis*, Harvard Business School) distinguió tres niveles. Los libros de sistemas de información lo han repetido con nombres parecidos:

- El nivel **operativo** (*operational*) hace el trabajo de cada día y lo controla: tomar un pedido, preparar una caja, emitir una factura. Lo hacen asistentes, operarios y compradores.
- El nivel **táctico** o de gestión (*tactical, management*) vigila que lo operativo cumpla los objetivos y asigna recursos de corto plazo: cuánto se vendió, qué se atrasó, qué presupuesto queda. Lo hacen jefes y gerentes.
- El nivel **estratégico** (*strategic*) decide hacia dónde va la empresa a varios años: qué productos, qué mercados, qué inversiones. Lo hacen la dirección y la junta directiva.

*Diagrama: **La pirámide de los sistemas por nivel.** Arriba, el nivel estratégico, con los sistemas de información para la dirección (*Executive Information System*, EIS): los usan la dirección y la junta, preguntan «¿cómo vamos frente al plan 2027–2031?» y se consultan cada mes o trimestre. En el medio, el nivel táctico, con los sistemas de información gerencial (*Management Information System*, MIS) y de apoyo a la decisión (*Decision Support System*, DSS): los usan jefes y gerentes, preguntan por ventas por región y por el efecto de un alza de precios, y se consultan cada semana o mes. Abajo, el nivel operativo, con los sistemas de procesamiento de transacciones (*Transaction Processing System*, TPS): los usan asistentes, operarios y compradores, preguntan «¿hay cajas para este pedido?» y se usan en cada transacción.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/02-tipos-de-sistemas.html#02-diagrama-1))

Al subir, la información se vuelve **más resumida, más externa y menos estructurada**: la junta usa siete indicadores y noticias del sector; el asistente de ventas usa cada línea del pedido. Y la decisión es menos rutinaria: la del conductor se puede escribir como regla; la de la junta, casi nunca. Este es el eje que usarán los tipos que siguen.

## Sistemas de procesamiento de transacciones (TPS)

Una **transacción** (*transaction*) es un hecho de negocio que se registra: se tomó un pedido, se recibió mercadería, se pagó una factura. Un **sistema de procesamiento de transacciones** (TPS) es el que registra esos hechos, uno por uno, de forma exacta y rápida. Es la base de todo lo demás: si el TPS no registra bien, ningún informe posterior sirve.

En Alimentos Ejemplo son los sistemas que ya conociste en el capítulo anterior: el **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales: pedidos, facturas, compras, inventario contable y nómina), el **WMS** (*Warehouse Management System*, sistema de gestión de almacenes: movimientos del almacén), el **TMS** (*Transportation Management System*, sistema de gestión del transporte: entregas), el **CRM** (*Customer Relationship Management*, gestión de la relación con clientes: cuentas y oportunidades), el **punto de venta** de las dos tiendas de fábrica, la **app de preventa** de los 40 vendedores y la **tienda en línea**. Los TPS tienen cuatro características que los distinguen:

- **Volumen alto y repetitivo**: la empresa despacha unas 8.000 cajas por día hábil, cada una con su registro.
- **Exactitud**: una factura con una coma mal puesta es un problema legal.
- **Disponibilidad**: si el ERP se cae, no se facturan ni despachan las cajas del día (el capítulo [12](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html) mide cuánto cuesta).
- **Todo o nada**: una transacción se completa entera o no se hace.

Esta última característica es lo que hace confiable al sistema. Cuando La Plaza envía el pedido PED-2027-148392, el sistema debe hacer tres cosas: reservar 80 cajas de P01 y 40 de P05, registrar el pedido y descontar el cupo de crédito de la cadena. Si falla el tercer paso, por ejemplo porque el crédito no alcanza, deben deshacerse los dos primeros. Si no, quedan cajas reservadas para un pedido que no existe. Las bases de datos relacionales resuelven esto con **transacciones**, un mecanismo estándar que confirma varios cambios juntos o ninguno, y el capítulo [7](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html) explica las bases **OLTP** (*Online Transaction Processing*, procesamiento de transacciones en línea), hechas para registrar transacciones.

*Diagrama: **Una transacción es todo o nada.** A la izquierda, cuando todo sale bien: reservar 80 cajas de P01 y 40 de P05, registrar el pedido PED-2027-148392 y descontar el cupo de crédito de la cadena; al final se confirma y los tres cambios se guardan juntos. A la derecha, cuando falla el tercer paso por crédito insuficiente: se deshacen los dos primeros y nada queda a medias.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/02-tipos-de-sistemas.html#02-diagrama-3))

## Sistemas de información gerencial (MIS) y reportes

El jefe de un área no necesita ver cada transacción: necesita **resúmenes**. Un **sistema de información gerencial** (MIS) toma lo que registran los TPS y lo entrega agrupado, para controlar: ventas por región, pedidos pendientes, gastos contra presupuesto. Su salida clásica es el **reporte** (*report*): el informe semanal de ventas, el cierre mensual, la lista de pedidos atrasados.

Hay tres clases de reporte, y sirven para cosas distintas:

- El **reporte periódico** se entrega siempre con la misma forma: el informe de ventas de la semana.
- El **reporte por excepción** muestra solo lo que se salió de lo normal: «los pedidos con más de 24 horas sin despachar». Quien lo recibe no tiene que revisar los 4.000 pedidos del día, sino los pocos que importan.
- El **reporte a demanda** se pide cuando hace falta: «¿cuántas cajas de P05 se vendieron a las cadenas del sur en septiembre?».

Hace unas décadas, un MIS era un listado impreso que llegaba el lunes. Hoy es un tablero del **BI** (*Business Intelligence*, inteligencia de negocios) al que se entra desde el navegador, y en Alimentos Ejemplo es, por ejemplo, el tablero «Ventas · semana» que usan Marcela Bustos y Valeria Saavedra. La idea es la misma: transformar muchas transacciones en pocos números que permitan **controlar**. En 1971, Anthony Gorry y Michael Scott Morton (*A Framework for Management Information Systems*, *Sloan Management Review*) propusieron cruzar los niveles de Anthony con el grado de estructura de la decisión. Un MIS funciona bien con las decisiones **estructuradas**, aquellas en las que se sabe de antemano qué mirar y qué hacer: si el atraso pasa de 24 horas, se llama a la bodega. Para las menos estructuradas hacía falta otra cosa.

## Sistemas de apoyo a la decisión (DSS) y para la dirección (EIS)

Una **decisión semiestructurada** tiene una parte que se puede calcular y otra que depende del criterio: ¿subimos el precio de las galletas? Se puede calcular qué pasa con el margen con cierta elasticidad, pero no está escrito qué es lo mejor. Para estas decisiones, Gorry y Scott Morton propusieron en 1971 los **sistemas de apoyo a la decisión** (DSS), que Peter Keen y Scott Morton desarrollaron en el libro *Decision Support Systems: An Organizational Perspective* (1978). Un DSS combina datos, un **modelo** (una representación matemática del problema) y una forma de hacer preguntas del tipo «¿qué pasa si…?» (*what-if analysis*, análisis de escenarios).

En Alimentos Ejemplo hay dos ejemplos pequeños y reales. Valeria usa un simulador que calcula el EBITDA como unidades × (precio − 25,50) − 29 millones: con la elasticidad base de −1,5, un alza de precio de 5 % deja el EBITDA en US$20,95 M, frente a los 20 M de la base, y con una elasticidad de −2,0 el resultado baja a 19,60 M. Y Sebastián Prieto, el gerente de compras, usa un comparador de proveedores: con pesos de 50 % al precio, 30 % al plazo y 20 % a la calidad, gana el proveedor que obtiene 7,60; con más peso a la calidad, gana otro. El DSS no decide: **muestra qué cambia si cambian los supuestos**, y la persona decide.

En el extremo de arriba están los **sistemas de información para la dirección** (EIS). Nacieron en los años ochenta de una idea de John Rockart: los ejecutivos no necesitan todos los datos, sino los pocos que corresponden a los **factores críticos de éxito** (el artículo de 1979 en *Harvard Business Review*, «Chief executives define their own data needs»). Un EIS entrega pocos indicadores, en forma muy visual (semáforos, tendencias), con la posibilidad de **bajar al detalle** (*drill-down*) cuando algo no cuadra. En Alimentos Ejemplo es el tablero «Alimentos Ejemplo hoy», con siete indicadores, que mira Ricardo Benavides. Los tableros se tratan a fondo en el curso [«Tableros de indicadores»](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html).

*Diagrama: **Los cuatro tipos en cuatro tarjetas.** TPS (registrar): «¿hay cajas para este pedido?», lo usan asistentes y operarios, el ejemplo es el ERP y el WMS. MIS (controlar): «¿cuánto vendimos por región esta semana?», lo usan los jefes, el ejemplo es el tablero «Ventas · semana». DSS (decidir): «¿qué pasa con el EBITDA si subimos el precio?», lo usan gerentes y analistas, el ejemplo es el simulador de precio y el asistente de cotizaciones. EIS (dirigir): «¿cómo vamos frente al plan?», lo usan la dirección y la junta, el ejemplo es el tablero «Alimentos Ejemplo hoy».* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/02-tipos-de-sistemas.html#02-diagrama-4))

El siguiente laboratorio te pide mirar once preguntas y elegir qué tipo de sistema las contesta, con un mapa que muestra dónde cae cada una por nivel y por estructura:

> **Laboratorio interactivo: ¿Qué pregunta responde?**
>
> Lee cada pregunta de Alimentos Ejemplo y elige el tipo de sistema que la contesta: TPS, MIS, DSS, EIS o conocimiento y colaboración. El mapa muestra dónde cae la pregunta según el nivel de la organización y qué tan estructurada es la decisión; al responder se marca la zona correcta y el laboratorio explica por qué y qué sistema de la empresa lo hace hoy.
>
> Once preguntas de Alimentos Ejemplo (empresa ficticia). Elige el tipo de sistema que la contesta; el mapa muestra dónde cae la pregunta: nivel de la organización y qué tan estructurada es la decisión. Algunas preguntas las contesta un sistema distinto del que supones.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/02-tipos-de-sistemas.html#02-lab-2

## Sistemas de gestión del conocimiento, de colaboración y sistemas expertos

No todo lo que una empresa necesita saber está en una tabla. El «cómo se arregla un sellado defectuoso» vive en la cabeza del supervisor de planta con 20 años de experiencia; la forma en que se negocia con una cadena, en lo que sabe Marcela Bustos. Ikujiro Nonaka y Hirotaka Takeuchi (*The Knowledge-Creating Company*, 1995) distinguieron el **conocimiento explícito** (*explicit knowledge*, el que se puede escribir: un manual, una receta) del **tácito** (*tacit knowledge*, el que se tiene pero cuesta decir: el pulso para ajustar una máquina). Los sistemas de **gestión del conocimiento** (*knowledge management systems*) intentan capturar lo primero y facilitar el paso de lo segundo: bases de procedimientos, directorios de expertos, wikis internas.

Los sistemas de **colaboración** (*collaboration systems*) son los que permiten trabajar juntos: correo, chat, videollamadas, archivos compartidos, calendarios. En Alimentos Ejemplo es la suite de oficina de 2020, una aplicación en la nube. Es el sistema más usado por todas las áreas y el que menos se mira como «sistema de información». Productos del mercado «a diciembre de 2026» que cumplen este papel: Microsoft 365, Google Workspace (colaboración) y Confluence o Notion (conocimiento).

Los **sistemas expertos** (*expert systems*) son un intento más antiguo: capturar el criterio de un experto como un conjunto de reglas «si… entonces…». MYCIN, de la Universidad de Stanford en los años setenta, recomendaba antibióticos a partir de reglas; XCON (también llamado R1), de Digital Equipment Corporation a comienzos de los ochenta, revisaba los pedidos de computadoras y decidía su configuración. Hoy casi nadie vende un «sistema experto» con ese nombre, pero la idea sigue viva dentro de los **motores de reglas** (*rules engines*): la regla de control de crédito del ERP, que retiene un pedido si el valor supera el cupo disponible, es un pequeño sistema experto. Y la **inteligencia artificial** (IA, *artificial intelligence*) generativa, que verás en el capítulo [16](https://aaramirez.github.io/sistemas-de-informacion/16-ia-en-los-sistemas.html), retoma la meta de capturar criterio por otro camino.

## La clasificación por función: ventas, compras, producción, finanzas y personas

La clasificación por niveles responde a «quién decide». La **clasificación por función** responde a «de qué parte del negocio se trata». Los libros de sistemas de información suelen agrupar así los sistemas funcionales: ventas y mercadeo, abastecimiento (compras y logística), producción, finanzas y contabilidad, y personas (recursos humanos). Cruzar las dos clasificaciones da una **matriz** donde cada aplicación tiene una casilla.

La figura ubica las aplicaciones de Alimentos Ejemplo en esa matriz. Mira primero dónde está lleno y luego dónde no:

*Diagrama: **Matriz de las aplicaciones de Alimentos Ejemplo por nivel y función.** Seis filas (ventas, abastecimiento y logística, producción, finanzas, personas y transversal) y tres columnas (operativo, táctico y estratégico). En verde, los sistemas; en naranja con línea punteada, las hojas o herramientas fuera de TI; con línea punteada gris, las celdas sin sistema propio. Ventas está llena en lo operativo; producción solo tiene sensores en lo operativo y una hoja en lo táctico, y calidad y lotes viven en hojas y papel; personas depende de una herramienta contratada sin pasar por TI. La columna estratégica está casi vacía salvo el tablero de la dirección.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/02-tipos-de-sistemas.html#02-diagrama-2))

Hay tres cosas que se ven. Primero, **lo operativo está bien cubierto en ventas y logística**: son las funciones en las que la empresa invirtió primero, desde la tienda en línea hasta el TMS. Segundo, **los huecos reales están en producción y en personas**: la planificación de la demanda y de la producción es una hoja de cálculo (`plan_produccion_semanal.xlsx`), el laboratorio de calidad y la trazabilidad de lotes son hojas y papel, y la selección y el desempeño de personas están en una herramienta que contrató el área sin pasar por TI. Tercero, **el nivel estratégico no tiene sistemas propios por función**: lo atiende el tablero de la dirección, que se alimenta del almacén de datos. Eso es normal: la dirección mira toda la empresa, no una función. El laboratorio de la pirámide te deja armar esta matriz y ver qué queda sin cubrir según tu propia clasificación.

> **Laboratorio interactivo: La pirámide de sistemas**
>
> Elige una aplicación de Alimentos Ejemplo y ponla en la celda que le corresponde por función y nivel. Cada vez que la ubiques, el laboratorio compara tu elección con la del curso y explica por qué. Al terminar, las celdas sin nada aparecen en rojo y las que solo tienen hojas o herramientas fuera de TI, en naranja: esos son los huecos que Ricardo Sandoval llevará al plan. «Ubicar todo según el curso» muestra la matriz completa.
>
> Elige una aplicación de la lista y luego la celda donde la pondrías (cada celda es una función de la empresa en un nivel de decisión). Las celdas en rojo no tienen nada; las naranjas solo tienen hojas o herramientas fuera de TI. Alimentos Ejemplo es una empresa ficticia y los sistemas se nombran sin marca.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/02-tipos-de-sistemas.html#02-lab-1

### Práctica (en el navegador): Clasifica las aplicaciones de tu área por nivel y función

Abre una hoja de cálculo en línea gratuita (Google Sheets, LibreOffice en línea o Excel en el navegador) y arma la matriz de este capítulo para tu propia área. No uses datos reales ni confidenciales: basta el nombre de la aplicación.

1. Escribe en la primera columna todas las aplicaciones y herramientas que usas en una semana: sistemas, hojas de cálculo, correo, chats, portales de proveedores. Anota de diez a veinte.
2. Agrega tres columnas: **nivel** (operativo, táctico o estratégico), **función** (ventas, abastecimiento y logística, producción, finanzas, personas o transversal) y **tipo** (TPS, MIS, DSS, EIS, conocimiento o colaboración).
3. Agrega una columna **¿quién la compró o la armó?**: TI, el área o una persona.
4. Construye una tabla dinámica (o cuenta a mano) con nivel en las filas y función en las columnas, y marca las celdas vacías.

**Qué observar:** en qué nivel tienes más herramientas y en cuál casi ninguna; cuántas de las herramientas que decides con ellas (táctico y estratégico) son hojas armadas por una persona; y qué casillas vacías corresponden a decisiones que hoy tomas «de memoria». Son las casillas de tu propio plan de sistemas.

## Por qué hoy las fronteras se borran: el ERP, el BI y la IA

La clasificación clásica es de los años sesenta a ochenta, cuando cada tipo de sistema era una máquina distinta, con programas distintos y personas distintas. Hoy no es así, por tres razones:

- **El ERP incluye sus propios reportes y tableros.** Un ERP moderno es TPS (registra el pedido) y MIS (muestra los pedidos del día) y, cada vez más, trae un modelo de analítica integrado. Los productos de planificación de recursos del mercado a diciembre de 2026, como SAP S/4HANA, Oracle NetSuite, Microsoft Dynamics 365 u Odoo, incluyen tableros dentro del propio sistema.
- **El BI de autoservicio** puso en manos de los jefes herramientas de analítica con modelos, simulaciones y **capas semánticas** (*semantic layers*: definiciones comunes que traducen las tablas a términos del negocio, como «venta neta» o «cliente activo») que antes eran de especialistas. Productos del mercado a diciembre de 2026, como Power BI, Tableau, Looker o Qlik, conectan con el ERP casi en tiempo real. Los tipos de analítica (descriptiva, diagnóstica, predictiva y prescriptiva) los explica el curso [«Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html) y el capítulo [9](https://aaramirez.github.io/sistemas-de-informacion/09-sistemas-para-decidir.html) de este.
- **La IA generativa** agrega la conversación: se le pregunta al sistema en lenguaje natural, y puede, además de contestar, **hacer cosas** en otros sistemas.

*Diagrama: **Las fronteras entre ERP, BI e IA se superponen.** Tres círculos: el ERP, el BI y la IA. En la intersección del ERP y el BI, el ERP trae sus reportes y el BI lee transacciones casi en tiempo real. En la del BI y la IA, se le pregunta al BI en lenguaje natural. En la del ERP y la IA, un asistente crea el pedido en el ERP. En el centro, el asistente de cotizaciones, que compara proveedores (decide) y registra la orden (transacciona) dentro del flujo de compras del ERP.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/02-tipos-de-sistemas.html#02-diagrama-5))

El asistente de cotizaciones de Alimentos Ejemplo es un buen ejemplo de frontera borrosa. Ayuda al comprador a **decidir** (compara cotizaciones: un DSS) y, dentro del mismo flujo del ERP, **registra** la orden (un TPS). Es un sistema solo, y cae en dos casillas de la matriz. Por eso, para el trabajo de Ricardo Sandoval, la clasificación sirve para **preguntar** («¿qué decisión apoya y de qué nivel?») y no para **comprar** («este producto es un MIS»). Un buen criterio práctico es identificar en cada aplicación su **función principal**, anotar sus funciones secundarias y no pelear por la casilla única.

> **En la práctica.** Hoy se habla de tipos de sistemas más por **capas de una plataforma** que por categorías de productos. Una empresa tiene un núcleo transaccional (ERP, CRM, almacén y transporte), una capa de datos (almacén de datos o *lakehouse*, un lago de datos con el orden de un almacén; tema del capítulo [7](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html)), una capa de análisis (BI y modelos) y una capa de interacción (portales, asistentes). Los marcos de arquitectura que ordenan esas capas, como **TOGAF** (*The Open Group Architecture Framework*, un método para planear la arquitectura de una empresa) y **ArchiMate** (un lenguaje gráfico para dibujarla), son tema del capítulo [10](https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html). Los nombres de productos de esta sección son solo ejemplos públicos del mercado a diciembre de 2026, y no una recomendación.

La idea clave: **Cada tipo de sistema responde a un nivel de decisión: registrar, controlar, decidir o dirigir.**

### Pruébate

- **¿Qué pregunta de una gerente contesta un MIS y cuál un DSS?**
  Respuesta: Un MIS contesta preguntas de control con datos que ya existen y decisiones estructuradas: «¿cuánto vendimos por región esta semana?». Un DSS apoya decisiones semiestructuradas con un modelo y supuestos: «¿qué pasa con el EBITDA si subimos el precio 5 %?».
- **¿Por qué una transacción debe ser «todo o nada»?**
  Respuesta: Porque si falla un paso (por ejemplo, el crédito) y los anteriores quedan hechos, el sistema queda inconsistente: cajas reservadas para un pedido que no existe. Por eso se confirman todos los pasos juntos o se deshacen todos.
- **¿Qué sistemas de Alimentos Ejemplo son del nivel operativo y cuáles del estratégico?**
  Respuesta: Operativo: ERP, WMS, TMS, CRM, punto de venta, preventa y tienda en línea. Estratégico: el tablero «Alimentos Ejemplo hoy» para la dirección.
- **Menciona dos huecos reales en la matriz de Alimentos Ejemplo.**
  Respuesta: La planificación de la producción (una hoja de cálculo) y el laboratorio de calidad con la trazabilidad de lotes (hojas y papel); también la selección y el desempeño de personas, que están en una herramienta contratada sin pasar por TI.
- **¿Por qué hoy cuesta ubicar una aplicación en una sola casilla?**
  Respuesta: Porque el ERP trae reportes, el BI hace análisis casi en tiempo real y la IA conversa y actúa. Un producto como el asistente de cotizaciones decide y también registra, así que cae en dos tipos a la vez.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **elasticidad precio de la demanda** y qué significa una elasticidad de −1,5?
   Pista: busca «elasticidad precio demanda explicación».
2. ¿Qué es una **base de datos relacional** y por qué sirve para las transacciones?
   Pista: busca «base de datos relacional qué es explicación sencilla».
3. ¿Qué es un **tablero con semáforos** y quién define cuándo un indicador está en rojo?
   Pista: busca «semáforo indicadores umbrales».
4. ¿Qué significa **ACID** en una base de datos y qué propiedades agrega a «todo o nada»?
   Pista: busca «ACID propiedades base de datos explicación».
5. ¿Qué son los **factores críticos de éxito** y cómo se identifican en una empresa?
   Pista: busca «factores críticos de éxito Rockart».

### Para saber más

- [«Tableros de indicadores»: para qué sirve un tablero](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html) · curso hermano
- [«Analítica de datos para el negocio»: los cuatro tipos de analítica](https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html) · curso hermano
- [«Sistemas ERP»: de las hojas al sistema único](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) · curso hermano
- [Sistema de información gerencial (Wikipedia)](https://es.wikipedia.org/wiki/Sistema_de_informaci%C3%B3n_gerencial) · artículo de referencia
- [Decision support system (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Decision_support_system) · artículo de referencia
- [Sistema experto (Wikipedia)](https://es.wikipedia.org/wiki/Sistema_experto) · artículo de referencia
