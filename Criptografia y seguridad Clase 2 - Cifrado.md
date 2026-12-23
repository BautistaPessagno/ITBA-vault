---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: "2026-08-1316:07"
Materia: "[[Criptografía y Seguridad.base|Criptografia y seguridad]]"
temas:
  - One Time Pad
  - Secreto perfecto
  - Seguridad computacional
  - Generadores pseudoaleatorios
  - Criptosistemas de flujo
  - Prueba de indistinguibilidad (EAV)
  - Múltiples cifrados (MUL)
  - Ataque de texto plano escogido (CPA)
  - Cifrado por bloques
  - Modos de encadenamiento (ECB, CBC, CFB, OFB, CTR)
  - Padding
  - DES y 3DES
  - AES
  - Función despreciable
---
# Cifrado

## Repaso: criptosistema

![imagen|480](Attachments/Pasted%20image%2020260813160940.png)

Un criptosistema es una terna de algoritmos:

- $Gen: () \rightarrow K$ genera una clave.
- $Enc: K \times P \rightarrow C$ cifra un mensaje.
- $Dec: K \times C \rightarrow P$ descifra un mensaje.

Debe cumplir la propiedad de corrección: para todo mensaje y clave válidos, $d_k(e_k(m))=m$.

La seguridad no debe depender de ocultar el algoritmo, sino de mantener secreta la clave. Esto permite publicar y analizar el diseño: un algoritmo que solo funciona mientras nadie conoce su implementación ofrece **seguridad por oscuridad**, no una garantía criptográfica.

## Secreto perfecto

![imagen|488](Attachments/Pasted%20image%2020260814141315.png)

Un criptosistema posee secreto perfecto si observar el texto cifrado no modifica la distribución de probabilidad del mensaje:

$$
Pr[M=m\mid C=c]=Pr[M=m].
$$

Por lo tanto, las variables aleatorias $M$ y $C$ son independientes: conocer $c$ no aporta información sobre $m$. Esto es más fuerte que decir que el mensaje es “difícil de recuperar”; incluso un adversario con recursos ilimitados no aprende nada nuevo.

## One Time Pad (OTP)

![](Attachments/Pasted%20image%2020260814141724.png)

El One Time Pad, atribuido a Vernam (1917), trabaja con una clave uniforme y verdaderamente aleatoria de la misma longitud que el mensaje:

$$
e_k(m)=m\oplus k
\qquad
d_k(c)=c\oplus k.
$$

El descifrado funciona porque $m\oplus k\oplus k=m$. Para cada par $(m,c)$ existe exactamente una clave compatible, $k=m\oplus c$; como todas las claves son equiprobables, el cifrado no favorece ningún mensaje y alcanza secreto perfecto.

La garantía exige simultáneamente que la clave:

- sea realmente aleatoria;
- tenga la misma longitud que el mensaje;
- permanezca secreta;
- se utilice **una sola vez**.

Si se reutiliza la clave,

$$
c_1\oplus c_2=(m_1\oplus k)\oplus(m_2\oplus k)=m_1\oplus m_2,
$$

y la clave desaparece de la ecuación. Aunque el atacante todavía no vea directamente los mensajes, obtiene una relación entre ambos que suele ser explotable por su estructura o redundancia.

Una clave sesgada tampoco sirve: si algunos valores de $k$ son más probables, observar $c$ cambia las probabilidades a posteriori de los mensajes. La aleatoriedad de la clave no es un detalle de implementación, sino parte de la demostración.

## Más allá del OTP

![](Attachments/Pasted%20image%2020260814142902.png)

Según el resultado visto en clase, cualquier criptosistema con secreto perfecto es reducible al OTP. Además, el secreto perfecto requiere un espacio de claves al menos tan grande como el espacio de mensajes cifrables.

El costo aparece en la distribución y el almacenamiento de claves: para proteger $n$ bits hay que compartir previamente $n$ bits secretos y luego descartarlos. Por eso el OTP es una referencia teórica muy útil, pero resulta impráctico para la mayoría de los sistemas.

## Seguridad computacional

El secreto perfecto brinda **seguridad incondicional**. La seguridad computacional relaja esa meta de dos maneras:

- limita los recursos del adversario, sobre todo su tiempo de cómputo;
- acepta una probabilidad de éxito pequeña, en lugar de exigir que sea exactamente cero.

![imagen|392](Attachments/Pasted%20image%2020260814143612.png)

La pregunta deja de ser “¿existe algún ataque?” y pasa a ser “¿existe un ataque factible dentro del modelo considerado?”. Toda afirmación de seguridad computacional depende entonces de tres elementos: qué puede hacer el adversario, cuánto puede computar y qué ventaja se considera tolerable.

## Criptosistemas de flujo

![](Attachments/Pasted%20image%2020260814143644.png)

Un criptosistema de flujo reemplaza la clave larga del OTP por la salida de un generador pseudoaleatorio:

$$
e_k(m)=G(k)\oplus m
\qquad
d_k(c)=G(k)\oplus c.
$$

Así, una semilla corta produce una secuencia del largo necesario y $|K|\ll|M|$. La construcción imita al OTP, pero pierde el secreto perfecto porque la secuencia proviene de un conjunto mucho menor de posibilidades. Su objetivo pasa a ser que ningún adversario eficiente pueda distinguirla de una secuencia realmente aleatoria.

### Generadores pseudoaleatorios

Un generador pseudoaleatorio (PRG) es un algoritmo determinístico que expande una semilla corta $s$ en una salida más larga $G(s)$. La salida no es aleatoria en sentido estricto: una misma semilla siempre produce la misma secuencia.

![imagen|600](Attachments/Pasted%20image%2020260814144020.png)
![imagen|595](Attachments/Pasted%20image%2020260814144200.png)

La propiedad relevante es la **indistinguibilidad computacional**. Para todo distinguidor eficiente $D$, la diferencia

$$
\left|Pr[D(G(U_s))=1]-Pr[D(U_n)=1]\right|
$$

debe ser despreciable, donde $U_s$ y $U_n$ representan elecciones uniformes de $s$ y $n$ bits. Que una secuencia “se vea desordenada” o pase algunas pruebas estadísticas no alcanza: debe resistir a toda familia de ataques eficientes contemplada por el modelo.

El generador congruencial mostrado como ejemplo permite entender la expansión y el período, pero no debe confundirse con un PRG criptográficamente seguro: una recurrencia simple puede ser predecible aunque su salida parezca variada.

## Pruebas de seguridad

![imagen|547](Attachments/Pasted%20image%2020260814144520.png)

Una prueba de seguridad formaliza un juego entre un retador y un adversario. El juego fija qué información recibe el adversario, qué consultas puede realizar y en qué condición gana. Repetirlo permite medir su probabilidad de éxito.

Cada prueba modela un escenario distinto. Superar una prueba no significa ser “seguro para todo”, sino ser seguro frente a las capacidades específicas que esa prueba concede.

### Prueba de indistinguibilidad EAV

![](Attachments/Pasted%20image%2020260814144739.png)

En la prueba de escucha pasiva (EAV):

1. El adversario elige dos mensajes $m_0$ y $m_1$ de igual longitud.
2. El retador genera una clave $k$ y un bit uniforme $b$.
3. El adversario recibe $c=e_k(m_b)$.
4. Emite una conjetura $b'$.

Si no puede hacer algo mejor que adivinar, su probabilidad de éxito es $1/2$ más una ventaja despreciable. Exigir igual longitud evita que el tamaño del cifrado revele trivialmente cuál de los dos mensajes fue elegido.

### Nivel de seguridad y función despreciable

![](Attachments/Pasted%20image%2020260814145229.png)

El parámetro de seguridad $n$ relaciona el poder permitido al adversario con su ventaja. Se consideran adversarios de tiempo probabilístico polinomial, $PPT(n)$, y se exige que su ventaja $\varepsilon(n)$ sea despreciable.

Formalmente, $\varepsilon$ es despreciable si, para todo $d>0$, existe $n_0$ tal que para todo $n>n_0$:

$$
\varepsilon(n)<\frac{1}{n^d}.
$$

No significa simplemente “un número chico”: una constante como $10^{-20}$ sigue siendo constante y, asintóticamente, no es despreciable. La propiedad describe cómo cae la ventaja al aumentar el parámetro de seguridad.

### Teorema para criptosistemas de flujo

![](Attachments/Pasted%20image%2020260814145622.png)

Si $G$ es un generador pseudoaleatorio seguro, el criptosistema de flujo construido como $G(k)\oplus m$ es indistinguible ante escucha pasiva para **un solo cifrado**.

La demostración es por reducción: si un adversario distinguiera los cifrados, se lo podría usar para distinguir la salida de $G$ de una cadena uniforme. Esto contradice la hipótesis de seguridad del generador.

## Múltiples cifrados

![](Attachments/Pasted%20image%2020260814145653.png)

La prueba MUL extiende EAV a dos secuencias de mensajes. El retador cifra todos los mensajes de una de ellas con la misma clave y el adversario intenta identificar cuál fue elegida.

Los criptosistemas de flujo anteriores **no son seguros** bajo múltiples cifrados si reutilizan exactamente $G(k)$:

![](Attachments/Pasted%20image%2020260814145802.png)

$$
c_1\oplus c_2=m_1\oplus m_2.
$$

Es el mismo fenómeno que reutilizar la clave de un OTP. La seguridad para un único desafío no se transfiere automáticamente al caso de varios mensajes.

### Necesidad de cifrado probabilístico

Un cifrado determinístico siempre produce el mismo resultado para el mismo par $(k,m)$. El adversario puede reconocer repeticiones y construir desafíos que se distinguen comparando cifrados; por eso no puede alcanzar seguridad CPA ni seguridad frente a múltiples cifrados en el modelo general.

La aleatorización no necesita ocultarse. Su función es lograr que dos cifrados del mismo mensaje con la misma clave sean diferentes sin impedir el descifrado.

### Evitar la reutilización

![](Attachments/Pasted%20image%2020260814150408.png)

Se incorpora a la generación de la secuencia un valor que no se repite para una misma clave. La clase presenta dos alternativas:

- **Modo sincronizado:** un IV inicial y evolución coordinada del estado.
- **Modo no sincronizado:** un IV o nonce por mensaje.

Aunque en explicaciones introductorias se usan casi como sinónimos, la condición exacta depende del modo: algunos requieren un IV impredecible y aleatorio; otros, como CTR, requieren principalmente que el nonce sea único para cada clave. Repetir el par $(k,nonce)$ repite la secuencia de clave y recrea el problema del OTP reutilizado.

## Ataque de texto plano escogido

![imagen|625](Attachments/Pasted%20image%2020260814150713.png)

En la prueba CPA el adversario tiene acceso a un oráculo de cifrado $e_k(\cdot)$ antes —y, en la formulación habitual, también después— de recibir el desafío. Puede elegir entradas y observar sus cifrados, pero no consultar directamente el mensaje desafío de una forma que trivialice el juego.

Este modelo es más fuerte y realista que EAV: en protocolos y aplicaciones, un atacante puede provocar que el sistema cifre datos parcialmente controlados por él.

### Propiedades CPA

- Un criptosistema determinístico no puede ser CPA-Secure.
- La seguridad CPA para un mensaje implica seguridad CPA para múltiples mensajes mediante un argumento híbrido.
- Una construcción segura para bloques de tamaño limitado puede extenderse a mensajes mayores si cada bloque usa correctamente la aleatoriedad o el encadenamiento requerido.

![](Attachments/Pasted%20image%2020260814151003.png)

La confidencialidad CPA no brinda integridad. Un modo puede impedir que el atacante conozca el mensaje y aun así permitirle modificar el cifrado de manera controlada. En un sistema real suele requerirse cifrado autenticado.

## Primitivas de cifrado en bloque

![](Attachments/Pasted%20image%2020260814151714.png)

Una primitiva de bloque transforma bloques de tamaño fijo mediante una clave:

$$
E_k:\{0,1\}^b\rightarrow\{0,1\}^b.
$$

Para cada clave, $E_k$ debe ser una permutación para que exista $D_k$. Se busca que se comporte como una permutación pseudoaleatoria: sin conocer $k$, distinguirla de una permutación elegida al azar debe ser computacionalmente inviable.

La primitiva por sí sola es determinística y no constituye un esquema seguro para mensajes generales. Necesita un modo de operación que resuelva la división en bloques, la aleatorización y el encadenamiento.

## Extensión, padding y encadenamiento

![](Attachments/Pasted%20image%2020260814152001.png)

Si el mensaje supera el tamaño de bloque, se divide en $m_0\|m_1\|\dots\|m_i$. Si el último bloque queda incompleto, se aplica **padding**:

- **Simple pad:** completa con ceros, pero exige conocer por otra vía la longitud original porque los ceros finales serían ambiguos.
- **Bit padding (presentado como DES pad):** agrega un bit `1` seguido de ceros. Si el mensaje ya ocupa bloques completos, agrega un bloque entero para que el padding siga siendo reconocible.

El padding debe validarse con cuidado. En protocolos mal diseñados, informar si el padding es válido puede convertirse en un *padding oracle* y filtrar información sobre el texto plano.

### ECB

![](Attachments/Pasted%20image%2020260814152113.png)

ECB cifra cada bloque de forma independiente: $c_i=E_k(m_i)$.

Bloques iguales producen cifrados iguales, por lo que conserva patrones y no es CPA-Secure. La invertibilidad de $E_k$ garantiza que se pueda descifrar, pero **corrección no implica seguridad**.

> [!warning] No utilizar ECB para cifrar mensajes estructurados
> Puede ocultar los valores concretos y, al mismo tiempo, revelar repeticiones, posiciones y forma general del contenido.

### CBC

![imagen|640](Attachments/Clase%202%20-%20Encadenamiento%20CBC.png)

CBC combina cada bloque plano con el cifrado anterior antes de aplicar la primitiva:

$$
c_0=E_k(m_0\oplus IV),
\qquad
c_i=E_k(m_i\oplus c_{i-1}).
$$

Con una primitiva segura y un IV aleatorio e impredecible, CBC alcanza seguridad CPA. El cifrado es secuencial porque cada bloque depende del anterior. Un error en un bloque cifrado destruye el bloque plano correspondiente y altera bits puntuales del siguiente.

### CFB

![](Attachments/Pasted%20image%2020260814152541.png)

CFB usa únicamente la operación de cifrado de la primitiva y convierte el cifrador de bloque en uno de flujo. Realimenta el cifrado previo, por lo que puede trabajar en unidades menores que un bloque y autosincronizarse.

Un error de transmisión afecta la porción correspondiente del texto plano y también una cantidad limitada de datos posteriores mientras el valor errado permanezca en el registro de realimentación; no se propaga indefinidamente.

### OFB

![](Attachments/Pasted%20image%2020260814152749.png)

OFB realimenta la **salida interna** de la primitiva para generar una secuencia de clave independiente del mensaje y del cifrado. Esa secuencia puede precalcularse.

A diferencia de lo que sugería el apunte original, un cambio de bit en el texto cifrado altera solamente el bit correspondiente del texto plano: los errores de bits **no se propagan entre bloques**. Sin embargo, una inserción o pérdida de bits rompe la sincronización, y reutilizar el IV con la misma clave reutiliza la secuencia.

### Counter (CTR)

![](Attachments/Pasted%20image%2020260814152814.png)

CTR cifra valores formados por un nonce y un contador para producir la secuencia de clave:

$$
c_i=m_i\oplus E_k(nonce\|counter_i).
$$

Permite paralelizar, precalcular, acceder a un bloque sin procesar los anteriores y limita un error de bit a la misma posición del texto plano. Su condición crítica es no repetir nunca el mismo par $(k,nonce)$.

En OFB, CFB y CTR, modificar un bit del cifrado puede modificar el texto plano de manera predecible. Por eso estos modos aportan confidencialidad, pero no autenticidad por sí solos.

### Seguridad de los modos de bloque

![imagen|532](Attachments/Pasted%20image%2020260814153402.png)
![imagen|535](Attachments/Pasted%20image%2020260814153430.png)

Las pruebas se hacen por reducción a la seguridad de la primitiva subyacente. Si se comporta como una función o permutación pseudoaleatoria, entonces, bajo las condiciones indicadas en clase:

- CBC, CFB y OFB son CPA-Secure con IV adecuados y aleatorios;
- CTR es CPA-Secure si nunca se repite $(k,nonce)$;
- ECB no es CPA-Secure.

La conclusión siempre incluye sus hipótesis: un modo demostrado seguro deja de estar cubierto por la prueba si se repite el nonce, se genera mal el IV o se filtran errores de padding.

# DES — Data Encryption Standard

DES fue desarrollado por IBM y adoptado como estándar por el gobierno de Estados Unidos. Trabaja con bloques de 64 bits y claves de 64 bits, de los cuales solo 56 son efectivos; los otros 8 se destinaban a paridad.

Es una red de Feistel de 16 rondas. En cada ronda se divide el estado en dos mitades, se transforma una de ellas con una subclave y se intercambian las mitades. La estructura de Feistel permite descifrar aplicando la misma arquitectura con las subclaves en orden inverso.

![imagen|398](Attachments/Pasted%20image%2020260821180927.png)

La función de ronda expande 32 bits a 48, aplica cajas de sustitución de 6 a 4 bits y luego una permutación. Las sustituciones aportan no linealidad; las permutaciones y expansiones difunden la influencia de cada bit.

> [!question]- ¿Base64 es un algoritmo de cifrado?
> No. Base64 es una **codificación** reversible y no utiliza clave. Cualquiera que conozca el formato puede recuperar los bytes originales.

> [!question]- ¿Qué significa ofuscar código?
> Significa transformar o presentar el código para dificultar su lectura y la ingeniería inversa. Puede aumentar el esfuerzo de análisis, pero no reemplaza al cifrado ni convierte en secreto un algoritmo embebido en el programa.

## Generación de subclaves

![](Attachments/Pasted%20image%2020260821183813.png)

La permutación PC-1 descarta los 8 bits de paridad y divide los 56 restantes en dos mitades. Estas se rotan en cada ronda y PC-2 selecciona 48 bits para formar cada subclave.

La clave efectiva de 56 bits hace que DES sea vulnerable a fuerza bruta. Los ataques diferencial y lineal también reducen su margen teórico, aunque parte del diseño de sus S-boxes resultó estar preparado para resistir mejor el criptoanálisis diferencial.

## 3DES

![](Attachments/Pasted%20image%2020260821184605.png)

3DES aplica DES tres veces con el esquema cifrar–descifrar–cifrar (EDE):

$$
c=E_{k_1}(D_{k_2}(E_{k_3}(m))).
$$

El paso central de descifrado conserva compatibilidad con DES cuando las claves coinciden. Aunque podría sugerir 168 bits de clave, los ataques *meet-in-the-middle* reducen su seguridad efectiva a aproximadamente 112 bits. También triplica aproximadamente el costo de DES y mantiene el pequeño tamaño de bloque de 64 bits.

DES y 3DES deben entenderse hoy como algoritmos históricos o de compatibilidad, no como opciones para proyectos nuevos. NIST considera deshabilitado 3DES/TDEA para aplicar nueva protección desde 2024, mientras mantiene AES como aceptable ([NIST SP 800-131A Rev. 2](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final)).

# AES — Advanced Encryption Standard

AES reemplazó a DES tras un concurso internacional abierto. Opera sobre bloques de 128 bits y admite claves de 128, 192 o 256 bits. La longitud de clave determina además 10, 12 o 14 rondas, respectivamente.

Representa el bloque como una matriz de bytes llamada **estado** y aplica cuatro transformaciones:

1. **SubBytes:** sustitución no lineal de cada byte mediante una S-box construida sobre $GF(2^8)$.
2. **ShiftRows:** desplazamiento cíclico de los **bytes** de cada fila. La diapositiva lo resume como permutación de bits, pero describirlo por bytes es más preciso.
3. **MixColumns:** transformación lineal invertible que mezcla los cuatro bytes de cada columna.
4. **AddRoundKey:** XOR del estado con la subclave de la ronda.

![imagen|640](Attachments/Clase%202%20-%20Esquema%20AES.png)

Antes de las rondas normales hay un AddRoundKey inicial; la última ronda omite MixColumns. Es más preciso hablar de una **etapa inicial** que decir que la primera ronda “solo” contiene AddRoundKey.

SubBytes aporta confusión y ShiftRows junto con MixColumns aporta difusión. AddRoundKey es la única etapa que incorpora el secreto; las demás transformaciones son públicas e invertibles.

## Expansión de clave

La clave original se expande en una subclave por ronda. Para AES-128, los primeros 16 bytes son la clave original; los siguientes se derivan rotando palabras, aplicando SubBytes, incorporando una constante de ronda y combinando mediante XOR con palabras anteriores.

La expansión no agrega entropía: todas las subclaves dependen de la clave original. Su objetivo es distribuir su influencia y evitar que las rondas utilicen exactamente el mismo material.

# Criptosistemas en proyectos

Se considera mala práctica diseñar un criptosistema nuevo para un proyecto. Los algoritmos aceptados fueron analizados durante años y aun así pueden aparecer ataques que obliguen a cambiar parámetros o retirarlos. En una implementación conviene usar bibliotecas mantenidas y construcciones completas, no ensamblar primitivas manualmente.

## Estado de un criptosistema

- **Seguro:** cumple las expectativas de un modelo de seguridad definido.
- **Debilitado:** existe un ataque con ventaja no despreciable, pero requiere un esfuerzo enorme o condiciones difíciles de reunir.
- **Quebrado:** existe un ataque con ventaja no despreciable y costo practicable para el escenario considerado.

Estas categorías no son absolutas. Un criptosistema puede estar quebrado bajo una prueba o uso particular y seguir satisfaciendo otro modelo. También puede ser teóricamente seguro y fallar en la práctica por generación deficiente de claves, reutilización de nonces, filtraciones laterales o errores del protocolo.

## Algoritmos mencionados en la clase

Las diapositivas enumeran como generadores o cifradores de flujo a RC4, CSS, A5/1, A5/2, E0, Salsa20 y Rabbit, y como primitivas de bloque a DES, IDEA, 3DES y AES. La lista sirve para ubicar algoritmos y aplicaciones históricas; no todos conservan hoy el estado de “recomendados”.

En particular, RC4 está prohibido en TLS por sus sesgos y ataques prácticos ([RFC 7465](https://www.rfc-editor.org/rfc/rfc7465.html)); DES tiene una clave demasiado corta y 3DES fue retirado para nueva protección. Dentro del alcance de esta clase, **AES con una construcción moderna y autenticada** es el punto de partida razonable para sistemas nuevos.

## Tamaños y margen de seguridad

- El bloque de AES tiene siempre 128 bits; una clave AES-256 no implica bloques de 256 bits.
- La longitud de clave determina el costo de fuerza bruta, mientras que el tamaño de bloque condiciona fenómenos como colisiones por cumpleaños al procesar grandes volúmenes.
- Una clave grande no compensa un modo mal usado: AES-256 con nonce repetido en CTR puede fallar de forma inmediata.
- El cifrado protege confidencialidad, no disponibilidad, identidad ni integridad salvo que la construcción lo incluya explícitamente.

La elección práctica no termina en “AES”: también hay que definir modo, manejo de nonces, autenticación, derivación y rotación de claves, almacenamiento y tratamiento de errores.

## Ejercicios de la clase

Las diapositivas plantean tres ejercicios. El primero está resuelto en las propias slides; los otros dos se completaron acá.

### Ejercicio 1: OTP con clave no aleatoria

**Enunciado.** OTP de 2 bits con una clave **sesgada**:

| $k$ | 00 | 01 | 10 | 11 |
|---|---|---|---|---|
| $P(K=k)$ | 0,3 | 0,1 | 0,4 | 0,2 |

| $m$ | 00 | 01 | 10 | 11 |
|---|---|---|---|---|
| $P(M=m)$ | 0,60 | 0,15 | 0,10 | 0,15 |

Se observa $c=01$. ¿Cuánto vale $P(M=00 \mid C=01)$?

**Resolución.** Por Bayes:

$$P(M=00\mid C=01)=\frac{P(C=01\mid M=00)\,P(M=00)}{P(C=01)}.$$

- $P(C=01\mid M=00)$: si $m=00$, para que salga $c=01$ la clave tiene que ser $k=00\oplus 01=01$. Entonces vale $P(K=01)=0{,}1$.
- $P(C=01)$: se suma sobre las claves. Para cada $k$, el mensaje tiene que ser $m=01\oplus k$:

$$
\begin{aligned}
P(C=01)&=P(M=01)P(K=00)+P(M=00)P(K=01)+P(M=11)P(K=10)+P(M=10)P(K=11)\\
&=0{,}15\cdot0{,}3+0{,}60\cdot0{,}1+0{,}15\cdot0{,}4+0{,}10\cdot0{,}2\\
&=0{,}045+0{,}06+0{,}06+0{,}02=0{,}185.
\end{aligned}
$$

$$P(M=00\mid C=01)=\frac{0{,}1\cdot0{,}6}{0{,}185}=\frac{0{,}06}{0{,}185}\approx0{,}324.$$

**Conclusión.** A priori $P(M=00)=0{,}6$; después de ver el cifrado bajó a $\approx0{,}32$. Observar $c$ **cambió** la distribución del mensaje, así que no hay secreto perfecto. Es la demostración numérica de que la aleatoriedad uniforme de la clave es parte de la prueba del OTP.

> [!note] Comprobación
> Las cuentas de la slide se verificaron: $0{,}185$ es correcto y $0{,}06/0{,}185=0{,}3243$, que la slide redondea a $0{,}32$. Con una clave uniforme ($P(K=k)=0{,}25$ para todo $k$) daría $P(C=01)=0{,}25$ y $P(M=00\mid C=01)=0{,}25\cdot0{,}6/0{,}25=0{,}6$, igual al a priori, como corresponde.

### Ejercicio 2: si $G$ se distingue, el cifrado de flujo no pasa EAV

**Enunciado.** Demostrar que si es posible distinguir $G(\cdot)$ de una secuencia aleatoria, el criptosistema de flujo $Enc_k(m)=G(k)\oplus m$ no pasa la prueba EAV.

**Resolución (construcción de un adversario).** Supongamos un distinguidor eficiente $D$ que devuelve 1 cuando cree que su entrada salió de $G$, con ventaja no despreciable:

$$\varepsilon=\Pr[D(G(k))=1]-\Pr[D(r)=1],\qquad r\text{ uniforme}.$$

Con $D$ se arma un adversario $A$ para la prueba EAV:

1. $A$ elige $m_0=0^\ell$ y $m_1=r$, con $r$ uniforme de $\ell$ bits que sortea él mismo.
2. Recibe $c=G(k)\oplus m_b$.
3. Devuelve $b'=0$ si $D(c)=1$, y $b'=1$ si $D(c)=0$.

Qué ve $D$ en cada caso:

- Si $b=0$: $c=G(k)\oplus0^\ell=G(k)$, una salida del generador.
- Si $b=1$: $c=G(k)\oplus r$, que es **uniforme** porque $r$ es uniforme e independiente (el mismo argumento que el OTP).

Entonces:

$$
\Pr[A\text{ gana}]=\tfrac12\Pr[D(G(k))=1]+\tfrac12\Pr[D(r)=0]
=\tfrac12+\tfrac12\big(\Pr[D(G(k))=1]-\Pr[D(r)=1]\big)=\tfrac12+\tfrac{\varepsilon}{2}.
$$

Como $\varepsilon$ no es despreciable, $\varepsilon/2$ tampoco, y $A$ es eficiente porque solo agrega una llamada a $D$. El criptosistema **no** es indistinguible ante escucha pasiva.

Es el contrarrecíproco del teorema de la sección anterior: la seguridad del cifrado de flujo depende exactamente de que $G$ sea pseudoaleatorio.

> [!tip] Por qué $m_1$ aleatorio y no $1^\ell$
> Con $m_1=1^\ell$, en el caso $b=1$ el distinguidor recibiría $G(k)$ con los bits invertidos, que **no** es una cadena uniforme, y no sabemos cómo se comporta $D$ sobre eso. Eligiendo $m_1$ uniforme, el caso $b=1$ es exactamente "cadena aleatoria", que es lo que $D$ sabe separar de $G(k)$.

### Ejercicio 3: ataque a la prueba MUL

**Enunciado.** Los cifrados de flujo no son seguros ante múltiples cifrados, porque $c_1\oplus c_2=m_1\oplus m_2$. Definir un adversario que gane la prueba MUL.

**Resolución (la de la slide).**

1. $A$ elige las dos secuencias $(m_{0,1},m_{0,2})=(0^\ell,0^\ell)$ y $(m_{1,1},m_{1,2})=(0^\ell,1^\ell)$.
2. Recibe $c_1,c_2$, cifrados con la **misma** clave.
3. Calcula $x=c_1\oplus c_2=m_{b,1}\oplus m_{b,2}$.
4. Si $x=0^\ell$ devuelve $b'=0$; si no, $b'=1$.

Si $b=0$, $x=0^\ell\oplus0^\ell=0^\ell$; si $b=1$, $x=0^\ell\oplus1^\ell=1^\ell$. $A$ acierta **siempre**: $\Pr[A\text{ gana}]=1$.

La slide hace notar que es el mismo problema que reutilizar la clave del OTP. Y el ataque funciona contra cualquier cifrado determinístico: alcanza con pedir el mismo mensaje dos veces en una secuencia y dos distintos en la otra, y comparar si los cifrados son iguales. De ahí la necesidad del cifrado probabilístico.

# Demostrar (o refutar) secreto perfecto

$$\Pr[M=m \mid C=c] = \Pr[M=m] \qquad \text{para toda distribución de } M,\ \forall m,\ \forall c \text{ con } \Pr[C=c]>0$$

Hay cuatro formas equivalentes (la Guía 2, ej 1, pide demostrarlo "de las cuatro maneras"):

| # | Condición | Para qué conviene |
|---|---|---|
| 1 | $\Pr[M=m \mid C=c] = \Pr[M=m]$ | la definición; se calcula con Bayes |
| 2 | $\Pr[C=c \mid M=m] = \Pr[C=c]$ | la misma, del otro lado |
| 3 | $\Pr[C=c \mid M=m_0] = \Pr[C=c \mid M=m_1]$ para todo $m_0, m_1, c$ | **la más rápida**: no depende de la distribución de $M$ |
| 4 | $\Pr[\text{PrivK}^{eav}_{A,\Pi}=1] = \tfrac12$ exacto, para todo $A$ | para **refutar**: mostrar un adversario que gana con $\neq \tfrac12$ |

**Condiciones necesarias** (Shannon): $\lvert K\rvert \ge \lvert M\rvert$, clave uniforme, **una clave por mensaje**. Si $\lvert M\rvert = \lvert K\rvert = \lvert C\rvert$: hay secreto perfecto si y solo si cada clave tiene probabilidad $1/\lvert K\rvert$ y para cada par $(m,c)$ hay **exactamente una** clave que lleva $m$ a $c$.

> [!example] Receta
> 1. Armar la **tabla** $(m,k)\mapsto c$, o escribir $c = f(m,k)$.
> 2. Para cada $c$ y cada $m$: $\Pr[C=c \mid M=m] = \sum_{k:\,Enc_k(m)=c}\Pr[K=k]$.
> 3. Si ese número **no depende de $m$** → secreto perfecto (forma 3). Si depende → no.
> 4. **Atajo para refutar**: buscar una relación entre partes de $c$ que **no dependa de la clave** (dos letras iguales, una resta que cancela $k$). Filtra información de $m$ → no hay secreto perfecto. Convertirlo en un adversario de $\text{PrivK}^{eav}$ que gana con más de $\tfrac12$.
> 4b. Cómo armar ese argumento paso a paso, con la tabla de invariantes por esquema: [mostrar que se filtra información sin la clave](#Mostrar%20que%20se%20filtra%20información%20sin%20la%20clave).
> 5. **Atajo para confirmar**: si para cada $(m,c)$ hay una única clave y las claves son uniformes, $\Pr[C=c \mid M=m] = \Pr[K=k_{m,c}]$ es constante → sí.

## Un bit: $c = (m\oplus k_0)\oplus f(k_1)$, un bit

$f$ es la identidad, $k = k_0k_1 \leftarrow \{0,1\}^2$ uniforme, $\Pr[m=0] = 0{,}9$.

Queda $c = m\oplus(k_0\oplus k_1)$, y $k_0\oplus k_1$ es un bit uniforme (vale 0 para $k \in\{00, 11\}$, 1 para $k\in\{01, 10\}$): es un **OTP de un bit**.

$$\Pr[C=0\mid M=0] = \Pr[k\in\{00,11\}] = \tfrac12 = \Pr[k\in\{01,10\}] = \Pr[C=0\mid M=1]$$

e igual para $C=1$ → **secreto perfecto**. Con Bayes: $\Pr[C=0] = \tfrac12$ y $\Pr[M=0\mid C=0] = 0{,}9 = \Pr[M=0]$. La distribución sesgada de $M$ es un distractor. Verificado.

## Vigenère con clave de largo $l$ y mensaje de largo $n$

$c_j = \big(m_j + k_{((j-1)\bmod l)+1}\big) \bmod 26$.

- **$l < n$**: la clave se repite y $c_j - c_{j+l} \equiv m_j - m_{j+l}$ **no depende de la clave** → **no hay secreto perfecto**. Adversario: $m_0 = \texttt{a}^{l+1}$, $m_1 = \texttt{a}^{l}\texttt{b}$; dice 0 si $c_1 = c_{l+1}$. Gana siempre.
- **$l \ge n$**: cada letra usa una clave distinta, uniforme e independiente. Para cada $(m,c)$ hay una sola clave útil, $k_j = c_j - m_j$, así que $\Pr[C=c\mid M=m] = (1/26)^n$ para todo $m$ → **hay secreto perfecto** (es un OTP mod 26).

> [!warning] La condición es $l \ge n$, no solo $l = n$
> Si la clave es más larga, sobran letras que no se usan y el argumento es el mismo. Y hay que decir las **tres** condiciones: clave uniforme, $l \ge n$ y una sola vez.

## Otros para practicar

- **Guía 2, ej 1** (la tabla de $a,b$ y $k_1,k_2,k_3$): $\Pr[C=1,2,3,4] = \tfrac18, \tfrac{7}{16}, \tfrac14, \tfrac{3}{16}$. Como $\Pr[C=1\mid M=b] = 0 \neq \tfrac12 = \Pr[C=1\mid M=a]$, no hay secreto perfecto. El adversario "$m_0=a$, $m_1=b$, digo 0 si veo 1" gana con $\tfrac34$. Verificado.
- **Clase 2, OTP con clave sesgada**: $\Pr[M=00\mid C=01] = 0{,}06/0{,}185 \approx 0{,}32 \neq 0{,}6$. La clave tiene que ser uniforme. Verificado.
- **Cifrado homofónico**: repartir cada vocal en varios símbolos, en proporción a su frecuencia, **aplana** el histograma y el índice de coincidencia deja de servir. No es un Vigenère: ese depende de la **posición** con una clave periódica; el homofónico elige el símbolo al azar. Tampoco da secreto perfecto: las consonantes siguen siendo monoalfabéticas y el espacio de claves es muchísimo más chico que el de mensajes.

# Mostrar que se filtra información sin la clave

Es el argumento para los ejercicios donde no hay probabilidades que calcular: **encontrar algo que se calcula sobre el cifrado, donde la clave se cancela, y que depende del mensaje.**

> [!example] Receta del invariante
> 1. **Buscar** una función del cifrado $f(c)$ que sea igual a una función del mensaje $g(m)$ **para toda clave**. Dónde mirar: restas o XOR entre posiciones que usan la misma parte de la clave, igualdades entre bloques, histogramas, largos.
> 2. **Demostrarlo** con álgebra: escribir $c$ en función de $m$ y $k$ y mostrar que $k$ desaparece. Por ejemplo, $c_j - c_{j+l} = (m_j + k) - (m_{j+l} + k) = m_j - m_{j+l}$.
> 3. **Elegir** $m_0$ y $m_1$ del mismo largo con $g(m_0) \neq g(m_1)$.
> 4. **Adversario**: calcula $f(c)$ y responde 0 si coincide con $g(m_0)$. Gana con probabilidad 1.
> 5. **Concluir según el modelo**:
>    - si alcanza con **un** cifrado → no hay secreto perfecto (forma 4 de la tabla de arriba) y tampoco es EAV-secure;
>    - si hacen falta **dos cifrados con la misma clave** → no es seguro para múltiples cifrados;
>    - si hace falta el **oráculo** → no es CPA-secure.
> 6. **Decir en palabras qué se filtra**: "qué posiciones son iguales", "la diferencia entre letras", "el XOR de los dos planos".

| Esquema | Invariante (no depende de $k$) | Qué revela |
|---|---|---|
| Sustitución monoalfabética | $c_i = c_j \iff m_i = m_j$; las alturas del histograma | patrón de repeticiones, frecuencias |
| Transposición | el histograma de $c$ es **idéntico** al de $m$ | qué letras tiene el mensaje |
| César / rotación | $c_i - c_j \equiv m_i - m_j$ | el mensaje, salvo una rotación |
| Vigenère de período $l < n$ | $c_j - c_{j+l} \equiv m_j - m_{j+l}$ | igualdades y diferencias entre letras a distancia $l$ |
| Afín $c = am+b$ | $c_i = c_j \iff m_i = m_j$; $\frac{c_1-c_2}{c_3-c_4} \equiv \frac{m_1-m_2}{m_3-m_4}$ (si el denominador es invertible mod 26) | cocientes de diferencias |
| Hill o cualquier cifrado lineal $c = Km$ | $Enc(m_1+m_2) = Enc(m_1)+Enc(m_2)$; $m = 0 \Rightarrow c = 0$ | relaciones lineales; con pocos pares sale $K$ |
| XOR con la misma clave (OTP reusado, CTR u OFB con nonce repetido) | $c\oplus c' = m\oplus m'$ | el XOR de los planos; con uno conocido sale el otro |
| ECB o cualquier esquema determinístico | bloques iguales → cifrados iguales; mismo $m$ → mismo $c$ | repeticiones |
| Cualquier esquema | $\lvert c\rvert$ depende de $\lvert m\rvert$ | el largo (por eso EAV exige $\lvert m_0\rvert = \lvert m_1\rvert$) |
| Textbook RSA *(extra)* | determinístico; $(m_1m_2)^e = m_1^e\,m_2^e$; símbolo de Jacobi $\left(\frac{c}{N}\right) = \left(\frac{m}{N}\right)$ porque $e$ es impar | un bit de $m$ sin factorizar |
| DH en $\mathbb{Z}_p^*$ completo *(extra)* | $g^{xy}$ es residuo cuadrático $\iff$ $g^x$ o $g^y$ lo es | distingue $g^{xy}$ de un valor al azar → DDH falla ahí; por eso se usa un **subgrupo de orden primo** |

> [!success] Verificado con Python
> Los invariantes del afín, Vigenère, XOR reusado, Jacobi en RSA y residuo cuadrático en DH, sobre 2000 casos aleatorios cada uno con claves y primos al azar.

> [!example] Modelo de respuesta completa (Vigenère con $l < n$)
> *"Si $l < n$, las letras $j$ y $j+l$ usan la misma letra de la clave, entonces $c_j - c_{j+l} \equiv (m_j + k) - (m_{j+l} + k) \equiv m_j - m_{j+l} \pmod{26}$, que no depende de la clave. Tomo $m_0 = \texttt{a}^{l+1}$ y $m_1 = \texttt{a}^{l}\texttt{b}$. El adversario recibe $c$ y responde 0 si $c_1 = c_{l+1}$ y 1 si no. Si $b = 0$ la diferencia es 0 y acierta; si $b = 1$ la diferencia es $-1 \neq 0$ y también acierta. $\Pr[\text{PrivK}^{eav}_{A,\Pi} = 1] = 1 \neq \tfrac12$, así que no hay secreto perfecto. Se filtra la diferencia entre letras a distancia $l$."*

> [!note] Cuándo el invariante **no** existe
> Si cada símbolo usa una parte de la clave distinta, uniforme y usada una sola vez (OTP, Vigenère con $l \ge n$, el esquema $(r, ar+b+m)$ con un solo cifrado), cualquier resta o XOR entre posiciones sigue teniendo clave adentro. Ahí no se busca un invariante: se prueba el secreto perfecto con la forma 3.

# Preguntas de repaso

> [!question]- ¿Por qué el OTP tiene secreto perfecto y qué pasa si se reusa la clave?
> Para cada par $(m, c)$ hay **una sola** clave compatible, $k = m \oplus c$, y todas las claves son equiprobables: $\Pr[C=c \mid M=m] = 2^{-n}$ para todo $m$, que es la forma 3. Si se reusa, $c_1 \oplus c_2 = m_1 \oplus m_2$: la clave desaparece y queda una relación entre planos (y un par conocido revela el otro). Además la clave tiene que ser uniforme, del largo del mensaje y secreta.

> [!question]- ¿Por qué el secreto perfecto es impráctico?
> Porque exige $\lvert K\rvert \ge \lvert M\rvert$: si hubiera menos claves que mensajes, dado un $c$ algún $m$ sería imposible y la posterior de ese $m$ sería 0. Para proteger $n$ bits hay que haber compartido $n$ bits secretos antes, y usarlos una sola vez. Por eso se pasa a seguridad computacional.

> [!question]- ¿Qué relaja la seguridad computacional? ¿$1/n^{100}$ es despreciable?
> Limita al adversario a tiempo polinomial probabilístico y acepta una ventaja despreciable. $1/n^{100}$ **no** es despreciable: es la inversa de un polinomio, y la definición pide ser menor que $1/p(n)$ para **todo** polinomio a partir de algún $n$. $2^{-n}$ sí lo es.

> [!question]- Un cifrado de flujo con un PRG seguro, ¿es CPA-secure?
> Así como está ($G(k) \oplus m$), es EAV-seguro para **un** mensaje, pero no MUL ni CPA: es determinístico y $c_1 \oplus c_2 = m_1 \oplus m_2$. Se arregla metiendo un IV/nonce que no se repite para la misma clave (modo sincronizado o no sincronizado).

> [!question]- ¿Por qué un esquema determinístico no puede ser CPA-secure? ¿Y en asimétrico?
> Con el oráculo de cifrado el adversario calcula $e_k(m_0)$ y lo compara con el desafío: gana con probabilidad 1. En asimétrico ni siquiera hace falta el oráculo: el adversario tiene $pk$ y cifra solo. Por eso todo asimétrico seguro es probabilístico (PKCS#1, el $y$ de ElGamal), y por eso en asimétrico EAV ⇒ CPA.

> [!question]- ¿Toda primitiva de bloque tiene que ser reversible?
> No. ECB y CBC usan $D_k$ y necesitan una permutación. CFB, OFB y CTR solo usan $E_k$ para generar un keystream que se XORea: alcanza con una PRF.

> [!question]- ¿Qué pide cada modo de su IV? ¿Y CBC-MAC?
> CBC: aleatorio e **impredecible**. OFB/CFB: aleatorio, no repetido. CTR: que $(k, \text{nonce})$ **no se repita** (puede ser un contador). CBC-MAC: al revés, IV **fijo** en 0; si fuera aleatorio y viajara con el tag, se cambia el IV y el primer bloque a la vez y el tag sigue valiendo.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Criptografia y seguridad intro](Criptografia%20y%20seguridad%20intro.md) — clase anterior: define criptosistema y secreto perfecto, que acá se retoman como repaso

- [Practica 1 - criptografia y seguridad](Practica%201%20-%20criptografia%20y%20seguridad.md) — Retoma los ataques de texto plano elegido que la práctica introduce y esta clase formaliza con CPA.
- [Práctica 3 - Seudoaleatoriedad, CPA y DES](Práctica%203%20-%20Criptografía%20-%20Seudoaleatoriedad,%20CPA%20y%20DES.md) — modos de operación inventados, propagación de errores y experimentos CPA resueltos

**Otras materias**

- **Protos** — [2. Protos - HTTP](2.%20Protos%20-%20HTTP.md) — Retoma HTTPS al mencionar las restricciones de uso de cifrados en TLS.

<!-- notas-relacionadas:fin -->
