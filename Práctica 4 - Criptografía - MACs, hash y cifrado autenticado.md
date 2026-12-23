---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Práctica
Created: 2026-11-05
temas:
  - MAC
  - experimento MAC-forge
  - replay
  - MAC de longitud fija
  - MAC de longitud variable
  - CBC-MAC
  - funciones de hash
  - resistencia a colisiones
  - segunda preimagen
  - preimagen
  - Merkle-Damgård
  - NMAC
  - HMAC
  - cifrado autenticado
  - seguridad ante CCA
  - encrypt-then-MAC
---
# Práctica 4 - MACs, hash y cifrado autenticado

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Fuente
> Práctica del **31/8/2026** (PDF, 18 diapositivas (archivado en `Pasados/A4C1/Criptografia_y_Seguridad/practicas/Clase 4.pdf`)). Nota armada el 5/11/2026 solo con las diapositivas. La teoría completa está en la [Clase 3 - MACs y modo autenticado](Clase%203%20-%20Criptografia%20-%20MACs%20y%20modo%20autenticado.md).

## Resumen

Cifrar da **confidencialidad** pero no detecta alteraciones. Para **integridad/autenticación** se usa un **MAC**. La práctica arma MACs seguros (longitud fija, variable, CBC-MAC), presenta las funciones de hash y sus niveles de seguridad, y cierra con **cifrado autenticado**: *encrypt-then-MAC* con claves independientes es CCA-seguro.

## MAC: esquema y seguridad

$\Pi = (Gen, Mac, Vrfy)$: $k \leftarrow Gen(1^n)$; $t \leftarrow Mac_k(m)$ y se manda $\langle m, t \rangle$; $b := Vrfy_k(m,t)$, con $b = 1$ si es válido.

**Experimento $MAC\text{-}forge_{A,\Pi}(n)$:**

1. $k \leftarrow Gen(1^n)$.
2. $A$ recibe $1^n$ y acceso al oráculo $Mac_k(\cdot)$. $Q$ = mensajes que preguntó. Emite $\langle m, t \rangle$.
3. Éxito si $Vrfy_k(m,t) = 1$ **y** $m \notin Q$.

Seguro (infalsificable ante mensaje elegido) si $\Pr[MAC\text{-}forge = 1] \le negl(n)$.

> [!warning] El MAC no protege contra **replay**
> Un $\langle m, t \rangle$ viejo sigue verificando. Se agregan **números de secuencia** o **timestamps**.

## Construcciones

**Longitud fija $n$:** $t := F_k(m)$ con $F$ seudoaleatoria y $\|m\| = \|k\| = n$. $Vrfy$ devuelve 0 si $\|m\| \ne n$, y si no, compara $F_k(m) = t$.

**Longitud variable** (a partir de un MAC de longitud fija $Mac'$): para $\|m\| = L < 2^{n/4}$, partir $m$ en $d$ bloques de $n/4$ bits (con relleno de ceros), elegir $r \leftarrow \{0,1\}^{n/4}$ y calcular

$$t_i = Mac'_k(r \,\|\, L \,\|\, i \,\|\, m_i) \quad i = 1..d \qquad \text{emitir } \langle r, t_1, \dots, t_d \rangle$$

$r$ evita mezclar bloques de mensajes distintos, $L$ evita truncar, $i$ evita reordenar. Es seguro pero **ineficiente** (una etiqueta por bloque).

**CBC-MAC:** $t_0 = 0^n$, $t_i = F_k(t_{i-1} \oplus m_i)$, se emite solo $t_\ell$. Es infalsificable **solo si todos los mensajes tienen la misma longitud**. Para longitudes distintas:

1. Derivar la clave de la longitud: $k_\ell := F_k(\ell)$ y $t \leftarrow CBC\text{-}MAC_{k_\ell}(m)$.
2. Anteponer la longitud: $m' := \|m\| \,\|\, m$ y $t \leftarrow CBC\text{-}MAC_k(m')$.
3. Dos claves independientes: $t \leftarrow CBC\text{-}MAC_{k_1}(m)$ y $\hat t := F_{k_2}(t)$.

> [!note] Lectura de la diapositiva
> En el PDF las opciones 1 y 2 se ven como "$F_k(m)$" y "$m \| m$" por cómo quedó la fórmula. Según Katz-Lindell (§4.4) se usa la **longitud** $\ell = \|m\|$, no el mensaje.

## Funciones de hash

Comprimen una entrada de cualquier longitud a una salida fija. Las **colisiones existen** siempre (hay más entradas que salidas); lo que importa es que sean difíciles de encontrar.

| Nivel (de más fuerte a más débil) | Desafío |
|---|---|
| **Resistente a colisiones** | Encontrar $x \ne x'$ con $H(x) = H(x')$ |
| **Resistente a segundas preimágenes** | Dado $x$, encontrar $x' \ne x$ con $H(x') = H(x)$ |
| **Resistente a preimagen** | Dado $y = H(x)$, encontrar algún $x'$ con $H(x') = y$ |

**Tamaño de salida:** por la paradoja del cumpleaños, una colisión cuesta ≈ $2^{\ell/2}$. Con 160 bits son $2^{80}$ cómputos: la diapositiva pide **al menos 160 bits**, condición necesaria pero no suficiente. (Hoy se recomiendan 256.)

| Primitiva | Salida | Construcción |
|---|---|---|
| MD5 | 128 bits | Iterativa (Merkle-Damgård) — rota |
| SHA-1 | 160 bits | Merkle-Damgård — colisiones prácticas desde 2017 |
| SHA-3 (Keccak) | 224/256/384/512 | **Esponja** |

### Merkle-Damgård

Convierte una función de compresión $h^s: \{0,1\}^{2\ell} \to \{0,1\}^\ell$ resistente a colisiones en un hash $H^s$ para mensajes de longitud $L < 2^\ell$:

- $z_0 = 0^\ell$, partir $x$ en $B$ bloques de $\ell$ bits, y agregar $x_{B+1} = L$.
- $z_i = h^s(z_{i-1} \,\|\, x_i)$; la salida es $z_{B+1}$.

**Una colisión en $H^s$ solo puede ocurrir si hay una colisión en $h^s$.**

### NMAC y HMAC

- **NMAC:** claves $(k_1, k_2)$; $t := h^s_{k_1}(H^s_{k_2}(m))$. Un hash con clave por dentro y una compresión con otra clave por fuera.
- **HMAC:** una sola clave $k$ y un $IV$ fijo:

$$t := H^s_{IV}\big((k \oplus opad) \,\|\, H^s_{IV}((k \oplus ipad) \,\|\, m)\big)$$

> [!bug] ipad y opad están invertidos en la diapositiva
> La práctica dice `opad = 0x36` e `ipad = 0x5C`. El RFC 2104 dice **ipad = 0x36** (hash interno) y **opad = 0x5C** (hash externo). Mismo error que la teórica de la Clase 3; está marcado en la [Clase 3](Clase%203%20-%20Criptografia%20-%20MACs%20y%20modo%20autenticado.md).

## Cifrado autenticado

Objetivo: **privacidad + integridad** = CCA-seguro + MAC infalsificable.

**Experimento $PrivK^{cca}_{A,\pi}(n)$:** igual que CPA, pero $A$ además tiene oráculo de **descifrado** $Dec_k(\cdot)$; no puede pedir descifrar el challenge $c$.

| Combinación | Qué se emite | ¿Seguro? |
|---|---|---|
| **Cifrar y autenticar** por separado | $c \leftarrow Enc_{k_1}(m)$, $t \leftarrow Mac_{k_2}(m)$ | **Inseguro**: $t$ puede filtrar información de $m$ (un MAC determinístico delata mensajes repetidos) |
| **Autenticar y luego cifrar** | $c \leftarrow Enc_{k_1}(m \,\|\, Mac_{k_2}(m))$ | Puede ser seguro, requiere prueba (ataques de padding) |
| **Cifrar y luego autenticar** | $c \leftarrow Enc_{k_1}(m)$, $t \leftarrow Mac_{k_2}(c)$ | **Seguro** si cifrado y MAC lo son y las claves son independientes |

**Construcción segura (Katz-Lindell, teorema 4.20 en la diapositiva):** $\pi_E$ CPA-seguro y $\pi_M$ MAC seguro con **etiquetas únicas**.

- $Gen'$: $k_1 \leftarrow Gen_E$, $k_2 \leftarrow Gen_M$ (independientes).
- $Enc'$: $c \leftarrow Enc_{k_1}(m)$, $t \leftarrow Mac_{k_2}(c)$; emitir $\langle c, t \rangle$.
- $Dec'$: si $Vrfy_{k_2}(c,t) = 1$, devolver $Dec_{k_1}(c)$; si no, fallo.

La idea: el oráculo de descifrado no le sirve al adversario, porque cualquier $c$ que él arme sin la clave del MAC se rechaza.

## Ejercicio de la práctica (resuelto)

> Sea $F$ una función seudoaleatoria biyectiva fuerte, $Enc_k(m) = F_k(m \| r)$ y $Mac_k(c) = F^{-1}_k(c)$ (que pasa MAC-forge). Probar que *encrypt-then-MAC* con **la misma clave** no es CCA-seguro.

Con la misma $k$, la etiqueta es

$$t = Mac_k(c) = F^{-1}_k(F_k(m \,\|\, r)) = m \,\|\, r$$

**La etiqueta es el mensaje en claro.** El adversario elige $m_0 \ne m_1$, recibe $\langle c, t \rangle$ y mira los primeros bits de $t$: acierta $b$ con probabilidad 1. Ni siquiera hace falta el oráculo de descifrado, así que tampoco es seguro ante eavesdropping. Moraleja: **las claves de cifrado y MAC tienen que ser independientes.**

## Propiedades, ataques y un ejercicio resuelto

- Un **MAC** da **integridad + autenticación de origen** entre quienes comparten $k$. **No** da confidencialidad ($m$ va en claro), **ni no repudio** (los dos tienen $k$), **ni protege contra replay** (hace falta nonce, timestamp o número de secuencia).
- Seguridad: **Mac-forge**. Con un oráculo $Mac_k(\cdot)$, producir un $(m,t)$ válido con $m$ que no se haya consultado.
- **Para romper un MAC propuesto** (Guía 3, ej 1 y 2): pedir el MAC de $0^n$ y ver si sale la clave o algo reutilizable ($G(k)\oplus m$ entrega $G(k)$; $k\oplus \text{first}(m)$ entrega $k$), o buscar dos mensajes con el mismo tag (con el XOR de bloques alcanza permutar bloques: *"el auto es azul y el lápiz rojo"* ↔ *"el auto es rojo y el lápiz azul"*).
- **CBC-MAC**: $t_0 = 0^n$ (IV **fijo**), $t_i = F_k(t_{i-1}\oplus m_i)$, se emite solo $t_\ell$. Es seguro **solo con longitud fija**. Con longitud variable: si $t = Mac_k(m)$ para un $m$ de un bloque, entonces $(m\,\|\,(m\oplus t),\ t)$ verifica. Arreglos: **prefijar** la longitud (como sufijo no sirve), usar $k_\ell = F_k(\ell)$, o cifrar el tag con otra clave, $\hat t = F_{k_2}(t)$. Detalle en [Clase 3 - Criptografia - MACs y modo autenticado > CBC-MAC](Clase%203%20-%20Criptografia%20-%20MACs%20y%20modo%20autenticado.md#CBC-MAC).

> [!warning] IV en CBC-MAC vs IV en CBC
> En CBC para **cifrar** el IV tiene que ser aleatorio. En CBC-MAC tiene que ser **fijo**: con un IV aleatorio que viaja con el tag, se cambia el primer bloque y el IV a la vez y el tag sigue verificando.

- **Hash**, tres niveles, del más fuerte al más débil: resistencia a **colisiones** ⇒ a **segundas preimágenes** ⇒ (en la práctica) a **preimágenes**. Costo genérico con salida de $\ell$ bits: preimagen $2^{\ell}$, colisión $2^{\ell/2}$ (cumpleaños). Por eso la práctica pide salidas de 160 bits o más ($2^{80}$ de trabajo para una colisión); hoy el piso razonable es 256. MD5 (128) y SHA-1 (160) tienen colisiones prácticas.
- **Merkle-Damgård**: $z_0$ fijo, $z_i = h(z_{i-1}\,\|\,x_i)$, y un último bloque con la longitud. Una colisión en $H$ implica una colisión en $h$. Por esta estructura, $H(k\,\|\,m)$ como MAC es vulnerable a **extensión de longitud** → por eso existe **HMAC**:
$$t = H\big((k\oplus opad)\,\|\,H((k\oplus ipad)\,\|\,m)\big), \qquad ipad = \texttt{0x36},\quad opad = \texttt{0x5C}$$

| Orden | Qué se manda | Veredicto |
|---|---|---|
| Encrypt-and-MAC | $Enc_{k_1}(m)$ y $Mac_{k_2}(m)$ | ❌ el tag puede filtrar información de $m$ |
| MAC-then-Encrypt | $Enc_{k_1}(m\,\|\,Mac_{k_2}(m))$ | ⚠️ puede ser seguro, requiere prueba (padding oracles) |
| **Encrypt-then-MAC** | $c = Enc_{k_1}(m)$ y $t = Mac_{k_2}(c)$ | ✅ CCA-secure si Enc es CPA, el MAC es seguro y **$k_1$, $k_2$ son independientes**. El receptor **verifica antes de descifrar** |

### MAC-then-Encrypt con hash: $c = E_{k_1}\big(m\,\|\,H(k_2\,\|\,m)\big)$, con $m$ de tamaño fijo

- **a) Receptor**: (1) $d = D_{k_1}(c)$; (2) partir $d = m\,\|\,t$ (se sabe dónde cortar porque $\lvert m\rvert$ es fijo); (3) calcular $t' = H(k_2\,\|\,m)$; (4) aceptar $m$ solo si $t' = t$, y si no, rechazar.
- **b) Integridad**: sin $k_2$ el atacante no puede calcular el tag de otro $m'$. Aunque $E$ sea maleable (flujo o CTR) y pueda cambiar bits de $m$ adentro de $c$, el tag cifrado tendría que pasar a $H(k_2\,\|\,m')$, que no conoce → la verificación falla salvo con probabilidad despreciable. La extensión de longitud tampoco aplica: $m$ es de tamaño fijo y el tag viaja cifrado. Lo criticable es el **orden**: es MAC-then-Encrypt ("puede ser seguro, requiere prueba"); lo recomendado es Encrypt-then-MAC, con HMAC en vez de $H(k\,\|\,m)$.
- **c) Autenticación**: sí, **simétrica**: solo quien tiene $k_1$ y $k_2$ pudo armar $c$. Pero no distingue **cuál** de los dos lo mandó, y **no hay frescura**: un $c$ viejo reenviado verifica (replay).
- **d) No repudio**: **no**, las claves son compartidas.

> [!warning] Sin $k_2$ no se arma un $c'$ válido
> Para armar $c' = (m'\,\|\,t')$ harían falta $k_1$ (para cifrar) y $k_2$ (para el tag). La integridad se sostiene gracias a $k_2$; lo mejorable es el orden (MtE → EtM).

## Preguntas de repaso

1. ¿Por qué el experimento MAC-forge exige $m \notin Q$?
2. ¿Por qué CBC-MAC básico falla con mensajes de distinta longitud? (Pista: con $t = Mac(m)$ de un bloque, $m \,\|\, (m \oplus t)$ tiene etiqueta $t$.)
3. ¿Cuántos cómputos cuesta encontrar una colisión en SHA-256?
4. ¿Cuál de las tres combinaciones usa TLS 1.2 con CBC, y qué ataque permitió?

### Verdadero o falso

| Afirmación o pregunta | Respuesta |
|---|---|
| MD5 es un criptosistema asimétrico que no hay que usar porque su clave es de 128 bits | **F**: es una **función de hash** (no tiene clave); 128 bits es el largo de la **salida**. No se usa porque tiene **colisiones** prácticas |
| Para privacidad e integridad: cifrar $m$ con $k_1$ y hacer a la vez el MAC de $m$ con $k_2$; se mandan $m$ y $t$, y $k_1$ y $k_2$ pueden ser iguales | **F**: **Encrypt-then-MAC**: $c = Enc_{k_1}(m)$, $t = Mac_{k_2}(c)$, se mandan $c$ y $t$, con claves **independientes** |
| La seguridad de un hash es la resistencia a preimágenes | **F**: incompleta. Son **preimagen, segunda preimagen y colisiones** (la más fuerte) |

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 3 - MACs y modo autenticado](Clase%203%20-%20Criptografia%20-%20MACs%20y%20modo%20autenticado.md) — teórica de estos temas, con el mismo error de ipad/opad marcado.
- [Práctica 3 - Seudoaleatoriedad, CPA y DES](Pr%C3%A1ctica%203%20-%20Criptograf%C3%ADa%20-%20Seudoaleatoriedad%2C%20CPA%20y%20DES.md) — práctica anterior (24/8); define la función seudoaleatoria $F_k$ y el experimento CPA que acá se extiende a CCA.
- [Práctica 5 - Clave pública, Diffie-Hellman y RSA](Pr%C3%A1ctica%205%20-%20Criptograf%C3%ADa%20-%20Clave%20p%C3%BAblica%2C%20Diffie-Hellman%20y%20RSA.md) — práctica siguiente (14/9); compara firma digital con MAC.

<!-- notas-relacionadas:fin -->
