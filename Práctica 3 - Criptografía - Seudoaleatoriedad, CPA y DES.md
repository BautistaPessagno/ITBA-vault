---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Práctica
Created: 2026-11-05
temas:
  - seguridad computacional
  - secreto perfecto
  - seudoaleatoriedad
  - generador seudoaleatorio
  - stream cipher
  - RC4
  - LFSR
  - función seudoaleatoria
  - block cipher
  - seguridad ante eavesdropping
  - seguridad ante CPA
  - experimento PrivK CPA
  - modo sincrónico y asincrónico
  - DES
  - red de Feistel
  - claves débiles y semidébiles
---
# Práctica 3 - Seudoaleatoriedad, CPA y DES

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Fuente
> Práctica del **24/8/2026** ([PDF, 10 diapositivas](%5FMaterial/criptografia_%26_seguridad/practicas/Clase%203.pdf)). Nota armada el 5/11/2026 solo con las diapositivas. La teoría completa está en la [Clase 2 - Cifrado](Criptografia%20y%20seguridad%20Clase%202%20-%20Cifrado.md).

## Resumen

La práctica pasa del **secreto perfecto** (imposible con claves cortas) a la **seguridad computacional**: alcanza con que un adversario *eficiente* (PPT) tenga probabilidad de éxito *despreciable*. La herramienta es la **seudoaleatoriedad**: un generador (stream cipher) o una función (block cipher) que parecen aleatorios.

## Tres objetos seudoaleatorios

| Objeto | Qué es | En la práctica |
|---|---|---|
| **Cadena seudoaleatoria** | Parece una cadena con distribución uniforme | |
| **Generador seudoaleatorio $G$** | Algoritmo determinístico que expande una semilla corta $s$ ($\|s\| = n$) a $r = G(s)$ de longitud $\ell(n) > n$. La semilla es el secreto | **Stream cipher** (RC4, LFSR) |
| **Función seudoaleatoria $F_k$** | Indistinguible de una función elegida al azar entre todas las $\{0,1\}^n \to \{0,1\}^n$ | **Block cipher** |

> [!warning] LFSR solo no es un PRG seguro
> La diapositiva pone el LFSR como ejemplo de stream cipher. Un LFSR solo es **lineal**: con $2L$ bits de salida se recupera el estado con Berlekamp-Massey. Se usa como componente, combinado con algo no lineal. RC4 tampoco se recomienda hoy (RFC 7465 lo prohíbe en TLS).

## OTP con un generador: seguro ante eavesdropping

- $k \leftarrow Gen(1^n)$, $\|k\| = n$
- $c := G(k) \oplus m$ y $m := G(k) \oplus c$, con $\|m\| = \ell(n) > n$

$$\Pr[PrivK^{eav}_{A,\pi}(n) = 1] \le \tfrac12 + negl(n)$$

Es seguro **solo para un mensaje de longitud fija**. Con **varios mensajes** y la misma clave, $c_1 \oplus c_2 = m_1 \oplus m_2$. Para varios mensajes:

- **Modo sincrónico:** un solo flujo de $G$ que se va consumiendo (emisor y receptor guardan el estado).
- **Modo asincrónico:** cada mensaje usa un $iv$ nuevo: $c_i = G(k, iv_i) \oplus m_i$, y se manda el $iv$.

## Con una función seudoaleatoria: seguro ante CPA

- $Gen$: $k \leftarrow \{0,1\}^n$
- $Enc$: para $\|m\| = n$, elegir $r \leftarrow \{0,1\}^n$ y emitir $c := \langle r,\ F_k(r) \oplus m \rangle$
- $Dec$: dado $\langle r, s \rangle$, $m := F_k(r) \oplus s$

El $r$ aleatorio hace que el cifrado sea **probabilístico**: cifrar dos veces el mismo $m$ da cifrados distintos.

### Experimento $PrivK^{cpa}_{A,\pi}(n)$

1. $k \leftarrow Gen(1^n)$.
2. $A$ recibe $1^n$ y acceso a un **oráculo** $Enc_k(\cdot)$; emite $m_0, m_1$ de igual longitud.
3. Se elige $b \leftarrow \{0,1\}$ y se le da a $A$ el *challenge* $c \leftarrow Enc_k(m_b)$.
4. $A$ sigue usando el oráculo y emite $b'$.
5. Éxito (salida 1) si $b' = b$.

Seguro ante CPA si $\Pr[PrivK^{cpa}_{A,\pi}(n) = 1] \le \tfrac12 + negl(n)$ para todo $A$ PPT.

> [!tip] Consecuencia
> Un esquema **determinístico** nunca es CPA-seguro: el adversario pide al oráculo el cifrado de $m_0$ y lo compara con el challenge.

## DES

- Bloque de 64 bits en dos mitades de 32 ($L$, $R$); clave efectiva de **56 bits**; 16 rondas de **Feistel**.
- Ronda: $L_i = R_{i-1}$, $R_i = L_{i-1} \oplus F(R_{i-1}, K_i)$.
- $F$: (1) expansión-permutación de 32 a 48 bits, XOR con la subclave de 48 bits, (2) sustitución en las **S-box** (la parte no lineal), (3) permutación P-box.
- La subclave sale de las mitades $C$, $D$ de 28 bits, rotadas y con compresión-permutación a 48 bits.

**Claves débiles:** generan las 16 subclaves iguales, entonces $E_k = D_k$ y $E_k(E_k(m)) = m$. DES tiene 4.

**Claves semidébiles:** vienen de a pares $(k_x, k_y)$ con $E_{k_x}(E_{k_y}(m)) = m$; generan solo 2 subclaves distintas. Hay 6 pares. (La diapositiva dice "2 o 4": las de 4 subclaves distintas se llaman *posiblemente débiles*.)

Recursos de la práctica: videos de LFSR, RC4 y DES, y una implementación de DES y AES en Material Didáctico/Extra.

## Preguntas de repaso

1. ¿Por qué el pseudo-OTP con $G$ no es seguro si se reusa la clave?
2. ¿Qué diferencia hay entre los modos sincrónico y asincrónico?
3. ¿Por qué $\langle r, F_k(r) \oplus m \rangle$ es CPA-seguro y $F_k(m)$ no?
4. ¿Qué pasa si se cifra dos veces con una clave débil de DES?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 2 - Cifrado](Criptografia%20y%20seguridad%20Clase%202%20-%20Cifrado.md) — teórica de estos temas: seguridad computacional, PRG, PRF, CPA, modos de operación y DES.
- [Práctica 4 - MACs, hash y cifrado autenticado](Pr%C3%A1ctica%204%20-%20Criptograf%C3%ADa%20-%20MACs%2C%20hash%20y%20cifrado%20autenticado.md) — práctica siguiente (31/8); construye MACs con la misma función seudoaleatoria $F_k$.
- [Practica 1](Practica%201%20-%20criptografia%20y%20seguridad.md) — práctica de cifrados clásicos y tipos de ataque (texto plano elegido = CPA).

<!-- notas-relacionadas:fin -->
