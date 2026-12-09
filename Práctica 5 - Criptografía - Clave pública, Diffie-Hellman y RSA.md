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
> Práctica del **14/9/2026** ([PDF, 21 diapositivas](%5FMaterial/criptografia_%26_seguridad/practicas/Clase%205.pdf)). Nota armada el 5/11/2026 solo con las diapositivas; los ejemplos numéricos agregados se verificaron en Python. La teoría está en la [Clase 4 - Cifrado asimétrico y firma digital](Clase%204%20-%20Criptograf%C3%ADa%20-%20Cifrado%20asim%C3%A9trico%20y%20Firma%20digital.md).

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

## Preguntas de repaso

1. ¿Cuántas claves hacen falta para 100 usuarios con clave privada? ¿Y con un KDC?
2. Repetí el ejemplo de DH en $\mathbb{Z}_7^*$ con $x = 3$, $y = 5$. (Respuesta: $k = 3^{15} \bmod 7 = 6$.)
3. ¿Por qué DH sin autenticar cae ante un MITM y cómo lo evita TLS?
4. ¿Por qué textbook RSA no es CPA-seguro?
5. ¿Qué da una firma que no da un MAC?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 4 - Cifrado asimétrico y firma digital](Clase%204%20-%20Criptograf%C3%ADa%20-%20Cifrado%20asim%C3%A9trico%20y%20Firma%20digital.md) — teórica de RSA, Diffie-Hellman, cifrado híbrido y firma.
- [Protocolos](Clase%205%20-%20Criptograf%C3%ADa%20-%20Protocolos.md) — teórica de protocolos (clase 5): Needham-Schroeder y KDC.
- [Práctica 4 - MACs, hash y cifrado autenticado](Pr%C3%A1ctica%204%20-%20Criptograf%C3%ADa%20-%20MACs%2C%20hash%20y%20cifrado%20autenticado.md) — práctica anterior (31/8); define el MAC que acá se compara con la firma y el hash que usa hash-and-sign.
- [Práctica 6 - Políticas, modelos y control de acceso](Pr%C3%A1ctica%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%2C%20modelos%20y%20control%20de%20acceso.md) — práctica siguiente (5/10).

<!-- notas-relacionadas:fin -->
