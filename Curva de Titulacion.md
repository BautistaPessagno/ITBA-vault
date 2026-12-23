---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: 2026-05-0116:07
Materia: "[[Quimica.base|Quimica]]"
temas:
  - Titulación
  - Punto de equivalencia
  - Indicadores
  - Curvas ácido-base
---
# Curva de Titulacion
![](Attachments/Pasted%20image%2020260501160816.png)

## Punto de equivalencia
![](Attachments/Pasted%20image%2020260501160952.png)
se va soltando el analito hasta llegar al punto de equivalencia
## El Equipo
![](Attachments/Pasted%20image%2020260501162132.png)

# Titulacion Acido-Base
![](Attachments/Pasted%20image%2020260501162148.png)
**reaccion de neutralizacion**
se las consideras completa (flecha unica ->)
![](Attachments/Pasted%20image%2020260501162419.png)
### Indicadores Acido Base
![](Attachments/Pasted%20image%2020260501162436.png)
![](Attachments/Pasted%20image%2020260501162547.png)

![](Attachments/Pasted%20image%2020260501162814.png)
![](Attachments/Pasted%20image%2020260501163001.png)
se tiene que hacer un estudio teorico del comportamiento de nuestro analito con el cambio del pH -> **Curva de Titulacion**

# Curvas de Titulación
![](Attachments/Pasted%20image%2020260501163234.png)
antes de poner, durante, en el punto de equilibrio y pasandome
la grafica es pH (y) vs moles (o volumen) (x)

## Acido Fuerte titulado con Base fuerte: $HCL \text{ con } NaOH$
![](Attachments/Pasted%20image%2020260501163440.png)
### Durante
![](Attachments/Pasted%20image%2020260501163519.png)
### Punto de equivalencia
![](Attachments/Pasted%20image%2020260501163627.png)
solo hay productos
### Exceso
![](Attachments/Pasted%20image%2020260501163648.png)

### Curva de titulacion
![](Attachments/Pasted%20image%2020260501163708.png)
## Acido Debil titulado con Base Fuerte $CH_3COOH \text{ con } NaOH$
### Antes
![](Attachments/Pasted%20image%2020260501164106.png)
### Durante
![](Attachments/Pasted%20image%2020260501164122.png)
se acaba la base pero sigo teniendo acido
ahora tengo acido debil y base conjugada => se forma un [Buffer](Buffer.md)

![](Attachments/Pasted%20image%2020260501164452.png)
### Punto de equivalencia
![](Attachments/Pasted%20image%2020260501164645.png)
### Curva de Titulación
![](Attachments/Pasted%20image%2020260501164945.png)

## Titulación de un acido débil con una base débil
![](Attachments/Pasted%20image%2020260501171000.png)

---

## Cómo calcular el pH en cada región

| Región | Qué hay en solución | Cómo calcular el pH |
|---|---|---|
| **Antes** (solo analito) | ácido (o base) puro | Equilibrio del ácido/base débil ($K_a$/$K_b$) o disociación total si es fuerte |
| **Durante** (antes del p. eq.) | ácido sin reaccionar + base conjugada formada | **Buffer** → Henderson |
| **Punto de equivalencia** | solo la sal (productos) | **Hidrólisis** de la sal ($K_h$). ¡No da pH=7 si es débil/fuerte! |
| **Exceso** (pasado el p. eq.) | exceso de titulante fuerte | El pH lo fija el fuerte en exceso |

**Forma de las curvas:**
- **Fuerte/fuerte:** p. eq. en **pH = 7**, salto muy grande y vertical.
- **Débil/fuerte** (ác. débil + base fuerte): empieza más arriba, hay **zona buffer plana**, y el p. eq. está en **pH > 7** (la sal hidroliza dando base). En la mitad de la titulación ($V=\tfrac12 V_{eq}$) → $pH = pK_a$.
- **Débil con base débil:** salto poco marcado, difícil de detectar el p. eq.

---

## Receta

1. $n_{\text{ácido}} = n_{\text{base}}$ en el punto de equivalencia → sirve para hallar concentraciones desconocidas.
2. Identificar en qué región estoy (comparar moles agregados vs. moles necesarios).
3. Aplicar el cálculo de pH de esa región (tabla de arriba).
4. Recalcular **concentraciones con el volumen total** (volúmenes aditivos).

---

## Ejercicios resueltos

### Ejemplo 1: CH₃COOH 0,1 M titulado con NaOH 0,1 M, 50 mL
$K_a=1{,}8\times10^{-5}$. Resultados de referencia:
- **a) Antes:** ácido débil puro → $pH=2{,}9$.
- **b) 50% neutralizado:** $C_{HA}=C_{A^-}$ → buffer → $pH=pK_a=4{,}7$.
- **c) Punto de equivalencia:** todo es acetato → hidrólisis básica → $pH=8{,}72$.
- **d) Agregados 100 mL NaOH (exceso):** lo fija el $OH^-$ en exceso → $pH=12{,}52$.

### Ejemplo 2: Ácido débil HA, hallar pH lejos del p. eq.
*"Se titulan 10 mL de HA con NaOH 0,1 M, gastándose 23 mL; en el p. eq. pH=9,27. Hallar el pH al
mezclar 10 mL de ese ácido con 10 mL de NaOH 0,1 M."*

**Paso A — sacar $K_a$ desde el dato del p. eq.:**
En el p. eq.: $n_{HA}=n_{NaOH}=0{,}1\cdot0{,}023=2{,}3\times10^{-3}$ mol, en $V=33$ mL → $[A^-]=0{,}07$ M.
$$pH=9{,}27\Rightarrow pOH=4{,}73\Rightarrow[OH^-]=1{,}9\times10^{-5}$$
$$K_{h,b}=\frac{[OH^-]^2}{C_{A^-}}=\frac{(1{,}9\times10^{-5})^2}{0{,}07}=4{,}95\times10^{-9}$$
**Paso B — la mezcla pedida** (10 mL HA con $n_{HA}=2{,}3\times10^{-3}$ + 10 mL NaOH con $n=10^{-3}$, $V=0{,}02$ L):
$$HA+NaOH\to A^-+H_2O:\quad n_{HA}=1{,}3\times10^{-3},\ n_{A^-}=10^{-3}$$
Queda ácido **y** base conjugada → es un **buffer**. Con
$[A^-]=0{,}05$ M y $[HA]=0{,}065$ M y $K_{h,b}=4{,}95\times10^{-9}$:
$$4{,}95\times10^{-9}=\frac{x(0{,}065+x)}{0{,}05-x}\Rightarrow x=[OH^-]=3{,}8\times10^{-9}\Rightarrow \boxed{pH=5{,}58}$$

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Química)**

- [Buffer](Buffer.md) — zona reguladora de la curva
- [Hidrólisis](Hidrólisis.md) — pH en el punto de equivalencia

<!-- notas-relacionadas:fin -->
