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
  - modos de operación
  - CBC
  - CTR
  - maleabilidad
---
# Práctica 3 - Seudoaleatoriedad, CPA y DES

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Fuente
> Práctica del **24/8/2026** (PDF, 10 diapositivas (archivado en `Pasados/A4C1/Criptografia_y_Seguridad/practicas/Clase 3.pdf`)). Nota armada el 5/11/2026 solo con las diapositivas. La teoría completa está en la [Clase 2 - Cifrado](Criptografia%20y%20seguridad%20Clase%202%20-%20Cifrado.md).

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

## Modos de operación: ¿es válido este modo?

La pregunta típica: *"$C_0 = IV$, $C_i = \dots$ ¿Es un esquema de cifrado en bloque válido? Comparar la confidencialidad y la tolerancia a errores contra CBC, CTR y OFB."*

> [!example] Receta
> 1. **¿Es válido? = ¿se puede descifrar?** Despejar $M_i$ en función de lo que tiene el receptor ($C_i$, $C_{i-1}$, $k$). Si hay que invertir $E_k$, la primitiva tiene que ser una **permutación** ($D_k$ tiene que existir). Si $E_k$ solo genera un *keystream* que se XORea (CTR, OFB, CFB), **no hace falta** $D_k$: alcanza con una PRF.
> 2. **¿Es CPA-secure?** Primero: ¿es determinístico? (IV fijo o sin IV → no). Si hay IV aleatorio, buscar una combinación de valores **públicos** que dé $E_k(\text{algo que depende solo de } M_i)$. Si existe, el ataque es: desafío con $m_0 = M\|M$ y $m_1 = M\|M'$, y comparar.
> 3. **Error de un bit en $C_i$**: marcar en qué fórmulas de descifrado aparece $C_i$. Si ahí $C_i$ **pasa por $D_k$** → ese bloque plano sale **entero** basura. Si solo entra en un **XOR** → sale invertido **el mismo bit**.
> 4. **Eficiencia**: ¿se paraleliza el cifrado, el descifrado? ¿se puede precalcular el keystream? ¿hay acceso aleatorio?

| Modo | Cifrado | Descifrado | CPA-secure si… | Error de 1 bit en $C_i$ | ¿Usa $D_k$? | Paraleliza |
|---|---|---|---|---|---|---|
| ECB | $C_i = E_k(M_i)$ | $M_i = D_k(C_i)$ | **nunca** (determinístico) | $M_i$ entero | sí | todo |
| CBC | $C_i = E_k(M_i\oplus C_{i-1})$ | $M_i = D_k(C_i)\oplus C_{i-1}$ | IV aleatorio e impredecible | $M_i$ entero + **el mismo bit** de $M_{i+1}$ | sí | solo descifrado |
| CFB | $C_i = M_i\oplus E_k(C_{i-1})$ | $M_i = C_i\oplus E_k(C_{i-1})$ | IV aleatorio | el mismo bit de $M_i$ + $M_{i+1}$ entero | no | solo descifrado |
| OFB | $S_i = E_k(S_{i-1})$, $C_i = M_i\oplus S_i$ | igual | IV aleatorio, nunca repetido | **solo el mismo bit** de $M_i$ | no | keystream precalculable |
| CTR | $C_i = M_i\oplus E_k(\text{nonce}\|i)$ | igual | $(k,\text{nonce})$ nunca repetido | **solo el mismo bit** de $M_i$ | no | todo + acceso aleatorio |

- **Bloque perdido o insertado**: ECB, CBC y CFB se resincronizan solos (CBC pierde 2 bloques); OFB y CTR se desincronizan.
- **Error en el plano** durante el cifrado CBC (Guía 2, ej 6a): cambia **todos** los $C$ siguientes, pero al descifrar solo sale mal ese $M_i$ (el que ya venía mal).
- **CFB de 8 bits con bloque de 64** (Guía 2, ej 6c): el error afecta ese byte y los 8 siguientes.

![imagen|480](Attachments/Clase%202%20-%20Encadenamiento%20CBC.png)

### CBC con el XOR al revés: $C_i = E_k(C_{i-1}\oplus M_i)$

Es **CBC tal cual** (el XOR conmuta). Válido: $M_i = D_k(C_i)\oplus C_{i-1}$. Confidencialidad: la de CBC, CPA-secure con IV aleatorio. Errores: los de CBC (tabla).

### ECB disfrazado: $C_i = E_k(M_i)\oplus C_{i-1}$

- **a) Válido**: $C_i\oplus C_{i-1} = E_k(M_i)$ → $M_i = D_k(C_i\oplus C_{i-1})$.
- **b) No es CPA-secure**: el encadenamiento es cosmético. $C_i\oplus C_{i-1} = E_k(M_i)$ es **ECB disfrazado**, porque los dos $C$ son públicos. Ataque: $m_0 = M\|M$, $m_1 = M\|M'$; con el desafío $(C_0, C_1, C_2)$, responder $b'=0$ si $C_2\oplus C_1 = C_1\oplus C_0$. Gana con probabilidad 1. En cambio CBC y OFB son CPA con IV aleatorio, y CTR si no se repite $(k,\text{nonce})$.
- **Errores**: un bit mal en $C_i$ aparece en $C_i\oplus C_{i-1}$ **y** en $C_{i+1}\oplus C_i$, y los dos **pasan por $D_k$** → $M_i$ y $M_{i+1}$ salen **enteros** basura. Es peor que CBC, donde $M_{i+1}$ tiene un solo bit cambiado. En OFB y CTR cambia solo ese bit.

> [!success] Verificado
> Simulé los dos esquemas con una permutación aleatoria de 8 bits como $E_k$: el ataque CPA gana los 2000 juegos; un bit cambiado en $C_2$ deja $M_2$ y $M_3$ enteros mal en este esquema, contra $M_2$ entero + un solo bit de $M_3$ en CBC; en OFB cambia un solo bit.

> [!warning] No confundir con OFB
> En OFB el error **no** pasa a otro bloque: cambia solo ese bit. Y en este esquema el bloque contiguo no sale "afectado" como en CBC (un bit): sale ilegible.

### CTR con una $E$ que no tiene inversa

- **a) Es válido**: $C_i = M_i\oplus E_k(\text{nonce}\|i)$ y $M_i = C_i\oplus E_k(\text{nonce}\|i)$. $D_k$ no aparece nunca: alcanza con una **PRF**. Es la misma idea del V/F "toda primitiva de bloque tiene que ser reversible".
- **b) Nonce**: se concatena con el contador en cada bloque; el par $(k,\text{nonce})$ **no se repite nunca**. Si se repite, $C\oplus C' = M\oplus M'$, como un OTP reusado.
- **c) Ventaja**: cifra y descifra en paralelo, precalcula el keystream, accede a cualquier bloque sin procesar los anteriores y no necesita padding.

### CBC: sacar y agregar bloques

$C_0 = IV$, $C_k = E_k(M_k\oplus C_{k-1})$.

- **a) Se borra $C_0$**: se pierde **solo $M_1$** ($M_1 = D_k(C_1)\oplus C_0$). $M_2,\dots,M_n$ salen bien, porque cada uno necesita solo su $C$ y el anterior.
- **b) Se borra $C_n$**: se pierde **solo $M_n$**.
- **c) Anteponer $M_0$ sin recifrar todo**: el viejo $C_0$ pasa a ser el cifrado de $M_0$ y el nuevo IV es
$$IV' = D_k(C_0)\oplus M_0 .$$
Se transmite $IV', C_0, C_1,\dots,C_n$. Chequeo: $D_k(C_0)\oplus IV' = M_0$ ✓. Hace falta $k$ (solo lo puede hacer el usuario legítimo).

> [!success] Verificado
> Los tres puntos, con la misma simulación. Al borrar $C_0$ se pierde **solo el primer bloque**, no el mensaje.

**Para practicar la mecánica** (Guía 2, ej 7): $E(K,M) = M\cdot K \bmod 32$, CBC con $IV = 19$, $K = 7$, $M = 24, 17, 26, 25, 12$ → $C = 13, 4, 18, 13, 7$. Para descifrar se multiplica por $K^{-1} = 23$ ($7\cdot 23 = 161 \equiv 1 \bmod 32$). Espacio efectivo de claves: $\varphi(32) = 16$ (solo las $K$ impares son invertibles). Verificado.

### Modos de bloque inventados

Tres preguntas, en este orden (es la receta de arriba con atajos):

1. **¿Qué entra a $E_k$?** Si en algún bloque la entrada depende **solo de $M$** (sin IV ni nada aleatorio), ese bloque es ECB → determinístico → **no CPA**. Si además dos bloques del **mismo** mensaje se pueden igualar, ni siquiera es **EAV** (alcanza un desafío, sin oráculo).
2. **¿Qué se XORea con $M$?** Si es un keystream que se repite entre bloques o entre mensajes → $C \oplus C' = M \oplus M'$, un OTP reusado.
3. **¿Se cancela el encadenamiento con valores públicos?** Combinar $C_i$, $C_{i-1}$ e $IV$ para aislar $E_k(\text{algo que depende solo de } M_i)$. Si se puede, el encadenamiento es cosmético.

Para **errores**: escribir el descifrado de $M_i$, $M_{i+1}$ y $M_{i+2}$ y seguir a $C_i$. Si pasa por $D_k$ → bloque entero. Si solo entra en un XOR → el mismo bit. Si el $M$ ya descifrado entra en el cálculo del siguiente → **se propaga para siempre**.

| Forma | Qué es en realidad | ¿Válido? | ¿CPA-secure? | Un bit mal en $C_i$ |
|---|---|---|---|---|
| $C_i = E_k(M_i\oplus C_{i-1})$ | **CBC** | sí: $M_i = D_k(C_i)\oplus C_{i-1}$ | sí, con IV aleatorio e impredecible | $M_i$ entero + mismo bit de $M_{i+1}$ |
| $C_i = E_k(M_i)\oplus C_{i-1}$ | **ECB disfrazado**: $C_i\oplus C_{i-1} = E_k(M_i)$ | sí | **no**: $X\|X$ vs $X\|Y$, mirar si $C_2\oplus C_1 = C_1\oplus C_0$ | $M_i$ y $M_{i+1}$ enteros |
| $C_i = M_i\oplus E_k(C_{i-1})$ | **CFB** | sí, sin $D_k$ | sí, con IV aleatorio | mismo bit de $M_i$ + $M_{i+1}$ entero |
| $S_i = E_k(S_{i-1})$, $C_i = M_i\oplus S_i$ | **OFB** | sí, sin $D_k$ | sí, IV nunca repetido | solo ese bit |
| $C_i = M_i\oplus E_k(\text{nonce}\,\|\,i)$ | **CTR** | sí, sin $D_k$ | sí, $(k,\text{nonce})$ nunca repetido | solo ese bit |
| $C_i = M_i\oplus E_k(IV)$, el mismo pad en todos los bloques | OTP reusado dentro del mensaje | sí | **no, ni EAV**: $C_1\oplus C_2 = M_1\oplus M_2$; con $X\|X$ vs $X\|Y$ se ve si $C_1 = C_2$ | solo ese bit |
| $C_i = E_k(M_i\oplus IV)$, el mismo IV en todos los bloques | ECB con una máscara fija | sí | **no, ni EAV**: bloques iguales → cifrados iguales ($X\|X$ vs $X\|Y$) | solo $M_i$, entero |
| $C_i = E_k(M_i\oplus i)$, sin IV | ECB con una máscara conocida | sí | **no**: determinístico | solo $M_i$, entero |
| $C_i = E_k(M_i\oplus M_{i-1})$, $M_0 = IV$ | "CBC con el plano" | sí, en orden: $M_i = D_k(C_i)\oplus M_{i-1}$ | **no**: desde el bloque 2 la entrada no depende del IV; pedir $Enc(X\|Y)$ y comparar $C_2$ | $M_i$ y **todos** los siguientes |
| $C_i = M_i\oplus E_k(M_{i-1})$, $M_0 = IV$ | keystream que depende del plano anterior | sí, en orden | **no**: $Enc(X\|X)$ entrega $E_k(X) = C_2\oplus X$; con $X\|Y$ vs $X\|Y'$ se descifra el bloque 2 | mismo bit de $M_i$ + **todos** los siguientes |
| $C_i = E_k(M_i\oplus M_{i-1}\oplus C_{i-1})$ | **PCBC** (existe: Kerberos v4) | sí | se argumenta como CBC: la entrada lleva $C_{i-1}$, impredecible | $M_i$ y **todos** los siguientes |
| CBC con IV = último $C$ del mensaje anterior | CBC con IV **predecible** | sí | **no** (BEAST): si el próximo IV es $IV'$, pedir $Enc(IV'\oplus IV_c\oplus m_0)$ y comparar con el $C_1$ del desafío | como CBC |

> [!success] Verificado
> Simulé las doce formas con una permutación aleatoria de 8 bits como $E_k$: todas descifran bien, los ataques de la columna CPA ganan los 2000 juegos (CBC con IV aleatorio, como control, queda en ~50 %) y la propagación de errores sale como dice la última columna.

> [!tip] Cómo escribir "no es CPA-secure"
> Nombrar $m_0$ y $m_1$ del mismo largo, decir **qué se le pide al oráculo** (si hace falta), **qué se compara** en el desafío y cerrar con $\Pr[\text{PrivK}^{cpa}_{A,\Pi}=1] = 1 > \tfrac12 + negl(n)$. Si el ataque no usa el oráculo, agregar que ni siquiera es EAV-secure para mensajes de más de un bloque.

## Resolver un experimento CPA

$\text{PrivK}^{CPA}_{A,\Pi}(n)$:

1. $k \leftarrow Gen(1^n)$.
2. $A$ tiene un oráculo $Enc_k(\cdot)$ y emite $m_0$, $m_1$ de igual longitud.
3. Se sortea $b\in\{0,1\}$ y $A$ recibe $c \leftarrow Enc_k(m_b)$.
4. $A$ sigue usando el oráculo y emite $b'$.
5. Éxito si $b' = b$. El esquema es seguro si $\Pr[\text{éxito}] \le \tfrac12 + negl(n)$ para todo $A$ PPT.

EAV es lo mismo **sin** oráculo; CCA agrega un oráculo de $Dec_k$ que no se puede usar sobre el propio $c$.

> [!example] Receta para romperlo
> 1. **¿Es determinístico?** (mismo $m$ → mismo $c$). Si sí: pedirle al oráculo $Enc_k(m_0)$ y compararlo con el desafío. Gana con probabilidad 1. Así caen ECB, textbook RSA, sustitución y Vigenère.
> 2. **¿Es lineal o afín en la clave?** Pedir cifrados de mensajes conocidos, plantear el sistema y **despejar la clave**. Con la clave se descifra el desafío.
> 3. **¿Hay una relación visible entre bloques** (como el ECB disfrazado de arriba)? Elegir $m_0$, $m_1$ que la activen o no.
> 4. Cerrar con la cuenta: $\Pr[\text{PrivK}^{CPA}_{A,\Pi}=1] = \tfrac12\cdot 1 + \tfrac12\cdot 1 = 1 > \tfrac12 + negl(n)$ → no es CPA-secure.

### Un esquema afín: $(r,\; ar+b+m)$

$k = (a,b)$, $Enc_k(m) = (r,\; ar+b+m) \bmod p$ con $r$ aleatorio. Variante: $r = (a+b) \bmod p$.

- **Con $r = a+b$**: $c = \big(a+b,\; a(a+b)+b+m\big)$. La primera componente es **constante** y la segunda es $m$ + constante → el esquema es **determinístico**. Se pide $Enc(m_0)$ al oráculo y se compara con el desafío: gana siempre → **no es CPA-secure**.
- **Con $r$ aleatorio** (el original) **tampoco** es CPA-secure. Dos consultas con $m = 0$ dan $(r_1, s_1 = ar_1+b)$ y $(r_2, s_2 = ar_2+b)$, y de ahí
$$a = \frac{s_1-s_2}{r_1-r_2}, \qquad b = s_1 - a\,r_1 \pmod p \qquad (r_1\neq r_2).$$
Con $(a,b)$ se descifra el desafío. Es lineal: dos pares alcanzan. Verificado.

> [!warning] Determinístico implica **no** CPA-secure
> El esquema deja de ser seguro porque el $r$ dejó de ser aleatorio, no al revés.

**Guía 2, ej 5** — los dos son determinísticos, así que cae la regla 1. Sustitución: con $m_0 = \texttt{aa}$ y $m_1 = \texttt{ab}$, si el cifrado tiene las dos letras iguales era $m_0$. Vigenère: cifrar $\texttt{aaa}\dots$ con el oráculo devuelve la clave, y con ella se descifra el desafío.

**CCA en una línea**: lo que rompe CCA es la **maleabilidad**. Se modifica el desafío a un $c' \neq c$, se pide $Dec(c')$ y se deshace el cambio: flujo/CTR/OFB con $c' = c\oplus\Delta$ (Guía 4, ej 15), textbook RSA con $c' = c\cdot r^e$ (Guía 4, ej 17). Lo arregla **Encrypt-then-MAC** con claves independientes.

## Preguntas de repaso

1. ¿Por qué el pseudo-OTP con $G$ no es seguro si se reusa la clave?
2. ¿Qué diferencia hay entre los modos sincrónico y asincrónico?
3. ¿Por qué $\langle r, F_k(r) \oplus m \rangle$ es CPA-seguro y $F_k(m)$ no?
4. ¿Qué pasa si se cifra dos veces con una clave débil de DES?

### Verdadero o falso

| Afirmación o pregunta | Respuesta |
|---|---|
| Toda función de cifrado simétrica tiene que ser inyectiva | **V**: si dos mensajes dieran el mismo cifrado con la misma clave, no se podría descifrar |
| En cifrado en bloque, sea cual sea el modo, la primitiva tiene que ser reversible | **F**: ECB y CBC necesitan $D_k$ (permutación); **CTR, OFB y CFB** solo usan $E_k$ y alcanza con una **PRF** |

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 2 - Cifrado](Criptografia%20y%20seguridad%20Clase%202%20-%20Cifrado.md) — teórica de estos temas: seguridad computacional, PRG, PRF, CPA, modos de operación y DES.
- [Práctica 4 - MACs, hash y cifrado autenticado](Pr%C3%A1ctica%204%20-%20Criptograf%C3%ADa%20-%20MACs%2C%20hash%20y%20cifrado%20autenticado.md) — práctica siguiente (31/8); construye MACs con la misma función seudoaleatoria $F_k$.
- [Practica 1](Practica%201%20-%20criptografia%20y%20seguridad.md) — práctica de cifrados clásicos y tipos de ataque (texto plano elegido = CPA).

<!-- notas-relacionadas:fin -->
