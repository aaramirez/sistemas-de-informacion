---
titulo: "Qué es un sistema de información: personas, procesos, datos y tecnología"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 01 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es un sistema de información: personas, procesos, datos y tecnología

*El lunes 18 de octubre de 2027, Ricardo Benavides, director general de Alimentos Ejemplo, le pide a Ricardo Sandoval, el jefe de tecnología de la información (TI, *information technology*), el primer plan de sistemas de información de la empresa: qué hay, qué sirve, qué sobra, qué falta y en qué orden se cambia. Antes de contar aplicaciones hay que saber qué se está contando. Este capítulo separa dato, información y conocimiento, muestra las cuatro piezas de un sistema de información, lo distingue de la tecnología de la información y sigue un pedido real, de la llamada del cliente a la factura.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html.

El lunes 18 de octubre de 2027, a primera hora, **Ricardo Benavides** (director general de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados) llama a su oficina a **Ricardo Sandoval**, el jefe de tecnología de la información (TI, *information technology*). El encargo cabe en una frase: armar el **primer plan de sistemas de información** de la empresa. En sus palabras, «qué hay, qué sirve, qué sobra, qué falta y en qué orden se cambia». Lo necesita para la junta directiva del **martes 14 de diciembre de 2027**, y debe cubrir los años 2028 a 2030 y alinearse con el plan estratégico 2027–2031.

Hay cuatro motivos, y los cuatro son concretos. El martes 12 de octubre Ricardo aprobó ampliar el asistente de cotizaciones a los 20 compradores (el curso [«Gestión por resultados con IA»](https://aaramirez.github.io/gestion-por-resultados/) cuenta esa decisión). La empresa tiene **11 pilotos de inteligencia artificial** (IA, *artificial intelligence*) y nadie sabe cuántas aplicaciones tiene en total. El sistema del almacén, el **WMS** (*Warehouse Management System*, sistema de gestión de almacenes), **pierde el soporte de su fabricante el 31 de diciembre de 2028**. Y hay que presupuestar 2028.

Ricardo Sandoval conoce la tecnología, pero sabe que el comité le hará una pregunta antes de ver ninguna lista: «¿qué cuenta como sistema?». ¿El **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales: el sistema de facturas, compras, inventario contable y nómina) es el sistema de información, o solo una de sus partes? ¿La hoja de cálculo en la que Comercial revisa el crédito de las cadenas es un sistema? Este capítulo responde esas preguntas con un pedido real, y es la base de los 16 que siguen.

Todo lo que aparece en el curso es **sintético**: la empresa, las personas, las cadenas de supermercados y las cifras son inventadas para aprender. Los productos del mercado que se nombran son solo ejemplos públicos, «a diciembre de 2026». Los sistemas de Alimentos Ejemplo se nombran sin marca: «el ERP», «el WMS».

## Dato, información, conocimiento y decisión: la pirámide y sus críticas

Imagina que le tomas la temperatura a un niño y el termómetro marca **38,6**. Ese número solo no dice nada: podría ser el precio de un zapato. Si agregas «38,6 grados Celsius, desde anoche, en un niño de seis años», ya sabes qué pasa. Si además alguien con experiencia explica que con esa fiebre y esos síntomas casi siempre se espera un día en casa, y que con ciertas señales hay que ir a urgencias, tienes algo con lo que se puede actuar. Y al final hay una decisión que depende de juicio: ¿lo llevo hoy o espero a la mañana?

> **Imagínalo así.** El termómetro y el médico. Un **dato** (*data*) es el hecho suelto que marca el termómetro: «38,6». La **información** (*information*) es ese dato con su contexto: qué mide, de quién, cuándo. El **conocimiento** (*knowledge*) es la comprensión que permite usar la información: reglas, causas, experiencia. Y una **decisión** (*decision*) es lo que se hace con todo eso, con criterio propio. Un sistema de información existe para que haya más y mejores decisiones de este tipo (y, como verás, también para ejecutar el trabajo de rutina de la empresa).

Esta escalera se conoce como la **pirámide DIKW** (*Data, Information, Knowledge, Wisdom*, dato, información, conocimiento, sabiduría). El esquema se asocia con Russell Ackoff, que lo presentó en un artículo de 1989, «From data to wisdom» (*Journal of Applied Systems Analysis*, volumen 16). En Alimentos Ejemplo se ve así con el pedido de **Supermercados La Plaza**, una de las cuatro cadenas grandes del sur, que protagonizará todo el capítulo:

- El **dato** es «120».
- La **información** es «La Plaza pidió 120 cajas el 20 de octubre de 2027, por US$6.000».
- El **conocimiento** es entender que un cambio pedido por correo, si no pasa por el mismo canal que el pedido, deja distintos el pedido y la factura. Ese canal es el **EDI** (*Electronic Data Interchange*, intercambio electrónico de datos: mensajes con un formato acordado entre las computadoras de dos empresas).
- La **sabiduría** (*wisdom*) es decidir si se acepta el cambio de 10 cajas, sopesando costo, riesgo y la relación con la cadena.

*Diagrama: **La pirámide DIKW con el pedido de La Plaza.** De abajo hacia arriba: el dato «120»; la información «La Plaza pidió 120 cajas el 20-10-2027 por US$6.000»; el conocimiento «un cambio por correo que no pasa por el EDI deja distintos el pedido y la factura»; la sabiduría, decidir si se acepta el cambio de 10 cajas. Entre un escalón y otro, una flecha lleva lo que se agrega: contexto, comprensión y juicio.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html#01-diagrama-1))

El primer laboratorio de este capítulo te pide recorrer un pedido y mirar dónde el dato se transforma. El segundo, clasificar doce piezas de información de la empresa y ver qué decisión permite cada una.

> **Laboratorio interactivo: ¿Dato, información o conocimiento?**
>
> Lee cada una de las doce piezas de Alimentos Ejemplo y elige su escalón. Al responder, la pirámide marca el escalón correcto y el laboratorio te dice qué decisión permite esa pieza y cuál todavía no. Puedes saltar entre las piezas con los números y empezar de nuevo.
>
> Doce piezas de información de Alimentos Ejemplo (empresa y cifras sintéticas), en octubre de 2027. Elige el escalón de cada una. Al responder, la pirámide marca el escalón correcto y el laboratorio dice qué decisión permite esa pieza y cuál todavía no.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html#01-lab-2

La pirámide es útil y también se discute, y conviene conocer las críticas para no usarla como una ley. La revisión de Jennifer Rowley (2007, «The wisdom hierarchy: representations of the DIKW hierarchy», *Journal of Information Science*) encontró que los libros de texto definen los escalones de maneras distintas y a veces contradictorias. Martin Frické (2009, «The knowledge pyramid: a critique of the DIKW hierarchy», en la misma revista) cuestiona que el conocimiento nazca simplemente de acumular datos. De ahí salen cuatro advertencias prácticas:

- **La frontera es borrosa.** «Pedido de 120 cajas» es información para el asistente de ventas y puede ser un dato suelto dentro del tablero de un gerente.
- **No es una escalera de una sola dirección.** Lo que ya sabes decide qué datos recoges: la analista de crédito mide el cupo porque sabe que de ahí viene el riesgo.
- **La información depende de quién decide.** Un dato que cambia lo que haces es información; el mismo dato, para quien no tiene nada que decidir, es ruido que cuesta guardar.
- **Muchos sistemas no apoyan una decisión: ejecutan.** Emitir una factura no necesita sabiduría, necesita exactitud. Por eso el curso usa la pirámide como **brújula** («¿esto es un número suelto o ya sé qué significa y qué decisión sostiene?») y no como definición.

Para quien quiera ver el esquema con sus variantes, la [página sobre DIKW en Wikipedia](https://en.wikipedia.org/wiki/DIKW_pyramid) (en inglés) recoge versiones y críticas. El **dato como activo** y su cuidado desde que nace hasta que se destruye son el tema del curso [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html); aquí nos quedamos con la idea de que el valor está en la decisión que el dato permite.

## Las cuatro piezas: personas, procesos, datos y tecnología

Piensa en la cocina de un restaurante. Hay cocineros (**personas**), hay recetas y un orden para pasar las comandas del salón a la plancha (**procesos**), hay ingredientes frescos, rotulados y en cantidad suficiente (**datos**, si la analogía se estira) y hay estufas, neveras y una máquina de hielo (**tecnología**). Si compras una estufa nueva y no cambias las recetas, ni entrenas a los cocineros, ni ajustas los pedidos de ingredientes, el restaurante no mejora: solo tiene una estufa más cara. Y si falta una de las cuatro cosas, el restaurante no funciona.

> **Imagínalo así.** La cocina del restaurante. Un **sistema de información** (*information system*, SI) es la combinación de **personas, procesos, datos y tecnología** que recoge, guarda, transforma y entrega información para que una organización opere y decida. Igual que en la cocina, no basta una pieza: la estufa es necesaria, pero no es el restaurante.

Cada pieza, con el pedido de La Plaza:

| Pieza | Qué es | En el pedido de La Plaza |
|---|---|---|
| **Personas** | Quienes capturan, revisan, deciden y usan | El comprador de la cadena, el asistente de ventas, la analista de crédito, los operarios de la bodega, el conductor |
| **Procesos** | Los pasos y las reglas con que se hace el trabajo | Tomar el pedido, controlar el crédito, preparar, despachar, entregar, facturar |
| **Datos** | Los hechos que se registran y se consultan | Cliente, productos, cajas, precio, fecha de entrega, estado del pedido |
| **Tecnología** | Los equipos y programas que lo hacen posible | El EDI, el ERP, el WMS, un **TMS** (*Transportation Management System*, sistema de gestión del transporte), un **almacén de datos** (*data warehouse*, copias de los datos de varios sistemas reunidas para analizarlas juntas), un tablero de ventas y los lectores de mano |

La idea de ver un sistema de información como un conjunto de piezas que se influyen entre sí tiene una larga tradición en el estudio de las organizaciones. Harold Leavitt propuso en 1965 un «diamante» de cuatro elementos (tareas, estructura, personas y tecnología) para explicar que un cambio en uno obliga a cambiar los otros tres; los libros de sistemas de información lo reformulan con distintos nombres, pero la lección es la misma. En este curso usamos las cuatro piezas de arriba porque separan lo que un gerente puede decidir: quién hace el trabajo, cómo se hace, con qué hechos y con qué herramientas.

*Diagrama: **Las cuatro piezas de un sistema de información.** En el centro, el sistema de información del pedido de La Plaza. Alrededor, en cuatro recuadros: personas (asistente de ventas, analista de crédito, operarios, conductor), procesos (tomar, controlar, preparar, despachar, facturar), datos (cliente, producto, cantidad, precio, fecha) y tecnología (EDI, ERP, WMS, TMS, almacén de datos, tablero). Las flechas de doble punta indican que cada pieza influye en las demás: si cambia una, cambian las otras.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html#01-diagrama-2))

Esto explica por qué muchos proyectos fallan aunque la tecnología funcione. En 2028 Alimentos Ejemplo reemplazará el WMS. La tecnología cambia, pero también cambian los procesos de recepción, el entrenamiento de 60 usuarios y los datos de ubicaciones que hay que migrar. Quien planea solo el programa planea una cuarta parte del trabajo. El curso vuelve sobre esto en el capítulo [«Implantar y adoptar»](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html).

## Sistema de información no es tecnología de la información

Las dos expresiones se mezclan todo el tiempo, y confundirlas tiene un costo. La **tecnología de la información** (TI) es la parte de tecnología del cuadro anterior: equipos, programas, redes, centros de datos y también el equipo de personas que los instala, los cuida y los protege. En Alimentos Ejemplo, eso es el área de Ricardo Sandoval: 12 personas más proveedores. El **sistema de información** es el conjunto completo: la tecnología, más las personas que la usan, los procesos que la rodean y los datos que guarda.

*Diagrama: **Sistema de información y tecnología de la información.** Un recuadro grande, el sistema de información, contiene tres piezas (personas, procesos y datos) y una cuarta, la tecnología de la información: equipos, programas y redes. Debajo, dos ejemplos: renovar los servidores del ERP en 2029 es una decisión de TI; lograr que el pedido de La Plaza salga completo y a tiempo es una tarea del sistema de información entero.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html#01-diagrama-3))

De esa diferencia salen tres consecuencias que cambian cómo se gobierna:

- **El dueño no es TI.** Ricardo Sandoval es el **custodio** de los sistemas: los mantiene, los protege y los cambia. Pero el **dueño de negocio** de cada uno responde por el proceso y por el dato: Valeria Saavedra, la directora financiera, es la dueña del ERP; Federico Lagos, el director de operaciones, del WMS y del TMS; Marcela Bustos, la gerenta comercial, del **CRM** (*Customer Relationship Management*, gestión de la relación con clientes: cuentas, contactos y oportunidades de venta) y del EDI. Cuando el dato del cliente está mal, no es un problema de servidores.
- **Hay tecnología sin sistema de información.** Un servidor que nadie usa, o una licencia comprada que ninguna persona abre, es TI y no es un sistema de información: le faltan procesos, personas y datos.
- **Hay sistemas de información casi sin tecnología.** Una libreta en la que un jefe anota los pedidos urgentes tiene personas, proceso y datos; la tecnología es un lápiz. Por eso hay sistemas de información mucho antes de que existiera la informática.

Hay otra consecuencia práctica: no todo lo que la empresa usa pasó por TI. La gerenta de personas, Julieta Olmedo, contrató directamente una herramienta de selección de personal en la nube. Se paga por suscripción y corre en servidores del proveedor, lo que se llama **SaaS** (*Software as a Service*, software como servicio, tema del capítulo [«La nube y el SaaS»](https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html)). Es parte del sistema de información de la empresa, aunque no figure en ninguna lista de TI. Ese es el motivo por el que Ricardo Sandoval tendrá que hacer un inventario: no puede gobernar lo que no ve.

## Entrada, procesamiento, salida, almacenamiento y realimentación

Un termostato mide la temperatura del horno, la compara con la deseada y enciende o apaga la resistencia. Un horno sin termostato también cocina, pero depende de que alguien mire y corrija. Ese pequeño ciclo es el esquema de todo **sistema** (*system*): recibe algo, lo transforma, entrega un resultado y usa ese resultado para corregirse. La teoría completa (qué es un sistema, los ciclos de realimentación, la cibernética) está en el curso [«Teoría de sistemas»](https://aaramirez.github.io/teoria-de-sistemas/temario.html), en preparación; aquí usamos solo cinco palabras:

- **Entrada** (*input*): los datos que llegan. El mensaje del pedido de La Plaza por EDI.
- **Procesamiento** (*processing*): lo que el sistema hace con la entrada. Controlar el crédito, aplicar el precio, reservar 80 cajas de P01 y 40 de P05 del inventario.
- **Salida** (*output*): lo que entrega. La confirmación al cliente y la orden de preparación al almacén.
- **Almacenamiento** (*storage*): lo que guarda para después. El pedido, el cliente y el inventario quedan en las tablas del ERP; mañana alguien los consultará.
- **Realimentación** (*feedback*): el resultado que vuelve para corregir. Si en la entrega llega una caja dañada, queda en el sistema de transporte, ajusta la factura, aparece en el tablero de devoluciones y alguien cambia la regla de apilado de los pallets.

*Diagrama: **El ciclo de un sistema de información, con el pedido de La Plaza.** Tres recuadros en fila: la entrada (el mensaje EDI del pedido PED-2027-148392), el procesamiento (control de crédito y reserva de inventario) y la salida (confirmación y orden al almacén). Debajo del procesamiento, el almacenamiento (las tablas del ERP), con una flecha de doble punta porque el procesamiento lee y escribe. Una línea punteada baja desde la salida y sube hasta la entrada: la realimentación. Todo está dentro de un recuadro punteado, el entorno: la cadena, la autoridad tributaria y los proveedores.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html#01-diagrama-4))

Dos detalles dan profundidad a un dibujo sencillo. Primero, el sistema no vive aislado: el pedido lo manda un cliente y la factura la recibe una autoridad tributaria, y ambos cambian las reglas sin avisar. Segundo, la realimentación es lo que separa un sistema que se mejora de uno que solo repite. Si nadie vuelve a mirar el resultado, la caja aplastada se repite en cada entrega.

## Los sistemas de información informales: la hoja de cálculo, el correo y la libreta

Todo lo anterior suena a «sistema» con mayúscula: un ERP, un almacén, un EDI. Pero el pedido de La Plaza también viaja por canales que nadie diseñó. El comprador de la cadena, en vez de cambiar el pedido por el EDI, escribe un correo para cambiar 10 cajas de salsa de tomate por mayonesa. Un asistente de ventas lo lee y **corrige el pedido a mano en el ERP**. Y el crédito de la cadena no se revisa solo en el ERP: la analista abre un archivo, `clientes_vip_final_v3.xlsx`, que una sola persona mantiene y que tiene tres versiones anteriores sin que nadie sepa cuál manda.

Eso también es un sistema de información. Tiene personas (el asistente, la analista), procesos (se hace así «desde siempre»), datos (el cupo, la corrección) y tecnología (una hoja de cálculo y el correo). Se llaman **sistemas de información informales** y existen en todas las empresas por razones buenas:

- Son **rápidos**: no hay que pedirle nada a TI ni esperar un proyecto.
- Son **flexibles**: se adaptan al caso raro de ayer.
- Los **entiende su dueño**, que los hizo.

El problema aparece cuando carga algo crítico, y casi siempre aparece de estas formas:

- **Un solo dueño**: si se va de vacaciones, nadie sabe cómo funciona.
- **Sin control de versiones**: `_final_v3` es una confesión.
- **Sin permisos ni registro**: cualquiera puede cambiar una celda y nadie sabe quién ni cuándo.
- **Errores que no se ven**: una fórmula mal copiada produce un número creíble. El investigador Raymond Panko ha reunido durante años estudios de auditoría de hojas de cálculo, y la conclusión repetida es que un porcentaje alto de las hojas reales tiene errores; el sitio de [EuSpRIG](https://www.eusprig.org/horror-stories/) (grupo europeo de estudio del riesgo en hojas de cálculo) recoge casos públicos.
- **Datos duplicados**: la corrección de las 10 cajas existe en el ERP pero no en el EDI, y las dos versiones circulan.

La respuesta no es prohibir. Un informal que crece es una señal de que **el sistema formal no cubre una necesidad real**: la flexibilidad que la hoja ofrece es lo que el ERP todavía no da. A esta práctica de que las áreas usen herramientas por su cuenta se le llama **TI en la sombra** (*shadow IT*), y es un tema central del capítulo [«El mapa de aplicaciones»](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html). Primero hay que ver; después se decide qué se formaliza, qué se tolera y qué se retira. Quien trabaja con hojas críticas debe hacerse cuatro preguntas: ¿quién la mantiene?, ¿qué pasa si esa persona no está?, ¿quién revisa las fórmulas? y ¿dónde queda el respaldo?

## Un pedido de Alimentos Ejemplo, del llamado del cliente a la factura

Ahora se puede seguir el pedido completo. Es miércoles 20 de octubre de 2027 y el comprador de **Supermercados La Plaza** envía por EDI el pedido **PED-2027-148392**: **120 cajas** (80 de P01 Galletas de avena y 40 de P05 Salsa de tomate), por **US$6.000** sin impuestos. Esto ocurre después:

1. **EDI.** El mensaje llega al servicio de EDI, un SaaS de un proveedor del mercado, y se entrega al ERP.
2. **ERP: pedido y crédito (miércoles 20).** El ERP registra el pedido y revisa que la cadena tenga cupo de crédito. Aquí entra lo informal: la analista confirma el cupo en `clientes_vip_final_v3.xlsx`.
3. **WMS (jueves 21).** El WMS recibe la orden. En la bodega Sur, los operarios con lectores de mano separan las cajas, y el pedido sale despachado.
4. **TMS (viernes 22).** El TMS arma la ruta; el conductor entrega y la cadena firma la prueba de entrega.
5. **ERP: factura electrónica.** Con la entrega confirmada, el ERP emite la factura electrónica y la envía a la autoridad tributaria y a la cadena.
6. **Almacén de datos.** A las 02:00 de la madrugada, una carga nocturna copia la venta al almacén de datos.
7. **Tablero de ventas.** Al día siguiente, la venta aparece en el tablero de inteligencia de negocios (*Business Intelligence*, BI) que mira Marcela Bustos.

*Diagrama: **El recorrido del pedido PED-2027-148392.** Fila de arriba, de izquierda a derecha: el EDI de La Plaza (miércoles 20), el ERP que registra y controla el crédito (miércoles 20), el WMS que prepara y despacha desde la bodega Sur (jueves 21) y el TMS que lleva la ruta y registra la entrega (viernes 22). Fila de abajo, de derecha a izquierda: el ERP que emite la factura electrónica, el almacén de datos con su carga de las 02:00 y el tablero de ventas. A la izquierda, en recuadros de línea punteada, lo informal: el correo del comprador, el asistente que corrige a mano el ERP y la hoja de crédito. Las flechas punteadas entran al ERP.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html#01-diagrama-5))

Mira la figura con las cuatro piezas en la cabeza. Cada paso lo hace una **persona** (el comprador, la analista, el operario, el conductor), dentro de un **proceso** (reposición, crédito, preparación, entrega, facturación), con un **dato** que cambia de forma (de 120 a una factura de US$6.000 y a una fila de ventas) y con una **tecnología** distinta (seis aplicaciones en siete pasos). En ningún punto «el sistema» es una sola cosa. Y fíjate en dónde aparece lo informal: justo en los dos pasos donde alguien decide, el cambio del comprador y el crédito de la cadena. Es habitual. Donde hay una excepción o un criterio, la gente tiende a salir del sistema formal.

El primer laboratorio recorre este pedido paso a paso y deja activar el cambio por correo, para que veas en qué momento el dato deja de coincidir entre los sistemas.

> **Laboratorio interactivo: Sigue el dato**
>
> Recorre el pedido PED-2027-148392 de Supermercados La Plaza por los siete pasos. En cada uno verás la persona, el proceso, el dato y la tecnología que intervienen, y cómo el dato se vuelve información. Activa «El comprador pide un cambio por correo» y mira los pasos que quedan con datos distintos entre el EDI y el ERP, y en cuál de ellos alguien podría notarlo.
>
> Recorre el pedido PED-2027-148392 de Supermercados La Plaza (cadena y cifras sintéticas) paso por paso. Cada paso muestra la persona, el proceso, el dato y la tecnología que intervienen. Activa el cambio por correo y mira en qué paso el dato deja de coincidir entre los sistemas.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html#01-lab-1

Este recorrido es también el primer ejemplo de algo que el curso retomará con más detalle: el mismo pedido reaparece en el capítulo de tipos de sistemas, en el de procesos y en el de integración. Allí se verá que los siete pasos formales pasan por seis sistemas distintos, y que **entre sistema y sistema viaja un archivo, un mensaje o un correo**. El plan de Ricardo Sandoval trata, en buena parte, de esos tramos.

### Práctica (en el navegador): Sigue un documento de tu área por sus datos, sus personas y sus sistemas

Elige un documento que se use todos los días en tu área (una factura, una solicitud de compra, un reclamo, una orden de trabajo, un pedido) y arma, en una hoja de cálculo en línea gratuita o en un cuaderno, una tabla de seguimiento. Sirve cualquier hoja de cálculo (Google Sheets, LibreOffice Calc en línea, Excel en el navegador). No uses datos reales de personas: inventa un caso o usa uno anonimizado.

1. Escribe en la primera columna cada paso por el que pasa el documento desde que nace hasta que se archiva (de cinco a diez pasos).
2. Agrega cuatro columnas: **persona** (quién hace el paso), **proceso** (qué regla o procedimiento sigue), **dato** (qué datos se crean o cambian) y **tecnología** (en qué se registra: sistema, hoja de cálculo, correo, papel).
3. Agrega una columna final, **decisión**, y anota en qué pasos alguien decide algo con lo que ve.
4. Marca en otro color los pasos donde la tecnología es una hoja de cálculo, un correo, un mensaje o el papel.

**Qué observar:** cuántos pasos están en un sistema y cuántos en canales informales; en qué pasos el mismo dato se escribe dos veces; en qué pasos alguien tiene que decidir y de dónde saca la información para hacerlo. Si casi todos los pasos informales coinciden con los de decisión o excepción, es el mismo patrón del pedido de La Plaza.

La idea clave: **Un sistema de información son personas, procesos, datos y tecnología trabajando juntos; el programa es solo una pieza.**

### Pruébate

- **Ricardo Sandoval le dice al comité que «el ERP es nuestro sistema de información». ¿Qué le responderías?**
  Respuesta: Que el ERP es una pieza de tecnología, y muy importante, pero el sistema de información incluye también a las personas que lo usan, los procesos que lo rodean y los datos que guarda. Además, parte del trabajo de la empresa ocurre fuera del ERP (hojas, correos).
- **¿Por qué «120» no es información y «La Plaza pidió 120 cajas el 20-10-2027 por US$6.000» sí lo es?**
  Respuesta: Porque el primero es un número suelto, sin contexto. El segundo dice qué se cuenta (cajas), de quién (La Plaza), cuándo y por cuánto. El contexto es lo que convierte un dato en información.
- **Menciona dos críticas a la pirámide DIKW y para qué sirve igual.**
  Respuesta: La frontera entre escalones es borrosa, y no es una escalera de una sola dirección (lo que ya sabes decide qué datos recoges). Sirve como brújula para preguntar si algo es un número suelto o ya sabes qué significa y qué decisión sostiene.
- **¿Qué parte del ciclo de un sistema es la realimentación, y qué pasa si falta?**
  Respuesta: Es el resultado que vuelve para corregir el sistema, por ejemplo una caja dañada que cambia la factura y la regla de apilado. Si falta, el sistema repite el mismo error en cada ciclo.
- **¿Por qué lo informal suele aparecer donde hay una excepción o una decisión?**
  Respuesta: Porque el sistema formal está diseñado para el caso normal; cuando alguien necesita criterio o un caso raro, usa una hoja, un correo o una libreta, que son flexibles y rápidos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **EDI** y qué estándares de mensajes (como UN/EDIFACT o ANSI X12) se usan entre empresas?
   Pista: busca «EDI EDIFACT X12 diferencias».
2. ¿Qué es una **factura electrónica** en tu país y qué autoridad la valida?
   Pista: busca el nombre de la autoridad tributaria de tu país y «factura electrónica».
3. ¿Qué es un **lector de mano** y cómo identifica un producto en la bodega (código de barras, GS1, GTIN)?
   Pista: busca «GS1 GTIN código de barras producto».
4. ¿Qué es un **cupo de crédito** y cómo lo fija una empresa para cada cliente?
   Pista: busca «cupo de crédito clientes empresas cómo se calcula».
5. ¿Qué es una **prueba de entrega** (*proof of delivery*) y por qué importa para facturar?
   Pista: busca «proof of delivery prueba de entrega logística».

### Para saber más

- [Sistema de información (Wikipedia)](https://es.wikipedia.org/wiki/Sistema_de_informaci%C3%B3n) · artículo de referencia en español
- [Pirámide DIKW (Wikipedia, inglés)](https://en.wikipedia.org/wiki/DIKW_pyramid) · versiones y críticas
- [EuSpRIG: historias de terror de hojas de cálculo (inglés)](https://www.eusprig.org/horror-stories/) · casos públicos de errores
- [«Teoría de sistemas»](https://aaramirez.github.io/teoria-de-sistemas/temario.html) · curso hermano, en preparación
- [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/01-el-dato-como-activo.html) · curso hermano
- [«Sistemas ERP»: de las hojas al sistema único](https://aaramirez.github.io/sistemas-erp/01-de-las-hojas-al-sistema-unico.html) · curso hermano
