---
titulo: "Arquitectura empresarial: TOGAF, Zachman, capacidades y ArchiMate"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 10 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Arquitectura empresarial: TOGAF, Zachman, capacidades y ArchiMate

*Con el inventario de 58 aplicaciones sobre la mesa, Ricardo Sandoval necesita una conversación con los dueños de cada área que no sea una discusión de programas. Lorena Vidal, analista de procesos y arquitectura de su equipo, propone otra pregunta: ¿qué sabe hacer la empresa, qué tan bien lo hace y qué tecnología lo sostiene? Este capítulo explica la arquitectura empresarial, sus cuatro capas, los marcos de Zachman y TOGAF, la notación ArchiMate y, sobre todo, el mapa de capacidades, con el que Lorena encuentra dos puntos calientes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html.

Es la semana del lunes 8 al viernes 12 de noviembre de 2027. **Ricardo Sandoval**, jefe de TI (*Information Technology*, tecnología de la información) de **Alimentos Ejemplo**, ya tiene el [inventario del capítulo 5](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html): 58 aplicaciones, 24 hojas de cálculo críticas, 13 sistemas núcleo, 17 aplicaciones contratadas por las áreas sin pasar por TI. Es una lista fiel y, para los dueños de las áreas, casi inútil: **Federico Lagos**, el director de operaciones, no quiere discutir qué hace una aplicación; quiere saber si el almacén va a aguantar la temporada alta. **Marcela Bustos** tampoco quiere hablar de módulos del CRM (*Customer Relationship Management*, gestión de la relación con clientes); quiere pedidos que lleguen completos. Ricardo Sandoval le pide ayuda a **Lorena Vidal**, la analista de procesos y arquitectura de su equipo, la misma que modeló el proceso de compras en BPMN (*Business Process Model and Notation*, notación para modelar procesos) en el [capítulo 6](https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html). Lorena propone cambiar la pregunta: en vez de «qué aplicaciones tenemos», «qué sabe hacer esta empresa, qué tan bien lo hace y qué tecnología lo sostiene». El lunes 15 de noviembre le entrega a Ricardo Sandoval un mapa de doce capacidades con dos puntos calientes. Todo el ejemplo es sintético: la empresa, las personas y las cifras son ficticias. Este capítulo es el dueño de los marcos de arquitectura; la teoría de sistemas que los inspira está en «Teoría de sistemas» (en preparación, [temario](https://aaramirez.github.io/teoria-de-sistemas/temario.html)).

## Para qué sirve la arquitectura empresarial

Piensa en una ciudad. Nadie diseña una ciudad casa por casa: hay un **plano regulador** que decide dónde van las zonas de vivienda y de industria, por dónde pasan las calles, el agua y la luz, y qué se puede construir en cada lugar. El urbanista no dibuja las casas, pero sin su plano cada propietario construye como quiere, y diez años después hay calles sin salida, tuberías cruzadas y barrios que no se pueden conectar. Una empresa con 58 aplicaciones elegidas una por una, cada una por la urgencia de su área, es esa ciudad sin plano.

> **Imagínalo así.** El plano regulador de una ciudad. No dice cómo es cada casa; dice qué zonas existen, cómo se conectan y qué reglas se respetan al construir. La **arquitectura empresarial** (*enterprise architecture*, EA) es el plano regulador de la empresa: describe cómo se relacionan lo que el negocio hace, los datos que maneja, las aplicaciones que usa y la tecnología en que corren, hoy y como se quiere que sean mañana, y las reglas para llegar de una a otra.

La arquitectura empresarial responde cuatro preguntas que ninguna aplicación sola puede responder:

1. **¿Qué tenemos?** El estado actual, dibujado de una manera que entiendan el negocio y TI. El inventario es la materia prima; la arquitectura lo ordena.
2. **¿Qué necesita el negocio?** La arquitectura objetivo, que sale de la estrategia (en Alimentos Ejemplo, el plan 2027–2031 de [«Planificación estratégica en América Latina»](https://aaramirez.github.io/planificacion-estrategica/)) y no de lo que ofrece un proveedor.
3. **¿Cuál es la brecha?** La diferencia entre las dos, que es la lista de cosas por hacer. De esa lista sale la cartera de iniciativas del [capítulo 11](https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html) y el plan del capítulo 17.
4. **¿Qué reglas nos damos?** Principios y estándares para que cada decisión pequeña (elegir un SaaS (*Software as a Service*, software como servicio), crear una integración, guardar un dato) empuje en la misma dirección.

Quienes más la necesitan no son los arquitectos sino los directivos: el arquitecto es el traductor entre «qué quiere el negocio» y «qué se puede construir». Si la traducción no existe, ocurre lo del [capítulo 8](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html): 31 conexiones punto a punto entre 13 sistemas, de las cuales ninguna fue una decisión de arquitectura y todas fueron una solución urgente.

No es un ejercicio de dibujo. Un diagrama que nadie usa para decidir es decoración. Una arquitectura sirve cuando cambia una decisión: «no contratamos esta herramienta porque ya tenemos una que cubre esa capacidad», «el WMS (*Warehouse Management System*, sistema de gestión de almacenes) se reemplaza antes que el ERP (*Enterprise Resource Planning*, planificación de recursos empresariales) porque la capacidad de almacenar y despachar es más débil y más importante». Todo el capítulo busca esas decisiones.

## Las cuatro capas: negocio, datos, aplicaciones y tecnología

La arquitectura empresarial se acostumbra a describir en **cuatro capas** (o «dominios»), cada una apoyada en la de abajo. Es la división que usa TOGAF (*The Open Group Architecture Framework*, marco de arquitectura de The Open Group), el marco del que se habla más abajo, y también la de ArchiMate:

| Capa | Qué contiene | Ejemplo en Alimentos Ejemplo |
|---|---|---|
| **Negocio** (*business*) | Capacidades, procesos, roles, organización, productos y servicios | La capacidad «Almacenar y despachar» y sus procesos: recibir, ubicar, preparar, despachar |
| **Datos** (*data*) | Los datos que la empresa necesita y cómo se organizan; quién es dueño de cada uno | Inventario por ubicación, pedido a preparar, guía de despacho |
| **Aplicaciones** (*application*) | Los sistemas que procesan esos datos y apoyan los procesos | El WMS, el ERP (inventario contable), el TMS (*Transportation Management System*, gestión del transporte) |
| **Tecnología** (*technology*) | Servidores, redes, dispositivos, plataformas y servicios de nube en que corren las aplicaciones | Servidores propios de la sala de cómputo, lectores de mano, red inalámbrica de la bodega |

Datos y aplicaciones se juntan a veces bajo el nombre de **arquitectura de sistemas de información** (la «C» de la fase C de TOGAF). La regla de lectura es: cada capa **sirve** a la de arriba y **depende** de la de abajo. Si cambia el negocio (una nueva regla de etiquetado frontal, un cliente que pide trazabilidad por lote), se pregunta qué datos y aplicaciones deben cambiar. Si cambia la tecnología (el WMS pierde el soporte del fabricante el 31 de diciembre de 2028), se pregunta qué capacidades del negocio se ven afectadas, y ahí aparece lo que el inventario por sí solo no muestra: el WMS no es «una aplicación vieja», es **la capacidad de despachar 8.000 cajas por día hábil**.

*Diagrama: **Una capacidad atraviesa las cuatro capas.** Cuatro franjas apiladas, de arriba abajo: negocio (la capacidad «Almacenar y despachar» con sus cuatro procesos: recibir, ubicar, preparar y despachar), datos (inventario por ubicación, pedido a preparar y guía de despacho), aplicaciones (WMS, ERP y TMS) y tecnología (servidores de la sala de cómputo, lectores de mano y red de la bodega). Flechas hacia arriba indican «sostiene». Una etiqueta roja marca el WMS: fin del soporte el 31-12-2028.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html#10-diagrama-1))

> **Laboratorio interactivo: Capas: de una capacidad a la tecnología que la sostiene**
>
> Elige una de las doce capacidades de Alimentos Ejemplo y mira, capa por capa, qué procesos, datos, aplicaciones y tecnología la sostienen. Debajo elige un sistema núcleo y mira cuántas capacidades dependen de él: por ejemplo, prueba el ERP y después el WMS, y compara. Una aplicación que sostiene muchas capacidades merece más protección y más cuidado en cada cambio.
>
> Datos sintéticos de Alimentos Ejemplo. Los sistemas se nombran sin marca. Las hojas de cálculo y el papel cuentan como aplicaciones informales: se marcan con borde punteado.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html#10-lab-1

## El marco de Zachman: seis preguntas por seis perspectivas

El primer marco de arquitectura empresarial lo publicó **John Zachman** en 1987 en el *IBM Systems Journal* («A framework for information systems architecture»), cuando las empresas empezaban a tener demasiados sistemas para entenderlos todos. Su idea es sencilla y vale hasta hoy: **una misma empresa se describe con distintas preguntas y desde distintas perspectivas**, y cada combinación produce un tipo de descripción diferente.

- Las **preguntas** (columnas) son las del periodista: *qué* (los datos y las cosas), *cómo* (los procesos), *dónde* (los lugares y la distribución), *quién* (las personas y organizaciones), *cuándo* (los tiempos y eventos) y *por qué* (los motivos y las metas). La primera versión de 1987 tenía solo las tres primeras; las demás se agregaron después.
- Las **perspectivas** (filas) son las de quienes miran: el ejecutivo que define el alcance, el gerente que define el negocio, el arquitecto que diseña el sistema, el ingeniero que elige la tecnología, el técnico que construye y, al final, la empresa ya funcionando. Cada fila es más concreta que la anterior.

La cuadrícula de 6 por 6 da 36 celdas. Zachman la llama **taxonomía** (clasificación), no método: no dice en qué orden llenarla ni cuáles celdas hacen falta. Sirve para dos cosas: darle un lugar a cada descripción (un diagrama de procesos va en «cómo», perspectiva del negocio; el modelo de datos físico, en «qué», perspectiva del técnico) y descubrir lo que falta («tenemos modelos de datos, pero ninguna descripción de quién es responsable de cada dato»). Hoy su organización mantiene el marco y su versión actual se llama «Zachman Framework for Enterprise Architecture»; en la práctica pocas empresas llenan las 36 celdas, y la mayoría lo usa como lista de comprobación.

*Diagrama: **El marco de Zachman.** Una cuadrícula con seis columnas (qué, cómo, dónde, quién, cuándo, por qué) y seis filas de perspectivas (ejecutiva, del negocio, del arquitecto, del ingeniero, del técnico y la empresa en funcionamiento). Se resaltan las celdas de la fila del negocio con el ejemplo de Alimentos Ejemplo: cliente, pedido y producto; el proceso de pedido a cobro; el centro de distribución y las bodegas; las áreas y sus roles; el cierre mensual y la carga de las 02:00; y el plan 2027–2031.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html#10-diagrama-2))

Una advertencia para el lector que no es arquitecto: no necesitas memorizar la cuadrícula. Quédate con la idea de que **«el modelo» no existe**: hay un modelo por pregunta y por perspectiva, y los problemas empiezan cuando una persona mira una celda y cree que vio la empresa entera.

## TOGAF y su método de desarrollo de la arquitectura (ADM)

**TOGAF** es el marco de arquitectura empresarial más difundido. Nació en 1995, a partir de un marco del Departamento de Defensa de Estados Unidos, y lo mantiene **The Open Group**, un consorcio de la industria. La edición vigente a diciembre de 2026 es el **TOGAF Standard, 10th Edition**, publicada en 2022; compruébalo en [la página oficial](https://www.opengroup.org/togaf), porque cambia con el tiempo. A diferencia de Zachman, TOGAF sí es un **método**: lo central es el **ADM** (*Architecture Development Method*, método de desarrollo de la arquitectura), un ciclo de fases que lleva de la visión a la implementación y vuelve a empezar.

Las fases del ADM son:

| Fase | Nombre | Qué responde |
|---|---|---|
| Preliminar | Preparación | ¿Quién hace la arquitectura, con qué principios y con qué apoyo de la dirección? |
| A | Visión de la arquitectura | ¿Qué queremos lograr y para quién? Alcance, partes interesadas y el valor esperado |
| B | Arquitectura de negocio | ¿Cómo es el negocio hoy y cómo debe ser? Capacidades, procesos, organización |
| C | Arquitecturas de sistemas de información | ¿Qué datos y qué aplicaciones hacen falta? (C1 datos, C2 aplicaciones) |
| D | Arquitectura de tecnología | ¿Qué infraestructura, plataformas y nube necesitamos? |
| E | Oportunidades y soluciones | ¿Qué proyectos cierran la brecha? ¿Comprar, construir o suscribir? |
| F | Planificación de la migración | ¿En qué orden y con qué costos? Hoja de ruta |
| G | Gobierno de la implementación | ¿Se construye lo que se diseñó? Control de conformidad |
| H | Gestión del cambio de la arquitectura | ¿Cambió algo que obliga a revisar? Y se vuelve a empezar |
| Centro | Gestión de requisitos | Alimenta todas las fases y recibe sus cambios |

Mirado con ojo de gestor, el ADM es **el plan de sistemas de este curso**: el inventario del [capítulo 5](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html) es el estado actual de las fases C y D, y el mapa de capacidades de este capítulo, el de la fase B; el plan 2028–2030 del capítulo 17 es lo que producen las fases E y F; y el comité de tecnología del capítulo 11 hace de fase G (¿se está construyendo lo acordado?). No hace falta seguir TOGAF al pie de la letra: la propia documentación dice que se adapta al tamaño de la empresa. Alimentos Ejemplo usa de él el ciclo, el vocabulario de capas y la idea de brecha, y nada de su certificación, sus plantillas largas ni sus catálogos completos.

*Diagrama: **El ciclo del ADM de TOGAF.** Ocho fases dispuestas en círculo, de la A a la H en el sentido del reloj, con la fase preliminar al lado y la gestión de requisitos en el centro. Cada fase lleva su nombre y su pregunta clave. Junto a cada una, una pequeña nota dice dónde cae el trabajo de Alimentos Ejemplo: A y B en el diagnóstico y el mapa de capacidades, C y D en el inventario, E y F en el plan 2028–2030 y G en el comité de tecnología.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html#10-diagrama-3))

> **En la práctica.** TOGAF y Zachman son marcos de **referencia**, no productos: no se instalan. Los productos son las **herramientas de arquitectura**, que guardan el inventario y las relaciones y dibujan el mapa. A diciembre de 2026, ejemplos del mercado: **Archi** (gratuita y de código abierto, para ArchiMate), **BiZZdesign**, **Sparx Enterprise Architect**, **SAP LeanIX** y **Ardoq**. Muchas empresas empiezan con una hoja de cálculo y un dibujo, y compran una herramienta cuando el inventario se vuelve difícil de mantener actualizado. La herramienta no hace la arquitectura: guarda el trabajo de las personas que la hacen.

## El mapa de capacidades del negocio

Hay un problema con describir la empresa por sus procesos o por su organigrama: **cambian**. Un proceso se rediseña cada pocos años; una gerencia se divide o se fusiona; una aplicación se reemplaza. En cambio lo que la empresa *sabe hacer* es mucho más estable. Una **capacidad del negocio** (*business capability*) es algo que la empresa hace, o puede hacer, para lograr un resultado: «comprar y gestionar proveedores», «almacenar y despachar», «atender reclamos». Se nombra con un verbo y un objeto, no dice **cómo** se hace (eso es el proceso), ni **quién** lo hace (eso es la organización), ni **con qué** (eso es la aplicación).

> **Imagínalo así.** Las habilidades de un jugador de fútbol: pasar, regatear, rematar, defender. Un equipo puede cambiar de técnico, de camiseta y de táctica y las habilidades siguen siendo las mismas; lo que cambia es qué tan bien las tiene cada jugador. Mejorar un equipo empieza por decir qué habilidades faltan, no por comprar botines nuevos.

El **mapa de capacidades** (*capability map*) es una lista, agrupada y de un solo vistazo, de todas las capacidades de la empresa. Se arma por niveles: unas diez a veinte capacidades de **nivel 1** (las grandes), cada una con sus de nivel 2 y 3 cuando hace falta detalle. La metodología la sistematizó el *Business Architecture Guild* en su guía de conocimiento (BIZBOK, *Business Architecture Body of Knowledge*), y TOGAF usa el mismo concepto en su fase B. Un buen mapa cumple tres reglas:

1. **Es del negocio, no de TI.** Los nombres los entiende el director de operaciones sin pedir traducción. No aparece la palabra «sistema».
2. **Es completo y sin traslapes.** Cada cosa que la empresa hace cae en una sola capacidad.
3. **Es estable.** Si el mapa cambia cada vez que cambia el organigrama, no es un mapa de capacidades.

El mapa se vuelve herramienta de decisión cuando se **colorea**. A cada capacidad se le ponen dos notas:

- **Importancia** (de 1 a 5): cuánto depende de ella la estrategia. Se pregunta al negocio: «si esto falla o es mediocre, ¿se cae el plan 2027–2031?».
- **Madurez** (de 1 a 5): qué tan bien se hace hoy. Una escala de cinco niveles, inspirada en los modelos de madurez como CMMI (*Capability Maturity Model Integration*), con nombres simplificados de este curso (CMMI usa Inicial, Gestionado, Definido, Gestionado cuantitativamente y En optimización): 1 inicial (depende de personas y hojas sueltas), 2 repetible (se hace casi igual cada vez, pero sin norma común), 3 definida (hay proceso y sistema compartidos), 4 medida (se mide y se corrige) y 5 optimizada (mejora continua).

Lo que importa es la **brecha**: las capacidades de mucha importancia y poca madurez son los **puntos calientes**. Una regla sencilla de este curso, no un estándar, es multiplicar la importancia por lo que falta para llegar a 5: `importancia × (5 − madurez)`. Una capacidad de importancia 5 y madurez 2 puntúa 15, y una de importancia 3 y madurez 3, solo 6.

## ArchiMate y las herramientas del arquitecto

**ArchiMate** es el lenguaje gráfico estándar para dibujar una arquitectura empresarial. También lo mantiene The Open Group; la versión que se usa a diciembre de 2026 es la **3.2** (2022), y su especificación está en [la documentación pública](https://pubs.opengroup.org/architecture/archimate3-doc/). Es a la arquitectura lo que BPMN es a los procesos: un conjunto fijo de símbolos con significado, para que quien lee un diagrama de otra empresa lo entienda igual. Tiene tres rasgos que conviene conocer:

- **Capas.** Negocio, aplicación y tecnología, con color convencional (amarillo, azul y verde), más extensiones para estrategia (donde viven las capacidades), motivación (metas y principios) e implementación y migración (proyectos y brechas).
- **Elementos.** En cada capa hay quien actúa (un rol, una aplicación, un servidor), lo que se hace (un proceso, un servicio) y la información que se maneja (un objeto de negocio, un objeto de datos).
- **Relaciones.** Pocas y precisas: **sirve** (un servicio sirve a un proceso), **realiza** (una aplicación realiza un servicio), **asigna** (un rol hace un proceso), **flujo** y **dispara** (de un paso a otro), **accede** (un proceso lee o escribe un objeto de datos).

El valor de ArchiMate está en poder preguntarle al modelo cosas que un dibujo suelto no contesta: «si este servidor se apaga, ¿qué aplicaciones, qué procesos y qué capacidades se ven afectados?». Es el análisis de impacto del laboratorio 1, hecho con una herramienta. Para el pedido de La Plaza que recorrió el [capítulo 1](https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html), basta un diagrama de tres capas: el proceso «Recibir y despachar el pedido», el servicio de «Control de crédito» que ofrece el ERP, el WMS que prepara el despacho, y los servidores propios y la nube del proveedor de EDI (*Electronic Data Interchange*, intercambio electrónico de datos) donde corren.

*Diagrama: **Un pedido en el estilo de ArchiMate.** Tres franjas con los colores convencionales. Arriba, el negocio (amarillo): el rol «Asistente de ventas», el proceso «Recibir y despachar el pedido» y el objeto «Pedido». En medio, las aplicaciones (azul): el EDI, el ERP con su servicio «Control de crédito» y el WMS con su servicio «Preparar y despachar». Abajo, la tecnología (verde): la nube del proveedor de EDI, los servidores de la sala de cómputo de la planta y los lectores de mano. Las flechas son las relaciones: asigna, sirve, realiza y flujo. El dibujo sigue la idea de ArchiMate, no todos sus símbolos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html#10-diagrama-4))

## El mapa de capacidades de Alimentos Ejemplo

En los cinco días del 8 al 12 de noviembre, Lorena Vidal hace cinco talleres de una hora con los dueños de cada área y con las personas que hacen el trabajo, y les pone la pregunta de siempre: «¿qué sabe hacer esta empresa para cumplir el plan, y qué tan bien lo hace hoy?». Parte de las doce capacidades de nivel 1 que salen de la cadena de valor del [capítulo 4](https://aaramirez.github.io/sistemas-de-informacion/04-el-valor-de-la-informacion.html) y las ajusta con ellos. La **importancia** se decide con una regla escrita en la pared: 5 si el plan 2027–2031 depende de ella (Línea Balance, Material −10 %, País vecino desde 2029), 4 si sin ella se frena una de las prioridades, 3 si es necesaria pero reemplazable. La **madurez** se decide con evidencia, no con opiniones: un ejemplo de qué pasa en un día malo, quién lo sabe hacer, qué sistema lo apoya y qué se mide.

| # | Capacidad | Importancia | Madurez | Puntaje `i × (5 − m)` |
|---|---|---|---|---|
| 1 | Planificar la demanda y la producción | 5 | 2 | **15** |
| 2 | Comprar y gestionar proveedores | 5 | 3 | 10 |
| 3 | Fabricar y controlar la calidad | 5 | 3 | 10 |
| 4 | Almacenar y despachar | 5 | 2 | **15** |
| 5 | Transportar y entregar | 4 | 3 | 8 |
| 6 | Vender a cadenas y distribuidores | 5 | 3 | 10 |
| 7 | Vender en línea y en tiendas propias | 3 | 3 | 6 |
| 8 | Atender al cliente y sus reclamos | 4 | 2 | 12 |
| 9 | Gestionar las finanzas y el cierre | 4 | 3 | 8 |
| 10 | Gestionar a las personas | 4 | 2 | 12 |
| 11 | Gestionar datos e indicadores | 4 | 2 | 12 |
| 12 | Gestionar la tecnología y la seguridad | 4 | 2 | 12 |

Los **dos puntos calientes** son la 1 y la 4, de importancia 5 y madurez 2:

- **Planificar la demanda y la producción.** Importancia 5 porque la Línea Balance (productos sin sellos) y el material más barato dependen de producir lo que se vende. Madurez 2 porque no hay sistema: el plan sale de `plan_produccion_semanal.xlsx`, una hoja que mantiene una persona, y la demanda se estima con la experiencia de operaciones y de ventas por separado. El inventario del capítulo 5 ya la había marcado como hueco; ahora se ve cuánto pesa. Es la capacidad que ataca la iniciativa de planificación de ventas y operaciones (*Sales and Operations Planning*, S&OP) que el comité mirará el 23 de noviembre.
- **Almacenar y despachar.** Importancia 5 porque el indicador estrella es OTIF (*On Time In Full*), pedidos completos a tiempo. Madurez 2 porque lo sostiene un sistema que pierde el soporte del fabricante el 31 de diciembre de 2028, está integrado por archivo a la tienda en línea cada cuatro horas y se rodea de papel. La ataca el reemplazo del WMS.

El mapa también cuenta lo que no es caliente. Las capacidades 8, 10, 11 y 12 tienen madurez 2 con importancia 4: son debilidades reales, pero ninguna frena hoy una prioridad del plan, así que se atienden después o con soluciones pequeñas. La capacidad 7 (vender en línea) está bien, y eso también es un resultado: no se invierte donde no hace falta. Y el mapa reparte la tecnología con una vista distinta a la del inventario. Por ejemplo, el ERP no es «una aplicación»: sostiene ocho de las doce capacidades y es el más crítico; el almacén de datos y el BI (*Business Intelligence*, inteligencia de negocios) sostienen la 11 y alimentan a casi todas las demás.

| Capacidad | Sistemas que la sostienen hoy | Hueco o riesgo |
|---|---|---|
| 1 Planificar | Hoja de producción semanal, almacén de datos y BI, ERP | Sin sistema de planificación |
| 2 Comprar | ERP, asistente de cotizaciones | Una hoja sigue viva |
| 3 Fabricar y calidad | Historiador de planta, ERP, hojas y papel del laboratorio | Sin trazabilidad de lotes |
| 4 Almacenar y despachar | WMS, ERP | Fin de soporte del WMS |
| 5 Transportar | TMS, WMS, ERP | — |
| 6 Vender a cadenas | CRM, EDI, app de preventa, ERP, una hoja de clientes | Duplicados y una hoja de crédito |
| 7 Vender en línea y tiendas | Tienda en línea, punto de venta | Inventario con 4 horas de retraso |
| 8 Atender reclamos | CRM, suite de oficina, TMS | Sin sistema propio |
| 9 Finanzas y cierre | ERP, BI, hoja de presupuesto | ERP local con renovación en 2029 |
| 10 Personas | Nómina en el ERP, herramienta de selección fuera de TI | Sin gobierno de TI sobre esa herramienta |
| 11 Datos e indicadores | Almacén de datos, BI | Sin catálogo ni capa semántica |
| 12 Tecnología y seguridad | Suite de oficina, hoja de inventario de aplicaciones, copias diarias, sala de cómputo | Sin sitio alterno |

*Diagrama: **El mapa de calor de capacidades de Alimentos Ejemplo.** Doce recuadros agrupados en tres franjas: cadena de suministro (1 a 5), mercado (6 a 8) y soporte (9 a 12). Cada recuadro muestra el nombre, la importancia (I), la madurez (M) y el puntaje. Las dos capacidades de puntaje 15, planificar y almacenar, tienen el borde grueso y color cálido; las de 12, color cálido suave; las de 10 o menos, neutro, y la de 6, verde. Debajo, una leyenda y la regla del puntaje.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html#10-diagrama-5))

> **Laboratorio interactivo: El mapa de calor: importancia, madurez y dónde conviene invertir**
>
> Elige una capacidad (con la lista o con un clic en la cuadrícula) y mueve su importancia y su madurez. La cuadrícula de 5 por 5 muestra dónde cae cada una y la lista de al lado se reordena por puntaje. Prueba subir la importancia de «Atender al cliente y sus reclamos» a 5: ¿pasa a ser un punto caliente? Después baja la madurez de «Comprar» a 1 y mira cuántas capacidades tienen 12 puntos o más. Con «Restablecer» vuelves a los valores de Lorena.
>
> Puntaje = importancia × (5 − madurez): una regla del curso, no un estándar. Doce capacidades sintéticas de Alimentos Ejemplo; con 15 o más es punto caliente. Haz clic en un círculo o en una fila para elegir esa capacidad.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html#10-lab-2

Lorena cierra con una advertencia que Ricardo Sandoval anota: **un mapa de calor no es un plan**. Dice dónde duele, no qué hacer ni en qué orden; eso lo deciden las iniciativas, sus dependencias y el dinero, que llegan en el capítulo 11 y en el 17. Tampoco es una verdad: las notas salen de una conversación, y cuando el comité las vea probablemente cambie alguna. Por eso se guarda **con fecha y con la evidencia de cada nota**. Una capacidad cuya madurez no se puede justificar con un ejemplo ocurrido en el último año se marca «a confirmar».

### Práctica (en el navegador): Arma el mapa de capacidades de tu área en una hoja de cálculo

Usa la hoja de cálculo que tengas: Excel, LibreOffice Calc o Google Sheets, por ejemplo. Vas a armar un mapa pequeño, de entre cinco y ocho capacidades de tu área o de tu empresa, y calcular dónde están los puntos calientes con la regla del capítulo. No uses datos confidenciales de tu empresa si la hoja va a compartirse.

1. En la fila 1 escribe los encabezados: `Capacidad`, `Importancia (1-5)`, `Madurez (1-5)`, `Puntaje`, `Evidencia`.
2. Anota entre cinco y ocho capacidades con un verbo y un objeto («Cobrar a los clientes», «Atender incidentes»). Pon una importancia y una madurez a cada una.
3. En la celda D2 escribe `=B2*(5-C2)` y arrástrala hacia abajo.
4. Ordena la tabla por la columna D, de mayor a menor. Aplica un formato condicional de escala de color a la columna D.
5. En `Evidencia` escribe, para cada madurez, un ejemplo concreto del último año que la justifique. Si no lo encuentras, cambia la nota o escribe «a confirmar».

**Qué observar:** si todas las capacidades salen con importancia 4 o 5, el mapa no discrimina: vuelve a aplicar la regla («¿se cae el plan si esto falla?»). Fíjate en cuántas notas de madurez no pudiste justificar con evidencia: esa es la parte del mapa que todavía es opinión. Si el mapa sale muy parecido al organigrama de tu área, probablemente estás listando unidades y no capacidades.

## Para cerrar: de las capacidades a las decisiones

El trabajo de Lorena le da a Ricardo Sandoval tres cosas que el inventario no le daba. Primero, un **lenguaje común** con los dueños de las áreas: cuando Federico habla de «almacenar y despachar» y Ricardo habla del WMS, ya saben que se refieren a la misma cosa a distintas alturas. Segundo, un **criterio de prioridad** que no sale de quién grita más: dos puntos calientes con evidencia. Y tercero, una **vista de impacto**: antes de cambiar o apagar un sistema se sabe qué capacidades toca. En el capítulo siguiente esos dos puntos calientes se convierten en dos de las catorce iniciativas de una cartera que el comité de tecnología va a priorizar el martes 23 de noviembre.

La idea clave: **La arquitectura empresarial conecta lo que el negocio necesita con la tecnología que lo sostiene.**

### Pruébate

- **¿Qué diferencia hay entre una capacidad del negocio, un proceso y una aplicación?**
  Respuesta: La capacidad es lo que la empresa sabe hacer (estable); el proceso es la manera de hacerlo (cambia cada pocos años); la aplicación es una herramienta que lo apoya (se reemplaza). Una capacidad como «Almacenar y despachar» sobrevive al cambio de WMS.
- **En el marco de Zachman, ¿qué significan las columnas y las filas?**
  Respuesta: Las columnas son seis preguntas (qué, cómo, dónde, quién, cuándo y por qué) y las filas son perspectivas de distintas personas, de la más general (el ejecutivo) a la más concreta (el técnico y la empresa funcionando). Cada celda es un tipo de descripción.
- **¿Qué diferencia hay entre Zachman y TOGAF?**
  Respuesta: Zachman es una taxonomía: clasifica descripciones, pero no dice en qué orden hacerlas. TOGAF incluye un método, el ADM, que lleva de la visión a la implementación en fases.
- **Una capacidad con importancia 4 y madurez 1, ¿qué puntaje tiene con la regla del capítulo y cómo se compara con una de importancia 5 y madurez 2?**
  Respuesta: 4 × (5 − 1) = 16, mayor que 5 × (5 − 2) = 15. Una capacidad menos importante pero casi inexistente puede ser un punto más caliente que una importante a medio hacer.
- **¿Por qué el mapa de capacidades no debería incluir nombres de sistemas?**
  Respuesta: Porque debe ser del negocio y estable; si los nombres de sistemas entran, el mapa cambia con cada reemplazo y los directivos dejan de entenderlo.
- **¿Por qué un mapa de calor no es todavía un plan?**
  Respuesta: Porque dice dónde duele, pero no qué iniciativa se necesita, en qué orden, con qué dependencias y con cuánto dinero; eso lo resuelve la cartera y el plan.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **BIZBOK** del *Business Architecture Guild* y cómo se relaciona el mapa de capacidades con el «flujo de valor» (*value stream*)?
   Pista: busca «BIZBOK value streams capabilities mapping».
2. ¿Qué es la **arquitectura empresarial ágil** y por qué algunas empresas dicen que TOGAF completo es demasiado pesado para su tamaño?
   Pista: busca «TOGAF agile enterprise architecture sprints».
3. ¿Qué es un **modelo de madurez** como CMMI y de dónde viene su escala de cinco niveles?
   Pista: busca «CMMI maturity levels history Software Engineering Institute».
4. ¿Qué diferencia hay entre una **arquitectura de referencia** y una arquitectura objetivo?
   Pista: busca «reference architecture vs target architecture».
5. ¿Qué es la **deuda técnica** y cómo se relaciona con una arquitectura que no se mantiene?
   Pista: busca «technical debt Ward Cunningham metaphor».

### Para saber más

- [The Open Group: TOGAF](https://www.opengroup.org/togaf) · página oficial del marco y de la edición vigente
- [ArchiMate 3: especificación y documentación](https://pubs.opengroup.org/architecture/archimate3-doc/) · referencia
- [Archi: herramienta gratuita de modelado ArchiMate](https://www.archimatetool.com/) · herramienta
- [Zachman International](https://zachman-feac.com/) · página del marco
- [CMMI Institute](https://cmmiinstitute.com/cmmi) · modelo de madurez
