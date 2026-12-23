---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Economia.base|Economia]]"
Tags:
  - Clase
Created: 2026-11-05
Cuatri: "2C"
temas:
  - análisis financiero
  - estados contables
  - análisis vertical
  - análisis horizontal
  - análisis de tendencias
  - comparación con la industria
  - índices de liquidez
  - liquidez corriente, ácida y absoluta
  - índices operativos
  - rotación de inventarios
  - período de cobranza
  - período de pago
  - ciclo de caja
  - rotación de activos
  - endeudamiento
  - cobertura de intereses
  - rentabilidad
  - margen bruto, operativo y neto
  - ROA
  - ROE
  - BEP
  - índices de valor de mercado
  - PER
  - P/BV
  - rendimiento para el accionista
  - Du Pont
  - apalancamiento financiero
  - caso ALUAR
---
# Análisis financiero e índices

[Economía](Categories/Economia.base)

> [!info] Fuente
> Presentación de la cátedra (archivado en `Pasados/A4C1/Economia/teoricas/contabilidad/4_Análisis Financiero_IF 2025.pdf`) (50 diapositivas), con el caso **ALUAR** (ejercicio julio 2024 – junio 2025) y un anexo de contexto económico a junio de 2026. En el cronograma no figura como clase aparte: es material del bloque de información contable (6 y 13/10), y la [nota de la guía 5](Economia%20-%20Informaci%C3%B3n%20contable%202%20-%20Registraci%C3%B3n%20y%20gu%C3%ADa%205.md) ya usa sus definiciones. Nota armada el 5/11/2026. **Todos los índices del caso se recalcularon en Python**; los que no coinciden están marcados con `[!bug]`.

## Resumen

Las cifras de los estados contables dicen poco solas: hay que **reorganizarlas** y **compararlas**. El análisis financiero mira **equilibrio financiero, rentabilidad y potencial de crecimiento** con cinco familias de índices (liquidez, operativos, deuda/cobertura, rentabilidad y mercado), y los combina con **Du Pont** para ver de dónde sale el ROE.

## Para qué y para quién

Preguntas que responde: ¿cómo está mi empresa financieramente? ¿gano o pierdo? ¿gasto de más? ¿mis márgenes son adecuados? ¿puedo cubrir mis deudas? ¿hasta dónde puedo endeudarme? ¿me convendría estar en otro negocio?

**Proceso:** (1) evaluar la información, (2) adaptarla al formato de análisis, (3) analizar económica y financieramente.

**Propósitos:** medir la solidez de la estructura financiera; diagnosticar liquidez, rentabilidad y riesgo; fijar metas y restricciones a los administradores (accionistas y acreedores); analizar competidores; y servir de etapa previa al planeamiento (dónde estamos y cómo llegamos).

**Usuarios:** acreedores comerciales (corto plazo), tenedores de bonos (largo plazo), accionistas, gerencia y entes gubernamentales.

## Contra qué se compara

- **Tendencias:** los índices de la misma empresa en el pasado y los esperados a futuro.
- **Industria:** empresas similares o promedios del sector (la presentación muestra una tabla de Compustat: Apple, HP, Home Depot, Walmart, etc.).

**Precauciones de la cátedra:**

1. Conocer la naturaleza del negocio.
2. No usar reglas aproximadas iguales para todas las industrias.
3. Mirar la **dispersión**, no solo la media del sector.
4. Toda una industria puede estar por debajo de lo satisfactorio.
5. Puede haber comparaciones no homogéneas (tamaño, datos no estandarizados).
6. **Un solo índice nunca alcanza.**
7. Tener en cuenta la estacionalidad.
8. Calcular solo los índices que hacen falta.

## Análisis vertical y horizontal

| | Vertical | Horizontal |
|---|---|---|
| Qué hace | Relaciona cada cuenta de **un** estado con un total (activo total, ventas) | Compara **dos o más** estados: variación de cada cuenta entre períodos |
| Tipo | **Estático** | **Dinámico** |
| Muestra | Estructura de activos, financiamiento, márgenes, política de la empresa | Crecimiento de activos, fuentes de financiación, ingresos y egresos |

### Caso ALUAR (millones de ARS, moneda homogénea RT 6 / NIC 29)

ALUAR: única planta de aluminio primario del país (Puerto Madryn, 460.000 t/año, 84% exportado). Ejercicio cerrado en junio de 2025.

| Balance | FY2025 | % AT | FY2024 | % AT | Var. |
|---|---|---|---|---|---|
| Activo corriente | 1.470.164 | 52,2% | 1.699.343 | 61,9% | −13,5% |
| · Disponibilidades | 98.948 | 3,5% | 373.076 | 13,6% | −73,5% |
| · Créditos comerciales | 80.168 | 2,8% | 123.296 | 4,5% | −35,0% |
| · Inventarios | 1.142.057 | 40,6% | 1.006.946 | 36,7% | +13,4% |
| Activo no corriente | 1.345.559 | 47,8% | 1.047.690 | 38,1% | +28,4% |
| **Activo total** | **2.815.723** | 100% | **2.747.033** | 100% | +2,5% |
| Pasivo corriente | 601.364 | 21,4% | 344.895 | 12,6% | +74,4% |
| · Deuda financiera CP | 433.391 | 15,4% | 91.084 | 3,3% | +375,8% |
| Pasivo no corriente | 628.038 | 22,3% | 820.347 | 29,9% | −23,5% |
| · Deuda financiera LP | 417.391 | 14,8% | 707.682 | 25,8% | −41,0% |
| Pasivo total | 1.229.402 | 43,7% | 1.165.243 | 42,4% | +5,5% |
| **Patrimonio neto** | **1.586.320** | 56,3% | **1.581.790** | 57,6% | +0,3% |

| Resultados | FY2025 | % ventas | FY2024 | % ventas | Var. |
|---|---|---|---|---|---|
| Ventas | 1.562.412 | 100% | 1.723.793 | 100% | −9,4% |
| Costo de ventas | −1.325.025 | −84,8% | −1.394.283 | −80,9% | −5,0% |
| **Ganancia bruta** | 237.387 | 15,2% | 329.510 | 19,1% | −28,0% |
| Gastos de administración | −53.000 | −3,4% | −30.000 | −1,7% | |
| Otros resultados operativos | −52.444 | −3,4% | −12.352 | −0,7% | |
| **EBIT** | 131.943 | 8,4% | 287.158 | 16,7% | −54,0% |
| Resultados financieros | −48.313 | −3,1% | −76.158 | −4,4% | |
| **EBT** | 83.630 | 5,4% | 211.000 | 12,2% | −60,4% |
| Impuesto a las ganancias | −76.117 | −4,9% | −88.948 | −5,2% | |
| **Resultado neto** | **7.513** | 0,5% | **122.052** | 7,1% | −93,8% |

Lo que se lee: la deuda de largo plazo **pasó al corto** (deuda financiera CP +342.307), la caja se desplomó, se invirtió en planta (+29%) y la ganancia casi desapareció. El impuesto se comió el 91% del EBT (76.117 / 83.630).

## 1. Liquidez: ¿puede pagar lo de corto plazo?

| Índice | Fórmula | ALUAR FY2025 | FY2024 | Referencia de la cátedra |
|---|---|---|---|---|
| Liquidez corriente | AC / PC | **2,44** | 4,93 | 1,5 – 2,5 |
| Prueba ácida | (AC − inventarios) / PC | **0,55** | 2,01 | > 1 |
| Liquidez absoluta | Disponibilidades / PC | **0,16** | 1,08 | 0,1 – 0,5 |

La corriente es una medida cruda; la ácida es más correcta porque saca el rubro menos líquido. ALUAR depende de vender stock: los inventarios son el **78% del AC**. Lo mitiga que el aluminio es un commodity con mercado líquido.

> [!bug] Errores de la diapositiva de liquidez
> - **Liquidez absoluta:** la diapositiva dice **0,22x**, pero 98.948 / 601.364 = **0,16x**.
> - **Ácida FY2024:** dice 1,87x; (1.699.343 − 1.006.946) / 344.895 = **2,01x**.
> - **Inventarios / AC:** dice 81%; 1.142.057 / 1.470.164 = **78%**.

## 2. Operativos: ¿usa bien los activos?

| Índice | Fórmula | ALUAR FY2025 | FY2024 |
|---|---|---|---|
| Rotación de inventarios | Costo de ventas / inventario promedio | 1,23 → **296 días** | |
| Período de cobranza (DSO) | Créditos por ventas × 365 / ventas a crédito | **19 días** (rotación 19,5) | 26 días |
| Período de pago | Deudas comerciales × 365 / compras (o costo de ventas) | 31 días | 39 días |
| Rotación de activos | Ventas / activo total | **0,55** | 0,63 |

**Ciclo de caja operativo** = días de inventario + días de cobro − días de pago. La diapositiva da $315 + 19 - 31 = 303$ días: ciclo larguísimo, típico del aluminio primario.

> [!bug] Errores de la diapositiva de operativos
> - **Días de inventario:** dice "1,23x ajustado → 315 días". Con el inventario **promedio** (1.074.502) la rotación es 1,23 y da **296 días**. Los 315 días salen de usar el inventario **final** (1.325.025 / 1.142.057 = 1,16 → 315). Con el promedio, el ciclo de caja queda en ≈ 284 días.
> - **Rotación de activos:** dice "mejoró la rotación de activos", pero **bajó** de 0,63 a 0,55.
> - Los días de pago no se pueden verificar: el balance resumido no separa las deudas comerciales.

## 3. Deuda y cobertura: ¿puede con el largo plazo y los intereses?

| Índice | Fórmula | ALUAR FY2025 | FY2024 |
|---|---|---|---|
| Endeudamiento total | Pasivo total / activo | **43,7%** | 42,4% |
| Endeudamiento corriente | Pasivo corriente / activo | 21,4% | 12,6% |
| Pasivo / PN | | 0,78 | 0,74 |
| Solvencia | PN / activo | 56,3% | 57,6% |
| Deuda financiera / PN | 850.782 / 1.586.320 | 0,54 | 0,50 |
| **Cobertura de intereses (TIE)** | EBIT / intereses | **2,73** | 3,77 |

> [!bug] Cobertura de intereses: dos definiciones
> La diapositiva de definiciones usa **EBITDA / intereses**; la del caso calcula **EBIT / intereses**, y además usa los resultados financieros netos (48.313) como "intereses". La guía 5 y el [Formulario](Economia%20-%20Formulario.md) usan EBIT. En un parcial, aclarar cuál se usa. (Deuda financiera / PN de FY2024: la diapositiva dice 0,49; da 0,505.)

## 4. Rentabilidad: ¿gana lo suficiente?

| Índice | Fórmula | ALUAR FY2025 | FY2024 |
|---|---|---|---|
| Margen bruto | Ganancia bruta / ventas | 15,2% | 19,1% |
| Margen operativo | EBIT / ventas | 8,4% | 16,7% |
| **Margen neto** | Resultado neto / ventas | **0,48%** | 7,1% |
| ROA | Resultado neto / activo | 0,27% | 4,4% |
| **ROE** | (Resultado neto − dividendos preferidos) / PN | **0,47%** | 7,7% |
| **BEP** (rentabilidad operativa) | EBIT / activo | 4,7% | 10,5% |

El **BEP** mide el rendimiento operativo **independientemente de cómo se financia** la empresa (no tiene intereses ni impuestos). FY2025 fue atípico: cayó el precio del aluminio, subieron los costos financieros y la carga impositiva fue desproporcionada.

## 5. Valor de mercado (necesita datos de bolsa)

| Índice | Fórmula | Lectura |
|---|---|---|
| **PER** (precio / utilidad) | Precio por acción / utilidad por acción | Más alto = el mercado paga por crecimiento futuro |
| Dividendo / precio | Dividendo por acción / precio | Rendimiento por dividendo: alto en industrias maduras, bajo en las que reinvierten |
| **P/BV** | Precio / valor libro por acción | Prima sobre el valor contable |
| Rendimiento para el accionista | $R = \dfrac{(P_f - P_i) + D}{P_i}$ | Rendimiento total |

**Ejemplo de la cátedra:** $R = \dfrac{187 - 200 + 10}{200} = \dfrac{-3}{200} = -0{,}015 = $ **−1,5%**.

> [!bug] Unidad
> La diapositiva escribe "= −1,5", sin el %. Es −0,015, o sea −1,5%.

**ALUAR al 30/6/2025** (2.800 millones de acciones, precio ≈ \$997,5):

| | Cálculo | Valor |
|---|---|---|
| EPS | 7.513 / 2.800 | \$2,68 |
| P/E | 997,5 / 2,68 | **372x** (altísimo por el resultado neto atípico) |
| Valor libro por acción | 1.586.320 / 2.800 | \$566,5 |
| P/BV | 997,5 / 566,5 | **1,76x** |
| Capitalización | 997,5 × 2.800 M | ≈ **\$2,79 billones de ARS** |

> [!bug] Capitalización en dólares
> La diapositiva pone "~\$2,79B USD" y al lado "≈ \$2,79T ARS": es el mismo número con otra moneda. Son \$2,79 **billones de pesos**; en dólares depende del tipo de cambio de junio de 2025 (bastante menos que USD 2.790 M).

## Du Pont

Descomponer un índice en otros ayuda a ver qué lo mueve:

$$BEP = \frac{EBIT}{Activos} = \frac{EBIT}{Ventas} \times \frac{Ventas}{Activos} = \text{margen} \times \text{rotación}$$

$$ROE = \underbrace{\frac{UN}{Ventas}}_{\text{eficiencia económica}} \times \underbrace{\frac{Ventas}{Activos}}_{\text{eficiencia operativa}} \times \underbrace{\frac{Activos}{PN}}_{\text{apalancamiento}}$$

**Du Pont ampliado:**

$$ROE = \frac{EBIT}{Ventas} \times \frac{Ventas}{Activos} \times \frac{Activos}{PN} \times \underbrace{\frac{EBT}{EBIT}}_{\text{carga financiera}} \times \underbrace{\frac{EAT}{EBT}}_{\text{carga fiscal}}$$

**Apalancamiento financiero:**

$$ROE = RO + (RO - i)\,\frac{Pasivo}{PN}$$

Endeudarse sube el ROE solo si la rentabilidad operativa supera el costo de la deuda $i$ (en términos después de impuestos, como en el [Formulario](Economia%20-%20Formulario.md)).

**ALUAR FY2025** (verificado): $0{,}481\% \times 0{,}555 \times 1{,}775 = 0{,}474\%$. Rotación y multiplicador (1,737 → 1,775) casi no cambiaron: **el problema es el margen**.

**Del análisis al valor:** maximizar el valor de la acción depende de crecimiento, rentabilidad (ROE) y riesgo. El ROE se mueve con decisiones **operativas** (clientes, proveedores, precios, gastos → margen), de **inversión** (mix de activos, ciclo de caja, fabricar o comprar → rotación) y de **financiamiento** (mix deuda-PN, dividendos → apalancamiento).

## Anexo: contexto a junio de 2026

La presentación cierra con datos al 24/6/2026 y qué implican para el análisis: inflación proyectada ≈ 30,5% (REM) → hay que deflactar los estados; riesgo país ≈ 437 pb y tasa de la Fed 3,50–3,75% → costo de capital alto; mejora de calificación de S&P a B-/B → menor spread y WACC. (Son datos de mercado de esa fecha; no se re-verificaron.)

## Preguntas de repaso

1. ¿Por qué la prueba ácida de ALUAR es baja y aun así el riesgo de liquidez no es tan grave?
2. ¿Qué índice muestra que la deuda pasó del largo al corto plazo?
3. Si el margen neto se recupera al 7,1% con la misma rotación y apalancamiento, ¿cuánto da el ROE? (Respuesta: $7{,}1\% \times 0{,}555 \times 1{,}775 \approx 7{,}0\%$.)
4. ¿Por qué el P/E de 372x no significa que la acción esté carísima?
5. ¿Qué diferencia hay entre ROA y BEP?

### Verdadero o falso y conceptos

> [!question]- Un endeudamiento bajo siempre es positivo.
> **F.** Si el rendimiento de los activos supera el costo de la deuda después de impuestos, endeudarse sube el ROE. Poca deuda puede desaprovechar ese efecto y el escudo fiscal.

> [!question]- Comprar un BU con deuda a 5 años bajó la liquidez.
> **F (con matiz).** El BU es no corriente y la deuda es no corriente: AC y PC no cambian. **Matiz que conviene escribir**: si la deuda se paga en cuotas, la porción que vence en los próximos 12 meses es PC y la liquidez sí baja.

> [!question]- Terreno con hipoteca a 5 años y primera cuota a 365 días sube la liquidez corriente.
> **F.** El terreno es no corriente: el AC no cambia. La primera cuota vence dentro de los 12 meses, así que es PC: la liquidez **baja** o, si se toma todo como no corriente, queda igual. Nunca sube.

> [!question]- A está mejor que B si tiene mayor margen sobre ventas.
> **F.** $ROA = \text{margen} \times \text{rotación de activos}$.

> [!question]- RO 11% después de impuestos, crédito al 16%, IG 30%: sube el ROE.
> **F.** Costo de la deuda después de impuestos: $16\% \times 0{,}7 = 11{,}2\% > 11\%$. $ROE = RO + (RO - k_d)\frac{D}{PN}$ baja.

> [!question]- Una empresa puede ser ilíquida aunque solvente.
> **V.** Puede tener activos > pasivos pero poco activo corriente para lo que vence ya.

> [!question]- Más endeudamiento aumenta el riesgo y la variabilidad del ROE. (1C2026)
> **V.** Hay más intereses fijos: en $ROE = RO + (RO - k_d)\frac{D}{PN}$ se amplifican subas y bajas del RO, y sube el riesgo de no poder pagar.

> [!question]- Si aumenta la rotación de activos, el ROA siempre sube. (1C2026)
> **F.** $ROA = \text{margen} \times \text{rotación}$: si el margen baja más de lo que sube la rotación (por ejemplo, por bajar precios), el ROA cae.

> [!question]- El ROE puede subir aunque el RO baje un poco. (1C2026)
> **V.** Si el RO sigue arriba del costo de la deuda después de impuestos y sube $D/PN$, el efecto del apalancamiento puede compensar.

> [!question]- Tomar deuda de largo plazo para cancelar deuda de corto mejora la liquidez corriente. (1C2026)
> **V.** La caja entra y sale: el AC queda igual y el PC baja.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [Información contable 2: registración y guía 5](Economia%20-%20Informaci%C3%B3n%20contable%202%20-%20Registraci%C3%B3n%20y%20gu%C3%ADa%205.md) — usa las definiciones de índices de esta presentación en los ejercicios 5 y 6 de la guía 5, con la misma discrepancia de cobertura marcada.
- [Formulario](Economia%20-%20Formulario.md) — tabla de índices y fórmula de apalancamiento.
- [Capital de trabajo operativo y costos](Economia%20-%20Capital%20de%20trabajo%20operativo%20y%20costos.md) — desarrolla el ciclo de caja y el capital de trabajo operativo que acá aparecen como índices.
- [La empresa y la información contable](Economia%20-%20La%20empresa%20y%20la%20informaci%C3%B3n%20contable.md) — arma el balance y el estado de resultados que son la materia prima de este análisis.

<!-- notas-relacionadas:fin -->
