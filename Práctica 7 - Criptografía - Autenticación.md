---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Práctica
Created: 2026-11-05
temas:
  - autenticación
  - principal e identidad
  - factores de autenticación
  - componentes de un sistema de autenticación
  - autenticación multifactor
  - contraseñas de un solo uso
  - HOTP
  - TOTP
  - autenticación federada
  - SSO
  - SAML
  - OpenID Connect
  - LDAP
  - Active Directory
  - fuerza bruta
  - ataque de diccionario
  - credential stuffing
  - tablas arco iris
  - fórmula de Anderson
  - salt
  - multicanal
  - gestor de contraseñas
---
# Práctica 7 - Autenticación

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Fuente
> Práctica del **19/10/2026** (PDF, 9 diapositivas (archivado en `Pasados/A4C1/Criptografia_y_Seguridad/practicas/Clase 7.pdf`)). Nota armada el 5/11/2026 solo con las diapositivas. La teoría completa (Anderson, salt, HOTP/TOTP en detalle) está en la [Clase 7 - Autenticación](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md).

## Resumen

**Autenticar** es asociar una **identidad** a un **principal**. La entidad aporta información de uno o más **factores** (algo que tiene, sabe o es) y el sistema la compara con lo que guarda. La práctica formaliza los componentes del sistema (A, C, F, L, S), y repasa MFA, contraseñas de un solo uso, autenticación federada y ataques a contraseñas.

## Principal e identidad

| | |
|---|---|
| **Principal** | Entidad única (usuario, sujeto). Puede tener varias identidades (roles) |
| **Identidad** | Representación computacional de una entidad. Ej.: tu usuario en *pampero* |

Usos: **control de accesos** y **asignación de recursos**.

**Factores:**

| Factor | Ejemplo |
|---|---|
| Algo que **tiene** | Tarjeta, token |
| Algo que **sabe** | Contraseña |
| Algo que **es** | Biometría |

**Pasos:** (1) la entidad aporta información que acredita su identidad; (2) se analiza; (3) se determina si está asociada a esa entidad.

## Componentes de un sistema de autenticación

| Conjunto | Qué es | Ejemplo con contraseñas |
|---|---|---|
| $A$ — información de autenticación | Con la que la entidad prueba quién es | Las contraseñas |
| $C$ — información complementaria | Lo que guarda el sistema | Los hashes |
| $F$ — funciones de complementación $A \to C$ | Transforman $A$ en $C$ | $H(p) = hash(p)$ |
| $L$ — funciones de autenticación $A \times C \to \{true, false\}$ | Verifican la identidad | $eq(p, h) = true$ si $hash(p) = h$ |
| $S$ — funciones de selección | Crean o cambian $A$ o $C$ | Cambiar la contraseña |

## Autenticación multifactor

Dos o más factores **distintos**: contraseña + biométrico (sabe + es), contraseña + token (sabe + tiene). Dos contraseñas no son MFA (mismo factor).

## Contraseñas de un solo uso (OTP)

Válidas para una sola sesión o transacción. Hay que resolver la **generación seudoaleatoria** y la **sincronización** entre usuario y sistema.

| | Contador | Cómo |
|---|---|---|
| **HOTP** (RFC 4226) | Un contador $c$ sincronizado | HMAC-SHA1 de la clave $k$ y $c$, truncado |
| **TOTP** (RFC 6238) | El tiempo: $c = \lfloor t / 30\text{ s} \rfloor$ | Igual que HOTP con contador temporal |

## Autenticación federada

Un único conjunto de credenciales da acceso a varias aplicaciones. Colaboran **proveedores de identidad (IdP)** y **proveedores de servicios (SP)**.

- **SSO** (*Single Sign On*): un solo inicio de sesión, acceso a varias aplicaciones.
- **SAML** (*Security Assertion Markup Language*): estándar (XML) para que el IdP le comunique al SP que el usuario está autenticado.
- **OIDC** (*OpenID Connect*): capa de **autenticación** sobre **OAuth 2.0** (que por sí solo es de *autorización*).

**En sistemas operativos:** un conjunto de credenciales para varios servidores.
- **LDAP** (*Lightweight Directory Access Protocol*): directorio que permite búsquedas y guarda información de autenticación.
- **Active Directory**: el directorio de Microsoft, usa LDAP (y Kerberos).

## Ataques a contraseñas

| Ataque | Qué hace |
|---|---|
| **Fuerza bruta** | Prueba exhaustiva |
| **Diccionario** | Lista de palabras comunes |
| **Credential stuffing** | Prueba contraseñas filtradas de otros sitios (la diapositiva dice "password stuffing") |
| **Tablas arco iris** | Tablas precalculadas de hashes; el **salt** las inutiliza |
| **Robo** | Phishing, MITM, ingeniería social |

## Fórmula de Anderson y salt: ejercicios

Teoría en [Clase 7](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md#8.%20F%C3%B3rmula%20de%20Anderson%20y%20ejercicios).

$$P=\frac{T\cdot G}{N},\qquad N=q^{d},\qquad \text{si } P\ge1 \Rightarrow 100\,\%$$

Un año son $T=31.536.000$ s.

**Guía 7, ej 2** (8 caracteres, $G=16.000$/s, 1 año, así que $T\cdot G=5{,}0458\cdot10^{11}$):

| Caso | $N$ | $P$ |
|---|---|---|
| a) dígitos | $10^8$ | 5045,76 → **100 %** |
| b) A–Z + 0–9 | $36^8=2{,}8211\cdot10^{12}$ | **17,9 %** |
| c) b + 10 bits de salt | $36^8\cdot2^{10}=2{,}8888\cdot10^{15}$ | **0,0175 %** |
| c) a + 10 bits de salt | $10^8\cdot2^{10}=1{,}024\cdot10^{11}$ | 4,93 → sigue **100 %** |

> [!warning] Cuentas
> $26^8 = 208.827.064.576$ no es $36^8$: con letras y dígitos, $36^8\cdot2^{10}\approx2{,}89\cdot10^{15}$. Con salt, los intentos efectivos son $16000/1024=15{,}625$ por segundo.

> [!warning] Supuesto del salt
> La cuenta de la cátedra asume que el atacante **no conoce** el salt. En la práctica el salt se guarda junto al hash. Lo que realmente logra es inutilizar las tablas precalculadas (hash y *rainbow tables*) y obligar a atacar a cada usuario por separado. **No** hace más lenta la fuerza bruta contra **una** cuenta. Para eso están PBKDF2, bcrypt o Argon2 (muchas iteraciones).

### Más cuentas con Anderson

| Datos | Resultado verificado |
|---|---|
| [a-zA-Z0-9] → 62 símbolos, 5 de largo, 5 bits de salt, $G=10^4$/s, 1 año, ¿$P<0{,}5$? | $T G = 3{,}15 \cdot 10^{11}$. $N = 62^5 \cdot 2^5 = 2{,}93 \cdot 10^{10}$. $P = 10{,}76$ → **100 %. La afirmación es falsa.** Para $P<0{,}5$ hacen falta **6 símbolos con salt** ($n \ge 5{,}74$) o **7 sin salt** ($n \ge 6{,}58$) |
| 96 símbolos, $G=10^5$/s, 1 año, $P = 1/100$ | $96^n \ge 100 \cdot T \cdot G = 3{,}15 \cdot 10^{14}$ → $n \ge 7{,}31$ → **8 caracteres** ✓ |
| 12 bits, $G=700$/s, $P=1/100$ | $T = \dfrac{P \cdot N}{G} = \dfrac{2^{12}}{100 \cdot 700} =$ **0,0585 s** ✓ |

> [!warning] No olvidarse del salt
> En el primer caso, sin los 5 bits de salt daría $P = 344{,}23$. Con salt, $N$ se multiplica por 32 y $P = 10{,}76$. La conclusión es la misma, pero el dato se usa.

**¿Guardar contraseñas con SHA-256?** No. SHA-256 es **rápido**: una GPU prueba miles de millones por segundo, así que el supuesto de $10^5$/s del enunciado no se sostiene. Sin salt, además, sirven tablas precalculadas y dos usuarios con la misma contraseña tienen el mismo hash. Lo correcto: una función **lenta y con salt** (Argon2id, bcrypt, scrypt o PBKDF2 con muchas iteraciones).

## Factores, canales y componentes: ejercicios

**Guía 7, ej 1: componentes con huella dactilar.**

| Componente | Huella |
|---|---|
| A, info de autenticación | La huella que se presenta |
| C, info complementaria | El *template* guardado |
| F, complementación | Lo que genera el template a partir de la huella |
| L, autenticación | Compara huella y template y devuelve V/F |
| S, selección | Enrolamiento: alta y cambio de huellas |

Falsa aceptación: template clonado, canal escáner–base alterado, templates parecidos, dedo de silicona. Falso rechazo: escáner sucio, imagen dañada, dedo lastimado o huellas gastadas. ¿Robo de identidad? Sí: si roban el template, **no se puede "cambiar" la huella** como una contraseña. Mitigación: cifrar los templates y los canales, y guardar el template en una smartcard.

**Guía 7, ej 3: multifactor vs multicanal.** Factores: algo que **sabés**, algo que **tenés**, algo que **sos** (más contexto). Multifactor = factores de **tipos distintos**. Multicanal = un factor viaja por **otro canal**.

| Caso | ¿Multifactor? | ¿Multicanal? |
|---|---|---|
| a) password + fecha de nacimiento | No (sabe + sabe) | No |
| b) password + PIN por SMS | Sí (sabe + tiene) | Sí |
| c) password + iris | Sí (sabe + es) | Solo si el iris se captura por otro dispositivo o canal |
| d) huella + iris | No (es + es) | – |

> [!note] Tarjeta de débito y luego iris
> También es multifactor (tiene + es). Que sea multicanal depende de si el iris viaja por otro canal.

**Guía 7, ej 5: password manager (LastPass para Android).** Guarda todas las contraseñas cifradas bajo una sola contraseña maestra. Según el tweet, la app permitía reemplazar la contraseña maestra por un **PIN de 4 a 14 dígitos** (desde $10^4$ combinaciones, trivial por fuerza bruta). Peor todavía: la clave que cifra la contraseña maestra y el PIN estaba **hardcodeada en el código fuente**. Quien tenga el archivo de preferencias (acceso al dispositivo) y descompile la app descifra la maestra y con ella todas las contraseñas. Viola **diseño abierto** (la seguridad dependía de un secreto en el código).

### Situaciones cortas

- **Avisar viajes a la tarjeta**: el banco usa el **factor contexto** (lugar, hora, patrón de compra). Una compra en otro país sin aviso parece fraude y se rechaza.
- **Llave en pendrive o token**: suma "**algo que tengo**". Bien hecho, la clave privada **no sale** del dispositivo: firma adentro y no se puede copiar (smartcard, HSM, FIDO).
- **SMS como canal de recuperación**: rompe la independencia de los canales. Con robar el teléfono (o un SIM swap) se resetea la contraseña y se tienen los dos "factores". Multicanal exige que comprometer un canal no comprometa el otro.
- **OpenID Connect**: es una **capa de autenticación sobre OAuth 2.0**. OAuth autoriza; OIDC agrega quién es el usuario (ID token). La opción correcta es "un mecanismo de autenticación **complementario** a OAuth 2.0".

## Preguntas de repaso

1. ¿Contraseña + PIN es autenticación multifactor? ¿Por qué?
2. En el ejemplo de contraseñas, ¿qué es $C$ y por qué no se guarda $A$?
3. ¿Qué problema de sincronización tiene HOTP que TOTP no tiene, y al revés?
4. ¿Por qué OAuth 2.0 solo no alcanza para autenticar y hace falta OIDC?

### Afirmaciones para corregir

| Afirmación o pregunta | Respuesta |
|---|---|
| Multifactor es más seguro porque hay que comprometer **varios canales** a la vez | **F**: multifactor = factores de **tipos distintos** (sé, tengo, soy). Varios canales es **multicanal** |
| OpenID Connect es un mecanismo de autenticación **complementario** a OAuth 2.0 | **V** |

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 7 - Autenticación](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md) — teórica: HOTP/TOTP con la fórmula de truncado, salt y Anderson.
- [Práctica 4 - MACs, hash y cifrado autenticado](Pr%C3%A1ctica%204%20-%20Criptograf%C3%ADa%20-%20MACs%2C%20hash%20y%20cifrado%20autenticado.md) — define el HMAC que usa HOTP.
- [Práctica 6 - Políticas, modelos y control de acceso](Pr%C3%A1ctica%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%2C%20modelos%20y%20control%20de%20acceso.md) — práctica anterior (5/10).
- [Práctica 9 - Vulnerabilidades y pentest](Práctica%209%20-%20Criptografía%20-%20Vulnerabilidades%20y%20pentest.md) — un caso real de autenticación mal compuesta (sshole) e hipótesis de fuerza bruta

<!-- notas-relacionadas:fin -->
