---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[TLA.base|TLA]]"
Cuatrimestre: "1C"
Año: 2026
temas:
  - Gramáticas y jerarquía de Chomsky
  - Autómatas finitos y minimización
  - Expresiones y lenguajes regulares
  - Lemas de bombeo
  - Autómatas de pila y formas normales
  - Análisis sintáctico (LL, LR)
  - Análisis semántico
  - Máquinas de Turing y decidibilidad
---
# Materia - TLA

[Materias.base](Categories/Materias.base) · [Todas las notas de la materia](Categories/TLA.base)

Qué problemas puede resolver una máquina, y con cuánta memoria. La materia recorre la jerarquía de Chomsky de abajo hacia arriba: autómatas finitos, autómatas de pila y máquinas de Turing, cada uno con sus gramáticas. En el medio usa esa teoría para construir un compilador: análisis léxico, sintáctico y semántico.

**Ir a:** [Resumen](#Resumen%20por%20tema) · [Índice](#Índice%20de%20temas) · [Definiciones exactas](#Definiciones%20exactas) · [Demostraciones](#Demostraciones) · [Qué usar según el problema](#Qué%20usar%20según%20el%20problema) · [TP](#Trabajo%20práctico)

## Resumen por tema

| Tipo | Lenguajes | Producciones | Máquina |
|---|---|---|---|
| 0 | Recursivamente enumerables | $\alpha\to\beta$ | Máquina de Turing |
| 1 | Sensibles al contexto | $\lvert\alpha\rvert\le\lvert\beta\rvert$ (salvo $S\to\lambda$) | Autómata acotado linealmente |
| 2 | Libres de contexto | $A\to\alpha$ | Autómata de pila |
| 3 | Regulares | $A\to bC \mid b \mid \lambda$ | Autómata finito |

$L_3\subset L_2\subset L_1\subset L_0$, y hay lenguajes que ninguna gramática genera.

### 1. Introducción y gramáticas ([Intro](TLA%20-intro%20resumen.md), [Alfabeto](Alfabeto.md))

- Alfabeto, cadena, $\lambda$, $\Sigma^*$ y $\Sigma^+$. Un lenguaje es un subconjunto de $\Sigma^*$.
- Una definición recursiva tiene **base** y **paso inductivo**, y se prueba con inducción estructural.
- Gramática $G=(N,\Sigma,P,S)$. Una forma sentencial con sólo terminales es una sentencia.

### 2. Autómatas finitos ([AFD](TLA%20-Autómatas%20Finitos%20Determinísticos.md), [AFND](TLA%20-Autómatas%20Finitos%20No%20Determinísticos.md))

- **AFD**: un solo camino por palabra. **AFND** y **AFND-λ**: alcanza con que un camino acepte. Los tres reconocen lo mismo: los regulares.
- Se pasa de AFND a AFD con la **construcción de subconjuntos**, usando la clausura-λ si hace falta.
- **Minimización**: agrupar estados indistinguibles (conjunto cociente). El mínimo es único salvo renombre.

### 3. Lenguajes y expresiones regulares ([Expresiones Regulares](TLA%20-Expresiones%20Regulares.md), [Lenguajes Regulares](TLA%20-Lenguajes%20Regulares.md))

- De autómata a expresión con ecuaciones y el **lema de Arden**; de expresión a autómata por composición.
- Cerrados bajo unión, concatenación, estrella, complemento, intersección, diferencia y reverso.
- El **lema de bombeo** sirve para probar que un lenguaje **no** es regular.

### 4. Libres de contexto ([Autómatas de Pila](TLA%20-Autómatas%20de%20Pila.md), [Formas normales y bombeo](TLA%20-Formas%20Normales%20y%20Lema%20de%20Bombeo%20CFL.md))

- La pila da memoria para contar y aparear. Aceptar por **pila vacía** o por **estado final** es equivalente.
- Los AP **determinísticos son menos poderosos** que los no determinísticos.
- **Chomsky** ($A\to BC \mid t$) y **Greibach** ($A\to t\beta$). GLC y AP son equivalentes.
- No son cerrados bajo intersección ni complemento.

### 5. Análisis sintáctico ([Análisis Sintáctico](TLA%20-Análisis%20Sintáctico.md), [Análisis Ascendente](TLA%20-Análisis%20Ascendente.md))

- **Descendente, LL(1)**: sin recursividad a izquierda, factorizada, con PRIMEROS y SIGUIENTES. Sin backtracking.
- **Ascendente, LR**: desplazar y reducir. Los analizadores van de menos a más potentes: SLR(1), LALR, LR(1).

### 6. Análisis semántico ([Análisis Semántico](TLA%20-Análisis%20Semántico.md))

- Una **DDS** agrega atributos y reglas a la gramática. **Sintetizados** suben de los hijos; **heredados** bajan del padre o los hermanos.
- **S-atribuida** (sólo sintetizados) se evalúa en las reducciones de un LR. **L-atribuida** se evalúa de izquierda a derecha.

### 7. Máquinas de Turing ([Parte 1](TLA%20-Máquina%20de%20Turing.md), [Parte 2](TLA%20-Máquina%20de%20Turing%20%28Parte%202%29.md))

- Cinta infinita, lee, escribe y se mueve. **Recursivamente enumerable**: hay una MT que lo acepta. **Recursivo**: esa MT siempre se detiene.
- El **problema de la parada** no es decidible. **Tratable** es decidible en tiempo polinomial.

## Índice de temas

| Nota | Temas |
|---|---|
| [Introducción](TLA%20-intro%20resumen.md) | Alfabetos, lenguajes, inducción estructural, gramáticas, Chomsky |
| [Autómatas finitos determinísticos](TLA%20-Autómatas%20Finitos%20Determinísticos.md) | $\hat{\delta}$, configuraciones, indistinguibilidad, AFD mínimo |
| [Autómatas finitos no determinísticos](TLA%20-Autómatas%20Finitos%20No%20Determinísticos.md) | Subconjuntos, clausura-λ, equivalencias |
| [Expresiones regulares](TLA%20-Expresiones%20Regulares.md) | Propiedades, Arden, conversiones |
| [Lenguajes regulares](TLA%20-Lenguajes%20Regulares.md) | Gramáticas regulares, lema de bombeo, clausura |
| [Autómatas de pila](TLA%20-Autómatas%20de%20Pila.md) | Modos de aceptación, APD, GLC, ambigüedad |
| [Formas normales y lema de bombeo](TLA%20-Formas%20Normales%20y%20Lema%20de%20Bombeo%20CFL.md) | Chomsky, Greibach, GLC y AP, bombeo para LLC |
| [Análisis sintáctico](TLA%20-Análisis%20Sintáctico.md) | Descenso recursivo, LL(1), introducción a LR, Yacc |
| [Análisis ascendente](TLA%20-Análisis%20Ascendente.md) | LR(0), SLR(1), LR(1), LALR |
| [Análisis semántico](TLA%20-Análisis%20Semántico.md) | DDS, atributos, esquemas de traducción |
| [Máquina de Turing](TLA%20-Máquina%20de%20Turing.md) | Definición, extensiones, autómata acotado linealmente, funciones recursivas |
| [Máquina de Turing, parte 2](TLA%20-Máquina%20de%20Turing%20%28Parte%202%29.md) | Decidibilidad, MT universal, Church-Turing |
| [Práctica paso a paso](TLA%20-Práctica%20%28gramáticas,%20AP,%20MT%20y%20análisis%20sintáctico%29.md) | Un algoritmo por tipo de ejercicio y ejercicios de los TPs |

## Definiciones exactas

Los detalles que más se confunden: qué cadena, qué cota y desde qué $i$.

| Concepto | Forma correcta |
|----------|----------------|
| **Lema bombeo regular (demo)** | AFD con **$N$ estados** ($N$=cte del lema) y cadena $\omega\in L$ con $\lvert \omega\rvert \ge N$ |
| **Lema bombeo LLC (forma)** | $\alpha=rxyzs$: $\lvert xyz\rvert \le P \land \lvert xz\rvert \ge1 \land \forall i\ge0:\ rx^iyz^is\in L$ |
| **Lema bombeo LLC (demo)** | Gramática en **FNC** que genere $L(G)=L-\{\lambda\}$ |
| **$\hat{\delta}$ extendida (AFD)** | $\hat{\delta}:Q\times\Sigma^*\to Q$, $\hat{\delta}(q,\omega)=\delta(\hat{\delta}(q,\omega'),a)$ si $\omega=\omega'a$ |
| **Clausura-$\lambda$ (recursiva)** | $\{q\}$ (base) $\land$ $(p\in\text{claus}(q)\land r\in\delta(p,\lambda)\Rightarrow r\in\text{claus}(q))$ (paso) |
| **Indistinguibilidad orden $k{+}1$** | $\forall a\in\Sigma:\ \delta(p,a)\,E_k\,\delta(q,a)\iff p\,E_{k+1}\,q$ |
| **Lema de Arden** | $X=\alpha X+\beta\iff X=\alpha^*\beta$, con $\lambda\notin L(\alpha)$ |
| **Primeros($A$)** | $\{t\in\Sigma : A\overset{*}{\Rightarrow}t\beta\}\cup\{\lambda : A\overset{*}{\Rightarrow}\lambda\}$ |
| **Siguientes($A$)** | $\{t\in\Sigma : S\overset{*}{\Rightarrow}\alpha A t\beta\}\cup\{\$ : S\overset{*}{\Rightarrow}\alpha A\}$ |
| **Item LR(1)** | $[A\to\alpha_1\cdot\alpha_2,\,t]$ con $\alpha_1,\alpha_2\in(N\cup\Sigma)^*$, $t\in\Sigma\cup\{\$\}$ |
| **LL(1)** | No ambigua + sin recursividad izq. + factorizada izq.; $\text{Prim}(\alpha_i)\cap\text{Prim}(\alpha_j)=\emptyset$ |
| **ACCIÓN = desplazar $t$** | Se mete $t$ de la entrada en la pila **y se consume** el símbolo |
| **ACCIÓN = reducir $A\to\beta$** | Se sacan $\lvert \beta\rvert $ símbolos; con $t$ en el tope se apila $\text{ir}\_A[t,A]=q$ |
| **FNC (genera LLC)** | Sin $\lambda$; producciones $A\to t$ o $A\to BC$ ($A,B,C\in N$, $t\in\Sigma$) |
| **GLC en forma normal** | Existe un AP que reconoce el mismo lenguaje que genera la gramática |
| **Lenguaje aceptado por AFND** | $L=\{\omega : \hat{\delta}(q_0,\omega)\cap F\neq\emptyset\}$ |
| **Gramática ambigua** | Existe **alguna** cadena con dos árboles de derivación distintos |

## Demostraciones

| Teorema | Está en |
|---|---|
| AFD ⇔ AFND | [AFND, teorema](TLA%20-Autómatas%20Finitos%20No%20Determinísticos.md#Teorema%20$L%28D%29%20=%20L%28N%29$) |
| AFD ⇔ AFND-λ | [AFND, equivalencia](TLA%20-Autómatas%20Finitos%20No%20Determinísticos.md#Demostración%20del%20teorema%20de%20equivalencia) |
| El AFD del conjunto cociente es equivalente y mínimo | [AFD mínimo](TLA%20-Autómatas%20Finitos%20Determinísticos.md#Teorema:%20unicidad%20del%20AFD%20mínimo) |
| El complemento de un regular es regular | [Complemento](TLA%20-Lenguajes%20Regulares.md#Complemento%20de%20un%20lenguaje%20regular) |
| La intersección de regulares es regular | [Autómata producto](TLA%20-Lenguajes%20Regulares.md#Intersección%20de%20Lenguajes%20Regulares) |
| Lema de Arden | [Arden](TLA%20-Expresiones%20Regulares.md#Lema%20de%20Arden) |
| Lema de bombeo para regulares | [Demostración](TLA%20-Lenguajes%20Regulares.md#Lema%20de%20Bombeo%20para%20Lenguajes%20Regulares) |
| Pila vacía ⇔ estado final | [Equivalencia entre modos](TLA%20-Autómatas%20de%20Pila.md#Equivalencia%20entre%20modos%20de%20aceptación) |
| Lema de bombeo para LLC | [Demostración](TLA%20-Formas%20Normales%20y%20Lema%20de%20Bombeo%20CFL.md#Demostración%20del%20Lema) |

## Qué usar según el problema

| Si te piden… | Está en |
|---|---|
| Pasar una gramática a Greibach | [Práctica 1](TLA%20-Práctica%20%28gramáticas,%20AP,%20MT%20y%20análisis%20sintáctico%29.md#1.%20Pasar%20una%20gramática%20a%20Forma%20Normal%20de%20Greibach%20%28FNG%29) |
| Probar que un lenguaje no es libre de contexto | [Práctica 2](TLA%20-Práctica%20%28gramáticas,%20AP,%20MT%20y%20análisis%20sintáctico%29.md#2.%20Demostrar%20que%20un%20lenguaje%20NO%20es%20libre%20de%20contexto%20%28Lema%20de%20Bombeo%29) |
| Probar que un lenguaje no es regular | [Lenguajes regulares, cómo se usa](TLA%20-Lenguajes%20Regulares.md#¿Cómo%20se%20usa%20el%20Lema%20de%20Bombeo?) |
| Diseñar un autómata de pila | [Práctica 3](TLA%20-Práctica%20%28gramáticas,%20AP,%20MT%20y%20análisis%20sintáctico%29.md#3.%20Autómata%20de%20Pila%20que%20acepta%20por%20pila%20vacía) |
| Escribir una gramática para un lenguaje | [Práctica 4](TLA%20-Práctica%20%28gramáticas,%20AP,%20MT%20y%20análisis%20sintáctico%29.md#4.%20Escribir%20una%20gramática%20que%20genere%20un%20lenguaje) |
| Diseñar una máquina de Turing | [Práctica 5](TLA%20-Práctica%20%28gramáticas,%20AP,%20MT%20y%20análisis%20sintáctico%29.md#5.%20Máquina%20de%20Turing%20reconocedora) y [6](TLA%20-Práctica%20%28gramáticas,%20AP,%20MT%20y%20análisis%20sintáctico%29.md#6.%20Máquina%20de%20Turing%20calculadora%20%28transductora%29) |
| Armar una tabla LL(1) | [Práctica 7](TLA%20-Práctica%20%28gramáticas,%20AP,%20MT%20y%20análisis%20sintáctico%29.md#7.%20Análisis%20sintáctico%20descendente%20LL%281%29) |
| Armar un grafo LR y resolver conflictos | [Práctica 8](TLA%20-Práctica%20%28gramáticas,%20AP,%20MT%20y%20análisis%20sintáctico%29.md#8.%20Análisis%20sintáctico%20ascendente%20%28LR%20/%20SLR%29) |
| Corregir un autómata que no reconoce $L$ | [Práctica 9](TLA%20-Práctica%20%28gramáticas,%20AP,%20MT%20y%20análisis%20sintáctico%29.md#9.%20Corregir%20un%20autómata%20de%20pila%20o%20completar%20una%20MT) |

## Trabajo práctico

Compilador de **TEL**, un lenguaje compacto que representa programas en C. [Frontend](frontend.md) documenta (en inglés) la etapa hasta el análisis sintáctico, con Flex y Bison: tokens, gramática y AST.

## Material archivado

En el Kingston, carpeta `ITBA/Pasados/A3C2/TLA/`: el material de la cursada y, en `notas-parciales/`, los resúmenes y guías de estudio originales.
