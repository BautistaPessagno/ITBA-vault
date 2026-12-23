---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Economia.base|Economia]]"
Tags:
  - Clase
  - Práctica
Created: 2026-10-19
Cuatri: "2C"
temas:
  - información contable
  - registración contable
  - partida doble
  - balance y estado de resultados
  - costo de mercadería vendida
  - PEPS, UEPS y precio promedio
  - venta de bienes de uso
  - amortización y valor de libros
  - incentivo fiscal y amortización acelerada
  - devengamiento de intereses
  - índices financieros
  - liquidez corriente, seca y absoluta
  - cobertura de intereses
  - ROE
  - capital de trabajo
  - financiación del capital de trabajo
  - EBITDA, EBIT, EBT y EAT
  - flujo de operación, inversión y financiación
  - FCFF y FCFE
  - provisiones y previsiones
  - guía 5
---
# Información contable 2: registración y guía 5

[Economía](Categories/Economia.base)

> [!info] Qué clase es y de dónde sale esta nota
> El cronograma (archivado en `Pasados/A4C1/Economia/Crono 2 2026.pdf`) pone una **segunda clase de información contable el 13 de octubre**, y la última diapositiva del PDF anuncia: *"Próxima clase aplicaremos la ecuación contable a casos prácticos de registración"*. **No hay grabación de esa clase**, así que esta nota no dice qué se hizo en el aula. Se arma con:
> - la presentación de la cátedra (archivado en `Pasados/A4C1/Economia/teoricas/contabilidad/2_LA EMPRESA Y LA INFORMACION CONTABLE (actualizado).pdf`), páginas 31–56 (lo que la clase del 6/10 no llegó a desarrollar),
> - la guía práctica 5 (archivado en `Pasados/A4C1/Economia/practicas/GP5_ePI_0209.doc`), **resuelta completa** (todas las cuentas verificadas con Python),
> - las definiciones de índices del PDF de análisis financiero (archivado en `Pasados/A4C1/Economia/teoricas/contabilidad/4_Análisis Financiero_IF 2025.pdf`), que hacen falta para los ejercicios 5 y 6.
>
> Las resoluciones son **de estudio, no de la cátedra**. Donde el enunciado es ambiguo, el supuesto está escrito y se muestra cómo cambia el resultado.

## Resumen

- El **estado de resultados** explica *por qué* cambió el patrimonio y solo computa lo **devengado**. El esquema financiero va de ventas a EBITDA, EBIT, EBT y EAT.
- El **flujo de caja** explica por qué cambió la **caja**: ΔCaja = flujo de operación + inversión + financiación.
- El **capital de trabajo** (AC − PC) es la parte del activo corriente financiada a largo plazo.
- En la guía 5 el truco casi siempre es el mismo: **separar lo que mueve caja de lo que es resultado**. Cobrar una venta vieja, devolver principal, vender un bono por encima de su costo o amortizar se registran distinto aunque "suenen" parecido.

## 1. Estado de resultados: del ingreso a la utilidad neta

PDF págs. 31–34. Solo entran resultados **devengados**, no lo cobrado ni lo pagado. Las partidas se separan en ordinarias y extraordinarias.

| Línea | Sigla | Qué mide |
|---|---|---|
| Ventas brutas | — | Ingresos por ventas o servicios |
| (−) Costos erogables | — | Costos que implican salida de efectivo |
| **= Resultado antes de intereses, impuestos y amortizaciones** | **EBITDA** | Rentabilidad operativa "de caja" |
| (−) Depreciaciones y amortizaciones | — | Consumo contable de bienes de uso e intangibles |
| **= Resultado antes de intereses e impuestos** | **EBIT** | Rentabilidad operativa total (utilidad operativa) |
| (−) Intereses | — | Costo de la deuda financiera |
| **= Resultado antes de impuestos** | **EBT** | Base del impuesto a las ganancias |
| (−) Impuesto a las ganancias | — | Carga tributaria del período |
| **= Resultado después de impuestos** | **EAT** | Utilidad neta del ejercicio |

Ejemplo de la cátedra: YPF 2025, ventas por US$ 18.448 M, EBITDA ajustado de US$ 5.009 M y resultado neto de −US$ 649 M, sobre todo por un cargo de impuesto a las ganancias. Ya está desarrollado en [la clase del 6/10](Economia%20-%20La%20empresa%20y%20la%20informaci%C3%B3n%20contable.md).

## 2. Capital de trabajo y flujo de caja

PDF págs. 35–38.

$$KT = AC - PC$$

Es el "fondo de maniobra": la porción del activo corriente que **no** se financia con pasivo corriente sino con fondos de largo plazo. Cuanto más alto, más holgura de liquidez.

El flujo de caja (estado de origen y aplicación de fondos) mira la **caja**, no el resultado. Una empresa puede ganar y quedarse sin caja, o perder y tener caja.

| Flujo | Cómo se arma según la cátedra |
|---|---|
| Operación | Utilidad + amortizaciones − aumento de créditos − aumento de bienes de cambio + aumento de deudas comerciales |
| Inversión | − compras de bienes de uso + ventas de bienes de uso |
| Financiación | + aumento de deudas financieras + aportes − dividendos − intereses |

> [!bug] Los intereses aparecen restados dos veces (pág. 37)
> El flujo de operación arranca de la **utilidad**, que ya tiene los intereses descontados (la utilidad es el EAT). Si además se restan los intereses en el flujo de financiación, se cuentan **dos veces**. Hay dos formas correctas: partir de la utilidad y no volver a restar intereses, o partir del resultado **antes** de intereses (EBIT después de impuestos) y restar los intereses en financiación. La pág. 38 apunta a la segunda forma cuando dice que los intereses "se reclasifican" del resultado operativo al flujo de financiación al construir FCFF y FCFE, pero la pág. 37 no lo aclara.

| Indicador | Para quién es el flujo |
|---|---|
| **FCFF** (*free cash flow to the firm*) | Todos los que financian la empresa: accionistas y acreedores. Flujo "del activo" |
| **FCFE** (*free cash flow to equity*) | Solo los accionistas: lo que queda después de pagar intereses y deuda financiera |

## 3. Detalle de cuentas (anexo del PDF)

PDF págs. 40–52, resumido en lo que se usa en la guía.

| Rubro | Qué incluye | Cuenta regularizadora |
|---|---|---|
| Disponibilidades | Efectivo, cheques a la vista, depósitos. La moneda extranjera se convierte a moneda local | Previsión por desvalorización de moneda extranjera |
| Inversiones | Colocaciones fuera de la actividad principal: títulos, acciones, inmuebles para renta | Previsión por desvalorización de títulos |
| Créditos | Derechos a cobrar: por ventas y otros (anticipos, IVA crédito fiscal) | Previsiones para descuentos e incobrables |
| Bienes de cambio | Lo destinado a la venta. Comercio: *mercaderías*. Industria: materias primas, producción en proceso y terminada | Previsión por desvalorización de existencias |
| Bienes de uso | Tangibles usados en la actividad, vida útil mayor a un año | Amortizaciones acumuladas |
| Intangibles | Llave, marcas, patentes, concesiones | Amortizaciones |

$$\text{Amortización anual} = \frac{VO - VR}{\text{vida útil}} \qquad VL = VO - \text{Amort. acumuladas}$$

Los **terrenos no se amortizan**.

**Provisiones y previsiones.** Las *provisiones* cubren hechos de ocurrencia **cierta** que ya afectan el resultado aunque no sean exigibles todavía (por ejemplo, cargas sociales devengadas). Las *previsiones* cubren hechos **eventuales**, como despidos o siniestros sin seguro, y se estiman con su probabilidad de ocurrencia. Las dos se constituyen con cargo al resultado.

**Patrimonio neto.** Capital, reservas de capital, reservas de utilidades y resultados. La reserva legal es de al menos el 5% de las ganancias hasta llegar al 20% del capital (art. 70, Ley 19.550: verificado). El dividendo en efectivo y los honorarios a directores pasan a ser **deuda**; el dividendo en acciones pasa a ser **capital**.

**Cierre.** Las cuentas de ingresos y egresos se cancelan contra *Utilidades*. Saldo acreedor = ganancia; saldo deudor = pérdida.

## 4. Guía 5 resuelta

### Ejercicio 1: CONTA, marzo de 2019

La [nota del 6/10](Economia%20-%20La%20empresa%20y%20la%20informaci%C3%B3n%20contable.md) (sección 7) tiene el balance inicial y los movimientos 1 a 4 explicados en clase. Acá se completa el ejercicio.

> [!warning] Tres supuestos, porque el enunciado no los fija
> 1. **Costo de las 100 unidades vendidas: PEPS** (primero entrado, primero salido). El stock inicial son 200 u. a $2,75 y la compra 100 u. a $2,50. Salen 100 u. a $2,75 → **CMV = $275**.
> 2. **"Salarios (aportes 30%) $100"**: se toma $100 de sueldo más 30% de cargas sociales, o sea **$130** devengados y adeudados. Si los $100 ya incluyen las cargas, el gasto es $100.
> 3. Los gastos del mes (mov. 8) se **devengan pero no se pagan**: van a "a pagar".

| Mov. | Debe | Haber | ¿Resultado? |
|---|---|---|---|
| 1 | Bienes de cambio 250 | Proveedores 250 | No |
| 2 | Disponibilidades 200 | Créditos por ventas 200 | No |
| 3 | Proveedores 500 | Disponibilidades 500 | No |
| 4 | Deuda bancaria 200 | Disponibilidades 200 | No |
| 5a | Disponibilidades 50 + Créditos 350 | Ventas 400 | **+400** |
| 5b | Costo de mercadería vendida 275 | Bienes de cambio 275 | **−275** |
| 6 | Sueldos y cargas a pagar 170 | Disponibilidades 170 | No (ya devengado en febrero) |
| 7 | Disponibilidades 500 | Inversiones 400 + Resultado venta de inversiones 100 | **+100** |
| 8a | Sueldos y cargas sociales 130 | Sueldos y cargas a pagar 130 | **−130** |
| 8b | Alquileres, energía, etc. 60 | Gastos varios a pagar 60 | **−60** |
| 9 | Amortizaciones 80 | Amortizaciones acumuladas 80 | **−80** |

**Estado de resultados, marzo de 2019**

| Concepto | $ |
|---|---|
| Ventas | 400 |
| (−) CMV | (275) |
| **Utilidad bruta** | **125** |
| (−) Sueldos y cargas sociales | (130) |
| (−) Alquileres, energía, etc. | (60) |
| (−) Amortizaciones | (80) |
| **Resultado operativo (EBIT)** | **(145)** |
| (+) Resultado por venta de bonos | 100 |
| **Resultado del mes** | **(45)** |

No hay impuesto a las ganancias porque el mes da pérdida. El EBITDA es −145 + 80 = −65.

**Balance al 31/3/2019**

| Activo | $ | Pasivo y PN | $ |
|---|---|---|---|
| Disponibilidades | 80 | Proveedores | 300 |
| Inversiones | 200 | Sueldos y cargas a pagar | 130 |
| Créditos por ventas | 450 | Gastos varios a pagar | 140 |
| Bienes de cambio (200 u.) | 525 | Deuda bancaria | 200 |
| Bienes de uso (VO) | 3.500 | **Total pasivo** | **770** |
| Amortizaciones acumuladas | (330) | Capital | 3.300 |
| Bienes de uso neto | 3.170 | Resultados acumulados | 400 |
| | | Resultado del ejercicio | (45) |
| | | **Total PN** | **3.655** |
| **Total activo** | **4.425** | **Total pasivo + PN** | **4.425** |

Caja: 200 + 200 − 500 − 200 + 50 − 170 + 500 = **80**. Bienes de cambio: 100 u. a $2,75 + 100 u. a $2,50 = **525**.

> [!tip] Cómo cambia el resultado con otros supuestos
> | Variante | CMV | Resultado del mes |
> |---|---|---|
> | PEPS, sueldos $130 (la de arriba) | 275 | −45 |
> | Precio promedio ponderado ($800/300 u. = $2,667) | 266,67 | −36,67 |
> | UEPS (salen las de $2,50) | 250 | −20 |
> | PEPS, sueldos $100 con cargas incluidas | 275 | −15 |
>
> En todos los casos el balance cierra: lo que cambia en resultados se compensa con bienes de cambio o con sueldos a pagar.

> [!important] Las tres trampas del ejercicio
> - **Mov. 2, 3, 4 y 6** mueven caja pero **no son resultado**: cobran o pagan algo que ya estaba registrado.
> - **Mov. 7**: el resultado no es $500 sino **$100** (precio − costo). Los $500 son caja.
> - **Mov. 9**: la amortización **es resultado pero no es caja**.

### Ejercicio 2: liquidación de bienes de uso

Supuestos: amortización lineal sin valor residual.

| Bien | VO | Amort. acumulada | Valor de libros | Precio de venta | Resultado |
|---|---|---|---|---|---|
| Muebles (5 de 5 años) | 80 | 80 | 0 | 80 | **+80** |
| Equipos (5 de 10 años) | 80 | 40 | 40 | 120 | **+80** |
| Terrenos (no se amortizan) | 240 | — | 240 | 300 | **+60** |
| **Total** | **400** | **120** | **280** | **500** | **+220** |

Cobro: 60% al contado ($300) y 40% a crédito ($200).

| Debe | Haber |
|---|---|
| Disponibilidades 300 | Bienes de uso (VO) 400 |
| Créditos 200 | Resultado por venta de bienes de uso 220 |
| Amortizaciones acumuladas 120 | |
| **620** | **620** |

El resultado se mide contra el **valor de libros**, no contra el valor original. Por eso los muebles dan ganancia aunque se vendan a su precio de compra.

### Ejercicio 3: incentivo fiscal (deducción del 100% en el año de compra)

Amortización contable: (1.000.000 − 100.000) / 10 = **$90.000 por año**. Supuesto: la máquina se compra en el año 0 y se amortiza en los años 1 a 10.

| Año | Deducción I (sin beneficio) | Deducción II (con beneficio) | Δ impuesto (II − I), tasa 35% |
|---|---|---|---|
| 0 | 0 | 1.000.000 | **−350.000** (II paga menos) |
| 1 a 10 | 90.000 por año | 0 | **+31.500 por año** (II paga más) |
| Total | 900.000 | 1.000.000 | −35.000 |

> [!tip] El beneficio es de *timing*, no de monto
> La diferencia total de −$35.000 sale de que II deduce también el valor residual ($100.000 × 35%). Si al final del año 10 la máquina se vende a su valor residual, en II tiene valor fiscal 0 y esa venta tributa $35.000; en I no tributa nada. Las diferencias suman **cero**. Lo que gana la empresa es **pagar antes menos y después más**: el valor de eso depende de la tasa de descuento, que es el tema de [cálculo financiero](Economia%20-%20C%C3%A1lculo%20financiero%20y%20valor%20tiempo%20del%20dinero.md).

### Ejercicio 4: devengamiento de intereses

Préstamo de $2.000.000 recibido el 31/12/X, 10% anual, dos años. Los pagos son del 2/1/X+2 (intereses del año X+1) y del 2/1/X+3 (intereses del año X+2 más principal).

| Año | Empresa | Banco Mar | Por qué |
|---|---|---|---|
| X | 0 | 0 | El préstamo se recibe el último día: no corre interés |
| X+1 | **−200.000** | **+200.000** | Se devenga el interés del año aunque se pague el 2/1 |
| X+2 | **−200.000** | **+200.000** | Ídem |
| X+3 | 0 | 0 | Solo hay pagos: intereses ya devengados y devolución de principal |

La devolución de los $2.000.000 **no es resultado** para nadie: es cancelación de deuda (empresa) y cobro de un crédito (banco). Al cierre de X+1 la empresa muestra "intereses a pagar" por $200.000 y el banco "intereses a cobrar".

### Ejercicio 5: reconstruir el balance con índices

Definiciones usadas (PDF de análisis financiero, págs. 21–33):

| Índice | Fórmula |
|---|---|
| Liquidez corriente | AC / PC |
| Liquidez seca (ácida) | (AC − bienes de cambio) / PC |
| Liquidez absoluta | Disponibilidades / PC |
| Cobertura de intereses | EBIT / intereses |
| Rentabilidad sobre PN (ROE) | Utilidad neta / PN |
| Índice de existencias (días) | Bienes de cambio × 360 / CMV |
| Plazo promedio de crédito (días) | Créditos × 360 / ventas |

> [!bug] La cobertura de intereses tiene dos definiciones en el mismo PDF
> La pág. 30 la define como **EBITDA** / intereses, pero el ejemplo de ALUAR en la pág. 31 calcula **EBIT** / intereses (131.943 / 48.313 = 2,73x, verificado). Para este ejercicio se usa EBIT, porque el cuadro de resultados la llama "utilidad operativa (EBIT)" y es la definición estándar del *times interest earned*. Con EBITDA, los intereses serían 56/8 = 7.

Paso a paso:

| Paso | Cuenta | Resultado |
|---|---|---|
| 1 | PC = 30 + 25 | **55** |
| 2 | Disponibilidades = 0,2 × 55 | **11** |
| 3 | AC = 1,4 × 55 | **77** |
| 4 | Bienes de cambio = AC − 1 × PC = 77 − 55 | **22** |
| 5 | Créditos = 77 − 11 − 22 | **44** |
| 6 | Activo fijo neto = 115 − 77 | **38** |
| 7 | DLP + capital = 115 − 55 = 60, con DLP = 0,5 × capital | **capital 40, DLP 20** |
| 8 | Ventas = 44 × 360 / 90 | **176** |
| 9 | CMV = 22 × 360 / 72 | **110** |
| 10 | EBIT = 176 − 110 − 10 − 20 | **36** |
| 11 | Intereses = 36 / 8 | **4,5** |
| 12 | Utilidad antes de IG = 36 − 4,5 | **31,5** |
| 13 | Utilidad neta = 40% × 40 | **16** |
| 14 | Impuesto = 31,5 − 16 | **15,5** |

Comprobación: 11 + 44 + 22 + 38 = 115 = 55 + 20 + 40.

> [!note] Dato raro pero consistente
> El impuesto queda en 15,5 / 31,5 = **49%** de la utilidad antes de impuestos, más que la tasa habitual del 35%. No es un error de cuentas: es lo que imponen los índices dados. Se supone que el PN es solo el capital, porque el balance no tiene renglón de resultados.

### Ejercicio 6: ¿le renuevan el préstamo a Capablanca y Alekhine?

| Concepto | $ |
|---|---|
| Utilidad neta = 5% × 2.000.000 | 100.000 |
| Utilidad antes de impuestos = 100.000 / (1 − 0,30) | 142.857 |
| Intereses = 10% × 500.000 | 50.000 |
| EBIT = 142.857 + 50.000 | 192.857 |
| **Cobertura = 192.857 / 50.000** | **3,86** |

**3,86 < 5: no le renuevan el préstamo y quiebra.** Si el banco midiera con EBITDA, harían falta al menos $57.143 de amortizaciones para llegar a 5, y el enunciado no da ese dato.

### Ejercicio 7: capital de trabajo y necesidad de financiación

Balance en miles: activo 400 + 1.200 + 900 + 4.500 = 7.000 = 800 + 1.100 + 2.200 + 2.900.

| Punto | Cálculo | Resultado |
|---|---|---|
| a) Capital de trabajo | AC − PC = (400 + 1.200 + 900) − (800 + 1.100) | **600** |
| b) Necesidad por más ventas | Créditos 24% × 6.000 = 1.440 (+240); BC 18% × 6.000 = 1.080 (+180) | **+420** |
| c) Deuda comercial adicional | 22% × 6.000 = 1.320 contra 1.100 actuales | **+220** |
| d) Necesidad neta | 420 − 220 | **200** |
| e) Fuente | El aumento de ventas es **transitorio** | **Corto plazo** |

Supuestos: la caja se mantiene en 400, y en c) el saldo de deudas comerciales pasa a ser el 22% de las ventas, igual que créditos y bienes de cambio en b).

En e) se aplica el criterio de calce de plazos: una necesidad transitoria se financia con deuda de corto plazo. Si se tomara deuda de largo plazo, la empresa seguiría pagando intereses cuando las ventas vuelvan a bajar y el capital de trabajo extra ya no haga falta.

## Preguntas de repaso

1. ¿Por qué el resultado del mov. 7 de CONTA es $100 y no $500?
2. ¿Qué movimientos de CONTA cambian la caja sin cambiar el resultado? ¿Cuál cambia el resultado sin cambiar la caja?
3. Si CONTA usara UEPS en vez de PEPS, ¿qué rubros del balance cambian y en cuánto?
4. ¿Por qué los muebles totalmente amortizados dan ganancia aunque se vendan al precio de compra?
5. ¿Por qué el incentivo fiscal del ejercicio 3 conviene aunque el total de impuestos sea el mismo?
6. En el ejercicio 4, ¿qué cuenta muestra la empresa al 31/12/X+1?
7. ¿Cuál es la diferencia entre la liquidez seca y la absoluta, y qué rubro excluye cada una?
8. ¿Por qué no hay que restar los intereses en el flujo de financiación si se partió de la utilidad neta?

### Verdadero o falso y conceptos

> [!question]- El flujo de caja libre no tiene en cuenta KT ni inversiones.
> **F.** FCL = FEO − inversión en BU − ΔKT.

> [!question]- Un FCL negativo siempre indica problemas.
> **F.** Puede ser una inversión fuerte en BU o en KT por crecimiento.

> [!question]- Activar un gasto en lugar de imputarlo a resultados aumenta la utilidad de este año. (1C2026)
> **V.** Va al activo y llega a resultados de a poco, por amortización. En los años siguientes la utilidad es menor.

> [!question]- Ejemplos de gastos del cuadro de resultados que pueden no ser egresos de caja del período. (1C2009)
> Amortizaciones; CMV de mercadería comprada a crédito o en otro período; gastos devengados y no pagados (sueldos, intereses, impuestos); previsiones.

> [!question]- Ejemplos de egresos de caja que pueden no aparecer en el cuadro de resultados. (1C2009)
> Compra de bienes de uso; devolución de capital de un préstamo; dividendos; mercadería que queda en stock; pago de deudas ya devengadas; anticipos a proveedores.

> [!question]- «Compradora» compra un equipo por $2.000: 50% contado y el resto a 4 meses con $20 de interés mensual. A «Vendedora» le cuesta 1.200. ¿Qué asientos hace cada una? (1C2009)
> **Compradora.** 1/1: Equipos 2.000 a Caja 1.000 y Documentos a pagar 1.000. Fin de cada mes: Intereses perdidos 20 a Caja 20. 1/5: Documentos a pagar 1.000 a Caja 1.000.
> **Vendedora.** 1/1: Caja 1.000 y Documentos a cobrar 1.000 a Ventas 2.000; CMV 1.200 a Mercaderías 1.200. Fin de cada mes: Caja 20 a Intereses ganados 20. 1/5: Caja 1.000 a Documentos a cobrar 1.000.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [La empresa y la información contable](Economia%20-%20La%20empresa%20y%20la%20informaci%C3%B3n%20contable.md) — clase pasada (6/10): caso Patricia, partida doble y los movimientos 1 a 4 del ejercicio 1, que esta nota completa.
- [Cálculo financiero y valor tiempo del dinero](Economia%20-%20C%C3%A1lculo%20financiero%20y%20valor%20tiempo%20del%20dinero.md) — próxima clase según el cronograma (20/10); el ejercicio 3 de esta nota necesita descontar flujos para valorar el diferimiento del impuesto.
- [Micro clase 3: producción y costos](Economia%20-%20Micro%20Clase%203%20-%20Producci%C3%B3n%20y%20costos.md) — distingue costo contable y costo económico; acá se usa solo el contable.

<!-- notas-relacionadas:fin -->
