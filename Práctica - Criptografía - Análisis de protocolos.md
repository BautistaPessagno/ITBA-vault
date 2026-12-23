---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Práctica
Created: 2026-12-23
temas:
  - análisis de protocolos
  - challenge-response
  - autenticación mutua
  - Needham-Schroeder
  - Denning-Sacco
  - Kerberos
  - Diffie-Hellman
  - handshake TLS
  - replay
  - reflexión
  - man in the middle
  - masquerading
  - misbinding
  - ataque de Lowe
  - key reuse
  - frescura
  - nonce
  - timestamp
  - forward secrecy
  - compromisos (commitments)
  - árbol de Merkle
  - SSO
  - k-anonymity
---
# Práctica - Análisis de protocolos

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Qué reúne
> Cómo analizar un protocolo criptográfico: leer la notación, reconocer a qué familia pertenece, probar los ataques y proponer el arreglo. Los casos resueltos son ejercicios de la Guía 4 y de evaluaciones de la materia. La teoría está en la [Clase 5 - Protocolos](Clase%205%20-%20Criptografía%20-%20Protocolos.md) y en la [Clase 4](Clase%204%20-%20Criptografía%20-%20Cifrado%20asimétrico%20y%20Firma%20digital.md); las verificaciones marcadas se hicieron simulando el protocolo en Python.

## Receta

> [!example] Receta
> 1. **Clasificar.** ¿Qué construye? → una clave de sesión, autenticación (¿de uno o mutua?), o un canal seguro (las dos cosas). ¿Con qué? → secreto precompartido, un tercero de confianza (KDC/T) o claves públicas con certificados.
> 2. **Mensaje por mensaje**, anotar *quién puede generarlo* (qué clave hace falta), *qué le prueba al receptor* y *qué lleva adentro*. Un mensaje tiene que estar **atado** a (a) quién lo manda, (b) a quién va, (c) a qué sesión pertenece y (d) cuándo se generó. Lo que falte es el ataque.
> 3. **Frescura**: ¿el receptor ve algo que generó **él** (su nonce) o un timestamp? Si no → **replay**.
> 4. **Probar los cuatro ataques** : *replay*, *key reuse*, *man in the middle*, *masquerading* (y reflexión, si el protocolo es simétrico y las dos partes hacen lo mismo).
> 5. **Propiedades**: confidencialidad, integridad, autenticación (¿de quién?), **no repudio (solo con firmas)**, *forward secrecy*.
> 6. **Arreglo**: agregar lo que faltaba — nonce propio, timestamp, identidades adentro de lo cifrado/MAC/firma, firmas sobre los valores de DH.

| Herramienta | Para qué sirve |
|---|---|
| Nonce propio que vuelve ($N$, $N-1$, $h_K(N,\dots)$) | frescura + prueba de que el otro tiene la clave (*challenge-response*) |
| Timestamp | frescura sin una ronda extra (requiere relojes sincronizados) |
| Identidades adentro de lo cifrado/firmado | que no se pueda redirigir ni reflejar el mensaje |
| Derivar la clave de sesión con nonces de las dos partes | clave nueva en cada sesión aunque el secreto de base se repita |
| Firmas / certificados | atar una clave pública a una identidad → frenan MITM |

**Quién ataca** también importa: pasivo (escucha), activo (modifica, reenvía, se hace pasar), físico (roba un lector o un concentrador) o interno (DBA, administrador de red, el propio servidor). El arreglo tiene que respetar la restricción del problema: "sin claves nuevas" → derivarlas con una KDF; "sin más ancho de banda" → estado implícito (época, contador que no viaja); "solo simétricas" → hash, MAC y PRNG.

## Leer la notación

| Se ve | Quién lo puede generar | Quién lo puede leer | Qué le prueba al receptor |
|---|---|---|---|
| $\{M\}_K$, $E_K(M)$ (simétrico) | quien tenga $K$ | quien tenga $K$ | que lo armó alguien con $K$, **si** el cifrado es autenticado (uno maleable como CTR u OFB no prueba nada) |
| $h_K(M)$, $Mac_K(M)$ | quien tenga $K$ | **todos** ($M$ va en claro) | integridad + que viene de alguien con $K$ (no de cuál de los dos) |
| $E_B(M)$ (pública de $B$) | **cualquiera** | solo $B$ | nada sobre el emisor: solo confidencialidad hacia $B$ |
| $S_A(M)$ (firma de $A$) | solo $A$ | **todos** | que lo firmó $A$; no a quién iba dirigido ni cuándo |
| $E_B(S_A(M))$ | solo $A$ | solo $B$ | confidencialidad + origen, **si** $M$ nombra a $B$ (ver ⑥) |
| $cert_X = S_{CA}(X, pk_X, \dots)$ | la CA | todos | que $pk_X$ es de $X$ |
| $N$, $r$, `rand` | quien lo genera | todos (suele ir en claro) | frescura, **solo para quien lo generó** |
| $T$, `time` | — | — | frescura si va **protegido** (cifrado, firmado o con MAC) y los relojes están sincronizados |

> [!warning] Tres confusiones frecuentes
> - **Firmar no es cifrar.** $S_A\{N_1, K_s\}$ lo abre cualquiera con $pk_A$ (Guía 4, ej 3).
> - **Un nonce solo le sirve a quien lo generó.** Si $B$ recibe un nonce que eligió $A$, a $B$ no le prueba frescura.
> - **Un MAC o una firma válidos no dicen que el mensaje sea nuevo.** Un replay pasa todas las verificaciones.

## Familias de protocolos

| Familia | Objetivo | Con qué | Señal en el enunciado |
|---|---|---|---|
| **Autenticación** (unilateral o mutua) | probar que del otro lado está quien dice | secreto compartido o firma | nonces que vuelven procesados; no aparece ninguna clave nueva |
| **Transporte de clave** | uno **elige** $K_s$ y se la **manda** al otro | cifrado simétrico o con la pública del otro | $K_s$ adentro de un cifrado |
| **Acuerdo de clave** | la clave **sale de los dos**, nadie la manda | Diffie-Hellman | $g^x$, $g^y$; $K = g^{xy}$ |
| **Distribución con tercero** | un servidor de confianza genera la clave o certifica las públicas | KDC simétrico ($K_{AT}$, $K_{BT}$) o servidor de claves públicas / CA | aparece $T$, Trent, KDC, CA |
| **Canal seguro** | autenticación + clave + protección de los datos | todo lo anterior junto | handshake y después "los datos van con $K$" (TLS) |

La pregunta *"¿qué tipo de protocolo es?"* se contesta con tres cosas: **qué construye** (autenticación de quién, clave de sesión o canal), **con qué** (secreto precompartido, tercero o PKI) y **contra qué atacante** (pasivo o activo).

## Fichas de los protocolos

Cada ficha: **mensajes → cómo reconocerlo → qué garantiza → dónde se rompe → arreglo.**

### ① Challenge-response unilateral

$$1.\ B\to A: N_B \qquad 2.\ A\to B: \{N_B\}_K \ \text{ o } \ h_K(N_B) \ \text{ o } \ S_A(N_B)$$

- **Reconocerlo**: dos mensajes; un número que va y vuelve transformado con una clave.
- **Garantiza**: $B$ autentica a $A$, con frescura porque $N_B$ lo eligió $B$. $A$ no sabe nada de $B$.
- **Se rompe si** la respuesta no nombra a nadie (reflexión, si $A$ también verifica con la misma clave) o si $A$ firma cualquier cosa que le manden (se vuelve un **oráculo de firma**).
- **Arreglo**: identidades adentro ($h_K(N_B, A)$) y, con firma, un nonce propio ($S_A(N_A, N_B, B)$).

### ② Autenticación mutua con nonces cruzados (Guía 4, ej 4)

$$1.\ A\to B: N_1 \qquad 2.\ B\to A: N_2 \qquad 3.\ A\to B: \{N_2\}_{K_s} \qquad 4.\ B\to A: \{N_1\}_{K_s}$$

- **Reconocerlo**: protocolo **simétrico**: los dos hacen la misma operación con la misma clave y nada dice quién responde.
- **Se rompe — reflexión**: Mallory hace de $B$ frente a $A$ y le devuelve **su propio nonce**, $N_2 := N_1$. $A$ contesta $\{N_1\}_{K_s}$ en el paso 3 y Mallory se lo devuelve como paso 4. $A$ "autentica a $B$" sin que $B$ haya participado. La variante con **sesiones paralelas** abre otra sesión con $A$ para que ella misma calcule la respuesta que hace falta en la primera.
- **Lo que contesta la solución de la guía**: *"$A$ no debe permitir que le devuelvan el mismo nonce"*.
- **Arreglo de fondo**: la identidad del que responde adentro, $\{N_2, A\}_{K_s}$ y $\{N_1, B\}_{K_s}$, o claves distintas por dirección.

> [!success] Verificado — con $N_2 = N_1$, $A$ acepta a un "$B$" que nunca participó.

### ③ Autenticación mutua con MACs y clave derivada

Es ② bien hecho: identidades adentro del MAC, cada uno responde al nonce del otro y $W = h'_{K'}(r_B)$ deriva la clave.

$A$ y $B$ comparten $K$ y $K'$; $h'_{K'}$ es un MAC distinto de $h_K$.

$$\begin{aligned}
&(1.1)\; A\to B: && r_A\\
&(1.2)\; A\leftarrow B: && (B,A,r_A,r_B),\; h_K(B,A,r_A,r_B,K')\\
&(1.3)\; A\to B: && (A,r_B),\; h_K(A,r_B,K')\\
&(1.4)\text{–}(1.5)\; A, B: && W = h'_{K'}(r_B)
\end{aligned}$$

- **Qué construye**: Autenticación **mutua** + establecimiento de una clave de sesión $W$, con claves simétricas precompartidas (sin tercero).
- **Para qué sirve cada mensaje**: Son *challenge-response* cruzados. En 1.2, $B$ responde al desafío $r_A$: $A$ recalcula el MAC con $K$ y sabe que es $B$ y que el mensaje es fresco. En 1.3, $A$ responde a $r_B$ y $B$ hace lo mismo. Las identidades adentro del MAC evitan la reflexión.
- **MITM**: No es vulnerable a MITM mientras $K$ y $K'$ sean secretas: sin $K$ no se fabrica un MAC válido sobre nonces nuevos, y reenviar los mensajes sin tocarlos no da $W$ (hace falta $K'$).
- **Punto débil**: **no hay forward secrecy**. Si mañana se filtra $K'$, todas las $W$ pasadas se recalculan con los $r_B$ que viajaron en claro.

### ④ Intercambio de claves públicas sin certificados (Guía 4, ej 2)

$$1.\ A\to B: pk_A \qquad 2.\ B\to A: pk_B \qquad 3.\ A\to B: E_B(M) \qquad 4.\ B\to A: E_A(M)$$

- **Reconocerlo**: las claves públicas viajan **sueltas**, sin firma de nadie.
- **Se rompe — MITM de manual**: Mallory cambia $pk_A$ y $pk_B$ por $pk_M$ en tránsito. Los dos cifran para Mallory, que descifra, lee, modifica y recifra con la clave legítima.
- **Arreglo**: certificados, que atan la clave a la identidad.

### ⑤ Transporte de clave firmado (Guía 4, ej 3)

$$1.\ A\to B: S_A\{N_1, K_s\} \qquad 2.\ B\to A: \{N_1+1\}_{K_s}$$

- **Reconocerlo**: una clave de sesión adentro de algo **firmado** pero no cifrado.
- **Se rompe**: la firma es **pública**, así que cualquiera con $pk_A$ lee $K_s$ y toda la comunicación posterior.
- **Arreglo de la guía**: firmar y cifrar, $E_B(S_A\{N_1, K_s\})$.
- Aun así la firma no dice **para quién** es $K_s$: $B$ podría reenviar $E_C(S_A\{N_1, K_s\})$ y hacerse pasar por $A$ frente a Carol (el problema de ⑥). Lo completo es $E_B(S_A\{B, N_1, K_s\})$. Y $N_1$ lo eligió $A$: a $B$ no le da frescura, falta un timestamp o un nonce de $B$.

### ⑥ Distribución con servidor de claves públicas (Guía 4, ej 9)

$$1.\ A\to T: A, B \qquad 2.\ T\to A: S_T(B, pk_B),\ S_T(A, pk_A) \qquad 3.\ A\to B: E_B(S_A(K_s, T_A)),\ S_T(B,pk_B),\ S_T(A,pk_A)$$

- **Reconocerlo**: un tercero que **firma** pares (identidad, clave pública), o sea certificados caseros. Es el protocolo de clave pública de Denning-Sacco.
- **Qué hace $B$ (a)**: descifra con su privada y obtiene $S_A(K_s, T_A)$; saca $pk_A$ del certificado, verificado con $pk_T$; verifica la firma de $A$; chequea que $T_A$ sea reciente; usa $K_s$.
- **Se rompe (b) — masquerading**: lo que firmó $A$ no nombra al destinatario. $B$ se queda con $S_A(K_s, T_A)$, lo recifra para Carol y le manda $E_C(S_A(K_s, T_A))$ con los certificados. Carol cree que habla con $A$ (dentro de la ventana de $T_A$).
- **Arreglo**: $S_A(B, K_s, T_A)$, con el **destinatario adentro de la firma**.

### ⑦ Diffie-Hellman anónimo

- **Reconocerlo**: $g^x$, $g^y$ y nada firmado.
- **Garantiza**: secreto frente a un atacante **pasivo** (DDH).
- **Se rompe**: MITM (Mallory hace un DH con cada uno), parámetros sin autenticar, ninguna identidad. Desarrollo y ejemplo numérico en [Práctica 5](Práctica%205%20-%20Criptografía%20-%20Clave%20pública,%20Diffie-Hellman%20y%20RSA.md#Diffie-Hellman%20a%20mano).

### ⑧ Diffie-Hellman autenticado con firmas (Guía 4, ej 7)

$$1.\ A\to B: g^x \qquad 2.\ B\to A: B,\ cert_B,\ S_B(g^x, g^y),\ g^y \qquad 3.\ A\to B: A,\ cert_A,\ S_A(g^x, g^y)$$

- **Reconocerlo**: DH + firmas sobre los valores públicos + certificados. Es la base de TLS con (EC)DHE y de SSH.
- **Para qué las firmas (a)**: atan $g^y$ a $B$ y $g^x$ a $A$, así que el MITM de ⑦ deja de funcionar (Mallory no puede firmar un $g^m$ como $B$). Firmar **los dos** valores ata la firma a **esta** sesión, y una firma vieja no sirve.
- **Se rompe (b) — misbinding de identidad**: las firmas no nombran al **otro**. Mallory deja pasar 1 y 2 sin tocar y en el 3 cambia el mensaje de $A$ por $M,\ cert_M,\ S_M(g^x, g^y)$, que puede firmar porque vio $g^x$ y $g^y$ en claro. Al final $A$ cree que habla con $B$ y $B$ cree que habla con **Mallory**. Mallory no conoce $g^{xy}$, pero $B$ le atribuye a Mallory todo lo que mande $A$.
- **Arreglo**: firmar también la identidad del otro, $S_B(g^x, g^y, A)$ y $S_A(g^x, g^y, B)$, o probar que se tiene la clave (un MAC con $K$ sobre la identidad propia, como hace TLS 1.3, o cifrar las firmas con $K$, como STS).

### ⑨ Diffie-Hellman a tres (Guía 4, ej 6)

$g^x \to g^{xy} \to g^{xyz}$: cada uno eleva lo que recibe y lo pasa, dos rondas. Sin autenticación, el mismo MITM.

### ⑩ Needham-Schroeder simétrico, Denning-Sacco y Kerberos

- **Reconocerlo**: un **KDC** (Trent) que comparte una clave larga con cada uno ($K_{AT}$, $K_{BT}$), genera $k_s$ y devuelve un **token** $\{A, k_s\}_{K_{BT}}$ que $A$ reenvía sin poder leer.
- **Qué hace cada pieza**:

| Pieza | Para qué |
|---|---|
| $r_1$ en 1 y adentro de 2 | $A$ sabe que 2 responde a **su** pedido (sin replay ni key reuse) |
| $B$ adentro de 2, cifrado | $A$ detecta si cambiaron $B$ por $E$ en el mensaje 1, que va en claro |
| $A$ adentro del token | $B$ sabe con quién comparte $k_s$ |
| $\{r_2\}_{k_s}$ y $\{r_2-1\}_{k_s}$ | challenge-response: $B$ comprueba que el otro tiene $k_s$; el $-1$ evita que le reflejen su propio mensaje 4 |
| $T$ en el token (Denning-Sacco) | $B$ rechaza tokens viejos: $\lvert Clock - T\rvert < \Delta t_1 + \Delta t_2$ |
| nonce de Bob que viaja al KDC (Guía 4, ej 5) | lo mismo sin relojes: el token trae un nonce que $B$ generó **antes** |

- **Se rompe (el original)**: $B$ entra recién en el paso 3 y **no puede saber si el token es fresco**. Con una $k_s$ vieja comprometida, Mallory reinyecta el token, contesta el desafío y se hace pasar por $A$.
- Resuelto en [Needham-Schroeder con timestamps](#Needham-Schroeder); detalle en [Protocolos > Intercambio Simetrico](Clase%205%20-%20Criptograf%C3%ADa%20-%20Protocolos.md#Intercambio%20Simetrico).

### ⑪ Needham-Schroeder de clave pública — *extra, no está en las slides*

Es el ejemplo clásico de "falta la identidad adentro":

$$1.\ A\to B: E_B(N_A, A) \qquad 2.\ B\to A: E_A(N_A, N_B) \qquad 3.\ A\to B: E_B(N_B)$$

- **Se rompe (Lowe, 1995)**: $A$ abre una sesión legítima con Mallory. Mallory reenvía $E_B(N_A, A)$ a $B$; la respuesta de $B$, $E_A(N_A, N_B)$, se la pasa a $A$ como si fuera suya; $A$ la descifra y le devuelve $E_M(N_B)$. Mallory aprende $N_B$ y completa con $B$, que cree que habla con $A$.
- **Arreglo**: $E_A(N_A, N_B, B)$. $A$ esperaba "$M$", ve "$B$" y aborta.

> [!success] Verificado — en la simulación $B$ termina convencido de hablar con $A$ y Mallory conoce $N_B$.

### ⑫ Handshake TLS

- **Reconocerlo**: nonces de los dos lados ($N_C$, $N_S$) + certificado del servidor + un secreto que el cliente manda cifrado con la pública del servidor ($E_{pk_S}(K_0)$, el *pre-master*) o un DH firmado + una clave derivada $K = H(K_0, N_C, N_S)$ + mensajes finales con MAC de todo lo anterior (*Finished*).
- **Qué hace cada pieza**: nonces → clave nueva aunque se repita $K_0$; certificado → autentica al servidor (frena el MITM); derivación → frescura y claves separadas por uso; Finished → confirmación de clave y detectar si alguien tocó el handshake (por ejemplo, bajar la cipher suite).
- **Forward secrecy**: con transporte RSA **no** (si se filtra $sk_S$, se descifran todos los $K_0$ grabados); con DH efímero sí.
- Está resuelto abajo, en [el handshake tipo TLS](#Un%20handshake%20tipo%20TLS).

## Señales: qué protocolo es

| Si ves… | Probablemente es… | Primera sospecha |
|---|---|---|
| $g^x$, $g^y$ sin firmas | DH anónimo (⑦) | MITM |
| $g^x$, $g^y$ firmados | DH autenticado (⑧) | ¿las firmas nombran al otro? → misbinding |
| KDC o $T$ con $K_{AT}$, $K_{BT}$; un bloque que $A$ no puede abrir | Needham-Schroeder / Kerberos (⑩) | ¿el token le da frescura a $B$? |
| $S_T(X, pk_X)$ | certificados caseros (⑥) | ¿lo que firmó $A$ nombra al destinatario? |
| claves públicas que viajan sueltas | intercambio sin certificados (④) | MITM |
| $S_A(\dots K_s \dots)$ sin cifrar | transporte firmado (⑤) | la clave queda pública |
| solo nonces y $\{N\}_K$ o $h_K(N)$ entre dos | challenge-response (①②③) | ¿es simétrico? → reflexión; ¿hay identidades adentro? |
| $E_B(N_A, A)$ y $E_A(N_A, N_B)$ | NS de clave pública (⑪) | Lowe |
| nonces de los dos + certificado + $E_{pk_S}(K_0)$ + MAC final | handshake TLS (⑫) | para qué cada pieza; forward secrecy |
| $T$ o `time` adentro de lo cifrado o firmado | Denning-Sacco / Kerberos | relojes sincronizados; ventana de replay |

## Ataques: señal, guion y arreglo

**Cómo escribir un ataque**: numerar las sesiones y escribir $M(A)$ para "Mallory haciéndose pasar por $A$", por ejemplo `1.1 A → M(B): N1` y `2.1 M(B) → A: N1`. Cerrar con **qué cree cada uno** al final y **qué propiedad se violó**.

| Ataque | Señal en el protocolo | Guion típico | Arreglo |
|---|---|---|---|
| **Replay** | el receptor no ve nada generado por él ni un timestamp protegido | reenviar un mensaje válido grabado (el cheque firmado que se cobra cien veces) | nonce propio, timestamp, número de secuencia |
| **Reflexión / sesiones paralelas** | protocolo simétrico: los dos hacen la misma cuenta con la misma clave, sin identidades | devolverle a $A$ su propio desafío, o abrir otra sesión para que $A$ calcule la respuesta | identidades en la respuesta, claves por dirección, rechazar el nonce propio |
| **Key reuse** | la respuesta del servidor no está atada al pedido | reinyectar un mensaje 2 viejo para forzar una $k_s$ vieja | nonce en el pedido que vuelve adentro de la respuesta |
| **MITM** | claves públicas o $g^x$ sin autenticar | Mallory sustituye la clave de cada lado y queda de relevo | certificados, firmas sobre los valores públicos, secreto precompartido |
| **Masquerading / misbinding** | lo firmado o cifrado no nombra al **destinatario** o al **otro** | reenviar lo que firmó $A$ a un tercero (⑥), cambiar la identidad en el último mensaje (⑧) | la identidad del otro **adentro** de la firma, el MAC o el cifrado |
| **Oráculo** | una parte transforma con su clave cualquier cosa que le manden | usar a la víctima para que firme o cifre lo que el atacante necesita | un nonce propio en lo que se firma; separar roles |
| **Clave vieja comprometida** | tokens sin fecha o sin forward secrecy | con una $k_s$ o una $sk$ filtrada, reusar tokens o descifrar tráfico grabado | timestamps; DH efímero |

> [!tip] La pregunta que resuelve la mayoría de los casos
> Por cada mensaje: **¿está atado a (a) quién lo manda, (b) a quién va, (c) a qué sesión y (d) a cuándo?** Si falta (a) → masquerading. Si falta (b) → reenvío a un tercero, Lowe, misbinding. Si falta (c) → replay entre sesiones, reflexión. Si falta (d) → replay a largo plazo.

## Qué falta y cómo se arregla

| Situación | Falta | Arreglo |
| --- | --- | --- |
| Un mensaje válido que se puede volver a mandar (tickets, tokens, pulseras, sensores) | Frescura (**replay**) | Nonce del verificador, contador que el receptor recuerda (rechaza ≤) o timestamp con ventana, **siempre dentro de lo autenticado** |
| MAC o firma sobre algunos campos | Integridad de los otros | Cubrir todos los campos con semántica, con largo fijo o separadores |
| CTR, CBC, ECB o ChaCha20 sin MAC | Integridad (bit-flipping) | AEAD (AES-GCM, ChaCha20-Poly1305) o Encrypt-then-MAC con claves derivadas |
| Lectores o dispositivos que verifican y pueden ser robados | Autenticidad frente a verificadores no confiables | Firma: el verificador solo guarda pk |
| Token sin destinatario | Audiencia | Incluir servicio, nonce y expiración en lo firmado |
| H(x) con x de pocos valores (cartones, PIN, email) | Hiding | Salt o nonce de 128 bits: H(x ‖ salt ‖ id) |
| "Publicar antes, revelar después" (bingo, licitación, elección) | Compromiso | Commitment H(x ‖ salt ‖ id): hiding por preimagen, binding por colisiones |
| DH o entrega de claves sin autenticar | Autenticación del canal | DH autenticado con firmas o certificados; DH solo frena al pasivo |
| "No lo recibí" / "no lo mandé" | No repudio | Firma del emisor, recibo firmado con timestamp |
| Challenge-response con contador predecible | Impredecibilidad | Nonce aleatorio de 128 bits (con contador hay pre-play) |
| Autenticación mutua con una sola clave | Reflexión | Etiquetas de rol ("C", "S") y los dos nonces dentro del hash o MAC |

## Primitivas: qué da cada una y su trampa

| Primitiva | Da | No da / trampa |
| --- | --- | --- |
| ECB | Nada útil | Mismo bloque, mismo cifrado: filtra patrones, no es CPA-seguro |
| CBC | Confidencialidad CPA con IV aleatorio e impredecible | Maleable; IV predecible (hora del día) rompe CPA; descifrado paralelo y acceso aleatorio para leer |
| CTR / OFB / flujo (ChaCha20) | Confidencialidad; CTR permite acceso aleatorio | Reusar nonce = two-time pad (C ⊕ C' = P ⊕ P'); XOR maleable |
| GCM (AEAD) | Confidencialidad + integridad + datos asociados | Nonce único obligatorio; no compromete la clave |
| Hash | Preimagen, segunda preimagen, colisiones | Con pocos valores posibles se invierte por fuerza bruta; H(k ‖ m) con SHA-2 sufre length extension: usar HMAC |
| MAC / HMAC | Integridad y autenticidad entre quienes comparten k | Quien verifica también puede generar; sin no repudio; sin frescura |
| Firma digital | Autenticidad verificable con pk y no repudio | Verificar la cadena de certificados; sin frescura |
| Diffie-Hellman | Clave compartida frente a un atacante pasivo; efímero da forward secrecy | MitM activo si no se autentica |
| Compromiso H(x ‖ salt ‖ id) | Hiding (preimagen) y binding (colisiones) | Sin salt e id: fuerza bruta y copia del compromiso ajeno |
| Contraseñas | Salt + hash lento (bcrypt, scrypt, Argon2) | Un PIN de 8 dígitos son 10^8 valores: hace falta pepper o un HSM |

## Protocolos resueltos

### Needham-Schroeder

$$\begin{aligned}
&(1.1)\ A \rightarrow T: && A, B, N_A\\
&(1.2)\ A \leftarrow T: && E_{K_{AT}}\big(N_A, B, k, E_{K_{BT}}(k, A)\big)\\
&(1.3)\ A \rightarrow B: && E_{K_{BT}}(k, A)\\
&(1.4)\ A \leftarrow B: && E_k(N_B)\\
&(1.5)\ A \rightarrow B: && E_k(N_B - 1)
\end{aligned}$$

- *¿Para qué está el nombre del destinatario en 1.1 y 1.2?* En 1.1, para que el KDC sepa **con quién** armar la clave (y con qué $K_{BT}$ cifrar el token). En 1.2, porque 1.1 viaja **en claro**: un atacante podría cambiar $B$ por $E$, y el KDC le armaría a $A$ un token **para $E$**. Si 1.2 no repitiera $B$ adentro del cifrado, $A$ creería hablar con $B$ y le estaría entregando la clave a $E$. Repetirlo cifrado con $K_{AT}$ le permite a $A$ **detectar** el cambio.
- *¿Qué problema tiene el protocolo?* **Denning-Sacco**: $B$ no tiene cómo saber si el token de 1.3 es fresco. Con una $k$ vieja, un atacante reinyecta 1.3 y contesta el desafío.
- *Denning-Sacco agrega timestamps a 1.2 y 1.3: ¿con qué objetivo?* Que $B$ pueda verificar **cuándo** se generó el token y rechazar uno viejo: $\lvert \text{Clock} - T \rvert < \Delta t_1 + \Delta t_2$.

### Un handshake tipo TLS

$E$ es cifrado simétrico y $\text{Sgn}$, firma digital.

| | Mensaje | Del lado del receptor |
|---|---|---|
| 1.1 | $C \rightarrow S$: $C, C\#, N_C$ | |
| 1.2 | $C \leftarrow S$: $S, S\#, N_S, \text{Cert}(S, \text{Sgn}_{kS}(S))$ | verificar el certificado |
| 1.3 | $C \rightarrow S$: $E_{K_0}(kS), N$ | $k_1 = H(K_0, N_C, N_S)$ |
| 1.4 | $C \rightarrow S$: $E_{K_{cs}}(\text{finished}, \text{MAC}_{k_1}(\text{timestamp}))$ | $K_{cs} = H(N, k_1)$ |
| 1.5 | $C \leftarrow S$: $E_{K_{cs}}(\text{finished}, \text{MAC}_{k_1}(\text{timestamp}))$ | |
| 1.6 y 1.7 | $E_{K_{cs}}(\text{data})$ en los dos sentidos | |

- *¿Qué tipo de protocolo es?* Un intercambio de claves **autenticado** (el servidor, con certificado) para construir un **canal seguro**: la misma estructura que el handshake de TLS.
- *¿Para qué sirven 1.4 y 1.5?* Son los **Finished**: cada lado prueba que derivó **la misma** $K_{cs}$ y que conoce $k_1$ antes de mandar datos (confirmación de clave), y el timestamp los hace frescos.
- *¿Por qué se deriva $K_{cs}$ y no se usa $K_0$?* Es la pregunta pre-master → master: $K_{cs}$ depende de los nonces **de las dos partes** ($N_C$ y $N_S$) y de $N$, así que cada sesión tiene una clave **fresca** aunque $K_0$ se repita. Si un atacante repite el 1.3 de una sesión vieja, el servidor genera otro $N_S$ y la clave derivada es otra: no sirve ni para replay ni para *key reuse*. Y $K_0$ queda como secreto "largo", que solo se usa para derivar.

> [!warning] $K_0$ no es una clave pública
> Si $K_0$ fuera pública, como $N_C$, $N_S$ y $N$ viajan en claro, **cualquiera** podría calcular $K_{cs}$ y el protocolo no protegería nada. $K_0$ es el secreto que elige el cliente (el pre-master). El enunciado escribe $E_{K_0}(kS)$, muy probablemente con los subíndices invertidos: $K_0$ cifrado con la clave $kS$ del servidor que vino en el certificado.

### Una salida firmada: qué aporta y cómo se verifica

**Si la salida no va firmada**, nadie puede comprobar **quién** generó la salida ni que **no se modificó** en el camino. Un atacante activo (MITM) la reemplaza por la suya:
- En DH: E intercepta $g^x$ y $g^y$, le manda $g^e$ a cada uno y queda con una clave con A y otra con B. Lee y modifica todo.
- Se pierden **integridad** y **autenticación de origen**; y sin firma tampoco hay **no repudio** (un MAC no lo da: los dos conocen la clave).

**Si va firmada, se verifica** en este orden:
1. **Conseguir la clave pública del firmante** desde su **certificado** (no de un mensaje sin autenticar, si no el MITM manda la suya).
2. **Validar el certificado** (todo offline): firma de la CA subiendo la **cadena** hasta una raíz confiable, **vigencia**, **identidad** (SAN = con quién creo hablar), **uso** de la clave (firma digital), **revocación** (CRL / OCSP stapling), algoritmos aceptables.
3. **Verificar la firma**: calcular $H(m)$ del mensaje recibido y comprobar con la pública que $\text{Ver}_{pk}(H(m), \sigma)$ da válida (en RSA: $\sigma^e \bmod n = H(m)$ con *padding*).
4. **Chequear qué cubre la firma**: tiene que incluir los **nonces o el timestamp** de esta sesión (si no, **replay** de una salida vieja firmada) y **las identidades** (si no, **misbinding**: firmar $g^x, g^y$ sin nombrar al otro). Arreglo típico: $S_B(g^x, g^y, A)$.
5. Si algo falla: abortar (no "seguir con advertencia").

### Tickets con QR y lectores offline

QR = (event\_id, tipo, #ticket, mac) con mac = MAC\_k(event\_id ‖ #ticket); lectores offline.

- a) El MAC no cubre tipo\_de\_entrada. Con una entrada de campo se edita el QR a "vip" y el MAC sigue válido. Arreglo: mac = MAC\_k(event\_id ‖ tipo ‖ #ticket), con campos de largo fijo para que la concatenación no sea ambigua.
- b) Reemplazar el MAC por una firma: el servidor firma con sk y los lectores solo guardan pk. Robar un lector da pk, que no sirve para firmar. Costo: el QR crece (una firma ECDSA P-256 son 64 bytes).
- c) Con el arreglo de a), cada puerta solo acepta su tipo. Una misma entrada solo sirve en su puerta, y ahí la memoria local del lector ya rechaza el segundo uso. Además: sincronizar los 4 lectores entre sí cuando haya conexión local y avisar al servidor al reconectar.

### SSO con proveedor de identidad (IdP)

T = (id\_usuario, servicio), S = Sign\_sk(H(T)).

- a) El servicio delega la autenticación: verifica S con pk y sabe que el IdP autenticó al usuario. La contraseña solo la ve el IdP, así que un servicio comprometido no filtra contraseñas y hay un único lugar que endurecer (2FA, rate limiting).
- b) T no tiene frescura: un par (T, S) robado sirve para siempre. Agregar a T un nonce generado por el servicio para esa sesión del navegador (parámetro state) y una expiración corta. El servicio acepta T una sola vez y solo si el nonce es el que emitió.
- c) Sin "servicio", un token emitido para w vale en w'. Ataque: el atacante controla una aplicación interna débil w (o tiene XSS o acceso a sus logs). Un usuario se loguea en w, w recibe (T, S) y el atacante lo presenta en w'. TLS no ayuda porque el token llega legítimamente a w. Los tokens en la URL además quedan en logs, historial y Referer.

### Pulseras BLE con contador y AES-CTR

Aire: (ID, ctr, C) con C = AES-CTR\_K(wearing ‖ ctr).

- a) Viaje imposible: si la misma pulsera abre dos puertas en un intervalo menor al tiempo mínimo de traslado, alerta. Horario: comparar con el horario de cada empleado y con su historial; considerar si ya entró antes (horas extra).
- b) Tres ataques. Replay: el servidor solo compara el ctr de adentro con el de afuera y nunca exige que crezca, así que un (ID, ctr, C) grabado abre la puerta cuando sea. Maleabilidad: CTR es XOR, invertir el primer bit de C invierte wearing (una pulsera dejada en un cajón pasa a "puesta"). Reuso de keystream: si el contador interno de CTR arranca siempre igual, como ctr viaja en claro y wearing casi siempre es 1, el atacante obtiene el keystream = C ⊕ (1 ‖ ctr) y fabrica C' para cualquier ctr' mayor. Arreglo: AES-GCM con nonce único (ctr) e ID como dato asociado, y el servidor guarda el último ctr por ID y rechaza los ≤.
- c) En modo degradado el controlador no conoce K, así que no puede verificar C. Mejora sin dispositivos ni enlaces nuevos: mientras hay red, el servidor (que conoce K y sabe que ctr sube cada 2 s) precalcula los próximos (ctr, C) esperados de cada ID autorizado y se los manda al controlador por el canal seguro existente. En modo degradado el controlador solo acepta mensajes que estén en esa tabla, cada uno una vez, y loguea todo para el servidor.

### Challenge-response con un hash

- a) H(Kc) solo es un valor fijo: quien lo captura lo reenvía para siempre (funciona como contraseña). Con r aleatorio de 128 bits cada respuesta sirve una sola vez.
- b) Sí, es menos segura: el ctr es predecible. Un atacante que se hace pasar por S le manda al cliente valores futuros (ctr + 1000) y junta las respuestas, que después presenta al servidor real (pre-play). Además, si el servidor se reinicia y el ctr vuelve a 0, las respuestas viejas valen otra vez.
- c) Mutua sin claves nuevas: 1) C→S: id, rc. 2) S→C: rs, H(Kc ‖ "S" ‖ rc ‖ rs). 3) C→S: H(Kc ‖ "C" ‖ rs ‖ rc). Cada uno verifica con el nonce que eligió. Las etiquetas "S" y "C" evitan reflejar una respuesta como la otra.

### Bingo virtual con compromisos (commitments)

- a) El servidor elige una semilla s de 128 bits y publica c = H(s) antes de empezar. Los números salen de un PRNG criptográfico con semilla s (por ejemplo AES-CTR con clave s y Fisher-Yates sobre 1..90). Al final revela s; cada app verifica H(s) = c y reproduce la secuencia.
- b) Cada app publica h = H(cartón ‖ salt) con salt aleatorio de 128 bits, y al cantar bingo revela cartón y salt. Sin salt el servidor prueba los C(90,15) = 4,58 × 10^16 ≈ 2^55,3 cartones y descubre cada cartón (verificado en Python).
- c) El servidor reenvía a todos los compromisos de todos antes de sacar el primer número. Ante un bingo reenvía cartón y salt del ganador; cada app recalcula el hash, lo compara con el compromiso que recibió al inicio y chequea los 15 números contra la secuencia de s.

### Robo de cables: firmas con ancho de banda fijo

- a) Para cada dispositivo x, en orden sobre el cable: extraer los 320 bits σ\_x de su frecuencia y verificar Vrfy(pk\_x, serie\_x, σ\_x). Todos válidos: todo ok. Falta o falla solo x: problema con x. Faltan x y todos los anteriores: corte cerca de x. (320 bits es el tamaño de una firma DSA/ECDSA con parámetros de 160 bits: r y s de 160 cada uno.)
- b) El colector calcula MAC\_k(serie\_x) y compara. Desventaja: la clave es una sola y los dispositivos están en la calle; extraerla de uno permite fabricar las etiquetas de todos. Tampoco resuelve el replay.
- c) La firma es siempre la misma, así que un aparato que la grabó la repite. Como el ancho de banda está fijo en 320 bits, no se puede agregar un campo: se firma serie ‖ época, con época = piso(t / Δ) implícita (no viaja). El colector verifica con su época actual (± 1).

### Prefijos de SHA-256 y k-anonymity

- a) No mejora: la amenaza es el dueño del servicio, y el salt solo frena tablas precalculadas sobre una base robada. Un salt global público no cambia nada; uno por registro rompe el mecanismo, porque el cliente ya no puede calcular el hash ni el prefijo.
- b) El servidor solo ve x bits, compatibles con al menos k emails de su base y con muchos más de afuera. Devuelve la misma lista exista o no el email, y la comparación es local, así que tampoco sabe si hubo éxito.
- c) Hace falta que cada balde de prefijo tenga al menos 256 hashes, no solo el promedio. Con N = 2^30 emails, x = 22 da promedio 256 y casi la mitad de los baldes queda por debajo; con x = 21 (promedio 512) la probabilidad de un balde con menos de 256 es del orden de 10^-36 (Poisson, calculado en Python). Criterio: x ≈ log2(N) − 9 y recalcularlo si la base cambia.

### Oleoducto: ChaCha20 + HMAC con concentradores

- a) La central busca la clave privada del concentrador, recalcula HMAC-SHA3 sobre msg1|…|msgn y compara. Después descifra cada msg con la clave del sensor y compara con lo que reportó el otro concentrador del mismo segmento.
- b) Solo, no sin ser detectado. Puede fabricar el HMAC (tiene su clave) y adulterar lecturas: reenviar cifrados viejos "normales" o invertir bits, porque ChaCha20 es maleable. Pero cada tramo lo reportan los dos concentradores de sus extremos y la central ve la diferencia.
- c) Sí: con los dos concentradores de los extremos del mismo tramo de 10 km, ambos repiten lecturas viejas y nada discrepa. Arreglo: contador o tiempo dentro del texto del sensor y AEAD por sensor (ChaCha20-Poly1305).

### Dispositivos de agua: clave por HTTP y datos en AES-ECB

- a) No. HTTPS protege la entrega de la clave y autentica al servidor, pero la central sigue sin autenticar al dispositivo (cualquiera anuncia un ID y recibe una clave) y los datos siguen en ECB, que filtra patrones y no da integridad.
- b) Diffie-Hellman, pero autenticado (firma con una clave instalada de fábrica o certificado), porque DH solo es vulnerable a MitM activo.
- c) AEAD (AES-GCM) con nonce único y un contador dentro de lo autenticado contra replay.

### Sombras por dos canales

**Esquema:** p1 = x1 ⊕ m ⊕ x2 y p2 = x2 ⊕ x1, cada una por un canal, junto con el hash de la otra. Notar que p1 ⊕ p2 = m.

- a) p1 solo es m con un one-time pad (x1 ⊕ x2), así que no dice nada; H(p2) no revela p2 si p2 tiene entropía suficiente.
- b) Si se cambia p1 en el canal 1, no coincide con H(p1) que viaja por el canal 2, y lo mismo al revés.
- c) Con los dos canales el atacante lee m y recalcula los hashes. Solo queda integridad con una clave compartida: canal 1 = p1 ‖ MAC\_k(p2), canal 2 = p2 ‖ MAC\_k(p1).

### Sensores con Diffie-Hellman y AES-CBC

1. CBC es maleable: invertir un bit de C\_(i−1) invierte el mismo bit de P\_i (y arruina P\_(i−1)). Arreglo sin claves nuevas: AES-GCM con k, o Encrypt-then-MAC con k1 = KDF(k, "enc") y k2 = KDF(k, "mac").
2. Replay: contador o timestamp dentro de lo cifrado y autenticado, y el maestro guarda el último por sensor.

### MAC sobre bloques y árbol de Merkle

1. MAC'\_i = m\_(i−1) ‖ MAC(m\_i): m\_(i−1) va en claro sin autenticar, así que cada bloque queda autenticado por separado. Se pueden truncar, reordenar o mezclar bloques de otros mensajes: no hay integridad del mensaje.
2. T = MAC(MAC(m\_0) ‖ … ‖ MAC(m\_n)) sí da integridad. Para no reenviar todo, se mandan también las etiquetas por bloque: el receptor encuentra el bloque malo, pide solo ese y rehace T.
3. Merkle: hojas = H(bloque), nodos = H(hijos) y un MAC sobre la raíz. Integridad sí. Si falla un bloque se reenvía ese bloque y su camino de autenticación (log2 n hashes hermanos).

### Licitación con AES-GCM

- a) El cifrado ya está entregado antes del cierre y el tag de GCM falla si se cambia el cifrado. Matiz: GCM no compromete la clave, y un oferente podría armar un cifrado que descifre válido con dos claves distintas y elegir cuál revelar (ataque "invisible salamanders"). Arreglo: publicar también H(clave) al entregar.
- b) Recibos firmados con timestamp por el sistema cuando el oferente entrega la clave (no repudio), o publicar las claves en un tablón público al recibirlas.
- c) Cada oferente firma el documento con la clave privada asociada a su CUIT (certificado) y se verifica la firma al descifrar.

### Sorteo con compromisos H(r)

- a) Sin el compromiso, el último en publicar elige su r para fijar rx y gana siempre.
- b) Si el nodo 2 copia H(r1) y después publica r1, se cancelan: rx = r3. El nodo 2 no aporta azar y, si se pone de acuerdo con el 3, controlan el resultado. Arreglo: comprometer H(r\_i ‖ id\_i). Además r de 64 bits es poco para un compromiso; mejor 128.
- c) Desempate sin otra ronda: entre los empatados, gana el de menor H(rx ‖ id).

### Casos cortos

| Caso | Respuesta |
|---|---|
| Cadena de hashes $h^{4096}$ (Lamport): por qué no se puede impersonar | Ver h^n(x) y necesitar h^(n−1)(x) es invertir el hash: resistencia a preimagen |
| ¿Se puede extender la cadena? | Sí: en una autenticación se manda el ancla nueva a' junto con H(h^(i−2)(x) ‖ a'); en la siguiente se revela h^(i−2)(x) y el servidor valida a' |
| DH frente a un atacante pasivo | Da confidencialidad (problema DH); con atacante activo hace falta autenticar; un secreto viejo solo abre esa sesión |
| Heartbleed | Error de implementación en OpenSSL: lectura fuera de límites (buffer over-read, CVE-2014-0160) por no validar payload\_length. Arreglo: descartar si payload\_length excede el registro |
| Disco con DES-CBC y claves en archivo de root | Las claves están en el mismo disco que se quiere proteger del robo; DES de 56 bits es quebrable; CBC con un IV por archivo complica escrituras aleatorias (usar AES-XTS) |
| Cajeros sin HTTPS (DBA y admin de red) | Base: hash lento con salt y pepper fuera de la base (PIN de 10^8 valores). Red: credentials = Enc\_pk\_servidor(PIN ‖ nonce ‖ ts), clave privada en HSM |
| Merkle tree y segundas preimágenes | Si hojas y nodos internos se hashean igual, H0-0 ‖ H0-1 ‖ H1-0 ‖ H1-1 como mensaje da el mismo top hash con un árbol más bajo. Arreglo: prefijo 0x00 en hojas y 0x01 en nodos (RFC 6962) |

Fuentes: Heartbleed en [NVD CVE-2014-0160](https://nvd.nist.gov/vuln/detail/CVE-2014-0160); prefijos de Merkle en [RFC 6962](https://datatracker.ietf.org/doc/html/rfc6962/); GCM sin compromiso de clave en [Grubbs et al., Black Hat 2020](https://i.blackhat.com/USA-20/Thursday/us-20-Grubbs-Hunting-Invisible-Salamanders-Cryptographic-Insecurity-With-Attacker-Controlled-Keys.pdf).

## Preguntas de repaso

| Afirmación o pregunta | Respuesta |
|---|---|
| SSL da integridad y autenticación mediante un KDC centralizado | **Falso**: usa **PKI** (certificados), no un KDC |
| SSL da confidencialidad, integridad y no repudio mediante PKI | **Falso**: no da no repudio. Los datos van con MAC o AEAD de clave **compartida**, así que cualquiera de las dos puntas pudo generarlos |
| TLS da confidencialidad, integridad y autenticación bajo PKI | **Verdadero** |
| Un protocolo de autenticación que usa solo MAC da confidencialidad, integridad y no repudio | **Falso**: da **integridad y autenticación**. Ni confidencialidad ni no repudio |
| ¿Qué incluye la validación de un certificado? | Verificar que sea válida la **firma de la CA** incluida en el certificado, además de cadena, vigencia, identidad, uso y revocación |
| ¿Una firma válida prueba que el mensaje es nuevo? | **No**: un mensaje firmado se puede reenviar igual. La frescura la da un nonce, un contador o un timestamp dentro de lo firmado |

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 5 - Criptografía - Protocolos](Clase%205%20-%20Criptografía%20-%20Protocolos.md) — teoría de PKI, Needham-Schroeder y TLS que estos ejercicios aplican
- [Clase 4 - Criptografía - Cifrado asimétrico y Firma digital](Clase%204%20-%20Criptografía%20-%20Cifrado%20asimétrico%20y%20Firma%20digital.md) — Diffie-Hellman, firmas y el mini-resumen de la Guía 4, de donde salen varias fichas
- [Clase 3 - Criptografia - MACs y modo autenticado](Clase%203%20-%20Criptografia%20-%20MACs%20y%20modo%20autenticado.md) — maleabilidad, MAC y cifrado autenticado, que son el arreglo de la mayoría de los casos
- [Práctica 5 - Criptografía - Clave pública, Diffie-Hellman y RSA](Práctica%205%20-%20Criptografía%20-%20Clave%20pública,%20Diffie-Hellman%20y%20RSA.md) — práctica de Diffie-Hellman y RSA, con el ejemplo numérico del intercambio
- [Práctica 9 - Criptografía - Vulnerabilidades y pentest](Práctica%209%20-%20Criptografía%20-%20Vulnerabilidades%20y%20pentest.md) — la otra mitad del análisis: fallas de la aplicación en lugar del protocolo

**Otras materias**

- **Protos** — [9. Protos - SSH](9.%20Protos%20-%20SSH.md) — SSH usa Diffie-Hellman autenticado con la clave pública del servidor, la ficha ⑧

<!-- notas-relacionadas:fin -->
