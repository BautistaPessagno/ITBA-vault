---
categories:
  - "[[ITBA.base|ITBA]]"
Tags:
  - hidrolisis
Created: 2026-05-0111:11
Materia: "[[Quimica.base|Quimica]]"
temas:
  - Hidrólisis
  - Ácidos y bases
  - pH de sales
  - Grado de hidrólisis
---
# Hidrólisis

Las sales puede actuar como ácidos o bases
![](Attachments/Pasted%20image%2020260501111339.png)
las sales estan formadas por un ion positivo que es el acido conjugado de una base y por el negativo que es la base conjugada
la reaccion se llama **HIDROLISIS**

## Sales que no hidrolizan
![](Attachments/Pasted%20image%2020260501111717.png)

los conjugados de los fuertes no puede volver para atras (no puede hacer hidrolisis) 
## Hidrolisis: reacción de aniones
![](Attachments/Pasted%20image%2020260501112152.png)
las dos especies deben coexistir siempre que se pueda 
![](Attachments/Pasted%20image%2020260501112400.png)
## Constante de Hidrolisis basica $K_{h,b}$
![](Attachments/Pasted%20image%2020260501112701.png)
![](Attachments/Pasted%20image%2020260501112850.png)
![](Attachments/Pasted%20image%2020260501112903.png)
Kw es la constante del agua

### Calculo de pH
![](Attachments/Pasted%20image%2020260501112937.png)
un lado se resta e otro se suma
![](Attachments/Pasted%20image%2020260501113016.png)
![](Attachments/Pasted%20image%2020260501113520.png)
tiene sentido que el pH > 7 ya que se esta hablando de una base

## Hidrolisis: reaccion de cationes

![](Attachments/Pasted%20image%2020260501113635.png)
![](Attachments/Pasted%20image%2020260501113743.png)
## constante de hidrolisis acida $K_{h,a}$
![](Attachments/Pasted%20image%2020260501113852.png)
### Calculo de pH
![](Attachments/Pasted%20image%2020260501113936.png)
![](Attachments/Pasted%20image%2020260501113944.png)

## ambos iones en simultaneo
![](Attachments/Pasted%20image%2020260501114306.png)
![](Attachments/Pasted%20image%2020260501114329.png)

---

## Repaso: ácidos y bases

- **Fuertes:** se disocian **totalmente** (HCl, HBr, HI, HNO₃, H₂SO₄, HClO₄; bases: NaOH, KOH, hidróxidos alcalinos). El pH sale directo de la concentración.
- **Débiles:** se disocian **parcialmente**, con constante $K_a$ (ácido) o $K_b$ (base):
$$HA\rightleftharpoons H^++A^- \quad K_a=\frac{[H^+][A^-]}{[HA]}=\frac{x^2}{C-x}\ \left(\approx\frac{x^2}{C}\ \text{si } x\ll C\right)$$
- $pH=-\log[H_3O^+]$ · $pH+pOH=14$ · $pK_a=-\log K_a$.
- Par conjugado: $\boxed{K_a\cdot K_b=K_w=10^{-14}}$.

---

## Qué ion hidroliza

- **Conjugado de un fuerte → NO hidroliza** (es espectador). Ej.: $Na^+$ (de NaOH), $Cl^-$ (de HCl), $K^+$, $NO_3^-$.
- **Catión de base débil** (ej. $NH_4^+$) → hidroliza dando solución **ácida** ($pH<7$).
- **Anión de ácido débil** (ej. $CH_3COO^-$, $CN^-$, $CO_3^{2-}$, $S^{2-}$) → hidroliza dando solución **básica** ($pH>7$).
- **Sal de fuerte + fuerte** (ej. $NaCl$) → ninguno hidroliza → **neutra** ($pH=7$).
- **Sal de débil + débil** → hidrolizan los dos; el pH lo decide la constante más grande.

---

## Fórmulas

Hidrólisis de un **anión** (básica):
$$A^- + H_2O \rightleftharpoons HA + OH^- \qquad K_{h,b} = \frac{[HA][OH^-]}{[A^-]} = \frac{K_w}{K_a}$$
Hidrólisis de un **catión** (ácida):
$$B^+ + H_2O \rightleftharpoons BOH + H^+ \qquad K_{h,a} = \frac{[BOH][H^+]}{[B^+]} = \frac{K_w}{K_b}$$

Con concentración inicial de sal $C$ y $x$ lo que hidroliza:
$$K_h = \frac{x^2}{C-x} \;\;(\approx \tfrac{x^2}{C}\text{ si } x \ll C)$$
- Anión: $x=[OH^-] \Rightarrow pOH=-\log x \Rightarrow pH = 14 - pOH$.
- Catión: $x=[H^+] \Rightarrow pH=-\log x$.
- **Grado de hidrólisis:** $\alpha = \dfrac{x}{C}$ (fracción de sal hidrolizada; se suele dar en %).

---

## Receta

1. Escribir la disociación total de la sal → identificar qué ion hidroliza.
2. Plantear el equilibrio de hidrólisis de ese ion.
3. Calcular $K_h = K_w/K_{a\,\text{ó}\,b}$ del **conjugado débil**.
4. Resolver $K_h = x^2/(C-x)$, sacar $[H^+]$ ó $[OH^-]$, y de ahí el pH.

---

## Ejercicios resueltos

### Ejemplo 1: pH de sales 0,1 M
**(ii) $NH_4Cl$ 0,1 M** ($K_b$ del $NH_3 = 1{,}8\times10^{-5}$):
$$NH_4^+ + H_2O \rightleftharpoons NH_3 + H_3O^+ \qquad K_{h,a}=\frac{10^{-14}}{1{,}8\times10^{-5}}=5{,}56\times10^{-10}$$
$$5{,}56\times10^{-10}=\frac{x^2}{0{,}1}\Rightarrow x=[H_3O^+]=7{,}5\times10^{-6}\Rightarrow \boxed{pH=5{,}1}\ (\text{ácida, ok})$$
**(iii) $CH_3COONa$ 0,1 M** ($K_a$ del acético $=1{,}8\times10^{-5}$): mismo $K_h=5{,}56\times10^{-10}$, pero ahora $x=[OH^-]=7{,}5\times10^{-6}$ → $\boxed{pH=8{,}9}$ (básica).
**(iv) $NaCl$:** ni $Na^+$ ni $Cl^-$ hidrolizan → $\boxed{pH=7}$.

### Ejemplo 2: Grado de hidrólisis de NaCN 0,2 M
$K_a$(HCN)$=4\times10^{-10}$ → $K_{h,b}=\dfrac{10^{-14}}{4\times10^{-10}}=2{,}5\times10^{-5}$.
$$2{,}5\times10^{-5}=\frac{x^2}{0{,}2}\Rightarrow x=2{,}24\times10^{-3}\Rightarrow \alpha=\frac{x}{0{,}2}=1{,}12\times10^{-2}\Rightarrow \boxed{\alpha \approx 1{,}12\%}$$

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Química)**

- [Equilibrio Quimico](Equilibrio%20Quimico.md) — constante de equilibrio
- [Buffer](Buffer.md) — soluciones reguladoras
- [Curva de Titulacion](Curva%20de%20Titulacion.md) — titulación ácido-base
- [Química - Formulario](Química%20-%20Formulario.md) — constantes y tabla de fórmulas

<!-- notas-relacionadas:fin -->
