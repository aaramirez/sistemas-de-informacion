---
titulo: "Implantar y adoptar: por qué fracasan los sistemas y cómo se evita"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 14 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Implantar y adoptar: por qué fracasan los sistemas y cómo se evita

*Elegir el WMS fue la parte fácil. Ahora Ricardo Sandoval y Federico Lagos tienen que lograr que 60 personas, operarios con lectores de mano, supervisores y jefes de tres bodegas, trabajen distinto: la bodega Norte el 7 de agosto de 2028 y el centro de distribución Centro y la bodega Sur el 2 de octubre. Este capítulo cuenta por qué fracasan las implantaciones (con casos públicos), qué dice el modelo de aceptación de la tecnología, cómo se gestiona el cambio, qué estrategias de salida en vivo existen y cómo se mide que el sistema se usa de verdad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html.

Es el lunes 6 de diciembre de 2027. **Ricardo Sandoval**, jefe de TI (tecnología de la información, *Information Technology*) de **Alimentos Ejemplo**, tiene la recomendación del [capítulo 13](https://aaramirez.github.io/sistemas-de-informacion/13-adquirir-sistemas.html) en limpio: suscribir el WMS (*Warehouse Management System*, sistema de gestión de almacenes) de Almacena Nube. Antes de llevarla a la junta del martes 14, **Federico Lagos**, director de operaciones y dueño del WMS, le hace una pregunta que no tiene que ver con el precio: «Mis operarios llevan trece años anotando en la hoja de preparación lo que el sistema les pide después. Si el sistema nuevo es el mejor del mundo y no lo usan, ¿qué compramos?».

Tiene razón. Un sistema no empieza a valer cuando se instala, sino cuando cambia cómo trabaja la gente. Como en todo el curso, el ejemplo es **sintético**: la empresa, las personas, los proveedores y las cifras del WMS son inventados para enseñar. Los casos de fracaso que siguen sí son públicos, y cada uno trae su fuente.

## Por qué fracasan las implantaciones: casos públicos y causas comunes

> **Imagínalo así.** Una mudanza. Comprar la casa nueva es la parte que se celebra, pero la mudanza decide si se vive bien en ella: qué se lleva, en qué orden, con qué ayuda, qué día y qué pasa si el camión llega tarde. Hay quien se muda de un día para otro con todo en cajas sin rotular, y quien se muda un cuarto a la vez. Con un sistema de información, la compra es el contrato y la mudanza es la implantación; los fracasos casi siempre ocurren en la mudanza.

Tres casos públicos, contados solo con lo que dicen sus fuentes:

- **Hershey, 1999.** La empresa de dulces de Estados Unidos puso en marcha en **julio de 1999** un sistema de unos **US$112 millones** que combinaba productos de SAP, Siebel y Manugistics. Los problemas para procesar pedidos coincidieron con la época en que llegan los de Halloween: se esperaba no poder entregar unos US$100 millones en dulces, y las ganancias del tercer trimestre de 1999 bajaron cerca de un **19 %**. Según el análisis de la revista *CIO*, el sistema no era el problema principal: el «único fallo real» fue el **momento** de encenderlo. Fuentes: [Computerworld, 2 de febrero de 2000](https://www.computerworld.com/article/1377294/it-woes-contribute-to-hershey-sales-profits-decline.html) y [CIO](https://www.cio.com/article/270245/supply-chain-management-supply-chain-hershey-s-bittersweet-lesson.html).
- **Lidl, 2018.** La cadena de supermercados alemana detuvo un proyecto de gestión de mercancías basado en SAP que llevaba años en marcha. La prensa especializada estimó el gasto en unos **€500 millones**, cifra que ni Lidl ni SAP confirmaron, y citó una nota interna, según se informó, en la cual los objetivos originales no se podían lograr sin gastar más de lo que la empresa quería. Fuente: [Consultancy.uk](https://www.consultancy.uk/news/18243/lidl-cancels-sap-introduction-having-sunk-500-million-into-it).
- **El programa de TI del servicio de salud inglés (NPfIT, *National Programme for IT*), 2002 a 2011.** Buscaba dar a todo paciente un registro clínico electrónico. En 2011 la Oficina Nacional de Auditoría británica (NAO, *National Audit Office*) informó que se habían gastado **£2.700 millones** en sistemas de registros y que faltaban £4.300 millones; en la región Norte, Midlands y Este, solo cuatro de 97 sistemas se habían entregado a los hospitales en siete años, y el Departamento de Salud cambió de enfoque: dejar de reemplazar todo y construir sobre los sistemas existentes. Fuente: [informe de la NAO, mayo de 2011](https://www.nao.org.uk/reports/the-national-programme-for-it-in-the-nhs-an-update-on-the-delivery-of-detailed-care-records-systems/).

Los casos son muy distintos, pero los estudios y los informes de auditoría repiten las mismas **causas comunes**, que sirven como lista de revisión:

1. **Alcance y dueño difusos.** Un proyecto «de TI» sin un dueño de negocio que responda por el resultado y frene el crecimiento del alcance.
2. **Subestimar el cambio en las personas.** Se presupuesta la licencia y no las semanas de formación ni el apoyo en el puesto de trabajo.
3. **Datos sucios que se migran tal cual.** El sistema nuevo hereda los duplicados y los errores del viejo (lo explica [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/11-datos-maestros.html)).
4. **Un mal momento o un salto sin plan B.** Encender en la temporada de mayor demanda, o de golpe, sin poder volver atrás.
5. **Declarar la victoria al encender.** Se cierra el proyecto cuando el sistema «está en producción», sin medir si se usa ni si dio el resultado.

*Diagrama: **Tres casos públicos y las cinco causas.** A la izquierda, tres tarjetas con el caso, el año y la cifra de su fuente: Hershey (1999, sistema de US$112 millones, ganancias del trimestre −19 %, el momento de la puesta en marcha), Lidl (2018, proyecto detenido, gasto estimado en €500 millones no confirmado, objetivos que no cabían en el presupuesto) y NPfIT (2011, £2.700 millones gastados, cuatro de 97 sistemas entregados en una región, cambio de enfoque). A la derecha, las cinco causas comunes como lista de revisión. Líneas de cada caso apuntan a la causa que más ilustra: Hershey al momento, Lidl al alcance y al costo sin dueño que lo frene, y NPfIT al cambio en las personas y a la escala.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html#14-diagrama-1))

La lista tiene una lectura práctica para Alimentos Ejemplo: cada causa será una pregunta en la revisión de preparación de la salida en vivo, y varias ya tienen respuesta en el plan (el dueño es Federico; el momento será agosto y octubre, no noviembre ni diciembre; los datos de productos y ubicaciones se limpian antes de migrar). Las implantaciones de ERP (*Enterprise Resource Planning*, planificación de recursos empresariales) y de CRM (*Customer Relationship Management*, gestión de clientes) tienen sus propias particularidades, que explican [«ERP», capítulo 16](https://aaramirez.github.io/sistemas-erp/16-implantar-y-migrar.html) y [«CRM», capítulo 20](https://aaramirez.github.io/sistemas-crm/20-permisos-implantacion-y-migracion.html).

## El modelo de aceptación de la tecnología: utilidad y facilidad percibidas

¿Por qué una persona usa un sistema que nadie la obliga a usar, o lo esquiva cuando puede? En 1989, Fred Davis, investigador de sistemas de información, publicó en la revista *MIS Quarterly* el **modelo de aceptación de la tecnología** (*Technology Acceptance Model*, **TAM**). Su idea es sencilla: el uso depende de dos creencias.

- La **utilidad percibida** (*perceived usefulness*): «¿creo que este sistema me ayuda a hacer mejor mi trabajo?».
- La **facilidad de uso percibida** (*perceived ease of use*): «¿creo que aprender y usar este sistema me costará poco esfuerzo?».

Estas dos creencias forman una **actitud** hacia el sistema, que produce una **intención de uso** y finalmente el **uso real**. La facilidad también alimenta a la utilidad: lo que cuesta menos se siente más útil. Y sobre las dos influyen factores externos: la formación, el apoyo, el diseño del sistema y lo que dicen los compañeros. Más tarde, Venkatesh y otros (2003) propusieron un modelo ampliado, **UTAUT** (*Unified Theory of Acceptance and Use of Technology*), que añade la **influencia social** (lo que hacen y esperan los demás) y las **condiciones facilitadoras** (si hay un lector disponible, conexión y alguien que ayude).

*Diagrama: **El modelo de aceptación de la tecnología aplicado al lector de mano.** De izquierda a derecha: factores externos (formación, apoyo en piso, diseño de las pantallas, lo que dicen los compañeros) alimentan dos creencias, la utilidad percibida («me evita caminar al escritorio y equivocarme de lote») y la facilidad percibida («lo manejo con tres toques»). Una flecha de la facilidad a la utilidad indica que lo fácil se siente más útil. Las dos creencias llevan a la actitud, la actitud a la intención de uso y la intención al uso real. Debajo, dos preguntas para Federico: qué le da el sistema al operario y qué le quita.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html#14-diagrama-2))

Aplicado al WMS, el modelo ayuda a ver dónde mirar. Para un **operario**, la utilidad percibida no es «tendremos trazabilidad por lote» (eso le sirve a la empresa), sino «ya no tengo que volver a escribir lo que hice» o «el lector me dice dónde está el pallet y no tengo que buscarlo». Si el sistema le quita (el supervisor ahora ve cuánto tarda en cada tarea) lo que no le da, la utilidad percibida es negativa aunque la función exista. Para un **supervisor**, la utilidad es ver las preparaciones en curso sin recorrer la bodega; la facilidad, que un reporte salga con dos toques. Hay una lección de diseño y una de gestión: un sistema útil pero difícil se abandona, uno fácil pero inútil se ignora, y ninguna de las dos creencias se arregla con una circular.

Otra herramienta de la sociología de la tecnología es la **difusión de innovaciones** de Everett Rogers (1962): en toda comunidad, una novedad se adopta en oleadas. Unos pocos entusiastas (los **innovadores**, 2,5 %) y los **adoptantes tempranos** (13,5 %) la prueban primero; sigue la **mayoría temprana** (34 %) y la **mayoría tardía** (34 %), y al final los **rezagados** (16 %). Los porcentajes son una referencia del modelo, no una ley. Su uso práctico es identificar en cada bodega a los adoptantes tempranos y volverlos **superusuarios**: los pares que los demás miran para decidir si el sistema sirve.

## Gestión del cambio: patrocinio, comunicación, formación y refuerzo

La **gestión del cambio** (*change management*) es la parte del proyecto que se ocupa de las personas: que entiendan por qué cambia el trabajo, que sepan hacerlo y que no vuelvan atrás. Dos marcos públicos ordenan el trabajo. El de **John Kotter** (artículo de 1995 en *Harvard Business Review*, [«Leading Change: Why Transformation Efforts Fail»](https://hbr.org/1995/05/leading-change-why-transformation-efforts-fail-2)) propone ocho pasos, que empiezan por crear sentido de urgencia y formar una coalición que guíe. El **ADKAR**, de Jeff Hiatt y la empresa Prosci, describe el cambio **de una persona** en cinco pasos, que sirven para diagnosticar dónde se atasca cada uno:

1. **Conocimiento de la necesidad** (*Awareness*): «sé por qué cambia esto».
2. **Deseo** de participar (*Desire*): «quiero hacerlo».
3. **Conocimiento** de cómo cambiar (*Knowledge*): «sé cómo».
4. **Habilidad** (*Ability*): «puedo hacerlo bien, aquí y ahora».
5. **Refuerzo** (*Reinforcement*): «esto se mantiene y se reconoce».

*Diagrama: **ADKAR aplicado a las 60 personas del almacén.** Cinco peldaños en escalera, de conocimiento de la necesidad a refuerzo. Bajo cada uno, la acción del plan del WMS: explicar el fin de soporte y la trazabilidad por lote en reuniones de turno (conocimiento de la necesidad), mostrar qué gana cada rol y fijar qué indicadores se usarán y cuáles no (deseo), formación por rol (8 horas para los 44 operarios, 12 para los 12 supervisores y 16 para los 4 jefes) en una bodega de práctica con productos reales (conocimiento), acompañamiento en piso con superusuarios los primeros días (habilidad) y retiro del papel en una fecha anunciada, con un tablero de uso y reconocimiento semanal (refuerzo).* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html#14-diagrama-3))

Cada pieza del plan de cambio tiene un dueño y una fecha:

- **Patrocinio.** Un patrocinador con autoridad, que se ve: **Federico Lagos** presenta el cambio en cada bodega, responde por el resultado y retira el papel en la fecha anunciada. **Ricardo Benavides**, el director general, lo respalda en el comité de tecnología. El patrocinio que solo firma el presupuesto no alcanza.
- **Comunicación.** Mensajes distintos para públicos distintos, y desde meses antes: a los operarios, qué cambia en su turno; a los supervisores, qué verán; a los jefes, qué se les pedirá. La regla: nada de sorpresas y decir lo que el sistema medirá y lo que no.
- **Formación.** No es una presentación: es práctica con el lector en la mano, con productos y pallets reales, en una bodega de práctica. Se forma por rol y cerca de la fecha de salida, porque lo que no se usa en dos semanas se olvida. En cada turno de cada bodega habrá superusuarios (dos por turno en Centro, uno por turno en Norte y en Sur: **8** en total).
- **Refuerzo.** Lo que se refuerza se repite. El papel se retira en una fecha anunciada; se publican semanalmente los indicadores de uso; se arreglan rápido los problemas que la gente reporta, para que quienes avisan vean que sirve avisar.

El miedo de fondo de un operario rara vez es el lector: es que el sistema se use para vigilarlo o para recortar el turno. Hay que contestarlo antes de que lo llene un rumor, con una regla escrita por Federico: los datos de la herramienta se usan para mejorar el proceso, no para sancionar individualmente. Las ideas de este apartado, aplicadas a la inteligencia artificial, están en [«IA en la empresa», capítulo 10](https://aaramirez.github.io/adopcion-de-ia/10-personas-y-cambio.html).

## Estrategias de salida en vivo: en paralelo, por fases, piloto o de golpe

La **salida en vivo** (*go-live*) es el momento en que el sistema nuevo empieza a operar el negocio. Hay cuatro estrategias clásicas, y se pueden combinar:

- **De golpe** (*big bang*): un día, todas las sedes y todos los usuarios dejan el sistema viejo y usan el nuevo. Es la más rápida y la más barata en trabajo duplicado, pero si algo falla, falla todo a la vez, y volver atrás suele ser difícil.
- **En paralelo** (*parallel run*): durante un tiempo, el sistema viejo y el nuevo trabajan al mismo tiempo, y se comparan los resultados. Da seguridad, pero todos capturan dos veces, el cansancio aparece pronto y los dos sistemas pueden divergir.
- **Por fases** (*phased*): se enciende por sedes, por módulos o por procesos, uno después de otro. Cada fase es más chica y se aprende de la anterior.
- **Piloto** (*pilot*): primero una sede o un grupo pequeño, se **evalúa** con criterios fijados de antemano y solo entonces se decide el despliegue. Un piloto sin criterios de «sigue o se detiene» es una fase con otro nombre.

*Diagrama: **Cuatro estrategias en el calendario.** Cuatro filas con una barra de tiempo cada una, de julio a diciembre de 2028, con una banda sombreada en noviembre y diciembre (temporada alta) y una línea en el 31 de diciembre (fin de soporte del WMS viejo). De golpe: una marca el 2 de octubre en las tres sedes a la vez. En paralelo: las tres sedes con ambos sistemas durante cuatro semanas desde el 2 de octubre. Por fases: tres marcas separadas por tres semanas (Norte el 7 de agosto, Sur el 28 de agosto, Centro el 18 de septiembre). Piloto y fases: Norte el 7 de agosto, ocho semanas de evaluación y Centro y Sur el 2 de octubre.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html#14-diagrama-4))

Para elegir, se mira cuatro cosas: cuánto del negocio queda **expuesto** en la primera salida, cuánto cuesta el trabajo **duplicado**, cuánto tiempo **sobra** antes de que se acabe la ventana (aquí, el fin de soporte) y cuántas sedes salen **sin conocer lo que aprendió la anterior**. El laboratorio calcula estas medidas con los datos de Alimentos Ejemplo. Los supuestos son del curso, inventados para el ejercicio: las tres sedes despachan, por día hábil, unas 5.200 cajas (Centro), 1.600 (Norte) y 1.200 (Sur), que suman las 8.000 del negocio; una caja vale en promedio US$50 de venta (los US$400 mil diarios ÷ 8.000); una falla grave tarda tres días hábiles en resolverse (en paralelo, una falla se resuelve volviendo al sistema viejo en medio día), y la doble captura cuesta US$6.000 por semana con las 60 personas.

> **Laboratorio interactivo: Estrategia de salida en vivo**
>
> Elige una de las cuatro estrategias y mueve la fecha de la primera salida. El laboratorio dibuja el calendario de julio de 2028 a enero de 2029 y calcula cuánto del despacho diario queda expuesto, qué se pierde si el sistema falla tres días, cuánto cuesta la doble captura, cuántos días sobran antes del 31 de diciembre y si alguna salida cae en temporada alta. Prueba «De golpe» el 2 de octubre y después «Piloto y fases» el 7 de agosto; luego corre la primera salida a noviembre.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html#14-lab-1

La estrategia que gana en Alimentos Ejemplo es **piloto y fases**, y no es por ser la más segura en abstracto: es la que mejor encaja con tres hechos del negocio. Hay una **ventana fija** (el soporte termina el 31 de diciembre de 2028), una **temporada alta** que cierra el año (noviembre y diciembre, cuando la bodega no puede darse el lujo de equivocarse) y una sede donde aprender sin jugarse todo, la bodega Norte: tiene los tres roles completos y el volumen suficiente para que el piloto cuente (14 usuarios y el 20 % del despacho), pero es unas tres veces más chica que el centro de distribución Centro.

## Medir la adopción real, no las licencias (a fondo en «IA en la empresa»)

Una trampa habitual: al mes de encender el sistema, el informe dice «60 usuarios con licencia, 60 cuentas creadas». Eso no mide adopción; mide compras. La **adopción** (*adoption*) tiene escalones, cada uno más difícil que el anterior:

| Escalón | Pregunta | Ejemplo en el WMS |
|---|---|---|
| Licencias | ¿Quién podría usarlo? | 60 cuentas creadas |
| Acceso | ¿Quién entró esta semana? | usuarios que iniciaron sesión |
| Uso | ¿Quién hizo algo en el sistema? | operarios con al menos una recepción o preparación |
| **Uso real** | ¿Qué parte del trabajo ocurre en el sistema y no en papel? | movimientos registrados en el sistema ÷ movimientos totales |
| Resultado | ¿Mejoró el negocio? | exactitud del inventario, errores de despacho, tiempo de recepción |

El indicador que importa es el cuarto, el **uso real**, y es el que fija el plan de sistemas: que el WMS nuevo tenga **al menos el 90 % de los movimientos registrados en el sistema**, no en papel. El movimiento «total» se cuenta con una fuente independiente: las órdenes de preparación que genera el ERP, y un muestreo semanal en piso, contando hojas de papel y cuadernos. El indicador esconde otra señal útil, los **rodeos** (*workarounds*): la hoja de cálculo paralela, la foto del pallet por mensajería, el cuaderno del jefe de turno. Un rodeo no es una falta, es información sobre lo que el sistema no resuelve todavía.

*Diagrama: **Los cinco escalones de la adopción.** Una escalera de cinco peldaños, de licencias a resultado, con el número que se mide en cada uno y la fuente de cada medida: cuentas creadas (60), usuarios que iniciaron sesión (registro del sistema), operarios con operaciones realizadas (registro del sistema), uso real, con la meta de 90 % de los movimientos (registro del sistema contra órdenes del ERP y muestreo en piso) y resultado (exactitud del inventario, errores de despacho, tiempo de recepción). Una nota recuerda que solo el cuarto y el quinto dicen si el negocio cambió.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html#14-diagrama-5))

La medición a fondo, con tableros y beneficios comprobados, la tienen dos cursos hermanos: [«Gestión por resultados con IA», capítulo 11](https://aaramirez.github.io/gestion-por-resultados/11-adopcion-que-se-mide.html) (adopción que se mide) e [«IA en la empresa», capítulo 12](https://aaramirez.github.io/adopcion-de-ia/12-medir.html). Aquí basta una regla: **antes de la salida, escribe el indicador, su fuente, su meta y quién lo mira cada semana**.

El segundo laboratorio muestra por qué la adopción no depende solo de la formación, y un patrón que se repite: la productividad cae al principio y se recupera. Con el modelo del TAM como guía, mueve las horas de formación, los días de acompañamiento en piso, la utilidad percibida y la fecha en que se retira el papel, y mira cuánto tarda el uso real en llegar al 90 %. Los parámetros son **ilustrativos**, inventados para enseñar la forma de las curvas, no mediciones.

> **Laboratorio interactivo: La curva de adopción**
>
> Mueve las horas de formación por persona, los días de acompañamiento en piso, la utilidad percibida (de 1 a 5) y la semana en que se retira el papel (o nunca). La gráfica muestra, durante doce semanas, el porcentaje de movimientos registrados en el sistema y la productividad relativa de la bodega, y la lectura dice en qué semana se llega al 90 % o por qué no se llega. Prueba con formación alta y utilidad baja, y con formación mínima y utilidad alta.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html#14-lab-2

### Práctica (en el navegador): Mide la adopción real semana a semana en una hoja de cálculo

Usa la hoja de cálculo que tengas: Excel, LibreOffice Calc o Google Sheets. Vas a medir el uso real de un sistema con una serie de ejemplo: ocho semanas de una bodega de práctica, con datos **inventados** para el ejercicio (no son del WMS de Alimentos Ejemplo, que todavía no existe).

1. En A1 escribe «Semana», en B1 «Movimientos totales», en C1 «Movimientos en el sistema» y en D1 «Uso real». Escribe estas ocho filas:

| Semana | Movimientos totales | Movimientos en el sistema |
|---|---|---|
| 1 | 4800 | 1900 |
| 2 | 4900 | 2700 |
| 3 | 5000 | 3400 |
| 4 | 5100 | 4000 |
| 5 | 4900 | 4150 |
| 6 | 5000 | 4400 |
| 7 | 5200 | 4750 |
| 8 | 5100 | 4700 |

2. En D2 calcula el uso real de la primera semana y copia la fórmula hacia abajo:

```
=C2/B2
```

3. Da a la columna D formato de porcentaje con un decimal. En E1 escribe «Meta» y en E2 escribe 90 % (cópialo hacia abajo hasta la fila 9).
4. En F1 escribe «¿Cumple?» y en F2 esta fórmula, copiada hacia abajo (da 1 si la semana alcanza la meta y 0 si no):

```
=SI(D2>=E2;1;0)
```

5. Selecciona D y E y crea un gráfico de líneas. Después, en una celda libre, busca la primera fila con un 1 (`COINCIDIR` da la posición del primer 1; como la semana 1 está en la fila 2, la posición es el número de semana):

```
=COINCIDIR(1;F2:F9;0)
```

**Qué observar:** el uso real sube de 39,6 % en la semana 1 a 92,2 % en la 8, y cruza el 90 % en la **semana 7** (91,3 %). Las semanas 5 y 6 (84,7 % y 88,0 %) parecen buenas, pero siguen debajo de la meta. La fórmula del último paso debe dar 7. Observa también cómo la curva se aplana: el último tramo es el más difícil, el de los pocos movimientos que todavía se hacen en papel. Si tu hoja está en inglés, usa `IF` y `MATCH`, y separa los argumentos con comas.

## La salida en vivo del sistema de almacén

Con todo lo anterior, el plan del WMS se arma al revés: desde el 31 de diciembre de 2028, hacia atrás. La salida es **planeada** (los hechos de abajo son el plan, no historia):

- **Primera salida: bodega Norte, lunes 7 de agosto de 2028**, con **14 usuarios** (10 operarios, 3 supervisores y un jefe de bodega). Es el piloto: una sede con los tres roles y el 20 % del despacho, la que enseñará más con menos riesgo.
- **Evaluación de ocho semanas**, hasta fines de septiembre, con criterios fijados antes: uso real creciendo hacia el 90 %, ningún incidente crítico abierto, la exactitud del inventario en la bodega igual o mejor que la del WMS viejo, y los despachos a tiempo en el mismo nivel de antes. Si algún criterio falla, la segunda salida se aplaza y se corrige.
- **Segunda salida: centro de distribución Centro y bodega Sur, lunes 2 de octubre de 2028**, con los otros **46 usuarios** (34 del Centro y 12 del Sur). Con la del Norte son los **60 usuarios** del almacén (44 operarios, 12 supervisores y 4 jefes).
- **Nunca en noviembre ni diciembre**: es la temporada alta, y una falla en esas semanas se paga con ventas que no se recuperan. El 2 de octubre deja **90 días** de colchón hasta el 31 de diciembre para corregir y retirar el WMS viejo sin apuro.

*Diagrama: **Calendario del WMS de Alimentos Ejemplo, de abril de 2028 a enero de 2029.** Una barra de tiempo con carriles: contrato y diseño (segundo trimestre), limpieza y migración de datos de productos y ubicaciones (mayo a julio), formación por rol (dos a tres semanas antes de cada salida), el piloto en la bodega Norte con una marca el 7 de agosto, ocho semanas de evaluación con el punto de decisión a fines de septiembre, la segunda salida con una marca el 2 de octubre, el apoyo reforzado de dos semanas tras cada salida y el retiro del WMS viejo hasta el 31 de diciembre. Una banda sombreada marca la temporada alta de noviembre y diciembre.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/14-implantar-y-adoptar.html#14-diagrama-6))

Cada salida sigue una rutina de fin de semana. El **sábado** previo se hace el **conteo físico** del inventario de la sede y se congela el sistema viejo; el sábado y el domingo se cargan el inventario por ubicación, lote y vencimiento y los pedidos abiertos; el **lunes** se enciende. Los **primeros diez días hábiles** son de **apoyo reforzado** (*hypercare*): superusuarios en cada turno, el equipo del proveedor atento y un puesto de ayuda con respuesta en minutos. Hay un **plan de vuelta atrás**: durante esas dos semanas, el sistema viejo sigue disponible para que, si algo grave falla, se pueda regresar con el inventario sincronizado. Pasado ese plazo, el sistema viejo queda de solo lectura y se archiva.

El indicador del plan, uso real igual o mayor al 90 %, se mide cada semana en cada sede desde la primera salida, y se reporta al comité de tecnología, que se reúne el cuarto martes de cada mes. No se declara terminado el proyecto cuando el sistema se enciende, sino cuando ese indicador se sostiene durante cuatro semanas seguidas y el papel desapareció. Es la idea de este capítulo: **se termina cuando la gente trabaja distinto**.

> **Un caso real.** Un patrón que se repite en muchos proyectos de almacén, contado de forma genérica: un operador logístico enciende su sistema nuevo en todas las bodegas el mismo fin de semana, con la formación dada seis meses antes. El lunes, las filas de camiones se alargan, los operarios vuelven a la hoja de papel «mientras tanto» y, un mes después, la mitad de los movimientos sigue en papel. Los operadores que lo hicieron bien repitieron tres cosas: una sede piloto con criterios de decisión escritos, formación pegada a la fecha de salida y una fecha de retiro del papel anunciada de antemano y respaldada por el jefe de operaciones. La lección es que el calendario de adopción se planifica igual que el de instalación.

La idea clave: **Un sistema se termina de implantar cuando la gente trabaja distinto, no cuando se enciende.**

### Pruébate

- **¿Por qué se dice que en el caso de Hershey el «único fallo real» fue el momento?**
  Respuesta: Porque el sistema se puso en marcha en julio de 1999 y los problemas con los pedidos coincidieron con la llegada de los de Halloween, la temporada de mayor demanda; la misma instalación en otro momento habría tenido un costo mucho menor. Es el análisis de la revista CIO.
- **Según el TAM, ¿qué dos creencias explican si una persona usa un sistema?**
  Respuesta: La utilidad percibida (si le ayuda a hacer mejor su trabajo) y la facilidad de uso percibida (si aprender a usarlo le cuesta poco esfuerzo).
- **Un operario dice «el sistema le sirve a la empresa, a mí me da más trabajo». ¿Qué creencia del TAM falla y qué puede hacer Federico?**
  Respuesta: Falla la utilidad percibida. Federico puede mostrar qué gana el operario (no tener que reescribir, saber dónde está el pallet), quitarle lo que solo sirve para controlarlo y escribir qué datos no se usarán para sancionar.
- **¿Qué diferencia hay entre un piloto y una salida por fases?**
  Respuesta: El piloto tiene una evaluación con criterios fijados antes y una decisión de seguir o detener; la salida por fases solo avanza sede por sede. Un piloto sin criterios es una fase con otro nombre.
- **¿Por qué el 2 de octubre y no el 6 de noviembre para la segunda salida?**
  Respuesta: Porque noviembre y diciembre son temporada alta, y un fallo en esas semanas se paga con ventas que no se recuperan. El 2 de octubre además deja 90 días de colchón hasta el fin de soporte del WMS viejo.
- **«Tenemos 60 usuarios con licencia» ¿mide la adopción?**
  Respuesta: No. Mide compras. La adopción real es el porcentaje del trabajo que ocurre dentro del sistema: movimientos registrados en el sistema divididos entre los movimientos totales, con la meta de 90 % del plan.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **plan de pruebas de aceptación** (*user acceptance testing*, UAT) y quién lo firma antes de una salida en vivo?
   Pista: busca «UAT user acceptance testing checklist go-live».
2. En una reunión de «sigue o se detiene» (*go/no-go*), ¿quién decide y con qué evidencia?
   Pista: busca «go no-go decision authority evidence software go-live».
3. ¿Qué críticas ha recibido el modelo de las ocho etapas de Kotter o el modelo ADKAR?
   Pista: busca «criticism of Kotter 8 steps change management evidence».
4. ¿Qué evidencia hay sobre cuánto baja y cuánto dura la caída de productividad tras la salida en vivo de un ERP o un WMS, y qué la acorta?
   Pista: busca «implementation dip productivity after ERP go-live».
5. ¿Qué es un «punto de no retorno» en una migración de datos y cómo se decide?
   Pista: busca «data migration point of no return cutover decision».

### Para saber más

- [Modelo de aceptación de la tecnología (Wikipedia)](https://en.wikipedia.org/wiki/Technology_acceptance_model) · lectura
- [Difusión de innovaciones, de Rogers (Wikipedia)](https://en.wikipedia.org/wiki/Diffusion_of_innovations) · lectura
- [Kotter, «Leading Change: Why Transformation Efforts Fail» (Harvard Business Review, 1995)](https://hbr.org/1995/05/leading-change-why-transformation-efforts-fail-2) · artículo
- [ADKAR (Prosci)](https://www.prosci.com/methodology/adkar) · referencia
- [NAO: el programa de TI del servicio de salud, actualización de 2011](https://www.nao.org.uk/reports/the-national-programme-for-it-in-the-nhs-an-update-on-the-delivery-of-detailed-care-records-systems/) · informe
