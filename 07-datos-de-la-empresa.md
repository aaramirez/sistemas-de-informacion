---
titulo: "Los datos de la empresa: maestros, transaccionales y analíticos"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 07 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los datos de la empresa: maestros, transaccionales y analíticos

*El martes 9 de noviembre de 2027, Ricardo Sandoval le pregunta a Gabriela Ferreyra cuántos clientes tiene Alimentos Ejemplo y recibe tres cifras: la del CRM, la del ERP y la del tablero. Este capítulo explica por qué los datos de una empresa no son todos iguales, por qué la base que registra un pedido no es la que responde un informe, qué hace un almacén de datos y cómo se logra que un cliente sea un solo cliente aunque lo guarden cinco sistemas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html.

Es el martes 9 de noviembre de 2027, cuatro días después de terminar el inventario de aplicaciones. **Ricardo Sandoval**, jefe de TI (*Information Technology*, tecnología de la información) de **Alimentos Ejemplo** (un fabricante ficticio de alimentos envasados con 1.000 empleados, 20 áreas y ventas de unos US$100 M al año), tiene una pregunta sencilla para **Gabriela Ferreyra**, jefa de datos y gobierno del dato: «¿cuántos clientes tenemos?». Gabriela contesta con una pausa: el CRM (*Customer Relationship Management*, gestión de la relación con clientes) dice 231.500, el tablero de clientes activos dice 200.000 y el ERP (*Enterprise Resource Planning*, planificación de recursos empresariales) cuenta una tercera cifra, porque allí un cliente es una cuenta que se factura. Las tres están bien calculadas. Ninguna es mentira. El problema no es el cálculo: es que la palabra «cliente» significa cosas distintas en cada sistema y que nadie decidió cuál manda.

Este capítulo es la parte del plan de sistemas que mira lo que los sistemas guardan: los **datos**. Para un jefe de TI, los datos son la razón de los sistemas y el último eslabón del dibujo del [capítulo 5](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html): las 58 aplicaciones del inventario guardan información, y buena parte de ella se repite. El ejemplo es **sintético**, como todo el curso. Los datos gobernados a fondo (calidad, catálogo, linaje, retención) son el tema de «[Ciclo de vida y gobierno del dato](https://aaramirez.github.io/ciclo-de-vida-del-dato/)»; aquí se ve cómo se organizan y cómo se conectan con los sistemas.

## Datos maestros, transaccionales, de referencia y analíticos

Piensa en un restaurante. La **carta** (los platos, sus precios) cambia poco y la usa todo el mundo. La lista de **mesas** y los nombres de los clientes frecuentes casi no cambian. Cada **comanda** que escribe el mesero ocurre una vez y se acumula sin parar. Y el **informe del dueño** al cierre de mes («¿qué plato se vendió más?») sale de sumar todas las comandas. Son cuatro clases de datos con ritmos distintos, y una empresa también las tiene.

> **Imagínalo así.** El restaurante: la carta y las mesas son datos que describen el negocio (cambian despacio y los usa todo el mundo); la comanda es lo que ocurre (se escribe una vez y se acumula); el informe del dueño es lo que se calcula con las comandas para decidir. Confundirlos produce los errores de siempre: cambiar el precio de la carta y que las comandas viejas cambien de valor, o pedirle al mesero que haga el informe mientras toma pedidos.

Las cuatro familias, con ejemplos de Alimentos Ejemplo:

- Los **datos de referencia** (*reference data*) son listas cortas y estables con las que se clasifican otros datos: las regiones Norte, Centro y Sur, las unidades de medida (caja, paquete), los estados de un pedido (recibido, preparado, despachado, entregado). Cambian casi nunca.
- Los **datos maestros** (*master data*) son las «cosas» del negocio sobre las que se hacen las operaciones: clientes, productos, proveedores, empleados, ubicaciones. Cambian despacio, pero muchos sistemas los usan: casi todos los 13 sistemas núcleo del inventario hablan de clientes o de productos.
- Los **datos transaccionales** (*transactional data*) registran lo que ocurre: un pedido, una factura, un despacho, una prueba de entrega, una lectura de temperatura en la línea de envasado. Son muchísimos y cada uno se escribe una vez: en noviembre de 2026 hubo 83.300 pedidos.
- Los **datos analíticos** (*analytical data*) no se capturan: se **calculan** a partir de los otros tres para responder preguntas: ventas por mes y región, el OTIF (*On Time In Full*, pedidos completos y a tiempo), el margen por producto.

*Diagrama: **Cuatro familias de datos, cuatro ritmos.** Cuatro columnas de izquierda a derecha: datos de referencia (regiones, unidades; casi no cambian), maestros (cliente, producto, proveedor; cambian despacio y casi todos los 13 sistemas núcleo los usan), transaccionales (pedidos, facturas, despachos; 83.300 pedidos en noviembre de 2026) y analíticos (ventas por mes y región, OTIF; se recalculan a las 02:00). Dos flechas abajo dicen que los de referencia y los maestros se usan en cada transacción y que los analíticos se derivan de los tres anteriores.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html#07-diagrama-1))

El pedido **PED-2027-148392** del [capítulo 1](https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html) los contiene a todos. **Supermercados La Plaza** (cliente) pidió 80 cajas de **P01 Galletas de avena** y 40 de **P05 Salsa de tomate** (productos): esos son datos maestros. La entrega es para la región **Sur** y el pedido pasa por el estado «preparado»: son datos de referencia. Las 120 cajas, los US$6.000 y la fecha del miércoles 20 de octubre de 2027 son el dato transaccional. Y «cuánto compró La Plaza en octubre» es analítico: no estaba en ninguna parte, se calculó.

La relación entre las familias explica por qué los maestros importan tanto. Un error en un pedido afecta a ese pedido; un error en el cliente afecta a **todos** los pedidos que lo nombran. Si «Supermercados La Plaza» está guardado cuatro veces, su historial queda partido en cuatro pedazos y nadie ve que es una de las cuatro cadenas más grandes del sur. Por eso este capítulo gasta tanto tiempo en los maestros.

## Bases de datos transaccionales (OLTP) y analíticas (OLAP)

Una **base de datos** (*database*) es un almacén organizado de datos con un programa que la administra: el **sistema gestor de bases de datos** (*Database Management System*, DBMS). Casi todos los sistemas de la empresa usan **bases relacionales** (*relational databases*): tablas con filas y columnas que se relacionan por identificadores, una idea que propuso Edgar F. Codd, de IBM, en 1970. Una tabla de pedidos, una de clientes y una de productos, unidas por el número de pedido, el del cliente y el del producto: así se guardan los datos del ERP. Ejemplos del mercado, a diciembre de 2026: Oracle Database, Microsoft SQL Server, PostgreSQL, MySQL y SQLite. Todas se consultan con **SQL** (*Structured Query Language*, lenguaje de consulta estructurado), el lenguaje en que se escriben las preguntas a una base relacional.

Pero una base se puede organizar para dos trabajos muy distintos.

El primero es **registrar lo que ocurre**: el **procesamiento de transacciones en línea** (*Online Transaction Processing*, **OLTP**). Un vendedor crea un pedido, el almacén registra un despacho, el ERP emite una factura. Cada operación toca pocas filas (el pedido PED-2027-148392 escribe unas doce: el encabezado, las líneas, el cambio de crédito y el movimiento de inventario), debe terminar en milisegundos y no puede quedar a medias. Para eso las bases transaccionales cumplen las propiedades **ACID** (*Atomicity, Consistency, Isolation, Durability*): *atomicidad* (la transacción se guarda completa o no se guarda), *consistencia* (las reglas se respetan), *aislamiento* (dos usuarios a la vez no se pisan) y *durabilidad* (lo guardado sobrevive a un corte de luz). Si el ERP baja el inventario pero se cae antes de registrar la factura, la atomicidad hace que ninguna de las dos cosas quede escrita.

El segundo trabajo es **responder preguntas sobre mucho**: el **procesamiento analítico en línea** (*Online Analytical Processing*, **OLAP**). «¿Cuánto vendimos por región y canal este mes?» no toca doce filas: lee cientos de miles y las suma. Si esa pregunta se hace sobre la misma base que registra pedidos, el ERP recorre tablas enteras y hace esperar a quien está facturando. Por eso las preguntas analíticas se hacen en otra base, con otra forma, que se llena con **copias** de la primera.

> **Imagínalo así.** La caja del supermercado y el contador del dueño. La caja registra cada compra al instante y no puede detenerse a sacar promedios. El dueño, al cierre, junta todos los tiquetes del mes en una hoja aparte y recién ahí calcula. Si el dueño pidiera sus promedios en plena hora pico parando la caja, la fila de clientes se haría interminable. OLTP es la caja; OLAP es la hoja del cierre.

La figura siguiente muestra cómo lo hace Alimentos Ejemplo. El ERP, el WMS (*Warehouse Management System*, sistema de gestión de almacenes) y el TMS (*Transportation Management System*, sistema de gestión del transporte) son transaccionales. Cada noche, a las 02:00, una **carga** copia lo nuevo al **almacén de datos** (el de Gabriela, en la nube, desde 2024), y desde allí leen el BI (*Business Intelligence*, inteligencia de negocios) y los cinco tableros de **Tomás Quintero**. Esa carga tiene una consecuencia que conviene tener presente: el tablero de la mañana muestra el cierre de ayer, no lo que acaba de pasar.

*Diagrama: **Del sistema que registra al sistema que responde.** A la izquierda, tres bases transaccionales (ERP, WMS y TMS): cada hecho escribe unas pocas filas en milisegundos. En el centro, la carga nocturna de las 02:00. A la derecha, el almacén de datos en la nube con sus tablas `dw.fact_ventas`, `dw.v_otif` y `dw.v_clientes_activos`, y debajo el BI con los tableros: leen millones de filas en segundos. Una nota recuerda que el tablero de la mañana muestra el cierre de ayer.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html#07-diagrama-2))

Dos detalles técnicos explican por qué una base no sirve bien para las dos cosas. El primero es el **índice** (*index*): una estructura auxiliar, como el índice de un libro, que permite encontrar una fila por su clave sin recorrer toda la tabla. Las bases transaccionales viven de índices. El segundo es cómo se guardan los datos en disco: las bases transaccionales guardan **por filas** (todos los datos de un pedido juntos, ideal para leer o escribir un pedido entero) y muchas bases analíticas guardan **por columnas** (todos los valores de «venta» juntos, ideal para sumarlos sin leer lo demás).

> **Laboratorio interactivo: Transaccional o analítico**
>
> Elige una pregunta, decide si se la haces al sistema transaccional (el ERP o, para el stock por bodega, el WMS) o al almacén de datos, y mueve la hora de la consulta y el número de consultas pesadas a la vez. Mira cuánto tarda en cada lugar y qué antigüedad tiene el dato. Prueba «¿En qué estado está el pedido?» en el almacén: tarda más y el dato está viejo. Prueba «Venta por producto de los últimos tres años» en el sistema transaccional con cuatro consultas a la vez: tarda minutos y es ese sistema el que se pone lento.
>
> Modelo simple con supuestos del curso, no medidas de un sistema real: el ERP lee unas 60.000 filas por segundo cuando recorre una tabla sin índice y responde una consulta por clave en unos 5 ms; el almacén lee unos 4 millones de filas por segundo, tarda 0,4 s en arrancar y no está hecho para buscar una sola fila (1,2 s). Con 4 líneas por pedido (un promedio ilustrativo, no una medida) y 83.300 pedidos al mes, un mes tiene unas 333.000 líneas. Las preguntas de estado de pedido y de facturación se hacen al ERP; la de stock por bodega, al WMS. El almacén se carga a las 02:00; el ERP siempre está al día. La escala de las barras es logarítmica: cada marca es diez veces más.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html#07-lab-2

*Diagrama: **Las tablas de la base de la práctica.** Seis tablas de `ventas-ejemplo.sqlite` en tres colores: en verde los maestros y de referencia (`clientes`, 995 filas; `productos`, 8; `presupuesto`, 33), en naranja los transaccionales (`pedidos`, 19.636 filas, una por pedido; `ventas`, 46.919, una por línea) y en azul la analítica ya resumida (`ventas_mensuales`, 24 filas). Las flechas unen las tablas por `cliente_id`, `pedido_id` y `producto_id`. Abajo, con borde punteado, la tabla `analitica_mes_region` (72 filas) que arma el programa agrupando `ventas` por mes y región. Para leerla, antes de la práctica que sigue, sigue las flechas desde `ventas` hacia sus maestros y fíjate en que la tabla punteada no existe hasta que corres el programa.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html#07-diagrama-6))

### Práctica (en la terminal): Consultar una base transaccional y armar una tabla analítica con Python y SQLite

*Esta sección tiene código; si no programas, lee este primer párrafo y salta al laboratorio.* Vas a descargar una base de datos de verdad, con datos sintéticos: la muestra de 1.000 clientes de «Analítica de datos para el negocio» (46.919 líneas de venta, 19.636 pedidos, 995 fichas de cliente y 8 productos), y a hacerle las dos clases de pregunta de este capítulo: las de tipo transacción y la analítica por mes y región. Necesitas Python 3 (SQLite viene incluido, no se instala nada), una carpeta vacía donde trabajar y un editor de texto. La base se descarga a tu computador y nada sale de él. El programa crea una tabla y un índice en tu copia local; el archivo original en la web no cambia.

**Paso 1.** En la carpeta de trabajo, descarga la base (unos 5 MB):

```
# Windows (PowerShell)
Invoke-WebRequest -Uri https://aaramirez.github.io/analitica-de-negocio/datos/ventas-ejemplo.sqlite -OutFile ventas-ejemplo.sqlite

# macOS y Linux
curl -L -O https://aaramirez.github.io/analitica-de-negocio/datos/ventas-ejemplo.sqlite
```

**Paso 2.** Guarda este programa con el nombre `consultas.py`, en la misma carpeta. Tiene seis partes: un pedido con sus líneas, la ficha de un cliente, una tabla analítica por mes y región, los tiempos de cada tipo de pregunta, los problemas de los maestros y la cadena de ejemplo.

```
import sqlite3
import time

con = sqlite3.connect("ventas-ejemplo.sqlite")

# 1. Consulta de tipo transaccional: un pedido, con sus líneas
print("PEDIDO P000002")
filas = con.execute(
    "SELECT v.producto_id, p.producto, v.cajas, v.precio_caja, v.venta "
    "FROM ventas v JOIN productos p ON p.producto_id = v.producto_id "
    "WHERE v.pedido_id = 'P000002'"
).fetchall()
for fila in filas:
    print(fila)
print("Total:", round(sum(f[4] for f in filas), 2))

# 2. Otra consulta transaccional: la ficha de un cliente y sus últimos pedidos
print("CLIENTE C0005")
print(con.execute("SELECT * FROM clientes WHERE cliente_id = 'C0005'").fetchall())
print(con.execute(
    "SELECT pedido_id, fecha, cajas, total FROM pedidos "
    "WHERE cliente_id = 'C0005' ORDER BY fecha DESC LIMIT 3"
).fetchall())

# 3. Tabla analítica: venta por mes y región
con.execute("DROP TABLE IF EXISTS analitica_mes_region")
con.execute(
    "CREATE TABLE analitica_mes_region AS "
    "SELECT substr(fecha, 1, 7) AS mes, region, "
    "COUNT(DISTINCT pedido_id) AS pedidos, SUM(cajas) AS cajas, "
    "ROUND(SUM(venta), 2) AS venta "
    "FROM ventas GROUP BY 1, 2"
)
print("TABLA ANALITICA (últimos 6 renglones)")
for fila in con.execute(
    "SELECT * FROM analitica_mes_region ORDER BY mes DESC, region LIMIT 6"
):
    print(fila)
print("Renglones:", con.execute("SELECT COUNT(*) FROM analitica_mes_region").fetchone()[0],
      "contra", con.execute("SELECT COUNT(*) FROM ventas").fetchone()[0], "líneas de venta")

# 4. Transaccional contra analítico: cuánto tarda cada pregunta
def medir(sql, veces):
    inicio = time.perf_counter()
    for _ in range(veces):
        con.execute(sql).fetchall()
    return (time.perf_counter() - inicio) / veces * 1000

con.execute("DROP INDEX IF EXISTS ix_ventas_pedido")
busca = "SELECT * FROM ventas WHERE pedido_id = 'P019000'"
suma = "SELECT region, SUM(venta) FROM ventas GROUP BY region"
suma_pre = "SELECT region, SUM(venta) FROM analitica_mes_region GROUP BY region"
print("TIEMPOS (milisegundos por consulta)")
print("Un pedido, sin índice:", round(medir(busca, 50), 3))
con.execute("CREATE INDEX IF NOT EXISTS ix_ventas_pedido ON ventas(pedido_id)")
print("Un pedido, con índice:", round(medir(busca, 50), 3))
print("Venta por región, 46.919 líneas:", round(medir(suma, 20), 3))
print("Venta por región, tabla analítica:", round(medir(suma_pre, 20), 3))

# 5. Datos maestros: fichas repetidas y pedidos sin ficha
print("FICHAS REPETIDAS")
print(con.execute(
    "SELECT cliente_id, COUNT(*) FROM clientes GROUP BY cliente_id HAVING COUNT(*) > 1"
).fetchall())
print("PEDIDOS SIN FICHA DE CLIENTE")
print(con.execute(
    "SELECT COUNT(*) FROM pedidos WHERE cliente_id NOT IN (SELECT cliente_id FROM clientes)"
).fetchone()[0])

# 6. La cadena de ejemplo: una ficha en clientes y sus ventas
print("SUPERMERCADOS LA PLAZA")
print(con.execute("SELECT * FROM clientes WHERE cliente_id = 'C0036'").fetchall())
print(con.execute(
    "SELECT COUNT(DISTINCT pedido_id), ROUND(SUM(venta), 2) FROM ventas WHERE cliente_id = 'C0036'"
).fetchone())
con.close()
```

**Paso 3.** Ejecútalo desde la misma carpeta:

```
# Windows (PowerShell)
python consultas.py

# macOS y Linux
python3 consultas.py
```

La salida empieza así (los números de las líneas de tiempo cambian de una máquina a otra; el resto debe ser igual):

```
PEDIDO P000002
('P01', 'Galletas de avena', 11, 37.8, 415.8)
('P02', 'Galletas de chocolate', 7, 43.2, 302.4)
('P07', 'Bebida en polvo de naranja', 12, 52.2, 626.4)
('P08', 'Arvejas en conserva', 8, 40.5, 324.0)
Total: 1668.6
```

**Qué observar:** (1) El pedido P000002 tiene cuatro líneas y suma 1668,6: una consulta transaccional toca pocas filas. (2) La tabla analítica `analitica_mes_region` tiene **72 renglones** contra 46.919 líneas de venta: 24 meses por 3 regiones, con el último mes (2026-11) en Centro 366.166,31, Norte 350.782,67 y Sur 227.888,85. (3) En los tiempos, buscar un pedido **sin índice** cuesta unos milisegundos (recorre las 46.919 filas) y **con índice** décimas de milisegundo: casi cien veces menos. Sumar por región sobre las líneas toma decenas de milisegundos, y sobre la tabla ya resumida, décimas: es lo que hace el almacén de datos con la carga nocturna, preparar el resumen para que la pregunta no recorra todo. (4) Hay **3 fichas de cliente repetidas** (C0405, C0713 y C0897) y **14 pedidos de clientes sin ficha**: son los problemas de datos maestros de la sección «El mismo cliente en cinco sistemas». (5) La cadena **Supermercados La Plaza** es la ficha C0036 (región Sur, canal cadenas) con 142 pedidos y US$204.947,39 de venta en los 24 meses de la muestra.

## El almacén de datos, el lago de datos y el lakehouse

El **almacén de datos** (*data warehouse*) es una base analítica que reúne copias de varios sistemas, limpias y ordenadas, con la historia, para responder preguntas de toda la empresa. La idea la formalizaron entre 1992 y 1996 Bill Inmon (un almacén organizado por temas, integrado, con historia y que no se modifica) y Ralph Kimball, que propuso organizarlo en un **modelo estrella** (*star schema*): al centro una tabla de **hechos** (*facts*), una fila por cada cosa medible, y alrededor tablas de **dimensiones** (*dimensions*), las maneras de cortar los hechos. En Alimentos Ejemplo, `dw.fact_ventas` es la tabla de hechos (una fila por línea vendida) y sus dimensiones son fecha, producto, cliente, región y canal. Con ella, «ventas por región y mes» es una suma agrupada y no un recorrido por el ERP.

El proceso que llena el almacén se llama **ETL** (*Extract, Transform, Load*: extraer, transformar y cargar): se sacan los datos de los sistemas, se limpian y se ordenan, y se cargan. En los almacenes en la nube se prefiere a menudo **ELT** (*Extract, Load, Transform*: se carga primero y se transforma dentro del almacén, que tiene fuerza de sobra). La carga de las 02:00 es un ETL de Gabriela; a qué hora corre, qué falla y quién se entera son decisiones de gobierno, no solo de tecnología.

Cuando los datos no caben en tablas (correos, imágenes de los lotes, registros de la tienda en línea, lecturas de sensores sin ordenar), aparece el **lago de datos** (*data lake*), un nombre que se atribuye a James Dixon en 2010: un depósito de **archivos tal como llegan**, de cualquier tipo, a bajo costo, cuyo orden se decide al leer. Sirve a la ciencia de datos y a la IA (inteligencia artificial). Su riesgo es el **pantano de datos** (*data swamp*): un lago donde nadie sabe qué hay, de dónde viene ni si sirve. El **lakehouse** es la propuesta de unir los dos: archivos abiertos en el lago con tablas, transacciones y reglas de almacén encima, de modo que los dos públicos (informes y ciencia de datos) usen una sola copia; la describieron Armbrust y colegas en 2021.

*Diagrama: **Tres lugares para los datos analíticos.** Tres columnas, almacén de datos, lago de datos y lakehouse, con cuatro filas: qué guarda, cómo se ordena, para quién y cuál es su riesgo. El almacén guarda tablas limpias con el esquema definido antes de cargar, sirve a informes y tableros y es rígido ante datos nuevos. El lago guarda archivos tal como llegan, ordenados al leer, para ciencia de datos e IA, con el riesgo del pantano. El lakehouse pone tablas y reglas de almacén sobre archivos abiertos y sirve a los dos públicos, a costa de más piezas que operar. Una nota dice que Alimentos Ejemplo tiene hoy un almacén en la nube (2024).* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html#07-diagrama-3))

> **En la práctica.** Los almacenes y lagos del mercado, a diciembre de 2026: Snowflake, Google BigQuery, Amazon Redshift, Microsoft Fabric y Databricks (este último, el que popularizó el lakehouse) son ejemplos de plataformas en la nube; PostgreSQL y DuckDB sirven para empezar a pequeña escala. Los productos se parecen más de lo que anuncian: lo que cambia el resultado es el modelo de datos, la calidad de la carga y quién gobierna. Alimentos Ejemplo no necesita un lago hoy; necesita que el almacén que tiene responda lo mismo que el ERP. El diseño de almacenes, lagos y lakehouses está en «[Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/05-data-warehouse.html)» (con su [capítulo sobre lagos y lakehouse](https://aaramirez.github.io/ingenieria-de-datos/06-data-lake-y-lakehouse.html)).

## El mismo cliente en cinco sistemas: la gestión de datos maestros

Volvamos a la pregunta de Ricardo Sandoval. En el CRM hay 231.500 «clientes activos»; el tablero de Tomás dice 200.000. La diferencia se explica en «Ciclo de vida y gobierno del dato»: unos 18.900 registros son duplicados del CRM y otros 12.600 son clientes que no compran hace más de un año y siguen marcados como activos. Los duplicados vienen de que cada sistema guarda su propia versión del cliente. Ese es el problema de **gestión de datos maestros** (*Master Data Management*, **MDM**): el conjunto de personas, procesos y herramientas que mantienen **una versión única, confiable y compartida** de los datos maestros.

Mira cómo aparece **Supermercados La Plaza** en cinco lugares de Alimentos Ejemplo:

| Dónde | Cómo se llama | Número fiscal |
|---|---|---|
| ERP | Supermercados La Plaza S.A. | sí |
| CRM | Super La Plaza | vacío |
| EDI (*Electronic Data Interchange*, intercambio electrónico de datos) con las cadenas | LAPLAZA SUR | sí |
| TMS | La Plaza - Bodega Sur | vacío |
| `clientes_vip_final_v3.xlsx` | Super. La Plaza | vacío |

Para una persona es obvio que son la misma cadena. Para un sistema son cinco clientes. Cada nombre tiene su razón: el ERP necesita la razón social para facturar, el vendedor del CRM escribe como habla, el EDI usa el código que acordó con la cadena, el TMS nombra la bodega donde se entrega y la hoja la armó alguien a mano.

*Diagrama: **Cinco nombres, un cliente.** A la izquierda, los cinco registros de Supermercados La Plaza: ERP «Supermercados La Plaza S.A.» (con número fiscal), CRM «Super La Plaza» (sin él), EDI «LAPLAZA SUR» (con él), TMS «La Plaza - Bodega Sur» (sin él) y la hoja «Super. La Plaza» (sin él). Todos llegan a una tabla de equivalencias con una regla (número fiscal, nombre normalizado o dirección de entrega) y de ahí sale un cliente maestro con identificador CL-00412 (de ejemplo), cuyos datos vienen del sistema dueño de cada uno: el nombre legal y el crédito, del ERP; los contactos, del CRM; el código EDI, del EDI; la dirección de entrega, del TMS.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html#07-diagrama-4))

Unir los registros se llama **resolución de entidades** (*entity resolution*): decidir cuáles hablan de la misma cosa del mundo real. La regla puede ser tan simple como «mismo número fiscal» o tan fina como un puntaje de parecido entre nombres, y el [capítulo 11 de «Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html) la explica a fondo, con el registro de oro y los cuatro estilos de arquitectura de MDM (de registro, consolidado, coexistencia y centralizado). Aquí interesa la decisión que sigue: **no basta con unir; hay que decidir quién es dueño de cada dato**.

> **Laboratorio interactivo: Un cliente, cinco registros**
>
> Seis registros ficticios, cinco de la cadena Supermercados La Plaza y uno de la «Tienda La Plaza», una tienda de barrio sin relación. Elige una regla para decidir cuándo dos registros son el mismo cliente y mira cuántos clientes resultan, cuáles quedan separados y cuáles se unen por error. Prueba la regla 1 (nombre idéntico), la 3 (número fiscal) y la 6 (el nombre contiene «la plaza»), y después la 5. Cambia el sistema dueño del nombre legal y mira qué pasa con la factura.
>
> Los seis registros son ficticios: cinco son de Supermercados La Plaza (una de las cuatro cadenas del sur) y uno es la «Tienda La Plaza», una tienda de barrio sin relación con la cadena. La normalización pasa a minúsculas, quita signos y la forma jurídica («S.A.») y cambia «supermercados» por «super». Un grupo del mismo color es un cliente único.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html#07-lab-1

La regla de oro del dato maestro es la del [capítulo 1 de este curso](https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html) aplicada a cada atributo: **un solo sistema dueño por dato**. Se crea o se corrige allí, y los demás lo consultan (por **API**, *Application Programming Interface*, interfaz de programación de aplicaciones; el tema del [capítulo 8](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html)) o lo copian con una regla clara. Para el cliente, el plan propone la tabla siguiente, que tiene un dueño de negocio por fila.

*Diagrama: **Quién es dueño de cada dato del cliente.** Una tabla de cinco filas con cuatro columnas: atributo, sistema dueño, dueño de negocio y cómo se enteran los demás. El nombre legal y el número fiscal son del ERP (Valeria Saavedra) y los demás los copian al crear el cliente; el crédito, del ERP (Valeria), por consulta; los contactos y las oportunidades, del CRM (Marcela Bustos), por consulta; el código y el formato del pedido EDI, del EDI (Marcela), por copia con regla; la dirección de entrega y la ruta, del TMS (Federico Lagos), por archivo. Una frase final dice que se corrige en el sistema dueño y de ahí baja a los demás.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html#07-diagrama-5))

Alimentos Ejemplo tiene a **Diana Cuevas** como analista de datos maestros, y a **Marcela Bustos** como dueña del dominio cliente. Lo que falta, y el plan lo contempla, es la **iniciativa I03** (datos maestros de cliente y producto): una herramienta de MDM o, para empezar, la tabla de equivalencias y el proceso de revisión. Hay productos comerciales (Informatica MDM, Reltio, Profisee, Stibo Systems, SAP Master Data Governance) y bibliotecas abiertas (Splink, Dedupe) que sirven para aprender. Un MDM no es un archivo: es un sistema con reglas, una cola de revisión para casos dudosos y la historia de cada fusión, para poder deshacerla.

## Calidad y gobierno del dato

Un dato maestro único no sirve si está mal escrito. La **calidad del dato** (*data quality*) se mide por **dimensiones** (completitud, unicidad, validez, exactitud, consistencia y oportunidad), cada una con una regla comprobable: «todo cliente tiene número fiscal» (completitud), «ningún cliente aparece dos veces» (unicidad), «la región es Norte, Centro o Sur» (validez, y de paso un dato de referencia). En la práctica anterior, las 3 fichas repetidas y los 14 pedidos sin ficha son dos fallas de calidad que cualquiera detecta con una consulta.

El **gobierno del dato** (*data governance*) decide quién responde por cada dominio y cómo se resuelven los desacuerdos. En Alimentos Ejemplo, **Valeria Saavedra** preside el comité de gobierno del dato, **Gabriela Ferreyra** lo coordina y cada dominio tiene un dueño de negocio y un responsable de su calidad. **Ricardo Sandoval**, desde TI, es el **custodio**: guarda y protege los datos, pero no decide su significado. Esa separación (el negocio decide qué significa «cliente activo»; TI lo guarda y lo mueve) evita que una discusión de negocio se vuelva una discusión de servidores.

Las políticas, la medición de la calidad, el catálogo y el linaje son tema de otro curso: [roles y políticas](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html), [calidad del dato](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html) y [metadatos, catálogo y linaje](https://aaramirez.github.io/ciclo-de-vida-del-dato/12-metadatos-catalogo-linaje.html). Para el plan de sistemas, lo que importa es una consecuencia práctica: cada integración del [capítulo 8](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html) mueve datos con dueño, y cada iniciativa de la cartera (el catálogo de datos de I11, los datos maestros de I03) depende de que alguien responda por ellos.

## El cliente de Alimentos Ejemplo en el ERP, el CRM y la tienda en línea

Faltaba una razón más de las tres cifras de Gabriela. En cada sistema, «cliente» es un objeto distinto:

- En el **ERP**, un cliente es una **cuenta de facturación**: razón social, número fiscal, condiciones de pago, límite de crédito. Una cadena como La Plaza es un solo cliente aunque tenga muchos puntos de entrega.
- En el **CRM**, es una **cuenta con contactos y oportunidades**: la empresa, las personas con quienes habla el vendedor y los negocios en marcha. Una misma empresa puede tener varias cuentas, una por vendedor o por región, y de ahí salen los duplicados.
- En la **tienda en línea**, es un **usuario registrado** que compró: una tienda de barrio, o la persona de una tienda, con su correo y su dirección de envío.

Los tres son ciertos para su propósito y ninguno es «el cliente» de los demás. Por eso la solución no es forzar la misma estructura, sino un **identificador maestro** que enlace los tres y un **glosario** aprobado que diga qué cuenta como cliente activo. La definición vigente (comprar al menos una vez en los últimos doce meses) la fija el comité de gobierno del dato, y con ella 231.500 se vuelven 200.000 y las áreas dicen la misma cifra. Un caso parecido es el de una tienda de barrio como «Tienda Don José» (el ejemplo de «Ciclo de vida y gobierno del dato»), que compra en línea, tiene una cuenta en el CRM y se factura en el ERP con otro nombre.

El plan de sistemas hereda tres decisiones de este capítulo: los datos maestros de cliente y producto (I03) dependen de la capa de integración (I02); la carga del almacén debería ser incremental y vigilada, porque hoy es un solo trabajo nocturno; y cualquier tablero que cuente clientes debe usar la definición del glosario. En el capítulo siguiente se ve cómo se mueven estos datos entre los 13 sistemas.

La idea clave: **Cada dato tiene un sistema dueño; el resto lo consulta o lo copia con reglas claras.**

### Pruébate

- **¿Por qué un error en un dato maestro es más grave que el mismo error en un dato transaccional?**
  Respuesta: Porque el maestro se usa en todas las transacciones que lo nombran: un cliente duplicado parte su historial en pedazos y afecta a todos sus pedidos, mientras que un error en un pedido afecta solo a ese pedido.
- **¿Qué diferencia hay entre una base OLTP y una OLAP, y por qué no conviene hacer los informes pesados en el ERP?**
  Respuesta: La OLTP registra transacciones cortas (pocas filas, milisegundos, ACID); la OLAP responde preguntas que leen y suman muchas filas. Un informe pesado en el ERP recorre tablas enteras y hace esperar a quien factura o prepara pedidos.
- **El tablero de la mañana de Tomás muestra el cierre de ayer. ¿Por qué, y para qué preguntas no sirve?**
  Respuesta: Porque el almacén se carga a las 02:00 y desde entonces no sabe qué pasó. No sirve para lo que se necesita ahora, como el stock de una bodega o lo facturado hoy: eso se pregunta al sistema que lo registra.
- **En el laboratorio, la regla «el nombre contiene "la plaza"» une la cadena con una tienda de barrio. ¿Qué error es y por qué importa?**
  Respuesta: Es una unión por error (falso positivo): mezcla los historiales, los créditos y las ventas de dos clientes distintos. Importa porque un cliente maestro equivocado es más difícil de detectar que uno duplicado.
- **¿Qué significa que el ERP sea «el sistema dueño» del nombre legal del cliente?**
  Respuesta: Que el nombre legal se crea y se corrige allí, y los demás sistemas lo consultan o lo copian. Si dos sistemas lo editan por separado, vuelven a divergir.
- **¿Cuál es la diferencia entre un almacén de datos y un lago de datos?**
  Respuesta: El almacén guarda tablas limpias con el esquema definido antes de cargar; el lago guarda archivos tal como llegan y decide el orden al leer. El lago es más flexible y corre el riesgo de volverse un pantano si nadie lo gobierna.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona un **índice B-tree** y por qué buscar con él cuesta mucho menos que recorrer la tabla?
   Pista: busca «B-tree index explained».
2. ¿Qué es el formato **Parquet** y por qué los almacenes y lagos lo usan en lugar de archivos CSV (valores separados por comas)?
   Pista: busca «Parquet columnar format vs CSV».
3. ¿Qué es una **dimensión de cambio lento** de tipo 2 y qué problema resuelve cuando un cliente cambia de región?
   Pista: busca «slowly changing dimension type 2».
4. ¿Qué es la **captura de cambios de datos** (*change data capture*, CDC) y en qué se diferencia de copiar la tabla completa cada noche?
   Pista: busca «change data capture explained».

### Para saber más

- [A Relational Model of Data for Large Shared Data Banks (E. F. Codd, 1970)](https://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf) · artículo original
- [Técnicas de modelado dimensional (Kimball Group, inglés)](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) · referencia
- [Lakehouse: A New Generation of Open Platforms (Armbrust et al., CIDR 2021, inglés)](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf) · artículo
- [Documentación del módulo sqlite3 de Python](https://docs.python.org/3/library/sqlite3.html) · documentación oficial
- [DAMA-DMBOK, el cuerpo de conocimiento de la gestión de datos (inglés)](https://dama.org/learning-resources/dama-data-management-body-of-knowledge-dmbok/) · referencia
