---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Economia.base|Economia]]"
Tags:
  - Resumen
  - Parcial
Created: 2026-10-27
Cuatri: "2C"
temas:
  - formulario
  - Excel financiero
  - información contable
  - índices financieros
  - costos y punto de equilibrio
  - tasas equivalentes
  - sistemas de amortización
  - evaluación de proyectos
  - VAN, TIR, VAE
---
# Segundo parcial de Economía: formulario y Excel

[Economía](Categories/Economia.base) · Va con [Guía de estudio y parciales](Economia%20-%202P%20-%20Gu%C3%ADa%20de%20estudio%20y%20parciales.md) · Plantilla: [Attachments/Economia - 2P - Plantillas Excel.xlsx](Attachments/Economia%20-%202P%20-%20Plantillas%20Excel.xlsx)

> [!tip] Formatos de respuesta del parcial (17/11)
> [Fórmulas clave y formatos de respuesta](Economia%20-%202P%20-%20F%C3%B3rmulas%20clave%20y%20formatos%20de%20respuesta.md): las fórmulas que más salen y cómo armar cada tabla (datos, auxiliar, cuadro de marcha, flujos, proyecto, KT, resultados) con el formato de entrega del 1C2026.

> [!tip] Todas las fórmulas en Excel (15/11)
> [Attachments/Economia - 2P - Todas las fórmulas.xlsx](Attachments/Economia%20-%202P%20-%20Todas%20las%20f%C3%B3rmulas.xlsx): las 95 fórmulas del bloque con explicación, cuándo y cómo usarlas, función de Excel, ejemplo, cuántas veces salieron en los 8 segundos parciales (1C2009 a 1C2026) y ejemplos con fórmulas vivas.

> [!info] Fuentes
> Presentaciones de la cátedra (información contable, análisis financiero, costos, VTD C2 2026, Eval Proy C2 2026), apunte EPI (§4.2, tres enfoques de FEO y FEE) y el Excel que usó el profesor en clase (`Book1.xlsx`: `NPV`, `IRR`, `PMT`, `PV` y VAE con `PMT`). El detalle teórico está en las notas de cada clase; acá va lo que necesitás tener a mano. Las fórmulas se probaron con los parciales: los números de ejemplo están verificados.

## Resumen

- **Para el ejercicio 1 (V/F):** devengado, qué mueve la caja, efecto de operaciones en el balance, KT, punto de equilibrio y ROE. Se justifica con la fórmula o el asiento (§1–§2).
- **Para el ejercicio 2:** convertí la tasa al período del pago, armá el cuadro y descontá a la tasa que corresponde (§3).
- **Para el ejercicio 3:** cuadro de resultados → impuesto → flujo de fondos → `VNA` + año 0 (§4).
- **Excel:** 12 funciones alcanzan (§5). La trampa más común es `VNA`/`NPV`: el primer valor del rango lo pone en t = 1, así que el año 0 se suma afuera.
- **A mano:** las justificaciones, el planteo (qué flujos van y qué tasa usar), las ecuaciones de valor con refuerzos y la conclusión escrita (§6).

## 1. Información contable

### Balance y resultados

$$\text{Activo} = \text{Pasivo} + \text{PN}$$

Activo por **liquidez**, pasivo por **exigibilidad**. Corriente = se realiza o vence dentro de 12 meses.

| Estado de resultados | |
|---|---|
| Ventas | devengadas, no cobradas |
| − Costo de la mercadería vendida | el stock va a resultados cuando **se vende** |
| = Utilidad bruta | |
| − Gastos de administración y comercialización | |
| = **EBITDA** | |
| − Amortizaciones | no es caja |
| = **EBIT** (resultado operativo) | |
| − Intereses | |
| = Utilidad antes de impuestos | |
| − Impuesto a las ganancias | |
| = **Utilidad neta** | los dividendos salen de acá, **no** son gasto |

**Devengado:** ingresos y gastos se registran cuando ocurre el hecho, no cuando se cobra o se paga. **Percibido** = caja.

### Cómo afecta cada operación (lo que más preguntan)

| Operación | Activo | Pasivo / PN | Resultado | Caja | Liquidez corriente |
|---|---|---|---|---|---|
| Compra de BU al contado | igual (Caja ↓, BU ↑) | igual | no | ↓ | ↓ (baja el AC) |
| Compra de BU 50% contado, 50% a plazo LP | ↑ 50% | Pasivo ↑ 50% | no | ↓ | ↓ |
| Compra de BU con deuda a 5 años | ↑ (no corriente) | ↑ (no corriente) | no | igual | igual; ↓ si hay cuotas dentro de 12 meses |
| Aporte de capital usado para comprar BU | ↑ | PN ↑ | no | entra y sale | igual |
| Compra de mercadería a 45 días | ↑ Bienes de cambio | ↑ Proveedores | **no** | igual | baja hacia 1 |
| Venta a crédito | ↑ Créditos, ↓ Bienes de cambio | PN ↑ por la utilidad | **sí** | igual | ↑ |
| Cobro de un crédito | igual (permuta) | igual | no | ↑ | igual |
| Amortización del mes | ↓ (BU neto) | PN ↓ | sí (gasto) | **igual** | igual |
| Pago de sueldos ya devengados | ↓ Caja | ↓ Sueldos a pagar | no (ya estaba) | ↓ | depende |
| Pago de dividendos | ↓ Caja | ↓ PN | **no** | ↓ | ↓ |

### Capital de trabajo

$$KT = AC - PC \qquad (\text{fondo de maniobra} = \text{parte del AC financiada con PN + pasivo no corriente})$$

$$KT_{op} = NOF = \text{caja mínima} + \text{créditos por ventas} + \text{bienes de cambio} - \text{proveedores} - \text{deudas operativas}$$

Las NOF pueden superar al KT: una deuda bancaria de corto plazo sube el PC (baja el KT) pero no toca las NOF. Desarrollo en [Capital de trabajo operativo y costos](Economia%20-%20Capital%20de%20trabajo%20operativo%20y%20costos.md) §1.

### Índices

| Índice                  | Fórmula                                      | Lectura                                                                              |
| ----------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------ |
| Liquidez corriente      | AC / PC                                      | > 1: el AC cubre lo que vence                                                        |
| Liquidez ácida (seca)   | (AC − bienes de cambio) / PC                 | sin depender de vender stock                                                         |
| Liquidez absoluta       | Disponibilidades / PC                        |                                                                                      |
| Endeudamiento           | Pasivo / Activo (o Pasivo / PN)              |                                                                                      |
| Cobertura de intereses  | EBIT / intereses                             | En la presentación se define con EBITDA pero se calcula con EBIT; la guía 5 usa EBIT |
| Rotación de inventarios | CMV / bienes de cambio                       | días de stock = 360 / rotación                                                       |
| Plazo de cobro          | créditos / ventas × 360                      |                                                                                      |
| Plazo de pago           | proveedores / compras × 360                  |                                                                                      |
| **Ciclo de caja**       | días de stock + días de cobro − días de pago | más días = peor                                                                      |
| Margen neto             | UN / ventas                                  |                                                                                      |
| Rotación de activos     | ventas / activo                              |                                                                                      |
| **ROA**                 | margen × rotación                            | por eso el margen solo no alcanza                                                    |
| **ROE (Du Pont)**       | margen × rotación × Activo/PN                |                                                                                      |

**Apalancamiento:**

$$ROE = RO + \left(RO - k_d(1-t)\right)\frac{D}{PN}$$

La deuda sube el ROE **solo si** el rendimiento operativo después de impuestos supera el costo de la deuda después de impuestos. Ejemplo de 2C2018: $16\% \times 0{,}7 = 11{,}2\% > 11\%$ → el ROE baja.

**Flujo de caja libre:** $FCL = EBIT(1-t) + \text{Amort} - \text{inversión en BU} - \Delta KT$. Puede ser negativo en una empresa sana que invierte.

## 2. Costos y punto de equilibrio

| Concepto | Definición corta |
|---|---|
| Fijo | No cambia con el volumen en el rango relevante (por unidad, baja). **Escalonado**: salta si se amplía la capacidad (alquiler de más superficie) |
| Variable | Total proporcional al volumen; unitario constante |
| Hundido | Ya se gastó y no se recupera: **no** entra en ninguna decisión |
| De oportunidad | Lo que se deja de ganar por usar el recurso en esto: **sí** entra |
| Costo del producto (fabricación) | MP + MOD + GGF; pasa por el inventario. Incluye depreciación fabril (no es caja) |
| Costo del período | Administración, comercialización, finanzas: van directo a resultados |

**Absorción vs directo:** la única diferencia son los GGF **fijos**. Absorción los mete en el producto; directo los manda al período. Si se produce más de lo que se vende, absorción muestra **más** utilidad.

**ABC:** recursos → actividades → productos, con un *cost driver* por actividad. El tradicional reparte todo con **una** base de volumen (horas-hombre, horas-máquina). ABC suele mostrar que los productos especiales de bajo volumen cuestan más.

**Punto de equilibrio:**

$$MC = p - c_v \qquad Q^* = \frac{CF}{p - c_v} \qquad \$^* = \frac{CF}{1 - c_v/p}$$

| Si… | MC | Q* |
|---|---|---|
| ↑ CF | igual | ↑ |
| ↓ CF | igual | ↓ |
| ↓ $c_v$ | ↑ | ↓ |
| ↑ $c_v$ | ↓ | ↑ |
| ↑ p | ↑ | ↓ |

**Pseudoequilibrio** (¿discontinuar un producto?): $Q_{pseudo} = F_{propios}/(p - c_v)$, $Q_{eq} = (F_{propios} + F_{estructura})/(p - c_v)$. Entre los dos, el producto cubre lo suyo y aporta a la estructura: **mantenerlo** a corto plazo. Los fijos de estructura prorrateados no cuentan para eliminarlo.

## 3. Cálculo financiero

### Tasas

| Qué | Fórmula | Excel |
|---|---|---|
| TNA → tasa del subperíodo | $i_m = TNA/m$ | `=TNA/12` |
| TEA desde TNA | $TEA = (1 + TNA/m)^m - 1$ | `=INT.EFECTIVO(TNA;m)` o `=(1+TNA/m)^m-1` |
| TEA → tasa de *p* períodos por año | $i_p = (1+TEA)^{1/p} - 1$ | `=(1+TEA)^(1/12)-1` |
| Tasas equivalentes en general | $(1+i_1)^{n_1} = (1+i_2)^{n_2}$ | |
| Para *d* días (año 365) | $(1+TEA)^{d/365} - 1$ | |
| Tasa adelantada (descuento) | $d = \dfrac{i}{1+i}$ | |
| **Real (Fisher)** | $r = \dfrac{1+i}{1+\pi} - 1$ | `=(1+i)/(1+pi)-1` |

> [!warning] La tasa tiene que ser del mismo período que el pago
> Cuotas mensuales → TEM. Cuotas anuales → TEA. Si te dan "TNA 30% con capitalización semestral" y cuotas mensuales: TES = 15% → TEA = 32,25% → TEM = 2,3567% (2C2018). Si te dan "TNA 28% con capitalización mensual": TEM = 28%/12 = 2,333% directo (2C2024).

### Valor presente y futuro

| Flujo | Valor presente |
|---|---|
| Un pago en *n* | $VP = \dfrac{F}{(1+i)^n}$ |
| Renta vencida de *n* cuotas *C* | $VP = C\,\dfrac{1-(1+i)^{-n}}{i} = C \cdot a_{\overline{n}|i}$ |
| Renta adelantada | $VP = C \cdot a_{\overline{n}|i} \cdot (1+i)$ |
| Valor futuro de una renta | $VF = C\,\dfrac{(1+i)^n - 1}{i}$ |
| Perpetuidad | $VP = C / i$ (un período antes del primer pago) |
| Perpetuidad creciente | $VP = C_1 / (i - g)$ |
| Renta diferida *k* períodos | $VP = C\,a_{\overline{n}|i} / (1+i)^k$ |
| Cuotas con refuerzos | $P = X\left[a_{\overline{n}|i} + k \sum_r (1+i)^{-t_r}\right]$, despejar X |

### Sistemas de amortización

| | Cuota | Interés de la cuota *k* | Amortización | Saldo después de *k* |
|---|---|---|---|---|
| **Francés** | $C = P\dfrac{i}{1-(1+i)^{-n}}$ constante | $S_{k-1}\cdot i$ | $C - I_k$ (crece) | $S_k = C\,a_{\overline{n-k}|i} = P(1+i)^k - C\dfrac{(1+i)^k-1}{i}$ |
| **Alemán** | $P/n + S_{k-1}\,i$ (baja) | $S_{k-1}\cdot i$ | $P/n$ constante | $P - k\,P/n$ |
| **Americano / bullet** | solo interés; capital al final | $P\cdot i$ | todo en *n* | $P$ |
| **Directo** | interés sobre el capital **original** | $P \cdot i$ siempre | $P/n$ | — (su tasa efectiva es mayor que la publicada) |

- Total amortizado hasta *k* = $P - S_k$.
- **Precancelar o refinanciar:** el saldo es el VP de las cuotas que faltan **a la tasa del préstamo**. Penalidad = % × monto precancelado. El nuevo préstamo se arma sobre ese saldo.
- **¿Conviene refinanciar?** Compará el saldo que debías con el VP de las nuevas cuotas descontadas a la tasa del préstamo viejo (1C2025: 147.504,17 < 150.000 → sí).
- **Comparar formas de pago:** VP de cada alternativa a la **tasa de oportunidad** (lo que rinde tu plata). Gana la de menor VP de pagos (2C2024).
- **Costo efectivo de un préstamo:** TIR del flujo neto (lo que recibís, descontadas comisiones, contra lo que pagás). `=TASA(n;-C;P)` si las cuotas son iguales.
- A la tasa del préstamo, el VP de los pagos de francés, alemán y americano es el mismo: el monto prestado.

## 4. Evaluación de proyectos

### Qué entra en el flujo

| Partida | ¿Entra? | Por qué |
|---|---|---|
| Estudio de mercado o consultoría ya hecha (aunque se pague después) | **No** | Hundido |
| Comisión que se paga solo si se hace el proyecto | Sí | Incremental |
| Recurso propio que se podría alquilar o vender | Sí, como costo | Oportunidad |
| Ventas que se pierden de otro producto | Sí, restando | Incremental (canibalización) |
| Fijos de estructura prorrateados | No | Se pagan igual |
| Intereses del préstamo | No | El costo de financiarse ya está en la tasa |
| Amortización | Solo por el impuesto | No es caja |
| Flete, instalación, puesta a punto | Sí, en la inversión en BU | Se amortizan |
| Capacitación como gasto | Sí, como gasto deducible | |
| Capital de trabajo (stock inicial, repuestos, créditos por ventas a plazo) | Sí | Sale al inicio y se recupera al final |
| Suba de precio que pasa igual con o sin proyecto | No | No es incremental |

### Cuentas auxiliares

$$\text{Amortización anual} = \frac{\text{Inversión BU} - VRC}{VUC} \quad (\text{solo durante la vida contable})$$

$$\text{Valor libro al final} = \text{Inv} - \text{Amort} \times \min(VUC, N)$$

$$\text{Resultado por venta del BU} = VRM - \text{valor libro} \quad (\text{gravado; si es negativo, ahorra impuesto})$$

$$\text{Pérdida de KT} = KT\,(1 - \%\text{recupero}) \quad (\text{deducible})$$

### Los tres enfoques (apunte EPI §4.2)

| | FEO (operativo) | FEE (venta de BU o recupero de KT) |
|---|---|---|
| Ascendente | $UN + A$ | $UN + VL$ |
| Descendente | $V - CV - GF - IG$ | $VM - IG$ |
| Fiscal | $(V - CV - GF)(1-t) + t\cdot A$ | $VM(1-t) + t \cdot VL$ |

Los tres dan lo mismo. El fiscal muestra el **escudo fiscal** $t \cdot A$: por eso amortizar más rápido sube el VAN. En el Excel conviene la versión de las resoluciones: **flujo = EBITDA − impuesto − inversiones + venta de BU + recupero de KT**, donde el impuesto sale del cuadro de resultados (que incluye amortización, resultado por venta y pérdida de KT).

### Esquema del Excel (el de todas las resoluciones)

1. **Datos** (cada número del enunciado en una celda).
2. **Auxiliar:** base amortizable, amortización anual, resultado por venta, pérdida de KT, ingresos netos incrementales.
3. **Cuadro de resultados** por año: ventas − costos = EBITDA; − amortización; + resultado venta BU; − pérdida KT = EBIT; − IG = utilidad neta.
4. **Flujo de fondos** por año: EBITDA − IG − inversión BU + venta BU − KT + recupero KT.
5. **VAN** `=VNA(TREMA;año1:añoN)+año0` y decisión escrita.

### Criterios

| Criterio | Fórmula | Regla | Ojo |
|---|---|---|---|
| **VAN** | $\sum FF_t/(1+i)^t$ | > 0 acepta | Depende de la tasa; mide $ de hoy |
| **TIR** | tasa con VAN = 0 | > TREMA acepta (si es inversión) | Varias TIR si el flujo cambia de signo más de una vez; ignora la escala; en desinversión la regla se invierte |
| TIR incremental | TIR de (B − A) | > TREMA → el más grande | Resuelve el conflicto VAN/TIR en excluyentes |
| TIRM / TER | egresos a 0 con tasa de financiamiento, ingresos a N con TREMA | > TREMA | Corrige la reinversión a la TIR |
| Recupero simple | año en que el acumulado pasa a ≥ 0 | menor = menos riesgo | Ignora valor tiempo y lo posterior |
| Recupero descontado | ídem con flujos descontados | | Ignora lo posterior: no mide rentabilidad |
| **VAE** | $VAN / a_{\overline{n}|i}$ | mayor | Para **vidas distintas** (o costo anual equivalente) |
| Índice de rentabilidad | $1 + VAN/I$ | > 1 | Para ordenar con presupuesto limitado |
| TCR | utilidad promedio / inversión promedio | | Contable, sin valor tiempo |
| Máxima exposición | mínimo del acumulado | | Cuánto hay que financiar |

**Interpolación del recupero:** si al final del año *k* el acumulado es −10 y el flujo del año *k*+1 es 30, recupero = $k + 10/30$.

**Tasa:** flujos nominales con tasa nominal, reales con real, en dólares con tasa en dólares. $WACC = \frac{E}{V}K_e + \frac{D}{V}K_d(1-t)$.

**Sensibilidad** ("¿cuánto puede subir un gasto anual hasta que el VAN sea 0?"):

$$\Delta_{max} = \frac{VAN}{(1-t)\,a_{\overline{N}|i}}$$

1C2025: $3.923{,}29 / (0{,}7 \times 3{,}3522) = 1.671{,}97$ → alquiler máximo **6.171,97**. En Excel: **Buscar objetivo**.

**Reemplazo:** vida económica = la *n* que minimiza el costo anual equivalente después de impuestos.

## 5. Excel

### Las funciones que alcanzan

El profesor usó en clase `NPV`, `IRR`, `PMT` y `PV` (Excel en inglés). En Excel en español se llaman distinto y el separador es `;` en lugar de `,`.

| Español | Inglés | Para qué | Ejemplo verificado |
|---|---|---|---|
| `VNA(tasa;rango)` | `NPV` | VP de flujos desde t = 1 | `=VNA(15%;G41:K41)+F41` → VAN LAUNI 3.923,29 |
| `TIR(rango)` | `IRR` | TIR (rango desde el año 0) | LAUNI 31,96% |
| `PAGO(tasa;n;-va)` | `PMT` | Cuota francesa; también VAE | `=PAGO(2,3567%;120;-1500000)` → 37.651,10 |
| `VA(tasa;n;-pago)` | `PV` | VP de una renta; **saldo** de un francés | `=VA(2,3567%;84;-37651,10)` → 1.371.825,96 |
| `VF(tasa;n;-pago;-va)` | `FV` | Valor futuro de ahorros | 2C2010: 500/mes 36 meses al 0,5% → 19.668,05 |
| `TASA(n;-pago;va)` | `RATE` | Tasa de un préstamo con cuota fija | 1C2023: 3,232% |
| `NPER(tasa;-pago;va)` | `NPER` | Cuántas cuotas | VTD 4e: 46,64 |
| `PAGOINT(tasa;k;n;-va)` | `IPMT` | Interés de la cuota *k* (francés) | |
| `PAGOPRIN(tasa;k;n;-va)` | `PPMT` | Amortización de la cuota *k* | |
| `INT.EFECTIVO(tna;m)` | `EFFECT` | TNA → TEA | 28%, 12 → 31,888% |
| `TASA.NOMINAL(tea;m)` | `NOMINAL` | TEA → TNA | |
| `TIRM(rango;tasa_fin;tasa_reinv)` | `MIRR` | TIR modificada | |
| `SUMAPRODUCTO` | `SUMPRODUCT` | VP con factores (refuerzos) | |
| Buscar objetivo | Goal Seek | Sensibilidad: VAN = 0 cambiando un dato | Datos → Análisis de hipótesis |

### Trampas

1. **`VNA`/`NPV` no incluye el año 0.** Siempre `=VNA(i;año1:añoN)+año0`. Si metés el año 0 en el rango, descuenta todo un período de más.
2. **Signos.** `PAGO`, `VA` y `VF` devuelven negativo si el monto va positivo. Poné el monto con `-` adentro para que la cuota salga positiva.
3. **Tasa y *n* en el mismo período.** Cuota mensual → TEM y *n* en meses.
4. **No redondees** pasos intermedios: referenciá la celda.
5. **Referencias absolutas** (`$C$29`) en tasas y datos para arrastrar las fórmulas por los años.
6. **TIR con más de un cambio de signo**: puede dar una de varias. Mirá el VAN.
7. **Formato %**: 0,15 y 15% son lo mismo; escribir 15 en una celda de tasa da 1.500%.
8. Si Excel te marca error en `=VNA(0,15;...)`, probablemente el separador decimal es coma y el de argumentos `;`.

### Recetas

```
TEA → TEM:               =(1+TEA)^(1/12)-1
TNA cap. mensual → TEA:  =(1+TNA/12)^12-1
Cuota francés:           =PAGO(i;n;-P)
Saldo tras k cuotas:     =VA(i;n-k;-cuota)
Cuota alemán k:          =P/n + (P - (k-1)*P/n)*i
VP de cuotas irregulares: =VNA(i;pagos_mes1:mesN)+pago_mes0
Factor de descuento:     =1/(1+i)^t
Real (Fisher):           =(1+i)/(1+inflacion)-1
VAN:                     =VNA(TREMA;FF1:FFN)+FF0
TIR:                     =TIR(FF0:FFN)
VAE:                     =PAGO(TREMA;N;-VAN)
Recupero (acumulado):    =celda_anterior + flujo_del_año
```

### La plantilla

[Attachments/Economia - 2P - Plantillas Excel.xlsx](Attachments/Economia%20-%202P%20-%20Plantillas%20Excel.xlsx): celdas amarillas = datos, celestes = resultados. Cada hoja viene cargada con un parcial y da el resultado verificado:

| Hoja | Qué hace | Cargado con |
|---|---|---|
| Tasas | TNA → TEA → tasa de cualquier período, días, Fisher | 28% cap. mensual, 37% de inflación |
| Frances | Cuadro hasta 120 cuotas, saldo y amortizado tras *k*, control con `IPMT`/`PPMT` | 2C2018: 37.651,10 y saldo 1.371.825,96 |
| Aleman | Cuadro hasta 120 cuotas | 1C2025: 82.498,31 y 80.623,73 |
| VP_alternativas | Contado con descuento vs cuotas con refuerzos vs alemán, a la tasa de oportunidad | 2C2024: A 26.229.902, B 28.790.189, C 29.729.705 |
| Proyecto | Cuadro de resultados + flujo hasta 10 años, VAN, TIR, VAE, IR, recuperos, sensibilidad | 1C2025: VAN 3.923,29. Probada también con 1C2018 (15.042,09) y 2C2024 (3.293,78) |

> [!tip] Usala para practicar, no para copiar
> Primero armá cada parcial en una hoja en blanco. Después comparalo con la plantilla. En el parcial vas a tener que escribirlo vos, y lo que más tiempo lleva es decidir qué flujos van.

## 6. Qué hacer a mano (o escrito en una celda)

| Qué | Por qué no alcanza con Excel |
|---|---|
| **Justificar cada V/F** | Sin justificación se anula. Una línea con fórmula o asiento |
| **Decidir qué flujos van** (hundidos, oportunidad, incrementales, prorrateados) | Es donde está el puntaje del ejercicio 3. Escribí al lado del dato "hundido: no va" |
| **Línea de tiempo** de pagos (t = 0 o vencida, refuerzos, cuándo se recupera el KT) | La mayoría de los errores son de período |
| **Elegir la tasa** (préstamo vs oportunidad vs TREMA) y convertirla | Excel no sabe cuál corresponde |
| **Ecuación de valor con refuerzos** | Planteala escrita antes de calcular (la resolución de 2C2024 pegó la fórmula como imagen) |
| **Conclusión** ("Se acepta porque VAN = 3.923 > 0", "conviene A porque su VP de pagos es el menor", "el VA positivo significa que la operación le dejó $2.049 a favor") | Lo piden casi siempre |
| **Sensibilidad con la fórmula cerrada** | Sirve de control de Buscar objetivo; la resolución de 1C2025 lo hizo "a mano" |
| Interpretar el significado del VAN y de un VA | Pregunta típica de cierre |

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [Guía de estudio y parciales](Economia%20-%202P%20-%20Gu%C3%ADa%20de%20estudio%20y%20parciales.md) — parciales resueltos y verificados, banco de V/F corregido, ejercicios recomendados y respuestas de la guía.
- [Información contable 2: registración y guía 5](Economia%20-%20Informaci%C3%B3n%20contable%202%20-%20Registraci%C3%B3n%20y%20gu%C3%ADa%205.md) — índices y guía 5 resuelta.
- [Capital de trabajo operativo y costos](Economia%20-%20Capital%20de%20trabajo%20operativo%20y%20costos.md) — NOF, sistemas de costeo, pseudoequilibrio.
- [Cálculo financiero y valor tiempo del dinero](Economia%20-%20C%C3%A1lculo%20financiero%20y%20valor%20tiempo%20del%20dinero.md) — teoría de tasas y préstamos, CFT.
- [Materia - Economía](Materia%20-%20Economia.md)

<!-- notas-relacionadas:fin -->
