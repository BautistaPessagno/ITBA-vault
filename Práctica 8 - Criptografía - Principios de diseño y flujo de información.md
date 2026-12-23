---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Práctica
Created: 2026-12-23
temas:
  - principios de Saltzer y Schroeder
  - mediación completa
  - menor privilegio
  - canales encubiertos
  - canales laterales
  - storage y timing
  - LOKI
  - RAMBO
  - entropía
  - entropía condicional
  - flujo de información
  - flujo implícito
---
# Práctica 8 - Principios de diseño y flujo de información

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Fuente
> Ejercicios de la **Guía 8** (sin solución de la cátedra: las respuestas son propias y las cuentas se verificaron con un script). La teoría está en la [Clase 8 - Principios de diseño](Clase%208%20-%20Criptografía%20-%20Principios%20de%20diseño%20y%20vulnerabilidades.md) y la [Clase 9 - Flujo de información](Clase%209%20-%20Criptografía%20-%20Flujo%20de%20información%20y%20malware.md).

## Resumen

Tres herramientas: reconocer **qué principio de diseño** se viola, decidir si un **canal encubierto** es de almacenamiento o de tiempo, y medir con **entropía condicional** cuánta información fluye de una variable a otra.

## Principios de diseño

Teoría en [Clase 8](Clase%208%20-%20Criptograf%C3%ADa%20-%20Principios%20de%20dise%C3%B1o%20y%20vulnerabilidades.md#2.%20Los%20principios%20de%20Saltzer%20%26%20Schroeder). Saltzer & Schroeder, 8 principios:

| Principio | Pista para reconocerlo en un enunciado |
|---|---|
| Mínimo privilegio | Pide **más permisos de los que necesita** |
| Valores por defecto seguros (*fail-safe*) | Si algo falla o no está configurado, ¿queda **denegado**? |
| Mecanismos simples | Complejidad innecesaria |
| **Mediación completa** | **No se chequea en cada acceso**: cachés de permisos, URL directa, IDOR |
| Diseño abierto | La seguridad depende de que el diseño sea **secreto** |
| Separación de privilegios | **Una sola llave o contraseña** abre todo, sin doble control |
| Mecanismos exclusivos (*least common mechanism*) | Recursos compartidos = canal entre usuarios |
| Aceptación psicológica | Al usuario le resulta **molesto o difícil**, y lo esquiva |

**Guía 8, principios, ej 1:** 1 → **b** (aceptación psicológica: anotan la contraseña). 2 → **c** (mínimo privilegio: la linterna pide GPS y contactos). 3 → **b** (separación de privilegios: una sola contraseña). 4 → **d** (aceptación psicológica: se le carga al usuario una verificación difícil). 5 → **a** (mediación completa: cada acceso al valor pasa por dos controles).

> [!warning] Ítem 5
> Lo que describe es "defensa en profundidad", que no está entre las opciones. Elegí **a** como la más cercana. Si aparece "separación de privilegios" o "defensa en profundidad", esa es mejor.

**Guía 8, principios, ej 2 (`Reclamo.aspx?ID=12345` sin login):** **Mediación completa**. El acceso al reclamo no se vuelve a verificar, y basta con cambiar el ID (IDOR, *Insecure Direct Object Reference*). También falla *fail-safe defaults*, porque sin sesión debería denegar.

## Canales encubiertos

Teoría en [Clase 9](Clase%209%20-%20Criptograf%C3%ADa%20-%20Flujo%20de%20informaci%C3%B3n%20y%20malware.md#2.%20Canales%20encubiertos%20y%20canales%20laterales).

### Receta

| Pregunta | Si la respuesta es sí… |
|---|---|
| ¿El receptor **lee un atributo** del recurso compartido (existencia de un archivo, tamaño, lock, un campo de un paquete)? | **Storage** (espacial) |
| ¿El receptor **mide tiempo** o el **orden** en que se atienden los accesos? | **Timing** (temporal) |

- **Encubierto** = hay un emisor cómplice. **Lateral** = fuga involuntaria.
- Defensas: la ideal es el aislamiento total, que es imposible. En la práctica: confinamiento, VMs, sandboxes, y reducir el ancho de banda del canal metiendo ruido o fijando los tiempos.

### Guía 8, ej 1: transmitir k = "10" con archivos y errores

Reglas: q **no ve** los archivos de p, pero si intenta crear un archivo que ya existe, **recibe error**. Ese error es el bit. Es un canal **storage** (atributo: existencia del archivo). El protocolo usa tres archivos:

- `huhu`: lo maneja q y significa "estoy listo".
- `ready`: lo maneja p y significa "ya mandé".
- `hoho`: es el dato. Si existe, el bit es 1.

| Paso | Quién | Acción | Directorio después |
|---|---|---|---|
| i=1 (flags en 0) | q | crea `huhu`; prueba crear `ready` en bucle mientras **no** haya error | {huhu_q} |
| | p | ve `huhu`; como k[1]=1, crea `hoho`; crea `ready`; flag=1 | {huhu_q, hoho_p, ready_p} |
| | q | crear `ready` da **error**, sale del bucle; crear `hoho` da **error** → **rec[1]=1**; flag=1 | igual |
| i=2 (flags en 1) | q | borra `huhu`; prueba crear `ready` hasta que **no** dé error | {hoho_p, ready_p} |
| | p | ve que `huhu` desapareció; como k[2]=0, **borra** `hoho`; borra `ready`; flag=0 | {} |
| | q | crea `ready` sin error y lo borra; crear `hoho` **sin error** → **rec[2]=0**; borra `hoho` | {} |

q recibió "10", igual a k. ✓

### Guía 8, ej 5 a 7

| Situación | Tipo | Por qué |
|---|---|---|
| 1. Archivos `ready`/`done`/`1bit` con `create_file` | **Storage** | Se usa el atributo `file_existence` |
| 2. KVM/370, disco con SCAN y orden 139/161 | **Timing** según Bishop | Bishop define timing como "relación **temporal o de orden** entre accesos". Acá se lee el **orden** en que se atienden los pedidos |
| 3. Igual, pero con un timer | **Timing** | Se mide directamente cuánto tarda |
| 6. LOKI | **Storage** | Mete datos en el *payload* de ICMP echo (ping), un campo que nadie revisa. Se mitiga bloqueando o filtrando ICMP, o inspeccionando y normalizando el payload |
| 7. RAMBO | Más cerca de **timing** (es físico) | Malware en una PC aislada (air-gap) modula la actividad de la RAM. Las ondas de radio que emite se prenden y apagan en el tiempo (OOK) y un receptor SDR las capta. Se mitiga con zonas de exclusión, jaulas de Faraday, *jamming* o ruido en el bus de memoria |

> [!warning] Situación 2 es discutible
> Se puede argumentar *storage*, si se piensa que se lee la "posición del cabezal". Pero la definición de la cátedra ("relación temporal entre los accesos") y la de Bishop ("temporal u **orden**") lo ponen como **timing**. Conviene justificar con la definición.

## Flujo de información con entropía

### Fórmulas

$$H(x)=-\sum_i p(x_i)\log_2 p(x_i)\qquad H(x\mid y)=-\sum_j p(y_j)\sum_i p(x_i\mid y_j)\log_2 p(x_i\mid y_j)$$

Criterio de la cátedra: hay flujo de $x$ a $y$ si $H(x_s\mid y_t) < H(x_s)$, es decir si conocer $y$ al final **reduce** la incertidumbre sobre $x$ al inicio. Los bits que fluyen son $H(x_s) - H(x_s\mid y_t)$.

### Receta

1. Armá la tabla de **todos los casos** de entrada con su probabilidad, y calculá el valor final $y'$ en cada uno.
2. Calculá $P(y'=j)$ y $P(x=i\mid y'=j)=\frac{P(x=i,\,y'=j)}{P(y'=j)}$.
3. Para cada valor de $y'$, la entropía de lo que queda de $x$, ponderada por $P(y'=j)$.
4. Atajo: $H(\tfrac23,\tfrac13)=0{,}9183$; $H(\tfrac12,\tfrac12)=1$; un valor seguro aporta $0$.

> [!warning] La entropía máxima es $\log_2 n$, no $1/n$
> Se alcanza cuando los $n$ valores son equiprobables. Un dado tiene $H=\log_2 6=2{,}585$ bits. En el ejemplo del dado azul y la suma, $H(X\mid Y)=1{,}8955$ bits (verificado).

### Ejemplo de la teórica: `y = x + z`

$x$ uniforme en $\{0..7\}$ → $H(x)=3$. $z$: $p(1)=0{,}5$, $p(2)=p(3)=0{,}25$. Conociendo $y$, $x \in \{y-1,\,y-2,\,y-3\}$ con las probabilidades de $z$, así que la slide da $H(x\mid y)=H(z)=1{,}5$ bits $<3$: **hay flujo**. Valor exacto promediando los bordes: $1{,}27$ bits (verificado con script). Los otros dos ejemplos de la slide: `if (x==0) y=1 else y=0` y `while (x==0) {}` dan $H(x\mid y)=0$ (flujo total sin asignación). Detalle en la [Clase 9](Clase%209%20-%20Criptograf%C3%ADa%20-%20Flujo%20de%20informaci%C3%B3n%20y%20malware.md) §3.

### Ejercicios de la guía 8

**Ej 2: `flowinfo`.** Si x=0, entonces z=1 y y queda en 0. Si x=1, entonces z=0 y y=1. O sea **y' = x**: hay **flujo implícito total** (1 bit), aunque nunca se asigna x a y. $H(x\mid y')=0$.

**Ej 3: `if (x==1 && y==1) z=1`**, con x e y equiprobables y z=0 al inicio.

- a) $H(x)=H(y)=1$ bit.
- b) $z'=1$ solo si x=y=1, así que $P(z'=1)=\tfrac14$ y $P(z'=0)=\tfrac34$.

| | $z'=0$ | $z'=1$ |
|---|---|---|
| $P(x=0\mid z')$ | 2/3 | 0 |
| $P(x=1\mid z')$ | 1/3 | 1 |

(Para y es igual, por simetría.)

- c) $H(x\mid z')=\tfrac34\cdot H(\tfrac23,\tfrac13)+\tfrac14\cdot 0=\tfrac34\cdot0{,}9183=\mathbf{0{,}689}$ bits, y lo mismo para $H(y\mid z')$. Como 0,689 < 1, **hay flujo** de 0,311 bits desde cada variable.

**Ej 4: `if (x>1) y=1`**, con $P(x)=(0{,}5;\ 0{,}25;\ 0{,}25)$.

- a) $H(x)=0{,}5\cdot1+0{,}25\cdot2+0{,}25\cdot2=\mathbf{1{,}5}$ bits.
- b) $y'=1 \iff x=2$, con probabilidad 0,25. Si $y'=0$, x vale 0 o 1 con probabilidades 2/3 y 1/3. Entonces $H(x\mid y')=0{,}75\cdot0{,}9183=\mathbf{0{,}689}$ bits, y fluyen 0,811 bits.

> [!bug] Enunciado del ej 4
> Dice "inicialmente **x** vale 0". Debe ser **y**: x tiene la distribución dada. Con y=0 al inicio salen las cuentas de arriba.

### Más ejercicios de entropía

**OTP con mensaje y clave de 10 bits.** $H(M) = 10$ bits; como $C = M \oplus K$ con $K$ uniforme e independiente, $P(C=c \mid M=m) = 2^{-10}$ para todo par, entonces $P(M=m \mid C=c) = P(M=m)$ y $H(M \mid C) = H(M) = 10$ bits. **No hay flujo** de $m$ a $c$: secreto perfecto.

**Claves que dependen del nombre de usuario.** Claves de hasta 10 caracteres. U: solo minúsculas, T: solo mayúsculas, P: unario ("1", "11", …).

- Sin conocer al usuario: $N = 2\sum_{k=1}^{10} 26^k + 10 = 2{,}94 \cdot 10^{14}$, así que $H(K) = \log_2 N = $ **48,06 bits**.
- Si el nombre empieza con U o T: quedan $\sum 26^k = 1{,}47 \cdot 10^{14}$ claves → **47,06 bits**. Con P: quedan 10 claves → $\log_2 10 =$ **3,32 bits**.
- Con los tres grupos igual de probables: $H(K \mid \text{usuario}) = \tfrac{1}{3}(47{,}06 + 47{,}06 + 3{,}32) =$ **32,48 bits** $< 48{,}06$. Hay flujo de **15,58 bits** del nombre a la clave.
- Para un usuario P alcanza con **10 intentos**. Por Anderson, $N=10$ da $P=1$ en una fracción de segundo con cualquier $G$.

**Canal lateral del disipador.** Si la entropía de la clave baja de 256 a 200 bits cuando se conoce el sonido del disipador, $H(K \mid \text{sonido}) < H(K)$: **sí hay flujo**, de 56 bits. Es un canal lateral.

## Preguntas de repaso

1. ¿Qué principio viola una app de linterna que pide acceso a los contactos?
2. ¿Qué diferencia hay entre un canal encubierto y uno lateral? ¿Y entre *storage* y *timing*?
3. Si $H(x \mid y') = H(x)$, ¿hay flujo de $x$ a $y$?
4. ¿Por qué `if (x==0) y=1 else y=0` filtra todo $x$ sin asignarlo?
5. ¿Cuál es la entropía máxima de una variable con 8 valores? (Respuesta: 3 bits.)

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 8 - Criptografía - Principios de diseño y vulnerabilidades](Clase%208%20-%20Criptografía%20-%20Principios%20de%20diseño%20y%20vulnerabilidades.md) — teoría de los principios de Saltzer y Schroeder
- [Clase 9 - Criptografía - Flujo de información y malware](Clase%209%20-%20Criptografía%20-%20Flujo%20de%20información%20y%20malware.md) — teoría de canales encubiertos y control de flujo
- [Práctica 7 - Criptografía - Autenticación](Práctica%207%20-%20Criptografía%20-%20Autenticación.md) — práctica anterior (Guía 7)
- [Práctica 9 - Criptografía - Vulnerabilidades y pentest](Práctica%209%20-%20Criptografía%20-%20Vulnerabilidades%20y%20pentest.md) — práctica siguiente: vulnerabilidades, donde reaparecen mediación completa y *fail-safe defaults*
- [Práctica - Criptografía - Secreto compartido de Shamir](Práctica%20-%20Criptografía%20-%20Secreto%20compartido%20de%20Shamir.md) — usa la misma entropía condicional para probar que con pocas sombras no hay flujo

<!-- notas-relacionadas:fin -->
