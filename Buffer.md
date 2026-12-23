---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Quimica.base|Quimica]]"
temas:
  - Buffer
  - Solución tampón
  - Ácido-base
---
[Chat Claude](https://claude.ai/share/0169628e-88ba-4b5f-a26b-b75161678ffb)
## Buffer (Solución Tampón)

Un **buffer** o **solución tampón** es una solución acuosa que **resiste cambios bruscos de pH** cuando se le agrega una cantidad moderada de ácido fuerte, base fuerte, o cuando se la diluye.

---

### ¿Cómo está compuesto?

Un buffer está formado por **un par conjugado ácido-base** en cantidades apreciables:

|Tipo de buffer|Componentes|
|---|---|
|**Ácido débil + su base conjugada**|CH₃COOH + CH₃COO⁻ (acetato)|
|**Base débil + su ácido conjugado**|NH₃ + NH₄⁺ (amonio)|

---

### ¿Por qué resiste cambios de pH?

- Si agregas **H⁺** (ácido): la **base conjugada** lo neutraliza → `A⁻ + H⁺ → HA`
- Si agregas **OH⁻** (base): el **ácido débil** lo neutraliza → `HA + OH⁻ → A⁻ + H₂O`

En ambos casos, el pH cambia muy poco porque el sistema "absorbe" el perturbador.

---

### Ecuación de Henderson-Hasselbalch

El pH de un buffer se calcula con:

$$\text{pH} = \text{p}K_a + \log\frac{[\text{A}^-]}{[\text{HA}]}$$

donde [A⁻] es la concentración de la base conjugada y [HA] la del ácido débil.

---

### Capacidad buffer

Un buffer funciona bien cuando la relación [A⁻]/[HA] está entre **0.1 y 10**, lo que corresponde al rango:

$$\text{pH} = \text{p}K_a \pm 1$$

Fuera de ese rango, la capacidad de resistir cambios de pH cae drásticamente.

---

### Ejemplo cotidiano

La sangre humana es un buffer (principalmente el sistema H₂CO₃/HCO₃⁻) que mantiene el pH entre **7.35 y 7.45**. Una desviación mayor es incompatible con la vida.

---

## Receta

1. Identificar el par conjugado y sus moles/concentraciones (¡ojo si hay reacción previa que los genera!).
2. Aplicar $[H_3O^+]=K_a\,\frac{C_{HA}}{C_{A^-}}$ → pH.
3. Si agregan ácido/base fuerte: actualizar moles ($A^-+H^+\to HA$ ó $HA+OH^-\to A^-$) y recalcular.

> [!note] Da igual plantear desde el ácido o desde la base
> Como tenés ácido **y** base conjugada desde el inicio, $K_a$ y $K_{h,b}=K_w/K_a$ llevan al mismo
> resultado. **Conviene usar $K_a$** porque despejás $[H_3O^+]$ directo.

Si se agrega tanto ácido o base que **se agota un componente**, deja de ser un buffer.

---

## Ejercicios resueltos

### Ejemplo 1: Relación para un pH dado
Buffer de pH = 4,65 con ácido acético ($pK_a=-\log(1{,}8\times10^{-5})=4{,}74$):
$$4{,}65=4{,}74+\log\frac{[A^-]}{[HA]}\Rightarrow \log\frac{[A^-]}{[HA]}=-0{,}09\Rightarrow \frac{[HA]}{[A^-]}=\boxed{1{,}24}$$

### Ejemplo 2: pH de una mezcla buffer
0,6 L con 0,3 mol acético y 0,225 mol acetato, $K_a=1{,}8\times10^{-5}$:
$$[H_3O^+]=1{,}8\times10^{-5}\cdot\frac{0{,}3}{0{,}225}=2{,}4\times10^{-5}\Rightarrow \boxed{pH=4{,}62}$$
(El volumen se cancela porque es la **razón** de moles.)

### Ejemplo 3: Poder regulador
Buffer pH=4 ($C_{HA}=C_{A^-}=0{,}1$ M). Agregás 0,01 mol HCl a 1 L:
$$HCl+A^-\to HA+Cl^- \Rightarrow C_{HA}=0{,}11,\ C_{A^-}=0{,}09$$
$$[H_3O^+]=10^{-4}\cdot\tfrac{0{,}11}{0{,}09}=1{,}22\times10^{-4}\Rightarrow pH=3{,}91$$
El buffer pasó de 4 a 3,91 (Δ0,09). Una solución de HCl al mismo pH inicial habría pasado a **pH=2** (Δ2,0). **El buffer resistió.**

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Química)**

- [Hidrólisis](Hidrólisis.md) — equilibrio ácido-base
- [Curva de Titulacion](Curva%20de%20Titulacion.md) — zona buffer en la curva
- [Equilibrio Quimico](Equilibrio%20Quimico.md) — constante de equilibrio

<!-- notas-relacionadas:fin -->
