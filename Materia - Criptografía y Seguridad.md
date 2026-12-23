---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Cuatrimestre: "2C"
Año: 2026
temas:
  - Criptografía clásica y secreto perfecto
  - Cifrado simétrico (flujo, bloque, modos, DES, AES)
  - Integridad (MAC, hash, cifrado autenticado)
  - Criptografía asimétrica y firma digital
  - Protocolos, PKI y TLS
  - Secreto compartido de Shamir
  - Políticas y control de acceso
  - Autenticación
  - Principios de diseño y vulnerabilidades
  - Flujo de información y malware
  - Seguridad en la empresa y pentesting
  - Protección de datos
---
# Materia - Criptografía y Seguridad

[Materias.base](Categories/Materias.base) · [Todas las notas de la materia](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

Cómo proteger información, en dos mitades. Las clases 1 a 5 son **criptografía**: qué significa que un cifrado sea seguro, cómo se garantiza integridad, cómo se acuerdan claves y cómo se arma un protocolo. Las clases 6 a 11 son **seguridad**: quién puede hacer qué, cómo se autentica, por qué fallan los sistemas y cómo se protegen una empresa y sus datos.

**Ir a:** [Resumen](#Resumen%20por%20tema) · [Índice de clases](#Índice%20de%20clases) · [Prácticas](#Prácticas%20y%20cheatsheet) · [Tablas transversales](#Tablas%20transversales) · [Qué usar según el problema](#Qué%20usar%20según%20el%20problema) · [TP](#Trabajos%20prácticos) · [Material](#Material%20archivado)

## Resumen por tema

### El hilo de la primera mitad

Cada clase resuelve un problema y deja abierto un supuesto, que es lo que ataca la siguiente.

| Clase | Pregunta | Respuesta | Supuesto que queda abierto |
|---|---|---|---|
| **1** | ¿Qué es un criptosistema y qué es "seguro"? | Terna $Gen/Enc/Dec$ + Kerckhoffs. Los clásicos caen porque filtran la estadística del idioma | "seguro" no tiene definición formal |
| **2** | ¿Se puede ser seguro de verdad? | Sí: secreto perfecto (OTP), pero con clave tan larga como el mensaje. Se relaja a **seguridad computacional**: PRG → flujo, PRF → bloque + modos. EAV → CPA | CPA no dice nada de un atacante que **modifica** el cifrado |
| **3** | ¿Y la integridad? | Maleabilidad → CCA. MAC (Mac-forge), CBC-MAC, hash, HMAC. Encrypt-then-MAC ⇒ CCA | las partes **ya comparten** la clave |
| **4** | ¿Cómo se consigue la clave? | KDC (centralizado) o Diffie-Hellman. Asimétrico: RSA, ElGamal. Firma: integridad **públicamente verificable** + no repudio | el atacante es **pasivo** y la clave pública que recibo es la **auténtica** |
| **5** | ¿Y contra un atacante activo? | PKI (certificados), Needham-Schroeder (nonce, timestamp, token, claves cortas), TLS = canal seguro. Shamir: un secreto repartido en $n$ partes | quién puede hacer qué (clases 6 a 11) |

### 1. Criptografía clásica ([Clase 1](Criptografia%20y%20seguridad%20intro.md), [Práctica 1](Practica%201%20-%20criptografia%20y%20seguridad.md))

- Un criptosistema es la terna $Gen/Enc/Dec$. **Kerckhoffs**: la seguridad depende de la clave, no de que el algoritmo sea secreto.
- Sustitución mono y polialfabética, transposición, Vigenère. Caen porque **filtran la estadística del idioma**: frecuencias, Kasiski, índice de coincidencia.
- **Confusión** (relación compleja entre clave y cifrado) y **difusión** (cada bit del mensaje afecta a muchos del cifrado).

### 2. Cifrado simétrico ([Clase 2](Criptografia%20y%20seguridad%20Clase%202%20-%20Cifrado.md), [Práctica 3](Práctica%203%20-%20Criptografía%20-%20Seudoaleatoriedad,%20CPA%20y%20DES.md))

- **Secreto perfecto**: el cifrado no cambia lo que se sabe del mensaje. Lo da el OTP, con una clave al azar tan larga como el mensaje y de un solo uso.
- **Seguridad computacional**: adversario acotado y ventaja despreciable. Un PRG da cifrado de flujo; una PRF o PRP, cifrado en bloque.
- **CPA exige no determinismo**: IV o nonce. ECB no lo cumple; CBC, CTR, OFB y CFB sí, con el IV bien usado.
- DES tiene clave de 56 bits (insuficiente), 3DES lo estira y **AES** es el vigente.

### 3. Integridad ([Clase 3](Clase%203%20-%20Criptografia%20-%20MACs%20y%20modo%20autenticado.md), [Práctica 4](Práctica%204%20-%20Criptografía%20-%20MACs,%20hash%20y%20cifrado%20autenticado.md))

- Cifrar no da integridad: los modos CPA son **maleables**.
- **MAC**: tag con clave compartida (CBC-MAC, HMAC). **Hash**: sin clave, con tres niveles de resistencia (preimagen, segunda preimagen, colisiones).
- **Encrypt-then-MAC con claves independientes da CCA.** GCM y CCM ya lo resuelven en un solo modo.

### 4. Clave pública y firma ([Clase 4](Clase%204%20-%20Criptografía%20-%20Cifrado%20asimétrico%20y%20Firma%20digital.md), [Práctica 5](Práctica%205%20-%20Criptografía%20-%20Clave%20pública,%20Diffie-Hellman%20y%20RSA.md))

- **Diffie-Hellman** acuerda una clave contra un atacante **pasivo**; sin autenticar, cae ante un MITM.
- **RSA** y **ElGamal**: la pública cifra, la privada descifra. Textbook RSA es determinístico: hace falta padding (OAEP).
- **Firma**: la privada firma, la pública verifica. Agrega **no repudio**, que un MAC no da.

### 5. Protocolos ([Clase 5](Clase%205%20-%20Criptografía%20-%20Protocolos.md), [Análisis de protocolos](Práctica%20-%20Criptografía%20-%20Análisis%20de%20protocolos.md), [Shamir](Práctica%20-%20Criptografía%20-%20Secreto%20compartido%20de%20Shamir.md))

- **Certificado**: clave pública del titular firmada con la privada de la CA. Se valida la cadena, la vigencia y la revocación (CRL, OCSP).
- **Needham-Schroeder** y sus arreglos: nonces contra replay, timestamps contra Denning-Sacco.
- **TLS**: handshake (autentica y acuerda claves) y record (cifra y autentica).
- **Shamir**: con umbral $t$, un polinomio de grado $t-1$; con menos de $t$ partes no se sabe nada.

### 6. Políticas y control de acceso ([Clase 6](Clase%206%20-%20Criptografía%20-%20Políticas%20y%20control%20de%20acceso.md), [Práctica 6](Práctica%206%20-%20Criptografía%20-%20Políticas,%20modelos%20y%20control%20de%20acceso.md))

- La **política** dice qué está permitido; el **mecanismo** lo hace cumplir; el **modelo** permite razonar sobre ella.
- **Bell-LaPadula** protege confidencialidad (*no read up, no write down*), **Biba** integridad (al revés), **Clark-Wilson** la integridad de transacciones.
- Matriz de acceso, ACL y capabilities; DAC, MAC, RBAC y ABAC.

### 7. Autenticación ([Clase 7](Clase%207%20-%20Criptografía%20-%20Autenticación.md), [Práctica 7](Práctica%207%20-%20Criptografía%20-%20Autenticación.md))

- Algo que se sabe, se tiene o se es, más contexto. **Multifactor** es de tipos distintos; **multicanal**, de canales distintos.
- Contraseñas: función lenta y con salt. **Anderson**: $P = TG/N$.
- HOTP y TOTP, desafío y respuesta, biometría, OAuth 2.0 (autoriza) y OpenID Connect (autentica).

### 8. Diseño y vulnerabilidades ([Clase 8](Clase%208%20-%20Criptografía%20-%20Principios%20de%20diseño%20y%20vulnerabilidades.md), [Práctica 8](Práctica%208%20-%20Criptografía%20-%20Principios%20de%20diseño%20y%20flujo%20de%20información.md), [Práctica 9](Práctica%209%20-%20Criptografía%20-%20Vulnerabilidades%20y%20pentest.md))

- Los ocho principios de Saltzer y Schroeder: menor privilegio, *fail-safe defaults*, mecanismo simple, mediación completa, diseño abierto, separación de privilegios, mínimo mecanismo común, aceptación psicológica.
- Inyección SQL, XSS, CSRF, buffer overflow, race conditions, IDOR, con su CWE y su defensa.

### 9. Flujo de información y malware ([Clase 9](Clase%209%20-%20Criptografía%20-%20Flujo%20de%20información%20y%20malware.md), [Práctica 8](Práctica%208%20-%20Criptografía%20-%20Principios%20de%20diseño%20y%20flujo%20de%20información.md))

- Hay flujo de $x$ a $y$ si conocer $y$ baja la entropía de $x$: $H(x \mid y) < H(x)$. Puede ser explícito o implícito.
- **Canal encubierto** (con cómplice) de almacenamiento o de tiempo; **canal lateral** (fuga involuntaria).
- Confinamiento, sandboxes y tipos de malware.

### 10. Seguridad en la empresa ([Clase 10](Clase%2010%20-%20Criptografía%20-%20Seguridad%20en%20la%20empresa%20y%20pentesting.md), [Práctica 9](Práctica%209%20-%20Criptografía%20-%20Vulnerabilidades%20y%20pentest.md))

- Gobernanza, gestión de riesgos y pirámide de políticas. **Defensa en profundidad** y **zero trust**.
- PAM, DevSecOps (SAST, DAST, SCA), nube, y equipos Red, Blue y Purple.
- **Pentest** con hipótesis de falla: información, hipótesis, prueba, generalización, eliminación. Prueba la presencia de fallas, nunca su ausencia.

### 11. Protección de datos ([Clase 11](Clase%2011%20-%20Criptografía%20-%20Protección%20de%20datos.md))

- Ciclo: gobierno, descubrimiento, protección, cumplimiento, detección, respuesta.
- Datos en reposo, en tránsito y en uso. Esquema **KEK-DEK**; BYOK y HYOK; cifrado homomórfico.
- Ley 25.326, GDPR, HIPAA, SOX y PCI DSS. DLP y respuesta en las primeras 24 horas.

## Índice de clases

| Clase | Temas |
|---|---|
| [1. Introducción](Criptografia%20y%20seguridad%20intro.md) | Criptosistema, Kerckhoffs, cifrados clásicos, confusión y difusión |
| [2. Cifrado](Criptografia%20y%20seguridad%20Clase%202%20-%20Cifrado.md) | Secreto perfecto, OTP, PRG, EAV, CPA, modos, DES, AES |
| [3. MACs y modo autenticado](Clase%203%20-%20Criptografia%20-%20MACs%20y%20modo%20autenticado.md) | CCA, MAC, CBC-MAC, hash, HMAC, CCM, GCM |
| [4. Cifrado asimétrico y firma](Clase%204%20-%20Criptografía%20-%20Cifrado%20asimétrico%20y%20Firma%20digital.md) | KDC, álgebra, Diffie-Hellman, RSA, ElGamal, firma, DSA, post-cuántico, Guía 4 |
| [5. Protocolos](Clase%205%20-%20Criptografía%20-%20Protocolos.md) | PKI, certificados, Needham-Schroeder, TLS, umbrales |
| [6. Políticas y control de acceso](Clase%206%20-%20Criptografía%20-%20Políticas%20y%20control%20de%20acceso.md) | BLP, Biba, Clark-Wilson, ACL, RBAC, ABAC |
| [7. Autenticación](Clase%207%20-%20Criptografía%20-%20Autenticación.md) | Contraseñas, Anderson, HOTP, TOTP, biometría, OAuth |
| [8. Principios de diseño y vulnerabilidades](Clase%208%20-%20Criptografía%20-%20Principios%20de%20diseño%20y%20vulnerabilidades.md) | Saltzer y Schroeder, CWE, OWASP, programación defensiva |
| [9. Flujo de información y malware](Clase%209%20-%20Criptografía%20-%20Flujo%20de%20información%20y%20malware.md) | Entropía, canales encubiertos, confinamiento, malware |
| [10. Seguridad en la empresa y pentesting](Clase%2010%20-%20Criptografía%20-%20Seguridad%20en%20la%20empresa%20y%20pentesting.md) | Riesgos, zero trust, PAM, DevSecOps, nube, pentest |
| [11. Protección de datos](Clase%2011%20-%20Criptografía%20-%20Protección%20de%20datos.md) | Gobierno del dato, cifrado en cada estado, normas, DLP, incidentes |

Las clases 2 a 5 y 10 y 11 terminan con preguntas de repaso. Para qué capítulo leer en cada tema: [Bibliografía](Cripto%20-%20Bibliografía.md).

## Prácticas y cheatsheet

| Nota | Qué tiene resuelto |
|---|---|
| [Práctica 1, cifrados clásicos](Practica%201%20-%20criptografia%20y%20seguridad.md) | Vigenère completo, conteo de claves, Guía 1 |
| [Práctica 3, CPA y DES](Práctica%203%20-%20Criptografía%20-%20Seudoaleatoriedad,%20CPA%20y%20DES.md) | Modos inventados, propagación de errores, experimentos CPA |
| [Práctica 4, MACs y hash](Práctica%204%20-%20Criptografía%20-%20MACs,%20hash%20y%20cifrado%20autenticado.md) | Ataques a MACs, propiedades de hash |
| [Práctica 5, Diffie-Hellman y RSA](Práctica%205%20-%20Criptografía%20-%20Clave%20pública,%20Diffie-Hellman%20y%20RSA.md) | RSA y Diffie-Hellman a mano, certificados |
| [Análisis de protocolos](Práctica%20-%20Criptografía%20-%20Análisis%20de%20protocolos.md) | Receta, fichas por protocolo, ataques y arreglos |
| [Shamir](Práctica%20-%20Criptografía%20-%20Secreto%20compartido%20de%20Shamir.md) | Reparto y reconstrucción con Lagrange y Gauss |
| [Práctica 6, control de acceso](Práctica%206%20-%20Criptografía%20-%20Políticas,%20modelos%20y%20control%20de%20acceso.md) | Guía 6: BLP, Biba, Unix, Clark-Wilson, RBAC |
| [Práctica 7, autenticación](Práctica%207%20-%20Criptografía%20-%20Autenticación.md) | Guía 7: Anderson, salt, factores y canales |
| [Práctica 8, diseño y flujo](Práctica%208%20-%20Criptografía%20-%20Principios%20de%20diseño%20y%20flujo%20de%20información.md) | Guía 8: principios, canales encubiertos, entropía |
| [Práctica 9, vulnerabilidades y pentest](Práctica%209%20-%20Criptografía%20-%20Vulnerabilidades%20y%20pentest.md) | Banco de hipótesis con prueba y mitigación, casos |
| [Cheatsheet OpenSSL](Cripto%20-%20Cheatsheet%20OpenSSL.md) | Comandos de cifrado, hash, firma y certificados, Guía 5 |

## Tablas transversales

### El molde de las definiciones

Toda definición de seguridad de la materia es un **juego** entre un retador y un adversario $A$ de recursos acotados: el retador genera la clave, $A$ recibe lo que el modelo le concede (un cifrado, oráculos, la clave pública, el transcript), produce algo, y se define cuándo gana. Hay dos familias:
- **Indistinguibilidad** (EAV, MUL, CPA, CCA, KE): adivinar un bit $b$. Seguro si $\Pr[\text{gana}] \le \tfrac12 + negl(n)$.
- **Falsificación** (Mac-forge, Sig-forge, Hash-coll): producir un objeto válido nuevo. Seguro si $\Pr[\text{gana}] \le negl(n)$.
>
Lo primero a mirar en cada uno es **qué recibe** el adversario.

### Qué servicio da cada herramienta

| Herramienta | Confidencialidad | Integridad | Autenticación de origen | No repudio | Frescura (anti-replay) |
|---|---|---|---|---|---|
| Cifrado CPA (flujo, CBC, CTR…) | ✅ | ❌ maleable | ❌ | ❌ | ❌ |
| MAC | ❌ | ✅ | ✅ entre quienes comparten $k$ | ❌ | ❌ |
| Hash solo | ❌ | solo si el digest llega por un canal íntegro | ❌ | ❌ | ❌ |
| Cifrado autenticado (EtM, GCM, CCM) | ✅ | ✅ | ✅ simétrica | ❌ | ❌ |
| Cifrado asimétrico | ✅ | ❌ cualquiera cifra con $pk$ | ❌ | ❌ | ❌ |
| Firma digital | ❌ | ✅ | ✅ verificable por cualquiera | ✅ | ❌ |
| Diffie-Hellman puro | acuerda una clave contra un **pasivo** | ❌ | ❌ | ❌ | — |
| Certificado | — | de la asociación identidad ↔ clave | de la **clave** | — | — |
| Nonce / timestamp / nº de secuencia | — | — | — | — | ✅ |
| TLS | ✅ | ✅ | ✅ servidor; cliente opcional | ❌ | ✅ |

> [!tip] La regla
> **Confidencialidad** sale de cifrar; **integridad y autenticación**, de un MAC o una firma; **no repudio**, solo de una firma (clave que tiene uno solo); **frescura**, de ninguna primitiva: del protocolo.

### Los experimentos

| Experimento | Qué recibe el adversario | Gana si | Seguro si |
|---|---|---|---|
| **EAV** | $c = e_k(m_b)$ | $b' = b$ | $\le \tfrac12 + negl$ |
| **MUL** | cifrados de un vector de mensajes, con la misma $k$ | $b' = b$ | $\le \tfrac12 + negl$ |
| **CPA** | oráculo $e_k(\cdot)$ + desafío | $b' = b$ | $\le \tfrac12 + negl$ |
| **CCA** | oráculos $e_k(\cdot)$ y $d_k(\cdot)$ (este último, salvo en $c$) + desafío | $b' = b$ | $\le \tfrac12 + negl$ |
| **KE** | *transcript* + $k'$ (la real o una al azar) | $b' = b$ | $\le \tfrac12 + negl$ |
| **EAV asimétrico** (= CPA) | $pk$ + desafío | $b' = b$ | $\le \tfrac12 + negl$ |
| **Mac-forge** | oráculo $Mac_k(\cdot)$ | $(m, t)$ válido con $m \notin Q$ | $\le negl$ |
| **Sig-forge** | $pk$ + oráculo $Sign_{sk}(\cdot)$ | $(m, s)$ válido con $m \notin Q$ | $\le negl$ |
| **Hash-coll** | el selector $s$ | $x \neq x'$ con $H_s(x) = H_s(x')$ | $\le negl$ |
| **Secreto perfecto** (forma 4) | $c = e_k(m_b)$, **sin límite de cómputo** | $b' = b$ | $= \tfrac12$ **exacto** |

### Sobre qué supuesto descansa cada cosa

| Supuesto | Qué se asume | Qué depende de él |
|---|---|---|
| **Ninguno** (incondicional) | — | OTP, Shamir |
| Existen **PRG / PRF / PRP** (no demostrado) | AES y compañía se comportan como PRP | flujo, modos de bloque, CBC-MAC, HMAC (compresión como PRF) |
| **Resistencia a colisiones** | no se encuentran $x \neq x'$ con igual hash | Merkle-Damgård, hash-and-sign (Hashed RSA, DSA), certificados |
| **DDH** | $g^{xy}$ indistinguible de un $g^z$ | Diffie-Hellman, ElGamal |
| **DL** | no se calcula $x$ desde $g^x$ | DSA / ECDSA |
| **Problema RSA** / factorización | no se calculan raíces $e$-ésimas mod $n$ | RSA (cifrado y firma) |
| **Relojes sincronizados** | $\lvert\text{Clock} - T\rvert$ acotado | timestamps (Denning-Sacco, Kerberos) |
| **Raíces confiables** | el almacén local no fue alterado | toda la PKI, TLS |

### Lo que no se repite nunca

| Qué | Dónde | Si se repite… |
|---|---|---|
| La clave del OTP | OTP | $c_1 \oplus c_2 = m_1 \oplus m_2$ |
| $G(k)$ sin IV | flujo | lo mismo: pierde MUL/CPA |
| El par $(k, \text{nonce})$ | CTR, OFB, GCM, CCM | keystream repetido (y en GCM, tags forjables) |
| Un IV **predecible** | CBC | pierde CPA |
| El $y$ efímero | ElGamal | $c_2 / c_2' = m_1 / m_2$ |
| El $k$ de firma | DSA / ECDSA | se despeja la **clave privada** |
| La misma clave para cifrar y para el MAC | Encrypt-then-MAC genérico | se cae la prueba |
| El mismo par para cifrar y firmar | RSA | firmar = descifrar |
| La misma clave en las dos direcciones | TLS | reflexión de mensajes |
| Una $k_s$ de vida corta | Needham-Schroeder | Denning-Sacco |
| Un nonce de desafío | *challenge-response* | replay |

### Implicaciones

| Implicación | ¿Vale la vuelta? |
|---|---|
| CCA ⇒ CPA ⇒ MUL ⇒ EAV | no: flujo con $G(k)$ fijo es EAV y no MUL; CBC es CPA y no CCA |
| Determinístico ⇒ no CPA (ni MUL) | no: no determinístico no implica seguro ($Enc_k(\lvert m\rvert)$ como MAC) |
| Maleable ⇒ no CCA | — |
| Secreto perfecto ⇒ $\lvert K\rvert \ge \lvert M\rvert$ | no: la sustitución sobre mensajes de 2 letras tiene $26! \ge 26^2$ claves y no tiene secreto perfecto |
| $G$ es PRG ⇔ el flujo con $G$ es EAV-seguro | sí (en las dos direcciones) |
| Resistencia a colisiones ⇒ a segundas preimágenes ⇒ a preimágenes | no |
| DDH difícil ⇒ CDH difícil ⇒ DL difícil | no en general: en $\mathbb{Z}_p^*$ entero DDH es fácil y CDH se cree difícil |
| Factorizar ⇒ romper RSA | no se sabe si romper RSA ⇒ factorizar |
| Conocer $\varphi(n)$ ⇔ factorizar $n$ | sí |
| CPA + MAC (fuerte) + claves independientes, EtM ⇒ CCA | — |
| Asimétrico: EAV ⇒ CPA | sí (el oráculo es la $pk$) |
| Firma ⇒ no repudio; MAC ⇏ no repudio | — |

## Qué usar según el problema

| Si te piden… | Está en |
|---|---|
| Romper un Vigenère o un cifrado clásico | [Práctica 1, criptoanálisis](Practica%201%20-%20criptografia%20y%20seguridad.md#Criptoanálisis%20clásico) |
| Demostrar o refutar secreto perfecto | [Clase 2, demostraciones](Criptografia%20y%20seguridad%20Clase%202%20-%20Cifrado.md#Demostrar%20%28o%20refutar%29%20secreto%20perfecto) |
| Mostrar que un cifrado filtra información | [Clase 2, sin la clave](Criptografia%20y%20seguridad%20Clase%202%20-%20Cifrado.md#Mostrar%20que%20se%20filtra%20información%20sin%20la%20clave) |
| Decidir si un modo de operación es válido | [Práctica 3, modos](Práctica%203%20-%20Criptografía%20-%20Seudoaleatoriedad,%20CPA%20y%20DES.md#Modos%20de%20operación:%20¿es%20válido%20este%20modo?) |
| Ganar o no un experimento CPA | [Práctica 3, experimento CPA](Práctica%203%20-%20Criptografía%20-%20Seudoaleatoriedad,%20CPA%20y%20DES.md#Resolver%20un%20experimento%20CPA) |
| Falsificar un MAC o atacar un hash | [Práctica 4, propiedades y ataques](Práctica%204%20-%20Criptografía%20-%20MACs,%20hash%20y%20cifrado%20autenticado.md#Propiedades,%20ataques%20y%20un%20ejercicio%20resuelto) |
| Hacer Diffie-Hellman o RSA con números | [Práctica 5, Diffie-Hellman](Práctica%205%20-%20Criptografía%20-%20Clave%20pública,%20Diffie-Hellman%20y%20RSA.md#Diffie-Hellman%20a%20mano) y [RSA](Práctica%205%20-%20Criptografía%20-%20Clave%20pública,%20Diffie-Hellman%20y%20RSA.md#Esquemas%20asimétricos,%20RSA%20y%20certificados:%20tabla%20y%20cuentas) |
| Analizar un protocolo, atacarlo y arreglarlo | [Análisis de protocolos, receta](Práctica%20-%20Criptografía%20-%20Análisis%20de%20protocolos.md#Receta) |
| Reconstruir un secreto compartido | [Shamir con Lagrange](Práctica%20-%20Criptografía%20-%20Secreto%20compartido%20de%20Shamir.md#Reconstrucción%20con%20Lagrange) |
| Decidir quién lee y escribe, o elegir un modelo | [Práctica 6, receta](Práctica%206%20-%20Criptografía%20-%20Políticas,%20modelos%20y%20control%20de%20acceso.md#Bell-LaPadula%20y%20Biba:%20receta%20y%20ejercicios) y [elegir un modelo](Práctica%206%20-%20Criptografía%20-%20Políticas,%20modelos%20y%20control%20de%20acceso.md#Elegir%20un%20modelo%20para%20un%20caso) |
| Calcular cuánto resiste una contraseña | [Práctica 7, Anderson](Práctica%207%20-%20Criptografía%20-%20Autenticación.md#Fórmula%20de%20Anderson%20y%20salt:%20ejercicios) |
| Calcular si hay flujo de información | [Práctica 8, entropía](Práctica%208%20-%20Criptografía%20-%20Principios%20de%20diseño%20y%20flujo%20de%20información.md#Flujo%20de%20información%20con%20entropía) |
| Proponer hipótesis de falla para un sistema | [Práctica 9, el método](Práctica%209%20-%20Criptografía%20-%20Vulnerabilidades%20y%20pentest.md#El%20método:%20hipótesis%20de%20falla) y [banco](Práctica%209%20-%20Criptografía%20-%20Vulnerabilidades%20y%20pentest.md#Banco%20de%20hipótesis%20con%20su%20prueba) |
| Saber qué regula una norma | [Clase 11, normas](Clase%2011%20-%20Criptografía%20-%20Protección%20de%20datos.md#Normas:%20qué%20regula%20cada%20una) |
| Un comando de OpenSSL | [Cheatsheet](Cripto%20-%20Cheatsheet%20OpenSSL.md) |

## Trabajos prácticos

**stegobmp**: programa en C que oculta y recupera archivos en imágenes BMP con LSB1, LSB4 y LSBI, con cifrado opcional, más el estegoanálisis de cuatro imágenes de la cátedra. Código: repo `proyectos_itba/stegobmp`.

## Libros y fuentes

Los PDF de los libros, las lecturas recomendadas y los manuales están enlazados en [Cripto - Bibliografía](Cripto%20-%20Bibliograf%C3%ADa.md#PDF%20disponibles).

## Material archivado

En el Kingston, carpeta `ITBA/Pasados/A4C1/Criptografia_y_Seguridad/`: teóricas, prácticas, guías, exámenes y el TP. Los resúmenes y guías de estudio originales de los parciales y el final están en `notas-parciales/`.
