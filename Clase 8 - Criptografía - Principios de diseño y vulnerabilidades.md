---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: "2026-10-19"
FechaClase: ""
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
temas:
  - Principios de diseño de seguridad
  - Saltzer & Schroeder
  - Menor privilegio
  - Fail-safe defaults
  - Economía de mecanismo y superficie de ataque
  - Mediación completa
  - Diseño abierto
  - Separación de privilegios
  - Mecanismo menos común y defensa en profundidad
  - Aceptabilidad psicológica
  - Amenaza, vulnerabilidad y riesgo
  - Tipos de amenazas
  - Tipos de vulnerabilidades
  - CVE y MITRE
  - Zero-day
  - CWE Top 25
  - OWASP Top 10
  - Responsabilidad compartida en la nube
  - Threat modeling
  - STRIDE y DFD
---
# Clase 8 - Criptografía - Principios de diseño y vulnerabilidades

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

## Resumen

La clase tiene tres bloques. Primero, los **principios de diseño** de Saltzer & Schroeder: reglas guía de alto nivel para que un sistema sea seguro por construcción, no por parches. Segundo, el vocabulario de **amenazas, vulnerabilidades y riesgo**, y los catálogos públicos que las registran (CVE, CWE, OWASP). Tercero, el **threat modeling**: una técnica sistemática para encontrar amenazas en un diseño antes de que alguien las explote, con STRIDE cruzado contra un diagrama de flujo de datos.

La idea que une los tres bloques: los principios dicen *cómo* diseñar, los catálogos dicen *qué* suele salir mal y el threat modeling es el procedimiento para revisar un diseño concreto contra ambos.

## Fuentes y alcance

- Diapositivas de la clase 8 (archivado en `Pasados/A4C1/Criptografia_y_Seguridad/teoricas/Clase 08 - Principios de Diseño de Seguridad y Vulnerabilidades.pdf`), 54 páginas.
- Lectura indicada por la cátedra: Matt Bishop, *Computer Security: Art and Science* (ver la aclaración sobre capítulos en la sección 10).
- Fuente original de los principios: J. Saltzer y M. Schroeder, *The Protection of Information in Computer Systems*, Proceedings of the IEEE, 1975.

> [!info] Falta la grabación de Wispr Flow
> Al armar esta nota el conector de Wispr Flow no devolvió **ninguna** reunión ni nota (tampoco las de las clases 6 y 7, que sí existían). Esta versión se basa solo en las diapositivas y en fuentes externas verificadas. Cuando esté el link compartido de la grabación de la clase 8, se completa con lo que se dijo en clase.

## Notas

### 1. Qué es un principio de diseño

Según las diapositivas, los principios de diseño:

- Son **bases** que promueven un diseño robusto y seguro.
- Son **guías de alto nivel**: hay que adaptarlas a cada sistema, no aplicarlas como receta.
- Se apoyan en las recomendaciones de los **modelos de seguridad** de la [clase 6](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md).
- Se aplican en **todas las capas** donde funciona el sistema: políticas y personas, seguridad física, red, equipos, aplicación y dispositivo.
- Deben ser **simples y restrictivos**.
- No pueden perder de vista **quién** los implementa y usa. La slide lo muestra con el diagrama de personas, procesos y tecnología: tecnología y procesos sin personas generan alienación; personas y tecnología sin procesos, caos; personas y procesos sin tecnología, frustración.

### 2. Los principios de Saltzer & Schroeder

Saltzer y Schroeder los propusieron en 1975 para el diseño de sistemas operativos seguros (el contexto era Multics). Resultaron aplicables a sistemas en general y hoy son la base de muchas buenas prácticas.

| # | Principio (slide) | Nombre original | Idea en una línea |
|---|---|---|---|
| 1 | Menor privilegio | *Least privilege* | Cada sujeto tiene solo los accesos que necesita para su tarea |
| 2 | Fallar de forma segura | *Fail-safe defaults* | Por defecto se deniega; ante una falla, el sistema queda en un estado seguro |
| 3 | Simplicidad | *Economy of mechanism* | Mecanismos chicos y simples, más fáciles de verificar |
| 4 | Mediación completa | *Complete mediation* | Todo acceso a todo objeto pasa por el control |
| 5 | Sistema abierto | *Open design* | La seguridad no depende de que el diseño sea secreto |
| 6 | Segregación de tareas | *Separation of privilege* | Una acción crítica requiere más de una parte (dos llaves) |
| 7 | Mecanismos exclusivos | *Least common mechanism* | Minimizar los mecanismos compartidos entre usuarios |
| 8 | Menor asombro | *Psychological acceptability* | El control tiene que ser fácil de usar bien |

#### 2.1 Menor privilegio

Un sujeto debe tener **solo** el acceso necesario para hacer su trabajo, y durante el tiempo que lo necesita.

**Ejemplo de la slide:** en un sistema con información financiera de clientes, quien atiende el teléfono y agenda reuniones no necesita ver esa información. El administrador de cuentas sí, pero **solo la de las cuentas que administra**.

Es el mismo ejemplo del *account manager* de la [clase 6](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md): el rol solo no alcanza; hace falta una condición que restrinja el acceso a sus propios clientes.

#### 2.2 Fallar de forma segura (*fail-safe defaults*)

El original dice: "la situación por defecto es la falta de acceso". El acceso se basa en **permisos explícitos**, no en exclusiones.

- Las **listas de permitidos** (*allowlists*) son mejores que las listas de excluidos (*denylists*): lo que no se previó queda bloqueado.
- No se abren puertos innecesarios.
- No hay cuentas por defecto con contraseña conocida.
- Si falla un proceso o un control de seguridad, el sistema pasa a un **estado seguro**.

**Ejemplo de la slide:** si el sistema de autenticación no puede conectarse a la base de datos para verificar un permiso, **rechaza** el pedido.

> [!note] Dos ideas en un mismo principio
> La slide mezcla dos cosas relacionadas. *Fail-safe defaults* (Saltzer & Schroeder) es "denegar por defecto". "Ante una falla, quedar en estado seguro" se suele llamar *fail-secure*. Bishop las agrupa en el mismo principio: si un sujeto no puede completar una acción, debe deshacer los cambios parciales para que el sistema siga en un estado seguro.

#### 2.3 Simplicidad (*economy of mechanism*)

- Evitar arquitecturas sofisticadas para los controles de seguridad.
- Más complejidad significa más riesgo de errores y más dependencia de otros componentes.
- Busca reducir la **superficie de ataque**, incluida la complejidad de los datos.

La slide lo baja a control de acceso: reducir al mínimo la cantidad de tuplas $(\text{sujeto}, \text{acceso}, \text{objeto})$. Cada tupla es un acceso que puede explotarse; menos accesos disponibles para un sujeto significa menos riesgo.

La slide de *attack surface layers* clasifica los activos que forman la superficie de ataque: gestionados (endpoints, servidores, red, móviles, sitios), desconocidos (shadow IT, repositorios, credenciales sin usar), de terceros (proveedores, SaaS, APIs) y efímeros (entornos virtuales y de desarrollo, BYOD).

#### 2.4 Mediación completa

Si hay un control, se aplica a **todas** las interacciones que alcanza. Son problemas potenciales:

- Controlar solo una muestra de las transacciones.
- Controles al azar.
- Entidades que quedan por fuera del control.

![Mediación parcial y completa](Attachments/Cripto-C8-mediacion-completa.png)

*Diapositiva 10. Con mediación parcial, X puede llegar a Y sin pasar por el mediador.*

> [!note] Lo que agrega el original
> Saltzer & Schroeder también exigen que el permiso se verifique **en cada acceso**, no una sola vez. Si el sistema guarda en caché una decisión, tiene que saber invalidarla cuando cambian los permisos. Ejemplo típico: en Unix, los permisos de un archivo se chequean al hacer `open()`; si después se revoca el permiso, el proceso que ya tiene el descriptor puede seguir leyendo.

#### 2.5 Sistema abierto (*open design*)

- La seguridad **no** debe basarse en mantener oculto el diseño.
- Todo secreto que conoce al menos una persona puede revelarse.
- En cifrado, lo secreto es la **clave**, que se cambia seguido; el algoritmo es público. Es el principio de Kerckhoffs de la [clase 2](Criptografia%20y%20seguridad%20Clase%202%20-%20Cifrado.md).
- Lo mismo vale para los controles de seguridad.

#### 2.6 Segregación de tareas (*separation of privilege*)

Ninguna tarea crítica queda bajo el control de un solo sujeto. Más de un sujeto participa, de modo que haya control entre partes.

Se aplica muchas veces con **oposición de intereses**: las partes tienen objetivos opuestos y el equilibrio evita el abuso.

**Ejemplo de la slide:** en un proceso de ventas con descuentos, el vendedor pide aprobación del descuento. Al vendedor le conviene descontar mucho para cerrar la venta; al financiero que aprueba, descontar lo menos posible. La oposición de intereses frena el abuso.

Es el *maker-checker* de Clark-Wilson en la [clase 6](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md).

#### 2.7 Mecanismos exclusivos

La slide dice:

- Evitar que distintos mecanismos compartan recursos, algoritmos y hardware.
- Es el principio de **defensa en profundidad**.
- Diseñar controles compensatorios, de mitigación o de reacción que se activen si otro control falla o es superado.

**Ejemplo de la slide:** hay segregación de tareas y menor privilegio, pero una vulnerabilidad permite cerrar una venta sin las autorizaciones. ¿Qué controles monitorean esa situación? ¿Cómo se crean alertas que bloqueen la transacción? ¿Se puede pedir una confirmación?

> [!bug] La slide junta dos principios distintos
> El séptimo principio de Saltzer & Schroeder es ***least common mechanism***: "minimizar los mecanismos compartidos (especialmente variables compartidas), porque representan un posible camino de información entre usuarios". Habla de **aislamiento entre usuarios**: un recurso compartido (un `/tmp` común, una caché, un mismo proceso) puede filtrar información o ser el punto donde un usuario afecta a otro.
>
> **Defensa en profundidad** es otra idea, que no está entre los ocho originales: poner varias capas de control independientes para que, si una falla, otra detenga el ataque. Se parecen porque las dos piden no depender de un único mecanismo, pero una es sobre aislamiento y la otra sobre redundancia. Para el parcial conviene saber las dos y no confundirlas.
>
> Fuente: Saltzer & Schroeder (1975), sección I.A.3.

#### 2.8 Menor asombro (*psychological acceptability*)

- El peor enemigo de un diseño de seguridad es el **usuario no alineado**.
- Si alguien tiene que elegir entre seguridad y cumplir con su trabajo, elige lo segundo.
- Los controles tienen que ser simples de usar, incluso para alguien sin conocimientos técnicos, y no complicar los procesos del negocio.
- La concientización sobre el valor de la seguridad es clave para que el control se acepte.

El nombre "menor asombro" (*least astonishment*) es el que usa Bishop en su libro: el mecanismo debe comportarse como el usuario espera. En el original se llama *psychological acceptability*.

### 3. Ejercicio: caso aplicación web

**Enunciado (slide 16):**

- Sistema de ventas en un servidor Linux.
- Web server con páginas PHP que se conecta a una base Postgres instalada **en el mismo servidor**.
- La autenticación y gestión de usuarios la maneja una API interna, también en ese servidor. Usa la **misma base y el mismo schema**, con tablas dedicadas.
- La base tiene **un único schema y un solo usuario**.
- **Todos los procesos corren como root.**

> [!example] Resolución propia (no es la de la cátedra)
> | Principio | Problema en el caso | Mejora |
> |---|---|---|
> | Menor privilegio | Todo corre como root: si se explota el PHP, el atacante controla el servidor entero | Un usuario de sistema por servicio, sin privilegios; el web server solo puede leer su directorio |
> | Menor privilegio | Un solo usuario de base: la app de ventas puede leer y modificar las tablas de credenciales | Un usuario de base por servicio, con permisos solo sobre sus tablas |
> | Mecanismo menos común | Web, API de autenticación y base comparten servidor, schema y usuario: comprometer una parte compromete todo | Separar schemas (o bases) y, si se puede, servidores o contenedores |
> | Defensa en profundidad | No hay segunda barrera si cae la aplicación | Firewall que solo exponga el puerto web; base escuchando solo en local o red interna; logs y alertas |
> | Fail-safe defaults | No se sabe qué pasa si la API de autenticación no responde | Que la aplicación rechace el pedido ante cualquier error de la API |
> | Mediación completa | El PHP podría consultar las tablas de usuarios directamente, sin pasar por la API | Que el único camino a las credenciales sea la API |
> | Simplicidad | Muchos accesos posibles: todos los procesos pueden todo | Reducir las tuplas (sujeto, acceso, objeto) a las necesarias |
> | Segregación de tareas | El mismo usuario administra la app y la base | Separar administración de la base y de la aplicación |
>
> Lo más grave es la combinación de **root** con **un solo usuario de base**: una sola vulnerabilidad (por ejemplo, una inyección SQL o de comandos en el PHP) da acceso a todo.

### 4. Amenaza, vulnerabilidad y riesgo

- **Amenaza** (*threat*): cualquier elemento que pueda afectar la confidencialidad, integridad o disponibilidad.
- **Vulnerabilidad**: una debilidad en un activo o grupo de activos que un atacante puede aprovechar para lograr un acceso que no tiene permitido.
- **Riesgo**: lo que se genera cuando una amenaza y una vulnerabilidad se combinan.

$$\text{amenaza} + \text{vulnerabilidad} = \text{riesgo}$$

Sin vulnerabilidad, la amenaza no tiene por dónde entrar; sin amenaza, la vulnerabilidad no se explota.

### 5. Tipos de amenazas

Se pueden clasificar con varios criterios:

| Criterio | Categorías | Ejemplos de la slide |
|---|---|---|
| Origen | Internas / externas | Empleado que comete fraude, falla de un equipo / grupo criminal, huracán hacia el datacenter |
| Agente | Humano / ambiental / tecnológico | Hacker, administrador que se equivoca / inundación / fuente de servidor que se quema |
| Intención | Maliciosa / no maliciosa | Ataque intencional / daño sin intención |
| Impacto | Ver abajo | |

Según el **impacto**:

- Destrucción de la información (disponibilidad).
- Corrupción de la información (integridad).
- Revelación de información (confidencialidad).
- Robo del servicio, sin afectar a otros usuarios (fraude).
- Denegación de servicio (disponibilidad).
- Elevación de privilegios (bypass de ACL).
- Uso ilegal, para lograr otros objetivos.

### 6. Tipos de vulnerabilidades

![Tipos de vulnerabilidades](Attachments/Cripto-C8-tipos-vulnerabilidades.png)

*Diapositiva 23. Las doce categorías que desarrollan las slides siguientes.*

| Categoría | Qué es | Ejemplo de la slide |
|---|---|---|
| Código fuente | Fallas en el código de la app, librerías o herramientas; controles o lógica deficientes | |
| Componentes mal configurados | Sistemas configurados mal o con opciones de seguridad insuficientes | La forma **más común** en la nube |
| Configuraciones de confianza | Relaciones de confianza que no validan su uso o no revalidan al sujeto | NFS no valida al usuario antes de dar acceso a archivos |
| Prácticas de credenciales débiles | Políticas de contraseña inseguras, credenciales expuestas, falta de MFA | |
| Falta de cifrado fuerte | Algoritmos débiles que permiten robar las claves | |
| Insider | Alguien que incumple las reglas para dañar o cometer fraude | |
| Vulnerabilidad psicológica | Causas humanas sin intención; ingeniería social; amenazas a empleados | |
| Autenticación inadecuada | Procedimientos de autenticación débiles, no por las credenciales en sí | Reseteo con preguntas triviales o información pública; falta de fail-safe |
| Fallas de inyección | Código inyectado que hace que la app haga otra cosa | Backdoors que saltean controles de red o autenticación |
| Exposición de datos sensibles | Cualquier exposición de datos confidenciales | Errores que muestran información interna, tachos de basura con documentos, impresoras con papeles sin retirar |
| Monitoreo y logs insuficientes | Falta de visibilidad, de alertas o de análisis de los eventos | |
| Multi-tenancy compartida | Recursos compartidos entre organizaciones sin aislamiento lógico | Una computadora con dos usuarios que guardan datos en `/tmp` |

El ejemplo de NFS: en su modo clásico (`AUTH_SYS`), el servidor confía en el UID que declara el cliente. Quien controle una máquina cliente puede hacerse pasar por cualquier usuario. Es una relación de confianza que no revalida al sujeto.

El último ejemplo (`/tmp` compartido) es justamente lo que previene el principio de **mecanismo menos común** de la sección 2.7.

### 7. Catálogos de vulnerabilidades

#### CVE y MITRE

- **CVE** (*Common Vulnerabilities and Exposures*) asigna un identificador único a cada vulnerabilidad publicada, para que fabricantes, usuarios y herramientas hablen de lo mismo.
- Formato: `CVE-YYYY-NNNN…`.

> [!bug] Qué significa el año y quién maneja CVE
> La slide dice que YYYY es el año en que se **descubrió** la vulnerabilidad y que NNNNN tiene cinco dígitos. Según la FAQ del programa CVE:
> - YYYY es el año en que se **asignó** el ID, o el año en que la vulnerabilidad se hizo pública si fue antes. La FAQ aclara que el año **no** indica cuándo se descubrió.
> - Desde el 1/1/2014 la parte numérica tiene **4 o más dígitos** (antes eran exactamente 4).
>
> Tampoco es exacto que "el gobierno de EE. UU. creó una organización": MITRE es una organización sin fines de lucro que **opera** el programa CVE. El programa lo **financia** el gobierno, a través de DHS y CISA.
>
> Fuente: [FAQ del programa CVE](https://www.cve.org/Resources/Media/Archives/OldWebsite/about/faqs.html).

**Cantidad de CVE por año** (slide 31, tomada de cve.org): de unos 6.500 por año en 2005–2016 se pasó a 14.645 en 2017, 28.961 en 2023 y 40.077 en 2024. La slide anota **75.242 en 2026 hasta octubre**.

> [!note] Dato de 2025 y 2026
> La tabla de la slide no incluye 2025. Según el análisis de Jerry Gamblin, en 2025 se publicaron **48.185** CVE (sin contar los rechazados). El número de 2026 de la slide no lo pude verificar porque la página de métricas de cve.org no cargó. [Fuente 2025](https://jerrygamblin.com/2026/01/01/2025-cve-data-review/).

**Dos ejemplos de la clase:**

| CVE | Nombre | Qué es |
|---|---|---|
| CVE-2021-44228 | Log4Shell | Log4j 2 resolvía búsquedas JNDI dentro de los mensajes que logueaba. Un atacante que lograba que se logueara un texto suyo podía hacer que el servidor cargara y ejecutara código desde un servidor LDAP remoto. CWEs asociadas: 502 (deserialización de datos no confiables), 400 y 20 (validación de entrada) |
| CVE-2014-0160 | Heartbleed | OpenSSL 1.0.1 a 1.0.1f no validaba la longitud en la extensión Heartbeat de TLS/DTLS. El atacante pedía más bytes de los que mandaba y recibía hasta 64 KB de memoria del proceso por pedido, que podía incluir claves privadas y contraseñas |

#### Zero-day

- Un **exploit** es el programa que usa una vulnerabilidad para generar una brecha de seguridad.
- No todas las vulnerabilidades se pueden explotar fácilmente.
- Mientras no se reportan ni publican, se llaman **zero-day**.
- Los exploits zero-day valen mucho en el mercado porque no hay prevención para ellos.

> [!note] Precisión sobre "zero-day"
> El término alude a que el fabricante tuvo **cero días** para corregirla: es una vulnerabilidad que el fabricante no conoce o para la que todavía no hay parche. Puede seguir siendo explotable aunque ya tenga CVE si nadie instaló la corrección; en ese caso se habla de *n-day*.

Las slides 35 y 36 muestran la lista de precios de **Zerodium**, un comprador de exploits.

> [!note] Zerodium ya no opera
> En enero de 2025 Zerodium reemplazó su sitio por una página con solo su clave PGP y figura como cerrada. Sus precios máximos publicados llegaron a US$ 2.500.000 por una cadena de exploits para Android sin interacción del usuario (2019). [Wikipedia](https://en.wikipedia.org/wiki/Zerodium).

#### CWE

**CWE** (*Common Weakness Enumeration*) cataloga las **debilidades** del software que dan lugar a las vulnerabilidades. CVE identifica un caso concreto ("este bug en esta versión de este producto"); CWE, la clase de error ("inyección SQL").

Cada año MITRE publica el **Top 25** de debilidades más peligrosas. La slide muestra el de **2023**:

| # (2023) | CWE | Qué es |
|---|---|---|
| 1 | CWE-787 Out-of-bounds Write | Escribir fuera de los límites de un buffer (*buffer overflow*). Puede corromper datos, colgar el programa o ejecutar código |
| 2 | CWE-79 Cross-site Scripting | Código malicioso en un link o pedido que termina ejecutándose en el navegador de la víctima |
| 3 | CWE-89 SQL Injection | Falta de control sobre la entrada del usuario, que permite ejecutar SQL en la base |
| 4 | CWE-416 Use After Free | Ver la corrección abajo |
| 5 | CWE-78 OS Command Injection | Falta de control sobre la entrada del usuario, que permite ejecutar comandos del sistema operativo |

> [!bug] Use After Free está mal definido en la slide
> La slide 41 dice: "un recurso compartido que no es limpiado (wiped) entre usos de distintos usuarios". Eso es otra debilidad: **CWE-226**, información sensible que queda en un recurso reutilizado.
>
> **Use After Free (CWE-416)** es usar memoria **después de liberarla**. El programa hace `free(p)` y después vuelve a usar `p`. Mientras tanto, esa memoria puede haberse asignado a otra cosa, así que leer o escribir por `p` corrompe los datos nuevos. Si el atacante controla qué se asigna en ese lugar, puede llegar a ejecutar código. El diagrama de la propia slide (dos punteros a la misma memoria, uno liberado) sí corresponde a UAF.
>
> Fuente: [CWE-416 en MITRE](https://cwe.mitre.org/data/definitions/416.html).

> [!note] Lista más reciente
> En el **Top 25 de 2025** el orden cambió: 1. XSS (79), 2. SQL injection (89), 3. CSRF (352), 4. Missing Authorization (862), 5. Out-of-bounds Write (787), 6. Path Traversal (22), 7. Use After Free (416), 8. Out-of-bounds Read (125), 9. OS Command Injection (78), 10. Code Injection (94). [CWE Top 25 2025](https://cwe.mitre.org/top25/archive/2025/2025_cwe_top25.html).

#### OWASP Top 10

**OWASP** es una organización enfocada en la seguridad de aplicaciones web. Publica periódicamente las vulnerabilidades web más comunes y buenas prácticas para prevenirlas. La slide compara las ediciones **2017 y 2021**: en 2021 *Broken Access Control* pasa al primer puesto, Injection baja al tercero (y absorbe a XSS), y aparecen *Insecure Design*, *Software and Data Integrity Failures* y *SSRF*.

> [!note] Ya existe la edición 2025
> OWASP Top 10:2025: A01 Broken Access Control, A02 Security Misconfiguration, A03 Software Supply Chain Failures, A04 Cryptographic Failures, A05 Injection, A06 Insecure Design, A07 Authentication Failures, A08 Software or Data Integrity Failures, A09 Security Logging & Alerting Failures, A10 Mishandling of Exceptional Conditions. [OWASP Top 10:2025](https://top10.owasp.org/2025/0x00_2025-Introduction/).

#### OWASP Cloud Top 10 y responsabilidad compartida

La nube es un conjunto de servicios externos donde el proveedor previene, evalúa y corrige vulnerabilidades, **pero no todas**. Los principales problemas de seguridad en la nube vienen de:

- Malas prácticas, sobre todo malas configuraciones.
- Desconocimiento.
- Problemas en lo que el cliente despliega.
- Uso de software con vulnerabilidades conocidas.

![Modelo de responsabilidad compartida de AWS](Attachments/Cripto-C8-responsabilidad-compartida.png)

*Diapositiva 45. El proveedor es responsable de la seguridad **de** la nube; el cliente, de la seguridad **en** la nube.*

El proveedor se encarga del hardware, la infraestructura global y los servicios base (cómputo, almacenamiento, base de datos, red). El cliente se encarga de sus datos, aplicaciones, identidades y accesos, configuración del sistema operativo, red y firewall, y del cifrado. Por eso la mala configuración es la vulnerabilidad más común en la nube: cae del lado del cliente.

### 8. Threat modeling

Es una técnica de ingeniería para entender las amenazas, ataques, vulnerabilidades y contramedidas que pueden afectar a una aplicación. Se usa para **mejorar el diseño** y reducir el riesgo antes de un ataque.

El ciclo de Microsoft que muestra la slide: **definir → diagramar → identificar → mitigar → validar**, y volver a empezar.

#### STRIDE

Modelo desarrollado en Microsoft para identificar amenazas. Cada letra es un tipo de amenaza y la propiedad de seguridad que viola:

![Modelo STRIDE](Attachments/Cripto-C8-stride.png)

*Diapositiva 49.*

| Letra | Amenaza | Propiedad violada | Ejemplo |
|---|---|---|---|
| S | *Spoofing*, suplantación | Autenticación | Usar credenciales robadas para entrar como otro usuario |
| T | *Tampering*, manipulación | Integridad | Modificar datos en disco, en la red o en memoria |
| R | *Repudiation*, repudio | No repudio | Negar haber hecho una operación cuando no hay forma de probarla |
| I | *Information disclosure*, divulgación | Confidencialidad | Un mensaje de error que muestra la cadena de conexión a la base |
| D | *Denial of service* | Disponibilidad | Agotar los recursos que hacen falta para dar el servicio |
| E | *Elevation of privilege* | Autorización | Que un usuario común logre hacer acciones de administrador |

Cada letra conecta con una clase anterior: S con [autenticación](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md), T con [MACs](Clase%203%20-%20Criptografia%20-%20MACs%20y%20modo%20autenticado.md), R con [firma digital](Clase%204%20-%20Criptograf%C3%ADa%20-%20Cifrado%20asim%C3%A9trico%20y%20Firma%20digital.md), I con cifrado, E con [control de acceso](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md).

#### Diagrama de flujo de datos (DFD)

STRIDE se usa junto con un **DFD**, que representa las partes del sistema en cuatro categorías:

- **Procesos:** contenedores, procesos ejecutables.
- **Entidades externas:** personas u otros sistemas.
- **Flujos de datos:** comunicaciones entre procesos.
- **Almacenamientos de datos:** archivos, bases de datos, secretos.

Para cada elemento del DFD se cruzan las amenazas de STRIDE que le aplican:

![Cruce de DFD con STRIDE](Attachments/Cripto-C8-dfd-stride.png)

*Diapositiva 51.*

| Elemento | S | T | R | I | D | E |
|---|---|---|---|---|---|---|
| Entidad externa | ✓ | | ✓ | | | |
| Proceso | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Almacenamiento | | ✓ | ? | ✓ | ✓ | |
| Flujo de datos | | ✓ | | ✓ | ✓ | |

Cómo leer la tabla:

- Una **entidad externa** puede ser suplantada o negar lo que hizo, pero no la controlamos, así que no tiene sentido hablar de manipularla.
- Un **proceso** puede sufrir las seis amenazas.
- Un **almacenamiento** o un **flujo** no tienen identidad propia, así que no aplica suplantación; sí se pueden alterar, leer o bloquear.
- El "?" de repudio en almacenamiento: aplica cuando lo que se guarda son **logs**. Si un atacante puede modificar el log de auditoría, puede borrar la prueba de lo que hizo. (Lectura según el material de Microsoft y Shostack, no explicada en la slide.)

Por cada riesgo identificado hay que decidir cómo gestionarlo: **eliminarlo, mitigarlo, compensarlo o aceptarlo**.

#### Proceso de OWASP

OWASP plantea un modelo parecido al de Microsoft:

1. **Definir el alcance** del análisis: que cubra lo suficiente de la aplicación sin excederse.
2. **Determinar las amenazas.**
3. **Definir contramedidas y mitigaciones.**
4. **Revisar** el trabajo, los cambios, y volver a empezar.

El ejemplo de la slide 53 es el alcance de un sistema de biblioteca universitaria con tres tipos de usuarios (estudiantes, personal y bibliotecarios), con documento, dueño, participantes y revisor.

### 9. Cómo se conectan los principios con las vulnerabilidades

| Vulnerabilidad o amenaza | Principio que la previene |
|---|---|
| Inyección (SQL, comandos, XSS) | Mediación completa: validar toda entrada, no solo algunas |
| Procesos corriendo como root | Menor privilegio |
| Componentes mal configurados, puertos abiertos, cuentas por defecto | Fail-safe defaults |
| Seguridad por oscuridad | Diseño abierto |
| Insider que aprueba su propia operación | Separación de privilegios |
| `/tmp` compartido, multi-tenancy sin aislamiento | Mecanismo menos común |
| Usuarios que esquivan controles incómodos | Aceptabilidad psicológica |
| Monitoreo insuficiente | Defensa en profundidad: controles de detección y reacción |

Esta tabla es una síntesis propia para repasar, no una slide de la clase.

### 10. Lectura recomendada

La slide indica Bishop, *Computer Security: Art and Science*, "capítulos 12-13", y el proceso de threat modeling de OWASP.

> [!bug] Capítulos de Bishop
> En la 2ª edición (2018), los capítulos 12 y 13 son *Cipher Techniques* y *Authentication*, que corresponden a la clase 7. Los temas de esta clase están en el **capítulo 14, *Design Principles***, y en el **capítulo 24, *Vulnerability Analysis***. Es probable que la slide se haya copiado de la clase anterior o use la numeración de la 1ª edición. [Índice de la 2ª edición (InformIT)](https://www.informit.com/store/computer-security-art-and-science-9780134097183).

## Preguntas de repaso

1. ¿Por qué una *allowlist* cumple mejor *fail-safe defaults* que una *denylist*?
2. ¿Qué principio se viola si el sistema verifica permisos solo en una muestra de las transacciones?
3. ¿Qué diferencia hay entre *least common mechanism* y defensa en profundidad?
4. ¿Por qué el principio de diseño abierto no contradice mantener la clave en secreto?
5. ¿Cómo funciona el control por oposición de intereses? Dar un ejemplo distinto al de los descuentos.
6. En el caso de la aplicación web, ¿qué cambio reduce más el impacto de una inyección SQL en el PHP?
7. ¿Qué es un riesgo y por qué no alcanza con tener una amenaza?
8. ¿Qué diferencia hay entre un CVE y un CWE?
9. ¿Qué indica el año en `CVE-2021-44228`?
10. ¿Qué es un *use after free* y en qué se diferencia de no limpiar un recurso reutilizado?
11. ¿Por qué un zero-day vale más que un exploit de una vulnerabilidad ya publicada?
12. En el modelo de responsabilidad compartida, ¿de quién es la culpa de un bucket mal configurado?
13. ¿Qué propiedad viola cada letra de STRIDE?
14. ¿Por qué no aplica *spoofing* a un flujo de datos en el cruce DFD × STRIDE?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 6 - Políticas y control de acceso](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md) — menor privilegio, separación de funciones y Clark-Wilson son la base de varios principios.
- [Clase 7 - Autenticación](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md) — la S de STRIDE y las vulnerabilidades de credenciales y autenticación inadecuada.
- [Clase 4 - Cifrado asimétrico y firma digital](Clase%204%20-%20Criptograf%C3%ADa%20-%20Cifrado%20asim%C3%A9trico%20y%20Firma%20digital.md) — la firma digital da el no repudio que ataca la R de STRIDE.
- [Clase 3 - MACs y modo autenticado](Clase%203%20-%20Criptografia%20-%20MACs%20y%20modo%20autenticado.md) — los MACs detectan el *tampering*.
- [Bibliografía de Criptografía](Cripto%20-%20Bibliograf%C3%ADa.md) — Bishop caps. 14 y 24 y *24 Deadly Sins of Software Security* para esta clase.
- [Práctica 8 - Principios de diseño y flujo de información](Práctica%208%20-%20Criptografía%20-%20Principios%20de%20diseño%20y%20flujo%20de%20información.md) — reconocer qué principio se viola, con los ejercicios de la Guía 8
- [Práctica 9 - Vulnerabilidades y pentest](Práctica%209%20-%20Criptografía%20-%20Vulnerabilidades%20y%20pentest.md) — las CWE de esta clase como hipótesis con prueba y mitigación

<!-- notas-relacionadas:fin -->
