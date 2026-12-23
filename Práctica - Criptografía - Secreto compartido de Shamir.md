---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Práctica
Created: 2026-11-05
temas:
  - secreto compartido
  - esquema umbral
  - Shamir
  - interpolación de Lagrange
  - eliminación de Gauss
  - aritmética modular
  - inverso modular
  - entropía del secreto
  - cuerpos finitos
  - esquema con pesos
---
# Práctica - Secreto compartido de Shamir

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Fuente
> Práctica "Clase Shamir simple" (archivado en `Pasados/A4C1/Criptografia_y_Seguridad/practicas/Clase Shamir simple.pdf`) (7 diapositivas, subida el 18/10/2026). Nota armada el 5/11/2026. **Todas las cuentas se verificaron en Python.**

## Resumen

Un **esquema umbral $(t, n)$** reparte un secreto en $n$ partes (sombras) de modo que con **$t$ cualesquiera** se reconstruye y con **menos de $t$ no se obtiene ninguna información**. Shamir lo hace con un polinomio: el secreto es el término independiente y cada sombra es un punto. Se reconstruye por **Lagrange** o resolviendo un sistema por **Gauss**, siempre módulo un primo.

## El esquema

- Polinomio $P(x) = a_0 + a_1 x + \dots + a_{t-1} x^{t-1}$ en $\mathbb{Z}_p$, con **$a_0$ = secreto** y el resto de coeficientes al azar.
- $t$ = grado de $P$ + 1 (hacen falta $t$ puntos para determinar un polinomio de grado $t - 1$).
- Sombra $i$: el punto $(x_i, P(x_i))$ con $x_i \ne 0$.
- Requisito: $t \le n$ y $p$ mayor que el secreto y que $n$. (La diapositiva escribe "$t < n$"; también vale $t = n$.)

> [!tip] Por qué $t - 1$ sombras no dicen nada
> Para cada valor posible del secreto existe exactamente un polinomio de grado $t - 1$ que pasa por esas $t - 1$ sombras y por $(0, \text{secreto})$. Todos los secretos son igual de probables.

## Ejemplo: reparto $(3, n)$ en $\mathbb{Z}_{11}$

$$P(x) = 7 + 2x + 5x^2 \pmod{11} \qquad \text{secreto } a_0 = 7$$

| $x$ | $7 + 2x + 5x^2$ | mod 11 | Sombra |
|---|---|---|---|
| 1 | 14 | 3 | (1, 3) |
| 2 | 31 | 9 | (2, 9) |
| 3 | 58 | 3 | (3, 3) |
| 4 | 95 | 7 | (4, 7) |
| 5 | 142 | 10 | (5, 10) |

**Sombras recibidas:** $(1, 3)$, $(5, 10)$, $(2, 9)$.

## Reconstrucción con Lagrange

$$P(x) = \sum_{i=1}^{k} L_i(x)\, y_i \qquad L_i(x) = \prod_{j \ne i} \frac{x - x_j}{x_i - x_j}$$

Inversos que hacen falta en $\mathbb{Z}_{11}$: $4^{-1} = 3$, $8^{-1} = 7$ (porque $4 \cdot 3 = 12 \equiv 1$ y $8 \cdot 7 = 56 \equiv 1$).

$$L_1 = \frac{(x-5)(x-2)}{(1-5)(1-2)} = \frac{x^2 - 7x + 10}{4} \equiv (x^2 + 4x + 10) \cdot 3 = 3x^2 + x + 8$$

$$L_2 = \frac{(x-1)(x-2)}{(5-1)(5-2)} = \frac{x^2 - 3x + 2}{12} \equiv (x^2 + 8x + 2) \cdot 1 = x^2 + 8x + 2$$

$$L_3 = \frac{(x-1)(x-5)}{(2-1)(2-5)} = \frac{x^2 - 6x + 5}{-3} \equiv (x^2 + 5x + 5) \cdot 7 = 7x^2 + 2x + 2$$

(Denominadores mod 11: $(-4)(-1) = 4$; $4 \cdot 3 = 12 \equiv 1$; $1 \cdot (-3) \equiv 8$.)

$$P(x) = 3 L_1 + 10 L_2 + 9 L_3 = (9x^2 + 3x + 2) + (10x^2 + 3x + 9) + (8x^2 + 7x + 7) = 27x^2 + 13x + 18 \equiv \mathbf{5x^2 + 2x + 7}$$

> [!tip] Atajo: solo el secreto
> Si solo piden $a_0$, alcanza con $P(0) = \sum_i y_i L_i(0)$. Acá $L_1(0) = 8$, $L_2(0) = 2$, $L_3(0) = 2$ → $3 \cdot 8 + 10 \cdot 2 + 9 \cdot 2 = 62 \equiv \mathbf{7}$.

## Reconstrucción con Gauss

Cada sombra da una ecuación en $a_0, a_1, a_2$ (con $5^2 = 25 \equiv 3$):

$$\begin{cases} a_0 + a_1 + a_2 = 3 \\ a_0 + 5a_1 + 3a_2 = 10 \\ a_0 + 2a_1 + 4a_2 = 9 \end{cases}$$

| Paso | Matriz aumentada (mod 11) |
|---|---|
| Inicial | $[1\ 1\ 1 \mid 3]$, $[1\ 5\ 3 \mid 10]$, $[1\ 2\ 4 \mid 9]$ |
| $F_2 - F_1$, $F_3 - F_1$ | $[1\ 1\ 1 \mid 3]$, $[0\ 4\ 2 \mid 7]$, $[0\ 1\ 3 \mid 6]$ |
| $F_2 \cdot 4^{-1} = F_2 \cdot 3$ | $[0\ 1\ 6 \mid 10]$ |
| $F_1 - F_2$, $F_3 - F_2$ | $[1\ 0\ 6 \mid 4]$, $[0\ 1\ 6 \mid 10]$, $[0\ 0\ 8 \mid 7]$ |
| $F_3 \cdot 8^{-1} = F_3 \cdot 7$ | $[0\ 0\ 1 \mid 5]$ |

Sustitución hacia atrás:
- $a_2 = 5$
- $a_1 + 6 \cdot 5 = 10$ → $a_1 + 8 = 10$ → $a_1 = 2$
- $a_0 + 2 \cdot 2 + 4 \cdot 5 = 9$ → $a_0 + 24 \equiv a_0 + 2 = 9$ → $a_0 = 7$

$$P(x) = 7 + 2x + 5x^2 \quad \checkmark$$

## Grado 3 con la calculadora: $(4, 5)$ en $\mathbb{Z}_7$

Esquema (4,5) en ℤ₇. Se juntan las sombras $(1,2)\ (2,2)\ (3,3)\ (5,0)$. Hallar el secreto.

**Inversos en ℤ₇**: $1^{-1}=1,\ 2^{-1}=4,\ 3^{-1}=5,\ 4^{-1}=2,\ 5^{-1}=3,\ 6^{-1}=6$.

**Sistema** con $f(x)=a_0+a_1x+a_2x^2+a_3x^3$:

$$\begin{cases} a_0+a_1+a_2+a_3=2\\ a_0+2a_1+4a_2+8a_3=2\\ a_0+3a_1+9a_2+27a_3=3\\ a_0+5a_1+25a_2+125a_3=0\end{cases}$$

**Con la calculadora (en ℚ):** $a_0=5,\ a_1=-\tfrac{31}{6},\ a_2=\tfrac{5}{2},\ a_3=-\tfrac{1}{3}$. Pasar a ℤ₇:

| Coef. | En ℚ | Cuenta en ℤ₇ | Resultado |
|---|---|---|---|
| $a_0$ | 5 | — | **5** |
| $a_1$ | $-31/6$ | $-31 \cdot 6^{-1} = -31 \cdot 6 = -186 \equiv 3$ | **3** |
| $a_2$ | $5/2$ | $5 \cdot 2^{-1} = 5 \cdot 4 = 20 \equiv 6$ | **6** |
| $a_3$ | $-1/3$ | $-1 \cdot 3^{-1} = -5 \equiv 2$ | **2** |

$f(x) = 5 + 3x + 6x^2 + 2x^3$, **secreto $S = f(0) = 5$**. Verificación con la sombra que no se usó: $f(4) = 5+12+96+128 = 241 \equiv 3$, y la quinta sombra era $(4,3)$ ✓. Verificado con script: los 5 subconjuntos de 4 sombras dan el mismo polinomio.

> [!tip] Por qué el truco de la calculadora es válido
> La solución en ℚ cumple las 4 ecuaciones con enteros; reducir mod 7 respeta sumas y productos, así que sirve **siempre que ningún denominador sea múltiplo de 7**. Los denominadores salen de las diferencias $x_i - x_j$, que con $x \in \{1,\dots,5\}$ nunca son múltiplo de 7. Si aparece un denominador divisible por 7, el truco no aplica: resolvé con Gauss directamente en ℤ₇.

## Esquemas resueltos para practicar

En todos, el polinomio pasa por todas las sombras y cada subconjunto del tamaño del umbral devuelve el mismo secreto (verificado).

| Datos | Polinomio | Secreto |
|---|---|---|
| (3,5) en ℤ₇: (1,2) (2,2) (3,3) (4,5) (5,1) | $f(x) = 3 + 2x + 4x^2$ | **3** |
| (3,4) en ℤ₇: (1,6) (2,1) (3,0) (4,3) | $f(x) = 1 + 3x + 2x^2$ | **1** |
| (3,3) en ℤ₁₁: (1,2) (2,5) (3,5) | $f(x) = 7 + 2x + 4x^2$ | **7** |
| (3,4) en ℤ₇: (1,4) (2,1) (3,1) (5,3) | $f(x) = 3 + 3x + 5x^2$ | **3** |
| (3,4) sobre $\mathbb{F}_{2^3}$, $p(x)=x^3+x+1$ | $f(t) = (\alpha^2+1) + \alpha\, t + \alpha^2 t^2$ | $\boldsymbol{\alpha^2+1}$ |

**A mano con Gauss**, sombras $(1,2)\ (2,5)\ (3,5)$ en $\mathbb{Z}_{11}$: $a_0+a_1+a_2=2$, $a_0+2a_1+4a_2=5$, $a_0+3a_1+9a_2=5$. Restando: $a_1+3a_2=3$ y $a_1+5a_2=0$, así que $2a_2 \equiv -3 \equiv 8$ y $a_2=4$. Después $a_1 = 3-12 \equiv 2$ y $a_0 = 2-2-4 \equiv 7$. Verificación: $f(3)=7+6+36=49 \equiv 5$ ✓.

### Shamir sobre otros cuerpos finitos

Lagrange solo necesita sumar, multiplicar y **dividir** (inversos de $x_i - x_j$). Eso existe en **cualquier cuerpo finito**, no solo en $\mathbb{Z}_p$. $\mathbb{F}_2[x]/(x^3+x+1)$ es cuerpo porque $x^3+x+1$ es irreducible en $\mathbb{F}_2$. Ventaja práctica: con $\mathbb{F}_{2^8}$ cada byte es un elemento y la suma es XOR.

### Shamir y entropía

Si $S$ es uniforme en ℤ₇, $H(S) = \log_2 7 = 2{,}81$ bits. Con 2 sombras, para cada valor posible de $S$ hay exactamente un polinomio de grado 2 que pasa por esos 2 puntos y ese $f(0)$: $H(S \mid 2 \text{ sombras}) = H(S)$, no hay flujo. Con 3, $H(S \mid 3 \text{ sombras}) = 0$: se conoce todo.

## Ejercicios de la Guía 6

**Ejercicio 14.** Cuatro personas en una habitación, **una es un agente extranjero**. A las otras tres se les dieron sus pares de un esquema de Shamir en el que **cualquier par** de personas determina el secreto. Pares (mod 11): $A(1,4)$, $B(3,7)$, $C(5,1)$, $D(7,2)$. ¿Quién es el agente y cuál es el mensaje?

Cualquier par alcanza → umbral 2 → polinomio de grado 1, una **recta** $f(x) = ax + s$. Las tres sombras legítimas están sobre la misma recta; la del espía, no. Con $A$ y $B$:

$$a = \frac{7 - 4}{3 - 1} = \frac{3}{2} \equiv 3 \cdot 6 = 18 \equiv 7 \pmod{11} \qquad\qquad s = 4 - 7 \cdot 1 \equiv 8$$

$f(x) = 7x + 8$. Chequeo: $f(5) = 43 \equiv 10 \neq 1$ → $C$ **no** está en la recta; $f(7) = 57 \equiv 2$ ✓ → $D$ sí. **$C$ es el agente**, y el mensaje es $f(0) = \mathbf{8}$.

**Ejercicio 15.** Un cuartel con un general, dos coroneles y cinco suboficiales. El misil se lanza si lo decide **el general**, o **los dos coroneles**, o **los cinco suboficiales**, o **un coronel y tres suboficiales**. *Pista: una persona puede tener más de un par de claves.*

Dos formas de armarlo:

- **Por composición** (la de la solución): cuatro caminos independientes al secreto. El general lo recibe directo; los coroneles, un $(2,2)$; los suboficiales, un $(5,5)$; y el cuarto camino se parte en dos mitades con un $(2,2)$: una mitad va a los coroneles con un $(1,2)$ (cada coronel la tiene entera) y la otra a los suboficiales con un $(3,5)$.
- **Por pesos** (la idea de la clase: "al de más jerarquía le doy más claves"): un solo Shamir con umbral **10** y 30 sombras — **10 al general, 5 a cada coronel, 2 a cada suboficial**. General: 10 ✓. Dos coroneles: 10 ✓. Cinco suboficiales: 10 ✓. Un coronel y tres suboficiales: 11 ✓. Y los que **no** tienen que poder: un coronel y dos suboficiales suman 9 ✗; cuatro suboficiales, 8 ✗; un coronel solo, 5 ✗.

> [!success] Verificado
> Revisé los $2^8 = 256$ subconjuntos de personas: el esquema por pesos autoriza **exactamente** a los que autoriza la consigna.

## Preguntas de repaso

1. ¿Qué grado tiene el polinomio de un esquema $(4, 10)$?
2. Con las sombras $(3, 3)$, $(4, 7)$ y $(5, 10)$, recuperá el secreto. (Respuesta: 7.)
3. ¿Por qué hay que trabajar módulo un primo y no en los enteros?
4. ¿Qué pasa si alguien entrega una sombra falsa?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Protocolos](Clase%205%20-%20Criptograf%C3%ADa%20-%20Protocolos.md) — teórica de la clase 5, donde se presenta el secreto compartido de Shamir.
- [Práctica 8 - Principios de diseño y flujo de información](Práctica%208%20-%20Criptografía%20-%20Principios%20de%20diseño%20y%20flujo%20de%20información.md) — la entropía condicional que se usa para mostrar que con menos sombras no hay flujo

<!-- notas-relacionadas:fin -->
