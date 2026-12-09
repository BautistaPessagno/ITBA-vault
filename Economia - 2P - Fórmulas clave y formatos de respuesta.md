---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Economia.base|Economia]]"
Tags:
  - Resumen
  - Parcial
Created: 2026-11-17
Cuatri: "2C"
temas:
  - formulario
  - formato de entrega
  - sistemas de amortización
  - evaluación de proyectos
  - Excel financiero
---
# Segundo parcial de Economía: fórmulas clave y formatos de respuesta

[Economía](Categories/Economia.base) · Va con [Formulario y Excel](Economia%20-%202P%20-%20Formulario%20y%20Excel.md) y [Guía de estudio y parciales](Economia%20-%202P%20-%20Gu%C3%ADa%20de%20estudio%20y%20parciales.md) · Excel: [Attachments/Economia - 2P - Todas las fórmulas.xlsx](Attachments/Economia%20-%202P%20-%20Todas%20las%20f%C3%B3rmulas.xlsx)

> [!info] Qué es esta nota
> Las fórmulas que más salen (Excel en español y en inglés) y, para cada tipo de ejercicio de la guía y de los parciales, **cómo armar la respuesta en el Excel de entrega**: qué tabla va, en qué orden y con qué fórmula en cada celda. El formato es el de la plantilla del 1C2026 (`EPI P2 C1 2026.xlsx`); la resolución del 1C2025 usa las mismas tablas. Los números de ejemplo están verificados (parciales recalculados en Python y en el Excel; guía en la §5 de la Guía de estudio).

## 0. Cómo se entrega

- Archivo `.xlsm` que se baja y se sube por Campus. Una hoja por ejercicio: **P1** (V/F), **P2** (financiero), **P3** (proyecto).
- En cada hoja: `A1` = **APELLIDO Y NOMBRE:**, `A2` = **LEGAJO N°**.
- Todo número sale de una fórmula que apunta a la celda del dato. Nada tipeado a mano en los resultados.
- **Español o inglés**: en toda la nota cada fórmula va primero en español y abajo (o entre paréntesis) en inglés. En inglés los nombres cambian y el separador de argumentos es `,` en vez de `;`. Ojo: el separador lo decide la **configuración regional**, no el idioma; si tu Excel en inglés usa coma decimal, vas a tener que usar `;` igual. Si pegás una fórmula y Excel dice que hay un error, probá cambiando el separador. Las fórmulas que ya vienen en un archivo se traducen solas al abrirlo; esto importa solo cuando las tipeás.

| Para | Español | Inglés |
|---|---|---|
| Valor presente / futuro | `VA` · `VF` | `PV` · `FV` |
| Cuota fija (francés) | `PAGO` | `PMT` |
| Interés / amortización de la cuota *k* | `PAGOINT` · `PAGOPRIN` | `IPMT` · `PPMT` |
| Interés / capital acumulado entre cuotas | `PAGO.INT.ENTRE` · `PAGO.PRINC.ENTRE` | `CUMIPMT` · `CUMPRINC` |
| Tasa de una renta (costo efectivo) | `TASA` | `RATE` |
| Cantidad de cuotas | `NPER` | `NPER` |
| TNA → TEA · TEA → TNA | `INT.EFECTIVO` · `TASA.NOMINAL` | `EFFECT` · `NOMINAL` |
| VAN · TIR · TIR modificada | `VNA` · `TIR` · `TIR.MOD` | `NPV` · `IRR` · `MIRR` |
| Suma · condicional · mínimo | `SUMA` · `SI` · `MIN` | `SUM` · `IF` · `MIN` |
| Buscar el valor que hace VAN = 0 | Datos → Análisis de hipótesis → **Buscar objetivo** | Data → What-If Analysis → **Goal Seek** |

- Cada hoja termina con una tabla de **RESPUESTAS** (ítem | respuesta) que apunta a las celdas de cálculo, y la conclusión escrita en texto.

## 1. Fórmulas clave

### Tasas (salen siempre: es el primer paso del ejercicio 2)

| Qué | Fórmula | Excel |
|---|---|---|
| Tasa del subperíodo | $i_m = TNA/m$ | `=TNA/m` |
| TNA → TEA | $TEA = (1 + TNA/m)^m - 1$ | `=(1+B1/B2)^B2-1` · `=INT.EFECTIVO(B1;B2)`<br>`=EFFECT(B1,B2)` |
| TEA → TEM | $TEM = (1 + TEA)^{1/12} - 1$ | `=(1+TEA)^(1/12)-1` |
| Capitalización ≠ período de pago | $TEM = (1 + TNA/m)^{m/12} - 1$ | trimestral: `=(1+TNA/4)^(1/3)-1` · semestral: `=(1+TNA/2)^(1/6)-1` |
| Tasa a *d* días | $(1 + TEA)^{d/365} - 1$ | `=(1+TEA)^(d/365)-1` |
| Tasa real (Fisher) | $r = (1+i)/(1+\pi) - 1$ | `=(1+i)/(1+inf)-1` |

> [!warning] Nunca dividas una TEA por 12. 1C2026: TNA 12,5% cap. trimestral → TEM **1,0310%** (no 1,0417%). 2C2018: TNA 30% cap. semestral → TEM **2,3567%**.

### Valor tiempo y rentas

| Qué | Fórmula | Excel |
|---|---|---|
| VP / VF de un pago | $P/(1+i)^n$ · $P(1+i)^n$ | `=VA(i;n;0;-P)`<br>`=PV(i,n,0,-P)` · `=VF(i;n;0;-P)`<br>`=FV(i,n,0,-P)` |
| VP renta vencida | $C\,\frac{1-(1+i)^{-n}}{i}$ | `=VA(i;n;-C)`<br>`=PV(i,n,-C)` |
| VP renta adelantada | $C\,a_{\overline{n}\vert i}(1+i)$ | `=VA(i;n;-C;0;1)`<br>`=PV(i,n,-C,0,1)` |
| VF de una renta (ahorro) | $C\,\frac{(1+i)^n-1}{i}$ | `=VF(i;n;-C)`<br>`=FV(i,n,-C)` |
| Perpetuidad | $C/i$ (creciente: $C_1/(i-g)$) | `=C/i` |
| Renta diferida *k* períodos | $C\,a_{\overline{n}\vert i}/(1+i)^k$ | `=VA(i;n;-C)/(1+i)^k`<br>`=PV(i,n,-C)/(1+i)^k` |
| Refuerzos | $P = X\left[a_{\overline{n}\vert i} + k\sum v^{t_r}\right]$ | `=P/(VA(i;n;-1)+2/(1+i)^4+2/(1+i)^8)`<br>`=P/(PV(i,n,-1)+2/(1+i)^4+2/(1+i)^8)` |

### Préstamos

| Sistema | Cuota | Interés | Amortización | Saldo tras *k* |
|---|---|---|---|---|
| **Francés** | `=PAGO(i;n;-P)`<br>`=PMT(i,n,-P)` | `=PAGOINT(i;k;n;-P)`<br>`=IPMT(i,k,n,-P)` | `=PAGOPRIN(i;k;n;-P)`<br>`=PPMT(i,k,n,-P)` | `=VA(i;n-k;-C)`<br>`=PV(i,n-k,-C)` |
| **Alemán** | $P/n + S_{k-1}\,i$ | $S_{k-1}\cdot i$ | $P/n$ constante | $P(1 - k/n)$ |
| **Bullet** | $P\,i$ (al final $P(1+i)$) | $P\,i$ | todo al final | $P$ |
| **Directo** | $P/n + P\,i$ | $P\,i$ sobre el capital original | $P/n$ | $P(1-k/n)$ |

- Costo efectivo: `=TASA(n;-C;P)` (inglés: `=RATE(n,-C,P)`); con flujos irregulares `=TIR(flujos)` (inglés: `=IRR(flujos)`); a TEA `=(1+tasa)^12-1`.
- Total amortizado tras *k*: `=P-VA(i;n-k;-C)` (inglés: `=P-PV(i,n-k,-C)`) o `=-PAGO.PRINC.ENTRE(i;n;P;1;k;0)` (inglés: `=-CUMPRINC(i,n,P,1,k,0)`).
- Precancelación con penalidad: `=saldo*%*(1+pen)`.
- Refinanciar: nueva cuota `=PAGO(i';n';-saldo)` (inglés: `=PMT(i',n',-saldo)`); convino si `=VA(i_viejo;n';-cuota_nueva)` (inglés: `=PV(i_viejo,n',-cuota_nueva)`) < saldo.
- **Comparar alternativas**: VP de los pagos a la **tasa de oportunidad**; conviene el **menor**.

### Proyectos

| Qué | Fórmula | Excel |
|---|---|---|
| Amortización | $(Inv - VRC)/\text{vida contable}$, solo durante la vida contable | `=SI(t<=vida;(Inv-VRC)/vida;0)`<br>`=IF(t<=vida,(Inv-VRC)/vida,0)` |
| Valor libro | $Inv - A\cdot\min(n;\text{vida})$ | `=Inv-A*MIN(n;vida)`<br>`=Inv-A*MIN(n,vida)` |
| Valor residual neto (venta del BU) | $VM - t(VM - VL)$ | `=VM-IG*(VM-VL)` |
| Recupero de KT parcial | $KT\cdot\%rec + t\cdot KT(1-\%rec)$ | `=KT*rec` + `=IG*KT*(1-rec)` |
| FEO (tres enfoques) | $EBITDA(1-t) + t\,A = UN + A$ | `=EBITDA*(1-IG)+IG*A` |
| VAN | $\sum FF_t/(1+k)^t$ | `=VNA(k;FF1:FFn)+FF0`<br>`=NPV(k,FF1:FFn)+FF0` o suma de descontados |
| TIR · VAE · IR | VAN = 0 · $VAN/a_{\overline{n}\vert k}$ · $1 + VAN/Inv$ | `=TIR(FF0:FFn)`<br>`=IRR(FF0:FFn)` · `=PAGO(k;n;-VAN)`<br>`=PMT(k,n,-VAN)` · `=1+VAN/Inv` |
| Sensibilidad de un costo | $\Delta_{max} = VAN/[(1-t)\,a_{\overline{n}\vert k}]$ | `=VAN/((1-IG)*VA(k;n;-1))`<br>`=VAN/((1-IG)*PV(k,n,-1))` o Buscar objetivo |
| KT con créditos y proveedores | $KT_t = \%cr\cdot V_t - \%prov\cdot CV_t$; flujo $= -\Delta KT$ | `=V*cr-CV*prov` · `=-(KT_t-KT_t-1)` |

> [!tip] Qué va y qué no va en el flujo
> **No van**: estudios y consultores ya contratados (hundidos), fijos de estructura prorrateados, personal que ya se paga.
> **Sí van aunque no sean pagos**: ingresos que se pierden (el gas de Super Gas, las plateas viejas de San Cachano) y recursos propios que se podrían alquilar (el galpón de NIKITA): costo de oportunidad.

## 2. P1: V/F

| | A | B |
|---|---|---|
| 5 | a) | **Verdadero/Falso**, porque … + la fórmula o el asiento |
| 6 | b) | … |

Una línea con la fórmula vale más que un párrafo: «Falso: Q* = CF/(p − cv); si baja cv, sube el MC y baja Q*». El banco de V/F corregido está en la [Guía de estudio](Economia%20-%202P%20-%20Gu%C3%ADa%20de%20estudio%20y%20parciales.md) §3 y en la hoja «V-F por parcial» del Excel.

## 3. P2: formato general del ejercicio financiero

Es el esquema de la hoja P2 del 1C2026. Los datos y las tasas convertidas van a la izquierda, los cálculos de cada inciso a la derecha y las respuestas abajo.

| | A | B | | E | F |
|---|---|---|---|---|---|
| 5 | **Datos** | | | **a) inciso** | |
| 6 | Monto ($) | 1.000.000 | | Saldo tras 11 cuotas | `=B6*(1-11/B9)` |
| 7 | TNA | 12,5% | | Interés cuota 12 | `=F6*B18` |
| 8 | Capitalización | Trimestral | | … | |
| 9 | Cuotas | 48 | | **b) inciso** | |
| … | … | | | … | |
| 16 | **Auxiliar** | | | | |
| 17 | Tasa trimestral | `=B7/4` | | | |
| 18 | TEM | `=(1+B17)^(1/3)-1` | | | |
| 19 | TEA | `=(1+B17)^4-1` | | | |
| 25 | **RESPUESTAS** | | | | |
| 26 | Ítem | Respuesta | | | |
| 27 | (a) Interés alemán dic-26 | `=F7` | | | |
| 29 | (a) Más conveniente | Bullet: TEA 12,36% < 13,10% | | | |

1C2026 tema 1: interés del alemán **7.947,30**, bullet **30.000**, conviene el **bullet**, saldo total **1.250.000**, nueva cuota **53.314,82**.

### Formato A: tasas y cuota (Guía VTD 1, 8)

**Datos**: TNA, capitalización, monto, plazo. **Auxiliar**: TEM y TEA de cada opción. **Respuestas**: la TEA de cada una, cuál es más cara y la cuota `=PAGO(TEM;n;-P)` (inglés: `=PMT(TEM,n,-P)`).

- VTD 1: A TEM 1,1667% / TEA 14,93%; B TEM 1,478% / TEA 19,25% → **B** es más cara. Cuotas sobre $5.000 a 24 meses: **240,06** y **248,98**.
- VTD 8: tasa a 80 días **5,42%**; real anual **4,004%**.

### Formato B: cuadro de marcha francés (VTD 4, 6 · 1C2018 b · 1C2025)

Los períodos van en columnas, como en la resolución del 1C2025. Las celdas suponen datos en `C22` (monto), `C23` (n) y `C24` (tasa).

| | E | F (período 1) | G (período 2) | … |
|---|---|---|---|---|
| 22 | Período | 1 | 2 | |
| 23 | Cuota | `=PAGO($C$24;$C$23;-$C$22)`<br>`=PMT($C$24,$C$23,-$C$22)` | igual | |
| 24 | Amortización | `=F23-F25` | `=G23-G25` | |
| 25 | Interés | `=$C$22*$C$24` | `=F26*$C$24` | |
| 26 | Saldo | `=$C$22-F24` | `=F26-G24` | |

- 1C2018 b: 20.300 a 6 meses al 2% → cuota **3.624,07**, amortizado tras la 2ª **6.500,51**.
- VTD 4: cuota **86.303,90**; amortizado tras la 2ª **53.133,87**; saldo tras 20 **2.360.884,48**.

### Formato C: cuadro de marcha alemán (1C2025 · 2C2018 · 2C2024 C · 1C2026)

| | E | F (período 1) | G (período 2) |
|---|---|---|---|
| 15 | Período | 1 | 2 |
| 16 | Cuota | `=F17+F18` | `=G17+G18` |
| 17 | Amortización | `=$C$15/$C$16` | `=$C$15/$C$16` |
| 18 | Interés | `=$C$15*$C$18` | `=F19*$C$18` |
| 19 | Saldo | `=$C$15-SUMA($F$17:F17)`<br>`=$C$15-SUM($F$17:F17)` | `=$C$15-SUMA($F$17:G17)`<br>`=$C$15-SUM($F$17:G17)` |

- 1C2025: 300.000, 4 cuotas, TEA 34,48% → cuotas **82.498,31** y **80.623,73**; saldo tras la 2ª **150.000**.
- 2C2018: 685.912,98 en 10 años, TEA 21,939% → cuotas **219.074,49** y **204.026,17**.
- 2C2024 C: 30M, 4 cuotas al 31%/12 → mes 1 **8.275.000**, mes 4 **7.693.750**.

### Formato D: bullet (1C2026 · 1C2023)

Cuadro con interés `=P*i` cada período y el capital en el último. Para compararlo con otro sistema, pasá las dos tasas a TEA. 1C2026: TEA bullet **12,36%** contra alemán **13,10%**.

### Formato E: cuotas con refuerzos (VTD 5 · 2C2024 B)

**Auxiliar**: la tasa del período. **Cálculo**: `X = P / (VA(i;n;-1) + k/(1+i)^t1 + k/(1+i)^t2 + …)` (inglés: `X = P / (PV(i,n,-1) + k/(1+i)^t1 + k/(1+i)^t2 + …)`). **Respuestas**: X y el pago de los meses con refuerzo (X + kX).

- VTD 5: X = **19,28**; 4º trimestre 3X = **57,83**.
- 2C2024 B: X = **1.952.460,72**; mes 4 = **5.857.382,15**.

### Formato F: comparar alternativas por VP (VTD 3, 9 · 1C2018 a · 1C2023 · 2C2024)

Una tabla de pagos por alternativa, con los períodos en filas:

| Período | Pagos A | Pagos B | Pagos C | Factor `=1/(1+i_op)^t` |
|---|---|---|---|---|
| 0 | … | | | 1 |
| 1 | … | | | … |
| **VP** | `=SUMAPRODUCTO(B:B;E:E)`<br>`=SUMPRODUCT(B:B,E:E)` o `=VNA(i_op;B2:B13)+B1`<br>`=NPV(i_op,B2:B13)+B1` | | | |

Respuesta: **conviene la de menor VP de pagos**, siempre a la tasa de oportunidad.

- 2C2024: A **26.229.902** < B **28.790.189** < C **29.729.705** → **A**.
- 1C2018 a: VP **2.034,16** → descuento implícito del contado **244,16**.
- VTD 9: financiado **703.661,26** < 710.000 → **financiado**.
- 1C2023 (costo de cada alternativa): bullet **3,124%**, francés `=TASA(20;-103000;1500000)` (inglés: `=RATE(20,-103000,1500000)`) = **3,232%**, perpetuidad **3,333%** → **bullet**.

### Formato G: precancelar, refinanciar y VA de la operación (VTD 4, 6 · 2C2018 · 1C2025 · 1C2026)

Primero el saldo tras *k* (fórmula de la sección 1 o el cuadro de marcha), después el nuevo préstamo y por último la tabla de flujos de toda la operación (1C2025):

| | B | C (0) | D (1) | … | I (6) |
|---|---|---|---|---|---|
| 33 | Período | 0 | 1 | | 6 |
| 34 | Deuda | 300.000 | 0 | | 0 |
| 35 | Pagos | 0 | `=-F16` | | `=-I23` |
| 36 | Cancelación | 0 | 0 | | `=-I26` |
| 37 | FF | `=SUMA(C34:C36)`<br>`=SUM(C34:C36)` | … | | |
| 38 | FF (VP) | `=C37` | `=D37/(1+$C$18)^D33` | | |
| 39 | Total | `=SUMA(C38:I38)`<br>`=SUM(C38:I38)` | | | |

- 2C2018: saldo tras 36 **1.371.825,96**; paga **685.912,98 + 41.154,78 = 727.067,76**.
- 1C2025: francés 26.778,87; VP a la tasa del alemán **147.504,17** < 150.000 → convino; VA de la operación **+2.049,51**.

### Formato H: costo efectivo de un préstamo (VTD 7 · 1C2023)

Flujo del deudor (positivo lo que recibe neto de comisiones, negativo lo que paga) y `=TIR(flujo)` (inglés: `=IRR(flujo)`). Pasalo a anual con `=(1+TIR)^m-1`. VTD 7: **10,83% semestral = 22,83% anual**.

### Formato I: ahorro y VF de rentas (VTD 2 · 2C2010)

**Datos**: ahorros y tasas. **Cálculo**: `=VF(TEM;meses;-ahorro)` (inglés: `=FV(TEM,meses,-ahorro)`) + `=VF(TEA;años;-ahorro_anual)` (inglés: `=FV(TEA,años,-ahorro_anual)`) → saldo a financiar → cuota `=PAGO(...)` (inglés: `=PMT(...)`). 2C2010: cuota **3.182,90**; deuda al año **36.286,56**.

### Formato J: origen y aplicación de fondos (1C2009)

Disponibilidades finales = inicial + utilidad + amortizaciones − Δcréditos − Δstock + Δdeudas − inversiones − dividendos. Se verifica con el presupuesto de caja (cobranzas − pagos). 1C2009: **6** por los dos métodos.

## 4. P3: formato del proyecto (plantilla 1C2026)

### Bloques, en este orden

1. **DATOS** (`A6` en adelante): precio, unidades, costos, inversión, vida contable, amortización (`=Inv/vida`), valor de mercado, % de KT, IG, TREMA.
2. **Costos NO relevantes**: una línea por cada uno, con el porqué («Consultora $100: costo hundido»).
3. **FLUJO DE FONDOS DEL PROYECTO**: concepto en `A` y años en columnas (`B` = año 0).
4. **CAPITAL DE TRABAJO** (si hay créditos o proveedores).
5. **RESULTADOS**: VAN, TIR y recomendación.

### Filas del flujo (los costos se escriben en positivo y se restan)

| Fila | Año 0 | Años 1 a n (columna C) |
|---|---|---|
| Período (t) | 0 | 1 |
| Unidades vendidas | | `=$B$9` |
| Ventas | | `=C28*$B$7` |
| (–) Costos variables | | `=C28*$B$10` |
| (–) Costos fijos | | `=$B$11` |
| (–) Amortización | | `=$B$14` (o `=SI(C27<=vida;…;0)`<br>`=IF(C27<=vida,…,0)`) |
| **= UAII** | | `=C29-C30-C31-C32` |
| (–) Impuesto a las ganancias | | `=C33*$B$18` |
| **= Utilidad neta** | | `=C33-C34` |
| (+) Amortización | | `=C32` |
| **= Flujo operativo** | | `=C35+C36` |
| (–) Inversión | `=-B12` | 0 |
| (–/+) Variación de KT | `=-B50` | `=-C50` |
| (+) Recupero de KT | | último año: `=G49` (o `=KT*%rec`) |
| (+) Ahorro de IG por KT no recuperado | | último año: `=IG*KT*(1-%rec)` |
| (+) Valor residual neto | | último año: `=VM-IG*(VM-VL)` |
| **= FLUJO DE FONDOS NETO** | `=B37+B38+B39+B40+B41` (sumá también la fila de ahorro de IG si la agregaste) | igual |
| Factor de actualización | `=1/(1+$B$19)^B27` | igual |
| Flujo descontado | `=B42*B43` | igual |

**CAPITAL DE TRABAJO**: créditos `=C29*$B$16` · proveedores `=C30*$B$17` · KT neto `=C47-C48` · variación `=C49-B49`.

**RESULTADOS**: VAN `=SUMA(B44:G44)` (inglés: `=SUM(B44:G44)`) · TIR `=TIR(B42:G42)` (inglés: `=IRR(B42:G42)`) · Recomendación: «Conviene invertir (VAN > 0, TIR > TREMA)».

> [!warning] Recupero parcial de KT: un solo camino
> Podés poner la pérdida de KT en el cuadro de resultados (resta del UAII) **o** sumar la fila de ahorro de IG en el flujo. **Una de las dos, no las dos.** LAUNI: 2.700 de recupero + 90 de ahorro (300 × 30%) → flujo del año 5 **6.112** por los dos caminos.

### Proyectos resueltos con este formato (todos están en la hoja «Proyectos» del Excel)

| Parcial | Trampa principal | VAN verificado |
|---|---|---|
| 1C2026 MAXIMILIEN | KT = créditos − proveedores; supervisores y consultora no van | T1 **535,07** · T2 **497,56** |
| 1C2025 LAUNI | KT al 90%; estudio hundido; sensibilidad del alquiler (+1.671,97 → 6.171,97) | **3.923,29** |
| 2C2024 San Cachano | ingreso perdido de las plateas viejas; abandono al año 6 con VL 1.040 | **3.293,78** |
| 2C2018 / 1C2023 Super Gas | gas que se deja de vender; instalación activada; KT al 60% | **1.033.625,76** |
| 1C2018 | máquina en 3 años de un proyecto de 5; fijos prorrateados no van | **15.042,09** |
| 2C2010 NIKITA | alquiler perdido del galpón; ventas a crédito (KT vuelve en el año 6) | **39.904,64** |

### Formato K: FEO y FEE por los tres enfoques (Guía Proyectos 1, 5, 6, 7)

Cuando la guía da los datos ya resumidos, se arma una tabla corta en vez del cuadro completo:

| Concepto | Fórmula | Proy 1 | Proy 6 |
|---|---|---|---|
| FEO | $EBITDA(1-t) + t\,A$ | 550·0,7 + 0,3·60 = **403** | 600·0,65 + 0,35·100 = **425** |
| FEE del BU | $VM(1-t) + t\,VL$ | 800·0,7 + 0,3·820 = **806** | 100·0,65 + 0,35·500 = **240** |
| FEE del KT | $rec(1-t) + t\,KT$ | 80·0,7 + 0,3·100 = **86** | 160·0,65 + 0,35·200 = **174** |
| VAN | `=VNA(k;FF1:FFn)+FF0`<br>`=NPV(k,FF1:FFn)+FF0` | **572,37** al 10% | **237,39** al 20% |

Proy 5: FEO **19.960**, FEE **13.200**, VAN **3.860,27**. Proy 7: FEO **394.400**, VAN ≈ **1.313.189**.

### Formato L: reemplazo y vida económica (Guía Reemplazo 1, 2)

Una fila por vida posible *n*: inversión, VP de los costos después de IG, escudo de la amortización, VP del valor de venta neto, y CAE `=PAGO(k;n;-VP_total)` (inglés: `=PMT(k,n,-VP_total)`). La vida económica es la de **menor CAE**.

- Reemplazo 1: CAE 19.500 · 17.727 · 16.305 · **16.043** · 16.320 → **4 años**.
- Reemplazo 2: CAE **42.500** · 43.182 · 43.819 · … → reemplazar **cada año**.

## 5. Antes de entregar

- [ ] Nombre y legajo en `A1:A2` de cada hoja.
- [ ] Si tu Excel está en inglés: nombres en inglés (tabla de la §0) y separador `,`; si Excel marca error, probá con `;`.
- [ ] Las tasas convertidas están en el bloque Auxiliar y nada usa TNA/12 cuando la capitalización es otra.
- [ ] Hundidos, prorrateados y personal existente fuera del flujo, cada uno escrito en «Costos NO relevantes».
- [ ] La amortización corta al terminar la vida contable, y el valor residual usa el valor libro de ese año.
- [ ] El KT sale en el año 0 (o por variaciones) y vuelve al final; la pérdida, una sola vez.
- [ ] VAN con el año 0 fuera de `VNA` (o la suma de descontados).
- [ ] La tabla de RESPUESTAS apunta a celdas, y cada conclusión está escrita en texto.

---

## 6. Parciales viejos resueltos con el formato de respuesta

> [!info] Cómo leer esta sección
> Cada parcial está escrito como lo entregarías: **P1** con «Verdadero/Falso, porque…», **P2** con Datos → Auxiliar → cálculos por inciso → RESPUESTAS, y **P3** con DATOS → costos no relevantes → FLUJO DE FONDOS → CAPITAL DE TRABAJO → RESULTADOS. Del más nuevo al más viejo.
> Los números salen del Excel recalculado (hoja «Préstamos y financiero» y «Proyectos», 275/275 controles OK contra las resoluciones verificadas). Ahí están las mismas tablas con las fórmulas vivas. En el P1, las ⚠ son ítems donde la resolución del drive está mal y acá va la respuesta corregida.

### 1C2026

#### P1 · V/F

| | Respuesta (columna B de la hoja P1) |
|---|---|
| a (T2: b)) | **Verdadero**, porque Q* = CF / (p − cv). Si p − cv queda igual y CF sube, Q* sube. Siempre (con MC > 0). |
| b (T2: j)) | **Verdadero**, porque más deuda = más intereses fijos: el ROE = RO + (RO − kd)·D/PN se vuelve más variable (se amplifican subas y bajas del RO) y sube el riesgo de no poder pagar. |
| c (T2: d)) | **Falso**, porque ROA = margen × rotación. Si la rotación sube pero el margen baja más (por ejemplo, bajando precios), el ROA baja. El «siempre» lo hace falso. |
| d (T2: e)) | **Verdadero**, porque ROE = RO + (RO − kd)·D/PN. Si RO sigue arriba del costo de la deuda (después de impuestos) y la empresa se endeuda más (sube D/PN), el ROE puede subir aunque el RO baje un poco. |
| e (T2: c)) | **Verdadero**, porque devengado vs caja: ventas a crédito, aumento de stock (KT), compra de bienes de uso o pago de deudas consumen caja sin bajar el resultado. |
| f (T2: g)) | **Verdadero**, porque el valor es el VP de los flujos de caja futuros (mismo criterio que el VAN). El resultado contable es pasado e incluye partidas que no son caja (amortizaciones, devengamientos). |
| g (T2: h)) | **Verdadero**, porque activarlo lo manda al activo y va a resultados de a poco por amortización: este año solo pega la amortización, no el gasto entero. En los años siguientes la utilidad es menor (se compensa). |
| h (T2: f)) | **Verdadero**, porque liquidez = AC / PC. La caja entra por la deuda LP y sale para pagar la de CP: AC igual, PC baja → el índice sube. |
| i (T2: i)) | **Verdadero**, porque si cobran al contado y pagan a plazo (supermercados, cadenas de comida), proveedores > créditos + stock: NOF < 0. Se financian con los proveedores; no es un problema. |
| j (T2: a)) | **Falso**, porque la amortización no es salida de caja. FEO = EBITDA·(1 − t) + t·A: más amortización = más ahorro de impuesto → el flujo operativo SUBE (escudo fiscal). |

#### P2 · Problema 1, tema 1

> [!quote]- Consigna
> Usted ingresa a inicio de junio 2026 a su nuevo trabajo como ingeniero de una Pyme. La empresa posee dos préstamos con el mismo banco:
> i. Sistema alemán: monto emitido $1.000.000 a fin de diciembre 2025. 48 cuotas mensuales y TNA 12,5% con capitalización trimestral.
> ii. Sistema bullet: monto emitido $500.000 a fin de diciembre 2025. Cuotas semestrales. Tasa semestral del 6% a pagar en 4 años.
> a) ¿Cuánto pagará de interés con cada opción a fin de diciembre 2026? ¿Cuál de los dos es el más conveniente? Justifique numéricamente.
> b) El banco ofrece refinanciar en sistema francés en 25 cuotas a 0,5% mensual, a fin de diciembre 2026, por el total adeudado entre los dos. ¿Cuál es el saldo deudor total a fin de diciembre 2026? ¿Cuál es la nueva cuota?

**Datos**

| Dato | Valor |
|---|---|
| i) Alemán: monto ($) | 1.000.000,00 |
| TNA | 12,5000% |
| Capitalización | Trimestral |
| Cuotas (mensuales) | 48 |
| ii) Bullet: monto ($) | 500.000,00 |
| Tasa semestral | 6,0000% |
| Plazo (años) | 4 |
| Refinanciación francés: cuotas | 25 |
| Tasa mensual | 0,5000% |

**Auxiliar**

| Concepto | Valor |
|---|---|
| Tasa trimestral alemán (TNA/4) | 3,1250% |
| TEM alemán = (1 + trim)^(1/3) − 1 | 1,0310% |
| TEA alemán = (1 + trim)^4 − 1 | 13,0982% |
| Amortización mensual alemán | 20.833,33 |
| TEA bullet = (1 + sem)^2 − 1 | 12,3600% |
| Interés semestral bullet | 30.000,00 |

**a) Interés a fin de diciembre 2026**

| Cálculo | Valor |
|---|---|
| Alemán: saldo tras 11 cuotas | 770.833,33 |
| Alemán: interés cuota 12 (dic-26) | 7.947,30 |
| Bullet: interés semestral (dic-26) | 30.000,00 |
| Más conveniente (menor TEA) | Bullet |

**b) Refinanciación (fin de diciembre 2026)**

| Cálculo | Valor |
|---|---|
| Alemán: saldo tras 12 cuotas | 750.000,00 |
| Bullet: saldo (capital adeudado) | 500.000,00 |
| Saldo deudor total | 1.250.000,00 |
| Nueva cuota francés = PAGO/PMT(tasa; 25; −saldo) | 53.314,82 |

**RESPUESTAS**

| Ítem | Respuesta |
|---|---|
| (a) Interés a fin de dic-2026: alemán | **7.947,30** |
| (a) Interés a fin de dic-2026: bullet | **30.000,00** |
| (a) Sistema más conveniente | **Bullet: su TEA (12,36%) es menor que la del alemán (13,10%)** |
| (b) Saldo deudor total (dic-2026) | **1.250.000,00** |
| (b) Nueva cuota (francés, 25 cuotas) | **53.314,82** |

#### P2 · Problema 1, tema 2 (mismo ejercicio, otros números)

> [!quote]- Consigna
> Usted ingresa a inicio de junio 2026 a su nuevo trabajo como ingeniero de una Pyme. La empresa posee dos préstamos con el mismo banco:
> i. Sistema alemán: monto emitido $10.000.000 a fin de diciembre 2025. 48 cuotas mensuales y TNA 12,5% con capitalización trimestral.
> ii. Sistema bullet: monto emitido $5.000.000 a fin de diciembre 2025. Cuotas semestrales. Tasa semestral del 6% a pagar en 4 años.
> a) ¿Cuánto pagará de interés con cada opción a fin de diciembre 2026? ¿Cuál de los dos es el más conveniente? Justifique numéricamente.
> b) El banco ofrece refinanciar en sistema francés en 25 cuotas a 0,7% mensual, a fin de diciembre 2026, por el total adeudado entre los dos. ¿Cuál es el saldo deudor total a fin de diciembre 2026? ¿Cuál es la nueva cuota?

**Datos**

| Dato | Valor |
|---|---|
| i) Alemán: monto ($) | 10.000.000,00 |
| TNA | 12,5000% |
| Capitalización | Trimestral |
| Cuotas (mensuales) | 48 |
| ii) Bullet: monto ($) | 5.000.000,00 |
| Tasa semestral | 6,0000% |
| Plazo (años) | 4 |
| Refinanciación francés: cuotas | 25 |
| Tasa mensual | 0,7000% |

**Auxiliar**

| Concepto | Valor |
|---|---|
| Tasa trimestral alemán (TNA/4) | 3,1250% |
| TEM alemán = (1 + trim)^(1/3) − 1 | 1,0310% |
| TEA alemán = (1 + trim)^4 − 1 | 13,0982% |
| Amortización mensual alemán | 208.333,33 |
| TEA bullet = (1 + sem)^2 − 1 | 12,3600% |
| Interés semestral bullet | 300.000,00 |

**a) Interés a fin de diciembre 2026**

| Cálculo | Valor |
|---|---|
| Alemán: saldo tras 11 cuotas | 7.708.333,33 |
| Alemán: interés cuota 12 (dic-26) | 79.472,96 |
| Bullet: interés semestral (dic-26) | 300.000,00 |
| Más conveniente (menor TEA) | Bullet |

**b) Refinanciación (fin de diciembre 2026)**

| Cálculo | Valor |
|---|---|
| Alemán: saldo tras 12 cuotas | 7.500.000,00 |
| Bullet: saldo (capital adeudado) | 5.000.000,00 |
| Saldo deudor total | 12.500.000,00 |
| Nueva cuota francés = PAGO/PMT(tasa; 25; −saldo) | 546.768,92 |

**RESPUESTAS**

| Ítem | Respuesta |
|---|---|
| (a) Interés a fin de dic-2026: alemán | **79.472,96** |
| (a) Interés a fin de dic-2026: bullet | **300.000,00** |
| (a) Sistema más conveniente | **Bullet: su TEA (12,36%) es menor que la del alemán (13,10%)** |
| (b) Saldo deudor total (dic-2026) | **12.500.000,00** |
| (b) Nueva cuota (francés, 25 cuotas) | **546.768,92** |

#### P3 · Problema 2, tema 1 · MAXIMILIEN (croissants)

> [!quote]- Consigna
> Ud. vuelve de un intercambio en Francia con la idea de fabricar y vender croissants. Creó la empresa MAXIMILIEN y contrató una consultora, que cobró $200 y entregó este informe. El producto se podrá vender durante 5 años a $10 (100 unidades el 1er año; luego 200 unidades por año). Hay que invertir $1.000 en maquinarias, con vida técnica 10 años y valor de mercado de $300 en los años 1 a 3, y $0 del año 4 en adelante. Costos variables unitarios $5. Costos fijos nuevos $200/año. La nueva línea será atendida por los 3 supervisores actuales, que dedicarán el 20% de su tiempo (sueldo anual de un supervisor: $1.000). Al cierre de cada año tendrá créditos con clientes por el 30% de las ventas del año y deudas con proveedores por el 20% de los costos variables del año. Los costos fijos se pagan al contado. La maquinaria se amortiza en 10 años con valor de rezago contable nulo. El capital de trabajo se recupera completamente al final. IG 50%. Trema 10%.
> a) Evalúe el proyecto y diga cuál es su recomendación de invertir o no.

**DATOS**

| Dato | Valor |
|---|---|
| Precio unitario | 10,00 |
| Unidades año 1 | 100 |
| Unidades años 2 a 5 | 200 |
| Costo variable unitario | 5,00 |
| Costos fijos anuales (nuevos) | 200,00 |
| Inversión en maquinaria | 1.000,00 |
| Vida útil contable (años) | 10 |
| Valor de mercado maq. al año 5 | 0,00 |
| Créditos clientes (% s/ ventas) | 30,00% |
| Deudas proveedores (% s/ costos var.) | 20,00% |
| Impuesto a las ganancias | 50,00% |
| TREMA | 10,00% |

**Costos NO relevantes**

- Consultora $200: costo hundido.
- Supervisores (3 × 20% × $1.000): ya están en nómina, no es egreso incremental.
- Valor de mercado 0 al año 5 con valor libro 500: quebranto que ahorra IG (va en el valor residual neto).

**FLUJO DE FONDOS DEL PROYECTO**

| Concepto | Año 0 | Año 1 | Año 2 | Años 3–4 (c/u) | Año 5 |
|---|---|---|---|---|---|
| Unidades vendidas |  | 100 | 200 | 200 | 200 |
| Ventas |  | 1.000,00 | 2.000,00 | 2.000,00 | 2.000,00 |
| (–) Costos variables |  | 500,00 | 1.000,00 | 1.000,00 | 1.000,00 |
| (–) Costos fijos |  | 200,00 | 200,00 | 200,00 | 200,00 |
| (–) Amortización |  | 100,00 | 100,00 | 100,00 | 100,00 |
| **= UAII (resultado operativo)** |  | 200,00 | 700,00 | 700,00 | 700,00 |
| (–) Impuesto a las ganancias |  | 100,00 | 350,00 | 350,00 | 350,00 |
| **= Utilidad neta** |  | 100,00 | 350,00 | 350,00 | 350,00 |
| (+) Amortización |  | 100,00 | 100,00 | 100,00 | 100,00 |
| **= Flujo operativo** |  | 200,00 | 450,00 | 450,00 | 450,00 |
| (–) Inversión en maquinaria | -1.000,00 | 0,00 | 0,00 | 0,00 | 0,00 |
| (–/+) Variación de capital de trabajo | 0,00 | -200,00 | -200,00 | 0,00 | 0,00 |
| (+) Recupero de capital de trabajo | 0,00 | 0,00 | 0,00 | 0,00 | 400,00 |
| (+) Valor residual neto maquinaria | 0,00 | 0,00 | 0,00 | 0,00 | 250,00 |
| **= FLUJO DE FONDOS NETO** | -1.000,00 | 0,00 | 250,00 | 450,00 | 1.100,00 |
| Factor de actualización 1/(1+TREMA)^t | 1,0000 | 0,9091 | 0,8264 | varía | 0,6209 |
| Flujo de fondos descontado | -1.000,00 | 0,00 | 206,61 | Σ 645,45 | 683,01 |

**CAPITAL DE TRABAJO**

| Concepto | Año 0 | Año 1 | Año 2 | Años 3–4 (c/u) | Año 5 |
|---|---|---|---|---|---|
| Créditos con clientes (30% ventas) | 0,00 | 300,00 | 600,00 | 600,00 | 600,00 |
| Deudas con proveedores (20% costos var.) | 0,00 | 100,00 | 200,00 | 200,00 | 200,00 |
| **= Capital de trabajo neto** | 0,00 | 200,00 | 400,00 | 400,00 | 400,00 |
| Variación de capital de trabajo | 0,00 | 200,00 | 200,00 | 0,00 | 0,00 |

**RESULTADOS**

| Ítem | Respuesta |
|---|---|
| VAN = suma de los flujos descontados | **535,07** |
| TIR | **22,8190%** |
| Recomendación | **Conviene invertir: VAN > 0 y TIR > TREMA** |

#### P3 · Problema 2, tema 2 · MAXIMILIEN (croissants)

> [!quote]- Consigna
> Ud. vuelve de un intercambio en Francia con la idea de fabricar y vender croissants. Creó la empresa MAXIMILIEN y contrató una consultora, que cobró $100 y entregó este informe. El producto se podrá vender durante 5 años a $10 (50 unidades el 1er año; luego 200 unidades por año). Hay que invertir $1.000 en maquinarias, con vida técnica 10 años y valor de mercado de $300 en los años 1 a 3, y $0 del año 4 en adelante. Costos variables unitarios $5. Costos fijos nuevos $200/año. La nueva línea será atendida por los 3 supervisores actuales, que dedicarán el 20% de su tiempo (sueldo anual de un supervisor: $1.000). Al cierre de cada año tendrá créditos con clientes por el 20% de las ventas del año y deudas con proveedores por el 30% de los costos variables del año. Los costos fijos se pagan al contado. La maquinaria se amortiza en 10 años con valor de rezago contable nulo. El capital de trabajo se recupera completamente al final. IG 50%. Trema 10%.
> a) Evalúe el proyecto y diga cuál es su recomendación de invertir o no.

**DATOS**

| Dato | Valor |
|---|---|
| Precio unitario | 10,00 |
| Unidades año 1 | 50 |
| Unidades años 2 a 5 | 200 |
| Costo variable unitario | 5,00 |
| Costos fijos anuales (nuevos) | 200,00 |
| Inversión en maquinaria | 1.000,00 |
| Vida útil contable (años) | 10 |
| Valor de mercado maq. al año 5 | 0,00 |
| Créditos clientes (% s/ ventas) | 20,00% |
| Deudas proveedores (% s/ costos var.) | 30,00% |
| Impuesto a las ganancias | 50,00% |
| TREMA | 10,00% |

**Costos NO relevantes**

- Consultora $100: costo hundido.
- Supervisores (3 × 20% × $1.000): ya están en nómina, no es egreso incremental.
- Valor de mercado 0 al año 5 con valor libro 500: quebranto que ahorra IG (va en el valor residual neto).

**FLUJO DE FONDOS DEL PROYECTO**

| Concepto | Año 0 | Año 1 | Año 2 | Años 3–4 (c/u) | Año 5 |
|---|---|---|---|---|---|
| Unidades vendidas |  | 50 | 200 | 200 | 200 |
| Ventas |  | 500,00 | 2.000,00 | 2.000,00 | 2.000,00 |
| (–) Costos variables |  | 250,00 | 1.000,00 | 1.000,00 | 1.000,00 |
| (–) Costos fijos |  | 200,00 | 200,00 | 200,00 | 200,00 |
| (–) Amortización |  | 100,00 | 100,00 | 100,00 | 100,00 |
| **= UAII (resultado operativo)** |  | -50,00 | 700,00 | 700,00 | 700,00 |
| (–) Impuesto a las ganancias |  | -25,00 | 350,00 | 350,00 | 350,00 |
| **= Utilidad neta** |  | -25,00 | 350,00 | 350,00 | 350,00 |
| (+) Amortización |  | 100,00 | 100,00 | 100,00 | 100,00 |
| **= Flujo operativo** |  | 75,00 | 450,00 | 450,00 | 450,00 |
| (–) Inversión en maquinaria | -1.000,00 | 0,00 | 0,00 | 0,00 | 0,00 |
| (–/+) Variación de capital de trabajo | 0,00 | -25,00 | -75,00 | 0,00 | 0,00 |
| (+) Recupero de capital de trabajo | 0,00 | 0,00 | 0,00 | 0,00 | 100,00 |
| (+) Valor residual neto maquinaria | 0,00 | 0,00 | 0,00 | 0,00 | 250,00 |
| **= FLUJO DE FONDOS NETO** | -1.000,00 | 50,00 | 375,00 | 450,00 | 800,00 |
| Factor de actualización 1/(1+TREMA)^t | 1,0000 | 0,9091 | 0,8264 | varía | 0,6209 |
| Flujo de fondos descontado | -1.000,00 | 45,45 | 309,92 | Σ 645,45 | 496,74 |

**CAPITAL DE TRABAJO**

| Concepto | Año 0 | Año 1 | Año 2 | Años 3–4 (c/u) | Año 5 |
|---|---|---|---|---|---|
| Créditos con clientes (20% ventas) | 0,00 | 100,00 | 400,00 | 400,00 | 400,00 |
| Deudas con proveedores (30% costos var.) | 0,00 | 75,00 | 300,00 | 300,00 | 300,00 |
| **= Capital de trabajo neto** | 0,00 | 25,00 | 100,00 | 100,00 | 100,00 |
| Variación de capital de trabajo | 0,00 | 25,00 | 75,00 | 0,00 | 0,00 |

**RESULTADOS**

| Ítem | Respuesta |
|---|---|
| VAN = suma de los flujos descontados | **497,56** |
| TIR | **23,3969%** |
| Recomendación | **Conviene invertir: VAN > 0 y TIR > TREMA** |

### 1C2025

#### P1 · V/F

| | Respuesta (columna B de la hoja P1) |
|---|---|
| a) | **Falso**, porque ciclo de caja = días de inventario + días de cobro − días de pago. Más días = la plata queda más tiempo inmovilizada: peor liquidez y más necesidad de financiar KT |
| b) | **Falso**, porque FCL = FEO − inversión en BU − ΔKT |
| c) | **Falso**, porque MC = p - cv: si baja cv, el MC sube y Q^* = CF/MC baja. El compilado (y 2C2024 n, 1C2025 c) justifica con un aumento de cv que "aumenta el MC": está invertido |
| d) | **Falso**, porque si el rendimiento de los activos supera el costo de la deuda después de impuestos, endeudarse sube el ROE. Poca deuda puede desaprovechar ese efecto y el escudo fiscal |
| e) | **Falso**, porque son distribución de utilidades: bajan el PN (resultados acumulados), no el resultado |
| f) | **Verdadero**, porque los días de cobro suman en el ciclo |
| g) | **Verdadero**, porque Q^* = CF/(p - cv) |
| h) | **Falso**, porque es un cargo contable sin salida de caja. Solo ahorra impuesto (t · A) |
| i) | **Falso**, porque es una permuta: baja Caja, sube BU por el mismo monto |
| j) | **Verdadero**, porque el resultado se devenga; la caja puede estar en créditos por ventas, stock o inversiones |

#### P2 · Problema 1 (alemán + refinanciación francesa)

> [!quote]- Consigna
> El enunciado original es una imagen: está en la hoja «Préstamos y financiero» del Excel, arriba de la resolución.

**Datos**

| Dato | Valor |
|---|---|
| Alemán: monto | 300.000,00 |
| Alemán: cuotas | 4 |
| Alemán: TEA | 34,48% |
| Francés: TEM | 2,00% |
| Francés: cuotas | 6 |

**Auxiliar**

| Concepto | Valor |
|---|---|
| TEM alemán = (1 + TEA)^(1/12) − 1 | 2,4994% |

**e) Préstamo alemán (se pagan 2 cuotas)**

| Período | 1 | 2 |
|---|---|---|
| Cuota | 82.498,31 | 80.623,73 |
| Amortización | 75.000,00 | 75.000,00 |
| Interés | 7.498,31 | 5.623,73 |
| Saldo | 225.000,00 | 150.000,00 |

**Préstamo francés por el saldo**

| Período | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Cuota | 26.778,87 | 26.778,87 | 26.778,87 | 26.778,87 | 26.778,87 | 26.778,87 |
| Amortización | 23.778,87 | 24.254,45 | 24.739,54 | 25.234,33 | 25.739,02 | 26.253,80 |
| Interés | 3.000,00 | 2.524,42 | 2.039,33 | 1.544,54 | 1.039,86 | 525,08 |
| Saldo | 126.221,13 | 101.966,68 | 77.227,14 | 51.992,81 | 26.253,80 | 0,00 |

**g) ¿Convino refinanciar?**

| Cálculo | Valor |
|---|---|
| VP cuotas francés a la TEM del alemán | 147.504,17 |

**h) VA de toda la operación (tasa del alemán)**

| Cálculo | Valor |
|---|---|
| 300.000 − VP(cuotas 1–2 alemán, 3–6 francés y cancelación del saldo) | 2.049,51 |

**RESPUESTAS**

| Ítem | Respuesta |
|---|---|
| e) Cuota 1 del alemán | **82.498,31** |
| e) Cuota 2 del alemán | **80.623,73** |
| f) Saldo tras la 2ª cuota | **150.000,00** |
| Cuota del francés | **26.778,87** |
| g) VP del francés a la tasa del alemán | **147.504,17** |
| g) ¿Convino? | **Sí: el VP de las cuotas nuevas es menor que el saldo que se refinanció** |
| Cuota 3 del francés: amortización | **24.739,54** |
| Cuota 3 del francés: interés | **2.039,33** |
| Monto que cancela tras la 4ª cuota | **51.992,81** |
| h) VA de la operación | **2.049,51** |
| h) Interpretación | **Positivo: la operación completa le dejó ganancia (en $ de hoy) al deudor** |

#### P3 · Problema 2 · LAUNI (juguete)

> [!quote]- Consigna
> El enunciado original es una imagen: está en la hoja «Proyectos» del Excel, arriba de la resolución.

**DATOS**

| Dato | Valor |
|---|---|
| Inversión en maquinaria (M$) | 5.200,00 |
| Vida útil contable (años) | 5 |
| Valor de reventa | 200,00 |
| Personal anual | 1.000,00 |
| Alquiler anual | 4.500,00 |
| Capital de trabajo | 3.000,00 |
| % de recupero del KT | 90,00% |
| Precio (M$/unidad) | 0,0420 |
| Costo de fabricación (M$/unidad) | 0,0100 |
| Unidades por año | 300.000 |
| Impuesto a las ganancias | 30,00% |
| Tasa de descuento | 15,00% |

**Costos NO relevantes**

- Estudio de mercado M$ 500: costo hundido → g) el VAN no cambia si no se hubiera hecho.
- El 10% del KT que no se recupera es un quebranto: ahorra IG.

**FLUJO DE FONDOS DEL PROYECTO**

| Concepto | Año 0 | Años 1–4 (c/u) | Año 5 |
|---|---|---|---|
| Ventas |  | 12.600,00 | 12.600,00 |
| (–) Costo de fabricación |  | 3.000,00 | 3.000,00 |
| (–) Personal |  | 1.000,00 | 1.000,00 |
| (–) Alquiler |  | 4.500,00 | 4.500,00 |
| (–) Amortización |  | 1.040,00 | 1.040,00 |
| **= UAII (resultado operativo)** |  | 3.060,00 | 3.060,00 |
| (–) Impuesto a las ganancias |  | 918,00 | 918,00 |
| **= Utilidad neta** |  | 2.142,00 | 2.142,00 |
| (+) Amortización |  | 1.040,00 | 1.040,00 |
| **= Flujo operativo** |  | 3.182,00 | 3.182,00 |
| (–) Inversión en maquinaria | -5.200,00 | 0,00 | 0,00 |
| (–) Capital de trabajo | -3.000,00 | 0,00 | 0,00 |
| (+) Recupero de capital de trabajo (90%) | 0,00 | 0,00 | 2.700,00 |
| (+) Ahorro de IG por KT no recuperado | 0,00 | 0,00 | 90,00 |
| (+) Valor residual neto maquinaria (VL = 0) | 0,00 | 0,00 | 140,00 |
| **= FLUJO DE FONDOS NETO** | -8.200,00 | 3.182,00 | 6.112,00 |
| Factor de actualización 1/(1+TREMA)^t | 1,0000 | varía | 0,4972 |
| Flujo de fondos descontado | -8.200,00 | Σ 9.084,54 | 3.038,74 |

**RESULTADOS**

| Ítem | Respuesta |
|---|---|
| VAN = suma de los flujos descontados | **3.923,29** |
| TIR | **31,9616%** |
| Recomendación | **Conviene invertir: VAN > 0 y TIR > TREMA** |
| h) Aumento máximo del alquiler = VAN / [(1 − IG)·VA/PV(15%; 5; −1)] | **1.671,97** |
| h) Alquiler a partir del cual el VAN es negativo | **6.171,97** |

### 2C2024

#### P1 · V/F

| | Respuesta (columna B de la hoja P1) |
|---|---|
| k) | **Verdadero**, porque cobra menos al contado mientras sigue pagando proveedores por compras anteriores, que eran más altas |
| l) | **Falso**, porque igual que 8 |
| m) | **Falso**, porque es una permuta: baja Caja, sube BU por el mismo monto |
| n) | **Falso**, porque MC = p - cv: si baja cv, el MC sube y Q^* = CF/MC baja. El compilado (y 2C2024 n, 1C2025 c) justifica con un aumento de cv que "aumenta el MC": está invertido |
| o) | **Verdadero**, porque corriente = realizable o exigible dentro de 12 meses |
| p) | **Falso**, porque puede ser una inversión fuerte en BU o en KT por crecimiento |
| q) | **Falso**, porque FCL = FEO − inversión en BU − ΔKT |
| r) | **Verdadero**, porque devengado: cuando ocurre el hecho, no cuando se cobra |
| s) | **Verdadero**, porque los días de cobro suman en el ciclo |
| t) | **Falso**, porque son distribución de utilidades: bajan el PN (resultados acumulados), no el resultado |

#### P2 · Problema 1 (máquina de $30M: tres formas de pago)

> [!quote]- Consigna
> El enunciado original es una imagen: está en la hoja «Préstamos y financiero» del Excel, arriba de la resolución.

**Datos**

| Dato | Valor |
|---|---|
| Precio de lista | 30.000.000,00 |
| Tasa de oportunidad (TEA) | 42,00% |
| A) Descuento | 10,00% |
| A) Cuotas adelantadas | 3 |
| B) TNA (cap. mensual) | 28,00% |
| B) Cuotas | 12 |
| C) TNA (cap. mensual) | 31,00% |
| C) Cuotas (alemán) | 4 |

**Auxiliar**

| Concepto | Valor |
|---|---|
| TEM oportunidad = 1,42^(1/12) − 1 | 2,9653% |
| TEM B = 28%/12 | 2,3333% |
| TEM C = 31%/12 | 2,5833% |

**A) 3 cuotas adelantadas con 10% de descuento**

| Cálculo | Valor |
|---|---|
| Cuota A = P·(1 − 10%)/3 | 9.000.000,00 |
| VP A = VA/PV(TEM op; 3; −cuota; 0; 1) | 26.229.902,32 |

**B) 12 cuotas X con refuerzos de 2X en los meses 4, 8 y 12**

| Cálculo | Valor |
|---|---|
| X = P / [a(12; i) + 2(v⁴ + v⁸ + v¹²)] | 1.952.460,72 |
| Pago del mes 4 = X + 2X | 5.857.382,15 |
| VP B a la tasa de oportunidad | 28.790.188,84 |

**C) Alemán 4 cuotas**

| Período | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Amortización | 7.500.000,00 | 7.500.000,00 | 7.500.000,00 | 7.500.000,00 |
| Interés | 775.000,00 | 581.250,00 | 387.500,00 | 193.750,00 |
| Cuota | 8.275.000,00 | 8.081.250,00 | 7.887.500,00 | 7.693.750,00 |
| Saldo | 22.500.000,00 | 15.000.000,00 | 7.500.000,00 | 0,00 |

| Cálculo | Valor |
|---|---|
| VP C = VNA/NPV(TEM op; cuotas 1 a 4) | 29.729.705,37 |

**RESPUESTAS**

| Ítem | Respuesta |
|---|---|
| 1) B: cuota mes 1 | **1.952.460,72** |
| 1) B: pago mes 4 | **5.857.382,15** |
| 1) C: cuota mes 1 | **8.275.000,00** |
| 1) C: cuota mes 4 | **7.693.750,00** |
| 2) VP de A | **26.229.902,32** |
| 2) VP de B | **28.790.188,84** |
| 2) VP de C | **29.729.705,37** |
| 2) Mejor alternativa | **A: es la de menor VP de pagos a la tasa de oportunidad** |

#### P3 · Problema 2 · San Cachano (gradas nuevas)

> [!quote]- Consigna
> El enunciado original es una imagen: está en la hoja «Proyectos» del Excel, arriba de la resolución.

**DATOS**

| Dato | Valor |
|---|---|
| Inversión: materiales 2.000 + construcción 500 + fletes 100 | 2.600,00 |
| Espectadores nuevos por año | 3.000 |
| Entrada platea nueva | 1,00 |
| De esos, vienen de las plateas viejas | 1.000 |
| Entrada platea vieja | 0,50 |
| Vida útil contable (años) | 10 |
| Venta de las gradas al año 6 | 300,00 |
| Impuesto a las ganancias | 35,00% |
| Tasa del club | 20,00% |

**Costos NO relevantes**

- Estudio $100: costo hundido.
- Los 1.000 que se mudan de las plateas viejas: SÍ va lo que dejan de pagar ahí (1.000 × $0,5), es un ingreso que se pierde.
- Se abandona al año 6 con vida contable 10: valor libro 1.040, se vende a 300 → quebranto que ahorra IG.

**FLUJO DE FONDOS DEL PROYECTO**

| Concepto | Año 0 | Años 1–5 (c/u) | Año 6 |
|---|---|---|---|
| Ingresos plateas nuevas |  | 3.000,00 | 3.000,00 |
| (–) Ingresos que se pierden en plateas viejas |  | 500,00 | 500,00 |
| (–) Amortización |  | 260,00 | 260,00 |
| **= UAII (resultado operativo)** |  | 2.240,00 | 2.240,00 |
| (–) Impuesto a las ganancias |  | 784,00 | 784,00 |
| **= Utilidad neta** |  | 1.456,00 | 1.456,00 |
| (+) Amortización |  | 260,00 | 260,00 |
| **= Flujo operativo** |  | 1.716,00 | 1.716,00 |
| (–) Inversión | -2.600,00 | 0,00 | 0,00 |
| (+) Valor residual neto gradas | 0,00 | 0,00 | 559,00 |
| **= FLUJO DE FONDOS NETO** | -2.600,00 | 1.716,00 | 2.275,00 |
| Factor de actualización 1/(1+TREMA)^t | 1,0000 | varía | 0,3349 |
| Flujo de fondos descontado | -2.600,00 | Σ 5.131,89 | 761,89 |

**RESULTADOS**

| Ítem | Respuesta |
|---|---|
| VAN = suma de los flujos descontados | **3.293,78** |
| TIR | **63,2293%** |
| Recomendación | **Conviene invertir: VAN > 0 y TIR > TREMA** |

### 1C2023

#### P1 · V/F

| | Respuesta (columna B de la hoja P1) |
|---|---|
| a) | **Verdadero**, porque KT = AC - PC = (PN + PNC) - ANC |
| b) | **Falso**, porque devengado |
| c) | **Falso**, porque la caja baja: paga ya las compras para vender más y cobra después. El compilado dice "no cambia", que también es falso |
| d) | **Falso**, porque permuta: sube Bienes de cambio y Proveedores. El costo va a resultados (CMV) cuando se vende |
| e) | **Falso**, porque se pagan igual. Se decide con el pseudoequilibrio: si la contribución cubre los fijos propios |
| f) | **Falso**, porque es una cuenta regularizadora del activo, no hay plata guardada |
| g) | **Verdadero**, porque los créditos por ventas son activo corriente operativo. El compilado dice que aumentan los pasivos corrientes: mal |
| h) | **Falso** (con matiz), porque el BU es no corriente y la deuda es no corriente: AC y PC no cambian. Matiz que conviene escribir: si la deuda se paga en cuotas, la porción que vence en los próximos 12 meses es PC y la liquidez sí baja |

#### P2 · Problema 1 (tres alternativas de financiación)

> [!quote]- Consigna
> El enunciado original es una imagen: está en la hoja «Préstamos y financiero» del Excel, arriba de la resolución.

**Datos**

| Dato | Valor |
|---|---|
| Monto | 1.500.000,00 |
| (i) Bullet: TNA | 3,10% |
| (i) Capitalización | Semestral |
| (ii) Francés: cuota anual | 103.000,00 |
| (ii) Cuotas | 20 |
| (iii) Perpetuidad anual | 50.000,00 |
| c) Inflación anual | 1,00% |

**Auxiliar**

| Concepto | Valor |
|---|---|
| TEA bullet = (1 + TNA/2)^2 − 1 | 3,1240% |
| Tasa francés = TASA/RATE(20; −103.000; 1.500.000) | 3,2322% |
| Tasa perpetuidad = pago / monto | 3,3333% |

**a) Costo de cada alternativa**

| Cálculo | Valor |
|---|---|
| Menor costo | Bullet |

**b) Composición de la cuota 3 del francés**

| Cálculo | Valor |
|---|---|
| Interés = PAGOINT/IPMT(tasa; 3; 20; −P) | 44.901,17 |
| Amortización = PAGOPRIN/PPMT(tasa; 3; 20; −P) | 58.098,83 |

**c) Tasa real del francés**

| Cálculo | Valor |
|---|---|
| Tasa real = (1 + tasa)/(1 + inflación) − 1 | 2,2101% |

**RESPUESTAS**

| Ítem | Respuesta |
|---|---|
| a) Costo bullet (TEA) | **3,1240%** |
| a) Costo francés | **3,2322%** |
| a) Costo perpetuidad | **3,3333%** |
| a) Más conveniente | **Bullet: es el de menor costo efectivo (3,124% contra 3,232% y 3,333%)** |
| b) Cuota 3: interés | **44.901,17** |
| b) Cuota 3: amortización | **58.098,83** |
| c) Tasa real del francés | **2,2101%** |
| El tip «probar con TEA = 3,1%» del enunciado está tachado: con 3,1% el VP de las 20 cuotas da 1.518.308, no 1.500.000. Por eso la tasa sale de TASA (la resolución del drive usa 3,1% y da 42.942,70 + 60.057,30 y 2,08%). | **** |

#### P3 · Problema 2 · Dale Gas

> [!quote]- Consigna
> El enunciado original es una imagen: está en la hoja «Proyectos» del Excel, arriba de la resolución.

Es el mismo ejercicio que Super Gas (2C2018) con otro nombre: mismos datos y mismo VAN (1.033.625,76). La resolución es el bloque de 2C2018, justo arriba.

### 2C2018

#### P1 · V/F

| | Respuesta (columna B de la hoja P1) |
|---|---|
| a) | **Falso**, porque costo de la deuda después de impuestos: 16% × 0,7 = 11,2% > 11%. ROE = RO + (RO - kd)·D/PN baja |
| b) | **Verdadero**, porque KT = AC - PC = (PN + PNC) - ANC |
| c) | **Falso**, porque devengado |
| d) | **Falso**, porque la caja baja: paga ya las compras para vender más y cobra después. El compilado dice "no cambia", que también es falso |
| e) | **Falso**, porque usar VAE (o igualar vidas con el MCM) |
| f) | **Falso**, porque se pagan igual. Se decide con el pseudoequilibrio: si la contribución cubre los fijos propios |
| g) | **Verdadero** (discutible), porque es un costo fijo escalonado: no varía por unidad dentro del rango relevante; salta de nivel cuando se amplía la capacidad |
| h) | **Falso**, porque mide en cuánto tiempo se recupera (liquidez, riesgo). Ignora lo posterior al recupero: no mide cuánto valor se crea |
| i) | **Verdadero**, porque KTop = créditos + bienes de cambio + caja mínima − proveedores − otras deudas operativas |
| j) | **Falso**, porque devengado |

#### P2 · Problema I (departamento)

> [!quote]- Consigna
> El enunciado original es una imagen: está en la hoja «Préstamos y financiero» del Excel, arriba de la resolución.

**Datos**

| Dato | Valor |
|---|---|
| Monto | 1.500.000,00 |
| TNA | 30,00% |
| Capitalización | Semestral |
| Cuotas mensuales | 120 |
| Cuotas pagadas al precancelar | 36 |
| % precancelado | 50,00% |
| Penalidad | 6,00% |
| Nuevo préstamo: TNA (cap. mensual) | 20,00% |
| Nuevo préstamo: cuotas anuales (alemán) | 10 |
| Inflación anual | 37,00% |

**Auxiliar**

| Concepto | Valor |
|---|---|
| Tasa semestral = TNA/2 | 15,0000% |
| TEM = (1 + sem.)^(1/6) − 1 | 2,3567% |
| TEA nuevo = (1 + TNA/12)^12 − 1 | 21,9391% |

**1) Cuota**

| Cálculo | Valor |
|---|---|
| Cuota = PAGO/PMT(TEM; 120; −P) | 37.651,10 |

**2) Precancelación tras la cuota 36**

| Cálculo | Valor |
|---|---|
| Saldo tras 36: Bk = P(1+i)^k − C[(1+i)^k − 1]/i | 1.371.825,96 |
| Monto precancelado = 50% del saldo | 685.912,98 |
| Penalidad = 6% del precancelado | 41.154,78 |
| Total a pagar | 727.067,76 |
| Saldo que se renegocia | 685.912,98 |

**3) Nuevo préstamo alemán (anual)**

| Período | 1 | 2 |
|---|---|---|
| Amortización | 68.591,30 | 68.591,30 |
| Interés | 150.483,19 | 135.434,87 |
| Cuota | 219.074,49 | 204.026,17 |
| Saldo | 617.321,68 | 548.730,38 |

**4) Tasa real**

| Cálculo | Valor |
|---|---|
| Tasa real = (1 + TEA)/(1 + inflación) − 1 | -10,9934% |

**RESPUESTAS**

| Ítem | Respuesta |
|---|---|
| 1) Cuota | **37.651,10** |
| 2) Monto precancelado | **685.912,98** |
| 2) Penalidad | **41.154,78** |
| 2) Total que paga al banco | **727.067,76** |
| 3) Cuota 1 del nuevo préstamo | **219.074,49** |
| 3) Cuota 2 del nuevo préstamo | **204.026,17** |
| 4) Tasa real que cobra el banco | **-10,9934%** |

#### P3 · Problema II · Super Gas (planta de GLP)

> [!quote]- Consigna
> El enunciado original es una imagen: está en la hoja «Proyectos» del Excel, arriba de la resolución.

**DATOS**

| Dato | Valor |
|---|---|
| Toneladas de GLP por año | 10.000 |
| % al mercado local (mínimo) | 70,00% |
| Precio local ($/ton) | 500,00 |
| Precio exportación ($/ton) | 600,00 |
| Gas natural que se deja de vender (Mm3/ton) | 2,00 |
| Precio gas natural ($/Mm3) | 200,00 |
| Operarios anuales | 210.000,00 |
| Costos fijos anuales | 300.000,00 |
| Inversión: planta 1M + tanques 500k + cargadero 200k + instalación 100k | 1.800.000,00 |
| Vida útil contable (años) | 15 |
| Venta de la planta al final | 500.000,00 |
| Capital de trabajo | 500.000,00 |
| % de recupero del KT | 60,00% |
| Impuesto a las ganancias | 35,00% |
| TREMA | 15,00% |

**Costos NO relevantes**

- Consultor $300.000: costo hundido.
- Gas natural que se deja de vender (2 Mm3 por tonelada de GLP): SÍ va, es un ingreso que se pierde (flujo incremental).
- La instalación y puesta a punto ($100.000) se activa con la planta y se amortiza.

**FLUJO DE FONDOS DEL PROYECTO**

| Concepto | Año 0 | Años 1–14 (c/u) | Año 15 |
|---|---|---|---|
| Ventas GLP mercado local |  | 3.500.000,00 | 3.500.000,00 |
| Ventas GLP exportación |  | 1.800.000,00 | 1.800.000,00 |
| (–) Ventas de gas natural que se pierden |  | 4.000.000,00 | 4.000.000,00 |
| (–) Operarios |  | 210.000,00 | 210.000,00 |
| (–) Costos fijos |  | 300.000,00 | 300.000,00 |
| (–) Amortización |  | 120.000,00 | 120.000,00 |
| **= UAII (resultado operativo)** |  | 670.000,00 | 670.000,00 |
| (–) Impuesto a las ganancias |  | 234.500,00 | 234.500,00 |
| **= Utilidad neta** |  | 435.500,00 | 435.500,00 |
| (+) Amortización |  | 120.000,00 | 120.000,00 |
| **= Flujo operativo** |  | 555.500,00 | 555.500,00 |
| (–) Inversión | -1.800.000,00 | 0,00 | 0,00 |
| (–) Capital de trabajo | -500.000,00 | 0,00 | 0,00 |
| (+) Recupero de capital de trabajo (60%) | 0,00 | 0,00 | 300.000,00 |
| (+) Ahorro de IG por KT no recuperado | 0,00 | 0,00 | 70.000,00 |
| (+) Valor residual neto planta (VL = 0) | 0,00 | 0,00 | 325.000,00 |
| **= FLUJO DE FONDOS NETO** | -2.300.000,00 | 555.500,00 | 1.250.500,00 |
| Factor de actualización 1/(1+TREMA)^t | 1,0000 | varía | 0,1229 |
| Flujo de fondos descontado | -2.300.000,00 | Σ 3.179.946,20 | 153.679,55 |

**RESULTADOS**

| Ítem | Respuesta |
|---|---|
| VAN = suma de los flujos descontados | **1.033.625,76** |
| TIR | **23,4257%** |
| Recomendación | **Conviene invertir: VAN > 0 y TIR > TREMA** |

### 1C2018

#### P1 · V/F

| | Respuesta (columna B de la hoja P1) |
|---|---|
| a) | **Falso**, porque el Excel de 1C2018 responde V con la justificación de 11, que dice lo contrario |
| b) | **Verdadero**, porque activo corriente operativo menos proveedores, sueldos e impuestos a pagar; el resto se financia con fondos onerosos |
| c) | **Falso**, porque se pagan igual. Se decide con el pseudoequilibrio: si la contribución cubre los fijos propios |
| d) | **Falso**, porque entra caja por el aporte y sale por la compra: AC igual. Si el aporte es el bien mismo, tampoco cambia |
| e) | **Falso**, porque si es el cuadro mensual de noviembre, esas ventas se devengaron en octubre. Aclará el supuesto: en un ejercicio anual que incluye octubre, sí estarían |
| f) | **Falso**, porque el terreno es no corriente: el AC no cambia. La primera cuota vence dentro de los 12 meses, así que es PC: la liquidez baja o, si se toma todo como no corriente, queda igual. Nunca sube. El compilado dice que no hay vencimientos en el año, y la primera cuota vence justo al año |
| g) | **Falso**, porque baja Caja 50%, sube BU 100%: el activo sube 50% (sube también el pasivo) |
| h) | **Falso**, porque ignora el valor tiempo (el simple) y los flujos posteriores al recupero. Se elige por VAN |
| i) | **Falso**, porque ROA = margen × rotación de activos |
| j) | **Falso**, porque eso es el costo de oportunidad. Hundido = ya incurrido e irrecuperable |

#### P2 · Problema 1 (financiero)

> [!quote]- Consigna
> El enunciado original es una imagen: está en la hoja «Préstamos y financiero» del Excel, arriba de la resolución.

**Datos**

| Dato | Valor |
|---|---|
| a) Pago de hoy | 360,00 |
| a) Cuotas meses 1–6 | 180,00 |
| a) Cuotas meses 7–12 | 90,00 |
| a) Refuerzos meses 9 y 12 | 60,00 |
| a) Precio de contado | 1.790,00 |
| a) TNA (cap. mensual) | 8,00% |
| b) Préstamo francés | 20.300,00 |
| b) Tasa mensual | 2,00% |
| b) Cuotas | 6 |

**Auxiliar**

| Concepto | Valor |
|---|---|
| TEM = TNA/12 | 0,6667% |
| b) Cuota = PAGO/PMT(2%; 6; −20.300) | 3.624,07 |

**a) VP del plan en cuotas**

| Cálculo | Valor |
|---|---|
| VP cuotas 1–6 = VA/PV(TEM; 6; −180) | 1.055,24 |
| VP cuotas 7–12 (diferidas 6 meses) | 507,00 |
| VP refuerzos | 111,92 |
| VP total = hoy + VP1 + VP2 + VP3 | 2.034,16 |
| Descuento implícito = VP − contado | 244,16 |
| Descuento sobre el contado | 13,64% |

**b) Cuadro de marcha francés**

| Período | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Cuota | 3.624,07 | 3.624,07 | 3.624,07 | 3.624,07 | 3.624,07 | 3.624,07 |
| Interés | 406,00 | 341,64 | 275,99 | 209,03 | 140,73 | 71,06 |
| Amortización | 3.218,07 | 3.282,44 | 3.348,08 | 3.415,05 | 3.483,35 | 3.553,01 |
| Saldo | 17.081,93 | 13.799,49 | 10.451,41 | 7.036,36 | 3.553,01 | 0,00 |

| Cálculo | Valor |
|---|---|
| Total amortizado tras la 2ª cuota | 6.500,51 |

**RESPUESTAS**

| Ítem | Respuesta |
|---|---|
| a) VP del plan en cuotas | **2.034,16** |
| a) Descuento por pagar de contado | **244,16** |
| a) Descuento en % | **13,64%** |
| b) Total amortizado tras la 2ª cuota | **6.500,51** |

#### P3 · Problema 2 · máquina de 210.000

> [!quote]- Consigna
> El enunciado original es una imagen: está en la hoja «Proyectos» del Excel, arriba de la resolución.

**DATOS**

| Dato | Valor |
|---|---|
| Unidades por año | 16.000 |
| Precio unitario | 12,50 |
| Costo variable unitario | 5,00 |
| Gastos fijos nuevos | 40.000,00 |
| Máquina | 210.000,00 |
| Vida útil contable (años) | 3 |
| Valor de venta al final (10% del original) | 21.000,00 |
| Stock inicial de materia prima (KT) | 20.000,00 |
| % de recupero del stock | 70,00% |
| Impuesto a las ganancias | 35,00% |
| TREMA | 15,00% |

**Costos NO relevantes**

- Costos de estructura prorrateados $10.000/año: se pagan igual, no son incrementales.
- La máquina se amortiza en 3 años aunque el proyecto dura 5: en los años 4 y 5 no hay amortización.
- El 30% del stock que no se recupera es un quebranto: ahorra IG.

**FLUJO DE FONDOS DEL PROYECTO**

| Concepto | Año 0 | Años 1–3 (c/u) | Año 4 | Año 5 |
|---|---|---|---|---|
| Ventas |  | 200.000,00 | 200.000,00 | 200.000,00 |
| (–) Costos variables |  | 80.000,00 | 80.000,00 | 80.000,00 |
| (–) Costos fijos |  | 40.000,00 | 40.000,00 | 40.000,00 |
| (–) Amortización |  | 70.000,00 | 0,00 | 0,00 |
| **= UAII (resultado operativo)** |  | 10.000,00 | 80.000,00 | 80.000,00 |
| (–) Impuesto a las ganancias |  | 3.500,00 | 28.000,00 | 28.000,00 |
| **= Utilidad neta** |  | 6.500,00 | 52.000,00 | 52.000,00 |
| (+) Amortización |  | 70.000,00 | 0,00 | 0,00 |
| **= Flujo operativo** |  | 76.500,00 | 52.000,00 | 52.000,00 |
| (–) Inversión en máquina | -210.000,00 | 0,00 | 0,00 | 0,00 |
| (–) Capital de trabajo (stock inicial) | -20.000,00 | 0,00 | 0,00 | 0,00 |
| (+) Recupero de capital de trabajo (70%) | 0,00 | 0,00 | 0,00 | 14.000,00 |
| (+) Ahorro de IG por KT no recuperado | 0,00 | 0,00 | 0,00 | 2.100,00 |
| (+) Valor residual neto máquina (VL = 0) | 0,00 | 0,00 | 0,00 | 13.650,00 |
| **= FLUJO DE FONDOS NETO** | -230.000,00 | 76.500,00 | 52.000,00 | 81.750,00 |
| Factor de actualización 1/(1+TREMA)^t | 1,0000 | varía | 0,5718 | 0,4972 |
| Flujo de fondos descontado | -230.000,00 | Σ 174.666,72 | 29.731,17 | 40.644,20 |

**RESULTADOS**

| Ítem | Respuesta |
|---|---|
| VAN = suma de los flujos descontados | **15.042,09** |
| TIR | **17,7820%** |
| Recomendación | **Conviene invertir: VAN > 0 y TIR > TREMA** |

### 2C2010

#### P1 · V/F

| | Respuesta (columna B de la hoja P1) |
|---|---|
| a) | **Verdadero**, porque si hay deuda bancaria de corto plazo, sube el PC y baja el FM, pero las NOF no cambian |
| b) | **Verdadero**, porque días de inventario = 360 / rotación |
| c) | **Verdadero**, porque puede tener activos > pasivos pero poco activo corriente para lo que vence ya |
| d) | **Verdadero** (con condición), porque descontados a la tasa del préstamo, todos dan el monto prestado. A otra tasa difieren (el que paga más tarde tiene menor VP si la tasa de descuento es mayor) |
| e) | **Falso**, porque la depreciación fabril es costo de fabricación y no es caja |
| f) | **Falso**, porque eso es el costeo tradicional. ABC asigna por actividades con un *cost driver* para cada una (órdenes, tests, preparaciones). El compilado dice V |
| g) | **Verdadero**, porque zona B: mantenerlo a corto plazo |

#### P2 · Problema 1 (Huguito)

> [!quote]- Consigna
> La familia Chávez está planificando los estudios de su hijo Huguito, que ya tiene 15 años, y que dentro de 3 ingresará a la Universidad Kasojica de Buenos Aires. Los estudios, que durarán 7 años, deben pagarlos de antemano en efectivo, y tienen un costo de $60.000. Los padres no tienen ahorros en este momento, pero tienen una capacidad de ahorro de $500 mensuales, más $1.500 adicionales una vez por año. Deciden depositarlo en una caja de ahorros que otorga 6% nominal anual con capitalizaciones mensuales. Acuerdo con la universidad: la familia entregará todos los ahorros el día que Huguito ingrese, y el resto lo pagará su hijo cuando se haya recibido, en 24 cuotas mensuales. Este saldo se gravará con un interés del 10% efectivo anual.
> a) ¿Cuánto deberá pagar Huguito mensualmente una vez recibido?  b) Al año de recibido quiere saldar su deuda: ¿cuánto es la deuda al momento de cancelarla?

**Datos**

| Dato | Valor |
|---|---|
| Ahorro mensual | 500,00 |
| Ahorro anual adicional (fin de año) | 1.500,00 |
| TNA caja de ahorro | 6,00% |
| Capitalización | Mensual |
| Años de ahorro | 3 |
| Costo de los estudios | 60.000,00 |
| Años de carrera | 7 |
| Tasa de la universidad (TEA) | 10,00% |
| Cuotas mensuales | 24 |

**Auxiliar**

| Concepto | Valor |
|---|---|
| TEM ahorro = TNA/12 | 0,5000% |
| TEA ahorro = (1 + TEM)^12 − 1 | 6,1678% |
| TEM universidad = (1 + TEA)^(1/12) − 1 | 0,7974% |

**Ahorro al ingresar a la universidad**

| Cálculo | Valor |
|---|---|
| VF ahorro mensual = VF/FV(TEM; 36; −500) | 19.668,05 |
| VF ahorro anual = VF/FV(TEA; 3; −1.500) | 4.783,26 |
| Saldo a financiar = costo − ahorros | 35.548,69 |

**a) Cuota al recibirse**

| Cálculo | Valor |
|---|---|
| Saldo al recibirse = saldo·(1 + 10%)^7 | 69.274,34 |
| Cuota = PAGO/PMT(TEM; 24; −saldo) | 3.182,90 |

**b) Cancelación al año de recibido**

| Cálculo | Valor |
|---|---|
| Saldo tras 12 cuotas = VA/PV(TEM; 12; −cuota) | 36.286,56 |

**RESPUESTAS**

| Ítem | Respuesta |
|---|---|
| a) Cuota mensual | **3.182,90** |
| b) Deuda al año de recibido | **36.286,56** |

#### P3 · Problema 2 · NIKITA (silbatos)

> [!quote]- Consigna
> La empresa «NIKITA» analiza un proyecto presentado por una consultora. El estudio de mercado cuesta $100.000 y se abona dentro de un año. Además, la consultora cobrará, si se hace el proyecto, un 10% de las ventas. NIKITA podría ganar la licitación de FUPATODOS para proveer los silbatos oficiales durante 5 años: 10.000 silbatos anuales a $100 fijos. Si gana, podría vender 5.000 silbatos oficiales por año en casas de deportes a $150. Hay que invertir $1.000.000 en una máquina con vida útil técnica de 5 años y valor de mercado a los 5 años de $200.000 (vida útil contable 4 años, valor de rezago contable $100.000). Costos variables $50 por unidad. Gastos fijos de la nueva línea $200.000 anuales. La línea iría a un galpón de la empresa que hoy está alquilado a un tercero en $250.000 anuales. Las ventas serán 80% al contado y el resto se cobra al año. CV, GF y gastos de gratificación se pagan al contado. Trema 10%. IG 50%. Evalúe por VAN.

**DATOS**

| Dato | Valor |
|---|---|
| Silbatos FUPATODOS por año | 10.000 |
| Precio FUPATODOS | 100,00 |
| Silbatos casas de deporte | 5.000 |
| Precio casas de deporte | 150,00 |
| Comisión consultora (% ventas) | 10,00% |
| Costo variable unitario | 50,00 |
| Gastos fijos de la línea | 200.000,00 |
| Alquiler del galpón que se deja de cobrar | 250.000,00 |
| Máquina | 1.000.000,00 |
| Vida útil contable (años) | 4 |
| Valor de rezago contable | 100.000,00 |
| Valor de mercado al año 5 | 200.000,00 |
| Ventas a crédito (se cobran al año) | 20,00% |
| Impuesto a las ganancias | 50,00% |
| TREMA | 10,00% |

**Costos NO relevantes**

- Estudio de mercado $100.000: costo hundido (se paga igual, haya o no proyecto).
- Alquiler del galpón $250.000: SÍ va, como costo de oportunidad (es plata que se deja de cobrar).
- Comisión del 10% de las ventas: SÍ va (solo se paga si se hace el proyecto).

**FLUJO DE FONDOS DEL PROYECTO**

| Concepto | Año 0 | Año 1 | Años 2–4 (c/u) | Año 5 | Año 6 |
|---|---|---|---|---|---|
| Ventas |  | 1.750.000,00 | 1.750.000,00 | 1.750.000,00 |  |
| (–) Comisión consultora (10% ventas) |  | 175.000,00 | 175.000,00 | 175.000,00 |  |
| (–) Costos variables |  | 750.000,00 | 750.000,00 | 750.000,00 |  |
| (–) Gastos fijos |  | 200.000,00 | 200.000,00 | 200.000,00 |  |
| (–) Alquiler perdido (costo de oportunidad) |  | 250.000,00 | 250.000,00 | 250.000,00 |  |
| (–) Amortización |  | 225.000,00 | 225.000,00 | 0,00 |  |
| **= UAII (resultado operativo)** |  | 150.000,00 | 150.000,00 | 375.000,00 |  |
| (–) Impuesto a las ganancias |  | 75.000,00 | 75.000,00 | 187.500,00 |  |
| **= Utilidad neta** |  | 75.000,00 | 75.000,00 | 187.500,00 |  |
| (+) Amortización |  | 225.000,00 | 225.000,00 | 0,00 |  |
| **= Flujo operativo** |  | 300.000,00 | 300.000,00 | 187.500,00 |  |
| (–) Inversión en máquina | -1.000.000,00 | 0,00 | 0,00 | 0,00 | 0,00 |
| (–/+) Variación de capital de trabajo | 0,00 | -350.000,00 | 0,00 | 0,00 | 350.000,00 |
| (+) Valor residual neto máquina | 0,00 | 0,00 | 0,00 | 150.000,00 | 0,00 |
| **= FLUJO DE FONDOS NETO** | -1.000.000,00 | -50.000,00 | 300.000,00 | 337.500,00 | 350.000,00 |
| Factor de actualización 1/(1+TREMA)^t | 1,0000 | 0,9091 | varía | 0,6209 | 0,5645 |
| Flujo de fondos descontado | -1.000.000,00 | -45.454,55 | Σ 678.232,36 | 209.560,95 | 197.565,88 |

**CAPITAL DE TRABAJO**

| Concepto | Año 0 | Año 1 | Años 2–4 (c/u) | Año 5 | Año 6 |
|---|---|---|---|---|---|
| Créditos con clientes (20% ventas) | 0,00 | 350.000,00 | 350.000,00 | 350.000,00 | 0,00 |
| **= Capital de trabajo neto** | 0,00 | 350.000,00 | 350.000,00 | 350.000,00 | 0,00 |
| Variación de capital de trabajo | 0,00 | 350.000,00 | 0,00 | 0,00 | -350.000,00 |

**RESULTADOS**

| Ítem | Respuesta |
|---|---|
| VAN = suma de los flujos descontados | **39.904,64** |
| TIR | **11,0785%** |
| Recomendación | **Conviene invertir: VAN > 0 y TIR > TREMA** |

### 1C2009

#### P1 · V/F

| | Respuesta (columna B de la hoja P1) |
|---|---|
| 1a) | *Dé tres ejemplos de costos o gastos que se vuelcan en el Cuadro de Resultados, y que puedan no representar egresos de caja en un período dado.* → Amortizaciones y depreciaciones; CMV de mercadería comprada en otro período o a crédito; gastos devengados y no pagados (sueldos, intereses o impuestos a pagar); previsiones (incobrables). |
| 1b) | *Dé tres ejemplos de egresos financieros que puedan no aparecer en el Cuadro de Resultados en un período dado.* → Compra de bienes de uso; devolución de capital de un préstamo; pago de dividendos; compra de mercadería que queda en stock; pago de deudas o impuestos devengados en el período anterior; anticipos a proveedores. |
| 2) | *«Compradora» compra el 1/1/09 un equipo por $2.000, 50% al contado y el resto a 4 meses, devengando $20 de interés por mes que se pagan a fin de cada mes. A «Vendedora» el equipo le cuesta 1.200. Asientos del 1/1, 31/1, 28/2, 31/3, 30/4 y 1/5 para las dos.* → COMPRADORA. 1/1: Equipos 2.000 a Caja 1.000 y Documentos a pagar 1.000. 31/1, 28/2, 31/3 y 30/4: Intereses perdidos 20 a Caja 20. 1/5: Documentos a pagar 1.000 a Caja 1.000.  VENDEDORA. 1/1: Caja 1.000 y Documentos a cobrar 1.000 a Ventas 2.000; CMV 1.200 a Mercaderías 1.200 (resultado bruto 800). Cada fin de mes: Caja 20 a Intereses ganados 20. 1/5: Caja 1.000 a Documentos a cobrar 1.000. |
| 4) | *¿Qué tipo de empresa probablemente experimentará un bache financiero cuando se produzca una expansión de ventas? ¿Por qué? Explique ejemplificando qué sucede con las cobranzas y los pagos.* → La que vende a crédito y compra al contado (o paga antes de lo que cobra: ciclo de caja largo). Al crecer, paga hoy las compras y los costos del volumen nuevo y cobra recién a 30, 60 o 90 días: la caja baja aunque el resultado suba. Ej.: vende 100 a 60 días y compra 70 al contado; si pasa a vender 150, este mes paga 105 y sigue cobrando las ventas viejas de 100. |

#### P2 · puntos 3, 5 y 6 (los demás son teóricos: hoja «V-F por parcial»)

> [!quote]- Consigna
> 3) De una empresa se conocen: Disponibilidades al inicio del ejercicio $6. Ventas (todas a crédito) $200, Costo de ventas $100, Gastos generales (pagaderos al contado) $60, Amortizaciones $20, Utilidades $20, Inversión en activo fijo (al contado) $75, cobranzas $235, pago de deudas $90, pago de dividendos en efectivo $10, compras de mercaderías a crédito $105. No hay impuestos, ni aportes, ni dividendos en acciones. Calcular el saldo de disponibilidades al fin del ejercicio con el cuadro de origen y aplicación de fondos y verificar con el presupuesto de caja.
> 5) ¿Qué conviene más para invertir dinero a un año? a) 7,7% anual con capitalización trimestral, o b) 7,6% anual con capitalización semestral? ¿Por qué?
> 6) Determine el interés pagado en cada cuota de un préstamo de $20.000 en tres períodos al 2% por período. Método francés.
> (Los puntos 1, 2 y 4 son teóricos: están en la hoja «V-F por parcial».)

**Datos**

| Dato | Valor |
|---|---|
| Disponibilidades iniciales | 6,00 |
| Ventas (a crédito) | 200,00 |
| Costo de ventas | 100,00 |
| Gastos generales (contado) | 60,00 |
| Amortizaciones | 20,00 |
| Inversión activo fijo (contado) | 75,00 |
| Cobranzas | 235,00 |
| Pago de deudas | 90,00 |
| Dividendos en efectivo | 10,00 |
| Compras a crédito | 105,00 |
| 5a) TNA cap. trimestral | 7,70% |
| 5b) TNA cap. semestral | 7,60% |
| 6) Préstamo francés | 20.000,00 |
| 6) Tasa por período | 2,00% |
| 6) Períodos | 3 |

**Auxiliar**

| Concepto | Valor |
|---|---|
| Utilidad = V − CMV − GG − Amort | 20,00 |
| Cuota francés = PAGO/PMT(i; n; −P) | 6.935,09 |

**3) Origen y aplicación de fondos**

| Cálculo | Valor |
|---|---|
| Δ Créditos = ventas − cobranzas (baja: origen) | -35,00 |
| Δ Bienes de cambio = compras − CMV (sube: aplicación) | 5,00 |
| Δ Deudas = compras − pagos (sube: origen) | 15,00 |
| Disponibilidades finales (origen y aplicación) | 6,00 |
| Verificación: presupuesto de caja | 6,00 |

**5) Comparación de tasas**

| Cálculo | Valor |
|---|---|
| TEA a) = (1 + TNA/4)^4 − 1 | 7,9252% |
| TEA b) = (1 + TNA/2)^2 − 1 | 7,7444% |

**6) Cuadro de marcha francés**

| Período | 1 | 2 | 3 |
|---|---|---|---|
| Cuota | 6.935,09 | 6.935,09 | 6.935,09 |
| Interés | 400,00 | 269,30 | 135,98 |
| Amortización | 6.535,09 | 6.665,80 | 6.799,11 |
| Saldo | 13.464,91 | 6.799,11 | 0,00 |

**RESPUESTAS**

| Ítem | Respuesta |
|---|---|
| 3) Disponibilidades al fin del ejercicio | **6,00** |
| 3) Verificación con presupuesto de caja | **6,00** |
| 5) TEA de a) | **7,9252%** |
| 5) TEA de b) | **7,7444%** |
| 5) ¿Qué conviene? | **a) 7,7% trimestral: mayor TEA** |
| 6) Interés cuota 1 | **400,00** |
| 6) Interés cuota 2 | **269,30** |
| 6) Interés cuota 3 | **135,98** |

*El 1C2009 no tuvo proyecto: los puntos 1, 2 y 4 son teóricos (están en el P1).*


## Notas relacionadas

- [Formulario y Excel del segundo parcial](Economia%20-%202P%20-%20Formulario%20y%20Excel.md)
- [Guía de estudio y parciales](Economia%20-%202P%20-%20Gu%C3%ADa%20de%20estudio%20y%20parciales.md)
- [Cálculo financiero y valor tiempo del dinero](Economia%20-%20C%C3%A1lculo%20financiero%20y%20valor%20tiempo%20del%20dinero.md)
- [Materia - Economía](Materia%20-%20Economia.md)
