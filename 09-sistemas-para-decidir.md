---
titulo: "Sistemas para decidir: reportes, BI, tableros, analítica y modelos"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 09 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/09-sistemas-para-decidir.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sistemas para decidir: reportes, BI, tableros, analítica y modelos

*El lunes 15 de noviembre de 2027, Ricardo Sandoval le pide a Tomás Quintero la lista de los reportes y tableros que usa Alimentos Ejemplo, y lo primero que descubre es que los sistemas de los capítulos anteriores existen para que alguien decida algo. Este capítulo recorre los sistemas que convierten los datos en decisiones: del reporte impreso al autoservicio, la inteligencia de negocios y su capa semántica, los cuatro tipos de analítica, los modelos de simulación y optimización, los tableros que se usan y la decisión de compras con y sin sistema.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/09-sistemas-para-decidir.html.

Es el lunes 15 de noviembre de 2027. **Ricardo Sandoval**, jefe de TI (*Information Technology*, tecnología de la información) de **Alimentos Ejemplo** (fabricante ficticio de alimentos envasados, 1.000 empleados, 20 áreas, unos US$100 M de ingresos), lleva cuatro semanas haciendo el inventario y mapeando los datos y las integraciones de los sistemas. Hoy le hace a **Tomás Quintero**, el analista de inteligencia de negocios, una pregunta que parece de curiosidad: «¿cuántas de estas cosas se usan para decidir algo?». Tomás tiene cinco tableros, **Camila Rojas** (control de gestión) le pide análisis cada semana, y **Ricardo Benavides**, el director general, tiene su propio panel. Pero cuando Ricardo Sandoval le pregunta qué decisión cambió el último reporte, Tomás se queda pensando.

Ese silencio es el tema del capítulo. Los sistemas de los capítulos 5 a 8 (aplicaciones, procesos, datos e integración) registran y mueven. Los **sistemas para decidir** son los que usan eso para que alguien elija mejor. Todo el ejemplo es **sintético**, como el curso. Los cuatro tipos de analítica son tema de «[Analítica de datos para el negocio](https://aaramirez.github.io/analitica-de-negocio/02-cuatro-tipos-de-analitica.html)»; los tableros, de «[Tableros de indicadores](https://aaramirez.github.io/tableros-de-indicadores/01-para-que-sirve-un-tablero.html)». Aquí se ubican dentro del mapa de sistemas de la empresa.

## Del reporte impreso al autoservicio

Los primeros sistemas de información de las empresas, en los años sesenta y setenta, eran **reportes**: listados impresos que el centro de cómputo producía por lotes. Quien necesitaba un dato lo pedía a TI, esperaba días o semanas y recibía un papel con más columnas de las que quería. Ya en 1958, Hans Peter Luhn, de IBM, describió en un artículo un «sistema de inteligencia de negocios» para distribuir información a cada persona según sus intereses; la idea era vieja, la tecnología no.

Luego vinieron etapas que se acumulan, no se reemplazan:

- Años 1970: los **sistemas de apoyo a la decisión** (*Decision Support Systems*, **DSS**), con modelos que un analista corría para una pregunta concreta.
- Años 1980: los **sistemas de información para la dirección** (*Executive Information Systems*, **EIS**), con semáforos y totales para el director.
- Años 1990: la **inteligencia de negocios** (*Business Intelligence*, **BI**), un término que Howard Dresner, de Gartner, popularizó en 1989 como paraguas de métodos y herramientas para decidir con datos, ahora sobre un **almacén de datos** (*data warehouse*) y con analistas que arman informes.
- Desde 2010 aproximadamente: el **autoservicio** (*self-service BI*), donde cada área explora sus datos ya modelados, con permisos, sin pedirle cada informe a TI.

*Diagrama: **Cinco etapas de los sistemas para decidir.** Una línea de izquierda a derecha con cinco cajas: reporte impreso (1960–70, lo produce TI, semanas de demora), apoyo a la decisión (años 1970, modelos y simulación), sistemas para la dirección (años 1980, semáforos para el director), BI y almacén (años 1990, datos integrados, analistas que arman informes) y autoservicio (2010 en adelante, cada área explora). Una flecha de abajo dice que la pregunta se acerca a quien decide. Una nota recuerda que Alimentos Ejemplo tiene almacén y BI desde 2024 y autoservicio desde enero de 2027.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/09-sistemas-para-decidir.html#09-diagrama-1))

Alimentos Ejemplo recorrió esas etapas más o menos en ese orden: reportes del ERP (*Enterprise Resource Planning*, planificación de recursos empresariales), hojas de cálculo, un BI y un almacén de datos en 2024, y **autoservicio desde enero de 2027**. Cada etapa acerca la pregunta a quien decide, y cada una trae un costo conocido: cuando cada área puede armar su propio gráfico, aparecen cifras que no coinciden. Ese es exactamente el problema de las tres cifras de clientes del [capítulo 7](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html), y por eso la siguiente sección trata de dónde vive la definición de cada cifra.

## La inteligencia de negocios (BI): modelo, capa semántica y visualización

Una solución de **BI** tiene capas, y conviene separarlas porque cada una tiene su dueño y su manera de fallar:

1. **Fuentes**: de dónde salen los datos. En Alimentos Ejemplo, el almacén de datos (`dw.fact_ventas`, `dw.v_otif`, `dw.v_clientes_activos`) que carga cada noche a las 02:00, como se vio en el capítulo 7.
2. **Modelo**: cómo se organizan los datos para preguntarles. Es el **modelo estrella** (*star schema*) del almacén: una tabla de hechos (las líneas vendidas) y sus dimensiones (fecha, producto, cliente, región y canal).
3. **Capa semántica** (*semantic layer*): donde se definen **una sola vez** las métricas del negocio, con su nombre, su fórmula, su dueño y su versión: ventas netas, OTIF (*On Time In Full*, pedidos completos y a tiempo), cliente activo, margen. Es un diccionario que traduce de «sumar la columna `venta` de las líneas facturadas, menos devoluciones» a «ventas netas».
4. **Visualización**: los tableros y las consultas de autoservicio, que dibujan las métricas.

> **Imagínalo así.** Un restaurante con una carta y una cocina. La cocina (las fuentes y el modelo) tiene ingredientes y recetas; la capa semántica es la carta: el nombre del plato y lo que lleva, igual para todos los meseros; y los tableros son los platos servidos. Si cada mesero describe el «plato del día» con sus propias palabras, dos clientes de la misma mesa reciben cosas distintas. Si la carta es una sola, todos sirven lo mismo.

*Diagrama: **Cuatro capas de una solución de BI.** De izquierda a derecha: fuentes (el almacén de datos con `dw.fact_ventas`, `dw.v_otif` y `dw.v_clientes_activos`), modelo (hechos y dimensiones de fecha, producto, cliente, región y canal), capa semántica (métricas definidas una sola vez: ventas netas, OTIF, cliente activo) y visualización (los cinco tableros de Tomás y las consultas de autoservicio). Abajo, dos recuadros: sin capa semántica, la definición vive en cada tablero y cada uno da una cifra distinta; con capa semántica, la definición vive una sola vez y todos dan la misma.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/09-sistemas-para-decidir.html#09-diagrama-2))

La capa semántica es donde se cumple lo que el gobierno del dato decide. Cuando el comité aprueba que «cliente activo» es el que compró en los últimos doce meses, esa regla se escribe en la capa semántica y **todos** los tableros la heredan; si no, cada tablero la reimplementa a su manera. El plan de sistemas lo recoge en la **iniciativa I11** (catálogo de datos y capa semántica): US$200 mil de inversión y US$45 mil al año, tres trimestres, y llega en 2028 el catálogo y entre 2028 y 2029 la capa semántica, como la hoja de ruta de «[Definir indicadores](https://aaramirez.github.io/definicion-de-indicadores/)». Mientras tanto, la definición se mantiene en el glosario que aprobó el comité.

> **En la práctica.** Los productos de BI son una categoría muy poblada. A diciembre de 2026, ejemplos públicos del mercado son Microsoft Power BI, Tableau, Qlik, Looker, y las alternativas abiertas Metabase y Apache Superset; casi todos tienen hoy alguna forma de capa semántica y de preguntas en lenguaje natural con IA (*Artificial Intelligence*, inteligencia artificial). El BI de Alimentos Ejemplo (**SaaS**, *Software as a Service*, software como servicio, desde 2024) es uno de ellos; el curso no lo nombra porque lo que importa no es la marca sino quién define las métricas y quién puede cambiarlas. La comparación de herramientas está en «[Tableros de indicadores](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html)» y el camino del dato al tablero, en su [capítulo 13](https://aaramirez.github.io/tableros-de-indicadores/13-del-dato-al-tablero.html).

## Analítica descriptiva, diagnóstica, predictiva y prescriptiva

La **analítica** (*analytics*) es el uso sistemático de datos y modelos para responder preguntas. Se suele ordenar en cuatro tipos, de menor a mayor dificultad y valor. El curso «Analítica de datos para el negocio» los desarrolla; aquí se resumen en una tabla, con la pregunta que cada tipo responde y un ejemplo con la queja que **Marcela Bustos** trajo en diciembre de 2026: «las ventas del sur bajaron».

| Tipo | Pregunta | Qué hace | Ejemplo con la queja del sur |
|---|---|---|---|
| **Descriptiva** | ¿Qué pasó? | Resume el pasado | Sur entre septiembre y noviembre de 2026: US$645.897,96 contra US$708.519,50 un año antes (−8,8 %) |
| **Diagnóstica** | ¿Por qué pasó? | Busca las causas | Cuatro cadenas grandes del sur cayeron 77,6 % y explican toda la caída |
| **Predictiva** | ¿Qué pasará? | Estima el futuro con modelos | Si las cadenas siguen en su nivel, el Sur seguirá por debajo del año anterior |
| **Prescriptiva** | ¿Qué hacemos? | Recomienda acciones | Visitar primero las cadenas donde se perdió más, según las visitas disponibles |

Cada tipo exige más que el anterior: la descriptiva solo necesita buenos datos y una suma; la diagnóstica pide poder cortar los datos por cliente, producto o canal (el modelo estrella); la predictiva pide historia suficiente y un modelo; la prescriptiva pide, además, saber qué acciones existen, qué cuestan y qué recursos hay. Un error común es saltar a la predictiva sin tener resuelta la descriptiva: se predice sobre cifras que nadie entiende.

*Diagrama: **Una pregunta, cuatro respuestas.** Cuatro columnas que suben como una escalera: descriptiva (¿qué pasó?, Sur US$645.897,96 contra US$708.519,50, −8,8 %), diagnóstica (¿por qué?, cuatro cadenas del sur −77,6 %, explican toda la caída), predictiva (¿qué pasará?, con las cadenas en su nivel actual el Sur sigue por debajo) y prescriptiva (¿qué hacemos?, visitar primero las cadenas donde se perdió más). Una flecha arriba dice «más dificultad y más valor».* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/09-sistemas-para-decidir.html#09-diagrama-3))

> **Laboratorio interactivo: Los cuatro tipos de analítica**
>
> Responde la misma pregunta de ventas con cada tipo. En «descriptiva» ves cuánto bajó el Sur; en «diagnóstica» separas las cuatro cadenas grandes del resto y aparece la causa; en «predictiva» mueves el crecimiento del resto de las ventas y mides si alcanza a compensar; en «prescriptiva» eliges cuántas visitas hay y qué parte de lo perdido se recupera, y el modelo ordena las cadenas por valor. Los datos son los de la muestra sintética del curso de analítica.
>
> Datos de la muestra sintética de «Analítica de datos para el negocio» (46.919 líneas de venta de 1.000 clientes), región Sur, en dólares. Las «cuatro cadenas» son las cadenas grandes del sur (C0036 Supermercados La Plaza, C0054, C0065 y C0076). La muestra no es la venta total de Alimentos Ejemplo. El modelo de la predicción es muy simple a propósito: la venta del resto, igual que hace un año con el crecimiento que elijas, y las cadenas en su nivel de los últimos tres meses. La recuperación de la prescriptiva es un supuesto tuyo, no un dato.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/09-sistemas-para-decidir.html#09-lab-1

### Práctica (en el navegador): Los cuatro tipos con consultas en el navegador

*Esta sección tiene código; si no programas, lee este primer párrafo y vuelve al laboratorio de arriba.* Vas a abrir la base de la muestra (`ventas-ejemplo.sqlite`) en **Sqlime**, un sitio gratuito, sin registro, que corre SQLite dentro de tu navegador, y a responder la queja «las ventas del sur bajaron» con tres consultas en **SQL** (*Structured Query Language*, lenguaje de consulta estructurado). Nada sale de tu computador. Abre [sqlime.org con ventas-ejemplo.sqlite](https://sqlime.org/#https://aaramirez.github.io/analitica-de-negocio/datos/ventas-ejemplo.sqlite) (descarga unos 5 MB) y ejecuta cada consulta por separado, borrando la anterior, con el botón «run».

**Paso 1 (descriptiva).** Compara el Sur de septiembre a noviembre de cada año:

```
SELECT substr(fecha,1,4) AS anio, ROUND(SUM(venta),2) FROM ventas WHERE region='Sur' AND substr(fecha,6,2) IN ('09','10','11') GROUP BY 1
```

**Paso 2 (diagnóstica).** Busca los clientes que más cayeron entre los dos periodos:

```
SELECT cliente_id, ROUND(SUM(CASE WHEN fecha BETWEEN '2025-09-01' AND '2025-11-30' THEN venta ELSE 0 END),2) AS antes, ROUND(SUM(CASE WHEN fecha BETWEEN '2026-09-01' AND '2026-11-30' THEN venta ELSE 0 END),2) AS despues FROM ventas WHERE region='Sur' GROUP BY cliente_id ORDER BY despues - antes LIMIT 5
```

**Paso 3 (predicción ingenua).** Promedia los tres últimos meses del Sur, que es la predicción más simple posible:

```
SELECT ROUND(AVG(v),2) FROM (SELECT SUM(venta) AS v FROM ventas WHERE region='Sur' AND fecha >= '2026-09-01' GROUP BY substr(fecha,1,7))
```

**Qué observar:** (1) El paso 1 da 2025: 708.519,5 y 2026: 645.897,96, la baja de 8,8 %. (2) En el paso 2, los cuatro primeros renglones son C0054, C0065, C0076 y C0036 (la cadena Supermercados La Plaza), con caídas de unos 41.700, 38.200, 22.500 y 11.100 dólares: explican la baja. El quinto renglón (C0102) cae menos. (3) El paso 3 da 215.299,32 al mes, una predicción que no sabe nada de las cadenas: es la «predictiva» más barata, y sirve para ver qué agrega un modelo mejor. Falta el cuarto tipo: decidir qué hacer con lo que se aprendió es trabajo de personas con apoyo del modelo, que es lo que ve la siguiente sección.

## Sistemas de apoyo a la decisión con modelos: simulación y optimización

La inteligencia de negocios mira hacia atrás: dice qué pasó. Un **sistema de apoyo a la decisión** (*Decision Support System*, DSS) mira hacia adelante: ayuda a escoger entre opciones con un **modelo**, una representación simplificada del problema que se puede calcular. El campo nació en los años setenta, y un artículo de 1971 de Michael Gorry y Michael Scott Morton, «Un marco para los sistemas de información gerencial», ordenó los tipos de decisión en dos ejes: el **nivel** (operativa, gerencial o estratégica) y qué tan **estructurada** es (que se pueda escribir como una regla, semiestructurada o sin estructura).

*Diagrama: **Tipos de decisión.** Una matriz de tres filas (operativa, gerencial, estratégica) por tres columnas (estructurada, semiestructurada, no estructurada). Reponer inventario es operativa y estructurada, y se resuelve con regla y sistema; aprobar una orden de compra de hasta US$50.000 es gerencial y estructurada; elegir proveedor es gerencial y semiestructurada y pide apoyo a la decisión; el presupuesto de 2028 es estratégica y semiestructurada; entrar al País vecino desde 2029 es estratégica y no estructurada y pide análisis y juicio. Una frase dice que cuanto más estructurada la decisión, más se puede automatizar.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/09-sistemas-para-decidir.html#09-diagrama-4))

La matriz sirve para ajustar el sistema al tamaño de la decisión. Reponer inventario cuando baja de cierto nivel es una regla: se automatiza (en el ERP o en el WMS, *Warehouse Management System*, sistema de gestión de almacenes). Elegir un proveedor mezcla criterios medibles (precio, plazo) con otros que no (confianza, calidad percibida): un modelo ayuda, no decide. Entrar a un país nuevo no se resuelve con una fórmula: se apoya en escenarios, y el juicio de la dirección pesa más que el modelo.

Los modelos de un DSS son de dos familias:

- La **simulación** (*simulation*) responde «¿qué pasa si…?»: reproduce el funcionamiento de algo con supuestos y muestra el rango de resultados. Ejemplo: cómo cambia el inventario de avena si la demanda sube 20 % o si el proveedor demora una semana más.
- La **optimización** (*optimization*) responde «¿cuál es lo mejor?»: busca la mejor opción dentro de **restricciones** (un presupuesto, un plazo máximo, una capacidad). Ejemplo: de los tres proveedores, el que más puntaje tiene entre los que entregan en menos de ocho días. Los problemas lineales se resuelven con métodos conocidos (el Solver de una hoja de cálculo o bibliotecas como SciPy lo hacen), y «[Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html)» los explica; la [teoría de colas](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html) y los [inventarios](https://aaramirez.github.io/investigacion-de-operaciones/11-inventarios.html) tienen sus propios capítulos.

*Diagrama: **Un sistema de apoyo a la decisión.** Tres piezas en fila: datos (demanda, precios, plazos, existencias), modelo (simula u optimiza con restricciones) e interfaz (supuestos a la vista y recomendación). Abajo, la persona que decide mueve un supuesto en la interfaz, el modelo recalcula y la persona elige. Arriba dos notas: la simulación responde «¿qué pasa si…?» y la optimización responde «¿cuál es lo mejor?». La frase final dice que el sistema recomienda y el comprador, no el modelo, firma la orden.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/09-sistemas-para-decidir.html#09-diagrama-5))

Un DSS bien hecho muestra sus supuestos y deja moverlos. Un DSS mal hecho es una caja negra que entrega un número con cinco decimales. La diferencia práctica es que, cuando el supuesto está a la vista (la demanda, el peso del precio, el plazo máximo), la persona puede preguntarse si lo cree. Una recomendación que no cambia al mover los supuestos razonables es robusta; una que se invierte con un cambio pequeño debe ir con cuidado.

> **Laboratorio interactivo: Un modelo para decidir**
>
> Un pedido de avena, con tres proveedores. Mueve los pesos del precio, el plazo y la calidad, el plazo máximo aceptable, la demanda mensual, las existencias y el nivel de servicio. El modelo recomienda un proveedor, calcula cuántas toneladas pedir y dice quién la aprueba según el monto: el comprador hasta US$5.000, Sebastián Prieto hasta US$50.000, Valeria Saavedra hasta US$250.000 y, por encima, Ricardo Benavides. Prueba subir el peso de la calidad por encima del 40 % del total (frente a Granos del Valle, así gana Cereales Andinos), y después bajar el plazo máximo a 5 días: solo queda un proveedor que cumple.
>
> Los puntajes de precio, plazo y calidad (de 1 a 10) son los del comparador de proveedores de avena de Sebastián Prieto: Granos del Valle 8/8/6, Cereales Andinos 6/6/9 y AgroSur 9/4/7. Los precios por tonelada (610, 660 y 590 dólares) y los plazos de entrega (4, 8 y 14 días) son supuestos del curso. La cantidad es un modelo de reposición simple: lo que se vende durante la revisión (cuatro semanas) y el plazo, más un inventario de seguridad que supone una variación diaria del 30 % de la demanda, menos las existencias. Con pesos 5/3/2 el puntaje es 7,60 para Granos del Valle, 6,60 para Cereales Andinos y 7,10 para AgroSur. Quien aprueba la orden depende del monto: comprador hasta US$5.000, Sebastián Prieto hasta US$50.000, Valeria Saavedra hasta US$250.000 y, por encima, Ricardo Benavides.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/09-sistemas-para-decidir.html#09-lab-2

## Tableros que se usan

Un **tablero** (*dashboard*) es una pantalla que reúne unos pocos indicadores para decidir o vigilar algo. «Tableros de indicadores» le dedica un curso; aquí interesa verlos como una pieza más del mapa de sistemas, y una pregunta de TI: de cada tablero, ¿quién lo mira y qué decide? Tomás Quintero tiene cinco, y la respuesta está en su diseño:

- **«Alimentos Ejemplo hoy»** (estratégico): siete indicadores para Ricardo Benavides.
- **«Ventas · semana»** (táctico): para Marcela Bustos y Valeria Saavedra.
- **«Operaciones · hoy»** (operativo): lo usa Federico Lagos para el día.
- **«Explorar ventas»** (analítico): lo usan Tomás y Camila Rojas para buscar causas.
- **«Compras · material»**: el de Sebastián Prieto para el costo del material.

Un tablero **se usa** cuando cumple cinco condiciones, y casi todos los que mueren fallan en una: tiene un **decisor** nombrado y una decisión que cambia con él; muestra pocas cifras; su dato está **fresco** al ritmo de la decisión (el tablero de operaciones «hoy» no puede ser el del cierre de ayer, un hecho que ya se vio en el capítulo 7: pide datos más frescos que la carga de las 02:00); usa **definiciones únicas** (la capa semántica); y alguien es **dueño** de mantenerlo. Cuando el inventario de TI pregunta cuántos tableros se usan, la pregunta correcta no es cuántas visitas tuvo, sino qué decisión cambió.

La consecuencia técnica es útil para el plan: el tablero operativo no se puede alimentar solo de un almacén que se carga de noche. Necesita **eventos** (el capítulo 8) o una consulta a la fuente. Las cargas más frecuentes y los eventos llegan con la capa de integración (I02): sin ella, un tablero «en tiempo real» es otro archivo cada pocas horas. El capítulo [14](https://aaramirez.github.io/tableros-de-indicadores/14-herramientas-del-mercado.html) del curso de tableros trata las herramientas y los cuidados de diseño.

## La decisión de compras de Alimentos Ejemplo, con y sin sistema

**Sebastián Prieto**, gerente de compras, tiene 20 compradores que atienden unas **400 solicitudes al mes**. Cada solicitud sigue el proceso de seis pasos del [capítulo 6](https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html): solicitud, cotizaciones, evaluación de proveedores, orden de compra, recepción y pago. El paso de las cotizaciones y la evaluación es el que más tiempo se lleva, y es una **decisión semiestructurada** de la matriz: hay criterios medibles y juicio.

**Sin sistema**, el comprador pide cotizaciones por correo, las pasa a `cotizaciones_compras.xlsx` (una de las 24 hojas críticas del inventario), compara a mano unidad por unidad y emite la orden: **1,5 horas** por solicitud. **Con el asistente de cotizaciones**, el sistema reúne las cotizaciones recibidas, **normaliza las unidades** con el catálogo, compara con los criterios de precio, plazo y calidad y propone; el comprador revisa y decide: **0,7 horas**. Las órdenes de más de US$5.000 siguen esperando una aprobación, según el monto: Sebastián (hasta US$50.000), Valeria Saavedra (hasta US$250.000) o Ricardo Benavides; en la práctica Sebastián es casi siempre el cuello de botella. Esas cifras y el piloto completo son de «[Gestión por resultados con IA](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html)», que es su dueño; el martes 12 de octubre de 2027, Ricardo Benavides aprobó ampliar el asistente a los 20 compradores (decisión DEC-COM-003).

*Diagrama: **La decisión de compras con y sin sistema.** Dos carriles. Arriba, sin sistema (1,5 h por solicitud): pedir cotizaciones por correo, pasarlas a `cotizaciones_compras.xlsx`, comparar a mano y decidir. Abajo, con el asistente (0,7 h): reunir las cotizaciones, normalizar las unidades del catálogo, comparar precio, plazo y calidad y proponer con la razón. Luego el comprador revisa y decide, y si la orden pasa de US$5.000 espera la aprobación de Sebastián Prieto, de Valeria Saavedra o de Ricardo Benavides, según el monto. Una frase dice que el asistente prepara la decisión y la responsabilidad sigue siendo de una persona.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/09-sistemas-para-decidir.html#09-diagrama-6))

La lección técnica está en un tropiezo del piloto. La semana del 16 de agosto de 2027, el asistente cometió errores de comparación en un 6 % de las solicitudes porque comparaba precios en unidades distintas (toneladas contra sacos, por ejemplo). Se arregló con el catálogo de unidades que armó **Diana Cuevas**, y en septiembre el error bajó a 1,0 %. El modelo no estaba mal: **los datos maestros estaban desordenados**, y la IA lo amplificó. Es el capítulo 7 en acción, y vuelve en el [capítulo 16](https://aaramirez.github.io/sistemas-de-informacion/16-ia-en-los-sistemas.html). Un sistema para decidir hereda la calidad de los datos que recibe.

Hay otra consecuencia, de medición. Que el asistente ahorre 0,8 horas por solicitud es una cifra de **actividad**; si esas horas se vuelven más negociación o menos costo de material es una pregunta de **resultado**. La medición que importa (cuánto bajó el costo del material, cuánto se atribuye al asistente) está en «[Gestión por resultados con IA](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html)». Para el plan de sistemas la regla es la misma: **cada sistema para decidir se justifica por la decisión que mejora**, y no por los gráficos que muestra ni por las horas que parece ahorrar.

La idea clave: **Un sistema para decidir vale por las decisiones que mejora, no por los gráficos que muestra.**

### Pruébate

- **¿En qué se diferencia un reporte impreso de una solución de BI de autoservicio?**
  Respuesta: El reporte lo produce TI cuando se lo piden, tarda semanas y es fijo; el autoservicio le da a cada área datos ya modelados para explorarlos con permisos, sin pedir cada informe. El costo del autoservicio son las cifras que no coinciden si no hay definiciones únicas.
- **¿Qué es la capa semántica y qué problema resuelve?**
  Respuesta: Es donde las métricas del negocio (ventas netas, OTIF, cliente activo) se definen una sola vez, con su fórmula y su dueño, y todos los tableros las heredan. Resuelve que cada tablero dé una cifra distinta.
- **Las ventas del Sur bajaron 8,8 %. ¿Qué tipo de analítica dice que cuatro cadenas explican toda la caída?**
  Respuesta: La diagnóstica (¿por qué pasó?): separa los datos por cliente y encuentra la causa. La descriptiva solo dice que bajaron.
- **¿Por qué elegir un proveedor es una decisión «semiestructurada» y reponer inventario una «estructurada»?**
  Respuesta: Reponer inventario se puede escribir como una regla (si baja de cierto nivel, se pide tanto). Elegir proveedor mezcla criterios medibles (precio, plazo) con otros que no (calidad percibida, confianza), de modo que el modelo ayuda pero el juicio pesa.
- **En el laboratorio del modelo, ¿qué pasa cuando el peso de la calidad supera el 40 %?**
  Respuesta: Frente a Granos del Valle, gana Cereales Andinos (con 40 % empatan); con otros pesos, por ejemplo 5/0/4, gana AgroSur. La recomendación cambia con un supuesto, y por eso conviene mover los supuestos antes de confiar.
- **¿Por qué el tablero «Operaciones · hoy» no se puede alimentar solo con la carga de las 02:00 del almacén?**
  Respuesta: Porque ese dato tiene hasta un día de antigüedad y la decisión operativa se toma sobre lo que pasa ahora; necesita eventos o consultas a la fuente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **simulación de Monte Carlo** y cómo se usa para medir el riesgo de un plan?
   Pista: busca «Monte Carlo simulation explained».
2. ¿Qué es el **Solver** de una hoja de cálculo y qué datos pide para resolver un problema de optimización?
   Pista: busca «Excel Solver tutorial linear programming».
3. ¿Qué significa que un modelo de predicción tenga **sobreajuste** (*overfitting*) y cómo se detecta?
   Pista: busca «overfitting train test split».
4. ¿Cómo se calcula un **inventario de seguridad** y qué tiene que ver con el nivel de servicio elegido?
   Pista: busca «safety stock formula service level».

### Para saber más

- [Business intelligence (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Business_intelligence) · lectura
- [Decision support system (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Decision_support_system) · lectura
- [Prescriptive analytics (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Prescriptive_analytics) · lectura
- [SciPy: optimización lineal con linprog (inglés)](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linprog.html) · documentación oficial
- [Apache Superset, plataforma abierta de BI (inglés)](https://superset.apache.org) · producto
