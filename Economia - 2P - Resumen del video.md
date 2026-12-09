---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Economia.base|Economia]]"
Tags:
  - Resumen
  - Parcial
Created: 2026-11-12
Cuatri: "2C"
---
# Economía 2º parcial: resumen acotado (acompaña al video)

Va con el video (14:34, voz rioplatense, subtítulos en el `.srt` del mismo nombre):

![[Economia - 2P - Clase en video.mp4]]
 Todos los números se recalcularon en Python. El caso de la **Heladería Polar** es un ejemplo armado para la clase, no un ejercicio de la guía. Para los parciales resueltos y el banco completo de V/F, ver [Guía de estudio y parciales](Economia%20-%202P%20-%20Gu%C3%ADa%20de%20estudio%20y%20parciales.md) y el [Formulario y Excel](Economia%20-%202P%20-%20Formulario%20y%20Excel.md).

**Capítulos del video (14:34):**

- 0:00 Intro
- 0:38 Valor tiempo del dinero
- 1:24 Tasas
- 2:47 Préstamos: francés y alemán
- 4:09 Comparar formas de pago
- 5:10 Proyectos: qué entra al flujo
- 6:19 Flujo de fondos
- 7:42 VAN
- 8:43 Perfil del VAN y TIR
- 9:36 Recupero e IR
- 10:18 Costos y punto de equilibrio
- 11:25 Caja, resultado y balance
- 12:41 Ronda de V/F
- 14:05 Cierre

**Formato del parcial (martes 17/11):** Ej. 1 V/F justificado · Ej. 2 cálculo financiero · Ej. 3 proyecto con VAN. Se resuelve en Excel.

---

## 1. Valor tiempo del dinero

| Fórmula | Para qué |
|---|---|
| $VF = VP(1+i)^n$ | capitalizar |
| $VP = VF/(1+i)^n$ | descontar (traer a hoy) |
| $a_{\overline{n}\|i} = \dfrac{1-(1+i)^{-n}}{i}$ | factor de renta; $VP = C\cdot a_{\overline{n}\|i}$ |
| $VP = C/i$ | perpetuidad |

**Ejemplo:** $1.000 al 10% → 1.100 → 1.210. Y $1.210 dentro de 2 años valen hoy $1.210/1{,}1^2 = 1.000$.

Regla: **solo se suman montos del mismo momento**. Primero se traen todos a t = 0.

## 2. Tasas

1. La tasa tiene que ser **del mismo período que el pago**.
2. TNA → subperíodo: $i_m = TNA/m$.
3. Efectiva anual: $TEA = (1+i_m)^m - 1$. Al revés: $i_m = (1+TEA)^{1/m} - 1$.
4. Real (Fisher): $1 + r = \dfrac{1+i}{1+\pi}$.

| Ejemplo | Resultado |
|---|---|
| TNA 28% cap. mensual | TEM 2,333% → TEA **31,89%** |
| TNA 30% cap. semestral, cuotas mensuales | TES 15% → TEA 32,25% → TEM **2,3567%** |
| Plazo fijo 40%, inflación 30% | real **7,69%** (no 10%) |

## 3. Préstamos

| | Cuota | Interés | Amortización |
|---|---|---|---|
| **Francés** | $C = P\dfrac{i}{1-(1+i)^{-n}}$, fija | $i \cdot$ saldo anterior | $C - I$ (crece) |
| **Alemán** | $P/n + i\cdot$saldo (baja) | $i \cdot$ saldo anterior | $P/n$ fija |

**Ejemplo (máquina de helado):** P = 12.000, 4 cuotas, i = 5% mensual.

| Cuota | Francés: interés | Francés: amort. | Saldo | Alemán: cuota |
|---|---|---|---|---|
| 1 | 600,00 | 2.784,14 | 9.215,86 | 3.600 |
| 2 | 460,79 | 2.923,35 | 6.292,51 | 3.450 |
| 3 | 314,63 | 3.069,52 | 3.222,99 | 3.300 |
| 4 | 161,15 | 3.222,99 | 0 | 3.150 |

Cuota francesa = **3.384,14**.

- **Saldo después de k cuotas** = VP de las cuotas que faltan, a la tasa del préstamo: $S_2 = 3.384{,}14 \cdot a_{\overline{2}|5\%} = 6.292{,}51$. Es lo que se paga para precancelar o lo que se refinancia. Excel: `=VA(i;n-k;-C)`.
- A la **tasa del préstamo**, francés y alemán valen lo mismo (12.000). Al 8% difieren: francés 11.208,71, alemán 11.226,14.

## 4. Comparar formas de pago

Se descuenta a la **tasa de oportunidad** (lo que rinde tu plata) y, si son pagos, **gana el menor VP**.

**Ejemplo (cámara de frío de $900.000, oportunidad 4% mensual):**
- A: contado con 10% de descuento = **810.000**.
- B: 3 cuotas vencidas de 300.000 → VP = 288.461,54 + 277.366,86 + 266.698,91 = **832.527,31**.
- Conviene **A** (≈ 22.527 menos).

**Refuerzos:** $P = X\,a_{\overline{n}|i} + \sum k X (1+i)^{-t_r}$, y se despeja X. Guía VTD 5: $200 = X[a_{\overline{8}|3\%} + 2v^4 + 2v^8]$ → X = 19,28 (en el trimestre 4 se paga 3X = 57,83).

## 5. Proyecto: qué entra al flujo

| Partida | ¿Entra? |
|---|---|
| Estudio de mercado ya pagado | **No**: hundido |
| Recurso propio que se podría alquilar | **Sí**: costo de oportunidad |
| Ventas que pierde otro producto | **Sí**, restando (canibalización) |
| Fijos de estructura prorrateados | **No**: se pagan igual |
| Intereses del préstamo | **No**: ya están en la tasa |
| Amortización | Solo para el impuesto |
| Flete, instalación | Sí, en la inversión (se amortizan) |
| Capital de trabajo | Sale en t = 0, vuelve al final (la pérdida es deducible) |

### Procedimiento

1. Datos y auxiliares (amortización = (inversión − VRC)/vida contable, valor libro al final, resultado por venta, pérdida de KT).
2. Cuadro de resultados: EBITDA − amortización + resultado venta BU − pérdida KT = resultado antes de IG → impuesto.
3. Flujo: EBITDA − impuesto − inversiones + venta BU + recupero KT.
4. VAN: `=VNA(TREMA;año1:añoN)+año0` (VNA arranca en t = 1).
5. Conclusión escrita.

### Ejemplo resuelto: sucursal de la Heladería Polar (miles de $, IG 30%, TREMA 15%)

Datos: ventas 1.500/año; variables 600; fijos propios 300; local propio que hoy se alquila en 60/año; la sucursal vieja pierde 90/año; gastos centrales prorrateados 80 (no van); estudio de mercado 50 ya pagado (no va). Equipos 1.000, se amortizan en 4 años, horizonte 5, se venden en 200 al final. KT 200, se recupera el 80%.

EBITDA = 1.500 − 600 − 300 − 60 − 90 = **450**.

| | 0 | 1 a 4 (c/u) | 5 |
|---|---|---|---|
| EBITDA | | 450 | 450 |
| − Amortización | | −250 | — |
| + Venta BU (valor libro 0) | | | +200 |
| − Pérdida KT | | | −40 |
| Resultado antes de IG | | 200 | 610 |
| − Impuesto 30% | | −60 | −183 |
| Inversión BU / KT | −1.000 / −200 | | |
| Venta BU + recupero KT | | | +200 +160 |
| **Flujo** | **−1.200** | **390** | **627** |

- VP de los flujos: 339,13 · 294,90 · 256,43 · 222,98 · 311,73.
- **VAN = 225,17 > 0 → se acepta.** TIR = **22,16%** > 15%.
- Si se restara el estudio hundido, el VAN daría 175,17: error.
- Lectura del VAN: recupera la inversión, paga el 15% y deja 225 de excedente en pesos de hoy.

## 6. Otros criterios (mismo ejemplo)

| Criterio | Fórmula | Resultado |
|---|---|---|
| TIR | tasa con VAN = 0 | 22,16% |
| Recupero simple | acumulado −1.200, −810, −420, −30, +360 → $3 + 30/390$ | 3,08 años |
| Recupero descontado | $4 + 86{,}56/311{,}73$ | 4,28 años |
| VAE | $VAN / a_{\overline{5}\|15\%} = 225{,}17/3{,}3522$ | 67,17 por año |
| IR | $1 + VAN/I$ | 1,19 |

**Trampas de la TIR:** varias TIR si el flujo cambia de signo más de una vez; en una desinversión la regla se invierte; entre excluyentes de distinta escala hay que usar la TIR incremental o el VAN (A: −100/+130, TIR 30%, VAN 18,18; B: −1.000/+1.250, TIR 25%, VAN 136,36; B − A rinde 24,4% > 10% → **B**). Con vidas distintas se compara por **VAE**.

**Recupero:** mide liquidez y riesgo, no rentabilidad. Ignora lo que pasa después del recupero.

## 7. Costos y punto de equilibrio

$$MC = p - c_v \qquad Q^* = \frac{CF}{p - c_v}$$

**Ejemplo:** pote a $500, variable $300, fijos $40.000/mes → Q* = 40.000/200 = **200 potes**. Si $c_v$ baja a 250: MC 250 → Q* = **160**.

Cadena correcta: **$c_v$ ↓ → MC ↑ → Q\* ↓** (varias resoluciones del drive la escriben al revés).

**Pseudoequilibrio:** si la contribución cubre los fijos **propios**, se mantiene el producto (los de estructura prorrateados se pagan igual).

## 8. Caja, resultado y balance (V/F)

- **Devengado:** la venta es ingreso al entregar, aunque se cobre después. Utilidad positiva y falta de caja es posible.
- **Amortización:** es gasto, no es salida de caja; solo ahorra impuesto ($t \cdot A$).
- **Dividendos:** no son gasto; bajan el PN.
- **Compra de BU al contado:** activo igual (caja ↓, BU ↑). **Mitad contado y mitad a plazo:** activo ↑ y pasivo ↑ en la mitad del precio.
- $KT = AC - PC$. **Ciclo de caja** = días de inventario + días de cobro − días de pago. Más días = peor.
- Vende a crédito y compra al contado, con ventas en aumento: la caja **baja** en el corto plazo.
- **Apalancamiento:** $ROE = RO + (RO - k_d(1-t))\frac{D}{PN}$. Con RO 11% y deuda al 16%: $16\% \times 0{,}7 = 11{,}2\% > 11\%$ → el ROE baja.

## 9. Ronda de V/F del video

| Afirmación | | Justificación |
|---|---|---|
| La depreciación disminuye el efectivo | F | Cargo contable, sin salida de caja |
| Bajar los costos fijos baja el punto de equilibrio | V | $Q^* = CF/(p - c_v)$ |
| Un endeudamiento bajo siempre es positivo | F | Si $RO > k_d(1-t)$, la deuda sube el ROE |
| Entre excluyentes, el menor recupero nunca falla | F | Ignora valor tiempo y flujos posteriores; se elige por VAN |
| Un estudio ya pagado se resta en el flujo | F | Costo hundido |
| Utilidad positiva con problemas de liquidez | V | Devengado: la caja puede estar en créditos o stock |
| Excluyentes de 7 y 13 años: usar TIR | F | Vidas distintas → VAE |
| A la tasa del préstamo, francés y alemán tienen el mismo VP | V | Ambos valen el monto prestado |

## 10. Método para el día del parcial

1. **Ej. 1:** V o F + una línea con la fórmula o el asiento.
2. **Ej. 2:** convertir la tasa al período del pago → línea de tiempo → cuadro → VP a la tasa correcta (préstamo para saldos, oportunidad para comparar).
3. **Ej. 3:** qué entra → cuadro de resultados (impuesto) → flujo → VAN → conclusión escrita.
