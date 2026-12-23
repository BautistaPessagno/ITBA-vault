---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: "2026-11-06"
FechaClase: "2026-11-05"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
temas:
  - Ciclo de protección de la información
  - Data governance
  - Ciclo de vida del dato
  - Ley 25.326, GDPR, HIPAA, PCI DSS, SOX
  - Roles sobre los datos
  - Clasificación, inventario y etiquetado
  - Datos en reposo, en tránsito y en uso
  - Enforcement en compilación y en ejecución
  - KEK-DEK y HSM
  - Claves en la nube (SMK, CMK, BYOK, HYOK)
  - Cifrado de memoria (TME, TME-MK)
  - Cifrado homomórfico
  - Cumplimiento y retención
  - DLP
  - Respuesta ante incidentes
---
# Clase 11 - Criptografía - Protección de datos

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

## Resumen

La clase arranca con una pregunta: si la política dice "un empleado no puede ver los sueldos de otros", ¿alcanza con el control de acceso del sistema de RR.HH.? No, porque el dato **sale** del sistema (backups, Excel, Drive, mail, la nube). Para protegerlo hay que seguirlo en todo su recorrido. Eso ordena la clase en un **ciclo de seis etapas**: **gobierno** (quién decide y qué regulaciones aplican), **descubrimiento** (qué datos hay, dónde y cómo se clasifican), **protección** (cifrado en reposo, en tránsito y en uso, y *enforcement*), **cumplimiento** (auditoría y retención), **detección** (DLP) y **respuesta** ante incidentes.

## Fuentes y alcance

- Slides: `Pasados/A4C1/Criptografia_y_Seguridad/teoricas/Clase 11 - Protección de datos.pdf` (50 slides). Clase del 05/11/2026.
- **No hay grabación**: el conector de Wispr Flow volvió a devolver vacío el 06/11 (ni reuniones, ni notas, ni carpetas). Si aparece el link compartido o la transcripción, se suma acá.
- Lo que no está en las slides es desarrollo propio, verificado contra la fuente que se cita, y está marcado.

## Notas

### 1. El problema: el control de acceso no alcanza

Política: *un empleado no puede ver los sueldos de otros empleados*. ¿Dónde pondrías controles?

![Recorrido del dato de sueldos](Attachments/Cripto-C11-flujo-sueldos.png)

El dato nace en la **base de RR.HH.**, lo usa la **app de RR.HH.**, se exporta a **Excel**, se sube a **Drive**, viaja por **mail** y termina en la **nube**; y en el camino hay **backups**. El control de acceso de la app cubre un solo nodo.

> [!important] Idea central de la clase
> "Los controles de acceso en un sistema **son parte de la solución, pero no son suficientes**." Hay que proteger el dato en **cada lugar y cada estado** por el que pasa.

Una respuesta completa: clasificar el dato como confidencial; cifrar la base y los backups (reposo); TLS en la app y en el mail (tránsito); etiquetar el Excel para que el Drive y el mail lo reconozcan (DLP); restringir quién puede exportar; registrar accesos y alertar (detección).

### 2. Ciclo de la protección de la información

![Ciclo de la protección de la información](Attachments/Cripto-C11-ciclo-proteccion.png)

| Etapa | Pregunta que responde | Sección |
|---|---|---|
| **Gobierno** (*Govern*) | ¿Quién decide y qué reglas aplican? | §3 |
| **Descubrimiento** (*Discover*) | ¿Qué datos tengo, dónde están, cuán sensibles son? | §4 |
| **Protección** (*Protect*) | ¿Cómo los protejo en cada estado? | §5 |
| **Cumplimiento** (*Comply*) | ¿Puedo demostrar que cumplo? | §6 |
| **Detección** (*Detect*) | ¿Me doy cuenta cuando falla una política? | §7 |
| **Respuesta** (*Respond*) | ¿Qué hago cuando hay un incidente? | §8 |

Es un **ciclo**: lo que se aprende en la respuesta vuelve al gobierno (nuevas políticas).

### 3. Governance

#### Data governance

Son **todas las tareas** que aseguran que los datos estén **seguros, privados e íntegros**, y además **disponibles y usables**. Incluye las medidas de las **personas**, los **procesos** que deben seguir y la **tecnología** que los respalda, durante todo el **ciclo de vida de los datos**. Define los **roles** para el uso de la información.

Establece **estándares internos (políticas de datos)** para la **recopilación, almacenamiento, procesamiento, retención y eliminación** de los datos.

#### Ciclo de vida del dato (PwC)

![Data life cycle](Attachments/Cripto-C11-data-life-cycle.png)

1. **Create & collect:** se recolecta por todos los canales.
2. **Store & transmit:** se guarda y transmite para procesarlo (sistemas, archivo físico, transporte).
3. **Use & distribute:** se procesa y se distribuye internamente.
4. **Retain:** se conserva por uso posible o por requisitos legales.
5. **Dispose & destroy:** se elimina cuando vence el período de retención.

Las cinco etapas coinciden con las cinco palabras de la política de datos (recopilar, almacenar, procesar, retener, eliminar).

#### Regulaciones externas

**Argentina: Ley 25.326 de Protección de Datos Personales** (2000).
- **Art. 1 (objeto):** protección integral de los datos personales en "archivos, registros, **bancos de datos**, u otros medios técnicos de tratamiento de datos, sean éstos **públicos, o privados** destinados a dar informes", para garantizar el **honor y la intimidad** y el acceso a la información (art. 43 de la Constitución, *habeas data*).
- **Art. 9 (seguridad):** el responsable o usuario del archivo debe adoptar **medidas técnicas y organizativas** para garantizar la **seguridad y confidencialidad** y evitar adulteración, pérdida, consulta o tratamiento no autorizado. **Prohíbe** registrar datos personales en bancos que no reúnan condiciones técnicas de integridad y seguridad.

> [!note] Estado de la ley (verificado 06/11/2026)
> La 25.326 **sigue vigente**. Hay un proyecto para reemplazarla entera, el **3397-D-2026**, presentado en Diputados el 16/07/2026 y todavía en tratamiento ([Digital Policy Alert](https://digitalpolicyalert.org/event/42320-chamber-of-deputies-introduced-personal-data-protection-law-bill-no-3397-d-2026-including-data-protection-regulation)). El organismo de control es la **AAIP** (Agencia de Acceso a la Información Pública). En el parcial va la 25.326.

**Internacionales (slides):**

| Norma | Qué regula | Detalle |
|---|---|---|
| **HIPAA** (EE.UU., 1996) | Datos de **salud** (PHI) | Retención de registros: **6 años** |
| **GDPR** (UE) | Datos **personales** | Aprobado en 2016, **aplica desde el 25/05/2018** |
| **PCI DSS** | Datos de **tarjetas** de crédito | Obligatorio para cualquier empresa que opere con tarjetas. No es una ley: es un estándar de la industria, exigido por contrato |
| **SOX** (EE.UU., 2002) | Información **financiera** de empresas que cotizan | Retención de documentos de auditoría: **7 años** |
| FFIEC Assessment Tool | Ciberseguridad de entidades financieras de EE.UU. | Herramienta de autoevaluación |
| FDA Cybersecurity | Dispositivos **médicos** | |

> [!bug] "PHI-PPI" (slide 11)
> La sigla es **PHI** (*Protected Health Information*). "PPI" no es una categoría de HIPAA; lo más probable es que quisiera decir **PII** (*Personally Identifiable Information*).

#### Roles sobre los datos

![Data roles](Attachments/Cripto-C11-data-roles.png)

| Rol | Qué hace |
|---|---|
| **Data Trustee** | Cargo de nivel directivo; **responsabilidad general** sobre los datos de sus unidades |
| **Data Steward** | **Aprueba** el acceso a datos sensibles o restringidos de su dominio |
| **Data Custodian** | Autorizado por el *steward* para **dar acceso** a elementos de ese dominio (opera y mantiene) |
| **Data User** | Persona **autorizada** a acceder a los datos |

Regla para acordarse: el *trustee* responde, el *steward* aprueba, el *custodian* ejecuta, el *user* usa.

### 4. Discovery

#### Clasificación de los datos

Es un ciclo **PDCA** (Plan-Do-Check-Act):
- **Planificar:** identificar los activos, los roles sobre esos datos y definir perfiles de acceso.
- **Ejecutar:** educar a los involucrados y desplegar la tecnología.
- **Monitorear:** revisar logs y alertas.
- **Reaccionar:** reclasificar, bloquear o permitir.

#### Mismo dato, distintos estados

![Mismo dato en distintos estados](Attachments/Cripto-C11-estados-del-dato.png)

Sobre el mismo diagrama de los sueldos, cada nodo es un estado distinto: **en reposo** (*at-rest*: bases, backups, archivos), **en movimiento** (*in-motion*: transferencias, mail) y **en uso** (*in-use*: la app procesándolo). Cada estado pide un control distinto (§5).

#### Data inventory

Identifica y registra **todos los datos críticos**: ubicación, uso, clasificación y responsables. Es la guía de referencia para decidir, diseñar la seguridad y aplicar políticas. Ciclo (Soteria): involucrar al negocio → recolectar información → armar el inventario → crear clasificaciones → usar el inventario.

**Desafíos:**
- **Costo de mantenerlo actualizado** (tipos de datos y, sobre todo, **flujos** de datos).
- **Costo de inventariar** (descubrir tipos nuevos).
- **Falta de educación**: no se le saca provecho.
- **El inventario es un dato sensible** y hay que protegerlo con las mismas reglas.
- Se **desactualiza rápido** en empresas dinámicas.

#### Data labeling

Inventaria los datos **dentro de los datos mismos (metadata)**.
- **Descentraliza** el inventario, pero las **etiquetas viajan con el dato**.
- **Simplifica** las reglas de protección y monitoreo.
- **No está estandarizado**: cada sistema tiene que traducir las etiquetas al pasar de un medio a otro.
- Casi todos los sistemas modernos permiten etiquetas o metadata.

Ejemplo: **AWS Tag Policy**, una política que da acceso según la etiqueta del objeto.

![AWS tag policy](Attachments/Cripto-C11-aws-tag-policy.png)

- **Sujeto** (*Principal*): el rol `JohnDoe`.
- **Objetos** (*Resource*): todo lo de `DOC-EXAMPLE-BUCKET`.
- **Etiqueta** (*Condition*): solo si el objeto tiene `environment = production`.

Es **ABAC** (control de acceso basado en atributos): la decisión depende de un atributo del objeto, no de una lista por objeto. Ver [Clase 6](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md).

> [!note] Un detalle del JSON
> En una política real de AWS la clave `Principal` va en las *resource-based policies* (por ejemplo, la política del bucket), no en las políticas asignadas a un rol. Lo importante es identificar sujeto, objeto y etiqueta.

### 5. Protect

#### Enforcement en compilación (*compile-time*)

Asegura que el código cumpla las políticas **antes de ejecutarse**: el compilador hace **análisis estático** y puede garantizar que un dato confidencial **no fluya** hacia variables o zonas de menor seguridad. Es el **control de flujo de información** de la [Clase 9](Clase%209%20-%20Criptograf%C3%ADa%20-%20Flujo%20de%20informaci%C3%B3n%20y%20malware.md) aplicado por el compilador (certificación de Denning; el ejemplo clásico es **Jif**, Java con etiquetas de seguridad).

> [!bug] "SecureString de Java" (slide 22)
> **`SecureString` es de .NET** (`System.Security.SecureString`), no de Java. En Java el equivalente idiomático es guardar contraseñas en `char[]` y pisarlas después de usarlas. Además no es un ejemplo de *compile-time*: protege el dato **en memoria, en ejecución**. Y Microsoft hoy **recomienda no usarlo** en código nuevo ([docs de .NET](https://learn.microsoft.com/en-us/dotnet/fundamentals/runtime-libraries/system-security-securestring)).

#### Cifrado en reposo (*at-rest*)

Datos que **no se están moviendo**: disco, notebook, pendrive. El objetivo es proteger datos **inactivos** (si roban el disco, no sirve).

**HSM (*Hardware Security Module*):** hardware dedicado que **genera y guarda claves** y cifra adentro; la clave **no sale** del módulo. Se certifica con **FIPS 140**.

> [!bug] "FIPS 1-4" (slide 24)
> Es **FIPS 140** (hoy **FIPS 140-3**). Las certificaciones FIPS 140-2 pasan a la lista histórica en **septiembre de 2026** ([NIST](https://csrc.nist.gov/Projects/FIPS-140-3-Transition-Effort)).

**Esquema KEK-DEK (*envelope encryption*):**

![KEK-DEK](Attachments/Cripto-C11-kek-dek.png)

- La **DEK** (*Data Encryption Key*) cifra los **datos**.
- La **KEK** (*Key Encryption Key*) cifra **la DEK**. Se guarda aparte (HSM, KMS, token).
- Ventajas (desarrollo propio): **rotar** la KEK no obliga a recifrar todos los datos, solo a recifrar la DEK; y la DEK cifrada puede guardarse junto a los datos.

Ejemplos: **EncFS** y **loop-AES** (Linux; en la slide aparecen pegados, pero son dos herramientas distintas), **EFS** de Windows, **FileVault** de macOS.

> [!question] ¿Qué significan las "(X) Data Remanence / Secure Deletion"?
> La slide no lo explica y no hay grabación. Lectura más probable: son los dos problemas que el cifrado en reposo **resuelve**. **Remanencia** = los datos borrados quedan físicamente en el disco. **Borrado seguro** = garantizar que no se puedan recuperar. Si el disco estaba cifrado, alcanza con **destruir la clave** (*crypto-erase*) para que lo que quede sea ilegible. Confirmalo en consultas.

#### Cifrado en reposo en la nube

La nube es infraestructura **de terceros**. Cuanto **más control de claves** tenés, más compleja es la lógica y **mayor el costo operativo**. Si el proveedor cifra, **delegás** el control de las claves, sin costo operativo extra.

![Opciones de claves en la nube](Attachments/Cripto-C11-nube-claves.png)

De izquierda a derecha, **más seguridad y menos eficiencia operativa**:

| Opción | Quién cifra | Claves (slides + [artículo fuente](https://www.datacenterknowledge.com/cloud/data-at-rest-encryption-in-the-cloud-explore-your-options)) |
|---|---|---|
| **Service Managed Keys** | Proveedor | El cliente **no gestiona** las claves; el proveedor decide la rotación. Una clave maestra compartida para todo el servicio |
| **Customer Managed Keys** | Proveedor | El cliente **gestiona** las claves y decide la rotación, pero **no puede extraerlas**; sí puede cifrar lo que quiera. Siguen en la nube |
| **Bring Your Own Key** | Proveedor | El cliente **genera** la clave en su infraestructura (su HSM) y la **carga** en la nube |
| **Hold Your Own Key** | Proveedor | La clave maestra **nunca sale** de la infraestructura del cliente |
| **Workload con cifrado propio** | **El cliente**, antes de guardar en disco | Independiente del proveedor |

> [!note] Dos matices de las slides 30 y 31
> - La slide agrupa BYOK y HYOK como "el cliente posee las claves". En **BYOK** la clave **se copia a la nube**, así que el proveedor también la tiene; solo en **HYOK** el cliente es el único que la tiene.
> - Las slides dicen "claves **privadas**", pero estas son claves **simétricas** (AES): no hay par público/privado. Léase "el material de la clave".

#### Cifrado en tránsito (*in-transit*)

Datos que se **mueven** (internet, red privada). Dos formas:
- **Cifrar antes de mover:** el archivo con **GPG** antes de mandarlo por mail.
- **Protocolo que cifra el transporte:** mandar el mail por **SMTP sobre TLS**.

Ejemplos: **TLS, IPsec, SSH**. Son complementarios: TLS protege el salto, GPG protege el archivo de punta a punta (incluido en el servidor de mail).

#### Enforcement en ejecución (*execution-time*)

Es **la técnica más usada** para monitorear y controlar cómo se transmite la información entre componentes. Puede ser **a nivel aplicación** o **a nivel infraestructura (DLP)**. Requiere entender el **movimiento de los datos**: entre procesos, entre niveles de seguridad o entre estados del sistema.

#### Cifrado en memoria (*in-use*)

Un dato en RAM puede verse como "en reposo esperando a la CPU" o "en tránsito entre el bus y la CPU". El riesgo concreto: **varias VMs compartiendo la misma memoria física**.

**TME (*Total Memory Encryption*, Intel):**
- **Una sola clave** para toda la memoria (AES-XTS de 128 bits, generada por hardware y **inaccesible para el software**).
- Se cifra y descifra **en el controlador de memoria**, dentro del chip. El dato está en claro **en la caché** y cifrado en el bus y en la RAM.

![TME](Attachments/Cripto-C11-tme.png)

**TME-MK (*Multi-Key*):**
- **Varias claves**, una por **página** de memoria. El **KeyID** va en los **bits altos de la dirección física**, en la tabla de páginas.
- El **hipervisor** asigna los KeyID con las tablas EPT de **VT-x**. En el dibujo, VM1 usa KeyIDs 0, 1 y 3 y VM2 usa 0, 2 y 3.

![TME-MK](Attachments/Cripto-C11-tme-mk.png)

> [!warning] Lo que TME-MK no protege (verificado)
> Según [Intel](https://www.intel.com/content/www/us/en/developer/articles/news/runtime-encryption-of-memory-with-intel-tme-mk.html), TME-MK **no protege contra un SO o un hipervisor maliciosos**: el hipervisor es el que maneja las claves. Protege contra ataques **físicos** a la memoria (*cold boot*, sniffing del bus) y aísla VMs entre sí. Para desconfiar también del hipervisor existen **Intel TDX** y **AMD SEV** (fuera de la clase).

#### Cifrado homomórfico

Permite **operar sobre datos cifrados** sin descifrarlos: el resultado, al descifrarlo, es el mismo que si se hubiera operado sobre los datos en claro.

$$Dec\big(f(Enc(x))\big) = f(x) \qquad \text{(o, equivalente: } f(Enc(x)) = Enc(f(x))\text{)}$$

Sirve para **delegar el cómputo** sobre datos sensibles: la nube calcula sin ver los datos (estadísticas médicas, analítica financiera, voto electrónico). Contra: es **muy lento** comparado con operar en claro. Ejemplo conocido: RSA "de libro" es homomórfico para la **multiplicación** ($Enc(a)\cdot Enc(b) = Enc(a\cdot b)$).

> [!bug] La fórmula de la slide 38 está mal
> La slide dice `f(x)=y ⇒ f(Enc(x)) = f(Dec(y))`. Eso no tiene sentido: `y` está en claro, así que `Dec(y)` no es nada. La propiedad correcta es **`f(Enc(x)) = Enc(y)`**, es decir, `Dec(f(Enc(x))) = y = f(x)`.

#### SoC, IoT y sistemas embebidos

Problemas propios: **manipulación física** (*tampering*), **arquitecturas abiertas**, **debug complejo** (el puerto de debug es una puerta de entrada), comunicación **inalámbrica**, **diversidad y escala** de dispositivos, **riesgo físico** (el dispositivo está al alcance del atacante). Capas de la arquitectura IoT: **percepción** (sensores), **red** y **aplicación**.

La imagen de la slide es un **Microchip ATECC608A**: un *secure element*, un chip que guarda claves y hace criptografía adentro (la versión diminuta de un HSM).

### 6. Comply

Las regulaciones de la §3 definen reglas e imponen **auditoría y certificación**. "No basta con ser bueno, también hay que parecerlo": todos los procesos, tecnologías y personas que protegen datos deben **dejar registro** de sus acciones y **evidencia** de que funcionan.

**Retención:** guardar información que **ya no se necesita**, normalmente por **razones regulatorias**. Tiene fines **legales** o de **análisis forense**. Plazos de la slide:

| Norma | Plazo |
|---|---|
| HIPAA | **6 años** desde que se creó el documento o desde la última vez que estuvo vigente |
| SOX | **7 años** los documentos de auditoría (regla de la SEC de 2003) |
| PCI DSS | Retener lo mínimo y **borrar** de forma segura lo que ya no se necesita |

> [!note] PCI DSS: el número de requisito cambió
> La captura cita el "Requirement 3.1" de PCI DSS 3.x. En la **versión 4.0** (vigente; la 3.2.1 se retiró en 2024) la retención y el borrado están en el **requisito 3.2.1**. Lo que importa: PCI **limita** cuánto guardás, al revés que HIPAA o SOX, que te **obligan** a guardar.

### 7. Detect: DLP

**DLP (*Data Loss Prevention*):** herramientas que ayudan a **clasificar, inventariar y detectar** información en **todos sus estados**.

Según la slide **no son un control preventivo ni correctivo, sino detectivo**: se activan cuando **falla una política**. Son **complejos de implementar**: a diferencia de otras soluciones, requieren un esfuerzo de **toda la empresa** (hay que saber qué es sensible y dónde está).

**DLP hoy:** todas las empresas que nacieron haciendo DLP **fueron compradas** e incorporadas a otros productos. Las funciones de DLP vienen hoy **dentro de los productos que se usan a diario** (mail, suite de oficina, nube).

> [!note] DLP: ¿detectivo o preventivo?
> Según la slide es **detectivo**. Pero en la práctica muchas DLP también **bloquean** (frenan un mail con números de tarjeta), y la misma clase pone a DLP como *enforcement* en ejecución (§5). Es principalmente detectivo y que puede actuar como preventivo.

### 8. Respond: respuesta ante un incidente

Checklist del artículo de Comodo que usa la slide:

![Primeras 24 horas](Attachments/Cripto-C11-incidente-24h.png)

**Primeras 24 horas:**
1. **Registrar** fecha y hora del descubrimiento.
2. **Alertar** a todo el equipo de respuesta.
3. **Asegurar** las instalaciones (preservar evidencia).
4. **Frenar la exfiltración** de datos.
5. **Documentar** todo.
6. **Entrevistar** a los involucrados.
7. **Revisar** los protocolos de comunicación.
8. **Evaluar** prioridades y riesgos.
9. Llamar a un **equipo forense**.
10. **Notificar** a las autoridades.

![Después de las 24 horas](Attachments/Cripto-C11-incidente-despues-24h.png)

**Después de las 24 horas:** trabajar con los forenses → identificar obligaciones legales (por ejemplo, notificar a los afectados o al regulador) → reportar a la alta gerencia → identificar posibles conflictos (legales o de reputación) → corregir el problema.

> [!bug] "Identity" (slide 49)
> En la imagen dice "Identity Legal Obligations" e "Identity Possible Battles": es **Identify** (identificar). Es un error de tipeo de la imagen original.

## Erratas de las slides (resumen)

| Slide | Dice | Correcto |
|---|---|---|
| 11 | PHI-PPI | PHI (y PII) |
| 22 | `SecureString` de Java, como ejemplo de *compile-time* | Es de **.NET** y actúa en ejecución |
| 24 | FIPS 1-4 | **FIPS 140** (140-3) |
| 25 | "EncFS Loop-AES" | Dos herramientas distintas |
| 30–31 | Claves "privadas"; BYOK = el cliente posee la clave | Claves simétricas; en BYOK el proveedor también tiene una copia |
| 38 | `f(Enc(x)) = f(Dec(y))` | **`f(Enc(x)) = Enc(f(x))`** |
| 49 | Identity | Identify |

## Interceptar el TLS de una app Android

Un proxy MITM (mitmproxy o Burp) en un equipo que controlás; tu DNS resuelve el dominio de la app hacia el proxy; instalás **tu propia CA** en el dispositivo para que el certificado X.509 falso valide. En Android 7 o más nuevo las apps ignoran las CA del usuario, así que hace falta ponerla como CA de sistema (dispositivo rooteado) o reempaquetar la app. Si la app hace *certificate pinning*, hay que saltearlo (Frida). Se verifica viendo el tráfico en claro y modificando una respuesta. Lo mismo muestra la defensa: **pinning**.

## Normas: qué regula cada una

| Norma | Qué es | Dato clave |
|---|---|---|
| **HIPAA** (1996) | Ley de EE.UU. | Datos de **salud** (PHI). Retención **6 años** |
| **SOX** (Sarbanes-Oxley, 2002) | Ley de EE.UU. | Información **financiera** de empresas que **cotizan en bolsa**. Retención de auditoría **7 años** |
| PCI DSS | **No es una ley**: estándar contractual de las marcas de tarjetas | Datos de **tarjetas**; obliga a guardar **lo mínimo** |
| GDPR | Reglamento de la **UE**, no de EE.UU. | Datos personales; aplica desde 25/5/2018 |
| Ley 25.326 | **Argentina** | Bancos de datos públicos y privados (art. 1); art. 9 medidas de seguridad |

Confusiones típicas: tomar PCI DSS o GDPR como leyes de EE.UU. (no lo son) y cruzar salud ↔ finanzas entre HIPAA y SOX.

## Preguntas de repaso

1. ¿Por qué el control de acceso de la app de RR.HH. no alcanza para proteger los sueldos? ¿Dónde pondrías controles?
2. Nombrá las 6 etapas del ciclo de protección de la información.
3. ¿Qué es *data governance*? ¿Sobre qué 5 etapas del dato define políticas?
4. ¿Qué regula la Ley 25.326? ¿Qué exige su art. 9? ¿Y HIPAA, GDPR, PCI DSS y SOX?
5. Diferenciá *trustee*, *steward*, *custodian* y *user*.
6. ¿Qué es un *data inventory* y cuáles son sus desafíos? ¿Qué ventaja y qué problema tiene el *data labeling*?
7. En la AWS Tag Policy, ¿quién es el sujeto, el objeto y la etiqueta? ¿Qué modelo de control de acceso es?
8. Diferencia entre *enforcement* en compilación y en ejecución.
9. Explicá el esquema KEK-DEK. ¿Por qué facilita la rotación de claves?
10. Ordená SMK, CMK, BYOK, HYOK y cifrado propio según control y costo operativo. ¿Qué diferencia hay entre BYOK y HYOK?
11. Mandar un archivo cifrado con GPG vs mandarlo por SMTP sobre TLS: ¿qué protege cada uno?
12. ¿Qué diferencia hay entre TME y TME-MK? ¿TME-MK protege contra un hipervisor malicioso?
13. ¿Qué es el cifrado homomórfico y en qué escenario sirve?
14. ¿Qué es la retención? ¿Por qué PCI DSS va "al revés" que SOX?
15. ¿Qué es una DLP? ¿Es un control preventivo, detectivo o correctivo?
16. ¿Qué se hace en las primeras 24 horas después de una filtración?

### Afirmaciones para corregir

| Afirmación o pregunta | Respuesta |
|---|---|
| La Ley 25.326 regula… | los bancos de datos **públicos y privados** (art. 1) |
| En BYOK solo el cliente tiene la clave | **F**: eso es HYOK |
| Cifrado homomórfico | $f(Enc_k(x)) = Enc_k(f(x))$: delegar el cómputo sin mostrar los datos |

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 10 - Seguridad en la empresa y pentesting](Clase%2010%20-%20Criptograf%C3%ADa%20-%20Seguridad%20en%20la%20empresa%20y%20pentesting.md) — gobernanza y gestión de riesgos; CSPM/CWPP para la nube.
- [Clase 9 - Flujo de información y malware](Clase%209%20-%20Criptograf%C3%ADa%20-%20Flujo%20de%20informaci%C3%B3n%20y%20malware.md) — el *enforcement* en compilación es control de flujo de información.
- [Clase 8 - Principios de diseño y vulnerabilidades](Clase%208%20-%20Criptograf%C3%ADa%20-%20Principios%20de%20dise%C3%B1o%20y%20vulnerabilidades.md) — responsabilidad compartida en la nube.
- [Clase 6 - Políticas y control de acceso](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md) — la tag policy es ABAC.
- [Clase 4 - Cifrado asimétrico y firma digital](Clase%204%20-%20Criptograf%C3%ADa%20-%20Cifrado%20asim%C3%A9trico%20y%20Firma%20digital.md) — GPG y RSA (homomórfico para el producto).
- [Práctica 9 - Vulnerabilidades y pentest](Práctica%209%20-%20Criptografía%20-%20Vulnerabilidades%20y%20pentest.md) — secretos mal guardados e interceptar TLS como hipótesis de falla

<!-- notas-relacionadas:fin -->
