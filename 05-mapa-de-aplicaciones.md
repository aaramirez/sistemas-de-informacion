---
titulo: "El mapa de aplicaciones: ERP, CRM, cadena de suministro, personas, BI y colaboración"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 05 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El mapa de aplicaciones: ERP, CRM, cadena de suministro, personas, BI y colaboración

*El lunes 25 de octubre de 2027, Ricardo Sandoval empieza a contar las aplicaciones de Alimentos Ejemplo, y el viernes 5 de noviembre entrega el resultado: 58 aplicaciones y 24 hojas de cálculo críticas, 17 aplicaciones contratadas por las áreas sin pasar por TI y 9 sin dueño. Este capítulo recorre las familias de aplicaciones de una empresa (ERP, CRM, cadena de suministro, personas, BI y colaboración), enseña a dibujar el mapa de aplicaciones, a encontrar duplicados, huecos y TI en la sombra, y termina con una práctica: armar en una hoja de cálculo el inventario de tu área.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html.

Es el lunes 25 de octubre de 2027, una semana después del encargo. **Ricardo Sandoval**, el jefe de TI (tecnologías de la información) de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados de un país latinoamericano), abre una hoja en blanco para responder la primera de sus cinco preguntas, «qué hay». Cree saberlo: el ERP (*Enterprise Resource Planning*, planificación de recursos empresariales), el CRM (*Customer Relationship Management*, gestión de la relación con los clientes), el sistema del almacén, el del transporte, el punto de venta, el almacén de datos, el BI (*Business Intelligence*, inteligencia de negocios) y la suite de oficina. Trece sistemas, que su equipo de 12 personas conoce de memoria. Escribe «13» en la primera celda.

Esa tarde recibe dos mensajes. Uno es de **Gabriela Ferreyra**, la jefa de datos: en el último trimestre autorizó fuentes de datos para varios pilotos de IA (inteligencia artificial), y «con los que me pidieron hay once, y creo que hay más». El otro es de **Valeria Saavedra**, la directora financiera: al revisar las facturas de proveedores de septiembre encontró cargos mensuales de herramientas que no reconoce, pagados con tarjetas corporativas de distintas áreas. Ricardo Sandoval borra el «13». Para armar un plan hace falta la cifra verdadera, y la empresa no la tiene.

El viernes 5 de noviembre la cifra está en la pantalla: **58 aplicaciones** y **24 hojas de cálculo críticas**. Este capítulo cuenta cómo se llega a ese número y qué se aprende en el camino. Todos los datos del curso son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar.

Primero, dos términos que organizan el capítulo. Una **aplicación** (*application*) es un programa o servicio que un grupo de personas usa para una tarea de la empresa. El **mapa de aplicaciones** (*application landscape*) es el dibujo de todas las aplicaciones de la empresa, a qué proceso y área sirven y cómo se conectan. La **cartera de aplicaciones** (*application portfolio*) es el mismo conjunto visto como inversión, con su dueño, su costo, su estado y la decisión que se toma con cada una: mantener, mejorar, reemplazar o retirar. El mapa responde «qué hay y cómo se relaciona»; la cartera responde «qué hacemos con cada cosa». Se necesita primero el mapa.

## El ERP como columna vertebral

> **Imagínalo así.** La columna vertebral de un cuerpo no hace nada vistoso: no ve, no piensa, no corre. Pero todo lo demás cuelga de ella y, si falla, no se mueve nada. El sistema integrado de gestión es la columna de una empresa: no vende ni fabrica, pero registra que se vendió, que se compró, que se pagó y que se debe, y casi todos los demás sistemas le entregan o le piden algo.

Un **ERP** es un sistema integrado con una sola base de datos que cubre las funciones administrativas y de operación de la empresa: finanzas y contabilidad, compras, inventario, producción, ventas, facturación y, a veces, personas. El término lo difundió Gartner en 1990, a partir de una evolución de décadas: en los años sesenta y setenta aparecieron los sistemas de **planificación de requerimientos de materiales** (*Material Requirements Planning*, MRP), que calculaban qué comprar y cuándo para fabricar; luego los MRP II sumaron capacidad y finanzas; y el ERP unió todo en una base común. La idea de fondo es que **un dato se registra una sola vez, donde nace, y lo usan todos**: cuando el almacén registra una recepción, el inventario sube, la deuda con el proveedor aparece y la contabilidad se actualiza.

Esa unión explica por qué el ERP es la columna. Casi todo lo que la empresa debe poder demostrar (a la autoridad tributaria, a los auditores, a los bancos) sale de aquí, y por eso es lo último que una empresa se atreve a cambiar. A diciembre de 2026, ejemplos públicos del mercado son SAP S/4HANA, Oracle NetSuite y Oracle Fusion Cloud ERP, Microsoft Dynamics 365 y Odoo, que además tiene una versión de código abierto. Las marcas son ejemplos, no recomendaciones. Sobre cómo funciona un ERP por dentro, el curso [«ERP»](https://aaramirez.github.io/sistemas-erp/) tiene la explicación completa; [su primer capítulo](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) cuenta el paso de las hojas sueltas al sistema único.

El ERP de Alimentos Ejemplo se instaló en 2016, reemplazó al primero, de 2004, y **corre en servidores propios, en la sala de cómputo de la planta**. Cubre finanzas, compras, inventario contable, facturación electrónica y nómina. Su dueño de negocio es Valeria Saavedra. El fabricante da soporte a esta versión hasta 2030 y los servidores se renuevan en 2029: dos fechas que irán al plan.

## El CRM y los canales del cliente

> **Imagínalo así.** El dueño de una tienda de barrio conoce a sus clientes: sabe quién paga a fin de mes, a quién le gusta qué marca, quién se queja y quién trae amigos. Cuando la empresa crece, esa memoria ya no cabe en una cabeza y se reparte entre 40 vendedores. Un sistema de clientes es esa memoria del tendero escrita donde todos la pueden leer.

Un **CRM** guarda las cuentas, los contactos, las oportunidades de venta, las visitas y los reclamos de cada cliente, de modo que quien lo atiende sepa qué pasó antes. Ejemplos públicos del mercado, a diciembre de 2026, son Salesforce, Microsoft Dynamics 365 Sales, HubSpot y Zoho. El CRM se estudia en el curso [«CRM»](https://aaramirez.github.io/sistemas-crm/); su [primer capítulo](https://aaramirez.github.io/sistemas-crm/01-que-es-un-crm.html) explica qué es y qué guarda.

Alrededor del CRM viven los **canales** (*channels*): las vías por las que el cliente hace su pedido. En Alimentos Ejemplo hay cinco, y cada uno tiene su propia aplicación:

- **EDI** (*Electronic Data Interchange*, intercambio electrónico de datos): las cuatro cadenas grandes de supermercados envían sus pedidos como mensajes en un formato estándar (los más comunes son EDIFACT, de Naciones Unidas, y ANSI X12), sin que nadie los digite. Lo opera un proveedor de EDI en la nube.
- **App de preventa**: los 40 vendedores toman pedidos de tiendas desde el teléfono, en la visita.
- **Tienda en línea**: relanzada en julio de 2025, la opera Andrea Salas, de mercadeo.
- **Punto de venta**: las dos tiendas de fábrica.
- **Distribuidores y tiendas**, que piden por correo o llamada y alguien digita el pedido.

El CRM de Alimentos Ejemplo es de 2021, está en la nube y su dueña es **Marcela Bustos**, la gerenta comercial. Tiene un problema conocido: sus cuentas «activas» eran 231.500 a fines de 2026, mientras que los clientes que compraron de verdad eran 200.000. Son los duplicados de siempre: el mismo cliente dado de alta cuatro veces con nombres distintos. Es un asunto de datos maestros, y el curso lo trata en el capítulo de los datos de la empresa y en [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html).

## La cadena de suministro: planificación, almacén y transporte

> **Imagínalo así.** Una cocina de restaurante en hora pico. Alguien decide cuánto preparar según las reservas (planificar), alguien recibe y guarda la mercadería (almacenar), alguien arma cada pedido (preparar) y alguien lo lleva a la mesa (entregar). Si la persona que planifica se equivoca, no importa qué tan rápidos sean los demás: faltan platos o sobra comida. Y los cuatro necesitan hablar entre sí.

La **cadena de suministro** (*supply chain*) es el camino de los materiales y los productos desde los proveedores hasta el cliente. Un modelo de referencia muy usado, el **SCOR** (*Supply Chain Operations Reference*) de ASCM (la asociación internacional de gestión de cadenas de suministro), la describe describe los procesos de la cadena, como **planificar, abastecer, fabricar, entregar y devolver**. Las aplicaciones de la cadena se agrupan casi igual:

- **Planificación** (*planning*): pronostica la demanda y calcula cuánto producir y comprar, el trabajo de los sistemas de **planificación y programación avanzada** (*Advanced Planning and Scheduling*, APS) y del proceso de **planificación de ventas y operaciones** (*Sales and Operations Planning*, S&OP). En Alimentos Ejemplo es un **hueco**: se hace en `plan_produccion_semanal.xlsx`.
- **Almacén**: el **WMS** (*Warehouse Management System*, sistema de gestión de almacenes) dirige la recepción, la ubicación de cada caja, la preparación de cada pedido y el despacho, con lectores de código de barras. Ejemplos públicos a diciembre de 2026: Manhattan Active, Blue Yonder, SAP Extended Warehouse Management y Oracle Warehouse Management. El de Alimentos Ejemplo es de 2014, corre en servidores propios, su dueño es **Federico Lagos** y el fabricante deja de darle soporte el **31 de diciembre de 2028**.
- **Transporte**: el **TMS** (*Transportation Management System*, sistema de gestión del transporte) arma las rutas, asigna transportistas y guarda la prueba de entrega. Es de 2022, está en la nube y también lo dirige Federico Lagos.
- **Fabricación**: en la planta, los **sensores y el historiador** (*historian*, una base de datos para mediciones continuas) registran temperatura y peso en la línea de envasado. Es de 2015 y corre en la planta.

*Diagrama: **La cadena de suministro con sus sistemas.** Cinco bloques en fila, cinco procesos de la cadena como los que describe el modelo SCOR, de izquierda a derecha: planificar, abastecer, fabricar, entregar y devolver. Debajo de cada bloque, las aplicaciones de Alimentos Ejemplo: planificar, un hueco en naranja con la hoja de cálculo del plan semanal; abastecer, el ERP (compras) y el asistente de cotizaciones, y el WMS en la recepción; fabricar, los sensores y el historiador; entregar, el WMS (preparación y despacho), el TMS (rutas y prueba de entrega) y el EDI; devolver, el ERP (notas de crédito) y el CRM (reclamos). Una franja inferior marca qué corre en servidores propios (WMS, ERP, historiador) y qué en la nube (TMS, EDI, CRM). Para leerla, sigue el producto de izquierda a derecha y mira dónde cae el naranja.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html#05-diagrama-3))

## Personas y nómina: el HRIS

Un **HRIS** (*Human Resources Information System*, sistema de información de recursos humanos), también llamado HCM (*Human Capital Management*), guarda la ficha de cada empleado, calcula la **nómina** (*payroll*), registra vacaciones y ausencias y, en versiones más amplias, cubre selección, desempeño y formación. Ejemplos públicos del mercado a diciembre de 2026: Workday, SAP SuccessFactors, Oracle HCM Cloud y BambooHR. Los datos de personas son de los más delicados de la empresa: sueldos, salud, familia. Por eso el acceso, la retención y el consentimiento tienen reglas propias, que se ven en el curso [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/).

En Alimentos Ejemplo hay un sistema y una historia aparte. La **nómina** está en el ERP, y la dueña de negocio es **Julieta Olmedo**, la gerenta de personas. Además, el área contrató por su cuenta una **herramienta de selección** (un *Applicant Tracking System*, ATS, que ordena las vacantes y las hojas de vida de los candidatos) sin pasar por TI. Nadie hizo nada malo: el ERP no tenía cómo publicar vacantes ni seguir candidatos. Pero esa herramienta guarda datos personales de miles de postulantes en un proveedor que TI nunca evaluó. Es un caso típico de lo que más adelante en este capítulo se llama TI en la sombra, y el mapa de aplicaciones es el que lo hace visible. Y todavía queda un hueco en esta familia: desempeño y formación no están en ningún sistema.

## BI, colaboración, sitio web y comercio electrónico

Las últimas familias no hacen el trabajo del negocio: lo muestran, lo comunican o lo venden.

- **Inteligencia de negocios** (BI): programas que leen los datos de la empresa y los convierten en tableros y reportes. Ejemplos públicos a diciembre de 2026: Microsoft Power BI, Tableau, Looker y Qlik. En Alimentos Ejemplo, el **almacén de datos** (*data warehouse*, de 2024, en la nube, a cargo de Gabriela Ferreyra) recibe una carga nocturna a las 02:00 desde el ERP, el WMS y el TMS; el **BI** (2024, en la nube, con autoservicio desde enero de 2027) lo usa **Tomás Quintero** para sostener cinco tableros. Su dueña de negocio es Camila Rojas.
- **Colaboración** (*collaboration*): correo, chat, videollamadas, calendarios y archivos compartidos. Ejemplos públicos a diciembre de 2026: Microsoft 365 y Google Workspace. La suite de oficina de Alimentos Ejemplo es de 2020, está en la nube y la administra el propio equipo de TI. Es también donde viven la mayoría de las hojas de cálculo.
- **Sitio web y comercio electrónico** (*e-commerce*): la tienda en línea de la empresa se contrata como servicio. Ejemplos públicos del mercado a diciembre de 2026: Shopify, VTEX y Adobe Commerce.

Cada una de estas familias tiene un curso propio en la biblioteca: [«Tableros de indicadores»](https://aaramirez.github.io/tableros-de-indicadores/) para los tableros, y [«Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/) para lo que se hace con ellos. Aquí solo importa que están en el mapa.

*Diagrama: **Las familias de aplicaciones de una empresa.** Un diagrama de rueda: en el centro, el ERP, rotulado «columna vertebral: registra el dinero, las compras y el inventario». A su alrededor, seis familias unidas al centro con líneas: CRM y canales (EDI, app de preventa, tienda en línea y punto de venta), cadena de suministro (planificación, WMS, TMS y planta), personas (nómina y herramienta de selección), BI y datos (almacén de datos y BI), colaboración (suite de oficina) e IA (el asistente de cotizaciones y los otros pilotos). Cada familia lleva el nombre de la dueña o el dueño de negocio de Alimentos Ejemplo (en IA, el del asistente; algunos pilotos no tienen) y un punto naranja si tiene un hueco o una hoja crítica. Para leerla, recorre las familias y pregunta de cada una: ¿quién la usa, qué dato guarda y con cuál otra se habla?* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html#05-diagrama-1))

## Las hojas de cálculo críticas y el TI en la sombra

> **Imagínalo así.** En una casa con instalación eléctrica, un vecino llega y conecta, por su cuenta, una extensión que cuelga de la ventana. Funciona, la lavadora anda, y la vida sigue. No hay maldad en la extensión: resolvió un problema de verdad que el tablero eléctrico no resolvía. Pero nadie sabe que existe, no está en los planos y, el día que se sobrecarga, nadie sabe por dónde empezar a buscar el incendio.

El **TI en la sombra** (*shadow IT*) es toda tecnología que se usa para el trabajo de la empresa sin que el área de tecnología lo sepa, lo apruebe o lo administre: aplicaciones contratadas por un área con una tarjeta, programas gratuitos que alguien instala, cuentas personales de servicios en línea, macros escritas por un empleado. Nace por buenas razones: la necesidad es real, el proveedor SaaS (*Software as a Service*, software como servicio: el que se paga por mes) vende directo al área y la fila de pedidos a TI es larga. No se resuelve prohibiendo, porque las áreas encontrarán otro camino: se resuelve **viéndolo**.

Un caso aparte es la **hoja de cálculo crítica** (*critical spreadsheet*, que los especialistas del riesgo en hojas llaman *end-user computing*, EUC, «computación de usuario final»): una hoja que, si se pierde o tiene un error, detiene un proceso o cambia una decisión importante. La hoja de cálculo es la mejor herramienta de la historia para empezar: rápida, flexible y todos la saben usar. Y por eso se queda: lo que empezó como una prueba de una tarde hace cuatro años hoy calcula las comisiones de 40 vendedores. En Alimentos Ejemplo hay 24 hojas críticas, y cinco tienen nombre propio:

| Hoja | Área | Qué hace | Por qué preocupa |
|---|---|---|---|
| `clientes_vip_final_v3.xlsx` | Comercial | Guarda el crédito autorizado de las cadenas y de los clientes grandes; se consulta al aprobar un pedido | Copias («v3», «final»), una sola persona la actualiza, los datos de crédito viven fuera del ERP |
| `plan_produccion_semanal.xlsx` | Operaciones | Decide cuánto producir de cada producto cada semana | Es el único «sistema» de planificación; fórmulas que solo entiende quien las escribió |
| `comisiones_vendedores_2027.xlsx` | Comercial y finanzas | Calcula lo que se le paga a cada uno de los 40 vendedores | Mueve dinero y tiene datos personales; un error es un pago mal hecho |
| `cotizaciones_compras.xlsx` | Compras | Compara las ofertas de los proveedores; la reemplaza el asistente de cotizaciones | Sin historial ni control de cambios |
| `presupuesto_2028.xlsx` | Finanzas | Consolida el presupuesto de toda la empresa | Datos de 20 áreas copiados a mano; si falla, falla la base de las decisiones del año |

Los **riesgos** de las hojas críticas y del TI en la sombra son siempre los mismos cinco: **continuidad** (si la persona que la hizo se va, nadie la entiende), **error** (una fórmula equivocada no avisa, y sin control de versiones no hay forma de saber cuál archivo es el bueno), **seguridad** (los datos viajan por correo, en memorias o en cuentas personales), **cumplimiento** (datos personales o contables fuera de los controles) y **costo** (herramientas duplicadas que se pagan dos veces).

El error de una hoja no es un cuento teórico: el caso real de más abajo, de 2020, dejó casi 16.000 resultados sin informar durante ocho días (la [nota de la BBC](https://www.bbc.com/news/technology-54423988) lo cuenta). Una colección de casos de este tipo la lleva [EuSpRIG](https://eusprig.org/research-info/horror-stories/), el grupo europeo de investigación de riesgos de las hojas de cálculo.

*Diagrama: **Dónde se cuelan las hojas en el pedido.** El recorrido del pedido de la cadena de ejemplo (EDI, ERP, WMS, TMS, factura electrónica, almacén de datos y tablero) en una fila de recuadros azules, y debajo, en naranja, los lugares donde una hoja o un trabajo manual se mete en el camino: la revisión del crédito en `clientes_vip_final_v3.xlsx` antes de aprobar el pedido en el ERP; la corrección manual de un cambio de producto que pide el comprador por correo; el plan semanal que decide qué hay en el almacén; las comisiones que se calculan en una hoja después de facturar; y el presupuesto que se arma con datos del almacén de datos copiados a mano. Para leerla, sigue la fila azul y mira cuántas veces el camino sale del sistema.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html#05-diagrama-5))

Una hoja crítica no se retira por decreto. Primero se **reconoce** (está en el inventario, con dueño), después se **protege** (copia de respaldo, control de versiones, solo lectura para quienes no la editan, revisión de las fórmulas por un segundo par de ojos) y después, si el riesgo lo justifica, se **migra** a un sistema. Es la secuencia que sigue el plan de Alimentos Ejemplo.

> **Laboratorio interactivo: TI en la sombra**
>
> Una muestra de 12 de las 24 hojas críticas de Alimentos Ejemplo. Elige qué factores cuentan como riesgo (dinero, falta de respaldo, una sola persona, copias del archivo, alimenta a otros sistemas) y mueve el umbral. No son los cinco riesgos del capítulo, sino señales de ellos: «sin respaldo» y «una persona» apuntan a la continuidad; «copias», al error y la seguridad; «dinero», al cumplimiento y al error; «alimenta a otros sistemas», a que un error se propague. La lista se reordena y se marcan las hojas que superan el umbral.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html#05-lab-2

## El inventario de aplicaciones de Alimentos Ejemplo

El método de Ricardo Sandoval fue simple y tiene un detalle importante: **no confió en una sola fuente**. Ninguna ve todo. Usó cuatro y las cruzó:

1. **Preguntar a las áreas.** Lorena Vidal, la analista de procesos de su equipo, se sentó con el líder de cada una de las 20 áreas y le hizo tres preguntas: ¿qué usas en un día normal?, ¿qué usas en un cierre de mes?, ¿qué usabas el año pasado y ya no? Es la fuente que más descubre y la que más olvida.
2. **Seguir el dinero.** Valeria Saavedra le entregó los pagos de seis meses a proveedores y los cargos en tarjetas corporativas. Un cargo mensual repetido de US$30 a US$900 casi siempre es una suscripción. Es la fuente que mejor encuentra las aplicaciones de pago.
3. **Seguir el inicio de sesión.** La suite de oficina muestra qué aplicaciones externas autorizó alguien con la cuenta de la empresa («Iniciar sesión con la cuenta de la empresa»). Es la fuente que encuentra las que son gratuitas.
4. **Revisar los archivos.** Una búsqueda de las hojas más grandes, más editadas, con más vínculos a otras hojas o con nombres como «final», «v3» y «copia», y una pregunta en cada una: ¿quién la usa y qué pasa si se pierde?

*Diagrama: **Cuatro fuentes, un inventario.** A la izquierda, cuatro recuadros con las fuentes del inventario: preguntar a las áreas (lo que la gente recuerda), seguir el dinero (pagos y tarjetas), seguir el inicio de sesión (permisos otorgados con la cuenta de la empresa) y revisar los archivos (hojas grandes o con «final» y «v3»). Cada uno aporta una forma distinta de descubrir y tiene una advertencia de lo que se le escapa. Las flechas convergen en un embudo, «una sola hoja, nueve columnas»; de ahí sale la validación con el dueño de negocio, y después, el mapa con tres hallazgos: duplicados, huecos y riesgos. Para leerla, sigue las flechas y fíjate que cada fuente ve algo que las otras no ven.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html#05-diagrama-6))

Las cuatro fuentes alimentaron una sola hoja, y cada fila se **validó con su dueño**, porque una aplicación sin dueño nadie la defiende. Esa hoja tiene nueve columnas fijas, que son las que usa también la práctica de este capítulo: aplicación, área, dueño de negocio, usuarios, datos que guarda, con qué se integra, costo anual, dónde corre y riesgo. El viernes 5 de noviembre, el resultado es:

- **58 aplicaciones.**
- De ellas, **13 son los sistemas núcleo** (ERP, CRM, WMS, TMS, EDI, preventa, tienda en línea, punto de venta, historiador, almacén de datos, BI, suite de oficina y el asistente de cotizaciones) y **11 son pilotos de IA** (el asistente de cotizaciones es uno).
- **17 las contrataron las áreas sin pasar por TI.** Es el TI en la sombra: casi tres de cada diez aplicaciones.
- **9 no tienen dueño de negocio**: alguien las pidió, se usan, y ninguna persona responde por ellas.
- **3 grupos de duplicados que suman 7 aplicaciones**: tres herramientas de encuestas, dos de firma electrónica y dos de gestión de proyectos, cada una elegida por un área distinta.
- **24 hojas de cálculo críticas**, aparte de las 58.
- El gasto en **nube y SaaS** suma **US$46.000 por mes** (US$552.000 al año, cerca del 23 % de los US$2,4 M que la empresa gasta en TI); casi nadie lo veía junto porque estaba repartido en 20 presupuestos.

Las categorías se **cruzan**: el asistente de cotizaciones es a la vez uno de los 13 sistemas núcleo y uno de los 11 pilotos de IA, y una misma aplicación puede ser un piloto, haber sido contratada por un área y no tener dueño. Por eso las cifras no se suman: cada una responde una pregunta distinta sobre las mismas 58.

*Diagrama: **Las 58 aplicaciones de Alimentos Ejemplo, contadas de cinco maneras.** Cinco filas, cada una con 58 cuadritos, uno por aplicación, y tantos pintados como aplicaciones cumplen el criterio: 13 sistemas núcleo (azul), 11 pilotos de IA (morado), 17 contratadas por las áreas sin pasar por TI (naranja), 9 sin dueño de negocio (rojo) y 7 en tres grupos de duplicados (verde). Una nota aclara que las filas se cruzan, porque una aplicación puede estar en varias: el asistente de cotizaciones es núcleo y piloto a la vez. Para leerla, compara el largo de las filas: la naranja (17) es más larga que la del núcleo (13), y la roja (9) muestra cuántas aplicaciones usadas no tienen quién responda por ellas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html#05-diagrama-4))

*Diagrama: **El mapa de aplicaciones de Alimentos Ejemplo.** Cuatro franjas horizontales: clientes y canales (EDI, app de preventa, tienda en línea y punto de venta), operación del negocio (CRM, ERP, WMS, TMS y sensores con historiador), datos y decisión (almacén de datos, BI y el asistente de cotizaciones) y personas y apoyo (suite de oficina, herramienta de selección y el hueco de desempeño y formación). El color de cada recuadro dice dónde corre: azul, en la nube; morado, en servidores propios. Tres recuadros naranjas de trazo punteado son los huecos: la planificación de la demanda y la producción, el laboratorio de calidad y trazabilidad de lotes, y el desempeño y la formación de las personas. La herramienta de selección, de trazo punteado más grueso, está contratada sin pasar por TI. Líneas finas unen los sistemas que se conectan: los canales entran al ERP y el ERP alimenta el almacén de datos. Para leerla, cuenta los recuadros morados: el ERP, el WMS, el punto de venta y el historiador son los que la empresa opera por sí misma.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html#05-diagrama-2))

El inventario es el primer **sistema de información sobre los sistemas**. Con él se pueden contestar preguntas que antes no tenían respuesta:

- **¿Cuántas aplicaciones hay y cuánto cuestan?** La cifra para el comité deja de ser una estimación.
- **¿Dónde hay duplicados?** Siete aplicaciones hacen el trabajo de tres, y se pagan siete veces.
- **¿Dónde hay huecos?** La planificación, el laboratorio y el sistema de personas no tienen sistema, y dos de los tres se sostienen en hojas críticas.
- **¿Dónde hay riesgo?** Nueve aplicaciones sin dueño y 24 hojas críticas.
- **¿A qué datos de qué personas llega cada aplicación?** Antes de seguir autorizando pilotos de IA, Gabriela Ferreyra puede ver a cuáles fuentes les da acceso.

> **Laboratorio interactivo: Arma el mapa**
>
> Una muestra de 23 de las 58 aplicaciones de Alimentos Ejemplo y de 5 de las 24 hojas críticas. Arrastra las aplicaciones a la fila del proceso al que sirven (o haz clic en una aplicación y después en la fila). El laboratorio señala los procesos sin ninguna aplicación formal (huecos), los que tienen aplicaciones repetidas (duplicados) y las que no tienen dueño o entraron sin pasar por TI.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html#05-lab-1

### Práctica (en el navegador): Arma en una hoja de cálculo el inventario de aplicaciones de tu área

Abre cualquier hoja de cálculo, incluida una en línea que corra en el navegador (Excel, LibreOffice Calc o Google Sheets), y arma el inventario de las aplicaciones que usa **tu área**, con las mismas nueve columnas que usó Ricardo Sandoval. No necesitas permisos ni instalar nada, y no debes mirar sistemas de la empresa por dentro: se trata de **lo que tú y tu equipo saben y pueden ver**.

1. En la fila 1, escribe estos títulos, uno por columna: `aplicacion`, `area`, `dueno_de_negocio`, `usuarios`, `datos_que_guarda`, `se_integra_con`, `costo_anual`, `donde_corre`, `riesgo`.
2. Reúne la lista de aplicaciones de tu área con las **cuatro fuentes** del capítulo, aplicadas a tu escala: pregúntale a tu equipo qué usa un día normal y en el cierre de mes; revisa tus correos de «te invitaron a…» y de facturas; mira los accesos con los que entras al trabajo; y busca las hojas de cálculo más grandes o con «final», «v2» y «copia» en el nombre. Escribe cada una en una fila. Cuenta como aplicación cualquier servicio, programa o archivo del que dependa un proceso.
3. Llena cada columna con lo que sepas. Donde no lo sepas, deja la celda vacía: **una celda vacía es un hallazgo**. En `usuarios`, el número de personas; en `datos_que_guarda`, el tipo (clientes, precios, personas, contabilidad…); en `se_integra_con`, con qué sistemas intercambia datos o si se copia a mano; en `donde_corre`, «en la nube», «servidor propio» o «mi computador»; en `riesgo`, «alto», «medio» o «bajo» (alto: mueve dinero o datos personales, o si falla se detiene un proceso, o la entiende una sola persona).
4. Pon una validación de datos en `donde_corre` y en `riesgo` para que solo acepten esos valores (en Excel, Datos > Validación de datos > Lista; en Google Sheets, Datos > Validación de datos).
5. A la derecha de la tabla, en las celdas K2 a K5 (fuera de las columnas A a I, para que las fórmulas no se cuenten a sí mismas), escribe estas cuatro fórmulas (los nombres de las funciones cambian con el idioma de tu hoja): las aplicaciones sin dueño, `=CONTARA(A2:A30)-CONTARA(C2:C30)` (`=COUNTA(A2:A30)-COUNTA(C2:C30)` en inglés); las de riesgo alto, `=CONTAR.SI(I2:I30;"alto")` (`COUNTIF`); el costo total, `=SUMA(G2:G30)` (`SUM`); y el total de aplicaciones, `=CONTARA(A2:A30)` (`COUNTA`). Si tu hoja usa coma en lugar de punto y coma, cambia el separador.
6. Ordena la tabla por `datos_que_guarda` y busca dos filas con el mismo tipo de datos: son candidatas a **duplicado**.

**Qué observar:** cuántas celdas de `dueno_de_negocio` y de `costo_anual` quedaron vacías, cuántas aplicaciones de riesgo alto dependen de un solo usuario y cuántas de tus aplicaciones nadie en tu equipo había contado antes. En Alimentos Ejemplo, el 16 % de las aplicaciones (9 de 58) no tenía dueño y el 29 % (17 de 58) entró sin pasar por TI. Tómalo solo como referencia: tu área puede dar cifras muy distintas, y un cero también es un dato que vale la pena revisar.

### Con qué se hace hoy

En una empresa mediana, el inventario empieza en una hoja de cálculo, como en esta práctica. Cuando crece, pasa a una herramienta de **gestión de la cartera de aplicaciones** (*application portfolio management*, APM), que guarda para cada aplicación su ciclo de vida, su costo, sus riesgos y sus conexiones. Muchas herramientas de **arquitectura empresarial** la incluyen: el estándar TOGAF (*The Open Group Architecture Framework*), de The Open Group, pide mantener un catálogo de aplicaciones como parte de la arquitectura. Ejemplos públicos del mercado: SAP LeanIX, ServiceNow (con su base de configuración, *Configuration Management Database*, CMDB), Ardoq y Planview. Para descubrir TI en la sombra existen herramientas de **gestión de aplicaciones SaaS** (*SaaS management*) que leen las facturas, los pagos y los permisos otorgados en la suite de oficina. Y un criterio muy usado para decidir qué hacer con cada aplicación es el modelo **TIME** (*Tolerate, Invest, Migrate, Eliminate*: tolerar, invertir, migrar o eliminar), propuesto por la firma Gartner, que se retoma en el capítulo del plan. Las marcas son ejemplos de diciembre de 2026, no recomendaciones.

> **Un caso real.** En octubre de 2020, el organismo de salud pública de Inglaterra (Public Health England) tardó ocho días en informar casi 16.000 resultados positivos de covid-19. Los laboratorios enviaban sus resultados y un proceso automático los volcaba en una hoja de cálculo de formato antiguo (`.xls`), que admite unas 65.000 filas; lo que pasaba del tope no se guardaba, sin que el proceso lo señalara. Los casos aparecieron al revisar los números, pero el seguimiento de contactos de miles de personas se atrasó. La lección no es «no usar hojas de cálculo»: es que una hoja terminó siendo un eslabón crítico de un proceso muy grande sin que nadie la hubiera registrado como tal. Para eso sirve el inventario.

> **En la práctica.** Ricardo Sandoval cierra el inventario con una regla para toda aplicación nueva: **no se activa si no tiene una fila en el inventario**. La fila exige un dueño de negocio, el tipo de datos que guarda y su costo. No es un permiso ni una aprobación: es un registro de dos minutos. El que contrata una aplicación la inscribe, y TI, a cambio, se compromete a contestar en cinco días si hay algo que ya hace lo mismo, si el proveedor cumple lo mínimo de seguridad y si puede quedarse como está o necesita ayuda.

La idea clave: **No se puede gobernar lo que no se ve: el mapa de aplicaciones es el primer sistema de información sobre los sistemas.**

### Pruébate

- **¿Cuál es la diferencia entre el mapa de aplicaciones y la cartera de aplicaciones?**
  Respuesta: El mapa dibuja qué aplicaciones hay, a qué proceso sirven y cómo se conectan; la cartera las ve como inversión (dueño, costo, estado) y decide qué hacer con cada una: mantener, mejorar, reemplazar o retirar.
- **¿Por qué se dice que el ERP es la columna vertebral de la empresa?**
  Respuesta: Porque casi todo lo que la empresa debe poder demostrar (contabilidad, impuestos, compras, inventario, facturación) se registra ahí, y los demás sistemas le entregan datos o se los piden.
- **¿Qué tienen en común el EDI, la app de preventa y la tienda en línea?**
  Respuesta: Son canales por los que el cliente hace su pedido; cada uno alimenta al ERP y se relaciona con el CRM.
- **¿Qué procesos de la cadena de suministro describe el modelo SCOR y en cuál tiene Alimentos Ejemplo un hueco?**
  Respuesta: Planificar, abastecer, fabricar, entregar y devolver, entre otros. El hueco está en planificar: se hace en una hoja de cálculo.
- **¿Qué es el TI en la sombra y por qué no se resuelve prohibiéndolo?**
  Respuesta: Es la tecnología que un área usa sin que TI lo sepa ni lo administre. Nace de necesidades reales; si se prohíbe, las áreas buscan otro camino. Se resuelve viéndolo (inventario) y ofreciendo una ruta fácil.
- **Menciona los cinco riesgos de una hoja de cálculo crítica.**
  Respuesta: Continuidad, error, seguridad, cumplimiento y costo.
- **¿Por qué el inventario usa cuatro fuentes y no una?**
  Respuesta: Porque ninguna ve todo: preguntar descubre lo que la gente recuerda; los pagos encuentran lo que cuesta; el inicio de sesión encuentra lo gratuito; y los archivos encuentran las hojas críticas.
- **Si hay 58 aplicaciones, 13 núcleo, 11 pilotos de IA y 17 contratadas por las áreas, ¿por qué no se pueden sumar con las 9 sin dueño?**
  Respuesta: Porque las categorías se cruzan: una misma aplicación puede ser a la vez piloto de IA, contratada por un área y sin dueño.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una CMDB (base de datos de gestión de la configuración) y en qué se diferencia de un inventario de aplicaciones?
   Pista: busca «CMDB configuration management database ITIL».
2. ¿Qué es un formato EDI como EDIFACT o ANSI X12 y cómo se ve un mensaje de pedido?
   Pista: busca «EDIFACT ORDERS ejemplo mensaje».
3. ¿Qué es OAuth y por qué «Iniciar sesión con tu cuenta» deja a una aplicación leer datos de la empresa?
   Pista: busca «OAuth consentimiento aplicaciones de terceros».
4. ¿Qué es la planificación de ventas y operaciones (S&OP) y quién participa en ella?
   Pista: busca «S&OP proceso mensual ventas operaciones finanzas».
5. ¿Qué es un historiador de planta y por qué una base de datos común no sirve para guardar mediciones de sensores?
   Pista: busca «data historian series de tiempo industrial».

### Para saber más

- [Wikipedia: Application portfolio management](https://en.wikipedia.org/wiki/Application_portfolio_management) · qué es y cómo se decide qué hacer con cada aplicación (en inglés)
- [Wikipedia: Shadow IT](https://en.wikipedia.org/wiki/Shadow_IT) · definición, causas y riesgos (en inglés)
- [BBC: Covid: Test results error leaves 15,841 cases unreported](https://www.bbc.com/news/technology-54423988) · el caso del límite de filas de Excel (en inglés)
- [EuSpRIG: Spreadsheet horror stories](https://eusprig.org/research-info/horror-stories/) · casos reales de errores en hojas de cálculo (en inglés)
- [ASCM: modelo SCOR](https://www.ascm.org/corporate-transformation/standards-tools/scor/) · el modelo de referencia de la cadena de suministro (en inglés)
- [The Open Group: TOGAF Standard](https://pubs.opengroup.org/togaf-standard/) · la documentación oficial del marco, que incluye el catálogo de aplicaciones (en inglés)
- [Wikipedia: Enterprise resource planning](https://en.wikipedia.org/wiki/Enterprise_resource_planning) · historia y funciones del ERP (en inglés)
- [Curso «ERP»](https://aaramirez.github.io/sistemas-erp/) · de la misma biblioteca: el ERP por dentro
- [Curso «CRM»](https://aaramirez.github.io/sistemas-crm/) · de la misma biblioteca: el CRM por dentro
