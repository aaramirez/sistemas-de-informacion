---
titulo: "Comprar, construir o suscribir: cómo se adquiere un sistema"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 13 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Comprar, construir o suscribir: cómo se adquiere un sistema

*El WMS de Alimentos Ejemplo pierde el soporte del fabricante el 31 de diciembre de 2028, y Ricardo Sandoval tiene tres ofertas sobre la mesa: comprar una licencia local de Almax, construir con la fábrica de software Código Andino o suscribirse a Almacena Nube. Este capítulo explica las cuatro maneras de tener un sistema, el ciclo de vida que las une, cómo se escriben los requisitos, cómo se evalúa a un proveedor y por qué el costo de toda la vida, con valor presente, cuenta más que el precio de la licencia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html.

El jueves 2 de diciembre de 2027, **Ricardo Sandoval**, jefe de TI (tecnología de la información, *Information Technology*) de **Alimentos Ejemplo**, y **Federico Lagos**, director de operaciones y dueño del WMS (*Warehouse Management System*, sistema de gestión de almacenes: el que ordena la recepción, las ubicaciones, la preparación y el despacho), se sientan con tres ofertas impresas. El WMS actual funciona desde 2014 y su fabricante dejará de darle soporte el **31 de diciembre de 2028**: después de esa fecha, un error o un hueco de seguridad ya no tendrá quien lo corrija. La solicitud de propuestas salió el lunes 8 de noviembre; las ofertas llegaron el viernes 26. En el primer comité de tecnología (martes 23 de noviembre), la iniciativa I01 del plan, «reemplazar el WMS por uno en la nube», apareció con valor 4, riesgo si no se hace 5 y urgencia 5. Ahora toca elegir **cómo** se consigue el sistema nuevo.

Como en el resto del curso, todo el ejemplo es **sintético**: la empresa, las personas, los proveedores (Almax, Código Andino y Almacena Nube) y las cifras son inventados para enseñar. Las marcas reales aparecen solo como ejemplos públicos del mercado, a diciembre de 2026, y nunca como recomendación.

## Construir, comprar, suscribir o combinar

> **Imagínalo así.** Necesitas un camión de reparto. Puedes **mandarlo a fabricar** a un taller, a tu medida: queda justo como lo quieres, tarda y cuesta, y el mantenimiento es tuyo para siempre. Puedes **comprar** uno de catálogo: lo recibes pronto, es tuyo, pero tú lo operas, lo aseguras y lo cambias cuando se acabe su vida útil. Puedes **alquilarlo con mantenimiento** (un *renting*): pagas una cuota, otro se ocupa del taller, y si dejas de pagar, te quedas sin camión. O puedes **combinar**: comprar el chasis de catálogo y mandar a hacer solo la caja refrigerada. Con los sistemas de información pasa exactamente lo mismo.

Hay cuatro maneras de tener un sistema:

- **Construir** (*build*): un equipo propio o una fábrica de software escribe el sistema a la medida. Todo el código se hace para ti; tú o el contratista lo mantienen.
- **Comprar** (*buy*): se adquiere un **paquete** de software ya hecho, también llamado *COTS* (*commercial off-the-shelf*, comercial de estantería), con **licencia** perpetua o por años. Se instala y se opera en servidores propios (*on-premises*, «en local»). El ERP (*Enterprise Resource Planning*, planificación de recursos empresariales) y el WMS actuales de Alimentos Ejemplo son de este tipo.
- **Suscribir** (*subscribe*): se usa el sistema como servicio, **SaaS** (*Software as a Service*, software como servicio), por una cuota periódica. El proveedor lo opera y lo actualiza; tú configuras y cargas tus datos. El CRM (*Customer Relationship Management*, gestión de clientes), el TMS (*Transportation Management System*, gestión del transporte), el EDI (*Electronic Data Interchange*, intercambio electrónico de datos con las cadenas), la tienda en línea y el BI (*Business Intelligence*, inteligencia de negocios) de la empresa son SaaS.
- **Combinar** (*compose*, *hybrid*): un núcleo comprado o suscrito más extensiones construidas. El asistente de cotizaciones es un ejemplo: una plataforma de inteligencia artificial (IA, *Artificial Intelligence*) que se integró al flujo de compras del ERP con piezas propias.

*Diagrama: **Cuatro caminos para tener un sistema.** Cuatro columnas (construir, comprar, suscribir y combinar) con cuatro filas: quién escribe el código, quién opera el sistema, cómo se paga y cuánto se puede adaptar. En construir, todo es de la empresa o de su contratista, el pago es por proyecto y la adaptación es total. En comprar, el código es del fabricante, la operación es de la empresa, hay un pago inicial más mantenimiento y la adaptación es media. En suscribir, el proveedor escribe y opera, se paga una cuota y la adaptación es baja. En combinar se mezclan los anteriores. Debajo de cada columna, un ejemplo de Alimentos Ejemplo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html#13-diagrama-1))

La decisión no es de gusto, sino de **qué tan diferenciador** es el sistema. Una regla práctica: se construye lo que da una ventaja que los competidores no pueden comprar (una forma única de planificar, de fijar precios, de atender a un cliente); se compra o se suscribe lo que todas las empresas del sector necesitan igual (contabilidad, nómina, almacén, transporte). Un almacén de alimentos recibe, ubica, prepara y despacha como el de cualquier otro fabricante: no hay ventaja competitiva en escribir su propio WMS. Por eso, de entrada, construir es la opción más débil en este caso, y las cuentas de más abajo lo confirman.

Cada camino cambia **qué riesgo se queda en casa**:

|  | Construir | Comprar | Suscribir |
|---|---|---|---|
| Pago | Alto al inicio y mantenimiento propio | Alto al inicio, mantenimiento anual | Bajo al inicio, cuota recurrente |
| Plazo para empezar | Largo | Medio | Corto |
| Actualizaciones | Las hace la empresa | Las instala la empresa | Llegan solas |
| Riesgo principal | Que el proveedor desaparezca o el proyecto se alargue | Quedar atado a una versión que el fabricante deja de soportar | Dependencia del proveedor y de la conexión |
| Dónde viven los datos | En la empresa | En la empresa | En el proveedor |

En el mercado de los WMS hay ejemplos de las tres familias, solo como referencia pública y a diciembre de 2026: paquetes que se instalan en local o en la nube propia de la empresa (como SAP Extended Warehouse Management), productos que nacieron como servicio (como Manhattan Active Warehouse Management u Oracle Fusion Cloud Warehouse Management) y fábricas de software que construyen a la medida. Para elegir entre construir y comprar un componente de **IA** hay criterios propios: están en [«IA en la empresa», capítulo 8](https://aaramirez.github.io/adopcion-de-ia/08-comprar-o-construir.html); para el ERP, en [«ERP», capítulo 15](https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html).

## El ciclo de vida de un sistema: de la necesidad al retiro

Un sistema no se «compra»: se **cuida durante años**. El **ciclo de vida** (*system life cycle*) es la secuencia de etapas por las que pasa, y conviene tenerlo en la cabeza antes de mirar el precio de una licencia. La norma internacional ISO/IEC/IEEE 12207 describe los procesos del ciclo de vida del software; aquí se resume en siete etapas:

1. **Necesidad**: qué problema del negocio justifica el sistema (en Alimentos Ejemplo, el plan de sistemas y el fin de soporte del WMS).
2. **Requisitos**: qué debe lograr, con qué calidad y bajo qué restricciones.
3. **Selección**: qué opción y qué proveedor cumplen mejor.
4. **Contrato**: qué se compromete cada parte y cómo se sale.
5. **Implantación**: configurar, integrar, migrar datos, formar y encender (capítulo 14).
6. **Operación y evolución**: usarlo, soportarlo, actualizarlo y mejorarlo; casi toda la vida y casi todo el costo están aquí.
7. **Retiro**: apagarlo, archivar sus datos y desmontar sus integraciones.

El WMS actual lo muestra. Se adquirió en 2014 y llegará a 2028 con **14 años de vida**; el ERP actual, de 2016, reemplazó al de 2004, que vivió 12. Los sistemas de gestión duran más de lo que sus compradores imaginan, y por eso cada decisión se paga durante una década. Dos consecuencias: la etapa 6 pesa más que las anteriores en el costo total, y la etapa 7 es la que casi nadie planifica. Apagar el WMS viejo exige exportar el historial de movimientos y lotes (que la trazabilidad pide conservar), desconectar sus integraciones con el ERP, el TMS y la tienda en línea, y decidir cuándo se deja de pagar su mantenimiento.

*Diagrama: **El ciclo de vida del WMS de Alimentos Ejemplo.** Siete etapas en fila, con sus fechas de planeación: necesidad (octubre y noviembre de 2027), requisitos (noviembre de 2027), selección (26 de noviembre al 2 de diciembre de 2027), contrato (segundo trimestre de 2028, después de que la junta apruebe el plan), implantación (de julio a diciembre de 2028, con las salidas del 7 de agosto y del 2 de octubre), operación y evolución (desde 2029) y retiro del WMS viejo (antes del 31 de diciembre de 2028). Debajo, una barra muestra que la etapa de operación concentra la mayor parte del costo total de los cinco años.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html#13-diagrama-2))

Los marcos de gobierno ponen nombre a estas etapas. **COBIT 2019** (*Control Objectives for Information and Related Technologies*, de ISACA) las reparte entre procesos como «Definición de requisitos» (BAI02), «Identificación y construcción de soluciones» (BAI03), «Cambio organizacional» (BAI05) y «Proveedores» (APO10). No hace falta memorizarlos: sirven para que un auditor y un jefe de TI hablen de lo mismo, y el capítulo 11 los presentó como parte del gobierno de TI.

## Requisitos: lo que el negocio necesita, no lo que el proveedor ofrece

El error más caro empieza aquí. Si el equipo visita a los proveedores antes de escribir qué necesita, termina eligiendo entre **funciones que ofrecen** en vez de **problemas que tiene**. Un proveedor mostrará su módulo estrella; el cliente se enamorará de lo que no necesitaba y pasará por alto lo que sí.

Un **requisito** (*requirement*) es algo que el sistema debe cumplir y que se puede comprobar. Hay tres clases:

- **Funcionales**: qué hace. «Registrar la recepción leyendo con el lector de mano el lote y el vencimiento de cada pallet.»
- **No funcionales** o de calidad: qué tan bien lo hace. «Responder en menos de un segundo en el lector»; «seguir funcionando al menos 4 horas sin conexión a internet».
- **Restricciones**: lo que no se negocia. «Conectarse con el ERP, el TMS y la tienda en línea»; «usar el inicio de sesión único de la empresa».

La norma ISO/IEC/IEEE 29148 define las buenas prácticas de ingeniería de requisitos; la idea central es que cada requisito sea **claro, único, verificable y rastreable** hasta un proceso y un dueño. Para ordenarlos se usa **MoSCoW**, una técnica de priorización con cuatro niveles: *Must* (debe), *Should* (debería), *Could* (podría) y *Won't* (no esta vez). Con la ayuda de **Lorena Vidal**, analista de procesos del equipo de TI, Federico y sus jefes de bodega escribieron los requisitos a partir de cómo trabajan las tres bodegas, no a partir de un folleto. Un extracto:

| # | Requisito (lo que necesita el negocio) | Clase | Prioridad |
|---|---|---|---|
| R1 | Recibir pallets leyendo lote y fecha de vencimiento, y rechazar los que no cumplan la vida útil mínima pactada con el cliente | Funcional | Debe |
| R2 | Preparar pedidos tomando primero lo que vence primero (**FEFO**, *First Expired, First Out*) | Funcional | Debe |
| R3 | Rastrear un lote desde la recepción hasta el cliente, en minutos, para un retiro del mercado | Funcional | Debe |
| R4 | Operar tres sedes (centro de distribución Centro, bodegas Norte y Sur) con inventario por ubicación | Funcional | Debe |
| R5 | Funcionar en lectores de mano con teclado reducido y pantalla legible en bodega | No funcional | Debe |
| R6 | Seguir operando 4 horas sin internet y sincronizar después | No funcional | Debe |
| R7 | Publicar el inventario disponible a la tienda en línea al menos cada 15 minutos (hoy llega cada 4 horas) | Restricción | Debería |
| R8 | Entrar con el inicio de sesión único y segundo factor de la empresa | Restricción | Debe |
| R9 | Recuperarse de una caída en 8 horas como máximo con pérdida de datos de 1 hora como máximo | No funcional | Debe |
| R10 | Planificar la ubicación de los pallets con reglas propias de cada sede | Funcional | Podría |
| R11 | Optimizar las rutas de preparación con algoritmos avanzados | Funcional | Podría |
| R12 | Gestión de patios y citas con transportistas | Funcional | No esta vez |

El requisito R1 usa estándares de la cadena de suministro. El **GS1-128** es el código de barras de GS1 (la organización que administra los códigos de barras del comercio) que lleva, además del producto, el lote y el vencimiento; el **SSCC** (*Serial Shipping Container Code*) identifica cada pallet. El [capítulo 11 de «Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html) explica el GTIN (*Global Trade Item Number*, número mundial de artículo comercial) y por qué el producto debe tener un maestro único: el WMS nuevo lo necesita limpio, porque no se puede ubicar ni despachar lo que no está bien identificado.

Fíjate en lo que **no** dice la tabla: ninguna fila nombra una marca, un módulo ni una tecnología. Y cada fila se podrá probar con una demostración. «Que tenga inteligencia artificial» no es un requisito, es un deseo; «proponer la ubicación de cada pallet para reducir el recorrido del operario» sí lo es. Si el proveedor ofrece algo que no está en la lista, se anota como «extra» y no entra en la comparación de precios.

## La solicitud de propuestas y la evaluación de proveedores

Con los requisitos escritos, se invita a los proveedores. La **solicitud de información** (*Request for Information*, RFI) pregunta qué existe en el mercado, sin compromiso. La **solicitud de propuestas** (*Request for Proposal*, RFP) pide una oferta formal contra los requisitos, **con el mismo formato para todos**: eso es lo que las hace comparables. Una RFP bien armada trae:

1. El contexto y los **requisitos priorizados** (la tabla de arriba, completa).
2. Un **formulario de precios idéntico para todos**, con el costo inicial y el recurrente de cinco años desglosados, para poder calcular el costo total.
3. Preguntas sobre el **proveedor**: años en el mercado, clientes del sector, salud financiera, soporte en el país, certificaciones de seguridad (como ISO/IEC 27001, el estándar de gestión de seguridad de la información, o informes de auditoría independientes), y qué pasa con tus datos si el contrato termina.
4. Las **reglas del juego**: plazos, a quién se le hacen preguntas (a todos se les contesta lo mismo), cómo se evaluará.

La evaluación va en tres filtros. Primero, los **eliminatorios**: lo que no negocia (R6, R8 y R9: sin modo sin conexión, sin inicio de sesión único o sin recuperación en 8 horas, el proveedor sale). Segundo, la **matriz ponderada**: criterios con peso y notas de 1 a 10. Tercero, la **prueba**: una demostración con un guion de la empresa («recibir tres pallets de salsa con dos lotes distintos y despachar por FEFO»), sin dejar que el proveedor elija qué mostrar, y llamadas a dos clientes del mismo sector como referencia.

*Diagrama: **De los requisitos al contrato.** Un flujo de izquierda a derecha con siete pasos: requisitos priorizados, solicitud de propuestas con formulario de precios único, propuestas recibidas (cinco proveedores invitados, tres respondieron: Almax, Código Andino y Almacena Nube), filtro eliminatorio, matriz ponderada, demostración con guion y referencias, y negociación y contrato. Bajo cada paso, el artefacto que produce (lista, formulario, tabla de ofertas, lista corta, puntaje, acta de la prueba y contrato) y las fechas de Alimentos Ejemplo: solicitud el 8 de noviembre, ofertas el 26, evaluación hasta el 2 de diciembre de 2027.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html#13-diagrama-3))

Cinco proveedores recibieron la solicitud de Alimentos Ejemplo y tres respondieron. La matriz que armaron Ricardo Sandoval y Federico, con seis criterios, queda así con los pesos acordados:

| Criterio | Peso | Almax (comprar) | Código Andino (construir) | Almacena Nube (suscribir) |
|---|---|---|---|---|
| Ajuste funcional a los requisitos | 25 % | 8 | 9 | 7 |
| Costo total de propiedad (5 años, valor presente) | 25 % | 6 | 3 | 8 |
| Integración con ERP, TMS y tienda en línea | 15 % | 5 | 7 | 8 |
| Riesgo del proveedor y continuidad | 15 % | 6 | 4 | 7 |
| Tiempo de implantación | 10 % | 5 | 2 | 8 |
| Soporte y seguridad | 10 % | 7 | 5 | 7 |
| **Puntaje ponderado** | 100 % | **6,35** | **5,35** | **7,50** |

Las notas son una **opinión estructurada**, no una medida: sirven para discutir con orden. Por eso conviene mirar qué tan **sensible** es el resultado a los pesos. Si Federico exigiera que el ajuste funcional pesara muchísimo más que todo lo demás, ganaría Código Andino, porque una obra a la medida se ajusta mejor. Que el resultado cambie con pesos extremos no es una falla: es la información que dice qué se está apostando. El laboratorio permite mover los pesos y ver cuándo cambia el ganador.

> **Laboratorio interactivo: Matriz de evaluación**
>
> Mueve el peso de cada criterio y mira cómo cambia el puntaje de las tres ofertas del WMS. La lectura dice quién gana y, para cada criterio, entre qué pesos el ganador seguiría siendo el mismo. Sube el ajuste funcional (y baja los demás, o pulsa «Solo importa el ajuste») hasta que su peso pase de 64 %: ahí Código Andino toma el primer lugar. Con el costo total en cero, en cambio, sigue ganando Almacena Nube.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html#13-lab-2

Una buena matriz también protege a la empresa de sí misma. Quien evalúa no debe tener un interés personal con un proveedor; los pesos se **acuerdan antes de ver los precios**; y ninguna decisión sale de una sola persona. Es el mismo principio de segregación de funciones del capítulo 12, aplicado a las compras de tecnología.

## El costo total de propiedad (TCO)

El precio de la licencia es la punta de un iceberg. El **costo total de propiedad** (*Total Cost of Ownership*, TCO) suma **todo lo que cuesta tener el sistema durante su vida útil** o durante un horizonte fijo (aquí, cinco años). Se separa en dos partes:

- **Costos iniciales** (únicos): licencia, implantación, integración con otros sistemas, migración de datos, formación y hardware si lo hay.
- **Costos recurrentes** (cada año): mantenimiento o suscripción, soporte interno (el tiempo del equipo de TI y de los **superusuarios**, las personas del negocio que dominan el sistema y ayudan a las demás), infraestructura, actualizaciones y mejoras.

Y quedan costos que casi nunca aparecen en una oferta: el tiempo de los dueños del proceso en el proyecto, el costo de oportunidad de lo que el equipo de TI no hace mientras tanto, la integración que hay que reescribir con cada cambio de versión y, al final, el costo de **salir**.

Las tres ofertas de Alimentos Ejemplo, en miles de US$ a cinco años:

- **Comprar** la licencia local de Almax: inicial **280** (licencia 120 + implantación 160) y **70** al año de mantenimiento y soporte. A cinco años: 280 + 5 × 70 = **630**.
- **Construir** con Código Andino: inicial **450** y **90** al año de mantenimiento y evolución. A cinco años: 450 + 5 × 90 = **900**.
- **Suscribir** a Almacena Nube: inicial **120** (implantación, integración, migración y formación) y **95** al año (suscripción 80 + soporte interno 15). A cinco años: 120 + 5 × 95 = **595**.

Sumar sin descontar da un orden: suscribir (595), comprar (630), construir (900). Pero un dólar que se paga dentro de cuatro años pesa menos que uno que se paga hoy, porque hoy se podría invertir. El **valor presente** (*present value*, VP) lleva cada pago futuro a dólares de hoy con una **tasa de descuento** (*discount rate*): VP = pago ÷ (1 + tasa)^años. Se usa el **12,0 %**, el WACC (*Weighted Average Cost of Capital*, costo promedio ponderado de capital) que fija «Planificación estratégica» para evaluar inversiones. Un pago anual constante durante cinco años a esa tasa vale lo que el pago multiplicado por el **factor de anualidad**: (1 − 1,12^−5) ÷ 0,12 = **3,6048**. El inicial no se descuenta porque ocurre hoy. El curso [«Matemática financiera», capítulo 6](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html) demuestra esa fórmula.

| Opción | Inicial | Anual | A 5 años sin descontar | Valor presente al 12,0 % |
|---|---|---|---|---|
| Comprar (Almax) | 280 | 70 | 630 | **532,3** |
| Construir (Código Andino) | 450 | 90 | 900 | **774,4** |
| Suscribir (Almacena Nube) | 120 | 95 | 595 | **462,5** |

Los valores presentes se calculan así. Almax: 280 + 70 × 3,6048 = 532,3. Código Andino: 450 + 90 × 3,6048 = 774,4. Almacena Nube: 120 + 95 × 3,6048 = 462,5. El orden no cambia, pero la diferencia entre suscribir y comprar baja de 35 (630 − 595) a 70 (532,3 − 462,5): descontar favorece a quien paga menos hoy.

*Diagrama: **El TCO a cinco años, en miles de US$.** Tres barras apiladas, una por opción: la parte inferior es el costo inicial y la parte superior son los cinco años de costo recurrente. Comprar: 280 + 350 = 630. Construir: 450 + 450 = 900. Suscribir: 120 + 475 = 595. A la derecha de cada barra, una marca con su valor presente al 12,0 %: 532,3; 774,4 y 462,5. Se ve que construir es la más cara en las dos medidas y que la suscripción tiene la barra inicial más baja y la recurrente más alta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html#13-diagrama-4))

Otra pregunta es **cuándo se cruzan** las curvas. Suscribir paga menos al inicio (120 contra 280) y más cada año (95 contra 70). El costo acumulado de comprar alcanza al de suscribir cuando 120 + 95t = 280 + 70t, es decir, t = 160 ÷ 25 = **6,4 años**. Antes de ese punto, suscribir cuesta menos; después, comprar. Descontando al 12,0 %, el cruce se aleja a unos **12,9 años**, mucho más allá de la vida razonable de un sistema. Y construir no cruza a ninguno: tiene el inicial más alto y un anual de 90, solo cinco menos que la suscripción, de modo que tardaría 66 años en alcanzarla.

*Diagrama: **Cuándo se cruzan comprar y suscribir.** Gráfica de costo acumulado en miles de US$ (eje vertical, de 0 a 1.000) contra los años (eje horizontal, de 0 a 8) con tres líneas: comprar (sale de 280 y sube 70 por año), construir (sale de 450 y sube 90) y suscribir (sale de 120 y sube 95). Comprar y suscribir se cruzan a los 6,4 años, marcados con un punto; una línea vertical punteada señala los 5 años de la comparación, donde suscribir (595) todavía queda por debajo de comprar (630). Construir queda por encima de las dos en todo el rango.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html#13-diagrama-5))

El TCO tiene tres límites que conviene decir en voz alta. Primero, **mide costos, no beneficios**: un sistema más barato que no resuelve el problema sale caro; por eso va junto a la matriz de requisitos. Segundo, depende de supuestos (cuántos usuarios, cuántos años, qué tasa): si el proveedor de la suscripción sube su precio un 20 % en el año 3, la ventaja se achica; el laboratorio lo permite probar. Tercero, no pone precio al **riesgo**: seguir con el WMS viejo parece gratis, pero a partir de 2029 es un sistema sin soporte en el corazón de las 8.000 cajas diarias. El riesgo de no actuar es lo que el plan llama «riesgo si no se hace».

> **Laboratorio interactivo: Costo total de propiedad**
>
> Compara comprar, construir y suscribir. Mueve el horizonte en años, la tasa de descuento y el precio anual de la suscripción, y mira las tres curvas de costo acumulado, el total de cada opción con y sin descontar y el año en que comprar y suscribir se cruzan. Con 5 años y 12,0 % obtienes los valores presentes del capítulo: 532,3; 774,4 y 462,5.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html#13-lab-1

### Práctica (en el navegador): Calcula el TCO a cinco años de las tres opciones en una hoja de cálculo

Usa la hoja de cálculo que tengas: Excel, LibreOffice Calc o Google Sheets. No hace falta ninguna en particular. Google Sheets corre en el navegador, sin instalar nada. Los nombres de las funciones y el separador de argumentos dependen del idioma: en español, `VA` y punto y coma; en una hoja en inglés, `PV` y comas, como en `=B2+PV($G$1,5,-C2)`. Las cifras son las del capítulo, en miles de US$.

1. En la celda A1 escribe «Opción»; en B1, «Inicial»; en C1, «Anual»; en D1, «Total 5 años»; en E1, «Valor presente». En F1 escribe «Tasa» y en G1 el valor 12 % (en celda con formato de porcentaje).
2. Escribe las tres filas: Comprar, 280, 70; Construir, 450, 90; Suscribir, 120, 95.
3. En D2 pon la fórmula del total sin descontar y cópiala hacia abajo:

```
=B2+5*C2
```

4. En E2 pon la del valor presente (`VA` calcula el valor de hoy de una serie de pagos iguales; el signo menos hace que dé un resultado positivo) y cópiala hacia abajo:

```
=B2+VA($G$1;5;-C2)
```

5. En una celda libre calcula el cruce entre comprar y suscribir y compáralo con el del capítulo:

```
=(B2-B4)/(C4-C2)
```

6. Cambia G1 a 0 % y después a 20 %. Anota los tres valores presentes en cada caso. Después cambia el anual de la suscripción (C4) a 114, un 20 % más.

**Qué observar:** con 12 %, tu hoja debe dar 532,3; 774,4 y 462,5, y con 0 % debe repetir la columna D (630, 900 y 595). El cruce da 6,4. Con 20 % los valores presentes bajan a 489,3; 719,2 y 404,1: descontar más abate todos los costos, pero el orden se mantiene. Con la suscripción en 114 al año, su valor presente sube a 531,0 (120 + 114 × 3,6048) y ya queda a la par de comprar (532,3): una subida del 20 % borra toda su ventaja. Esa es la sensibilidad que un TCO honesto debe mostrar.

## Contratos, niveles de servicio y salida del proveedor

El contrato convierte las promesas de la propuesta en obligaciones. En una suscripción, tres cláusulas pesan más que el precio.

**El nivel de servicio** (*Service Level Agreement*, SLA, acuerdo de nivel de servicio) fija cuánto tiempo estará disponible el sistema. «99,9 % de disponibilidad» suena a perfección, pero en un mes de 30 días (43.200 minutos) permite hasta **43 minutos** de caída; 99,5 % permite **3,6 horas**; 99 % permite **7,2 horas**; 99,99 % permite 4,3 minutos. Si las bodegas trabajan dos turnos de 8 horas y despachan 8.000 cajas con unos US$400 mil de venta al día, una hora de caída en plena operación atrasa unas 500 cajas y unos US$25.000 de venta. Lo que el contrato compensa, en cambio, se llama **crédito de servicio** (*service credit*): un descuento en la cuota. Por ejemplo, el SLA público de Google Workspace promete 99,9 % mensual y devuelve 3 días de servicio si baja de ese nivel pero no de 99,0 %. Ese crédito no repone las ventas perdidas. Lo que importa es medir **quién** mide la disponibilidad, qué mantenimientos se excluyen y si hay penalizaciones o derecho a terminar el contrato si se incumple varias veces.

**Los datos.** El contrato debe decir que los datos son de la empresa, en qué país se alojan, quién más los puede tocar (los **subencargados**, proveedores del proveedor), cómo se avisa de un incidente, cómo se respalda y con qué RTO (*Recovery Time Objective*, tiempo máximo para volver a operar) y RPO (*Recovery Point Objective*, datos que se pueden perder como máximo) se recupera. Es la aplicación de lo que Octavio Ruiz pidió en el capítulo 12.

**La salida.** Casi nadie la negocia al firmar, y es la cláusula que más vale cuando las cosas van mal. Un **plan de salida** (*exit plan*) dice: en qué formato abierto se entregan todos los datos (CSV o JSON, formatos de archivo de texto abiertos, o por API, *Application Programming Interface*, interfaz de programación de aplicaciones), en qué plazo (por ejemplo, 90 días de acceso de solo lectura después del fin del contrato), con qué ayuda del proveedor y a qué tarifa fijada de antemano, y cuándo se borran los datos con constancia escrita. Sin esas líneas, el costo de irse se vuelve una barrera de salida: la **dependencia del proveedor** (*vendor lock-in*). En un sistema comprado o construido, la protección equivalente es la **custodia del código fuente** (*source code escrow*): un tercero guarda el código y lo entrega a la empresa si el proveedor quiebra o deja de dar soporte. En la oferta de Código Andino, además, hay que dejar escrito **quién es dueño del código** que se escriba y de qué personas del equipo depende el proyecto.

Otros puntos de negociación que valen dinero: un **tope al aumento anual** del precio (por ejemplo, la inflación más tres puntos), el precio de agregar sedes o usuarios, el calendario de pagos atado a hitos (no todo al firmar) y la posibilidad de terminar al tercer año con un aviso.

*Diagrama: **Cuánta caída permite cada nivel de servicio.** Cuatro barras horizontales para un mes de 30 días (43.200 minutos): 99 % permite 432 minutos (7,2 horas); 99,5 %, 216 minutos (3,6 horas); 99,9 %, 43 minutos; y 99,99 %, 4,3 minutos. Al lado de cada barra, el costo aproximado de esa caída para una bodega que despacha unos US$25.000 de venta por hora de operación: unos US$180.000, US$90.000, US$18.000 y US$1.800. Una nota recuerda que el crédito de servicio es un descuento en la cuota, no una compensación por la venta perdida.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html#13-diagrama-6))

### Práctica (en el navegador): Lee un acuerdo de nivel de servicio público y calcula lo que promete

Abre el [SLA de Google Workspace](https://workspace.google.com/terms/sla/), un documento público sin registro, solo para leer. No contrates nada: es un ejemplo de cómo se escribe un SLA.

1. Busca el compromiso de disponibilidad mensual y anótalo.
2. Busca la tabla de créditos: qué se devuelve si la disponibilidad baja de ese nivel, y qué plazo tienes para reclamarlo.
3. Busca la definición de «tiempo de inactividad» (*Downtime*) y la lista de exclusiones.
4. En una hoja de cálculo calcula los minutos de caída permitidos en un mes de 30 días con la fórmula, cambiando el porcentaje de disponibilidad:

```
=43200*(1-0,999)
```

5. Repite con 99 %, 99,5 % y 99,99 %.

**Qué observar:** el compromiso es 99,9 % por mes, que equivale a 43,2 minutos de caída permitidos; con 99,5 % son 216; con 99 %, 432, y con 99,99 %, 4,32. Observa que el crédito es tiempo de servicio, no dinero por las pérdidas, que la caída se define por una tasa de errores de los usuarios (no por «el sistema está apagado») y que el cliente debe pedir el crédito dentro de un plazo. Son las tres cosas que Ricardo Sandoval debe revisar en el contrato del WMS. Los textos de los proveedores cambian: a diciembre de 2026 era este.

## El nuevo sistema de almacén de Alimentos Ejemplo

Con las tres tablas sobre la mesa, la conversación del 2 de diciembre es corta. La matriz da el primer lugar a **Almacena Nube** (7,50 contra 6,35 y 5,35); el TCO le da también el primer lugar, con **462,5** de valor presente contra 532,3 y 774,4; y a los cinco años suscribir sigue siendo más barato que comprar (595 contra 630), porque el cruce de 6,4 años queda más allá del horizonte. **Código Andino** queda fuera con las dos medidas: es el más caro, el más lento de implantar y el único con riesgo de continuidad por depender de un equipo pequeño. **Almax** queda segundo: es sólido, pero deja a la empresa con otro sistema en servidores propios, justo cuando los del ERP se renuevan en 2029.

Ricardo Sandoval no firma nada ese día. Escribe tres condiciones que viajan con la recomendación a la junta del 14 de diciembre:

1. **Antes de firmar**, Almacena Nube debe mostrar su prueba de R6 (cuatro horas sin internet) en un lector real de una bodega, y dar dos referencias de fabricantes de alimentos.
2. El contrato debe incluir el **plan de salida** (datos en formato abierto, 90 días de lectura, tarifa fijada) y un **tope al aumento anual**.
3. La suscripción empieza **cuando la capa de integración (I02) tenga listos los conectores** con el ERP y el TMS. Por eso el contrato se firmaría en el segundo trimestre de 2028, y las salidas en vivo (que cuenta el [capítulo 14](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html)) serían el 7 de agosto en la bodega Norte y el 2 de octubre en el centro de distribución Centro y la bodega Sur.

En la cartera del plan, esta iniciativa es **I01**: inversión de 120 mil, costo recurrente de 95 mil al año, dos trimestres de duración. El WMS viejo cuesta hoy unos 60 mil al año de mantenimiento, que se apagan cuando se retire, así que el costo recurrente neto es de 35 mil al año más. En el plan de sistemas, el capítulo 17 la vuelve a encontrar. Elegir bien el sistema es la mitad; la otra mitad es que la gente lo use.

> **Un caso real.** Un patrón que se repite en muchas empresas, contado de forma genérica: una empresa compra un sistema por el precio de la licencia y descubre en el segundo año que la implantación, las integraciones y el soporte multiplicaron por dos o por tres lo previsto. Las empresas que evitan la sorpresa piden a todos los proveedores el mismo formulario de costos a cinco años, incluyen su propio tiempo de proyecto, descuentan los flujos y piden al proveedor que explique, por escrito, qué sucede con los datos si el contrato termina. La lección es que comparar ofertas por el precio inicial compara la parte más pequeña del costo.

La idea clave: **Un sistema se elige por el costo de toda su vida y por el problema que resuelve, no por el precio de la licencia.**

### Pruébate

- **¿Por qué construir un WMS a la medida es, en general, una mala idea para Alimentos Ejemplo?**
  Respuesta: Porque el almacén no da una ventaja competitiva que los rivales no puedan comprar: recibe, ubica, prepara y despacha como el de cualquier fabricante. Lo que se construye es lo que diferencia al negocio; lo demás se compra o se suscribe.
- **¿Qué es un requisito verificable y por qué «que tenga inteligencia artificial» no lo es?**
  Respuesta: Un requisito verificable se puede probar con una demostración o una medida: «recibir un pallet leyendo lote y vencimiento». «Que tenga IA» describe una tecnología, no un resultado, y no se puede comprobar.
- **Un dólar pagado dentro de cuatro años, ¿por qué vale menos hoy que un dólar pagado hoy? Calcúlalo al 12,0 %.**
  Respuesta: Porque hoy se podría invertir y ganar el 12,0 %. 1 ÷ 1,12^4 = 0,636, así que vale unos 64 centavos de hoy.
- **Comprar cuesta 280 al inicio y 70 por año; suscribir, 120 y 95. ¿En qué año se cruzan sin descontar?**
  Respuesta: 120 + 95t = 280 + 70t, de donde t = 160 ÷ 25 = 6,4 años. Antes de ese año, suscribir sale más barato.
- **Un proveedor promete 99,5 % de disponibilidad mensual. ¿Cuántos minutos de caída permite en un mes de 30 días?**
  Respuesta: 43.200 × 0,005 = 216 minutos, es decir, 3,6 horas.
- **¿Para qué sirve un plan de salida en el contrato de una suscripción?**
  Respuesta: Para poder irse: dice en qué formato y plazo se entregan los datos, con qué ayuda y a qué tarifa. Sin él, el costo de cambiar de proveedor se vuelve una barrera y aumenta la dependencia.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calcula el **WACC**, el costo promedio ponderado de capital, y por qué una empresa usa una tasa como el 12,0 % para descontar un proyecto de sistemas?
   Pista: busca «WACC fórmula costo de la deuda y del capital propio».
2. ¿Qué diferencia hay entre una certificación **ISO/IEC 27001** y un informe **SOC 2**, y qué pedirías a un proveedor de SaaS?
   Pista: busca «ISO 27001 vs SOC 2 diferencias».
3. ¿Qué se verifica en un depósito de código fuente (que compile, que esté completo) y quién paga la verificación?
   Pista: busca «source code escrow verification levels».
4. ¿Qué es una **prueba de concepto** (*proof of concept*) frente a un **piloto**, y cuándo conviene cada una antes de firmar?
   Pista: busca «proof of concept vs pilot software selection».
5. ¿Cómo se registran contablemente la licencia de un software comprado y la cuota de un SaaS? ¿Son un activo o un gasto?
   Pista: busca «NIIF costos de configuración y personalización de un SaaS (IFRS IC 2021)».

### Para saber más

- [Costo total de propiedad (Wikipedia)](https://en.wikipedia.org/wiki/Total_cost_of_ownership) · lectura
- [COBIT, el marco de gobierno y gestión de TI (ISACA)](https://www.isaca.org/resources/cobit) · referencia
- [Custodia del código fuente (Wikipedia)](https://en.wikipedia.org/wiki/Source_code_escrow) · lectura
- [Matemática financiera, capítulo 6: rentas ciertas y el factor de anualidad](https://aaramirez.github.io/mate-matematica-financiera/06-rentas-ciertas.html) · curso
- [ERP, capítulo 15: elegir un ERP](https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html) · curso
