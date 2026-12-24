---
titulo: "Gobierno de TI: COBIT, ITIL, ISO/IEC 38500 y la cartera de proyectos"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 11 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Gobierno de TI: COBIT, ITIL, ISO/IEC 38500 y la cartera de proyectos

*El martes 23 de noviembre de 2027 se reúne por primera vez el comité de tecnología de Alimentos Ejemplo. Hasta ahora, quién decidía qué en tecnología dependía de quién gritara primero: 17 aplicaciones contratadas sin pasar por TI, catorce ideas de proyecto y ningún criterio común para ordenarlas. Este capítulo explica la diferencia entre gobernar y gestionar, tres marcos de referencia (ISO/IEC 38500, COBIT e ITIL), los derechos de decisión y cómo se prioriza una cartera de proyectos, hasta el orden de las catorce iniciativas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html.

Es el lunes 22 de noviembre de 2027, y **Ricardo Sandoval** prepara la reunión de mañana. Es el secretario de un comité que todavía no ha sesionado, y del que depende el plan de sistemas que **Ricardo Benavides** le encargó el 18 de octubre. Tiene sobre la mesa tres cosas que no tenía hace un mes: el [inventario de 58 aplicaciones](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html), el [mapa de capacidades de Lorena Vidal](https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html) con dos puntos calientes y una cifra que sale del simulacro del jueves 18 («un día sin ERP», el sistema de planificación de recursos empresariales o *Enterprise Resource Planning*, que cuenta el [capítulo 12](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html)). Y tiene también un problema de fondo: en esta empresa nadie ha dicho nunca quién decide qué en tecnología. Personas contrató por su cuenta una herramienta de selección y otras áreas hicieron lo mismo con las suyas; el director general aprueba proyectos cuando alguien le insiste; TI (*Information Technology*, tecnología de la información) resuelve lo urgente. De ahí vinieron las 17 aplicaciones sin TI, las 9 sin dueño y la lista de 14 ideas de proyecto, que sumadas piden US$3,1 millones. El comité nace para ordenar eso. Todo el ejemplo es sintético: la empresa, las personas y las cifras son ficticias.

## Gobierno y gestión: dirigir y controlar o planificar y ejecutar

La palabra «gobierno» se usa mucho y mal. Para entenderla, distingue dos preguntas que se hacen en dos lugares distintos de la empresa:

- **¿Qué debe hacer TI, por qué y con qué reglas?** Es una pregunta del **gobierno de TI** (*IT governance*): la contesta quien tiene la autoridad y responde por los resultados, en Alimentos Ejemplo el director general con su equipo directivo.
- **¿Cómo lo hacemos bien, esta semana?** Es una pregunta de la **gestión de TI** (*IT management*): la contesta quien planifica, construye, opera y mide los sistemas, aquí Ricardo Sandoval y su equipo de 12 personas con los proveedores.

> **Imagínalo así.** Un edificio de oficinas. Los copropietarios, en asamblea, deciden cuánto se gasta en el ascensor nuevo, cuánto se cobra de administración y qué reglas rigen. El administrador contrata al técnico del ascensor, cobra, repara y avisa cuando algo falla. Si los copropietarios se meten a decidir con qué tornillo se arregla la puerta, el edificio se paraliza; si el administrador decide solo que el ascensor se cambia, el dinero no es suyo. El gobierno de TI es la asamblea; la gestión de TI, el administrador.

Los dos marcos más usados lo dicen casi igual. La norma **ISO/IEC 38500**, de la ISO (*International Organization for Standardization*) y la IEC (*International Electrotechnical Commission*), define el gobierno con tres verbos, que se repiten en círculo: **evaluar** (*evaluate*) la situación y las propuestas, **dirigir** (*direct*) con políticas y planes, y **monitorear** (*monitor*) el desempeño y el cumplimiento. **COBIT 2019**, de ISACA (*Information Systems Audit and Control Association*), separa en su estructura los objetivos de **gobierno** (el dominio de evaluar, dirigir y monitorear) de los de **gestión** (alinear y planificar, construir, entregar y monitorear). Una tabla resume la diferencia:

|  | Gobierno de TI | Gestión de TI |
|---|---|---|
| Pregunta | ¿Qué, por qué y con qué reglas? | ¿Cómo, con qué y cuándo? |
| Quién | Dirección general y comité de tecnología | Jefe de TI y su equipo |
| Verbos | Evaluar, dirigir, monitorear | Planificar, construir, operar, medir |
| Resultado | Decisiones, políticas, prioridades, responsabilidades | Sistemas funcionando, proyectos entregados, servicios atendidos |
| Ejemplo | «El WMS (*Warehouse Management System*, sistema de gestión de almacenes) se reemplaza antes de 2029» | «El proyecto del WMS tiene 60 usuarios y se hace por fases» |

*Diagrama: **Gobierno arriba, gestión abajo.** Un círculo de tres flechas en la parte de arriba (evaluar, dirigir y monitorear, de ISO/IEC 38500) y debajo, en una franja, los cuatro verbos de la gestión (planificar, construir, operar y medir). Una flecha de «dirigir» baja del gobierno a la gestión con el mensaje «políticas, planes, presupuesto» y una de «monitorear» sube con «informes, indicadores, riesgos». A los lados, ejemplos de Alimentos Ejemplo: el comité evalúa la cartera de iniciativas; el equipo de TI planifica y construye cada proyecto.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html#11-diagrama-1))

Un error muy común es creer que gobierno es «más control». No lo es: es **claridad de decisión**. Un buen gobierno de TI se nota cuando las decisiones caras (qué comprar, qué reemplazar, qué riesgo se acepta) las toman las personas correctas, con la información correcta y en el momento correcto, y las decisiones pequeñas no suben a un comité.

## ISO/IEC 38500: los principios del gobierno de TI

La **ISO/IEC 38500** (*Governance of IT for the organization*) es la norma internacional de gobierno de TI. Nació de la norma australiana AS 8015 y la publicó la ISO por primera vez en 2008. Está pensada para quienes dirigen la empresa (la junta y la alta gerencia), no para técnicos; es una **guía**, no una norma certificable. La edición que se cita aquí es la de **2015** (la anterior es de 2008); es posible que haya una revisión posterior, así que confirma en el catálogo de la ISO cuál es la vigente. El texto completo es de pago, pero el resumen de la edición de 2015 está en la [página del comité que la mantiene](https://committee.iso.org/sites/jtc1sc40/home/projects/wg-1/published-wg1/content-left-area/list-of-publications/isoiec-385002015.html).

Las ediciones anteriores, la de 2008 y la de 2015, la organizaban en **seis principios**, que siguen siendo la manera más clara de enseñar la idea. Cada uno es una pregunta que la dirección debe poder contestar:

| Principio | La pregunta de la dirección | Cómo se ve en Alimentos Ejemplo |
|---|---|---|
| **Responsabilidad** (*responsibility*) | ¿Todos entienden quién responde por qué? | 9 de las 58 aplicaciones no tienen dueño de negocio |
| **Estrategia** (*strategy*) | ¿Los planes de TI sirven a la estrategia de la empresa? | ¿Las iniciativas sirven a la Línea Balance, al Material −10 % o a País vecino? |
| **Adquisición** (*acquisition*) | ¿Se compra por buenas razones, con análisis y equilibrio entre beneficios, riesgos y costos? | 17 aplicaciones contratadas por las áreas sin pasar por TI |
| **Desempeño** (*performance*) | ¿TI da el servicio que el negocio necesita? | En el simulacro, restaurar el ERP tomó 30 horas |
| **Conformidad** (*conformance*) | ¿Se cumplen las leyes y las políticas internas? | Datos personales de clientes en hojas y pilotos de IA (*Artificial Intelligence*, inteligencia artificial) |
| **Comportamiento humano** (*human behaviour*) | ¿Se respetan las personas y la cultura al decidir? | Un WMS nuevo que la gente de la bodega no usa de verdad |

Fíjate en que ningún principio habla de tecnología: hablan de responsabilidades, de decisiones y de personas. Por eso la norma es útil para un gerente que no es técnico. Con esos seis principios, el director general puede hacer una auditoría casera en media hora: ¿puede decir quién es el dueño de cada sistema?, ¿puede decir por qué se compró el último?, ¿sabe qué pasa si el ERP se cae un día entero? Si alguna respuesta es «no sé», ahí empieza el trabajo del comité.

## COBIT: objetivos de gobierno y de gestión

**COBIT** (*Control Objectives for Information and Related Technologies*, objetivos de control para la información y la tecnología relacionada) es el marco de **ISACA**, una asociación internacional de profesionales de auditoría y gobierno de sistemas. La versión vigente es **COBIT 2019**, publicada a finales de 2018; la [página oficial](https://www.isaca.org/resources/cobit) tiene el resumen. Mientras ISO/IEC 38500 da seis principios, COBIT da un **catálogo**: 40 **objetivos de gobierno y de gestión** (*governance and management objectives*), cada uno con sus prácticas, métricas, entradas, salidas y responsables.

Los 40 objetivos se agrupan en cinco dominios, con una sigla de tres letras:

- **EDM** (*Evaluate, Direct and Monitor*, evaluar, dirigir y monitorear): los **5 objetivos de gobierno**. Incluyen el marco de gobierno, la entrega de beneficios, la optimización del riesgo, la de los recursos y el compromiso de las partes interesadas.
- **APO** (*Align, Plan and Organize*, alinear, planificar y organizar): 14 objetivos de gestión, entre ellos estrategia, arquitectura empresarial, cartera, presupuesto y costos, proveedores, riesgo, seguridad y datos.
- **BAI** (*Build, Acquire and Implement*, construir, adquirir e implementar): 11 objetivos, como programas y proyectos, definición de requisitos, cambio organizacional, aceptación y puesta en producción.
- **DSS** (*Deliver, Service and Support*, entregar, dar servicio y soporte): 6 objetivos, como operaciones, solicitudes e incidentes, problemas, continuidad y servicios de seguridad.
- **MEA** (*Monitor, Evaluate and Assess*, monitorear, evaluar y valorar): 4 objetivos de medición, control interno y cumplimiento.

COBIT 2019 agrega una idea que lo vuelve práctico: **no hay que hacer los 40**. El marco trae **factores de diseño** (tamaño de la empresa, estrategia, apetito de riesgo, importancia de la tecnología, entre otros) para elegir cuáles importan en cada caso, y una cascada de metas que va de la meta de la empresa («ser el proveedor más confiable del supermercado») a la meta de TI («servicios de TI disponibles y confiables») y de ahí a los objetivos que la sostienen. Una empresa de 12 personas de TI no necesita 40 procesos; necesita escoger los diez que hoy le duelen.

*Diagrama: **Los 40 objetivos de COBIT 2019 y dónde viven en este curso.** Arriba, una franja ancha de gobierno: EDM, 5 objetivos. Debajo, cuatro columnas de gestión: APO con 14 objetivos (alinear, planificar, organizar), BAI con 11 (construir, adquirir, implementar), DSS con 6 (entregar y dar soporte) y MEA con 4 (monitorear y evaluar). En cada columna se marcan, con el número del capítulo, los objetivos que este curso trata: arquitectura (APO03, capítulo 10), cartera (APO05, capítulo 11), seguridad y continuidad (APO13, DSS04 y DSS05, capítulo 12), proveedores (APO10, capítulo 13), cambio organizacional (BAI05, capítulo 14) y datos (APO14, «Ciclo de vida del dato»). Además se marcan los programas (BAI01, capítulo 17), las soluciones (BAI03, capítulo 13), los incidentes (DSS02, capítulo 11), el desempeño (MEA01, capítulo 11) y el cumplimiento (MEA03, capítulo 12).* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html#11-diagrama-2))

La tabla que sigue es un mapa de bolsillo: algunos objetivos de COBIT 2019 con el capítulo del curso donde se tratan. Es una guía de lectura, no una equivalencia oficial.

| Objetivo de COBIT 2019 | Tema | Dónde en el curso |
|---|---|---|
| EDM02 Beneficios | Entregar el valor prometido | [Cap. 4](https://aaramirez.github.io/sistemas-de-informacion/04-el-valor-de-la-informacion.html) y «Gestión por resultados con IA» |
| EDM03 Riesgo | Optimizar el riesgo | Cap. 12 |
| APO03 Arquitectura empresarial | Capas, capacidades, brechas | Cap. 10 |
| APO05 Cartera (en COBIT, portafolio) | Qué iniciativas se financian | Este capítulo y el cap. 17 |
| APO10 Proveedores | Elegir y gestionar proveedores | Cap. 13 |
| APO13 Seguridad | Gestión de la seguridad | Cap. 12 |
| DSS05 Servicios de seguridad | Controles y accesos en la operación | Cap. 12 |
| APO14 Datos | Gestión de los datos | [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/) |
| BAI01 Programas y proyectos | Gestionar los programas | Cap. 17 |
| BAI03 Soluciones | Identificar y construir soluciones | Cap. 13 |
| BAI05 Cambio organizacional | Que la gente use lo nuevo | Cap. 14 |
| DSS02 Solicitudes e incidentes | Atender a los usuarios | Siguiente sección (ITIL) |
| DSS04 Continuidad | Recuperarse de un desastre | Cap. 12 |
| MEA01 Desempeño | Medir y evaluar el servicio | Siguiente sección (ITIL y los SLA) |
| MEA03 Cumplimiento | Cumplir leyes y normas | Cap. 12 |

## ITIL 4 y la gestión de servicios de TI

COBIT dice qué objetivos tener; **ITIL** (*Information Technology Infrastructure Library*, biblioteca de infraestructura de tecnología de la información) describe cómo se **gestiona el servicio** que TI le entrega al resto de la empresa. Se nombra así a la **gestión de servicios de TI** (*IT Service Management*, ITSM). Nació en los años ochenta en el gobierno británico; su cuarta versión, **ITIL 4**, salió en 2019 de manos de AXELOS y hoy la mantiene **PeopleCert** (la [página oficial de ITIL](https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1) trae la información vigente).

Un **servicio** (*service*), para ITIL, es una forma de entregarle valor al cliente sin que este tenga que manejar los costos y los riesgos de producirlo: «correo de la empresa», «cierre contable», «mesa de ayuda». El centro de ITIL 4 es el **sistema de valor del servicio** (*service value system*, SVS), con cinco componentes:

- **Principios rectores** (*guiding principles*): siete frases de sentido común, como «enfócate en el valor», «empieza donde estás», «avanza iterativamente con retroalimentación», «piensa y trabaja de manera integral», «mantenlo simple y práctico» y «optimiza y automatiza».
- **Gobierno** (*governance*): la dirección, que ITIL toma de marcos como los anteriores.
- **Cadena de valor del servicio** (*service value chain*): seis actividades que se combinan de muchas maneras: **planificar**, **mejorar**, **comprometer** (*engage*, con los usuarios y clientes), **diseñar y hacer la transición**, **obtener o construir**, y **entregar y dar soporte**.
- **Prácticas** (*practices*): 34 conjuntos de recursos y competencias, desde «gestión de incidentes» y «habilitación de cambios» hasta «gestión de proveedores» y «mesa de servicio».
- **Mejora continua** (*continual improvement*), que atraviesa todo.

ITIL 4 mira cada servicio desde **cuatro dimensiones**: organizaciones y personas, información y tecnología, socios y proveedores, y flujos de valor y procesos. Un servicio que solo cuida la tecnología falla por las otras tres.

*Diagrama: **La cadena de valor del servicio de ITIL 4.** A la izquierda, la «demanda» (una oportunidad o una necesidad del usuario) entra a seis recuadros: comprometer, planificar, mejorar, diseñar y hacer la transición, obtener o construir, y entregar y dar soporte. A la derecha sale el «valor». Un ejemplo recorre el camino: la solicitud de un comprador para entrar al sistema del asistente de cotizaciones entra por «comprometer», se ve en «planificar», se resuelve en «entregar y dar soporte» y se revisa en «mejorar». Debajo, una nota de que las actividades no van en orden fijo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html#11-diagrama-3))

Para un gerente de otra área, lo que importa de ITIL es que convierte quejas en proceso. «Internet no sirve» deja de ser una llamada de enojo y pasa a ser un **incidente** (*incident*, una interrupción del servicio que hay que restablecer), con un responsable, una prioridad y un tiempo objetivo. Si el mismo incidente aparece cinco veces, se abre un **problema** (*problem*, la causa raíz de uno o varios incidentes). Y un cambio en el ERP se gestiona como una **habilitación de cambios** (*change enablement*): se evalúa el riesgo, se aprueba según el tipo (estándar, normal o de emergencia) y se programa fuera de los cierres contables. Esa disciplina es la que permite medir un **acuerdo de nivel de servicio** (*Service Level Agreement*, SLA): «las solicitudes de acceso se atienden en un día hábil; la caída del ERP se atiende en 30 minutos».

> **En la práctica.** El ITSM se lleva con una **herramienta de gestión de servicios**: registra solicitudes, incidentes y cambios y mide los tiempos. A diciembre de 2026, ejemplos del mercado: **ServiceNow**, **Jira Service Management**, **Freshservice** y **GLPI** (de código abierto). El **cartera de proyectos** se gestiona en herramientas de gestión de cartera o de portafolio (como **Planview** o los módulos de portafolio de ServiceNow y de Jira) o, mucho más a menudo de lo que se admite, en una hoja de cálculo. El resultado importa más que el producto: un solo registro de lo que se pide, quién lo pidió, en qué estado está y quién aprobó cada paso.

## Los derechos de decisión: quién decide qué en tecnología

El estudio más citado sobre este tema es el de **Peter Weill** y **Jeanne Ross**, del MIT Sloan Center for Information Systems Research, quienes en su libro *IT Governance: How Top Performers Manage IT Decision Rights for Superior Results* (2004) compararon más de 250 empresas. Su conclusión es que una buena gobernanza de TI se reconoce por **quién tiene el derecho de decidir** y quién solo da su opinión (el [centro de investigación MIT CISR](https://cisr.mit.edu/) publica sus resultados). Para eso separan **cinco decisiones** de TI:

1. **Principios de TI**: qué se espera de TI y cómo se usa en el negocio.
2. **Arquitectura de TI**: las reglas de datos, aplicaciones e integración (la arquitectura del [capítulo 10](https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html)).
3. **Infraestructura de TI**: los servicios compartidos (redes, servidores, nube, seguridad).
4. **Necesidades de aplicaciones de negocio**: qué necesita cada área de un sistema.
5. **Inversión y priorización de TI**: cuánto se invierte y en qué.

Y **seis arquetipos** de quién decide, desde el más centralizado hasta el más disperso:

| Arquetipo | Quién decide |
|---|---|
| **Monarquía de negocio** | El director general o un grupo de directivos |
| **Monarquía de TI** | Los jefes de TI |
| **Federal** | Los directivos de las áreas con el centro |
| **Dúo** (*duopoly*) | TI y un área de negocio, juntos |
| **Feudal** | Cada área decide por su cuenta |
| **Anarquía** | Cada persona o grupo pequeño decide lo que quiere |

Lo importante no es copiar un arquetipo: lo que aprendieron es que cada decisión tiene un decisor natural. Los **principios** y la **inversión** piden a la dirección y a todos los directivos (federal o monarquía de negocio): son decisiones de dinero y de estrategia, y no se delegan a TI. La **infraestructura** y la **arquitectura** piden a TI, con principios claros desde arriba: no tiene sentido que cada área elija su red o su manera de integrar. Las **necesidades de aplicaciones** piden al dueño del negocio, con TI de asesor, porque solo el área sabe qué necesita. Y todas piden **un decisor y no uno por cada área**: el feudalismo y la anarquía producen justo lo que hay en Alimentos Ejemplo hoy, las 17 aplicaciones, los 3 grupos de duplicados y las 31 integraciones.

> **Laboratorio interactivo: Derechos de decisión: quién decide cada asunto de TI**
>
> Para cada uno de los seis asuntos de TI de Alimentos Ejemplo, elige quién decide: el comité de tecnología, el director general, el jefe de TI, el dueño de negocio o cada área por su cuenta. El laboratorio marca los choques de cada elección y cuenta los totales. Empieza con «Cómo es hoy» para ver los problemas, y con «Propuesta del comité» para ver el arreglo. Después prueba una combinación propia: ¿qué pasa si el jefe de TI decide también las inversiones?
>
> Cada asunto se califica de 0 (sin choque), 1 (fricción) o 2 (choque): el máximo es 12. Las calificaciones son una guía de enseñanza, basada en los arquetipos de Weill y Ross, no una medición. Todo sintético.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html#11-lab-1

*Diagrama: **Quién decide y quién aporta, según la propuesta del comité.** Una matriz de seis filas (principios de TI, arquitectura y datos, infraestructura y seguridad, necesidades de aplicaciones, inversión y prioridades, y contratar una aplicación nueva) por cuatro columnas (comité de tecnología, director general, jefe de TI y dueño de negocio). Las celdas marcan «decide» en verde y «aporta» en azul; las vacías no participan. Hay un solo «decide» por fila, salvo en la última, donde depende del monto: el dueño decide por debajo de US$50.000 al año y el comité por encima.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html#11-diagrama-4))

## La cartera de proyectos y el comité de tecnología

Una **cartera de proyectos** (*project portfolio*) es el conjunto de proyectos e iniciativas que una empresa tiene en marcha o ha propuesto, gestionado **como un conjunto** y no uno por uno. La diferencia importa. Un proyecto se pregunta si está bien hecho; una cartera, si son los proyectos correctos. El *Project Management Institute* tiene un estándar propio para la gestión de carteras (*portfolio management*), y su idea central es la misma: elegir, priorizar y balancear lo que se hace según la estrategia.

¿Por qué hace falta? Porque el dinero y la gente son limitados, y las ideas, casi siempre más de las que caben. En Alimentos Ejemplo el presupuesto de «cambiar» (lo que no es operar) es de unos **US$0,53 M al año**, el 22 % del gasto en TI de 2027 (US$2,4 M, de los cuales el 78 % se va en operar). En tres años son unos US$1,6 M. La cartera que sale del inventario, del mapa de capacidades y de los hechos del año suma, como se ve abajo, **US$3,1 M de inversión**: casi el doble. Algo tiene que esperar, y hay que decidir qué con un criterio.

| ID | Iniciativa | Inversión (miles de US$) | Recurrente por año | Valor | Riesgo si no se hace | Urgencia | Depende de | Trimestres |
|---|---|---|---|---|---|---|---|---|
| I01 | Reemplazar el WMS por uno en la nube | 120 | 95 | 4 | 5 | 5 | I02 | 2 |
| I02 | Capa de integración (iPaaS, *Integration Platform as a Service*) y catálogo de APIs (*Application Programming Interface*, interfaz de programación de aplicaciones) | 180 | 60 | 4 | 3 | 4 | — | 2 |
| I03 | Datos maestros de cliente y producto | 220 | 30 | 4 | 3 | 3 | I02 | 3 |
| I04 | Retirar hojas de cálculo críticas (24 → 8) | 90 | 0 | 3 | 4 | 3 | I03 | 4 |
| I05 | Plataforma de IA compartida | 150 | 40 | 4 | 2 | 4 | I08 | 2 |
| I06 | ERP en la nube | 900 | 150 | 4 | 4 | 2 | I02, I03 | 6 |
| I07 | Continuidad: copias inmutables y sitio alterno en la nube | 160 | 35 | 3 | 5 | 4 | — | 2 |
| I08 | Identidades y accesos: inicio de sesión único y segundo factor | 110 | 25 | 3 | 5 | 5 | — | 2 |
| I09 | Portal de pedidos para distribuidores y tiendas | 250 | 40 | 4 | 2 | 2 | I02 | 3 |
| I10 | Planificación de ventas y operaciones (S&OP, *Sales and Operations Planning*) | 280 | 50 | 5 | 3 | 3 | I03 | 3 |
| I11 | Catálogo de datos y capa semántica | 200 | 45 | 3 | 2 | 3 | — | 3 |
| I12 | Racionalizar aplicaciones duplicadas (58 → 50) | 40 | −45 (ahorro) | 2 | 2 | 3 | — | 1 |
| I13 | Sistema de personas (selección, desempeño, formación) | 140 | 35 | 3 | 2 | 2 | I08 | 2 |
| I14 | Laboratorio de calidad y trazabilidad de lotes (LIMS, *Laboratory Information Management System*) | 260 | 40 | 4 | 4 | 3 | I03 | 3 |

(El WMS de I01 sale en 120 de inversión y 95 de recurrente porque es una suscripción: casi todo el costo es anual, como se verá en el [capítulo 13](https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html).) La lectura de las columnas: **valor** (1 a 5) es cuánto aporta a las prioridades del plan 2027–2031, medido con la lógica de beneficios del curso [«Gestión por resultados con IA»](https://aaramirez.github.io/gestion-por-resultados/12-beneficios-comprobados.html), que es la dueña de ese cálculo; **riesgo si no se hace** (1 a 5), cuánto duele no hacerla (el WMS pierde soporte; un ataque encuentra una sola copia); y **urgencia** (1 a 5), cuánto cuesta esperar un año. La suma de las tres, ponderada con valor 40 %, riesgo 30 % y urgencia 30 % (pesos que el comité aprobará como DEC-TI-002), es el **puntaje**.

Hay muchas maneras de priorizar. La **puntuación ponderada** (*weighted scoring*) del párrafo anterior es la más usada en empresas medianas porque es transparente: todos ven los criterios y los pesos, y se pueden discutir. Otras:

- **Valor contra esfuerzo**, en una matriz de dos ejes: lo de mucho valor y poco esfuerzo primero (las «victorias rápidas»).
- **Costo del retraso dividido por el tamaño** (*Weighted Shortest Job First*, WSJF), del marco ágil SAFe: se hace primero lo que pierde más dinero por cada semana que se espera y se tarda menos en hacer. Es la idea de la urgencia, en fórmula.
- **MoSCoW** (obligatorio, debería, podría, no ahora): útil para recortar el alcance de un proyecto más que para ordenar una cartera.

Ninguna técnica reemplaza el juicio: ordenan la conversación y evitan que gane quien habla más fuerte. Y todas tropiezan con lo mismo: el puntaje ordena **ideas**, no **planes**. Un plan además respeta las **dependencias** (no se pueden hacer los datos maestros antes de la capa de integración que mueve los datos), la **capacidad** (el equipo de TI y los proveedores no aguantan catorce proyectos a la vez) y el **presupuesto**. Por eso el comité ordena y el plan, del capítulo 17, calendariza.

> **Laboratorio interactivo: Prioriza la cartera: valor, riesgo y urgencia**
>
> Mueve los tres pesos y mira cómo se reordenan las 14 iniciativas de Alimentos Ejemplo. Al empezar ves el puntaje puro, el del comité. Si activas «Respetar dependencias», una iniciativa no puede quedar delante de aquello de lo que depende. Con el deslizador de presupuesto, mira qué iniciativas caben en la línea de corte y cuáles quedan adentro sin su prerrequisito. Prueba poner todo el peso en el valor: ¿qué iniciativa sube? Y después todo en urgencia.
>
> Puntaje = (valor × peso del valor + riesgo × peso del riesgo + urgencia × peso de la urgencia) ÷ suma de pesos, de 1 a 5. Desempate: más urgencia y después menos inversión. Verde: dentro de la línea de corte; naranja: dentro pero sin su prerrequisito. Datos sintéticos de Alimentos Ejemplo; el plan con capacidad y calendario es del capítulo 17.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html#11-lab-2

*Diagrama: **Del inventario a la lista priorizada.** Un embudo de izquierda a derecha con cuatro fuentes que alimentan la cartera (el inventario de 58 aplicaciones, el mapa de capacidades, los hechos del año como el fin de soporte del WMS y el simulacro, y los pedidos de las áreas), la cartera de 14 iniciativas por US$3,1 M, el filtro de tres criterios (valor 40 %, riesgo 30 % y urgencia 30 %) y la lista ordenada. Debajo, tres cuadros dicen lo que el puntaje no ve y el plan sí: las dependencias, la capacidad de cuatro iniciativas a la vez y el presupuesto. Una flecha indica «esto es el capítulo 17».* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html#11-diagrama-5))

## El comité de tecnología de Alimentos Ejemplo

El martes 23 de noviembre de 2027 a las 8:30, en la sala de juntas, se instala el **comité de tecnología** (*technology committee*, un comité de gobierno de TI). Lo preside **Ricardo Benavides**; Ricardo Sandoval es su secretario y prepara las sesiones. Son miembros **Valeria Saavedra** (finanzas y dueña de negocio del ERP), **Federico Lagos** (operaciones, dueño del WMS y del TMS, *Transportation Management System*), **Marcela Bustos** (comercial, dueña del CRM, *Customer Relationship Management*, y del EDI, *Electronic Data Interchange*) y **Gabriela Ferreyra** (datos); asisten como invitados, según el tema, **Sebastián Prieto**, **Julieta Olmedo**, **Octavio Ruiz** (seguridad) y **Lorena Vidal**. No es un comité de técnicos: es el equipo directivo mirando la tecnología.

Su reglamento, de una página, se aprueba esa mañana:

- **Para qué existe:** decidir la inversión y la prioridad de TI, fijar los principios y las reglas de contratación, y recibir los informes de riesgo y de servicio.
- **Cuándo:** el **cuarto martes de cada mes**, una hora y media, con los documentos enviados tres días hábiles antes. Una sesión sin documentos previos se pospone.
- **Qué decide y qué no:** decide lo que cuesta, lo que cambia procesos de varias áreas o lo que acepta un riesgo alto. No decide qué versión de qué base de datos (es de TI) ni qué necesita una sola área (es del dueño de negocio): los derechos de decisión del laboratorio 1.
- **Cómo queda registrado:** cada decisión tiene un código (**DEC-TI-001**, **DEC-TI-002**…), un responsable, una fecha y su razón. El registro lo lleva el secretario.
- **A quién rinde cuentas:** a la junta directiva. El plan de sistemas se lleva a la junta del martes 14 de diciembre de 2027.
- **Relación con el gobierno del dato:** el comité de gobierno del dato, que preside Valeria y de que habla [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/07-roles-y-politicas.html), decide definiciones y calidad; el comité de tecnología, plataformas y dinero. Gabriela se sienta en los dos.

La primera sesión tiene cinco puntos. (1) **Reglamento y derechos de decisión**, con la matriz del laboratorio: se aprueba como **DEC-TI-001**, con una mejora que pide Marcela, que la contratación de menos de US$50.000 al año no espere al comité pero se informe cada mes. (2) **El inventario**: 58 aplicaciones, 24 hojas críticas, 9 sin dueño; el comité asigna un dueño de negocio a cada una de las 9 en la sesión de diciembre. (3) **El simulacro**: Octavio presenta que restaurar el ERP tomó 30 horas contra una necesidad de pocas; el detalle está en el capítulo 12, y a Valeria le sirve para poner cifra al riesgo. (4) **La cartera**: Ricardo Sandoval presenta las 14 iniciativas con el puntaje del laboratorio 2. (5) **Próximos pasos**.

En el punto 4 hay una discusión que vale la pena contar. El ranking pone primero al WMS, con 4,6 puntos; segundo, identidades y accesos, con 4,2; tercero, continuidad, con 3,9; cuarto, S&OP, con 3,8. Federico objeta que el WMS no puede empezar primero, porque depende de la capa de integración que está en quinto lugar. Valeria pregunta por el ERP en la nube (I06): puntaje 3,4, la mayor inversión (US$900 mil) y una de las urgencias más bajas; el ERP tiene soporte hasta 2030 y los servidores se renuevan en 2029, y propone decidirlo cuando haya que renovar los servidores, no antes. Marcela pide el portal de distribuidores (I09) y se lo anotan para después. Nadie discute los criterios, y esa es la señal de que el comité funciona: se discute **el orden**, con los mismos números a la vista.

El comité aprueba como **DEC-TI-002** los criterios (valor 40 %, riesgo 30 %, urgencia 30 %) y el orden de las catorce iniciativas, y le pide a Ricardo Sandoval que arme, con dependencias, capacidad y presupuesto, el plan 2028–2030 para la junta del 14 de diciembre. La segunda sesión será el martes 28 de diciembre, ya con el plan aprobado por la junta. Nada se ha comprado ni empezado: lo que cambió es que ahora hay quien decide, por qué y con qué criterio.

### Práctica (en el navegador): Prioriza seis iniciativas en una hoja de cálculo con pesos

Usa la hoja de cálculo que tengas: Excel, LibreOffice Calc o Google Sheets, por ejemplo. Vas a repetir en pequeño el laboratorio 2 y a ver cómo cambia el orden cuando cambian los pesos.

1. En la fila 1 escribe los encabezados `ID`, `Iniciativa`, `Valor`, `Riesgo`, `Urgencia`, `Puntaje`. En las celdas H1, H2 y H3 escribe los pesos `0,4`, `0,3` y `0,3` (usa coma o punto según tu hoja).
2. Escribe seis filas con los datos de la tabla de la cartera: `I01` WMS (4, 5, 5); `I02` Integración (4, 3, 4); `I07` Continuidad (3, 5, 4); `I08` Identidades (3, 5, 5); `I10` S&OP (5, 3, 3); `I12` Duplicadas (2, 2, 3).
3. En la celda F2 escribe `=C2*$H$1+D2*$H$2+E2*$H$3` y arrástrala hacia abajo.
4. Ordena las filas por la columna F, de mayor a menor. Anota el orden.
5. Cambia los pesos a `1`, `0` y `0` (todo en valor) y reordena. Después `0`, `0` y `1` (todo en urgencia). Anota los órdenes.
6. Agrega al final una columna `Tu área`: tres iniciativas de tu propia área, con tus notas, y colócalas entre las seis.

**Qué observar:** con los pesos 0,4, 0,3 y 0,3 el orden es I01 (4,6), I08 (4,2), I07 (3,9), I10 (3,8), I02 (3,7) e I12 (2,3). Con todo el peso en valor, I10 (S&OP) pasa a primer lugar; con todo en urgencia, empatan I01 e I08. Observa lo que **no** cambia: I12, la más barata y la que ahorra, queda siempre al final de la lista (con todo el peso en urgencia, empatada con I10), y eso es un aviso de que el puntaje no mide el costo ni el ahorro. Fíjate también en cuántas iniciativas cambian de lugar entre un criterio y otro: cuantas más cambian, más importa acordar los pesos **antes** de ver el resultado.

## Para cerrar: gobernar es poder decir que no

El primer comité de Alimentos Ejemplo no resolvió ningún problema técnico. Hizo algo menos vistoso y más difícil: puso nombre a quién decide cada cosa, fijó un criterio para ordenar lo que no cabe y dejó un registro. La cartera ordenada es la materia prima del plan de sistemas, que cuenta el capítulo 17 con sus dependencias, su capacidad y su calendario. Antes, el comité mira un dato que no puede esperar: el jueves 18 se probó qué pasa si el ERP se cae un día. Ese es el capítulo 12.

La idea clave: **El gobierno de TI decide qué se hace y por qué; la gestión decide cómo se hace.**

### Pruébate

- **¿Qué diferencia hay entre gobierno y gestión de TI? Da un ejemplo de cada uno.**
  Respuesta: El gobierno decide qué se hace, por qué y con qué reglas (evaluar, dirigir, monitorear), por ejemplo «el WMS se reemplaza antes de 2029»; la gestión decide cómo se hace (planificar, construir, operar, medir), por ejemplo cómo se ejecuta el proyecto del WMS.
- **¿Cuáles son los tres verbos del modelo de ISO/IEC 38500?**
  Respuesta: Evaluar, dirigir y monitorear.
- **COBIT 2019 tiene 40 objetivos. ¿Hay que implantarlos todos?**
  Respuesta: No. El marco incluye factores de diseño para escoger los que importan según el tamaño, la estrategia y el riesgo de cada empresa.
- **Un usuario llama porque «Internet no sirve» y dos horas después sigue igual. ¿Cómo lo llama ITIL y qué se abre si pasa cinco veces?**
  Respuesta: Es un incidente (una interrupción del servicio que hay que restablecer); si se repite, se abre un problema, que busca la causa raíz.
- **En el esquema de Weill y Ross, ¿por qué la decisión de inversión no debería quedar en manos de TI?**
  Respuesta: Porque es una decisión de dinero y de estrategia: TI no ve las prioridades de todas las áreas, y una monarquía de TI produce proyectos que el negocio no pidió.
- **Una iniciativa tiene el puntaje más alto pero depende de otra que está en el quinto lugar. ¿Qué hace el plan?**
  Respuesta: Respeta la dependencia: hace primero la que depende, aunque tenga menos puntaje. El puntaje ordena las ideas; el plan además considera dependencias, capacidad y presupuesto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **RACI** (responsable, quien rinde cuentas, consultado e informado) y en qué se diferencia de la matriz de «decide y aporta» de este capítulo?
   Pista: busca «RACI matrix responsible accountable consulted informed».
2. ¿Qué es el **COSO** y por qué los auditores lo mencionan junto a COBIT?
   Pista: busca «COSO internal control framework COBIT relation».
3. ¿Qué dice la **ley Sarbanes-Oxley** sobre los sistemas de información y por qué hizo famoso a COBIT?
   Pista: busca «Sarbanes-Oxley section 404 IT controls COBIT».
4. ¿Cómo se estima el **costo del retraso** de un proyecto cuando nadie sabe cuánto se pierde por semana de espera?
   Pista: busca «cost of delay Don Reinertsen».
5. ¿Qué es la **cartera de productos** frente a la cartera de proyectos, y por qué muchas empresas pasan de gestionar proyectos a gestionar productos?
   Pista: busca «project to product shift».

### Para saber más

- [ISACA: COBIT](https://www.isaca.org/resources/cobit) · página oficial del marco
- [PeopleCert: ITIL 4](https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1) · página oficial de ITIL
- [ISO/IEC 38500 (comité JTC 1/SC 40)](https://committee.iso.org/sites/jtc1sc40/home/projects/wg-1/published-wg1/content-left-area/list-of-publications/isoiec-385002015.html) · página del comité que publica la norma
- [MIT CISR (Center for Information Systems Research)](https://cisr.mit.edu/) · centro de investigación de Weill y Ross
- [Scaled Agile: WSJF](https://scaledagile.com/blog/wsjf/) · lectura
