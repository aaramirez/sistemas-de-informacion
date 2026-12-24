---
titulo: "Integrar sistemas: punto a punto, bus de servicios, APIs y eventos"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 08 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Integrar sistemas: punto a punto, bus de servicios, APIs y eventos

*El jueves 11 de noviembre de 2027, Ricardo Sandoval dibuja las integraciones de Alimentos Ejemplo y le salen 31 líneas entre 13 sistemas, de 78 posibles, con cinco que son una persona reescribiendo. Este capítulo explica por qué los sistemas tienen que hablar entre sí, cómo lo hacen (archivos, conexiones punto a punto, un bus de servicios, APIs, eventos y plataformas en la nube) y cómo se elige la forma de cada una.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html.

Es el jueves 11 de noviembre de 2027. **Ricardo Sandoval**, jefe de TI (*Information Technology*, tecnología de la información) de **Alimentos Ejemplo** (fabricante ficticio de alimentos envasados, con 1.000 empleados y unas 8.000 cajas despachadas por día hábil), tiene sobre la mesa el inventario del [capítulo 5](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html) y una pregunta que no es de aplicaciones sino de **cables**: ¿cómo se hablan entre sí? Con **Lorena Vidal**, analista de procesos y arquitectura, recorre los 13 sistemas núcleo y anota cada conexión que alguien le menciona. Al final hay 31 líneas. **Andrea Salas**, de mercadeo, agrega una que no estaba en ningún diagrama: la tienda en línea recibe el inventario del almacén por archivo **cada 4 horas**, y por eso a veces vende cajas que ya no hay.

Este capítulo trata de esas líneas. El ejemplo es **sintético**, como todo el curso. Qué dato viaja y quién es su dueño es la parte del [capítulo 7](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html); aquí interesa **cómo viaja**. El diseño técnico de las APIs y de la mensajería es tema de «[Backend y APIs](https://aaramirez.github.io/backend/21-patrones-de-integracion.html)»; las integraciones del ERP (*Enterprise Resource Planning*, planificación de recursos empresariales) en particular, de «[ERP](https://aaramirez.github.io/sistemas-erp/14-integraciones.html)».

## Islas de información: el costo de no integrar

Una **isla de información** (*information silo*) es un sistema cuyos datos no llegan, o llegan tarde o mal, a los demás. El día de un pedido de **Supermercados La Plaza** (el **PED-2027-148392** del [capítulo 1](https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html)) lo muestra: el comprador de la cadena escribe un correo para cambiar 10 cajas de salsa por mayonesa; un asistente de ventas lo lee y **reescribe a mano** el pedido en el ERP; ningún otro sistema se entera hasta que sale la factura. El correo y la persona son aquí «el sistema de integración»: funciona, y su costo es la reescritura, el error de digitación, la demora y que nadie lo vea.

*Diagrama: **Dos islas, dos puentes que fallan.** Arriba, el comprador de La Plaza manda un correo, un asistente de ventas lo lee y reescribe a mano el pedido en el ERP (puentes manuales dibujados con líneas punteadas). Abajo, el WMS (*Warehouse Management System*, sistema de gestión de almacenes) manda su inventario a la tienda en línea con un archivo cada 4 horas, y entre un archivo y el siguiente la tienda sigue vendiendo cajas que ya no hay. Una frase final dice que cada puente manual o por archivo es una isla que se entera tarde, o nunca.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html#08-diagrama-1))

Lo que cuesta no integrar casi nunca aparece en una factura. Aparece como horas de reescritura, como errores que se corrigen en otro lado, como decisiones tomadas con el dato de ayer y como la frase «no coinciden». Por eso una **integración de sistemas** (*systems integration*) es, en el fondo, una decisión sobre dos cosas: **quién es dueño de cada dato** y **cómo se entera el resto cuando cambia**. Lo primero ya está en el capítulo 7. Lo segundo es el resto de este.

> **Imagínalo así.** Los edificios de una ciudad sin calles. Cada edificio funciona bien por dentro, pero para llevar algo de uno a otro alguien tiene que cargarlo a mano. Integrar es construir calles: algunas son caminos de tierra (un archivo que alguien lleva cada noche), otras son avenidas con semáforos (una API, *Application Programming Interface*, interfaz de programación de aplicaciones), y las mejores incluyen un sistema de avisos por altavoz (los eventos) para que nadie tenga que ir a preguntar.

## Archivos y punto a punto: el espagueti de integraciones

La forma más antigua de integrar es el **archivo**: un sistema escribe un archivo de texto (con líneas separadas por comas, por ejemplo, el formato CSV, *Comma-Separated Values*, valores separados por comas, o en XML, *Extensible Markup Language*, lenguaje de marcado extensible) en una carpeta compartida, y el otro lo lee más tarde, casi siempre de noche. Se llama **integración por lotes** (*batch integration*). Es fácil de hacer, funciona con sistemas muy viejos y no exige que los dos estén encendidos a la vez. Sus defectos son el **retraso** (el dato llega con horas de atraso), la **fragilidad** (si cambia una columna, el archivo se rompe y nadie lo nota hasta la mañana) y el **desorden** (quién escribió el archivo, qué significa cada columna).

En Alimentos Ejemplo, **14 de las 31 integraciones** son por archivo programado (casi todos nocturnos): del ERP al WMS, del ERP a la tienda en línea y al punto de venta, y de casi todos los sistemas al almacén de datos, que se carga a las 02:00. Otras **12** son por **API directa**, una conexión de un sistema con otro. Y **5** son manuales, por correo o reescritura: ERP–Planta (se digita en el ERP lo producido), ERP–Oficina (los pedidos que llegan por correo se reescriben en el ERP), WMS–Planta (lo producido se avisa al almacén por papel o mensaje), CRM–EDI (al dar de alta una cadena se repite el alta; CRM es *Customer Relationship Management*, gestión de la relación con clientes, y EDI, *Electronic Data Interchange*, intercambio electrónico de datos) y Tienda en línea–Oficina (la lista de campañas sale de la tienda hacia el correo).

Cuando cada par de sistemas tiene su propia conexión, la integración es **punto a punto** (*point-to-point*). Con dos sistemas hay una conexión; con tres, tres; con 13, **78**: la cuenta es n × (n − 1) ÷ 2, y crece con el cuadrado de los sistemas. Alimentos Ejemplo no construyó las 78: tiene 31. Pero cada una es una pieza hecha a medida por una persona distinta, en un año distinto, con un formato distinto. El ERP participa en **11**: cuando cambie de versión, o si se decide pasarlo a la nube en 2029, hay que revisar, probar y a veces reescribir las 11.

*Diagrama: **Las 31 integraciones de Alimentos Ejemplo.** Los 13 sistemas núcleo en un círculo con el ERP arriba, unidos por 31 líneas: 14 grises (archivo nocturno), 12 azules (API directa) y 5 punteadas en naranja (manuales). Las 11 líneas que tocan al ERP van más gruesas. En el centro, «31 de 78 posibles». Una frase abajo dice que un cambio en el ERP toca las 11.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html#08-diagrama-2))

A esta maraña se le llama **espagueti**: conexiones que se cruzan, sin dibujo único y que nadie se atreve a tocar. No es un defecto del equipo de TI: es lo que sale de resolver, una por una, las necesidades de cada área. El inventario del capítulo 5 muestra la causa (las aplicaciones llegaron de a una) y el mapa de integraciones muestra el efecto.

> **Laboratorio interactivo: El espagueti**
>
> Mueve el deslizador de sistemas conectados y mira cómo crecen las conexiones punto a punto (n × (n − 1) ÷ 2). Cambia a «las integraciones reales» para ver las 31 de Alimentos Ejemplo, con las del ERP resaltadas, y después a «con una capa de integración» para comparar. Con 13 sistemas verás 78 posibles, 31 reales y 13 conectores.
>
> Los 13 sistemas aparecen en el orden en que se suman: ERP, CRM, WMS, TMS, EDI, preventa, tienda en línea, punto de venta, planta, almacén de datos, BI, oficina y asistente de cotizaciones. «Las integraciones reales» muestra las 31 que existen (14 por archivo, 12 por API directa y 5 manuales); con menos de 13 sistemas, solo las que quedan entre los elegidos. La capa de integración es la propuesta del plan (I02): un conector por sistema.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html#08-lab-1

## El bus de servicios empresarial (ESB)

A comienzos de los años 2000 se propuso una forma de poner orden: en lugar de que cada sistema se conecte con todos los demás, todos se conectan a una pieza central, el **bus de servicios empresarial** (*Enterprise Service Bus*, **ESB**). El bus tiene **adaptadores** (uno por sistema, que traducen su formato al del bus), **enrutamiento** (decide a dónde va cada mensaje), **transformación** (convierte un formato en otro) y a veces **orquestación** (ejecuta un proceso de varios pasos). Es la implementación típica de la **arquitectura orientada a servicios** (*Service-Oriented Architecture*, SOA) de esa década, y el libro *Enterprise Integration Patterns* (Hohpe y Woolf, 2003) puso nombre a muchos de sus patrones.

Con un bus, 13 sistemas necesitan 13 conexiones en vez de 78. El cambio del ERP afecta a su adaptador y no a las 11 conexiones. Es una mejora enorme. Sus problemas son otros:

- **Cuello de botella y punto único de falla**: todo pasa por el bus; si se cae, se cae todo.
- **Lógica atrapada**: las reglas de negocio acaban dentro del bus, en un producto propietario, escritas por especialistas, y cada cambio pasa por el mismo equipo.
- **Costo y especialización**: los productos de ESB tradicionales eran caros y pedían licencias, servidores y expertos.

*Diagrama: **Tres maneras de conectar cinco sistemas.** A la izquierda, punto a punto: cada sistema con todos los demás, 10 conexiones (n × (n − 1) ÷ 2). En el centro, un bus (ESB): los cinco se conectan al bus central, 5 conexiones, con la lógica dentro del bus. A la derecha, una plataforma de integración (iPaaS): cinco conectores reutilizables en una plataforma con catálogo y monitoreo. Abajo, la cuenta con 13 sistemas: 78 conexiones posibles punto a punto contra 13 conectores, y la advertencia de que el bus concentra el riesgo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html#08-diagrama-3))

El ESB no desapareció: muchas empresas grandes siguen operando uno (con productos como los de IBM, TIBCO, Oracle o WSO2, a diciembre de 2026, y bibliotecas abiertas como Apache Camel), y la idea de «una pieza central con adaptadores» es la que heredaron las plataformas modernas, con otro modelo de operación. Para una empresa del tamaño de Alimentos Ejemplo, comprar y mantener un ESB propio sería cargar con una sala de máquinas más. La alternativa ya existe, y se verá en la sección sobre las plataformas de integración (iPaaS).

## APIs y la integración por servicios

Una **API** es la «ventanilla» de un sistema: un conjunto de peticiones que otro programa puede hacerle, con un formato conocido, sin tocar su base de datos. En lugar de que el TMS (*Transportation Management System*, sistema de gestión del transporte) lea tablas del ERP, le pregunta a la API del ERP «¿cómo va el pedido PED-2027-148392?» y recibe una respuesta. Si el ERP cambia por dentro, mientras mantenga la ventanilla igual, nadie más se entera. Esa es la gracia: separa **lo que un sistema ofrece** de **cómo lo hace**.

El estilo dominante hoy es **REST** (*Representational State Transfer*, transferencia de estado representacional, descrito por Roy Fielding en su tesis doctoral del año 2000), que usa el protocolo web **HTTP** (*HyperText Transfer Protocol*, protocolo de transferencia de hipertexto): una dirección identifica el recurso (`/pedidos/PED-2027-148392`), un **verbo** dice qué hacer (`GET` para leer, `POST` para crear, `PUT` o `PATCH` para cambiar, `DELETE` para borrar) y un **código de estado** resume el resultado (200, hecho; 201, creado; 401, sin credencial válida; 403, sin permiso; 404, no existe; 429, demasiadas peticiones). Los datos viajan casi siempre en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un texto con pares «nombre: valor» que lo mismo lee una persona que un programa. La credencial va en cada petición (un **token**, una cadena de caracteres que identifica a quien llama y que el sistema puede revocar): la API no confía en nadie por defecto.

*Diagrama: **Una llamada de API.** Diagrama de secuencia con tres participantes: el TMS, la API del ERP y el ERP. ① El TMS envía GET /pedidos/PED-2027-148392 con su credencial; ② la API valida y consulta; ③ el ERP entrega el pedido; ④ la API responde 200 OK con un JSON (estado despachado, 120 cajas, total 6.000). ⑤ El TMS registra la prueba de entrega con POST /entregas y ⑥ recibe 201. Sin credencial válida respondería 401 y sin permiso, 403. Un recuadro explica que el contrato se describe con OpenAPI. La frase final dice que preguntar es síncrono: el TMS espera la respuesta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html#08-diagrama-4))

Una API se acompaña de su **contrato**: un documento que dice qué rutas existen, qué recibe cada una y qué devuelve. El estándar para describirlo es **OpenAPI** (antes Swagger): con él se genera documentación, pruebas y código de cliente, y un **catálogo de APIs** lista cuáles hay en la empresa, quién es su dueño y en qué versión van. Cada API necesita también reglas de uso: **límites de peticiones** (*rate limiting*), versiones (para cambiar sin romper a los consumidores) y seguridad (el [capítulo 12](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html) y «[Backend y APIs](https://aaramirez.github.io/backend/13-rest-de-verdad.html)» entran en detalle).

Las APIs resuelven el retraso del archivo (la respuesta es de ahora), pero traen su propia debilidad: el **acoplamiento en el tiempo**. Si el TMS pregunta al ERP y el ERP está caído (por ejemplo, durante el simulacro «un día sin ERP» que viene el jueves 18 de noviembre), el TMS espera, falla o reintenta. Preguntar obliga a que el otro esté disponible en ese momento.

### Práctica (en la terminal): Consultar una API pública y leer su respuesta

*Esta sección tiene código; si no programas, lee este primer párrafo y salta al laboratorio.* Vas a hacer, con `curl`, una petición `GET` a una API pública de ejemplo (la de GitHub, que no pide registro para leer datos públicos) y a leer qué responde: el código de estado, las cabeceras y el JSON. Es de solo lectura y no toca ningún sistema de la empresa. En Windows se usa `curl.exe` (el nombre `curl` a secas es un alias de otra cosa en PowerShell).

```
# Windows (PowerShell)
curl.exe -i https://api.github.com/repos/OAI/OpenAPI-Specification
curl.exe -i https://api.github.com/repos/OAI/este-repositorio-no-existe

# macOS y Linux
curl -i https://api.github.com/repos/OAI/OpenAPI-Specification
curl -i https://api.github.com/repos/OAI/este-repositorio-no-existe
```

**Qué observar:** (1) La primera línea de la primera respuesta termina en `200 OK` y la de la segunda, en `404 Not Found`: el código de estado resume el resultado antes de leer una sola línea de datos. (2) Las cabeceras traen `Content-Type: application/json` y datos de uso como `X-RateLimit-Limit: 60` y `X-RateLimit-Remaining`: la API limita cuántas peticiones sin credencial acepta por hora y dice cuántas te quedan. (3) El cuerpo es un JSON con pares «nombre: valor» (`"name"`, `"full_name"`, `"description"`); aun la respuesta de error, `404`, es un JSON con un `"message"`. Son los mismos ingredientes de la llamada del TMS al ERP del diagrama.

### Práctica (en el navegador): Leer un contrato OpenAPI en el editor público de Swagger

Abre [editor.swagger.io](https://editor.swagger.io/), un editor gratuito, sin registro y que corre en tu navegador. Al abrir trae de ejemplo el contrato de una tienda de mascotas (*Petstore*). No cambies nada: solo mira.

1. A la izquierda está el contrato (un texto en YAML, *YAML Ain't Markup Language*, un formato de configuración fácil de leer) y a la derecha, la documentación que se genera con él. Busca en el texto la palabra `paths:`.
2. Elige una ruta, por ejemplo `/pet/{petId}` con el verbo `get`, y mira qué recibe (`petId`) y qué respuestas declara (`200`, `400`, `404`).
3. A la derecha, despliega esa misma ruta y compara con lo que leíste.

**Qué observar:** el contrato dice, sin ejecutar nada, qué rutas existen, con qué verbo, qué datos pide y qué códigos devuelve. Es lo que un catálogo de APIs de Alimentos Ejemplo guardaría para el TMS, el ERP y el WMS: la «ventanilla» de cada sistema, escrita una vez y entendible por personas y programas.

## Eventos y mensajería: avisar en vez de preguntar

Hay otra forma de enterarse: en vez de preguntar cada cierto tiempo («¿cambió el inventario?»), el que sabe **avisa** cuando algo ocurre. Un **evento** (*event*) es el registro de que algo pasó: «el pedido PED-2027-148392 fue despachado». No pide nada a nadie, solo cuenta un hecho. El sistema que lo genera (el **productor**) lo entrega a un **intermediario de mensajes** (*message broker*), que lo guarda y lo reparte a los sistemas interesados (los **suscriptores**). Es la **arquitectura orientada a eventos** (*event-driven architecture*), y su patrón básico se llama **publicación y suscripción** (*publish/subscribe*).

La ventaja principal es el **desacoplamiento**. El WMS que publica «PedidoDespachado» no sabe quién escucha: hoy el ERP (que emite la factura), el TMS (que planifica la ruta), el almacén de datos y la tienda en línea; mañana, el asistente de cotizaciones. Agregar un suscriptor no cambia al WMS. Y si un suscriptor está caído, el evento **espera en el intermediario** y se entrega cuando vuelva, sin que el productor se entere ni se detenga. Con una consulta cada 4 horas, el inventario de la tienda tiene en promedio dos horas de atraso; con un evento por cada movimiento, tiene segundos.

*Diagrama: **Publicar y suscribirse.** El WMS publica el evento «PedidoDespachado» (PED-2027-148392) en un intermediario de mensajes, en el tema despachos. El intermediario lo guarda y lo reparte a cuatro suscriptores: el ERP emite la factura, el TMS planifica la ruta, el almacén de datos registra el hecho y la tienda en línea baja el inventario. Dos frases explican que el WMS no sabe quién escucha y que, si un suscriptor está caído, el evento espera en el intermediario.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html#08-diagrama-5))

Los eventos no son gratis. Hay que decidir qué eventos se publican y con qué contenido (un **catálogo de eventos**), cómo se garantiza que un mensaje no se pierda ni se procese dos veces (el receptor debe ser **idempotente**: recibir el mismo aviso dos veces no puede duplicar la factura), y cómo se sigue un hecho que pasa por muchos sistemas sin una conversación directa. También cambia lo que se puede prometer: el sistema es **eventualmente consistente** (*eventually consistent*), es decir, los sistemas coinciden después de un instante, no en el mismo. Para un inventario basta; para cobrar una tarjeta, no.

El mercado, a diciembre de 2026, ofrece intermediarios como Apache Kafka, RabbitMQ y los servicios de colas y eventos de los proveedores de nube. Para describir los eventos existen estándares abiertos: **CloudEvents** (formato común del sobre del evento) y **AsyncAPI** (el equivalente de OpenAPI para mensajes). Un caso intermedio son los **webhooks**: el sistema productor llama a una dirección del receptor cuando ocurre algo, sin intermediario; son simples, pero si el receptor está caído y nadie guarda el aviso, el evento se pierde. La mensajería a fondo está en «[Backend y APIs](https://aaramirez.github.io/backend/20-mensajeria.html)» y los webhooks, en su [capítulo sobre llamadas asíncronas](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html).

> **Laboratorio interactivo: ¿Preguntar o avisar?**
>
> Elige cómo se entera la tienda en línea de los 14 cambios de inventario del WMS entre las 06:00 y las 18:00. Con «preguntar», mueve el intervalo de 1 a 240 minutos y mira el retraso contra el número de consultas (muchas vuelven vacías). Con «avisar», marca la caída de la tienda de 10:00 a 12:00 y compara con y sin intermediario de mensajes con cola: sin cola, los avisos de la caída se pierden.
>
> Catorce cambios de inventario del WMS entre las 06:00 y las 18:00 (datos del ejemplo, no medidos). Cada línea une el cambio con el momento en que la tienda en línea lo conoce: cuanto más larga, más tiempo vende con un inventario viejo. Hoy el plan de Alimentos Ejemplo parte de un archivo cada 4 horas (240 minutos). Con la tienda caída, la consulta periódica se entera en la primera consulta después de las 12:00; el evento llega a esa hora solo si hay una cola que lo guarde.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html#08-lab-2

## Plataformas de integración en la nube (iPaaS) y conectores

Una **plataforma de integración como servicio** (*Integration Platform as a Service*, **iPaaS**) es un servicio en la nube que reúne lo que antes costaba un ESB: **conectores** ya hechos para los sistemas más comunes (ERP, CRM, correo, tiendas), un lugar para **diseñar flujos** (de uno a varios pasos, con transformación de datos), **ejecutarlos** sin que la empresa mantenga servidores, **monitorearlos** y guardar un **catálogo**. Un **conector** (*connector*) es una pieza reutilizable que sabe hablar con un sistema concreto: autenticarse, leer, escribir y traducir su formato al de la plataforma. Un sistema, un conector; los flujos los reutilizan.

El mercado de iPaaS, a diciembre de 2026, incluye productos como MuleSoft (Anypoint), Boomi, Workato, SAP Integration Suite, los servicios de integración de Microsoft (Azure Integration Services y Power Automate) y de otros grandes proveedores de nube, y herramientas de automatización más simples (Zapier, n8n) que sirven para casos pequeños. Apache Camel es una biblioteca abierta que permite armar integraciones propias. Son ejemplos públicos, no recomendaciones: lo que se elige depende del número de sistemas, de quién los opera, de la seguridad que se exija y de si ya hay un proveedor de nube principal.

La **iniciativa I02** de la cartera del plan es justamente esa: una capa de integración (iPaaS) con un **catálogo de APIs**. Su inversión es de US$180 mil y su costo recurrente, US$60 mil al año; dura dos trimestres y no depende de ninguna otra. Lo más importante: es la primera pieza de la que cuelgan otras (el reemplazo del WMS, I01; los datos maestros, I03; el ERP en la nube, I06; el portal de pedidos, I09). Con ella, las 31 integraciones se rehacen sobre **13 conectores**, uno por sistema, y las cinco manuales desaparecen. No hay que migrar todas de golpe: se empieza por las que más duelen (la del inventario de la tienda en línea, la corrección manual de pedidos) y las nuevas ya nacen sobre la plataforma.

Una plataforma no resuelve el problema de fondo, que es de dueños y de contratos: si nadie decide quién es dueño del cliente o del inventario, el iPaaS mueve datos desordenados más rápido. Tiene además riesgos: la **dependencia del proveedor** (*vendor lock-in*, los flujos viven en su formato), el costo que crece con el volumen y un nuevo punto único de falla. Por eso la compra de la plataforma va con tres compromisos: el catálogo de APIs y de eventos con dueño, los contratos escritos (OpenAPI, AsyncAPI) y un plan de salida.

## Las integraciones del pedido en Alimentos Ejemplo

Para ver las cinco formas juntas, sigue una vez más el pedido PED-2027-148392, esta vez nombrando el **tipo de integración** de cada paso. El **EDI** es en sí un estándar de integración entre empresas: mensajes con un formato acordado, como UN/EDIFACT (*United Nations Electronic Data Interchange for Administration, Commerce and Transport*, de Naciones Unidas) o ANSI X12 (*American National Standards Institute, Accredited Standards Committee X12*, el estándar de Norteamérica), para que la cadena y el proveedor se entiendan sin conversar. Aquí llega como un servicio de un proveedor de EDI.

*Diagrama: **El pedido PED-2027-148392 por seis sistemas.** Diagrama de secuencia con seis líneas de vida: EDI, ERP, WMS, TMS, almacén de datos y BI (*Business Intelligence*, inteligencia de negocios). ① El EDI entrega el pedido al ERP por API (miércoles 20 de octubre de 2027). ② El ERP envía los pedidos al WMS en un archivo nocturno. ③ El WMS avisa al TMS por API el jueves 21 (bodega Sur). ④ El TMS devuelve la prueba de entrega al ERP por API el viernes 22. ⑤ El ERP emite la factura electrónica. ⑥ El ERP manda un archivo al almacén en la carga de las 02:00. ⑦ El almacén alimenta el tablero por API. Aparte, un correo cambia 10 cajas de salsa por mayonesa y un asistente lo corrige a mano en el ERP.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html#08-diagrama-6))

Ahora se puede decidir con orden. Para cada una de las 31 integraciones, tres preguntas dicen qué forma le conviene:

| Pregunta | Si la respuesta es… | Conviene |
|---|---|---|
| ¿Cuánto atraso aguanta el dato? | Un día (el almacén, los tableros) | Archivo o carga programada |
|  | Minutos o segundos (inventario, estado de un pedido) | API o evento |
| ¿Cuántos sistemas lo necesitan? | Uno | API directa |
|  | Varios | Evento publicado a varios suscriptores |
| ¿El que pide necesita la respuesta ya? | Sí (consultar un crédito, un estado) | API |
|  | No (avisar de un hecho) | Evento |

Con esa tabla, el plan propone cuatro movimientos para las 31 integraciones, sin cambiar todo a la vez:

1. **Eliminar las cinco manuales**, empezando por la digitación de la producción de la planta. La corrección de pedidos que llegan por correo es un caso aparte (parte de ERP–Oficina): debería entrar por el EDI o por el portal de distribuidores de I09.
2. **Pasar a eventos las que necesitan estar al día**: el inventario del WMS hacia la tienda en línea (hoy cada 4 horas), los despachos hacia el TMS y el ERP.
3. **Dejar por archivo las cargas nocturnas al almacén**, que no necesitan ser inmediatas, pero pasándolas a la plataforma para que tengan monitoreo y aviso si fallan.
4. **Dar a cada integración un dueño y un contrato**, con el mismo formato en el catálogo.

**Marcela Bustos**, dueña del EDI y del CRM, y **Federico Lagos**, dueño del WMS, deben firmar los contratos de los que son dueños; **Valeria Saavedra**, dueña del ERP, acepta que su sistema deje de ser el centro de todas las conexiones y pase a ser un conector más. En ese cambio de papeles está lo más difícil del trabajo: los contratos y los dueños dependen de las personas, no solo de la tecnología. El próximo capítulo muestra qué se hace con los datos ya integrados: los sistemas para decidir.

La idea clave: **Integrar es decidir quién es dueño de cada dato y cómo se entera el resto cuando cambia.**

### Pruébate

- **¿Cuántas conexiones punto a punto caben entre 13 sistemas y cuántas hay en Alimentos Ejemplo?**
  Respuesta: Caben 78 (13 × 12 ÷ 2) y hay 31: 14 por archivo nocturno, 12 por API directa y 5 manuales.
- **¿Por qué un cambio en el ERP es un problema en la integración punto a punto y deja de serlo con una capa de integración?**
  Respuesta: Porque el ERP participa en 11 de las 31 conexiones, y cada una hay que revisarla; con una capa solo cambia su conector y los demás sistemas no se enteran.
- **¿Qué defecto tiene la integración por archivo cada 4 horas entre el WMS y la tienda en línea?**
  Respuesta: El retraso: entre un archivo y el siguiente la tienda sigue vendiendo cajas que ya no están. En promedio el dato tiene dos horas de atraso.
- **¿Qué diferencia hay entre consultar una API y recibir un evento?**
  Respuesta: En la API el que necesita el dato pregunta y espera la respuesta (síncrono, y exige que el otro esté disponible); con el evento, el que sabe avisa a un intermediario que reparte el mensaje, sin que el productor sepa quién escucha.
- **¿Qué pasa con un evento si la tienda en línea está caída y no hay intermediario con cola?**
  Respuesta: Se pierde: nadie lo guarda y la tienda queda con un inventario equivocado. Con cola, el evento espera y se entrega cuando vuelve.
- **¿Por qué un iPaaS no resuelve por sí solo el problema de datos distintos en cada sistema?**
  Respuesta: Porque mueve datos más rápido pero no decide quién es dueño de cada uno ni qué significan; sin dueños y contratos, mueve desorden.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **cola de mensajes muertos** (*dead letter queue*) y para qué sirve cuando un mensaje no se puede procesar?
   Pista: busca «dead letter queue explained».
2. ¿Qué diferencia hay entre una **cola** (*queue*) y un **tema** (*topic*) en un intermediario de mensajes?
   Pista: busca «queue vs topic publish subscribe».
3. ¿Qué es el **patrón del estrangulador** (*strangler fig*) para reemplazar un sistema viejo sin apagarlo de un día para otro?
   Pista: busca «strangler fig pattern Fowler».
4. ¿Qué diferencia hay entre **orquestación** y **coreografía** de servicios?
   Pista: busca «orchestration vs choreography microservices».

### Para saber más

- [Enterprise Integration Patterns (Hohpe y Woolf), el catálogo de patrones (inglés)](https://www.enterpriseintegrationpatterns.com/) · referencia
- [Architectural Styles and the Design of Network-based Software Architectures (Fielding, 2000), el capítulo 5 define REST (inglés)](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm) · tesis doctoral
- [Especificación OpenAPI (inglés)](https://spec.openapis.org/oas/latest.html) · estándar
- [CloudEvents, formato común de eventos (inglés)](https://cloudevents.io/) · estándar
- [Apache Kafka: introducción](https://kafka.apache.org/intro) · documentación oficial
