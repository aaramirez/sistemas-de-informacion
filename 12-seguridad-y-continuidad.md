---
titulo: "Seguridad, riesgo y continuidad de los sistemas de información"
curso: "Sistemas de información: la información que mueve a la empresa"
posicion: "Capítulo 12 de 17"
url: https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Seguridad, riesgo y continuidad de los sistemas de información

*El jueves 18 de noviembre de 2027, a las 6 de la mañana, Octavio Ruiz declara que el ERP de Alimentos Ejemplo no arranca. Es un simulacro, pero el reloj corre de verdad: restaurar el sistema toma 30 horas. Mientras tanto, 8.000 cajas por día quedarían sin facturar ni despachar. Este capítulo mira la seguridad desde la gestión: confidencialidad, integridad y disponibilidad, el riesgo de la información, ISO/IEC 27001, quién puede hacer qué, y el respaldo y la continuidad con sus dos números, RTO y RPO.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html.

**Octavio Ruiz** es el responsable de seguridad de la información del equipo de TI (tecnología de la información, *Information Technology*) de **Alimentos Ejemplo**. Llegó hace seis meses, cuando la empresa no tenía un inventario de aplicaciones, una copia de respaldo que nadie había restaurado completa y un ERP (*Enterprise Resource Planning*, planificación de recursos empresariales) en servidores propios, en la sala de cómputo de la planta, sin un sitio alterno. **Ricardo Sandoval** le dio un encargo corto: «Necesito una cifra, no una opinión: si el ERP se cae, ¿cuánto tardamos en volver?». Octavio no quiere contestar con una estimación. El jueves 18 de noviembre de 2027 hace el primer simulacro. Este capítulo cuenta cómo lo preparó, qué encontró, y las ideas de gestión de la seguridad que hay detrás, sin entrar en la parte técnica, que tiene su curso propio. Todo el ejemplo es sintético: la empresa, las personas y las cifras son ficticias.

## Confidencialidad, integridad y disponibilidad

Si le preguntas a un directivo qué es la seguridad de la información, suele contestar «que no nos hackeen». Es una parte, y no la más frecuente. La seguridad de la información se define por **tres propiedades** que se quieren conservar, conocidas por sus iniciales en inglés como la **tríada CIA** (*confidentiality, integrity, availability*):

- **Confidencialidad** (*confidentiality*): que la información la vea **solo quien debe verla**. Ejemplo: la lista de precios que Marcela Bustos negocia con cada cadena no debe llegar a la cadena de al lado.
- **Integridad** (*integrity*): que la información sea **exacta y no se altere** sin autorización. Ejemplo: si alguien cambia a mano el límite de crédito de un cliente en `clientes_vip_final_v3.xlsx`, el sistema sigue «funcionando» pero ahora miente.
- **Disponibilidad** (*availability*): que la información y los sistemas estén **cuando se necesitan**. Ejemplo: el ERP caído un día de despacho.

> **Imagínalo así.** Una caja fuerte con tres promesas. «Solo abren quienes tienen llave» (confidencialidad). «Lo que guardé es lo que voy a encontrar» (integridad). «Cuando la necesite, abrirá» (disponibilidad). Una caja con la llave perfecta pero que se oxida y no abre, o que abre bien pero donde alguien cambió los billetes, falló igual. Las tres propiedades se pelean entre sí: más candados dan más confidencialidad y menos disponibilidad. Por eso proteger bien es **equilibrar**, no endurecer sin fin.

Muchos marcos agregan propiedades parientes: **autenticidad** (que quien dice ser alguien lo sea), **trazabilidad** (que quede registro de quién hizo qué) y **no repudio** (que quien hizo algo no pueda negarlo). Para este capítulo basta la tríada, y para quien dirige, una regla práctica: **cada incidente se clasifica por la propiedad que rompe**, porque cada una pide defensas distintas. Un ataque de secuestro de datos (*ransomware*, que cifra los archivos y pide un pago) rompe la disponibilidad y, si roba copias, también la confidencialidad. Una persona que cambia un precio sin querer rompe la integridad.

*Diagrama: **La tríada CIA con ejemplos de Alimentos Ejemplo.** Un triángulo con tres vértices: confidencialidad (los precios por cadena solo los ven comercial y finanzas), integridad (el límite de crédito de un cliente no se cambia a mano en una hoja) y disponibilidad (el ERP funciona el día de despacho). En el centro, la información de la empresa. Al lado de cada vértice, un incidente que lo rompe: una hoja de precios enviada a quien no debía, una celda alterada y un servidor que no arranca. Una nota dice que reforzar una propiedad puede debilitar otra.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html#12-diagrama-1))

## El riesgo de la información: activos, amenazas y controles

La seguridad absoluta no existe, y buscarla es carísimo. Lo que se hace es gestionar **riesgo**. Un **riesgo** (*risk*) es la posibilidad de que algo malo pase y cuánto dolería. Se describe con cinco palabras:

- **Activo** (*asset*): lo que vale y hay que proteger: una base de datos, un sistema, una hoja, una persona, una reputación.
- **Amenaza** (*threat*): algo que puede dañarlo: un atacante, un error, un incendio, un proveedor que falla.
- **Vulnerabilidad** (*vulnerability*): la debilidad por donde la amenaza entra: una contraseña débil, una copia que nunca se probó, un solo servidor.
- **Control** (*control*): lo que se hace para reducir el riesgo: un segundo factor de autenticación, una copia inmutable, una revisión de accesos.
- **Probabilidad e impacto**: qué tan posible es y cuánto costaría. Su producto es el **nivel de riesgo**.

Con ellas se escribe un riesgo completo: «Un atacante (amenaza) obtiene la contraseña de un comprador (vulnerabilidad: sin segundo factor) y aprueba un pago fraudulento a un proveedor (impacto en el activo: el dinero y el ERP)». Escrito así, se puede discutir, medir y tratar.

La gestión del riesgo sigue un ciclo conocido, que describen la norma **ISO 31000** (gestión del riesgo en general) y la **ISO/IEC 27005** (riesgos de seguridad de la información):

1. **Establecer el contexto**: qué activos importan y cuánto riesgo tolera la dirección (el **apetito de riesgo**, *risk appetite*).
2. **Identificar** los riesgos.
3. **Analizar** su probabilidad e impacto.
4. **Evaluar**: compararlos con lo que se tolera.
5. **Tratar** los que superan el límite.
6. **Monitorear y revisar**, y volver a empezar.

Hay cuatro formas de **tratar** un riesgo, y conviene tenerlas siempre en la cabeza porque a menudo se olvida que no solo existe «poner un control»: **mitigar** (*mitigate*, reducir su probabilidad o su impacto), **transferir** (*transfer*, por ejemplo con un seguro o pasándolo a un proveedor con contrato), **evitar** (*avoid*, dejar de hacer lo que lo causa) y **aceptar** (*accept*, convivir con él de manera consciente, con firma de quien tiene autoridad). Después del tratamiento queda el **riesgo residual**: el que sobra y debe aceptar alguien con nombre.

*Diagrama: **El ciclo de la gestión del riesgo.** Seis pasos en círculo: contexto, identificar, analizar, evaluar, tratar y monitorear. En el centro la pregunta «¿cuánto riesgo toleramos?». Debajo del paso «tratar», cuatro salidas: mitigar, transferir, evitar y aceptar, cada una con un ejemplo de Alimentos Ejemplo: segundo factor de autenticación, seguro o contrato con proveedor, retirar una hoja crítica, y aceptar que la caída del internet en la planta no pare el historiador local. Una flecha lleva del riesgo residual al comité de tecnología.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html#12-diagrama-2))

Octavio mantiene una **matriz de riesgos** (*risk matrix*): una tabla donde cada riesgo tiene su probabilidad y su impacto, de 1 a 5, y un dueño. La puntuación es el producto de ambas: 25 es el máximo. La ventaja es que se ve **todo junto** y se ordena el trabajo; el defecto es que parece más exacta de lo que es, porque las notas son juicios de expertos y no mediciones. La técnica seria complementaria es la **cuantitativa** (probabilidades y pérdidas en dinero), que se usa donde hay datos. En Alimentos Ejemplo hay un ejemplo: un día sin ERP son unos US$400 mil de venta que se atrasan, lo que convierte un «riesgo alto» en un número que el director financiero entiende.

> **Laboratorio interactivo: Matriz de riesgos: probabilidad, impacto y qué tratar primero**
>
> Diez riesgos de los sistemas de Alimentos Ejemplo, en una cuadrícula de 5 por 5. Elige uno, mueve su probabilidad y su impacto y mira cómo cambia su puntaje y el orden de la lista. Mueve la línea de aceptación: lo que quede por debajo se acepta, lo que quede por encima hay que tratar. Marca «con el control propuesto» para ver el riesgo residual que deja cada medida. Prueba tratar solo los tres primeros y mira cuántos riesgos siguen sobre la línea.
>
> Puntaje = probabilidad × impacto (máximo 25). Verde: se acepta; naranja: hay que tratarlo; borde grueso: 15 o más. Diez riesgos sintéticos de los sistemas de Alimentos Ejemplo; los controles son los de la cartera del capítulo 11 y los efectos son supuestos de enseñanza.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html#12-lab-1

## ISO/IEC 27001 y los marcos de seguridad

No hace falta inventar un sistema de gestión de la seguridad desde cero. La referencia más usada es la **ISO/IEC 27001** (en su edición de 2022, *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*), que especifica los requisitos de un **sistema de gestión de la seguridad de la información** (*Information Security Management System*, SGSI o ISMS). La edición vigente es la de **2022**; la transición desde la de 2013 terminó el 31 de octubre de 2025, así que hoy las certificaciones nuevas son contra la de 2022. La norma completa es de pago (se compra en ISO o en el organismo nacional de normalización); lo que sigue es su estructura, que sí es pública.

Tres ideas organizan la 27001:

1. **Es un sistema de gestión, no una lista de productos.** Pide un ciclo permanente (planificar, hacer, verificar, actuar) en siete cláusulas: contexto de la organización, liderazgo, planificación, apoyo, operación, evaluación del desempeño y mejora. El corazón es la planificación: **evaluar los riesgos** y decidir cómo tratarlos.
2. **Se basa en el riesgo.** La empresa elige sus controles según sus riesgos, y deja por escrito en una **declaración de aplicabilidad** (*Statement of Applicability*) cuáles aplica, cuáles no y por qué.
3. **El Anexo A es un catálogo de controles.** En la edición de 2022 son **93 controles** en cuatro temas: organizacionales (37), de personas (8), físicos (14) y tecnológicos (34); en la de 2013 eran 114 controles en 14 dominios. La **ISO/IEC 27002** los explica uno por uno.

Una empresa puede **certificarse** con un auditor externo acreditado, y es la razón por la que un cliente grande lo pide a sus proveedores: es una prueba de que existe un sistema de gestión, no de que sea imposible vulnerarlo. Para una empresa mediana, la decisión suele ser en dos pasos: primero **usar la norma como guía** (dónde estamos contra el Anexo A), y solo después decidir si la certificación paga su costo. Alimentos Ejemplo está en el primer paso.

No es el único marco. El **NIST Cybersecurity Framework** (CSF, marco de ciberseguridad), del *National Institute of Standards and Technology*, el instituto de estándares de Estados Unidos, en su versión 2.0 de 2024 organiza la seguridad en seis funciones: **gobernar, identificar, proteger, detectar, responder y recuperar** (*govern, identify, protect, detect, respond, recover*); es gratuito, corto y fácil de explicar a una junta directiva. Los **CIS Controls** (del *Center for Internet Security*) son una lista práctica de medidas técnicas ordenadas por prioridad. **COBIT 2019** (*Control Objectives for Information and Related Technologies*), del [capítulo 11](https://aaramirez.github.io/sistemas-de-informacion/11-gobierno-de-ti.html), tiene sus objetivos de seguridad: APO13, que gestiona la seguridad (políticas y sistema de gestión), y DSS05, que gestiona los servicios de seguridad del día a día, y la **ISO 22301** es la norma de sistemas de gestión de la continuidad del negocio. Lo importante: **todos dicen casi lo mismo con distinto orden**, y el trabajo es elegir uno como guía y mantenerlo.

*Diagrama: **ISO/IEC 27001 en una página.** A la izquierda, un ciclo planificar-hacer-verificar-actuar con las siete cláusulas (contexto, liderazgo, planificación, apoyo, operación, evaluación y mejora) y el riesgo en el centro. A la derecha, el Anexo A de la edición 2022: cuatro columnas con su número de controles (organizacionales 37, personas 8, físicos 14 y tecnológicos 34, que suman 93) y un ejemplo de cada una de Alimentos Ejemplo: política de accesos, formación contra el *phishing* (correos falsos que engañan para obtener claves), la sala de cómputo con acceso restringido y las copias de respaldo. Abajo, la declaración de aplicabilidad que une los dos lados.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html#12-diagrama-3))

## Accesos, roles y segregación de funciones

La mayoría de los incidentes graves no empiezan con una técnica sofisticada, sino con **una cuenta que podía hacer más de lo debido**. Tres ideas de gestión de accesos:

- **Mínimo privilegio** (*least privilege*): cada persona tiene solo los permisos que necesita para su trabajo, y no los de su puesto anterior. Los permisos se acumulan en silencio cuando alguien cambia de área, y por eso hay que **revisarlos** cada trimestre.
- **Control de acceso por roles** (*Role-Based Access Control*, RBAC): en vez de dar permisos persona por persona, se definen roles («comprador», «tesorería») y se asigna el rol. Es más fácil de auditar y de arreglar.
- **Altas, cambios y bajas** (*joiner, mover, leaver*): lo que ocurre cuando alguien entra, cambia de puesto o se va. La baja es el más descuidado: una cuenta de alguien que ya no trabaja aquí y que sigue activa en el CRM (*Customer Relationship Management*, gestión de la relación con clientes) es un riesgo gratis.

La capa técnica la da la **gestión de identidades y accesos** (*Identity and Access Management*, IAM): un directorio único de personas, el **inicio de sesión único** (*single sign-on*, SSO, una sola cuenta para muchas aplicaciones) y la **autenticación de múltiples factores** (*multi-factor authentication*, MFA: contraseña más algo que se tiene, como el teléfono). En Alimentos Ejemplo hoy solo el 30 % de las aplicaciones usa inicio de sesión único; la iniciativa I08 de la cartera del capítulo 11, identidades y accesos, apunta a 95 %. Ejemplos del mercado, a diciembre de 2026: **Microsoft Entra ID**, **Okta**, **Google Workspace** y **Keycloak** (de código abierto). Cómo funcionan por dentro es tema de [«Seguridad informática»](https://aaramirez.github.io/seguridad-informatica/).

Y está el concepto que más importa a la dirección financiera: la **segregación de funciones** (*segregation of duties*, SoD). Consiste en que **ninguna persona pueda, sola, hacer y ocultar un error o un fraude**. Es una idea de contabilidad de siglos: quien cobra el dinero no es quien lo registra. En compras tiene cuatro funciones que no deben quedar en la misma persona:

1. **Crear al proveedor** (darlo de alta en el maestro).
2. **Crear la orden de compra.**
3. **Registrar la recepción** de la mercancía.
4. **Aprobar el pago.**

Si una persona puede crear un proveedor y aprobar el pago, puede inventar un «proveedor fantasma» y pagarle. Si puede crear la orden y registrar la recepción, puede dar por recibido lo que no llegó. Las cuatro juntas son el fraude completo. Los sistemas ERP traen **matrices de conflictos** de permisos para detectarlo, y a veces es imposible separar todo (en un equipo de tres personas): entonces se compensa con un **control compensatorio** (*compensating control*), como una revisión mensual independiente de las operaciones de esas personas. El control compensatorio reduce el riesgo, pero no lo elimina.

*Diagrama: **Segregación de funciones en compras.** Cuatro cajas en fila: crear proveedor, crear orden de compra, registrar recepción y aprobar pago, cada una con su dueño recomendado (datos maestros, comprador, bodega y tesorería). Debajo, seis filas, una por cada par de funciones que no deben quedar en la misma persona, con el fraude que permite: proveedor y pago (proveedor fantasma), orden y pago (se compra y se paga lo que no se necesita), recepción y pago (se paga sin mercancía), orden y recepción, proveedor y orden, y proveedor y recepción. Las tres que incluyen el pago, en rojo, son las más graves.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html#12-diagrama-4))

> **Laboratorio interactivo: Segregación de funciones: quién puede qué en compras**
>
> Marca qué permisos tiene cada persona del proceso de compras. El laboratorio busca las combinaciones que permiten un fraude y las ordena por gravedad. Empieza con «Cómo es hoy» y trata de eliminar los conflictos moviendo permisos, sin que alguna función quede sin nadie. Después activa el control compensatorio y mira cómo baja la gravedad sin que el conflicto desaparezca. Prueba dejar todo en una sola persona.
>
> Las cuatro funciones del proceso de compras: crear proveedor, crear orden de compra, registrar recepción y aprobar pago. Los pares que incluyen el pago son críticos; los demás, altos. El control compensatorio baja un nivel la gravedad, pero no quita el conflicto. Personas y permisos sintéticos.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html#12-lab-2

## Respaldo, recuperación y continuidad del negocio

Un **respaldo** (*backup*) es una copia de los datos para recuperarlos. Una copia que no se ha probado es una esperanza, no un respaldo. Y recuperar los datos no es recuperar el negocio: hay que volver a tener servidores, programas, conexiones y gente. Por eso el tema tiene tres capas:

- **Respaldo**: las copias de los datos.
- **Recuperación ante desastres** (*disaster recovery*, DR): volver a poner en marcha los **sistemas de información** tras una caída grave.
- **Continuidad del negocio** (*business continuity*): que la **empresa** siga funcionando, con o sin esos sistemas, mientras se recuperan. Es más amplia: incluye trabajar en papel, otro local o un proveedor alterno. La norma de referencia es la **ISO 22301**.

Dos números dominan toda la conversación. Se fijan para cada sistema, según qué tanto daño hace la interrupción:

- **RPO** (*Recovery Point Objective*, objetivo de punto de recuperación): cuántos **datos** se pueden perder, medidos en tiempo hacia atrás desde la falla. Si la última copia es de las 02:00 y el sistema falla a las 17:00, se pierden 15 horas de operaciones. El RPO lo determina **cada cuánto se copia**.
- **RTO** (*Recovery Time Objective*, objetivo de tiempo de recuperación): cuánto tiempo puede estar el sistema **fuera de servicio** antes de que el daño sea inaceptable. El RTO lo determina **qué tan rápido se puede volver a levantar** y con qué preparación.

> **Imagínalo así.** Una biblioteca que se inunda. El RPO es hasta qué fecha aparecen los libros devueltos cuando se reabre: si el catálogo se copia cada noche, se pierde a lo sumo un día de movimientos. El RTO es cuánto tarda en reabrir, y no depende de la copia del catálogo sino de si hay un edificio seco, estantes y bibliotecarios listos. Tener la mejor copia del catálogo sirve poco si el edificio tarda un mes en estar listo.

Cuanto más cortos son el RPO y el RTO, más caro es: copiar cada hora o continuamente cuesta más que cada noche, y tener un sitio alterno listo cuesta más que improvisarlo. Lo que se hace es un **análisis de impacto en el negocio** (*Business Impact Analysis*, BIA): se pregunta a los dueños de cada proceso cuánto cuesta cada hora de interrupción y cuánta pérdida de datos soportan, y con eso se clasifican los sistemas en niveles. Algunas prácticas de respaldo:

- **La regla 3-2-1**: tres copias, en dos tipos de soporte distintos, una de ellas fuera de la sede. Una variante moderna agrega una copia **inmutable** (que nadie, ni un administrador, puede borrar ni modificar durante un plazo) y verificar que la restauración funciona sin errores. La razón de la inmutabilidad es el *ransomware*, que cifra también las copias que encuentra conectadas.
- **Copias completas, incrementales y diferenciales**: la completa copia todo; la incremental, solo lo que cambió desde la última copia; la diferencial, lo que cambió desde la última completa. Las incrementales ahorran espacio y tiempo de copia pero alargan la restauración.
- **Probar la restauración**, de verdad y con cronómetro, al menos una vez al año. Es la única prueba que cuenta.
- **El sitio alterno** (*alternate site*): un lugar donde levantar los sistemas si el principal falla, que puede ser **frío** (solo espacio, se instala todo al momento), **tibio** (equipos instalados, sin los datos al día) o **caliente** (copia casi al día, listo para entrar). Hoy es muy común que el sitio alterno sea **la nube**, sin hardware parado.

En Alimentos Ejemplo, la copia completa diaria a las 02:00, la que describe [«Ciclo de vida y gobierno del dato»](https://aaramirez.github.io/ciclo-de-vida-del-dato/13-seguridad-y-cumplimiento.html) y se replica a otra sede, deja un **RPO de hasta 24 horas**: si el ERP falla a las 01:59, se pierde casi un día de facturas y órdenes. Y no hay sitio alterno: el RTO, hasta el simulacro, era una incógnita.

*Diagrama: **RPO y RTO sobre una línea de tiempo.** Dos carriles con un eje de tiempo cada uno: «Hoy» y «Plan». En cada uno, una barra azul sobre el eje mide el RPO (los datos que se pierden entre la última copia y la falla) y una barra naranja bajo el eje mide el RTO (el tiempo hasta recuperar el servicio). Hoy: copia de las 02:00, RPO de hasta 24 horas y RTO medido de 30 horas. Plan: RPO de 1 hora y RTO de 8 horas. Un recuadro dice qué lo logra: copias inmutables y sitio alterno en la nube, la iniciativa I07.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html#12-diagrama-5))

### Práctica (en la terminal): Haz una copia, bórrala, restáurala y comprueba que es igual

*Esta sección tiene código; si no programas, lee este primer párrafo y salta a «Lo técnico de la seguridad».* Vas a repetir en miniatura lo que hizo Octavio: crear un archivo, hacer una copia, borrar el original, restaurar y **comprobar con una huella** (un resumen matemático del contenido, calculado con SHA-256, un algoritmo de huella o *hash*) que lo restaurado es idéntico. La terminal se abre en tu carpeta personal; la carpeta nueva `copia-prueba` se crea ahí y no toca nada más. Los comandos de cada sistema operativo van en su pestaña; ejecuta una línea por vez.

```
# Windows (PowerShell)
mkdir copia-prueba
Set-Content -Path copia-prueba\pedido.txt -Value 'PED-2027-148392 120 cajas US$6.000'
Get-FileHash copia-prueba\pedido.txt -Algorithm SHA256
Compress-Archive -Path copia-prueba\pedido.txt -DestinationPath copia-prueba\copia.zip
Remove-Item copia-prueba\pedido.txt
Expand-Archive -Path copia-prueba\copia.zip -DestinationPath copia-prueba\restaurado
Get-FileHash copia-prueba\restaurado\pedido.txt -Algorithm SHA256

# macOS
mkdir copia-prueba
echo 'PED-2027-148392 120 cajas US$6.000' > copia-prueba/pedido.txt
shasum -a 256 copia-prueba/pedido.txt
tar -czf copia-prueba/copia.tar.gz -C copia-prueba pedido.txt
rm copia-prueba/pedido.txt
mkdir copia-prueba/restaurado
tar -xzf copia-prueba/copia.tar.gz -C copia-prueba/restaurado
shasum -a 256 copia-prueba/restaurado/pedido.txt

# Linux
mkdir copia-prueba
echo 'PED-2027-148392 120 cajas US$6.000' > copia-prueba/pedido.txt
sha256sum copia-prueba/pedido.txt
tar -czf copia-prueba/copia.tar.gz -C copia-prueba pedido.txt
rm copia-prueba/pedido.txt
mkdir copia-prueba/restaurado
tar -xzf copia-prueba/copia.tar.gz -C copia-prueba/restaurado
sha256sum copia-prueba/restaurado/pedido.txt
```

1. Compara la huella (una cadena de 64 letras y números) antes de la copia y después de restaurar. Anota si son iguales.
2. Ahora agrega una línea al archivo restaurado (el original ya lo borraste) y calcula su huella otra vez. Es la huella del archivo «modificado después de la copia».

```
# Windows (PowerShell)
Add-Content -Path copia-prueba\restaurado\pedido.txt -Value 'linea agregada'
Get-FileHash copia-prueba\restaurado\pedido.txt -Algorithm SHA256

# macOS
echo 'linea agregada' >> copia-prueba/restaurado/pedido.txt
shasum -a 256 copia-prueba/restaurado/pedido.txt

# Linux
echo 'linea agregada' >> copia-prueba/restaurado/pedido.txt
sha256sum copia-prueba/restaurado/pedido.txt
```

3. Restaura de nuevo el mismo `.zip` o `.tar.gz` en otra carpeta y compara su huella con la del paso 2.

```
# Windows (PowerShell)
Expand-Archive -Path copia-prueba\copia.zip -DestinationPath copia-prueba\restaurado2
Get-FileHash copia-prueba\restaurado2\pedido.txt -Algorithm SHA256

# macOS
mkdir copia-prueba/restaurado2
tar -xzf copia-prueba/copia.tar.gz -C copia-prueba/restaurado2
shasum -a 256 copia-prueba/restaurado2/pedido.txt

# Linux
mkdir copia-prueba/restaurado2
tar -xzf copia-prueba/copia.tar.gz -C copia-prueba/restaurado2
sha256sum copia-prueba/restaurado2/pedido.txt
```

4. Mide cuánto tardas en hacer los pasos de restauración (con el reloj de tu teléfono). Imagina que no es un archivo sino 800 GB.
5. Cuando termines, borra la carpeta `copia-prueba`.

```
# Windows (PowerShell)
Remove-Item -Recurse copia-prueba

# macOS y Linux
rm -r copia-prueba
```

**Qué observar:** las dos huellas del paso 1 son idénticas: es la **integridad** de la tríada, y así se verifica que una copia es fiel. En el paso 3, la copia restaurada **no incluye** la línea que agregaste después y su huella es la del paso 1, no la del paso 2: es el **RPO**, lo que se pierde desde la última copia. El tiempo del paso 4 es tu **RTO** en miniatura: aquí son segundos porque hay un archivo, un computador listo y nadie más esperando; con un servidor, una base de datos de cientos de gigabytes y once integraciones por reconectar, la misma idea tarda 30 horas. Y fíjate en lo que no hiciste: no probaste la copia hasta el final. En una empresa, esa prueba es lo que hay que programar.

## Lo técnico de la seguridad (a fondo en «Seguridad informática»)

Hasta aquí todo es gestión: quién decide, qué riesgo se acepta, cuánto se tarda en volver. Debajo hay una capa técnica enorme que este curso solo nombra para que el directivo sepa qué pedir: el **cifrado** de los datos en reposo y en tránsito; los **cortafuegos** y la segmentación de redes; la **gestión de parches** (instalar a tiempo las correcciones de seguridad); la **protección de los equipos finales** (*endpoint detection and response*, EDR); el **registro y monitoreo** de eventos (*Security Information and Event Management*, SIEM); las **pruebas de penetración** (*pentesting*, ataques autorizados para encontrar debilidades antes que un atacante); y la **formación de los usuarios**, porque buena parte de los ataques entran por una persona engañada, como en el *phishing* del Anexo A. El curso hermano [«Seguridad informática»](https://aaramirez.github.io/seguridad-informatica/) las explica una por una; los datos personales y sus leyes están en [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html). Una buena pregunta de gerente, que no requiere ser técnico: **«¿qué evidencia tenemos de que funciona?»**, y la respuesta correcta es una prueba, no una factura.

## Un día sin ERP en Alimentos Ejemplo

Octavio eligió el ERP para el primer simulacro por una razón sencilla: es el sistema que sostiene más capacidades de negocio (siete de las doce del [mapa de Lorena](https://aaramirez.github.io/sistemas-de-informacion/10-arquitectura-empresarial.html)), corre en servidores propios sin sitio alterno y de él cuelgan 11 de las 31 integraciones. Lo planeó con Ricardo Sandoval, Valeria Saavedra (dueña de negocio del ERP) y Federico Lagos. Las reglas, escritas el viernes anterior: **no se toca la operación real**; la restauración se hace en servidores de prueba a partir de la copia verdadera; el reloj arranca cuando se declara la falla y se detiene cuando un usuario de compras y uno de finanzas pueden trabajar con el sistema restaurado.

**Jueves 18 de noviembre de 2027, 6:00.** Octavio declara la falla del ERP y dispara el plan. Los cinco tramos, con su duración medida:

*Diagrama: **Un día sin ERP: la barra de tiempo del simulacro.** Una barra horizontal con cinco tramos proporcionales a su duración, de las 6:00 del jueves 18 de noviembre a las 12:00 del viernes 19: 1. activar (1 h: se reúne el equipo, se decide restaurar en lugar de reparar y se avisa a los dueños de área), 2. preparar (8 h: no hay servidor de reemplazo, se arman servidores de prueba, el sistema operativo y la base de datos), 3. traer la copia (3 h: la copia de las 02:00 está en la otra sede y hay que transferirla), 4. restaurar (12 h: la base de datos del ERP, el tramo más largo, resaltado) y 5. reconectar y probar (6 h: se validan los datos, se reconectan las 11 integraciones del ERP y entran a probar compras y finanzas). Debajo, una fila por tramo con su explicación y sus horas, y un recuadro final con la suma: 1 + 8 + 3 + 12 + 6 = 30 horas, el RTO real.* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html#12-diagrama-7))

Las 30 horas de la suma, hasta el viernes 19 a las 12:00, son el **RTO real**: cuánto tarda hoy Alimentos Ejemplo en volver. Se contrasta con lo que cuesta no estar. Un día sin ERP, no se facturan ni se despachan las **8.000 cajas** de un día hábil, unos **US$400 mil** de venta que se atrasa; con 30 horas, la caída toca dos días hábiles. Pedidos como el PED-2027-148392 de Supermercados La Plaza, que llegan por EDI (*Electronic Data Interchange*, intercambio electrónico de datos), se acumulan sin procesar; la factura electrónica no sale; el WMS (*Warehouse Management System*, sistema de gestión de almacenes) no recibe qué preparar. Y, además, el **RPO**: la copia de las 02:00 deja a lo sumo 24 horas sin copia, que en una empresa que despacha 8.000 cajas por día es tener que reconstruir a mano los pedidos y las facturas de todo un día.

*Diagrama: **Un día sin ERP: la cascada.** En el centro, el ERP caído. Hacia la derecha cuatro efectos encadenados: los pedidos del EDI no se procesan, la factura electrónica no sale, el WMS no recibe qué preparar y los camiones no tienen guía de despacho. Cifras al final de la cadena: 8.000 cajas por día sin despachar y unos US$400 mil de venta que se atrasa. Hacia abajo, lo que sigue funcionando (el historiador de planta, el CRM, la tienda en línea sin inventario fresco) y una nota: «cada día de espera se paga en reclamos de las cadenas».* ([ver el diagrama](https://aaramirez.github.io/sistemas-de-informacion/12-seguridad-y-continuidad.html#12-diagrama-6))

El simulacro dejó cuatro hallazgos, que Octavio lleva al comité del martes 23:

1. **Nadie tenía el procedimiento.** El plan estaba en un documento que solo conocía una persona. Un plan de recuperación debe estar impreso o fuera del sistema que se cayó.
2. **Sin sitio alterno, 8 horas se van en preparar la infraestructura.** Es el tramo más fácil de acortar: con un sitio alterno en la nube, ese tiempo baja a casi nada.
3. **La copia estaba, pero nunca se había restaurado completa.** Funcionó, por suerte; también pudo no funcionar. Y la copia estaba en un solo tipo de soporte, sin ser inmutable: un ataque de secuestro de datos que alcance el servidor, alcanzaría la copia local.
4. **Las integraciones son parte de la recuperación.** Restaurar el sistema no es suficiente: las 11 conexiones que salen del ERP hay que reconectarlas y probarlas.

Con esas cifras, las metas del plan son concretas: **RTO de 30 a 8 horas y RPO de 24 a 1 hora**, con la iniciativa I07 de la cartera (copias inmutables y sitio alterno en la nube, US$160 mil de inversión y US$35 mil al año). Es un buen ejemplo de cómo una cifra medida convierte una conversación de opiniones en una decisión: el comité no vota «más seguridad», vota «pasar de 30 a 8 horas por US$160 mil».

> **Un caso real.** En junio de 2017, el programa malicioso **NotPetya**, que se disfrazaba de un ataque de secuestro de datos pero estaba hecho para destruir, entró a la red de la naviera danesa **Maersk** y se propagó en minutos por sus computadores. Según declaró su presidente, Jim Hagemann Snabe, la empresa tuvo que instalar de nuevo unos **4.000 servidores, 45.000 computadores y 2.500 aplicaciones** en unos diez días. La recuperación estuvo a punto de detenerse porque no quedaba ninguna copia limpia de sus controladores de dominio (el servicio que gestiona las cuentas y los permisos de toda la red): se salvó una, en una oficina de Ghana que había quedado desconectada por un corte de energía. La compañía estimó la pérdida entre 250 y 300 millones de dólares. Lecciones para cualquier empresa: la **disponibilidad** puede perderse de golpe y para todos los sistemas a la vez, la copia sirve si está **aislada** de la red atacada, y el único plan de continuidad que cuenta es el que se ha **ensayado**. Fuentes: [The Register](https://www.theregister.com/2018/01/25/after_notpetya_maersk_replaced_everything) y [Wired](https://www.wired.com/story/notpetya-cyberattack-ukraine-russia-code-crashed-the-world/).

## Para cerrar: qué riesgo se acepta

Octavio resume el trabajo con una frase que Ricardo Sandoval escribe en el acta: «Mi trabajo no es decir que no, sino ponerle precio a cada sí». La seguridad no se mide por cuántos controles hay, sino por qué decisiones se toman con los ojos abiertos. Después del simulacro, la dirección sabe que hoy se aceptan 30 horas y 24 horas de datos perdidos; puede aceptarlo, o pagar por cambiarlo, pero ya no puede decir que no lo sabía. El riesgo que se acepta debe tener **nombre y firma**: el comité de tecnología es quien lo firma. En el capítulo 13 la misma lógica cambia de objeto: ya no es «cuánto riesgo» sino «cuánto cuesta todo el ciclo de vida» de un sistema que hay que reemplazar.

La idea clave: **La seguridad de la información es una decisión de negocio sobre qué riesgo se acepta y cuál no.**

### Pruébate

- **Un empleado cambia a mano un precio en una hoja compartida y el error llega a las facturas. ¿Qué propiedad de la tríada se rompió?**
  Respuesta: La integridad: la información dejó de ser exacta. No fue una filtración (confidencialidad) ni una caída (disponibilidad).
- **Una copia se hace a las 02:00 y el servidor falla a las 17:00. ¿Cuántas horas de datos se pierden y qué indicador mide eso?**
  Respuesta: Se pierden 15 horas de operaciones; lo que mide es el RPO (objetivo de punto de recuperación). El RPO máximo de esa política es de 24 horas.
- **Restaurar el ERP tomó 30 horas y la meta es 8. ¿Qué indicador es cada número y qué tramo del simulacro se acorta con un sitio alterno en la nube?**
  Respuesta: Ambos son RTO (el real y el objetivo). El tramo que más se acorta es «preparar», porque el sitio alterno elimina la construcción de servidores desde cero.
- **¿Cuáles son las cuatro formas de tratar un riesgo? Pon un ejemplo de «transferir».**
  Respuesta: Mitigar, transferir, evitar y aceptar. Transferir puede ser un seguro contra ransomware o un contrato en que el proveedor de la nube responde por la disponibilidad hasta un nivel acordado.
- **Una persona puede crear proveedores y aprobar pagos. ¿Qué fraude permite y cómo se compensa si no se la puede separar de una de las dos funciones?**
  Respuesta: Permite crear un proveedor fantasma y pagarle. Se compensa con un control compensatorio, como una revisión mensual independiente de los pagos a proveedores nuevos; reduce el riesgo, pero no lo elimina.
- **¿Por qué una certificación ISO/IEC 27001 no garantiza que una empresa no sea atacada?**
  Respuesta: Porque certifica que existe un sistema de gestión basado en riesgos y que funciona un ciclo de mejora, no que sea invulnerable. Es una prueba de proceso, no de resultado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se detecta un **ransomware** antes de que termine de cifrar los archivos, y qué señales da en la red y en los equipos?
   Pista: busca «ransomware early detection indicators of compromise».
2. ¿Qué es un **plan de respuesta a incidentes** y cuáles son sus fases (preparar, detectar, contener, erradicar, recuperar y aprender)?
   Pista: busca «NIST SP 800-61 incident response lifecycle».
3. ¿Qué diferencia hay entre **hash** (huella), **cifrado** y **firma digital**?
   Pista: busca «hash vs encryption vs digital signature».
4. ¿Qué es la **autenticación de múltiples factores resistente al phishing**, como las llaves de seguridad y las *passkeys*?
   Pista: busca «FIDO2 passkeys phishing-resistant MFA».
5. ¿Qué costos directos e indirectos entran en el **costo de una hora de interrupción** de un sistema (más allá de la venta que se atrasa)?
   Pista: busca «cost of downtime per hour direct indirect costs business impact analysis».

### Para saber más

- [NIST: Cybersecurity Framework](https://www.nist.gov/cyberframework) · marco gratuito, versión 2.0
- [NIST SP 800-34: guía de planificación de contingencia](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) · referencia
- [CISA: guía contra el ransomware](https://www.cisa.gov/resources-tools/resources/stopransomware-guide) · guía práctica
- [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/) · curso hermano sobre la parte técnica
