---
categories:
  - "[[ITBA.base|ITBA]]"
Tags:
  - cheatsheet
Materia: "[[MNA.base|MNA]]"
temas:
  - Cheatsheet
  - PLU
  - QR
  - SVD
  - Diagonalización
  - Sistemas lineales
  - Scripts de Python
---
# MNA - Cheatsheet de factorizaciones y scripts

[MNA](Categories/MNA.base)

## Qué factorización usar

| Factorización | Existe para | Forma | Sirve para |
|---|---|---|---|
| [PLU](Resumen%20MNA.md#PLU%20—%20Receta) | cuadradas; $P$ si aparece un pivote 0 | $PA = LU$ | resolver $Ax=b$ con varios $b$, determinante |
| [QR](Resumen%20MNA.md#QR%20—%20Receta) | columnas LI | $A = QR$, $Q^\top Q = I$ | cuadrados mínimos, bases ortonormales |
| [Diagonalización](Resumen%20MNA.md#Diagonalización%20con%20parámetro%20$k$%20—%20Receta) | cuadradas con $n$ autovectores LI | $A = PDP^{-1}$ | potencias $A^k$ |
| [SVD](Resumen%20MNA.md#SVD%20de%20una%20matriz%20$2\times%202$%20—%20Receta) | **cualquiera** | $A = USV^\top$ | rango, normas, pseudoinversa |

## Resolver $Ax = b$ con cada una

| Con | Pasos |
|---|---|
| PLU | $Ly = Pb$ hacia adelante, después $Ux = y$ hacia atrás |
| QR | $Rx = Q^\top b$ hacia atrás |
| SVD | $x = A^+b$, con $A^+ = VS^+U^\top$ |
| Ecuaciones normales | $A^\top Ax = A^\top b$ |

## Datos rápidos

- $\dim V = \dim N(T) + \dim R(T)$.
- $T: V \to V$ es biyectiva si y sólo si $\det(A) \neq 0$.
- $n$ autovalores **distintos** alcanzan para diagonalizar. Si hay repetidos, comparar multiplicidad geométrica y algebraica.
- $\text{tr}(A) = \sum\lambda_i$ y $\det(A) = \prod\lambda_i$: sirven para revisar la cuenta.
- $\sigma_i = \sqrt{\lambda_i(A^\top A)}$. El rango es la cantidad de $\sigma_i \neq 0$ y $\|A\|_2 = \sigma_1$.
- Una matriz real simétrica siempre se diagonaliza con una base ortonormal.

## Scripts para verificar

Están en `~/Desktop/proyectos_itba/casio-mna/V2/`. Corren en la calculadora y también en la Mac con `python3 V2/QR.py`.

| Script | Resuelve | Editar antes de correr |
|---|---|---|
| `TL.py` | núcleo, imagen, $T(v)=b$, matriz $M_{B_1B_2}$, clasificación | nada |
| `PARAMAB.py` | $\det(M - \lambda I)$ con parámetros $a$ y $b$ | `M(a, b)` |
| `EIG.py` | autovalores de una $3\times3$, multiplicidades, $P$ y $D$ | nada |
| `PLU.py` | $PA = LU$ paso a paso | nada |
| `QR.py` | QR y cuadrados mínimos | nada |
| `SVD.py` | SVD completa y pseudoinversa | nada |
| `FOURIER.py` | $a_0$, $a_n$, $b_n$, $c_n$ y valor de convergencia | `f(t)`, `t0`, `T` |
| `FT.py` | transformada evaluada en un $\omega$ | `f(t)`, `t0`, `t1` |
| `HEAT.py` | matriz del esquema implícito y un paso | `u0(x)` |
| `EDO.py` | problema de contorno $u''+pu'+qu=f$ | `p`, `q`, `f(t)` |

`HEAT.py` discretiza Neumann con nodo fantasma, distinto de la receta: ver [condiciones de borde](MNA%20-%20Fourier%20y%20diferencias%20finitas.md#Condiciones%20de%20borde).

---

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (MNA)**

- [Resumen MNA](Resumen%20MNA.md) — teoría, recetas y ejercicios de cada factorización
- [MNA - Fourier y diferencias finitas](MNA%20-%20Fourier%20y%20diferencias%20finitas.md) — series, transformada y ecuación del calor
- [Casio fx-9750GIII - Scripts de calculadora](Casio%20fx-9750GIII%20-%20Scripts%20de%20calculadora.md) — cómo cargar scripts en la calculadora

<!-- notas-relacionadas:fin -->
