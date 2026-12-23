---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Economia.base|Economia]]"
Tags:
  - Clase
Created: 2026-10-19
Cuatri: "2C"
temas:
  - cálculo financiero
  - valor tiempo del dinero
  - interés simple y compuesto
  - tasa sobre saldos y tasa directa
  - tasa vencida y adelantada
  - tasa de descuento
  - TNA, tasa proporcional y TEA
  - tasas equivalentes
  - tasa real
  - relación de Fisher
  - valor presente y valor futuro
  - VAN
  - TIR
  - riesgo y retorno
  - decisiones de inversión y financiamiento
  - sistemas de amortización
  - sistema americano
  - sistema alemán
  - sistema francés
  - sistema directo
  - préstamos indexados
  - créditos UVA
  - costo financiero total (CFT)
---
# Cálculo financiero y valor tiempo del dinero

[Economía](Categories/Economia.base)

> [!info] Fuente y fecha
> Clase del **20 de octubre de 2026** según el cronograma (archivado en `Pasados/A4C1/Economia/Crono 2 2026.pdf`) ("Cálculo financiero"). Nota armada **antes de la clase** con la presentación de la cátedra (archivado en `Pasados/A4C1/Economia/teoricas/contabilidad/VTD C2 2026.pdf`) (39 páginas, subida el 19/10). Todas las cuentas de las diapositivas se recalcularon con Python. Si la clase se graba, falta sumar lo que se diga en el aula.
>
> Interés simple vs compuesto, TNA/TEA y Fisher ya aparecieron en [Macro clase 3](Economia%20-%20Macro%20Clase%203%20-%20Pol%C3%ADtica%20Monetaria.md) (§1–§2). Acá se profundiza en las formas de expresar una tasa y se aplica a préstamos.

## Resumen

- Un peso hoy no vale lo mismo que un peso mañana. Para comparar flujos de fechas distintas hay que llevarlos a **valor presente**.
- Una tasa sola no dice nada: hay que saber si es **simple o compuesta**, **sobre saldos o directa**, **vencida o adelantada**, **nominal o efectiva**, y **nominal o real**.
- Para comparar ofertas con distinta capitalización se usa la **TEA**; para comparar créditos con gastos, el **CFT**.
- Los sistemas americano, alemán y francés cobran exactamente la tasa pactada; cambian **cuándo** se paga. El **sistema directo** cobra interés sobre capital ya devuelto y su tasa efectiva es mayor.

## 1. Interés simple vs compuesto

$$\text{Simple: } M = C\,(1 + i\,n) \qquad \text{Compuesto: } M = C\,(1+i)^n$$

En el simple el interés se calcula siempre sobre el capital inicial. En el compuesto se calcula sobre capital más intereses acumulados: **interés sobre interés**.

| $1.000 al 10% anual | Simple | Compuesto | Diferencia |
|---|---|---|---|
| 2 años | 1.200 | 1.210 | 10 |
| 10 años | 2.000 | 2.593,74 | **593,74** (verificado) |

![](Attachments/Economia%20-%20Calculo%20financiero%20-%20Interes%20simple%20vs%20compuesto.png)

> [!warning] Precisión sobre la pág. 2
> La diapositiva dice que la diferencia de $10 se da "con una sola capitalización". En 2 años con capitalización anual hay **dos** capitalizaciones. Lo que hay es un solo período de interés sobre interés: los $10 son el 10% de los $100 de interés del primer año.

## 2. Cómo se expresa una tasa

### Tasa de interés: de qué está hecha

Tasa libre de riesgo + prima por riesgo, más la inflación esperada si se habla de tasa nominal. Más riesgo implica más tasa exigida. Tasas altas enfrían la economía: conviene más colocar en el mercado financiero que invertir en proyectos productivos, y castigan los beneficios futuros de largo plazo.

| Forma | Pregunta que responde | Default si no se aclara |
|---|---|---|
| Sobre saldos o directa | ¿Se calcula sobre lo que realmente se debe o sobre el capital original? | Sobre saldos |
| Vencida o adelantada | ¿Se aplica al saldo al inicio o al cierre del período? | Vencida |
| Proporcional, nominal o efectiva | ¿La TNA publicada es lo que se paga en un año? | — |
| Equivalente | ¿Dos tasas con distinta capitalización dan el mismo monto? | — |
| Real | ¿Cuánto queda después de la inflación? | — |

La tasa **directa** es la forma "marketinera": parece más baja de lo que termina siendo (ver sistema directo, §5).

### Vencida (i) vs adelantada (d)

$$(1+i)(1-d) = 1$$

De $100 hoy a $110 en t = 1: vencida = 110/100 − 1 = **10%**; adelantada = 1 − 100/110 = **9,09%**. Sobre el mismo flujo, la adelantada siempre da un número menor. La adelantada también se llama **tasa de descuento**.

### TNA, tasa proporcional y TEA

$$TP = \frac{TNA}{m} \qquad TEA = (1+TP)^m - 1$$

con *m* capitalizaciones por año. Toda tasa proporcional es efectiva **para su propio período**. Con más de una capitalización al año, la TEA supera a la TNA.

| Oferta | TNA | Capitalización | TP | TEA |
|---|---|---|---|---|
| A | 60% | mensual | 5% | **79,6%** |
| B | 65% | semestral | 32,5% | **75,6%** |

B tiene **mayor TNA pero menor TEA**. La TNA sola no alcanza para comparar ofertas con distinta frecuencia de capitalización (los dos valores de TEA están verificados).

### Tasas equivalentes

Dos tasas son equivalentes si producen el mismo monto con el mismo capital y plazo. Lo que se mantiene igual es la **TEA**:

$$\left(1+\frac{TNA_k}{365/k}\right)^{365/k} = \left(1+\frac{TNA_p}{365/p}\right)^{365/p}$$

Ejemplo: TNA 24% con capitalización mensual (2% mensual). ¿Qué TNA trimestral es equivalente?

$$(1{,}02)^{12} = \left(1+\frac{TNA_{90}}{4}\right)^4 \;\Rightarrow\; TNA_{90} = \left[(1{,}02)^3 - 1\right]\times 4 = 24{,}48\%$$

### Tasa real y Fisher

$$(1+i_r) = \frac{1+i_n}{1+f} \qquad \text{aproximación: } i_r \approx i_n - f$$

Con $i_n = 5\%$ y $f = 4\%$: aproximada 1%, exacta 0,96%. Cuanto más altas la tasa y la inflación, más se separan las dos.

## 3. Valor tiempo del dinero

$$VF = VP\,(1+i)^n \qquad VP = \frac{VF}{(1+i)^n} \qquad VP = \sum_t \frac{F_t}{(1+i)^t}$$

| Operación | Dirección | Nombre del cálculo |
|---|---|---|
| **Capitalización** | Del presente al futuro | Interés |
| **Actualización** | Del futuro al presente | Descuento |

Ejemplo: construir y vender un edificio de oficinas, con un rendimiento requerido del 5% anual.

| Período | Flujo | Valor presente al 5% |
|---|---|---|
| 0 | −170.000 | −170.000 |
| 1 | −100.000 | −95.238 |
| 2 | +320.000 | +290.249 |
| **VAN** | | **+25.011** (verificado) |

## 4. Riesgo y decisiones financieras

Un inversor busca el **máximo rendimiento para un nivel de riesgo aceptable**: no se puede pedir más rendimiento esperado sin aceptar más riesgo.

| Decisión | Objetivo | Pregunta clave |
|---|---|---|
| Inversión | Elegir los activos que generen más valor | ¿Qué cartera de activos conviene? |
| Financiamiento | Elegir las fuentes de fondos que potencien el rendimiento de los activos | ¿Cuál es la estructura de capital óptima? |

## 5. Sistemas de amortización de préstamos

Un préstamo define cuándo se devuelve el principal, si se ajusta por algún índice, si la tasa es fija o variable y cuándo se pagan los intereses.

Caso base: **$1.000 a 2 años, pagos anuales, 10% anual**. Flujos vistos desde el **acreedor**.

| Sistema   | Regla                                                           | Cuota año 1           | Cuota año 2             | Total pagado | Tasa efectiva (TIR) |     |
| --------- | --------------------------------------------------------------- | --------------------- | ----------------------- | ------------ | ------------------- | --- |
| Americano | Solo intereses; el capital al final                             | 100                   | 1.100                   | 1.200        | 10%                 |     |
| Alemán    | Amortización de capital constante; el interés baja con el saldo | 600 (500 + 100)       | 550 (500 + 50)          | 1.150        | 10%                 |     |
| Francés   | Cuota total constante                                           | 576,19 (476,19 + 100) | 576,19 (523,81 + 52,38) | 1.152,38     | 10%                 |     |
| Directo   | Interés siempre sobre el capital **original**                   | 600 (500 + 100)       | 600 (500 + 100)         | 1.200        | **13,07%**          |     |

Cuota del francés:

$$C = P\,\frac{i}{1-(1+i)^{-n}} = 1.000 \cdot \frac{0{,}10}{1-1{,}1^{-2}} = 576{,}19$$

> [!important] La trampa del sistema directo
> En el año 2 se cobra interés sobre $1.000 cuando ya se devolvieron $500. La TIR del flujo −1.000, +600, +600 es **13,07%** (verificado), no el 10% publicado. Los otros tres sistemas dan exactamente 10%.
>
> **Pagar menos pesos no es pagar más barato.** El alemán devuelve $1.150 y el americano $1.200, pero los dos cuestan 10%: el americano devuelve el capital más tarde y por eso paga más intereses. Lo que dice cuál es más caro es la tasa efectiva.

> [!warning] "Tasa efectiva real" en las págs. 27–28
> Las diapositivas llaman "tasa real" o "tasa efectiva real" a la TIR del préstamo. No es la **tasa real** de la sección de tasas (descontada la inflación): ningún flujo de este ejemplo está ajustado por inflación. Conviene decir **tasa efectiva** o **TIR** para no mezclar los dos conceptos.

## 6. Préstamos indexados y costo financiero total

### Préstamo indexado

$1.000 a 2 años, sistema americano, tasa real 10%, inflación 8% anual.

| Moneda | Período 0 | Período 1 | Período 2 | Tasa que da VAN = 0 |
|---|---|---|---|---|
| $ constantes (reales) | −1.000 | 100 | 1.100 | 10% (real) |
| $ corrientes (nominales) | −1.000 | 108 | 1.283,04 | 18,8% (nominal) |

$$(1+i_{nom}) = (1+i_{real})(1+\pi) = 1{,}10 \times 1{,}08 \Rightarrow i_{nom} = 18{,}8\%$$

Los $1.283,04 son 1.100 × 1,08². Los créditos hipotecarios **UVA** funcionan así: la tasa se aplica sobre un capital que se ajusta por inflación. Todos los valores están verificados.

### CFT: el costo "all in"

El **costo financiero total** suma interés, gastos, seguros e impuestos. Se calcula armando el flujo del préstamo con todos los conceptos y sacando su TIR.

Ejemplo: $1.000 a un período, 10% nominal, 2% de gastos de otorgamiento (se descuentan al dar el préstamo) y 4% de gastos administrativos sobre la cuota.

$$CFT = \frac{(1+0{,}10)(1+0{,}04)}{1-0{,}02} - 1 = \frac{1.144}{980} - 1 = 16{,}73\%$$

Casi 7 puntos más que la tasa nominal, solo por gastos.

**Tarjeta de crédito (datos de mayo de 2010).** Saldo de $5.000, sistema francés, capitalización cada 30 días.

| Cuotas | Cuota | TNA | TEA | CFT |
|---|---|---|---|---|
| 3 | 1.749,41 | 30% | 34,50% | 75,72% |
| 6 | 906,61 | 30% | 34,50% | 64,58% |
| 9 | 626,17 | 30% | 34,50% | 60,29% |
| 12 | 486,33 | 30% | 34,50% | 58,02% |
| 24 | 288,62 | 34% | 39,84% | 61,91% |

Los $109,59 de gastos fijos pesan más cuanto menor es la cuota, por eso el CFT baja al alargar el plazo. En 24 cuotas vuelve a subir porque también sube la TNA.

> [!check] Qué se pudo verificar del ejemplo de la tarjeta
> - La **TEA de 34,50%** sale de (1 + 0,30 × 30/365)^(365/30) − 1 = 34,496%. Es la tasa **sin IVA**; con el 21% de IVA sobre los intereses daría 43,0%.
> - Las **cuotas** coinciden con un francés a 30/365 sin IVA con diferencias de centavos (3 cuotas: 1.749,53 calculado contra 1.749,41 de la diapositiva).
> - Los **CFT no se pueden reproducir** con los datos de la diapositiva: no dice sobre qué base se cobra el seguro de vida del 0,40% ni si los gastos llevan IVA.

## 7. Caso argentino 2026

![](Attachments/Economia%20-%20Calculo%20financiero%20-%20Tasas%20UVA%20por%20banco%202026.png)

Para un hipotecario UVA de USD 75.000 a 20 años, la cuota inicial va de $821.980 (Banco Nación, 6% TNA) a $1.502.242 (Supervielle, 15% TNA). La cuota de Supervielle es 1,83 veces la de Nación. Con un francés mensual a 240 meses la proporción entre esas dos tasas da 1,84: las cifras son consistentes. No se verificaron contra la nota de iProfesional citada.

El BCRA recomienda mirar siempre el **CFT** y no solo la tasa publicitada. La diapositiva cita una inflación esperada de alrededor del 26% anual (REM, junio de 2026); ese dato no se verificó.

## Ideas clave

| Idea | Por qué importa |
|---|---|
| Compuesto ≠ simple | La diferencia crece con el plazo; toda tasa financiera relevante se compara en términos compuestos |
| TNA ≠ TEA | Una TNA más baja puede esconder una TEA más alta |
| El sistema de amortización cambia **cuándo** se paga | Americano, alemán y francés cuestan lo mismo; el directo cobra de más |
| El dinero tiene valor en el tiempo | Antes de comparar flujos de fechas distintas hay que descontarlos |
| El CFT es el número que importa | Gastos, seguros e impuestos pueden encarecer mucho un crédito |

## Preguntas de repaso

1. ¿Por qué el alemán devuelve menos pesos que el americano y aun así cuestan lo mismo?
2. Calculá la TEA de una TNA del 48% con capitalización mensual y con capitalización trimestral. ¿Cuál conviene a un ahorrista?
3. ¿Qué tasa adelantada corresponde a una vencida del 25%?
4. Si un plazo fijo paga 30% nominal y la inflación es 26%, ¿cuál es la tasa real exacta?
5. ¿Por qué en un préstamo UVA la cuota en pesos sube aunque la tasa sea fija?
6. ¿Qué cosas incluye el CFT que no incluye la TNA?

### Verdadero o falso y conceptos

> [!question]- El VP de los pagos de francés, alemán y americano es siempre el mismo.
> **V (con condición).** Descontados a la **tasa del préstamo**, todos dan el monto prestado. A otra tasa difieren (el que paga más tarde tiene menor VP si la tasa de descuento es mayor).

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [Información contable 2: registración y guía 5](Economia%20-%20Informaci%C3%B3n%20contable%202%20-%20Registraci%C3%B3n%20y%20gu%C3%ADa%205.md) — clase pasada según el cronograma (13/10); su ejercicio 3 (incentivo fiscal) es un caso de valor tiempo del dinero.
- [Macro clase 3: política monetaria](Economia%20-%20Macro%20Clase%203%20-%20Pol%C3%ADtica%20Monetaria.md) — ya presentó interés simple y compuesto, TNA/TEA, Fisher, VPN y TIR de bonos.
- [La empresa y la información contable](Economia%20-%20La%20empresa%20y%20la%20informaci%C3%B3n%20contable.md) — el préstamo del Santander del caso Patricia (15% anual a un año, $3.000 de interés) es un préstamo de un solo período con interés y capital al vencimiento. Ojo: "amortización" de un préstamo (devolver capital) no es la amortización contable de un bien de uso.

<!-- notas-relacionadas:fin -->
