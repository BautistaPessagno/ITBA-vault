---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[MNA.base|MNA]]"
Cuatrimestre: "1C"
Año: 2026
temas:
  - Números complejos
  - Vectores, matrices y determinantes
  - Espacios vectoriales y euclidianos
  - Transformaciones lineales
  - Autovalores y diagonalización
  - PLU, QR y SVD
  - Cuadrados mínimos
  - Series y transformada de Fourier
  - Ecuación del calor por diferencias finitas
---
# Materia - MNA

[Materias.base](Categories/Materias.base) · [Todas las notas de la materia](Categories/MNA.base)

Métodos Numéricos: álgebra lineal pensada para calcular. La primera mitad va de vectores y matrices a las factorizaciones (PLU, QR, SVD) y cuadrados mínimos. La segunda usa esas herramientas para aproximar funciones con Fourier y resolver ecuaciones diferenciales.

**Ir a:** [Resumen](#Resumen%20por%20tema) · [Índice](#Índice%20de%20temas) · [Cheatsheet](MNA%20-%20Cheatsheet%20de%20factorizaciones%20y%20scripts.md) · [Recetas](Resumen%20MNA.md#Recetas) · [Ejercicios resueltos](Resumen%20MNA.md#Ejercicios%20resueltos) · [Qué usar según el problema](#Qué%20usar%20según%20el%20problema)

## Resumen por tema

### 1. Complejos, vectores y matrices

- La forma polar $z = |z|e^{i\theta}$ simplifica potencias y raíces.
- El **rango** es la cantidad de filas o columnas LI. $\det(A) \neq 0$ equivale a rango completo.

### 2. Espacios vectoriales y euclidianos

- Una **base** es un conjunto LI que genera el espacio; la **dimensión** es su tamaño.
- Con producto interno hay normas, ángulos y proyecciones. **Gram-Schmidt** convierte una base en ortonormal.

### 3. Transformaciones lineales

- $\dim V = \dim N(T) + \dim R(T)$. Inyectiva si $N(T) = \{0\}$.
- La columna $j$ de la matriz asociada es $T(v_j)$ escrito en la base de llegada.

### 4. Autovalores y diagonalización

- $Av = \lambda v$. Los autovalores son las raíces de $\det(\lambda I - A)$.
- Es diagonalizable si, para **todos** los autovalores, la multiplicidad geométrica iguala a la algebraica.

### 5. Factorizaciones y cuadrados mínimos

- **PLU** para resolver sistemas, **QR** para cuadrados mínimos, **SVD** para cualquier matriz.
- Un sistema sin solución se aproxima minimizando $\|Ax-b\|$: $A^\top Ax = A^\top b$.

### 6. Fourier

- La serie escribe una función periódica como suma de senos y cosenos; cada coeficiente es una proyección.
- En un salto converge al **promedio** de los límites laterales.

### 7. Ecuaciones diferenciales

- Se cambian derivadas por diferencias y queda un sistema lineal con matriz tridiagonal.
- El esquema implícito es siempre estable; el explícito, sólo con $r \leq \frac12$.

## Índice de temas

| Tema | Teoría | Receta |
|---|---|---|
| Números complejos | [Teoría](Resumen%20MNA.md#Números%20complejos%20*%28Unidad%20I%29*) | |
| Vectores | [Teoría](Resumen%20MNA.md#Vectores%20en%20Kⁿ%20*%28Clase%2012/03%29*) | |
| Matrices y determinantes | [Matrices](Resumen%20MNA.md#Matrices%20*%28Clases%2012/03%20y%2019/03%29*), [Determinantes](Resumen%20MNA.md#Determinantes%20*%28Clase%2019/03%29*) | |
| Espacios vectoriales | [Teoría](Resumen%20MNA.md#Espacios%20vectoriales%20generales%20*%28Clase%2026/03%29*) | [Coordenadas](Resumen%20MNA.md#Coordenadas%20en%20$P_n$%20y%20$\mathbb{R}^{n\times%20m}$) |
| Espacios euclidianos | [Teoría](Resumen%20MNA.md#Espacios%20euclidianos%20*%28Clase%2009/04%29*), [Gram-Schmidt](Resumen%20MNA.md#Gram-Schmidt%20y%20BON%20*%28Clase%2009/04%29*) | |
| Transformaciones lineales | [Teoría](Resumen%20MNA.md#Transformaciones%20lineales%20*%28Clase%2016/04%29*), [matriz asociada](Resumen%20MNA.md#Coordenadas%20y%20matriz%20asociada%20*%28Clase%2023/04%29*) | [Núcleo e imagen](Resumen%20MNA.md#TL%20en%20$\mathbb{R}^3$%20—%20Receta), [cambio de base](Resumen%20MNA.md#Cambio%20de%20base%20$M%28T%29_{B_V%20B_W}$%20—%20Receta) |
| Diagonalización | [Teoría](Resumen%20MNA.md#Autovalores%20y%20diagonalización%20*%28Clases%2023/04%20y%2030/04%29*) | [Con parámetro](Resumen%20MNA.md#Diagonalización%20con%20parámetro%20$k$%20—%20Receta) |
| PLU | [Teoría](Resumen%20MNA.md#Factorización%20LU%20/%20PLU%20*%28Clase%2007/05%29*) | [Receta](Resumen%20MNA.md#PLU%20—%20Receta) |
| QR | [Teoría](Resumen%20MNA.md#Factorización%20QR%20*%28Clase%2007/05%29*) | [Receta](Resumen%20MNA.md#QR%20—%20Receta) |
| SVD | [Teoría](Resumen%20MNA.md#SVD%20*%28Clase%2014/05%29*) | [Receta](Resumen%20MNA.md#SVD%20de%20una%20matriz%20$2\times%202$%20—%20Receta) |
| Cuadrados mínimos | [Teoría](Resumen%20MNA.md#Cuadrados%20mínimos%20y%20pseudoinversa%20*%28Clase%2014/05%29*) | [Vía QR](Resumen%20MNA.md#Cuadrados%20mínimos%20via%20QR%20—%20Receta) |
| Series de Fourier | [Teoría y receta](MNA%20-%20Fourier%20y%20diferencias%20finitas.md#Serie%20trigonométrica%20de%20Fourier) | [Convergencia](MNA%20-%20Fourier%20y%20diferencias%20finitas.md#Convergencia) |
| Transformada de Fourier | [Teoría y tabla](MNA%20-%20Fourier%20y%20diferencias%20finitas.md#Transformada%20de%20Fourier) | |
| Ecuación del calor | [Esquemas](MNA%20-%20Fourier%20y%20diferencias%20finitas.md#Ecuación%20del%20calor%20por%20diferencias%20finitas) | [Bordes](MNA%20-%20Fourier%20y%20diferencias%20finitas.md#Condiciones%20de%20borde) |

## Qué usar según el problema

| Si te piden… | Está en |
|---|---|
| Núcleo, imagen o clasificar una transformación | [TL, receta](Resumen%20MNA.md#TL%20en%20$\mathbb{R}^3$%20—%20Receta) |
| Para qué $k$ es diagonalizable | [Diagonalización con parámetro](Resumen%20MNA.md#Diagonalización%20con%20parámetro%20$k$%20—%20Receta) |
| La matriz en otra base | [Cambio de base](Resumen%20MNA.md#Cambio%20de%20base%20$M%28T%29_{B_V%20B_W}$%20—%20Receta) |
| Elegir una factorización | [Cheatsheet](MNA%20-%20Cheatsheet%20de%20factorizaciones%20y%20scripts.md#Qué%20factorización%20usar) |
| Ajustar una curva a datos | [Cuadrados mínimos vía QR](Resumen%20MNA.md#Cuadrados%20mínimos%20via%20QR%20—%20Receta) |
| A qué converge una serie en un punto | [Convergencia](MNA%20-%20Fourier%20y%20diferencias%20finitas.md#Convergencia) |
| Plantear el esquema implícito con 4 nodos | [Ejemplo resuelto](MNA%20-%20Fourier%20y%20diferencias%20finitas.md#Ejemplo:%204%20nodos%20internos,%20esquema%20implícito) |
| Verificar una cuenta | [Scripts](MNA%20-%20Cheatsheet%20de%20factorizaciones%20y%20scripts.md#Scripts%20para%20verificar) |
| Revisar antes de entregar | [Errores comunes](Resumen%20MNA.md#Errores%20comunes) |

## Material archivado

En el Kingston, carpeta `ITBA/Pasados/A3C2/MNA/`: teóricas, prácticas, exámenes y mis recetas a mano (`MNA - Recetas.pdf`). La guía de estudio del final está en `notas-parciales/`.
