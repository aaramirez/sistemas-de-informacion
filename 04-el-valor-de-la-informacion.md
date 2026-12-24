---
titulo: "El valor de los sistemas de información: estrategia, cadena de valor y productividad"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 04 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/04-el-valor-de-la-informacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El valor de los sistemas de información: estrategia, cadena de valor y productividad

*El jueves 28 de octubre de 2027, Valeria Saavedra, la directora financiera de Alimentos Ejemplo, le hace a Ricardo Sandoval una pregunta que él todavía no sabe contestar: la empresa gasta US$2,4 M al año en tecnología y quiere saber qué valor recibe. Este capítulo explica cómo un sistema de información crea valor (con la cadena de valor de Porter y la ventaja competitiva), por qué tanta inversión en tecnología no se nota en los resultados (la paradoja de Solow), qué lo explica (los activos complementarios), cuánto vale la información para decidir y cómo se justifica una inversión sin engañarse.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/04-el-valor-de-la-informacion.html.

Es el jueves 28 de octubre de 2027. **Valeria Saavedra**, directora financiera de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados, revisa con **Ricardo Sandoval**, el jefe de **TI** (*information technology*, tecnología de la información), el primer borrador del presupuesto de 2028. Este año la empresa gasta **US$2,4 M** en tecnología, unos 2,4 % de sus ingresos. De ese gasto, el 78 % (US$1,87 M) se va en **operar** lo que ya existe y el 22 % (US$0,53 M) en **cambiar**. Hay pedidos nuevos: ampliar el asistente de cotizaciones a los 20 compradores, reemplazar el sistema del almacén antes de que pierda el soporte, comprar una plataforma de **inteligencia artificial** (IA, *artificial intelligence*).

Valeria no discute los pedidos. Pregunta algo más incómodo: «Cuando te apruebo un dólar para tecnología, ¿qué recibo a cambio? No me hables de lo que pasa si se cae el **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales: facturas, compras, inventario contable y nómina), eso ya lo sé. Dime qué ganamos». Ricardo Sandoval se queda un momento callado. Hasta hoy ha defendido su presupuesto con el miedo («si esto falla, no facturamos») y no con el valor. Hace diez días, el director general, **Ricardo Benavides**, le encargó el primer plan de sistemas de información, que irá a la junta directiva el 14 de diciembre con cifras que Valeria pueda firmar. Este capítulo es la respuesta que Ricardo Sandoval arma en una semana.

Todos los datos del curso son **sintéticos**: la empresa, las personas y las cifras son inventadas para enseñar. Los autores, los libros y los casos públicos que se citan, en cambio, son reales y llevan su enlace.

## La cadena de valor de Porter y los sistemas que sostienen cada eslabón

> **Imagínalo así.** Una receta de cocina con seis pasos: comprar los ingredientes, prepararlos, cocinarlos, servir, cobrar y atender los reclamos. Cada paso cuesta algo (ingredientes, tiempo, gas, personal), y la diferencia entre lo que paga el cliente por el plato y lo que costaron todos los pasos es la **ganancia**. Para ganar más hay dos caminos: que cada paso cueste menos, o que el plato valga tanto que el cliente acepte pagar más. Y para saber por dónde empezar hace falta ver los pasos uno por uno, no solo el total.

Esa es la idea de la **cadena de valor** (*value chain*), que el profesor Michael Porter, de la Escuela de Negocios de Harvard, propuso en su libro *Competitive Advantage* (1985). Porter descompone una empresa en nueve **actividades** que agregan valor y cuestan dinero. Cinco son **primarias**, porque tocan el producto desde la materia prima hasta el cliente: la logística de entrada (recibir y guardar), las operaciones (fabricar), la logística de salida (almacenar y despachar), el marketing y las ventas, y el servicio posterior a la venta. Cuatro son de **apoyo**, porque sirven a todas las anteriores: la infraestructura de la empresa (finanzas, planificación), la gestión de las personas, el desarrollo tecnológico y las compras. El **margen** (*margin*) es el valor que el cliente paga menos el costo de todas las actividades.

En el mismo año, Porter y Victor Millar publicaron en la *Harvard Business Review* el artículo [«How Information Gives You Competitive Advantage»](https://hbr.org/1985/07/how-information-gives-you-competitive-advantage), con una idea central: **la información no es una actividad más de la cadena, sino lo que corre por todas ellas**. Cada actividad crea y usa información (el pedido, el inventario, el reclamo), y la tecnología de la información cambia cómo se hace cada una. Por eso un **sistema de información** (*information system*, SI) no se evalúa «en general»: se evalúa eslabón por eslabón.

Eso hace Ricardo Sandoval con Lorena Vidal, la analista de procesos de su equipo: ponen debajo de cada eslabón de la cadena de Alimentos Ejemplo los sistemas que lo sostienen, nombrados sin marca:

| Eslabón | Qué hace en Alimentos Ejemplo | Sistemas que lo sostienen | Una medida del eslabón |
|---|---|---|---|
| Logística de entrada | Recibir la materia prima y los empaques | ERP (compras y recepción), sistema de almacén (**WMS**, *Warehouse Management System*) | Rechazo de materia prima: 1,2 % (meta interna 0,8 %) |
| Operaciones | Fabricar y envasar en la planta | Sensores e historiador de planta; **hueco:** `plan_produccion_semanal.xlsx` | Quiebre de stock: 4,0 % de las líneas pedidas (meta 2,0 %) |
| Logística de salida | Preparar y despachar unas 8.000 cajas por día hábil | WMS, **TMS** (*Transportation Management System*, sistema de gestión del transporte), **EDI** (*Electronic Data Interchange*, intercambio electrónico de datos) con las cadenas | Pedidos completos a tiempo (**OTIF**, *On Time In Full*): 88 % (meta 95 %) |
| Marketing y ventas | Vender a cadenas, distribuidores, tiendas y en línea | **CRM** (*Customer Relationship Management*, gestión de la relación con clientes), app de preventa, EDI, tienda en línea, punto de venta | Cuentas «activas» del CRM: 231.500 (clientes reales: unos 200.000) |
| Servicio | Atender reclamos y reponer | CRM, correo | Reclamos: 2.400 por millón de cajas (meta 1.800) |
| Infraestructura de la empresa | Finanzas, facturación, indicadores | ERP, almacén de datos, **BI** (*Business Intelligence*, inteligencia de negocios), suite de oficina | Cierre contable: 9 días hábiles (meta 5) |
| Personas | Nómina, selección, formación | Nómina en el ERP; una herramienta de selección contratada por el área, sin pasar por TI | Rotación: 20 % al año |
| Desarrollo tecnológico | Recetas, calidad, trazabilidad de lotes | **Hueco:** hojas de cálculo y papel en el laboratorio | Sin sistema que mida la trazabilidad |
| Compras | Solicitar, cotizar, evaluar, ordenar y pagar | ERP y asistente de cotizaciones | Comparar una solicitud: 1,5 h a mano, 0,7 h con el asistente |

*Diagrama: **La cadena de valor de Alimentos Ejemplo y sus sistemas.** Cuatro franjas de apoyo sobre cinco flechas de actividades primarias, y en cada una los sistemas que la sostienen: los núcleo en azul y los huecos (hojas de cálculo y papel) en naranja con trazo punteado. A la derecha, una flecha de «margen» cierra la cadena. Para leerla, recorre las cinco flechas de izquierda a derecha, como el producto, y mira dónde el naranja revela que no hay sistema.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/04-el-valor-de-la-informacion.html#04-diagrama-1))

La tabla permite hacer tres lecturas.

1. **Dónde hay sistema y dónde no.** Dos eslabones, operaciones y desarrollo tecnológico, descansan en hojas de cálculo y papel; el resto, en sistemas núcleo. Tiene sentido: los sistemas llegaron donde un proveedor ofrecía un producto estándar (ERP, WMS, CRM) y no donde el negocio era particular (cómo se planifica una planta de envasado).
2. **Los eslabones se afectan entre sí.** Porter llama **vínculos** (*linkages*) a las relaciones entre actividades: una decisión en un eslabón cambia el costo o el desempeño de otro. Un plan de producción mal hecho produce quiebres de stock, y el quiebre se paga en pedidos incompletos y en reclamos. Un sistema que mejora un eslabón sin mirar sus vínculos a veces solo traslada el problema.
3. **Cada eslabón tiene su propia medida.** Decir «la tecnología ayuda a la empresa» no se puede comprobar. Decir «el OTIF sube de 88 % a 95 % con el WMS y el TMS» sí. El laboratorio de abajo hace esa traducción.

> **Laboratorio interactivo: La cadena de valor**
>
> Elige un eslabón y mira qué sistemas lo sostienen y qué hueco tiene. Con el deslizador decides qué fracción de la brecha entre la medida actual y la meta cierran los sistemas, y el laboratorio calcula qué se gana en unidades del eslabón.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/04-el-valor-de-la-informacion.html#04-lab-1

Los números del laboratorio salen de las cifras del ejemplo: bajar el costo del material de 13,50 a 12,15 dólares por caja, en 2.000.000 de cajas al año, es una diferencia de US$2,7 M; subir el OTIF de 88 % a 95 % son 70.000 pedidos más completos y a tiempo al año (de 1.000.000). Son ganancias **posibles**: lo que los sistemas aportan de ellas se verá en las dos últimas secciones.

## Ventaja competitiva: costo, diferenciación y enfoque

> **Imagínalo así.** Tres tiendas en la misma avenida. Una vende lo más barato y vive de volumen. Otra vende lo mismo, pero atiende mejor y entrega a domicilio: le pagan un poco más. La tercera vende solo productos sin gluten y a su clientela no le sirve otra. Las tres pueden prosperar; la que no, es la cuarta, que no es la más barata, ni la mejor, ni la especializada.

Esas tres tiendas son las **estrategias genéricas** (*generic strategies*) de Porter (*Competitive Strategy*, 1980; *Competitive Advantage*, 1985). Una **ventaja competitiva** (*competitive advantage*) es lo que permite a una empresa ganar más que sus rivales de manera sostenida. Porter dice que solo hay dos fuentes, **costo** o **diferenciación**, y dos alcances, todo el mercado o un segmento. De ahí salen tres estrategias:

- **Liderazgo en costos** (*cost leadership*): hacer lo mismo que los demás con un costo menor y ganar con eso, sea bajando los precios o ganando más por unidad.
- **Diferenciación** (*differentiation*): ofrecer algo que el cliente valora y por lo que paga más o compra más: calidad, confiabilidad, servicio, marca.
- **Enfoque** (*focus*): servir muy bien a un segmento (un tipo de cliente, un canal, una región) con costo bajo o con diferenciación.

*Diagrama: **Las estrategias genéricas y las apuestas de Alimentos Ejemplo.** Una matriz de dos por dos: en las columnas, la fuente de la ventaja (costo menor o diferenciación); en las filas, el alcance (todo el mercado o un segmento). Arriba, «Liderazgo en costos» (bajar el material de 13,50 a 12,15 dólares por caja) y «Diferenciación» (el proveedor más confiable, con el OTIF como medida). Abajo, «Enfoque»: sin apuesta hoy en costos, y la Línea Balance y País vecino en diferenciación. Para leerla, ubica cada apuesta en su casilla y pregunta qué sistemas necesita.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/04-el-valor-de-la-informacion.html#04-diagrama-2))

El plan estratégico 2027–2031 de Alimentos Ejemplo mezcla las tres estrategias: baja el costo del material (costos), quiere ser «el proveedor más confiable del supermercado» (diferenciación: pedidos completos y a tiempo, y menos reclamos) y apuesta por la Línea Balance y por exportar al país vecino desde 2029 (enfoque). Cada una pide sistemas distintos, como muestra la figura.

Hay una advertencia importante, y también viene de Porter. En su artículo [«What Is Strategy?»](https://hbr.org/1996/11/what-is-strategy) (1996) distingue la **eficacia operativa** (*operational effectiveness*: hacer mejor lo que todos hacen) de la **estrategia** (hacer algo distinto o hacerlo de otra manera). La eficacia operativa se copia: lo que hoy es ventaja mañana es lo normal. Con la tecnología pasa lo mismo, como planteó Nicholas Carr en [«IT Doesn't Matter»](https://hbr.org/2003/05/it-doesnt-matter) («La TI no importa», 2003): cuando una tecnología está al alcance de todos, deja de diferenciar. El ERP, la factura electrónica y el correo ya no dan ventaja: son requisitos. Un sistema de información cumple, entonces, uno de **tres papeles**:

1. **Requisito** (*table stakes*): sin él no se puede operar ni cumplir la ley. La facturación electrónica. Su valor es **no perder**.
2. **Eficiencia**: hacer lo mismo con menos horas, errores o inventario. El asistente de cotizaciones. Su valor es **bajar el costo**, y los competidores lo copiarán.
3. **Diferenciación**: hacer algo que el cliente nota y que los demás no hacen igual. Un OTIF que el supermercado ve y que mejora cada trimestre. Su valor es **ganar clientes o precio**, mientras sea difícil de copiar.

Casi todo el gasto de TI está en los dos primeros papeles, y no es un defecto. Pero conviene saber el papel de cada inversión antes de pedir su aprobación, porque se justifican distinto: un requisito, con el riesgo de no tenerlo; una eficiencia, con horas y dólares; una diferenciación, con clientes y precio.

## La paradoja de la productividad de Solow y lo que se aprendió de ella

> **Imagínalo así.** Un taller de carpintería compra una sierra eléctrica carísima y, al mes, salen las mismas mesas por semana. ¿La sierra no sirve? Quizá las tablas siguen llegando sin cortar a medida, los carpinteros miden a mano porque no confían en ella y la mesa de trabajo está al otro lado. La sierra está; el taller no cambió. Mirar solo el resultado de la semana no distingue entre «la herramienta no sirve» y «todavía no cambiamos la manera de trabajar».

En 1987 las empresas de Estados Unidos llevaban más de veinte años comprando computadores, y la productividad del país casi no crecía. El economista **Robert Solow**, del MIT, premio Nobel de economía de ese año, lo resumió el 12 de julio en una reseña en la *New York Times Book Review*: «Se ve la era de la computadora en todas partes menos en las estadísticas de productividad» (*you can see the computer age everywhere but in the productivity statistics*). La frase quedó como la **paradoja de la productividad** (*productivity paradox*), también llamada paradoja de Solow. La **productividad** (*productivity*) es cuánto se produce por unidad de recurso, por ejemplo, por hora trabajada. Si la tecnología es tan buena, ¿por qué no se ve?

Se propusieron varias explicaciones, y las cuatro sirven todavía para una empresa mediana:

1. **Se mide mal.** Mucho de lo que la tecnología mejora (variedad, rapidez, calidad del servicio) no cabe en las estadísticas. Una empresa tampoco lo mide: cuenta las horas de trabajo, pero no los errores que ya no ocurren.
2. **Hay demora.** Es la explicación más fuerte. El historiador económico **Paul David** la ilustró en 1990 con el motor eléctrico: las primeras centrales comerciales abrieron en la década de 1880, pero la productividad de las fábricas no despegó hasta la de 1920, porque estaban diseñadas alrededor de un gran motor de vapor con ejes y correas. Cuando cambiaron su distribución (un motor pequeño en cada máquina y una planta en un solo piso), recién apareció la ganancia: la electricidad llegó mucho antes de que cambiara la fábrica.
3. **Se reparte, no se crea.** Algunas inversiones sirven para quitarle clientes a otro y no para producir más: para la empresa que gana es ventaja; para la economía, suma cero.
4. **Se administra mal.** Proyectos que fracasan, sistemas que se compran y no se usan. Es el tema de los capítulos sobre adquirir e implantar.

Con el tiempo, los datos le dieron la razón a la segunda explicación. A mediados de los años noventa la productividad de Estados Unidos aceleró, y los estudios de empresa mostraron lo que la estadística general escondía: **la tecnología rendía mucho más en las empresas que además cambiaban su forma de trabajar**. Erik Brynjolfsson, del MIT y luego de Stanford, había descrito el problema en 1993 y, con Lorin Hitt, mostró en [«Beyond Computation»](https://www.aeaweb.org/articles?id=10.1257/jep.14.4.23) (*Journal of Economic Perspectives*, 2000) que en las empresas que combinaban computadores con cambios en su organización, la contribución era mucho mayor y aparecía varios años después de la compra. Años más tarde, Brynjolfsson, Daniel Rock y Chad Syverson llamaron a ese patrón la **curva en J de la productividad** (*productivity J-curve*): primero, el costo de la inversión y de aprender, con resultados iguales o peores; después, el despegue.

*Diagrama: **La curva en J.** Las dos curvas del laboratorio siguiente, con sus valores: el beneficio neto acumulado, en miles de US$, a lo largo de cinco años. La de «tecnología sola» empieza en −200, apenas se mueve y termina en −72,5. La de «tecnología con procesos, personas y datos» empieza más abajo (−460, el punto más bajo, en la compra), sube, supera a la otra entre el año dos y el tres, pasa a positivo poco después del año tres y termina en +500. Una línea horizontal marca el cero. Para leerla, mira el punto más bajo: es donde la inversión ya se hizo y el resultado todavía no llegó, el momento en que se cancela lo que habría dado resultado.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/04-el-valor-de-la-informacion.html#04-diagrama-3))

La consecuencia práctica es directa. Un sistema nuevo suele **empeorar** los resultados antes de mejorarlos: la gente trabaja más lento mientras aprende, se mantienen dos sistemas a la vez, aparecen los datos sucios. Quien mide al tercer mes concluye que «no sirve»; quien mide al tercer año, lo contrario. Ricardo Sandoval escribe una regla para el plan: toda inversión trae **cuándo se espera ver el primer efecto y cuándo el beneficio completo**, y no se evalúa antes.

## Los activos complementarios: procesos, personas y datos

> **Imagínalo así.** Una mesa con cuatro patas. La tecnología es una pata; las otras tres son los procesos, las personas y los datos. Puedes tener una pata de acero inoxidable, la mejor del mercado, y la mesa igual se inclina si una de las otras es corta. Comprar una pata mejor no arregla una mesa que cojea por las demás.

Un **activo complementario** (*complementary asset*) es algo que no produce valor por sí solo, pero que hace que otra inversión lo produzca. El economista David Teece usó el término en 1986 para hablar de innovaciones; Brynjolfsson y sus colegas lo aplicaron a la tecnología de la información. Dos activos son complementarios cuando el valor de uno aumenta con el del otro: un teléfono sin red no sirve, ni una red sin teléfonos. En la empresa, los complementos de un sistema de información son tres:

- **Procesos rediseñados** (*redesigned processes*): quién hace qué, en qué orden, con qué reglas, aprobaciones y autoridad para decidir. Un sistema que repite el proceso de papel sale caro y casi no cambia nada, y un tablero que muestra el quiebre de stock no sirve si nadie puede cambiar el plan de producción. Michael Hammer sostuvo en 1990, [«Reengineering Work: Don't Automate, Obliterate»](https://hbr.org/1990/07/reengineering-work-dont-automate-obliterate), que automatizar los procesos viejos solo los acelera: hay que rediseñarlos desde cero.
- **Personas**: formación, nuevos roles, incentivos y un jefe que usa el sistema y no pide el informe en Excel. Es el tema del capítulo sobre implantar y adoptar.
- **Datos**: maestros limpios, definiciones comunes, calidad. Con datos sucios, el sistema entrega resultados sucios más rápido. Es el territorio del curso [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/).

Estos complementos tienen una propiedad incómoda: **cuestan más que la tecnología y no se ven en la factura del proveedor**. Los estudios de Brynjolfsson y sus colegas coinciden en que por cada dólar de equipos y programas hay varios de capital intangible (formación, rediseño, datos). La licencia se ve en el presupuesto; el cambio de procesos no.

En Alimentos Ejemplo hay un caso reciente. El asistente de cotizaciones del piloto de 2027 redujo la comparación de cada solicitud de 1,5 h a 0,7 h, pero la semana del 16 de agosto el 6 % de las comparaciones tuvo errores: dos proveedores cotizaban en unidades distintas (cajas, bolsas, kilos) y el asistente las trataba como iguales. No falló la IA: faltaba un **activo complementario**, el catálogo de unidades de **Diana Cuevas**, la analista de datos maestros, publicado el 27 de agosto. En septiembre el error bajó a 1,0 %. La historia completa está en el curso [«Gestión por resultados con IA»](https://aaramirez.github.io/gestion-por-resultados/).

*Diagrama: **La mesa de cuatro patas.** Dos mesas lado a lado. La de la izquierda tiene las cuatro patas del mismo largo (tecnología, procesos, personas y datos): la tapa está nivelada y sostiene una bolsa con la etiqueta «valor». La de la derecha tiene la pata de tecnología larga y las otras tres cortas: la tapa se inclina y la bolsa resbala. Para leerla, localiza la pata más corta: ese es el complemento que falta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/04-el-valor-de-la-informacion.html#04-diagrama-4))

> **Laboratorio interactivo: Los activos complementarios**
>
> Invierte US$200 mil en tecnología y decide cuánto gastas, además, en rediseñar el proceso, formar a las personas y limpiar los datos. La curva muestra el resultado neto acumulado de cinco años. Con la tecnología sola la curva baja al comprar y no remonta (−US$72,5 mil a los cinco años); con los tres complementos baja más al principio (−US$460 mil), pero termina en +US$500 mil.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/04-el-valor-de-la-informacion.html#04-lab-2

El modelo del laboratorio es **didáctico**: no mide un caso real, hace visible que los complementos se potencian entre sí. Cada uno tiene un gasto «suficiente» (el rediseño necesita el 60 % de lo que cuesta la tecnología) y si falta uno, el resto rinde mucho menos. Con los tres completos, el neto acumulado va de −460 en la compra a −430, −280, −40, +230 y +500 al año cinco; supera a la tecnología sola entre el año dos y el tres y pasa a positivo poco después del tres.

## El valor de la información para decidir mejor

> **Imagínalo así.** Antes de salir miras el pronóstico del tiempo: si dice lluvia, llevas paraguas. La información tiene valor porque **cambia lo que haces**. Si nunca llevaras paraguas, el pronóstico no valdría nada para ti, por exacto que fuera.

Esta es la idea central de la **teoría del valor de la información** (*value of information*), que Ronald Howard formuló en 1966: **un dato vale lo que cambia una decisión, y no más**. Dicho al revés, la información que no cambia ninguna decisión, por cara y bonita que sea, vale cero. Es la prueba para cualquier informe: ¿qué decisión cambiaría si saliera distinto? En junio de 2027, Ricardo Benavides recibió el informe de mayo: 52 páginas, 31 gráficos y ninguna decisión pedida. Era exacto y costoso, y valía poco.

Un ejemplo con números inventados. Cada semana, **Federico Lagos**, el director de operaciones, debe decidir cuántas cajas de **P05 Salsa de tomate** fabricar. La demanda de la semana siguiente puede ser **7.000** o **10.000** cajas, con igual probabilidad. Cada caja vendida deja un **margen de contribución** (*contribution margin*) de US$24,50 (precio de US$50 menos US$25,50 de costo variable); cada caja que no se vende se pierde con su costo de US$25,50. Puede producir 7.000 o 10.000 cajas.

| Decisión | Si la demanda es 7.000 | Si la demanda es 10.000 | Valor esperado |
|---|---|---|---|
| Fabricar 7.000 | US$171.500 | US$171.500 | **US$171.500** |
| Fabricar 10.000 | US$171.500 − 3.000 × 25,50 = **US$95.000** | US$245.000 | US$170.000 |

Sin más información, la mejor decisión es fabricar 7.000 cajas, con un valor esperado de US$171.500 por semana. Ahora imagina que Federico pudiera **saber** con certeza cuál será la demanda: fabricaría 10.000 si fuera alta (US$245.000) y 7.000 si fuera baja (US$171.500). Con información perfecta, el valor esperado es (245.000 + 171.500) ÷ 2 = **US$208.250**. La diferencia, **US$36.750 por semana**, se llama **valor esperado de la información perfecta** (*expected value of perfect information*, EVPI). Es un **tope**: ningún pronóstico ni sistema, por bueno que sea, puede valer más que eso para esta decisión. Si un sistema de planificación cuesta más que lo que valdría esa información, no se compra.

Los pronósticos reales no son perfectos. Con uno que acierta el 80 % de las veces, y que Federico sigue cuando dice «alta» o «baja», el valor esperado sube de US$171.500 a US$193.250, una ganancia de **US$21.750 por semana**: casi el 60 % de la ganancia máxima. Uno que acierta el 50 % de las veces, igual que lanzar una moneda, no vale nada, y uno que acierta menos del 51 % tampoco, porque no justifica cambiar la decisión. En la práctica de más abajo se calcula el EVPI.

*Diagrama: **El valor de saber antes de decidir.** A la izquierda, la tabla de pagos de dos por dos (fabricar 7.000 o 10.000, contra demanda de 7.000 o 10.000). En el centro, dos barras de valor esperado, «sin información» (US$171.500) y «con información perfecta» (US$208.250), y su diferencia, «EVPI: US$36.750 por semana». A la derecha, el valor de un pronóstico según su acierto: cero hasta el 51 %, US$21.750 en el 80 % y US$36.750 en el 100 %. Para leerla, sigue la barra: la información no crea dinero, evita el error de fabricar lo que no se vende.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/04-el-valor-de-la-informacion.html#04-diagrama-5))

Para que la información sirva debe ser además **exacta** (*accurate*: un dato maestro mal escrito lleva a decidir sobre el cliente equivocado), **oportuna** (*timely*: el inventario que llega a la tienda en línea cada cuatro horas permite vender cajas que ya no existen) y **relevante** (*relevant*: un informe de 31 gráficos suele esconder el que importa). Y tiene un costo (buscarla, guardarla, limpiarla, protegerla) que a veces supera su valor: hay que preguntar cuánto vale la decisión que se mejora y cuánto cuesta mejorarla; a veces lo barato es decidir con lo que se tiene.

### Práctica (en el navegador): Calcula en una hoja de cálculo cuánto vale la información

Abre una hoja de cálculo (Excel, LibreOffice Calc o Google Sheets) y arma la tabla de pagos de la salsa de tomate, sin programar.

1. En la columna A, escribe dos filas: «Fabricar 7.000» y «Fabricar 10.000». En las columnas B y C, los títulos «Demanda 7.000» y «Demanda 10.000».
2. Pon en celdas aparte el margen (24,5), el costo de la caja no vendida (25,5) y la probabilidad de demanda alta (0,5).
3. Calcula los cuatro pagos con fórmulas. Por ejemplo, fabricar 10.000 con demanda de 7.000 es `=7000*24,5-3000*25,5` (con punto decimal si tu hoja lo pide). La tabla debe dar 171.500, 171.500, 95.000 y 245.000.
4. En la columna D, el valor esperado de cada fila con `=B2*(1-p)+C2*p`, donde `p` es la celda de la probabilidad. Escoge el mayor con `=MAX(D2:D3)`.
5. Calcula el valor con información perfecta: `=(1-p)*MAX(B2:B3)+p*MAX(C2:C3)`. Réstale el máximo del paso 4: ese es el EVPI.
6. Cambia la probabilidad de demanda alta a 0,3, a 0,7 y a 0,9, y mira cómo cambia el EVPI.

**Qué observar:** con p = 0,5 el EVPI debe dar 36.750. Con p = 0,3 el EVPI da 22.050; con 0,7, 22.950; con 0,9, 7.650. Cuando p se acerca a 0 o a 1, el EVPI baja hasta cero: si ya sabes lo que va a pasar, saber más no vale nada. La regla: **la información vale más cuando la incertidumbre es mayor y cuando la decisión cambia más el resultado**.

## Justificar un sistema: beneficios medibles, intangibles y riesgos

Todo esto desemboca en la pregunta de Valeria. Justificar un sistema es mostrar, antes de gastar y después de gastar, qué cambió y cuánto vale. Ricardo Sandoval ordena los beneficios en cuatro niveles, de lo más firme a lo más discutible:

| Tipo de beneficio | Ejemplo en Alimentos Ejemplo | Cómo se mide | Qué tan firme es |
|---|---|---|---|
| **Ahorro de costo** | Menos horas pagadas, menos desperdicio, un contrato que se cancela (retirar aplicaciones duplicadas, como las herramientas de encuestas) | Antes y después en el presupuesto o en la contabilidad | Alto, si el dinero sale del presupuesto |
| **Ingreso adicional o protegido** | Menos pedidos perdidos por quiebre de stock; más ventas por el OTIF | Frente a un grupo de comparación, no solo frente al pasado | Medio: hay otras causas |
| **Tiempo liberado** | 224 horas del piloto del asistente (unos US$5.600 equivalentes) | Horas por tarea antes y después | Bajo hasta que alguien usa ese tiempo para algo medible: son «equivalentes», no ahorro |
| **Riesgo evitado** | El sistema del almacén pierde el soporte el 31 de diciembre de 2028; un día sin ERP detiene US$400 mil de ventas | Probabilidad × impacto | Medio: es una estimación, pero obliga |

Y además de los beneficios hay **intangibles** (*intangible benefits*): mejor imagen con las cadenas, menos frustración de los equipos, capacidad para atender un canal nuevo. No se pueden despreciar, pero tampoco sumar: se les asigna una medida indirecta (por ejemplo, el **NPS** (*Net Promoter Score*) de cuentas clave o la rotación), o se dejan fuera del cálculo y se dice que se dejaron.

Tres reglas separan una justificación seria de un cuento:

1. **La línea base** (*baseline*) **antes del proyecto.** Si no se sabe cuánto tardaba la comparación de cotizaciones antes del asistente (1,5 h), después no hay cómo decir cuánto mejoró. La línea base se mide antes de empezar, no de memoria.
2. **El contrafactual** (*counterfactual*): **¿qué habría pasado sin el sistema?** En septiembre de 2027 el costo del material bajó 4,0 % en las compras que usaron el asistente, pero las compras sin el asistente bajaron 2,0 % (por el mercado y el tipo de cambio). El sistema se lleva solo la diferencia: 2,0 puntos, US$9.600 y no los US$19.200 que Sebastián Prieto reclamaba. El beneficio se achica, pero se defiende.
3. **Un dueño del beneficio, que firma.** Un beneficio sin dueño no existe. En el piloto lo reclama Sebastián Prieto y lo valida Valeria. El método completo está en el capítulo «Beneficios comprobados» de [«Gestión por resultados con IA»](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html).

Sobre el dinero, una nota. Para comparar un gasto de hoy con beneficios de varios años se usa el **valor presente neto** (*net present value*, VPN): cada flujo futuro se descuenta con una tasa que refleja el costo del capital, que en Alimentos Ejemplo es el 12,0 %. El resultado se acompaña con el **periodo de recuperación** (*payback*, los años que tarda en volver lo invertido). El cálculo de tres opciones a cinco años está en el capítulo sobre comprar, construir o suscribir.

### La respuesta a Valeria

El jueves siguiente, Ricardo Sandoval vuelve a la oficina de Valeria con una hoja que será la **ficha de valor** de cada inversión del plan. No contesta con un total, sino con cinco preguntas que cada propuesta debe responder:

1. **¿Qué papel cumple?** Requisito, eficiencia o diferenciación.
2. **¿Qué eslabón de la cadena mejora y con qué medida?** Con su línea base y su meta.
3. **¿Qué complementos necesita?** Procesos, personas y datos, con su costo, que se suma al de la tecnología.
4. **¿Cuándo se espera el primer efecto y cuándo el completo?** Por la curva en J, con fechas.
5. **¿Quién es el dueño del beneficio y cómo se verifica?** Con un contrafactual si hay otra causa posible.

Valeria lee la hoja y devuelve una condición: cualquier propuesta de más de US$50.000 al año llega al comité de tecnología (que se instala el 23 de noviembre) con su ficha completa; por debajo de esa cifra decide el dueño de negocio. Con esa condición la tecnología se discute con la misma disciplina que una nueva línea de envasado.

### Con qué se hace hoy

La justificación se arma casi siempre en una **hoja de cálculo** con los flujos por año, el VPN y la sensibilidad (qué pasa si el beneficio es la mitad). Para ordenar propuestas hay herramientas de **gestión de la cartera de proyectos** (*project portfolio management*, PPM); para saber cuánto cuesta cada servicio de tecnología, el enfoque **TBM** (*Technology Business Management*) del [TBM Council](https://www.tbmcouncil.org/); y para el gobierno, el marco **COBIT** (*Control Objectives for Information and Related Technologies*) de **ISACA**, asociación internacional de auditoría y gobierno de sistemas de información, que trata la entrega de valor como objetivo (capítulo de gobierno de TI). Las marcas cambian cada año: lo que dura es la disciplina de la ficha de valor.

> **En la práctica.** Antes de pedir dinero para un sistema, Ricardo Sandoval se pregunta **«¿qué decisión o qué proceso va a cambiar, y quién lo va a notar?»**. Si la respuesta es «nadie en particular», es una compra y no una inversión; si nombra a una persona y a una medida («Federico Lagos, el quiebre de stock»), ya hay dueño, línea base y forma de verificarse.

La idea clave: **La tecnología sola no crea valor: lo crea cuando cambian los procesos y las decisiones que sostiene.**

### Pruébate

- **¿Por qué el ERP o la facturación electrónica ya no dan ventaja competitiva?**
  Respuesta: Porque están al alcance de todos: son requisitos. Su valor es no perder, no ganar.
- **¿Qué es la curva en J y qué error de gestión provoca?**
  Respuesta: Resultados que primero empeoran por la inversión y el aprendizaje y luego mejoran con fuerza. El error es medir en el valle y cancelar lo que habría rendido.
- **Menciona los tres activos complementarios de un sistema de información.**
  Respuesta: Procesos rediseñados (incluida la autoridad para decidir), personas (formación e incentivos) y datos de calidad.
- **Si la demanda es 7.000 o 10.000 cajas con igual probabilidad, fabricar 7.000 da US$171.500 y la información perfecta da US$208.250, ¿cuánto es el EVPI?**
  Respuesta: US$36.750 por semana: es el tope de lo que puede valer cualquier pronóstico para esa decisión.
- **¿Por qué el beneficio del asistente de cotizaciones se contó como US$9.600 y no como US$19.200?**
  Respuesta: Porque las compras sin el asistente también bajaron 2,0 % por otras causas. Solo se le atribuye la diferencia frente al grupo de comparación (el contrafactual).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el NPS y cómo se calcula?
   Pista: busca «Net Promoter Score cómo se calcula promotores detractores».
2. ¿Qué es el OTIF y cómo se mide en una cadena de suministro?
   Pista: busca «OTIF On Time In Full cómo se calcula».
3. ¿Qué es COBIT y qué objetivos de gobierno define?
   Pista: busca «COBIT 2019 ISACA objetivos de gobierno y gestión».
4. ¿Qué dice la ley de Moore y cómo explica que procesar información sea cada vez más barato?
   Pista: busca «ley de Moore costo por transistor».
5. ¿Qué es la economía de la información y por qué la información cuesta producirla pero casi nada copiarla?
   Pista: busca «Shapiro Varian Information Rules costo marginal cero».

### Para saber más

- [Porter y Millar (1985): How Information Gives You Competitive Advantage](https://hbr.org/1985/07/how-information-gives-you-competitive-advantage) · el artículo que une la cadena de valor con la información (en inglés)
- [Porter (1996): What Is Strategy?](https://hbr.org/1996/11/what-is-strategy) · la diferencia entre eficacia operativa y estrategia (en inglés)
- [Carr (2003): IT Doesn't Matter](https://hbr.org/2003/05/it-doesnt-matter) · el argumento de que la tecnología al alcance de todos no diferencia (en inglés)
- [Brynjolfsson y Hitt (2000): Beyond Computation](https://www.aeaweb.org/articles?id=10.1257/jep.14.4.23) · tecnología y transformación de la organización en el rendimiento de las empresas (en inglés)
- [Brynjolfsson, Rock y Syverson: The Productivity J-Curve](https://www.aeaweb.org/articles?id=10.1257/mac.20180386) · por qué los intangibles retrasan el efecto de las tecnologías nuevas (en inglés)
- [Hammer (1990): Reengineering Work: Don't Automate, Obliterate](https://hbr.org/1990/07/reengineering-work-dont-automate-obliterate) · rediseñar el proceso antes de automatizarlo (en inglés)
- [Curso «Gestión por resultados con IA»: beneficios comprobados](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html) · de la misma biblioteca: beneficios comprobados con línea base y contrafactual
