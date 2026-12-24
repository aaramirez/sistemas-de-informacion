---
titulo: "La nube y el SaaS: qué cambia para la empresa"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 15 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La nube y el SaaS: qué cambia para la empresa

*Alimentos Ejemplo paga US$46.000 al mes por servicios en la nube y por software como servicio, y Valeria Saavedra, la directora financiera, quiere saber qué se compra, quién responde si algo falla y qué pasa si el proveedor cambia las reglas. Este capítulo explica los modelos de servicio y de despliegue, qué cambia en costos, control, seguridad y dependencia, cómo se gestiona el gasto y qué subió de los sistemas de la empresa a la nube y qué se quedó en casa, con sus razones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html.

El jueves 9 de diciembre de 2027, **Valeria Saavedra**, directora financiera de **Alimentos Ejemplo**, le pide a **Ricardo Sandoval**, jefe de tecnología de la información (*information technology*, TI), veinte minutos antes de la junta del martes. Trae el resumen de la tarjeta corporativa y las facturas de proveedores de tecnología: suma **US$46.000 al mes** en nube y SaaS (*Software as a Service*, software como servicio: aplicaciones que se alquilan ya terminadas), o US$552.000 al año, el 23 % de los US$2,4 millones que la empresa gastó en TI en 2027. «No me preocupa que sea mucho», dice. «Me preocupa no saber qué compramos, quién responde si se cae y qué hacemos si mañana nos suben el precio.»

Son las tres preguntas del capítulo. Como en todo el curso, el ejemplo es **sintético**: la empresa, las personas y las cifras son inventadas para enseñar; los proveedores reales aparecen solo como ejemplos públicos del mercado, a diciembre de 2026, y nunca como recomendación. Los sistemas de Alimentos Ejemplo se nombran sin marca.

## Infraestructura, plataforma y software como servicio

> **Imagínalo así.** Quieres comer pizza. Puedes **hacerla en casa desde cero**: compras la harina, el horno, el gas y la mesa, y haces todo tú. Puedes **comprar una congelada** y hornearla: ya viene armada, pero el horno y el gas son tuyos. Puedes **pedirla a domicilio**: otro la prepara y la cocina, y tú pones la mesa y las bebidas. O puedes **sentarte en un restaurante**: solo llegas y comes. Cuanto más abajo de la lista, menos haces y menos controlas. Los modelos de servicio de la nube son lo mismo con computadoras.

La **nube** (*cloud computing*) es, según la definición del NIST (*National Institute of Standards and Technology*, el Instituto Nacional de Estándares y Tecnología de Estados Unidos, en su publicación SP 800-145 de septiembre de 2011), un modelo para acceder, por la red y cuando se necesite, a un conjunto compartido de recursos de cómputo que se obtienen y se liberan con poco esfuerzo. Esa definición enumera cinco características, y sirven para distinguir una nube de un simple servidor alquilado:

1. **Autoservicio bajo demanda** (*on-demand self-service*): se pide y se obtiene sin llamar a nadie.
2. **Acceso amplio por la red** (*broad network access*): se usa desde cualquier dispositivo con conexión.
3. **Recursos agrupados** (*resource pooling*): el proveedor atiende a muchos clientes con los mismos recursos.
4. **Elasticidad rápida** (*rapid elasticity*): se crece y se achica en minutos.
5. **Servicio medido** (*measured service*): se mide el uso y se paga por lo que se usa.

Sobre esa base hay tres **modelos de servicio** (*service models*), que se distinguen por cuánto del conjunto de capas gestiona el proveedor:

- **IaaS** (*Infrastructure as a Service*, infraestructura como servicio): el proveedor da servidores virtuales, almacenamiento y red. La empresa instala y mantiene el sistema operativo, las bases de datos y las aplicaciones. Ejemplos públicos: Amazon EC2, Azure Virtual Machines y Google Compute Engine.
- **PaaS** (*Platform as a Service*, plataforma como servicio): el proveedor da además el sistema operativo y el entorno donde corre el código (bases de datos administradas, ejecución de aplicaciones). La empresa pone su aplicación y sus datos. Ejemplos: Azure App Service, Google Cloud Run y los servicios administrados de bases de datos.
- **SaaS**: el proveedor da la aplicación terminada, y la empresa la configura y la usa. Ejemplos: Microsoft 365, Google Workspace y Salesforce.

*Diagrama: **Quién gestiona cada capa.** Cuatro columnas (en local, IaaS, PaaS y SaaS) con nueve capas de abajo hacia arriba: centro de datos, servidores y red, virtualización, sistema operativo, plataforma y base de datos, aplicación, configuración y permisos, identidades y accesos, y datos. Las capas que gestiona la empresa van en un color y las del proveedor en otro. En local, todas son de la empresa; en IaaS, el proveedor gestiona las tres de abajo; en PaaS, las cinco de abajo; en SaaS, las seis de abajo. En todas las columnas, las tres capas de arriba (configuración, identidades y datos) siguen siendo de la empresa.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html#15-diagrama-1))

El dibujo tiene una lectura clave: **al subir de modelo, la empresa gestiona menos capas, pero las tres de arriba nunca cambian de dueño**. Los datos, las identidades y los permisos son siempre suyos. En Alimentos Ejemplo, el **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales) local es el caso de la primera columna; el **CRM** (*Customer Relationship Management*, gestión de las relaciones con los clientes), el **TMS** (*Transportation Management System*, sistema de gestión del transporte), el **EDI** (*Electronic Data Interchange*, intercambio electrónico de datos) y la suite de oficina son SaaS; el almacén de datos corre en la nube, sobre servicios administrados (un modelo de plataforma, PaaS). El [capítulo 8 de «DevOps»](https://aaramirez.github.io/devops/08-la-nube.html) explica cómo se opera una nube por dentro.

## Nube pública, privada e híbrida

El NIST define también cuatro **modelos de despliegue** (*deployment models*), que dicen **para quién** es la nube:

- **Nube pública** (*public cloud*): la infraestructura es de un proveedor y la usan muchos clientes a la vez, con aislamiento entre ellos. Es la que las empresas contratan con proveedores como Amazon Web Services (AWS), Microsoft Azure o Google Cloud.
- **Nube privada** (*private cloud*): la infraestructura es de una sola organización, en su centro de datos o en uno alquilado. Tiene las características de la nube (autoservicio, elasticidad), pero la capacidad se compra y se paga de antemano.
- **Nube comunitaria** (*community cloud*): la comparten varias organizaciones con intereses comunes (por ejemplo, un grupo de bancos o de entidades públicas).
- **Nube híbrida** (*hybrid cloud*): una mezcla de dos o más de las anteriores, unidas por tecnología que permite mover datos y aplicaciones entre ellas.

También se habla de **multinube** (*multicloud*): usar a la vez más de un proveedor de nube pública, para evitar depender de uno, para usar el mejor servicio de cada uno o por exigencias de un cliente. No es gratis: cada nube tiene sus herramientas, y operar dos pide dos conjuntos de habilidades.

Alimentos Ejemplo, hoy, es **híbrida** de hecho, aunque nunca se lo propuso: tiene servidores propios en la sala de cómputo de la planta (el ERP, el **WMS** (*Warehouse Management System*, sistema de gestión de almacenes), el punto de venta y el historiador de planta, o *plant historian*, que guarda las lecturas de los sensores de la línea) y nueve servicios en nubes públicas. Lo importante no es la etiqueta, sino saber **qué está dónde y por qué**, que es la última sección del capítulo.

*Diagrama: **Una empresa híbrida.** A la izquierda, un recuadro de «sala de cómputo de la planta» con el ERP, el WMS, el punto de venta y el historiador. A la derecha, un recuadro de «nubes públicas» con el CRM, el TMS, el EDI, la tienda en línea, la app de preventa, el **BI** (*Business Intelligence*, inteligencia de negocios), el almacén de datos, la suite de oficina y la plataforma de **IA** (*artificial intelligence*, inteligencia artificial). En el medio, una línea doble que representa la integración (archivos nocturnos, **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) y conectores) y la conexión a internet, con una nota: si cae internet, la planta y las bodegas que dependen de sistemas locales siguen; las que dependen de la nube se detienen.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html#15-diagrama-2))

## Del gasto de capital al gasto operativo

Hay dos maneras de pagar la tecnología. El **gasto de capital** (*capital expenditure*, **CAPEX**) es una compra grande al principio que se usa durante años: los servidores del ERP, la licencia del WMS actual. Se registra como un activo y se va «gastando» contablemente año a año (la depreciación). El **gasto operativo** (*operating expenditure*, **OPEX**) es un pago periódico por el uso: la cuota mensual del CRM, la factura de la nube. Se registra como gasto en el periodo en que se paga. Mover un sistema a la nube suele ser un paso de CAPEX a OPEX, y las consecuencias son varias:

- **Se paga menos al principio y más cada año.** Es exactamente lo del [capítulo 13](https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html): suscribir el WMS cuesta 120 mil al inicio y 95 mil al año; comprarlo cuesta 280 mil al inicio y 70 mil al año. Quien paga por uso mantiene el flujo de caja ligero, pero no termina de pagar nunca.
- **Se paga por lo que se usa.** Si el consumo baja, la factura baja; si sube, la factura sube sin que nadie apruebe nada. La elasticidad es una ventaja y un riesgo.
- **Cambia quién decide.** Un servidor propio pasaba por el presupuesto de inversión y la aprobación de la junta; una suscripción se activa con una tarjeta y una hoja de pedido. Eso explica por qué existe la TI en la sombra del capítulo 5: 17 de las 58 aplicaciones las contrataron las áreas por su cuenta.
- **La contabilidad lo trata distinto.** Qué costos de una suscripción se registran como gasto y cuáles como activo depende de la norma contable que use la empresa; es una pregunta para Valeria y para su auditor, no para TI.

*Diagrama: **El mismo WMS, dos calendarios de pago.** Barras agrupadas de los años 0 a 5, en miles de US$. Comprar: 280 en el año 0 y 70 cada año; suscribir: 120 en el año 0 y 95 cada año. Una nota indica que a los 5 años suman 630 y 595, y que el pago al inicio de comprar es 2,3 veces el de suscribir. Una segunda nota recuerda que, descontados al 12,0 %, valen 532,3 y 462,5.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html#15-diagrama-3))

Un recordatorio para evitar confusiones: la nube **no es más barata por definición**. Es más barata cuando la demanda es variable (se paga solo lo que se usa), cuando evita comprar capacidad para el pico, cuando el proveedor opera mejor de lo que opera la empresa o cuando acelera un proyecto. Es más cara cuando se deja encendido todo el tiempo lo que se necesita pocas horas, cuando se paga por usuarios que ya no existen o cuando el uso es constante y predecible, un caso en el que un servidor propio bien aprovechado puede salir a menos.

## Responsabilidad compartida, dependencia del proveedor y salida

La frase más repetida sobre seguridad en la nube es la del **modelo de responsabilidad compartida** (*shared responsibility model*): el proveedor es responsable **de** la nube, la empresa es responsable **de lo que pone en** la nube. Las tablas públicas de los grandes proveedores lo muestran capa por capa (hay una de Microsoft y otra de Amazon Web Services, citadas en la práctica de abajo). Lo esencial es que, en todos los modelos de servicio, **la empresa conserva** sus datos, sus cuentas e identidades, la gestión de quién accede a qué y la seguridad de los dispositivos desde donde se conectan.

Eso desmiente la creencia de que «si está en la nube, es problema del proveedor». Muchos incidentes de seguridad en la nube no son fallas de los proveedores, sino configuraciones de los clientes: un depósito de archivos con acceso público, una cuenta de administrador sin segundo factor, un exempleado cuyo acceso nadie retiró. El laboratorio permite probarlo: eliges un modelo y un incidente, y ves quién responde.

> **Laboratorio interactivo: Responsabilidad compartida**
>
> Elige el modelo de servicio (en local, IaaS, PaaS o SaaS) y un incidente. El laboratorio dibuja las nueve capas de la pila, marca cuáles gestiona la empresa y cuáles el proveedor, y la lectura dice quién responde por el incidente elegido. Prueba el incidente «un exempleado conserva acceso» en los cuatro modelos, y después «se incendia el centro de datos».
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html#15-lab-1

La segunda mitad del título de esta sección es la **dependencia del proveedor** (*vendor lock-in*): lo caro y lento que sería irse. Se acumula por varias vías: los **datos** en formatos que solo el proveedor lee, las **integraciones** hechas contra las API propias del proveedor, las **personas** que solo saben su herramienta, los **contratos** con penalidades y, a veces, la **inercia**. Una sola caída del proveedor puede detener a todos sus clientes a la vez, y la concentración de unos pocos proveedores grandes es un riesgo del conjunto de la industria. Para ver cómo se cuentan esos hechos, mira las páginas públicas de estado de los grandes proveedores, que listan los incidentes y su duración.

Cinco medidas reducen el riesgo sin renunciar a la nube:

1. **Elegir con la salida escrita** (capítulo 13): formato abierto de datos, plazo, ayuda y tarifa.
2. **Exportar los datos de forma regular** a un lugar propio y probar que se puede restaurar. Es la iniciativa de continuidad del plan: copias inmutables y un sitio alterno en la nube (I07).
3. **Integrar por una capa** y no por las API de cada proveedor, para que cambiar un sistema toque un conector y no diez (I02, que el [capítulo 8](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html) explica).
4. **Un solo punto de entrada** de identidades, con inicio de sesión único (*single sign-on*) y segundo factor (I08): si un proveedor pierde una contraseña, no pierde la de todos los demás. La meta del plan es pasar del 30 % al 95 % de las aplicaciones con inicio de sesión único.
5. **Un dueño de negocio y uno técnico por cada SaaS**: quien aprueba las altas y bajas de usuarios, y quien revisa los permisos cada trimestre. Las 9 aplicaciones sin dueño de negocio que encontró el inventario son lo contrario.

### Práctica (en el navegador): Lee la tabla de responsabilidad compartida de un proveedor

Abre la página pública [Responsabilidad compartida en la nube (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility), sin registro, solo para leer. Después abre la del [modelo de responsabilidad compartida de AWS](https://aws.amazon.com/compliance/shared-responsibility-model/). Las dos están en inglés; usa la traducción automática del navegador si lo necesitas.

1. En la primera, busca la tabla de responsabilidades por tipo de servicio (en local, IaaS, PaaS y SaaS) y anota qué filas dicen «Cliente» en las cuatro columnas.
2. Anota las filas donde la responsabilidad cambia al pasar de IaaS a SaaS.
3. En la segunda página, busca cómo describe AWS la diferencia entre la seguridad «**de** la nube» y la seguridad «**en** la nube».
4. Compara tus anotaciones con las nueve capas del laboratorio de este capítulo.

**Qué observar:** los datos, la configuración, las identidades y los usuarios siguen siendo del cliente en los cuatro modelos; el sistema operativo pasa al proveedor al llegar a PaaS, y la red y la infraestructura física son del proveedor desde IaaS. Las dos páginas dicen lo mismo con otros nombres. Estos textos cambian con el tiempo: a diciembre de 2026 eran así. Los proveedores aclaran que es una guía y que lo que vale es lo que dice el contrato.

## Datos personales y soberanía de los datos (a fondo en «Protección de datos»)

Mover datos a la nube casi siempre los lleva a otro país, o al menos a un centro de datos que la empresa no ve. De allí salen tres ideas:

- **Residencia de los datos** (*data residency*): en qué país están guardados. Algunos sectores y leyes la exigen.
- **Soberanía de los datos** (*data sovereignty*): qué ley rige a esos datos y qué autoridad puede pedirlos, según dónde estén y de qué país sea el proveedor. Un proveedor extranjero puede estar sujeto a las leyes de su país aunque el centro de datos esté en el de la empresa.
- **Transferencia internacional**: cuando datos personales cruzan fronteras, muchas leyes piden cláusulas, garantías o autorización.

Antes de suscribir un servicio con datos personales (clientes, empleados, contactos de tiendas), conviene responder por escrito cuatro preguntas: ¿dónde se guardan los datos y en qué centros?, ¿quién más los toca (los subencargados)?, ¿qué ley aplica y qué obligaciones nos impone?, y ¿qué pasa con ellos al terminar el contrato? En Alimentos Ejemplo, la nómina vive en el ERP local y los datos personales de empleados no están en una suscripción; el CRM, en cambio, guarda nombres y contactos de las tiendas, y su contrato debe decir dónde y cómo. Las leyes de cada país y sus diferencias están en [«Protección de datos», capítulo 11](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html); aquí basta saber qué preguntar.

## Gestionar el gasto en la nube

La elasticidad tiene un precio: la factura cambia cada mes y nadie la mira. La práctica que se ocupa de esto se llama **FinOps** (de *Financial Operations*, operaciones financieras). La FinOps Foundation, una organización del sector, la define como un marco operativo y una práctica cultural que maximiza el valor de negocio de la tecnología, y que construye responsabilidad financiera compartida entre ingeniería, finanzas y negocio. Su marco de trabajo organiza el trabajo en fases como las tres que siguen, que se repiten: **informar** (*inform*: ver cuánto se gasta y quién), **optimizar** (*optimize*: reducir el desperdicio y mejorar el precio) y **operar** (*operate*: hacerlo un hábito con responsables y metas).

Casi todas las acciones útiles caben en una de esas tres:

- **Informar.** **Etiquetar** (*tag*) cada recurso con el sistema, el área y el dueño al que pertenece; si no hay etiqueta, no se sabe quién paga. Hacer un informe mensual y una alerta por **presupuesto**: un aviso cuando el gasto del mes pasa de cierto umbral.
- **Optimizar.** **Apagar** lo que no se usa fuera de horario (los entornos de prueba y los análisis que solo corren de día). **Ajustar el tamaño** (*rightsizing*): reducir lo que sobra. Pagar con **compromiso de uso** (un contrato por uno o tres años a cambio de un descuento) lo que es constante y predecible, y por demanda lo variable. Revisar las **licencias de SaaS**: las cuentas de gente que ya no está o que nunca entró son plata tirada.
- **Operar.** Un responsable por cada servicio, una revisión mensual con Finanzas, metas de gasto por sistema y un proceso para que las áreas pidan un SaaS nuevo sin pasar por la tarjeta.

La tabla de lo que paga hoy Alimentos Ejemplo, por servicio, es la primera pieza de «informar»:

| Servicio | US$ al mes | Parte del total |
|---|---|---|
| Suite de oficina (correo, chat, archivos) | 8.500 | 18,5 % |
| CRM | 7.200 | 15,7 % |
| Almacén de datos (nube) | 6.800 | 14,8 % |
| TMS | 5.600 | 12,2 % |
| BI | 4.600 | 10,0 % |
| EDI con las cadenas | 4.300 | 9,3 % |
| Tienda en línea | 3.900 | 8,5 % |
| Plataforma de IA | 3.300 | 7,2 % |
| App de preventa | 1.800 | 3,9 % |
| **Total** | **46.000** | **100 %** |

El desglose es ilustrativo, inventado para el ejercicio, pero suma las cifras del inventario: 46.000 al mes y 552.000 al año. De los 3.300 de la plataforma de IA, 2.500 corresponden al asistente de cotizaciones (los US$30.000 al año de costo recurrente de [«Gestión por resultados con IA»](https://aaramirez.github.io/gestion-por-resultados/16-el-piloto-de-90-dias.html)). Cuatro de los nueve servicios, la suite, el CRM, el almacén de datos y el TMS, son el 61 % de la factura.

*Diagrama: **US$46.000 al mes en nube y SaaS, por servicio.** Nueve barras horizontales ordenadas de mayor a menor: suite de oficina 8.500, CRM 7.200, almacén de datos 6.800, TMS 5.600, BI 4.600, EDI 4.300, tienda en línea 3.900, plataforma de IA 3.300 y app de preventa 1.800. Una marca indica que los cuatro primeros suman 28.100, el 61 % del total, y un recuadro recuerda el equivalente anual: US$552.000.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html#15-diagrama-4))

El almacén de datos muestra por qué la factura se mueve: su costo depende de **cuántas horas de cómputo** se usan cada mes. El segundo laboratorio compara su factura con la de un servidor propio equivalente y permite probar el efecto de apagarlo fuera de horario o de reservar capacidad. Los parámetros son **inventados** para ilustrar: el almacén cuesta en promedio 6.800 al mes (2.000 de almacenamiento y 4.800 de cómputo); el servidor propio equivalente, 300.000 de compra repartidos en 60 meses más 2.400 al mes de operación, es decir, 7.400 al mes, y está dimensionado para el pico.

> **Laboratorio interactivo: El gasto en la nube**
>
> Mueve las horas de cómputo de cada mes del año, o elige uno de los tres escenarios (uso parejo, temporada alta, un descuido), y compara la factura anual de la nube con la de un servidor propio que cuesta lo mismo todos los meses. Después prende las medidas de FinOps, apagar fuera de horario y reservar capacidad, y mira cuánto cambian la cuenta.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html#15-lab-2

*Diagrama: **El ciclo de FinOps.** Tres peldaños en círculo: informar, optimizar y operar, con una flecha que cierra el ciclo. Debajo de cada uno, las acciones de Alimentos Ejemplo: etiquetar cada servicio con su dueño y publicar la tabla de gasto mensual (informar); apagar fuera de horario los entornos del almacén de datos, revisar las licencias sin uso y reservar lo constante (optimizar); y revisión mensual con Valeria, un dueño por servicio y un trámite para pedir SaaS nuevos (operar). En el centro, el indicador: gasto mensual por sistema contra su meta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html#15-diagrama-5))

### Práctica (en el navegador): Arma la tabla de gasto en nube de tu empresa (o la de Alimentos Ejemplo)

Usa tu hoja de cálculo (Excel, LibreOffice Calc o Google Sheets). Vas a hacer la primera pieza de «informar».

1. En A1 escribe «Servicio», en B1 «US$ al mes», en C1 «US$ al año» y en D1 «Parte del total». Escribe los nueve servicios de la tabla del capítulo y sus valores mensuales.
2. En C2 calcula el año y cópialo hacia abajo:

```
=B2*12
```

3. En B11 suma el total mensual y en D2 la parte de cada servicio (con un `$` fija la celda del total; copia hacia abajo):

```
=SUMA(B2:B10)
```

```
=B2/$B$11
```

4. Ordena la tabla de mayor a menor gasto y suma los cuatro primeros.
5. Para tu propia empresa: anota los cinco servicios en la nube o SaaS que conozcas, su costo mensual aproximado y quién responde por cada uno. Si no tienes el dato, anota «no sé»: es un hallazgo.

**Qué observar:** el total debe dar 46.000 al mes y 552.000 al año, y los cuatro primeros servicios suman 28.100 (61,1 %). Al armar tu propia tabla, la columna «quién responde» es la que más vacíos tendrá: eso es lo que una práctica de FinOps busca arreglar primero. Si tu hoja está en inglés, usa `SUM`.

## Qué subió a la nube Alimentos Ejemplo y qué no

Con las cuatro ideas anteriores (modelos de servicio, costos, responsabilidad, gasto), el mapa de Alimentos Ejemplo se lee mejor. Lo que está en la nube, con su dueño de negocio: la suite de oficina (Ricardo Sandoval), el CRM, el EDI, la tienda en línea y la app de preventa (Marcela Bustos), el TMS (Federico Lagos), el BI (Camila Rojas; lo opera Tomás Quintero), el almacén de datos (Gabriela Ferreyra) y la plataforma de IA del asistente de cotizaciones (Sebastián Prieto en el resultado; Ricardo Sandoval, el producto). Lo que se queda en servidores propios, y por qué:

| Sistema | Dónde corre | Por qué |
|---|---|---|
| ERP | Local, sala de cómputo de la planta | Es el corazón de las finanzas, la facturación y la nómina; su versión tiene soporte hasta 2030 y los servidores se renuevan en 2029. Mover un ERP es un proyecto grande: es la iniciativa I06 y el comité decide en 2029 |
| WMS | Local hasta 2028 | Fin de soporte el 31-12-2028; el reemplazo es una suscripción (capítulo 13) |
| Punto de venta | Local | Las dos tiendas de fábrica deben seguir vendiendo aunque caiga internet |
| Sensores e historiador de planta | Local | Por **latencia** (decisiones en milisegundos sobre la línea de envasado) y porque la planta debe seguir produciendo si se cae internet |

Hay cuatro criterios detrás de esas decisiones, que valen para cualquier empresa: la **latencia** (qué tan cerca debe estar el sistema de lo que controla), la **autonomía** (si el negocio debe seguir operando sin conexión), el **ciclo de vida** (se mueve un sistema cuando toca renovarlo, no antes) y la **regulación** (qué datos pueden salir y adónde). Ninguno dice «todo a la nube» ni «nada a la nube»: es una decisión por sistema.

*Diagrama: **Qué está dónde en Alimentos Ejemplo, a diciembre de 2027.** Dos zonas. A la izquierda, «Servidores propios» con el ERP (soporte hasta 2030, servidores a renovar en 2029), el WMS (hasta 2028), el punto de venta (dos tiendas de fábrica) y el historiador de planta (latencia y autonomía). A la derecha, «Nube y SaaS» con la suite de oficina, el CRM, el TMS, el EDI, la tienda en línea, la app de preventa, el BI, el almacén de datos y la plataforma de IA, con US$46.000 al mes. Una flecha punteada del WMS indica el paso a SaaS en 2028 y otra del ERP, con un signo de interrogación, la decisión de 2029.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html#15-diagrama-6))

La foto va a cambiar. Con el WMS suscrito en 2028, la factura de nube y SaaS crece unos US$6.700 al mes (los 80 mil de suscripción repartidos en doce meses), hasta unos US$52.700 mensuales. Si el comité decide en 2029 el ERP en la nube, la cartera estima 150 mil al año de costo recurrente, otros 12.500 al mes aproximadamente. Los sistemas nuevos entran, además, al inicio de sesión único (I08), a la capa de integración (I02) y al catálogo de datos (I11), de modo que cada SaaS nuevo se conecta a las mismas tres piezas y no es un islote más. La idea que cierra el capítulo es la del subtítulo de la responsabilidad: **la nube cambia quién opera la tecnología, no quién responde por la información.**

> **Un caso real.** Un patrón que se repite en muchas empresas, contado de forma genérica: un equipo crea una cuenta en un proveedor de nube para una prueba de tres semanas, la deja encendida y se olvida. Seis meses después, Finanzas pregunta por una línea nueva en la tarjeta corporativa, y nadie sabe de quién es ni qué contiene. Las empresas que lo resolvieron adoptaron tres hábitos: etiquetar todo con su dueño, poner alertas de presupuesto por cuenta y exigir que cualquier servicio nuevo con datos de clientes pase por una revisión corta de TI y de seguridad antes de activarse. La lección es que el control de la nube no se logra prohibiendo, sino haciendo visible quién gasta qué.

La idea clave: **La nube cambia quién opera la tecnología, no quién responde por la información.**

### Pruébate

- **¿Cuáles son las cinco características esenciales de la nube según el NIST?**
  Respuesta: Autoservicio bajo demanda, acceso amplio por la red, recursos agrupados, elasticidad rápida y servicio medido.
- **La empresa suscribe un CRM como SaaS. ¿Quién responde por los permisos de los usuarios y por los datos?**
  Respuesta: La empresa, siempre: en todos los modelos de servicio conserva sus datos, sus cuentas e identidades, la configuración y los permisos. El proveedor responde por la aplicación, la plataforma y la infraestructura.
- **¿Por qué mover el ERP a la nube no se decide ahora sino en 2029?**
  Respuesta: Porque se mueve un sistema cuando toca renovarlo: el soporte de su versión llega hasta 2030 y los servidores se renuevan en 2029. Moverlo antes sería pagar dos veces.
- **Un servidor propio cuesta 7.400 al mes. La nube cuesta 6.800 al mes en diez meses y 9.200 en dos de temporada alta. ¿Cuál conviene?**
  Respuesta: Depende del año: con 10 meses a 6.800 y 2 a 9.200 la nube suma 86.400 contra 88.800 del servidor, casi empate. Apagar fuera de horario o reservar capacidad es lo que inclina la balanza.
- **¿Qué tres fases usa el capítulo para el ciclo de FinOps?**
  Respuesta: Informar (ver cuánto se gasta y quién), optimizar (reducir desperdicio y mejorar el precio) y operar (hacerlo un hábito, con responsables y metas).
- **¿Por qué se dice que la nube no es «más barata por definición»?**
  Respuesta: Porque es más barata cuando la demanda es variable o evita comprar capacidad para el pico, y más cara si se deja encendido lo que se necesita pocas horas o si el uso es constante y predecible.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **acuerdo de procesamiento de datos** (*data processing agreement*) y qué cláusulas mínimas debe tener con un proveedor de SaaS?
   Pista: busca «data processing agreement checklist».
2. ¿Qué dijo el Tribunal de Justicia de la Unión Europea sobre las transferencias de datos a Estados Unidos (el caso **Schrems II**, 2020) y qué enseña a una empresa latinoamericana con datos en un proveedor estadounidense?
   Pista: busca «Schrems II decision international data transfers explained».
3. ¿Qué significa **nube soberana** (*sovereign cloud*) y qué ofrecen hoy los proveedores con ese nombre?
   Pista: busca «sovereign cloud offering definition».
4. ¿Qué pasa con lo que se pagó por un **compromiso de uso** (*savings plan* o *reserved instance*) si el uso baja por debajo de lo comprometido?
   Pista: busca «commitment unused savings plan what happens».
5. ¿Qué es la **computación en el borde** (*edge computing*) y cuándo conviene?
   Pista: busca «edge computing definition when to use».

### Para saber más

- [NIST SP 800-145: la definición de computación en la nube (inglés)](https://csrc.nist.gov/pubs/sp/800/145/final) · referencia
- [Responsabilidad compartida en la nube (Microsoft Learn, inglés)](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility) · referencia
- [Modelo de responsabilidad compartida de AWS (inglés)](https://aws.amazon.com/compliance/shared-responsibility-model/) · referencia
- [Marco de FinOps (FinOps Foundation, inglés)](https://www.finops.org/framework/) · referencia
- [DevOps, capítulo 8: la nube](https://aaramirez.github.io/devops/08-la-nube.html) · curso
