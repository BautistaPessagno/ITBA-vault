---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Práctica
Created: 2026-11-05
temas:
  - limitaciones de la clave privada
  - KDC
  - Needham-Schroeder
  - revolución de clave pública
  - Diffie-Hellman
  - man in the middle
  - cifrado asimétrico
  - RSA
  - GenRSA
  - OpenSSL
  - cifrado híbrido
  - firma digital vs MAC
  - textbook RSA
  - hash-and-sign
  - PKI
  - certificados
  - TLS
---
# Práctica 5 - Clave pública, Diffie-Hellman y RSA

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Fuente
> Práctica del **14/9/2026** (PDF, 21 diapositivas (archivado en `Pasados/A4C1/Criptografia_y_Seguridad/practicas/Clase 5.pdf`)). Nota armada el 5/11/2026 solo con las diapositivas; los ejemplos numéricos agregados se verificaron en Python. La teoría está en la [Clase 4 - Cifrado asimétrico y firma digital](Clase%204%20-%20Criptograf%C3%ADa%20-%20Cifrado%20asim%C3%A9trico%20y%20Firma%20digital.md).

## Resumen

La clave privada tiene tres límites: **distribuir** claves, **almacenarlas** y funcionar en **sistemas abiertos**. Un KDC resuelve parte pero centraliza el riesgo. Diffie y Hellman proponen la **clave pública**: funciones fáciles en un sentido y difíciles de invertir, con una clave pública para cifrar/verificar y otra privada para descifrar/firmar.

## Limitaciones de la clave privada y el KDC

Con $n$ usuarios hacen falta $n(n-1)/2$ claves compartidas. Con un **KDC** (Key Distribution Center), cada usuario $U$ comparte solo una clave $k_U$ con el KDC:

1. $A \to KDC$: "quiero hablar con $B$".
2. $KDC \to A$: $\{s\}_{k_A}$ y $KDC \to B$: $\{s\}_{k_B}$.
3. $A$ y $B$ se comunican con la clave de sesión $s$.

Ejemplo: **Needham-Schroeder**.

| Ventaja | Desventaja |
|---|---|
| Cada uno guarda solo $k_U$ | **Centralización**: si atacan o se cae el KDC, se cae todo |
| Un solo sitio de riesgo | No resuelve sistemas abiertos (hay que estar registrado antes) |

## Diffie-Hellman: intercambio de claves

Diffie y Hellman proponen tres primitivas: **cifrado** (luego RSA, El Gamal), **firma digital** (no repudio) e **intercambio de claves**, que es el único que presentan completo.

1. $A$ elige el grupo $(G, q, g)$.
2. $A$ elige $x \leftarrow \mathbb{Z}_q$ y calcula $h_1 = g^x$.
3. $A$ manda $(G, q, g, h_1)$ a $B$.
4. $B$ elige $y \leftarrow \mathbb{Z}_q$, manda $h_2 = g^y$ y calcula $k_B = h_1^y$.
5. $A$ calcula $k_A = h_2^x$.

$$k_A = k_B = g^{xy}$$

**Ejemplo en $\mathbb{Z}_7^*$ con $g = 3$** (generador: $3^0..3^5 = 1, 3, 2, 6, 4, 5$). Con $x = 2$ e $y = 4$ (verificado):

$h_1 = 3^2 = 2$, $h_2 = 3^4 = 81 \bmod 7 = 4$, $k_A = 4^2 = 16 \bmod 7 = 2$, $k_B = 2^4 = 16 \bmod 7 = 2$. Y $g^{xy} = 3^8 \bmod 7 = 2$.

**Ataques:**

- **Impersonation / masquerading:** solo uno de los participantes ejecuta el protocolo; el adversario se hace pasar por el otro.
- **Man in the middle:** los dos ejecutan el protocolo y el adversario intercepta y cambia $h_1$ y $h_2$; termina con una clave con cada uno. DH sin autenticación es vulnerable.
- **Replay** y **reuso de claves**.

## Esquemas asimétricos

$Gen$ da dos claves: **pública** $pk$ (para cifrar) y **privada** $sk$ (para descifrar). La seguridad depende de que $sk$ sea secreta, no $pk$.

| Ventajas | Desventaja |
|---|---|
| Resuelve la distribución de claves | **Más lento** |
| Una sola $sk$ para hablar con muchos | |
| $pk$ y $sk$ se generan por anticipado | |

> [!important] Si el cifrado de clave pública es determinístico, **no es CPA-seguro**
> En clave pública el adversario siempre puede cifrar lo que quiera (tiene $pk$): compara $Enc_{pk}(m_0)$ con el challenge.

### RSA

**GenRSA:** $(N, p, q) \leftarrow GenModulus(1^n)$; $\varphi(N) = (p-1)(q-1)$; elegir $e$ con $\gcd(e, \varphi(N)) = 1$; $d := e^{-1} \bmod \varphi(N)$. $pk = \langle N, e \rangle$, $sk = \langle N, d \rangle$.

- $Enc$: $c := m^e \bmod N$
- $Dec$: $m := c^d \bmod N$, porque $c^d = (m^e)^d = m^{ed} = m^1 = m \pmod N$.

**Ejemplo (verificado):** $p = 5$, $q = 11$ → $N = 55$, $\varphi = 40$; $e = 3$ → $d = 27$ ($3 \cdot 27 = 81 \equiv 1 \bmod 40$). $m = 7$: $c = 7^3 \bmod 55 = 13$; $13^{27} \bmod 55 = 7$ ✓.

**Con OpenSSL** (la práctica lo muestra en capturas): generar la clave con `openssl genrsa` (cuanto más grande, más tarda en encontrar $p$ y $q$) y verla en texto con `openssl rsa -in privada.pem -text -noout`. Ahí están $p$, $q$, $N$, $e$, $d$ y valores extra para acelerar (CRT: $d \bmod (p-1)$, $d \bmod (q-1)$, $q^{-1} \bmod p$). Más info: [flu-project](https://www.flu-project.com/2019/10/generacion-claves-rsa-Parte-3.html).

### Cifrado híbrido

Combina asimétrico $\pi$ y simétrico $\pi'$:

1. $(pk, sk) \leftarrow Gen(1^n)$.
2. Elegir $k \leftarrow \{0,1\}^n$; $c_1 \leftarrow Enc_{pk}(k)$ y $c_2 \leftarrow Enc'_k(m)$; emitir $(c_1, c_2)$.
3. $k := Dec_{sk}(c_1)$ y $m := Dec'_k(c_2)$.

Es **CPA-seguro** si $\pi$ es CPA-seguro y $\pi'$ es seguro ante eavesdropping. Se usa asimétrico solo para la clave (corta) y simétrico para el mensaje (rápido).

## Firma digital vs MAC

| Firma digital | MAC |
|---|---|
| $(pk, sk)$; $\sigma \leftarrow Sign_{sk}(m)$; $Vrfy_{pk}(m, \sigma)$ | $k$ compartida; $t \leftarrow Mac_k(m)$; $Vrfy_k(m,t)$ |
| Fácil distribución de clave | Una clave por cada receptor |
| Una firma la verifica cualquiera | Un MAC por cada clave |
| **Verificable públicamente** | No verificable públicamente |
| **Provee no repudio** | **No** provee no repudio (el receptor también podría haberlo generado) |
| | Más eficiente |

Los dos aseguran **integridad**.

**Textbook RSA para firmar** ($\sigma := m^d$, verificar $m = \sigma^e$) es **inseguro**: ataque *sin mensaje* (elijo cualquier $\sigma$, calculo $m = \sigma^e \bmod N$ y tengo un par válido) y, además, es multiplicativo ($\sigma_1 \sigma_2$ firma $m_1 m_2$).

**Hash-and-sign:** $\sigma := H(m)^d \bmod N$. Reduce el riesgo: para falsificar hay que encontrar un $m$ con $H(m) = \sigma^e$, lo que pide invertir el hash. Además permite firmar documentos largos.

## PKI y TLS

**PKI (Public Key Infrastructure):** define cómo distribuir y confiar en las $pk$: **certificados**, **jerarquías** de CA, **expiración**, **validez** y **revocación**. Ejemplo argentino: [pki.jgm.gov.ar](https://pki.jgm.gov.ar/).

**TLS (Transport Layer Security):** cifrado, autenticación e integridad entre los extremos.

| Propiedad | Cómo |
|---|---|
| Confidencialidad | Combina asimétrico (acuerdo de clave) y simétrico (datos) |
| Autenticación | Autentica al servidor (y opcionalmente al cliente) con certificados |
| Integridad | Hash / MAC (AEAD en TLS 1.3) |

Referencias: *Applied Cryptography* (Schneier); RFC 2246 (TLS 1.0) y RFC 8446 (TLS 1.3).

## Esquemas asimétricos, RSA y certificados: tabla y cuentas

| Esquema | Claves | Operación | Seguridad | Trampa |
|---|---|---|---|---|
| Diffie-Hellman | $x$ secreto, $g^x$ público | $k = g^{xy}$ | DDH | no autentica → MITM |
| Textbook RSA | $pk=(n,e)$, $sk=(n,d)$, $ed\equiv 1 \bmod \varphi(n)$ | $c = m^e$, $m = c^d \bmod n$ | factorizar $n$ (sin prueba) | **determinístico → no CPA**; maleable → no CCA |
| RSA + PKCS#1 v1.5 | ídem | padding aleatorio `00 02 r 00 m` | se cree CPA | **no CCA** (Bleichenbacher) |
| ElGamal | $pk = h = g^x$ | $(g^y,\ h^y\cdot m)$ con $y$ nuevo | CPA bajo DDH | no reusar $y$ |
| Firma RSA | las de RSA | firma $s = m^d$; verifica $s^e \stackrel{?}{=} m$ | factorizar $n$ | textbook: forja sin mensaje y multiplicativa → **Hashed RSA** $H(m)^d$ |
| DSA / ECDSA | $x$ secreto, $y = g^x$ | firma $(r,s)$ con un $k$ al azar | logaritmo discreto | no reusar $k$ (se despeja $x$) |

> [!example] RSA a mano
> $p = 61$, $q = 53$ → $n = 3233$, $\varphi(n) = 60\cdot 52 = 3120$, $e = 17$.
> **Euclides extendido** para $d = 17^{-1} \bmod 3120$:
> $3120 = 17\cdot 183 + 9$, $\quad 17 = 9\cdot 1 + 8$, $\quad 9 = 8\cdot 1 + 1$
> $1 = 9 - 8 = 2\cdot 9 - 17 = 2\cdot 3120 - 367\cdot 17$ → $d = -367 \equiv 2753$.
> $m = 65$: $c = 65^{17} \bmod 3233 = 2790$ y $2790^{2753} \bmod 3233 = 65$ ✓.

- **Ataques de la Guía 4**: forja sin mensaje (elegir $s$ al azar y publicar $(s^e \bmod n,\ s)$); CCA a textbook RSA ($c' = c\cdot r^e$ → el oráculo devuelve $m\cdot r$ → multiplicar por $r^{-1}$). Verificados con este RSA de juguete.
- **Firma vs MAC**: los dos dan integridad y autenticación; solo la firma es **públicamente verificable**, **transferible** y da **no repudio**. Ninguno frena el replay por sí solo.
- **Direcciones de las claves**: cifrado → la **pública cifra** y la privada descifra. Firma → la **privada firma** y la pública verifica.
- **Certificado X.509**: identidad del titular + **clave pública del titular** + emisor, validez, uso y número de serie, todo **firmado con la privada de la CA**. **Nunca** contiene una clave privada.
- **Validar un certificado**: (1) conseguir la pública del emisor (subir por la cadena hasta una raíz confiable); (2) verificar la **firma de la CA**; (3) vigencia; (4) identidad (el nombre esperado); (5) uso permitido; (6) que no esté revocado (CRL / OCSP).
- **TLS**: confidencialidad + integridad + autenticación (del servidor siempre, del cliente opcional) sobre **PKI**. **Sin** KDC y **sin** no repudio (los datos van con MAC/AEAD de clave compartida). Handshake: nonces $r_1, r_2$ (contra replay) → certificado → *pre-master* (por RSA o DH) → *master* derivado del pre-master y los nonces → *Finished* (MAC de todo lo intercambiado: confirma las claves y detecta manipulación). Detalle en [Protocolos](Clase%205%20-%20Criptograf%C3%ADa%20-%20Protocolos.md).

## Diffie-Hellman a mano

$A$ elige $(G,q,g)$, $x \leftarrow \mathbb{Z}_q$, manda $h_1=g^x$; $B$ elige $y$, manda $h_2=g^y$; $k_A = h_2^{\,x}$, $k_B = h_1^{\,y}$.

- **a)** Intercambio de claves de Diffie-Hellman: acordar un secreto $g^{xy}$ sobre un canal inseguro sin haber compartido nada antes.
- **b)** Ejemplo y valores válidos de $q$ → abajo.
- **c)** La seguridad está en que, viendo $g$, $g^x$ y $g^y$, no se pueda calcular $g^{xy}$ (CDH) **ni distinguirlo de un valor al azar (DDH)**, que es la hipótesis que realmente hace falta. Que el logaritmo discreto sea difícil es necesario pero **no suficiente** (ver [la tabla DL/CDH/DDH](Clase%204%20-%20Criptografía%20-%20Cifrado%20asimétrico%20y%20Firma%20digital.md#La%20seguridad%20Diffie-Hellman)).
- **d)** Problemas: (1) **MITM** — no autentica a nadie, solo resiste atacantes pasivos; se arregla firmando $(g^x,g^y)$ con certificados (Guía 4, ej 7). (2) Los parámetros $(G,q,g)$ los elige $A$ y viajan **sin autenticar**: con $q$ chico o $g$ que no genera el grupo, el logaritmo discreto es fácil. (3) Nada ata $g^x$ a la identidad de $A$ → *masquerading*.

> [!example] Ejemplo numérico hecho a mano
> $p = 23$, $g = 5$. **¿Es generador?** $p-1 = 22 = 2\cdot 11$, así que alcanza con chequear los divisores primos: $5^{22/2} = 5^{11} \equiv 22 \neq 1$ y $5^{22/11} = 5^{2} \equiv 2 \neq 1$ ✓.
>
> **Cuadrados sucesivos**: $5^2 \equiv 2$, $5^4 \equiv 4$, $5^8 \equiv 16 \pmod{23}$.
> - $A$: $x = 6$ → $h_1 = 5^6 = 5^4\cdot 5^2 \equiv 4\cdot 2 = 8$.
> - $B$: $y = 15$ → $h_2 = 5^{15} = 5^8\cdot 5^4\cdot 5^2\cdot 5 \equiv 16\cdot4\cdot2\cdot5 = 640 \equiv 19$.
> - $k_A = 19^6 \bmod 23 = 2$ y $k_B = 8^{15} \bmod 23 = 2$ ✓.

**¿Qué $q$ son válidos?** Un **primo** (así $\mathbb{Z}_q^{*}$ es cíclico y existe una raíz primitiva $g$) y **grande** (hoy ≥ 2048 bits). Mejor todavía un *safe prime* $q = 2q'+1$ con $q'$ primo: si el orden del grupo $q-1$ tuviera solo factores chicos, el logaritmo discreto se resuelve por partes (Pohlig-Hellman). Los exponentes se eligen en $\{1,\dots,q-2\}$: $x=0$ y $x=q-1$ dan $g^x=1$.

> [!warning] Ejemplos degenerados
> En $\mathbb{Z}_5$ con $g=2$ y $x=3$: $h_1 = 2^3 = 8 \equiv 3$. Si además se elige $y = 4 = p-1$, $h_2 = 2^4 \equiv 1$ y la clave vale 1 para **cualquier** $x$. Hay que evitar los exponentes $0$ y $p-1$. Verificado con Python.
>
> Que la exponenciación modular sea costosa es un tema de rendimiento, no un problema de seguridad del protocolo.

## Preguntas de repaso

1. ¿Cuántas claves hacen falta para 100 usuarios con clave privada? ¿Y con un KDC?
2. Repetí el ejemplo de DH en $\mathbb{Z}_7^*$ con $x = 3$, $y = 5$. (Respuesta: $k = 3^{15} \bmod 7 = 6$.)
3. ¿Por qué DH sin autenticar cae ante un MITM y cómo lo evita TLS?
4. ¿Por qué textbook RSA no es CPA-seguro?
5. ¿Qué da una firma que no da un MAC?

### Verdadero o falso

| Afirmación o pregunta | Respuesta |
|---|---|
| El padding aleatorio de RSA es para que sea seguro ante texto cifrado elegido (CCA) | **F**: es para que sea **no determinístico → CPA**. PKCS#1 v1.5 cae ante CCA (Bleichenbacher); para CCA hace falta OAEP |
| Un certificado emitido por una CA contiene siempre la clave pública de la CA | **F**: contiene la clave pública **del titular**, firmada con la **privada de la CA** |
| Un certificado público contiene la clave privada de la entidad certificante | **F**: contiene la **pública del titular** y la **firma** hecha con la privada de la CA |
| En clave pública se usa una clave para cifrar y descifrar y la otra para firmar | **F**: la **pública cifra** y la privada descifra; la **privada firma** y la pública verifica |
| Diffie-Hellman permite que Alice le **envíe** una clave de sesión a Bob | **F**: permite que la **acuerden**: nadie la envía, los dos calculan $g^{xy}$ |

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 4 - Cifrado asimétrico y firma digital](Clase%204%20-%20Criptograf%C3%ADa%20-%20Cifrado%20asim%C3%A9trico%20y%20Firma%20digital.md) — teórica de RSA, Diffie-Hellman, cifrado híbrido y firma.
- [Protocolos](Clase%205%20-%20Criptograf%C3%ADa%20-%20Protocolos.md) — teórica de protocolos (clase 5): Needham-Schroeder y KDC.
- [Práctica 4 - MACs, hash y cifrado autenticado](Pr%C3%A1ctica%204%20-%20Criptograf%C3%ADa%20-%20MACs%2C%20hash%20y%20cifrado%20autenticado.md) — práctica anterior (31/8); define el MAC que acá se compara con la firma y el hash que usa hash-and-sign.
- [Práctica 6 - Políticas, modelos y control de acceso](Pr%C3%A1ctica%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%2C%20modelos%20y%20control%20de%20acceso.md) — práctica siguiente (5/10).
- [Cheatsheet OpenSSL](Cripto%20-%20Cheatsheet%20OpenSSL.md) — comandos para generar y ver claves RSA, firmar y verificar
- [Análisis de protocolos](Práctica%20-%20Criptografía%20-%20Análisis%20de%20protocolos.md) — Diffie-Hellman anónimo y autenticado como fichas, con sus ataques

<!-- notas-relacionadas:fin -->
