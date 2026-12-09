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
---
# Práctica - Secreto compartido de Shamir

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Fuente
> [Práctica "Clase Shamir simple"](%5FMaterial/criptografia_%26_seguridad/practicas/Clase%20Shamir%20simple.pdf) (7 diapositivas, subida el 18/10/2026). Nota armada el 5/11/2026. **Todas las cuentas se verificaron en Python.** Según la [Guía del 2P](Cripto%20-%202P%20-%20Gu%C3%ADa%20de%20estudio%20y%20parciales.md), Shamir entra este cuatrimestre (confirmar en la consulta del 12/11).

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

> [!tip] Atajo de parcial: solo el secreto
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

## Preguntas de repaso

1. ¿Qué grado tiene el polinomio de un esquema $(4, 10)$?
2. Con las sombras $(3, 3)$, $(4, 7)$ y $(5, 10)$, recuperá el secreto. (Respuesta: 7.)
3. ¿Por qué hay que trabajar módulo un primo y no en los enteros?
4. ¿Qué pasa si alguien entrega una sombra falsa?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Mega resumen del 2P](Cripto%20-%20Mega%20Resumen%20Segundo%20Parcial.md) — §9 tiene Shamir con el ejercicio tipo parcial (recta mod 11).
- [Guía de estudio del 2P](Cripto%20-%202P%20-%20Gu%C3%ADa%20de%20estudio%20y%20parciales.md) — recomienda hacer esta práctica antes del ejercicio 14 de la ruta rápida.
- [Protocolos](Clase%205%20-%20Criptograf%C3%ADa%20-%20Protocolos.md) — teórica de la clase 5, donde aparece el secreto compartido de Shamir.

<!-- notas-relacionadas:fin -->
