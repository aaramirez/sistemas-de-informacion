---
titulo: "El plan de sistemas de información: de la estrategia a la hoja de ruta"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 17 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/17-plan-de-sistemas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El plan de sistemas de información: de la estrategia a la hoja de ruta

*El martes 14 de diciembre de 2027, Ricardo Sandoval lleva a la junta directiva de Alimentos Ejemplo lo que Ricardo Benavides le pidió el 18 de octubre: qué hay, qué sirve, qué sobra, qué falta y en qué orden se cambia. Son 10 iniciativas, US$1,55 M más 10 % de contingencia y un calendario que nunca tiene más de cuatro frentes abiertos a la vez. Este capítulo arma ese plan paso a paso: del plan estratégico a las necesidades de sistemas, el diagnóstico, la arquitectura objetivo y la brecha, la cartera y su orden, la hoja de ruta con su presupuesto e indicadores, y el seguimiento. Cierra el curso con lo que cada capítulo aportó al plan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/17-plan-de-sistemas.html.

El lunes 18 de octubre de 2027, **Ricardo Benavides**, director general de **Alimentos Ejemplo**, le encargó a **Ricardo Sandoval**, jefe de tecnología de la información (TI, *information technology*), el primer **plan de sistemas de información** de la empresa: «qué hay, qué sirve, qué sobra, qué falta y en qué orden se cambia». Ocho semanas después, el martes 14 de diciembre, Ricardo Sandoval entra a la junta directiva con tres láminas. Detrás de ellas hay 16 capítulos de trabajo: el inventario de 58 aplicaciones, el mapa de capacidades, el comité de tecnología, el costo de las ofertas del **WMS** (*Warehouse Management System*, sistema de gestión de almacenes). Este capítulo junta todo en un plan. Todo el ejemplo es sintético.

Un **plan estratégico de sistemas** (*information systems strategic plan*) es un documento corto que contesta cuatro preguntas: ¿qué necesita el negocio de sus sistemas?, ¿cómo están hoy?, ¿a dónde hay que llegar? y ¿en qué orden, con cuánto dinero y con quién? No es una lista de deseos de TI ni un presupuesto: es la traducción de la estrategia del negocio en pocas iniciativas ordenadas, con dueño y con seguimiento.

## Del plan estratégico del negocio al plan de sistemas (en «Planificación estratégica en América Latina»)

> **Imagínalo así.** Una familia que remodela una casa no empieza por comprar azulejos. Primero decide para qué quiere la casa (más espacio para los hijos, vender en cinco años), después mira qué tiene (una tubería vieja, un techo con goteras), dibuja cómo quiere que quede y recién entonces ordena el trabajo: lo que no puede esperar (el techo), lo que depende de otra cosa (los azulejos no van antes que la tubería) y lo que cabe con un solo maestro y un presupuesto. Un plan de sistemas es esa secuencia, con 58 aplicaciones en lugar de cuartos.

Los sistemas no tienen estrategia propia: ponen en práctica la del negocio. Alimentos Ejemplo tiene un plan estratégico 2027–2031, que se construye en [«Planificación estratégica en América Latina»](https://aaramirez.github.io/planificacion-estrategica/13-del-plan-al-presupuesto.html) (el entorno y las fuerzas de Porter, en [su capítulo 6](https://aaramirez.github.io/planificacion-estrategica/06-entorno-pestel-y-porter.html), y la tecnología que lo sostiene, en [el 15](https://aaramirez.github.io/planificacion-estrategica/15-tecnologia-de-planificacion.html)). Tiene tres prioridades, y cada una le pide algo concreto a los sistemas:

| Prioridad del plan 2027–2031 | Qué le pide a los sistemas | Iniciativas que lo atienden |
|---|---|---|
| **Línea Balance**: productos sin sellos antes de la ley de etiquetado frontal del 1 de julio de 2028 | Datos maestros de producto confiables (ingredientes, nutrientes, versiones de recetas) y una planificación que mueva producción hacia los productos reformulados | I03 (datos maestros), I10 (planificación de ventas y operaciones), I11 (catálogo y capa semántica) |
| **Material −10 %**: de 13,50 a 12,15 dólares por caja, a diciembre de 2027 | Compras con más información y menos horas de comparación; el asistente de cotizaciones funcionando sobre buenos datos | I05 (plataforma de **IA**, *artificial intelligence*, inteligencia artificial), I03 |
| **País vecino**: exportar desde 2029 | Integración por **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) con clientes y transporte nuevos, planificación de la demanda de un mercado más y un **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales) que se decide en 2029 | I02 (integración), I10, y la decisión del ERP en la nube (I06) |

Además de la estrategia hay **obligaciones** que no se discuten, porque tienen fecha: el WMS pierde el soporte del fabricante el 31 de diciembre de 2028, y los servidores del ERP, cuya versión tiene soporte hasta 2030, se renuevan en 2029. Y hay **riesgos**: el simulacro del [capítulo 12](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html) mostró que restaurar el ERP toma 30 horas. Así que cada iniciativa del plan tiene una de cuatro razones, y el plan debe decir cuál: **crecer** (la estrategia lo pide), **cumplir** (hay una fecha o una norma), **proteger** (baja un riesgo) o **simplificar** (libera dinero y atención).

*Diagrama: **De la estrategia al calendario.** Cuatro escalones de arriba abajo, unidos por flechas. Arriba, «Lo que el negocio quiere»: las tres prioridades del plan 2027–2031 (Línea Balance, Material −10 %, País vecino), junto a las obligaciones con fecha (fin del soporte del WMS el 31-12-2028, servidores del ERP en 2029). Segundo escalón, «Lo que necesita de los sistemas»: el mapa de 12 capacidades, con los dos puntos calientes (planificar la demanda y la producción; almacenar y despachar). Tercer escalón, «Lo que se hace»: 14 iniciativas candidatas, de las que entran 10. Cuarto escalón, «Cuándo y con qué»: la hoja de ruta de 2028 a 2030 con capacidad máxima de cuatro iniciativas a la vez. A la derecha, una columna con el seguimiento trimestral que vuelve de abajo hacia arriba.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/17-plan-de-sistemas.html#17-diagrama-1))

La cadena es la del [capítulo 10](https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html): la estrategia pide capacidades, y las capacidades con importancia 5 y madurez 2, los **puntos calientes** (planificar la demanda y la producción, y almacenar y despachar), son donde el dinero rinde más. Por eso el WMS nuevo (I01) y la planificación de ventas y operaciones (I10) están en el plan aunque nadie del negocio las haya pedido con esas palabras.

## El diagnóstico: aplicaciones, datos, procesos, personas y riesgos

El **diagnóstico** (*assessment*) es la foto del punto de partida. No se hace de cero: es el resumen de lo que los capítulos anteriores ya midieron, ordenado en cinco miradas. La tabla es la lámina 1 de Ricardo Sandoval, y cada fila enlaza al capítulo donde se explica.

| Mirada | Lo que se encontró | Capítulo |
|---|---|---|
| **Aplicaciones** | 58 aplicaciones: 13 sistemas núcleo, 11 pilotos de IA, 17 contratadas por las áreas sin pasar por TI y 9 sin dueño de negocio; 3 grupos de duplicados con 7 aplicaciones; 24 hojas de cálculo críticas | [5](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html) |
| **Datos** | El mismo cliente vive en varios sistemas y el **CRM** (*Customer Relationship Management*, gestión de la relación con clientes) cuenta 231.500 «activos» con duplicados; cada dato debería tener un sistema dueño | [7](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html) |
| **Procesos e integración** | 60 procesos; 31 conexiones entre los 13 núcleo (14 por archivo nocturno, 12 por API y 5 manuales), y un cambio en el ERP toca 11 de ellas; el inventario del WMS llega a la tienda en línea cada 4 horas | [6](https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html), [8](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html) |
| **Personas** | Un equipo de TI de 12 personas que opera todo y además debe cambiarlo; 60 usuarios del almacén que tendrán que usar un sistema nuevo; 20 compradores con un asistente | [11](https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html), [14](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html) |
| **Riesgos** | Restaurar el ERP tomó 30 horas (el **RTO**, *Recovery Time Objective*, tiempo objetivo de recuperación) y la copia más reciente puede tener hasta 24 horas (el **RPO**, *Recovery Point Objective*, punto objetivo de recuperación); el WMS pierde el soporte el 31-12-2028; inicio de sesión único (*single sign-on*) en solo el 30 % de las aplicaciones | [12](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html), [13](https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html) |

Y el dinero: el gasto en TI de 2027 es de US$2,4 M, unos 2,4 % de los ingresos. El 78 % (US$1,87 M) se va en **operar** lo que hay y solo el 22 % (US$0,53 M) en **cambiar**. Es el dato que más pesa en el plan: cada dólar que se retira de operar aplicaciones duplicadas o hojas frágiles queda disponible para cambiar, y cada aplicación que se agrega sin retirar otra aumenta el 78 %. Por eso «simplificar» es una razón con el mismo derecho que «crecer».

*Diagrama: **El diagnóstico en una lámina.** Cinco tarjetas en una fila, una por mirada, cada una con su cifra principal. Aplicaciones: 58, de ellas 17 en la sombra y 9 sin dueño. Datos: 231.500 clientes «activos» en el CRM contra una cifra real menor. Integración: 31 conexiones punto a punto entre 13 sistemas, y un cambio en el ERP toca 11. Personas: 12 en TI para operar y cambiar. Riesgos: restaurar el ERP tomó 30 horas, y el WMS pierde el soporte el 31 de diciembre de 2028. Debajo, una barra con el gasto en TI de 2027, US$2,4 M, dividida en 78 % operar y 22 % cambiar.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/17-plan-de-sistemas.html#17-diagrama-2))

Un diagnóstico bien hecho **dice lo que no sabe**. El de Alimentos Ejemplo declara que no mide la calidad de los datos de cada aplicación (eso se hace sistema por sistema, con las reglas de [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/09-calidad-del-dato.html)) y que tampoco sabe aún cuánto cuestan en horas las 5 conexiones manuales. Ambas cosas son tareas de 2028, no excusas para no decidir.

## La arquitectura objetivo y la brecha

La **arquitectura objetivo** (*target architecture*) es la descripción de cómo quiere la empresa que estén sus sistemas en una fecha: las cuatro capas del [capítulo 10](https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html) (negocio, datos, aplicaciones y tecnología) en su estado deseado. La **brecha** (*gap*) es lo que separa ese estado del actual. El método de arquitectura del marco **TOGAF** (*The Open Group Architecture Framework*; el ADM, *Architecture Development Method*, método de desarrollo de la arquitectura) dedica a esto sus fases de **oportunidades y soluciones** (fase E) y de **planificación de la migración** (fase F), y la notación ArchiMate tiene elementos propios para planes: **paquete de trabajo** (*work package*), **meseta** (*plateau*, un estado estable de la arquitectura) y **brecha** (*gap*) ([TOGAF](https://www.opengroup.org/togaf) y [ArchiMate](https://www.opengroup.org/archimate-forum/archimate-overview), de The Open Group).

La clave práctica es **no apuntar a una meta única y lejana, sino a mesetas intermedias**: puntos en que la empresa queda estable aunque el plan se detenga. Alimentos Ejemplo define tres, y cada una resuelve algo que no admite espera:

- **Meseta 1, fin de 2028.** El WMS nuevo funcionando en las tres sedes de despacho, antes del fin de soporte. La capa de integración y el catálogo de APIs, las identidades con inicio de sesión único, y la continuidad (copias inmutables y sitio alterno). Las aplicaciones duplicadas y sin dueño racionalizadas (de 58 a 50), un catálogo de datos en producción y la plataforma de IA compartida (I05), lista para recibir a los pilotos.
- **Meseta 2, fin de 2029.** Datos maestros de cliente y producto en un solo lugar y la planificación de ventas y operaciones en marcha; los pilotos que pasaron el triaje ya usan la plataforma de IA. Es el año de la decisión del ERP en la nube.
- **Meseta 3, primer trimestre de 2030.** Las hojas de cálculo críticas bajan de 24 a 8, porque ya existe el dato maestro y la planificación que las reemplazan.

| Capa | Hoy | Objetivo | Cierra la brecha |
|---|---|---|---|
| Negocio | Planificación de la producción en una hoja de cálculo semanal | Planificación de ventas y operaciones con un solo proceso mensual | I10 |
| Datos | Cliente y producto en varios sistemas; definiciones sueltas | Datos maestros únicos, catálogo y capa semántica | I03, I11 |
| Aplicaciones | 58 aplicaciones; WMS sin soporte; 11 pilotos de IA dispersos; 24 hojas críticas | 50 aplicaciones; WMS en la nube; plataforma de IA compartida; 8 hojas críticas | I12, I01, I05, I04 |
| Integración | 31 conexiones punto a punto | 13 conectores en una capa de integración con catálogo de APIs | I02 |
| Tecnología y seguridad | RTO 30 h y RPO 24 h; inicio de sesión único en el 30 % de las aplicaciones | RTO 8 h y RPO 1 h; inicio de sesión único en el 95 % | I07, I08 |

*Diagrama: **De hoy al objetivo, por mesetas.** Una escalera de cuatro peldaños de izquierda a derecha. «Hoy, 2027»: 58 aplicaciones, 31 integraciones, WMS sin futuro, RTO de 30 horas. «Meseta 1, fin de 2028»: WMS en la nube, capa de integración, identidades, continuidad y plataforma de IA. «Meseta 2, fin de 2029»: datos maestros y planificación de ventas y operaciones, con los pilotos aprobados usando la plataforma de IA. «Meseta 3, primer trimestre de 2030»: 8 hojas críticas. Sobre cada peldaño, las iniciativas que lo construyen (I01, I02, I05, I07, I08, I11, I12; I03, I10; I04). Una nota en el segundo peldaño dice «aquí se decide el ERP en la nube (I06), con los servidores por renovar».* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/17-plan-de-sistemas.html#17-diagrama-3))

La hoja de cálculo de la planificación semanal (`plan_produccion_semanal.xlsx`) es la que I10 reemplaza. Observa lo que la arquitectura objetivo **no** decide: no cambia el ERP. Es una decisión consciente. El ERP funciona y tiene soporte hasta 2030; cambiarlo cuesta US$900.000 de inversión y exige que antes existan los datos maestros y la integración. El plan prepara esas condiciones, y en 2029, cuando haya que renovar los servidores, el comité decide con los datos de [«ERP»](https://aaramirez.github.io/sistemas-erp/15-elegir-un-erp.html) y los de la [nube](https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html) sobre la mesa.

## La cartera de iniciativas y su orden

En el [capítulo 11](https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html) el comité de tecnología recibió 14 iniciativas candidatas y, el 23 de noviembre (DEC-TI-002), las ordenó con los criterios valor 40 %, riesgo 30 % y urgencia 30 %. Pidió a Ricardo Sandoval que armara, con dependencias, capacidad y presupuesto, el plan para la junta. Sumadas, valen US$3,10 M de inversión: el doble de lo que el plan puede absorber. El orden por puntaje puro empieza con I01 (4,6), I08, I07, I10, I02, I14, I05, I03, I06 e I04. El plan **se aparta de él** por tres razones: el puntaje ordena ideas y no planes (I01 es el primero, pero no puede empezar antes que I02, que es el quinto), la capacidad no alcanza para todo (I14 e I06 salen), y el presupuesto no admite los US$3,10 M. El plan se queda con 10, por US$1,55 M, y esa decisión tiene cuatro reglas:

1. **Lo que tiene fecha, primero.** El WMS (I01) tiene el máximo de riesgo y de urgencia (5 y 5), y un fin de soporte inamovible.
2. **Primero lo que otros necesitan.** Una iniciativa que depende de otra no puede empezar antes de que esta termine. La integración (I02) y las identidades (I08) abren el camino a casi todo lo demás.
3. **Lo barato que libera, temprano.** Racionalizar aplicaciones duplicadas (I12) cuesta US$40.000, dura un trimestre y ahorra US$45.000 al año: libera dinero y atención.
4. **Una capacidad finita.** Como máximo 4 iniciativas a la vez.

La regla 4 merece una explicación, porque es la que más gente discute. El equipo de TI tiene 12 personas que además operan los 13 sistemas núcleo. Cada iniciativa necesita un responsable del equipo, un dueño de negocio y tiempo de los usuarios. Abrir más frentes no acelera ninguno: los hace avanzar a todos más lento, y las cosas llegan tarde y a medias. Es lo que la **ley de Little** ([Little's law](https://en.wikipedia.org/wiki/Little%27s_law)) dice de cualquier sistema de trabajo: si la capacidad de terminar es fija, mientras más trabajo en curso, más tarda cada cosa en salir (en [«Investigación de operaciones»](https://aaramirez.github.io/investigacion-de-operaciones/10-teoria-de-colas.html) están las colas). Limitar el trabajo en curso es la forma más barata de terminar antes.

Quedan **cuatro** iniciativas fuera del plan, cada una con su razón y su fecha de vuelta:

| Iniciativa | Inversión | Por qué queda fuera | Cuándo vuelve |
|---|---|---|---|
| I06, ERP en la nube | US$900 mil, más US$150 mil al año | Es más de la mitad de todo el plan y depende de I02 e I03; el ERP tiene soporte hasta 2030 | El comité decide en 2029, cuando hay que renovar los servidores |
| I14, laboratorio de calidad y trazabilidad de lotes (LIMS, *Laboratory Information Management System*, sistema de gestión de información de laboratorio) | US$260 mil | Depende de los datos maestros (I03) y no hay capacidad en 2028 | Vuelve al comité en 2029 |
| I09, portal de pedidos para distribuidores y tiendas | US$250 mil | Urgencia 2 y riesgo 2: el valor es real, pero no hay presión de fecha | Se reevalúa con la capa de integración terminada |
| I13, sistema de personas | US$140 mil | Urgencia 2; depende de las identidades (I08) | Se reevalúa cuando I08 termine |

El orden que sale es un **grafo de dependencias**: las iniciativas sin requisitos (I08, I07, I02, I12, I11) abren; I05 espera a I08; I01 e I03 esperan a I02; I10 e I04 esperan a I03. El laboratorio de más abajo lo deja armar y romper.

*Diagrama: **Quién espera a quién.** Tres columnas de izquierda a derecha. Columna «Sin requisitos»: I08 identidades y accesos, I07 continuidad, I02 capa de integración, I12 racionalizar aplicaciones, I11 catálogo y capa semántica. Columna «Dependen de las anteriores»: I05 plataforma de IA (espera a I08), I01 WMS en la nube (espera a I02) e I03 datos maestros (espera a I02). Columna «Al final»: I10 planificación de ventas y operaciones (espera a I03) e I04 retirar hojas críticas (espera a I03). Flechas de cada requisito a lo que depende de él. Abajo, las cuatro iniciativas que no entran (I06, I14, I09, I13). El color indica la razón de ser de cada iniciativa: crecer, cumplir, proteger o simplificar.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/17-plan-de-sistemas.html#17-diagrama-4))

Un plan no contiene solo proyectos: cada iniciativa tiene un **responsable**. En Alimentos Ejemplo, Ricardo Sandoval propone, y el comité confirma, estos: **Octavio Ruiz** lidera I08 e I07 (identidades y continuidad); **Lorena Vidal**, I02 (integración); **Gabriela Ferreyra**, I03 e I11 (datos); **Federico Lagos**, I01 e I10 (el WMS y la planificación, que son de operaciones); **Valeria Saavedra**, I04 (las hojas críticas son sobre todo de finanzas y comercial); y **Ricardo Sandoval**, I12 e I05. Cuando una iniciativa no tiene dueño de negocio, el plan no la acepta: es la misma regla que el [capítulo 5](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html) aplicó a las aplicaciones.

## La hoja de ruta, el presupuesto y los indicadores del plan

La **hoja de ruta** (*roadmap*) pone las iniciativas en el calendario, respetando las dependencias y la capacidad. La de Alimentos Ejemplo cubre 12 trimestres, de 2028 T1 a 2030 T4:

| Año | Trimestres | Qué pasa |
|---|---|---|
| 2028 | T1 | I08 identidades, I07 continuidad, I02 integración (T1–T2) e I12 racionalizar aplicaciones |
| 2028 | T2 | Siguen I08, I07 e I02; empieza I11, catálogo y capa semántica (T2–T4) |
| 2028 | T3 | I01 WMS en la nube (T3–T4), I05 plataforma de IA (T3–T4), I03 datos maestros (T3 de 2028 a T1 de 2029) e I11 |
| 2028 | T4 | Siguen I01, I05, I03 e I11 |
| 2029 | T1 | Termina I03 |
| 2029 | T2 | Empiezan I10, planificación de ventas y operaciones (T2–T4), e I04, retirar hojas críticas (T2 de 2029 a T1 de 2030) |
| 2030 | T1 | Termina I04 |

*Diagrama: **La hoja de ruta 2028–2030.** Un diagrama de barras (Gantt) con 12 columnas, una por trimestre, de 2028 T1 a 2030 T4, y diez filas, una por iniciativa. Arriba, una fila con el número de iniciativas activas por trimestre: 4, 4, 4, 4, 1, 2, 2, 2, 1, 0, 0, 0, con una línea en el máximo de 4. Las barras: I08, I07, I02 de T1 a T2 de 2028; I12 en T1; I11 de T2 a T4; I01 e I05 de T3 a T4; I03 de T3 de 2028 a T1 de 2029; I10 de T2 a T4 de 2029; I04 de T2 de 2029 a T1 de 2030. Una marca vertical en el 31 de diciembre de 2028, «fin del soporte del WMS viejo».* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/17-plan-de-sistemas.html#17-diagrama-5))

El calendario tiene una propiedad que conviene mirar de frente: **todo 2028 está al máximo**. Los cuatro trimestres tienen las cuatro iniciativas permitidas, y el WMS (que no puede moverse) cae en el tercero y el cuarto. Si una iniciativa de 2028 se atrasa un trimestre, empuja a las que dependen de ella o deja sin cupo a las siguientes. A partir de 2029 T2 solo hay dos a la vez: ahí hay espacio para la decisión del ERP en la nube y para lo que vuelva al comité.

> **Laboratorio interactivo: La hoja de ruta**
>
> Ordena las diez iniciativas en 12 trimestres: cambia el trimestre de inicio de cada una, elige la capacidad (cuántas a la vez) y mira dónde se rompen las dependencias, dónde se pasa la capacidad y cómo cambia el fin del plan, la fecha del WMS y la inversión por año. Compara con el plan del comité, deja que el programa ordene solo y prueba qué pasa si subes la capacidad.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/17-plan-de-sistemas.html#17-lab-1

### El presupuesto

El plan pide **US$1,55 M** de inversión única en tres años, **más 10 % de contingencia** (US$155 mil): **US$1,705 M** en total. La contingencia no se gasta por defecto: la libera el comité de tecnología, con una razón, para una iniciativa en concreto. El costo recurrente nuevo (suscripciones, soporte, licencias) sube a **+US$335 mil al año** al final (ya descuenta los US$45 mil de ahorro anual de I12), y baja los US$60 mil que cuesta hoy el WMS viejo: **+US$275 mil netos**.

Si cada iniciativa gasta parejo en los trimestres que dura (una suposición razonable para un primer plan) y su costo recurrente empieza el trimestre siguiente al fin de cada iniciativa, el dinero se reparte así, en miles de US$:

|  | 2028 | 2029 | 2030 | Total |
|---|---|---|---|---|
| Inversión | 1.106,7 | 420,8 | 22,5 | 1.550,0 |
| Con contingencia de 10 % | 1.217,4 | 462,9 | 24,8 | 1.705,0 |
| Recurrente nuevo, antes de retirar el WMS viejo | 26,3 | 277,5 | 335,0 | 638,8 |
| Recurrente neto | 26,3 | 217,5 | 275,0 | 518,8 |

En las filas de recurrente, el total es lo que se paga en los tres años. El recurrente neto descuenta, desde 2029, los US$60 mil al año del WMS viejo. La tabla muestra lo que la junta debe decidir con los ojos abiertos: **el 71 % de la inversión cae en 2028**, el año en que vence el WMS. Con US$1,2 M para 2028, el presupuesto de «cambiar» de ese año es más del doble que el de 2027 (US$0,53 M). El plan no oculta ese salto: lo pone en la lámina, junto a la pregunta de dónde sale. El presupuesto del plan se lleva al ciclo normal de presupuesto del negocio, como se ve en [«Planificación estratégica»](https://aaramirez.github.io/planificacion-estrategica/13-del-plan-al-presupuesto.html).

### Los indicadores del plan

Un plan sin indicadores es una promesa. Los de este plan son siete, y cada uno mide que algo cambió, no que se gastó:

| Indicador | Hoy | Meta | Lo mueve |
|---|---|---|---|
| Aplicaciones | 58 | 50 | I12 |
| Hojas de cálculo críticas | 24 | 8 | I04 |
| Integraciones punto a punto | 31 | 13 conectores | I02 |
| RTO del ERP (cuánto tarda en volver) | 30 h | 8 h | I07 |
| RPO del ERP (cuántos datos se pierden) | 24 h | 1 h | I07 |
| Aplicaciones con inicio de sesión único | 30 % | 95 % | I08 |
| Uso real del WMS nuevo | — | ≥ 90 % de los movimientos registrados en el sistema | I01 |

*Diagrama: **Siete números que dirán si el plan funciona.** Siete filas con una barra de «hoy» y una de «meta». Aplicaciones, de 58 a 50. Hojas críticas, de 24 a 8. Integraciones punto a punto, de 31 a 13 conectores. RTO del ERP, de 30 a 8 horas. RPO, de 24 a 1 hora. Aplicaciones con inicio de sesión único, de 30 % a 95 %. Uso real del WMS nuevo, con meta de al menos 90 % de los movimientos registrados en el sistema. Una nota indica que el último indicador se mide por movimientos en el sistema y no por licencias.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/17-plan-de-sistemas.html#17-diagrama-6))

El último es el más importante y el más fácil de falsear: lo que se mide no son las licencias ni los inicios de sesión, sino los movimientos que quedan **registrados en el sistema y no en papel**, como se vio en el [capítulo 14](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html).

### El seguimiento

El plan se revisa en dos ritmos. El comité de tecnología (cuarto martes de cada mes) mira el estado de las iniciativas activas, y una vez por trimestre revisa el plan completo: indicadores, presupuesto, riesgos y la pregunta que de verdad importa: ¿esto sigue siendo lo que la empresa necesita? Cada iniciativa activa tiene un **semáforo**: verde si el avance real está a menos de 5 puntos del previsto, amarillo entre 5 y 15 y rojo si la diferencia pasa de 15; y una alerta aparte si el gasto va más de 10 puntos por delante del avance. Con eso, el comité decide una de cuatro cosas: **acelerar**, **mantener**, **pausar** o **cancelar**. Pausar y cancelar no son fracasos: son la razón de tener un plan que se revisa.

> **Laboratorio interactivo: Seguimiento del plan**
>
> Es el cierre del tercer trimestre de 2028 (una simulación). Mira el avance previsto y real, el gasto y el semáforo de cada iniciativa, y decide para las seis que no han terminado (cuatro en curso y dos por empezar): acelerar, mantener, pausar o cancelar. Mira qué pasa con la capacidad, el presupuesto restante, las iniciativas que dependían de ellas y el WMS, que no puede esperar.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/17-plan-de-sistemas.html#17-lab-2

### Práctica (en el navegador): La hoja de ruta de tu área en una hoja de cálculo

Abre una hoja nueva en la herramienta que uses (Excel, LibreOffice Calc o Google Sheets). Escribe estas columnas desde la fila 1: A «ID», B «Iniciativa», C «Inversión (miles de US$)», D «Trimestre de inicio» (un número de 1 a 12, donde 1 es 2028 T1), E «Duración (trimestres)» y F «Fin». Copia las diez iniciativas del plan, así: I08 (110, inicio 1, duración 2), I07 (160, 1, 2), I02 (180, 1, 2), I12 (40, 1, 1), I11 (200, 2, 3), I01 (120, 3, 2), I05 (150, 3, 2), I03 (220, 3, 3), I10 (280, 6, 3) e I04 (90, 6, 4). En F2 escribe `=D2+E2-1` y arrástrala hasta F11.

En las celdas G1 a R1 escribe los números del 1 al 12. En G2 escribe la fórmula de abajo y arrástrala a todo el rango G2:R11 (si tu hoja está en español usa `SI` y `Y`, con punto y coma; si está en inglés, `IF` y `AND`, con coma):

Con la hoja en español:

```
=SI(Y(G$1>=$D2;G$1<=$F2);1;0)
```

Con la hoja en inglés:

```
=IF(AND(G$1>=$D2,G$1<=$F2),1,0)
```

En la fila 12, debajo de cada trimestre, suma la columna (`=SUMA(G2:G11)` o `=SUM(G2:G11)`): es el número de iniciativas activas. En la fila 13 calcula la inversión del trimestre. En una hoja en español:

```
=SUMAPRODUCTO(G2:G11;$C$2:$C$11/$E$2:$E$11)
```

En una hoja en inglés:

```
=SUMPRODUCT(G2:G11,$C$2:$C$11/$E$2:$E$11)
```

Después, en una celda libre, suma todo el rango de la fila 13.

1. Comprueba que la fila 12 da 4, 4, 4, 4, 1, 2, 2, 2, 1, 0, 0, 0 y que la suma de la fila 13 es 1.550.
2. Cambia el inicio de I01 de 3 a 2. ¿Qué pasa en la fila 12? ¿Y qué dependencia se rompe? (I01 depende de I02, que termina en el trimestre 2.)
3. Agrega una columna «Depende de» y una fórmula que marque en rojo (formato condicional) cuando el inicio de una iniciativa sea menor o igual que el fin de la que necesita.
4. Rehaz la tabla para tu propia área con 3 a 5 iniciativas reales y un tope de capacidad que tú definas.

**Qué observar:** con el plan completo, cada trimestre de 2028 llega a 4 iniciativas, el máximo; basta empujar una a un trimestre más temprano para pasar el tope, y la fila 12 lo muestra de inmediato. Observa también que el 71 % de la inversión (1.106,7 de 1.550) cae en los cuatro trimestres de 2028: el calendario y el dinero son la misma historia contada de dos maneras.

> **En la práctica.** Los planes de sistemas se llevan hoy en herramientas de portafolio y de arquitectura. Ejemplos del mercado a diciembre de 2026, sin recomendar ninguno: las que combinan el inventario de aplicaciones con el plan de cambios (como SAP LeanIX), las de gestión de portafolio de proyectos (como Planview o ServiceNow Strategic Portfolio Management), las de producto y hoja de ruta ([Jira Product Discovery](https://www.atlassian.com/software/jira/product-discovery)) y las de modelado en ArchiMate, entre ellas la gratuita y abierta [Archi](https://www.archimatetool.com/). Para el primer plan de una empresa, una hoja de cálculo bien ordenada, como la de la práctica, es suficiente. La herramienta no sustituye lo importante: el inventario al día, el dueño de cada iniciativa y la revisión trimestral.

## El plan de sistemas 2028–2030 de Alimentos Ejemplo

El martes 14 de diciembre, Ricardo Sandoval lleva a la junta directiva el plan en tres láminas, y lo que pide cabe en una frase: **aprobar 10 iniciativas por US$1,55 M, con US$155 mil de contingencia que libera el comité, para el período 2028–2030.**

- **Lámina 1, dónde estamos:** el diagnóstico de cinco miradas, con las 58 aplicaciones, los 31 enlaces, las 24 hojas críticas y el RTO de 30 horas, más el gasto de US$2,4 M con el 78 % en operar.
- **Lámina 2, a dónde vamos:** las tres mesetas y los siete indicadores, de 58 a 50 aplicaciones, de 24 a 8 hojas, de 31 conexiones a 13 conectores, RTO de 8 horas, RPO de 1 hora, inicio de sesión único en el 95 % y WMS usado en al menos el 90 %.
- **Lámina 3, cómo y cuándo:** el calendario con un máximo de 4 a la vez, el presupuesto por año (US$1,2 M en 2028 con contingencia, US$0,46 M en 2029 y US$0,02 M en 2030), el costo recurrente de +US$275 mil netos y lo que queda fuera (I06, I14, I09 e I13) con su fecha de regreso.

Tiene tres riesgos que decir en voz alta. **El primero es el año 2028:** no tiene ningún margen. **El segundo es la fecha del WMS:** I01 depende de I02, y las dos pasan por el equipo de 12 personas que también opera el resto. **El tercero es la adopción:** un WMS nuevo que no se usa (menos del 90 % de los movimientos) no resuelve el riesgo que lo motivó. Ricardo Sandoval los pone en la lámina 3 con su respuesta: un colchón de contingencia, la salida por fases del [capítulo 14](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html) y un indicador de uso real.

Antes de la junta, el plan pasó por el comité de tecnología: como compromete mucho más de US$50.000 al año (el umbral por debajo del cual decide el dueño de negocio), le toca al comité. Ricardo Benavides, que lo preside, convocó una sesión extraordinaria el martes 7 de diciembre, y el comité lo recomendó a la junta como **DEC-TI-003**. Lo que la junta decide es suyo, y este capítulo no lo cuenta por adelantado. Lo que ya existe, decida lo que decida, es el método: el inventario vivo (capítulo 5), el comité de tecnología con su cartera (capítulo 11), un plan que se revisa cada trimestre y reglas escritas para cambiarlo. La sesión ordinaria siguiente del comité es el martes 28 de diciembre de 2027.

### Lo que el curso le dejó al plan

Cada capítulo del curso aportó una pieza. Sin repetirlas, esta tabla dice cuál y dónde terminó en el plan:

| Capítulo | La idea que se llevó al plan | Dónde está en el plan |
|---|---|---|
| [1. Qué es un sistema de información](https://aaramirez.github.io/sistemas-de-informacion/01-que-es-un-sistema-de-informacion.html) | Personas, procesos, datos y tecnología: el programa es una sola pieza | Cada iniciativa tiene dueño, proceso, datos y tecnología |
| [2. Tipos de sistemas](https://aaramirez.github.io/sistemas-de-informacion/02-tipos-de-sistemas.html) | Cada tipo responde a un nivel de decisión | Los huecos del mapa (planificación, laboratorio) |
| [3. Historia](https://aaramirez.github.io/sistemas-de-informacion/03-historia.html) | Las épocas cambian quién usa, cuánto cuesta y cómo se conecta | La nube y la IA como época actual |
| [4. El valor de la información](https://aaramirez.github.io/sistemas-de-informacion/04-el-valor-de-la-informacion.html) | La tecnología sola no crea valor | Procesos y formación dentro de cada iniciativa |
| [5. Mapa de aplicaciones](https://aaramirez.github.io/sistemas-de-informacion/05-mapa-de-aplicaciones.html) | No se puede gobernar lo que no se ve | I12 (58 a 50) e I04 (24 a 8 hojas) |
| [6. Procesos y sistemas](https://aaramirez.github.io/sistemas-de-informacion/06-procesos-y-sistemas.html) | Primero se mejora el proceso; después se automatiza | I10 y la salida de I01 |
| [7. Datos de la empresa](https://aaramirez.github.io/sistemas-de-informacion/07-datos-de-la-empresa.html) | Cada dato tiene un sistema dueño | I03 y I11 |
| [8. Integración](https://aaramirez.github.io/sistemas-de-informacion/08-integracion.html) | Decidir quién es dueño del dato y cómo se entera el resto | I02 (31 a 13 conectores) |
| [9. Sistemas para decidir](https://aaramirez.github.io/sistemas-de-informacion/09-sistemas-para-decidir.html) | Valen por las decisiones que mejoran | Los indicadores del plan y la capa semántica |
| [10. Arquitectura empresarial](https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html) | Conecta lo que el negocio necesita con la tecnología | Los puntos calientes: I10 e I01 |
| [11. Gobierno de TI](https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html) | Decide qué se hace; la gestión, cómo | El comité de tecnología y la cartera |
| [12. Seguridad y continuidad](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html) | Una decisión de negocio sobre qué riesgo se acepta | I07 e I08 |
| [13. Adquirir sistemas](https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html) | Se elige por el costo de toda la vida | I01: suscribir el WMS (US$462,5 mil de valor presente) |
| [14. Implantar y adoptar](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html) | Se termina cuando la gente trabaja distinto | Salida por fases e indicador de uso real |
| [15. Nube y SaaS](https://aaramirez.github.io/sistemas-de-informacion/15-nube-y-saas.html) | Cambia quién opera, no quién responde | La decisión del ERP en la nube, en 2029 |
| [16. IA en los sistemas](https://aaramirez.github.io/sistemas-de-informacion/16-ia-en-los-sistemas.html) | Multiplica lo que ya hay | I05, apoyada en I08 y en los datos de I03 |

La idea clave: **Un plan de sistemas traduce la estrategia en pocas iniciativas ordenadas, con dueño y con seguimiento.**

### Pruébate

- **¿Qué cuatro razones puede tener una iniciativa de un plan de sistemas, y cuál tiene el WMS nuevo (I01)?**
  Respuesta: Crecer, cumplir, proteger o simplificar. El WMS es principalmente cumplir (el fabricante deja de dar soporte el 31 de diciembre de 2028) y también proteger, porque baja el riesgo de operar sin soporte.
- **¿Por qué el plan fija un máximo de 4 iniciativas a la vez?**
  Respuesta: Porque el equipo de 12 personas también opera los 13 sistemas núcleo, y abrir más frentes hace que todos avancen más lento. Limitar el trabajo en curso es la manera más barata de terminar antes.
- **¿Qué iniciativa no puede empezar hasta que termine I02, la capa de integración?**
  Respuesta: I01 (WMS en la nube), I03 (datos maestros) e indirectamente I10 e I04, que esperan a I03. I02 termina en 2028 T2, y las dos primeras empiezan en T3.
- **La inversión del plan es US$1,55 M y la contingencia es del 10 %. ¿Cuánto es el total y quién la libera?**
  Respuesta: US$1,705 M. La contingencia (US$155 mil) la libera el comité de tecnología, con una razón y para una iniciativa en concreto; no se gasta por defecto.
- **¿Qué significan los siete indicadores del plan y cuál es el más fácil de falsear?**
  Respuesta: Miden que algo cambió: aplicaciones, hojas críticas, integraciones, RTO, RPO, inicio de sesión único y uso del WMS. El más fácil de falsear es el uso del WMS si se miden licencias o inicios de sesión en lugar de movimientos registrados en el sistema.
- **¿Por qué el ERP en la nube (I06) queda fuera del plan 2028–2030 y qué pasa con él?**
  Respuesta: Cuesta US$900 mil (más de la mitad del plan), depende de I02 e I03, y el ERP tiene soporte hasta 2030. El comité lo decide en 2029, cuando hay que renovar los servidores.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **diagrama de Gantt** y por qué lo creó Henry Gantt, o antes Karol Adamiecki, para planificar el trabajo?
   Pista: busca «Gantt chart history Adamiecki harmonogram».
2. ¿Qué es la **ruta crítica** (*critical path*) de un proyecto y cómo se calcula con las duraciones y las dependencias?
   Pista: busca «critical path method explained».
3. ¿Qué es un **caso de negocio** (*business case*) y qué partes lleva una solicitud de inversión en tecnología?
   Pista: busca «business case template IT investment».
4. ¿Qué es el **ciclo PDCA** (planificar, hacer, verificar y actuar) y cómo se relaciona con la revisión trimestral de un plan?
   Pista: busca «PDCA cycle Deming».
5. ¿Qué es una **estructura de desglose del trabajo** (EDT, *work breakdown structure*) y para qué sirve al bajar una iniciativa a proyecto?
   Pista: busca «work breakdown structure explained».

### Para saber más

- [TOGAF Standard (The Open Group)](https://www.opengroup.org/togaf) · estándar de arquitectura empresarial, en inglés
- [ArchiMate (The Open Group)](https://www.opengroup.org/archimate-forum/archimate-overview) · lenguaje de modelado de arquitectura, en inglés
- [COBIT (ISACA)](https://www.isaca.org/resources/cobit) · marco de gobierno y gestión de TI, en inglés
- [Little's law (Wikipedia)](https://en.wikipedia.org/wiki/Little%27s_law) · lectura, en inglés
- [Archi: modelado de arquitectura en ArchiMate](https://www.archimatetool.com/) · herramienta gratuita y abierta
- [Planificación estratégica en América Latina: del plan al presupuesto](https://aaramirez.github.io/planificacion-estrategica/13-del-plan-al-presupuesto.html) · capítulo del curso
