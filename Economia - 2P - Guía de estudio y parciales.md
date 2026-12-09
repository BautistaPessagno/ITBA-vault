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
  - segundo parcial
  - información contable
  - costos y punto de equilibrio
  - cálculo financiero
  - sistemas de amortización
  - evaluación de proyectos
  - VAN y TIR
  - verdadero o falso
---
# Segundo parcial de Economía: guía de estudio y parciales

[Economía](Categories/Economia.base) · Formulario y Excel en [Economia - 2P - Formulario y Excel](Economia%20-%202P%20-%20Formulario%20y%20Excel.md) · Plantilla en [Attachments/Economia - 2P - Plantillas Excel.xlsx](Attachments/Economia%20-%202P%20-%20Plantillas%20Excel.xlsx)

> [!info] Fechas y alcance (verificado en el [cronograma](%5FMaterial/economia/Crono%202%202026.pdf))
> - **Parcial 2: martes 17/11/2026** según Bautista (28/10): se pasó del 10/11, que es la fecha del cronograma. Falta confirmar si también se mueven las consultas (17/11 en el crono) y el recuperatorio (24/11).
> - Entra el bloque **Empresa**: información contable (6 y 13/10, con capital de trabajo y costos), cálculo financiero (20/10) y evaluación de proyectos (27/10 y 3/11). Bibliografía: Cepeda, caps. 7, 8 y 9.
> - Nota armada el **27/10/2026** con los 6 segundos parciales de `_Material/economia/examenes/Segundos Parciales/` (2C2010, 1C2018, 2C2018, 1C2023, 2C2024, 1C2025), el *Compilado VoF*, la guía práctica, el apunte EPI, las presentaciones y el Excel de clase (`Book1.xlsx`). Las resoluciones de los parciales las hizo un alumno; **todos los números se recalcularon en Python** y la plantilla se verificó recalculándola en LibreOffice. Donde la resolución tiene errores, está marcado.

## Resumen

- El parcial tiene **siempre la misma forma**: (1) verdadero o falso **justificado** (sin justificación no vale), (2) un problema de **cálculo financiero** y (3) un problema de **evaluación de proyectos** con VAN. Se resuelve en Excel.
- Los V/F **se reciclan**: 1C2025 repite 6 de los 10 ítems de 2C2024, y 1C2023 repite 5 de los 8 de 2C2018. El banco corregido de la §3 tiene todos.
- El proyecto es siempre el mismo esquema: cuadro de resultados → impuesto → flujo de fondos → VAN → decisión. Lo que cambia son las **trampas**: costo hundido (5 de 6 parciales), ingresos que se pierden, costo de oportunidad, vida contable distinta del horizonte, recupero parcial del capital de trabajo.
- El problema financiero mezcla: pasar tasas (TNA → TEA → TEM), cuadro francés o alemán, saldo después de k cuotas, refinanciar o precancelar, comparar alternativas de pago por valor presente y tasa real con Fisher.
- No hiciste ningún ejercicio: la §4 tiene un **núcleo 80/20 de 11 ítems** elegido por frecuencia en los parciales, y después el resto si sobra tiempo. La §5 tiene las respuestas para autocorregirte.

## 1. Cómo es el parcial

| Ejercicio | Qué es | Cómo se responde |
|---|---|---|
| 1 | 7 a 10 afirmaciones V/F de contabilidad, costos, finanzas y proyectos | Texto en una celda: V o F + **por qué**, con la fórmula o el asiento si ayuda |
| 2 | Cálculo financiero (préstamos, tasas, valor presente) | Tabla en Excel con datos, auxiliares (tasas convertidas) y cuadro de marcha |
| 3 | Evaluación de un proyecto de inversión | Cuadro de resultados + flujo de fondos + `VNA`/`NPV` + conclusión escrita |

Todas las resoluciones del drive usan el mismo orden de hoja: bloque **Datos**, bloque **Auxiliar** (tasas convertidas, amortización, resultado por venta, pérdida de KT), **Cuadro de resultados**, **Flujo de fondos**, **VAN** y una flecha con la conclusión. Copiá esa estructura.

### Los seis parciales, con los resultados verificados

| Parcial | Problema financiero | Resultado verificado | Proyecto | VAN verificado |
|---|---|---|---|---|
| **2C2024** | Máquina de $30M: (A) 3 cuotas adelantadas con 10% de descuento, (B) 12 cuotas con refuerzos cuatrimestrales al 28% TNA, (C) alemán 4 cuotas al 31% TNA. Tu plata rinde 42% TEA | VP A **26.229.902** · B **28.790.189** · C **29.729.705** → **conviene A**. Cuotas: B mes 1 = 1.952.460,72, mes 4 = 5.857.382,15; C mes 1 = 8.275.000, mes 4 = 7.693.750 | San Cachano: gradas nuevas, 1.000 espectadores que se mudan de plateas viejas, abandono al año 6 | **3.293,78** al 20% (TIR 63,2%) → se acepta. El estudio de $100 es hundido |
| **1C2025** | Alemán 300.000, 4 cuotas, TEA 34,48%; tras la 2ª refinancia en francés 6 cuotas al 2% TEM; cancela tras la 4ª | Cuotas alemán **82.498,31** y **80.623,73**; saldo **150.000**; VP del francés a la tasa del alemán **147.504,17** < 150.000 → convino; VA de la operación **+2.049,51** (ganancia para el deudor) | LAUNI, juguete: maquinaria 5.200, personal, alquiler, KT 3.000 al 90% | **3.923,29** al 15% (TIR 31,96%). El estudio es hundido. El alquiler puede subir hasta **6.171,97** (+1.671,97) |
| **1C2023** | $1,5M: bullet 3,1% TNA semestral, francés 20 cuotas de 103.000, perpetuidad de 50.000 | Costo efectivo: bullet **3,124%**, francés **3,232%** (`TASA`), perpetuidad **3,333%** → **bullet** | Dale Gas (GLP en Vaca Muerta) | Igual que 2C2018 |
| **2C2018** | Depto $1,5M francés TNA 30% cap. semestral, 120 cuotas; precancela 50% tras la 36 con 6% de penalidad; renegocia alemán 10 años TNA 20% cap. mensual | Cuota **37.651,10**; saldo tras 36 **1.371.825,96**; paga **685.912,98 + 41.154,78 = 727.067,76**; alemán (TEA 21,94%) **219.074,49** y **204.026,17**; tasa real con 37% de inflación **−10,99%** | Super Gas: planta GLP, el gas que se deja de vender es un ingreso perdido, consultor hundido | **1.033.625,76** al 15% (TIR 23,4%) |
| **1C2018** | (a) paquete a Cuba en cuotas con refuerzos, TNA 8%; (b) francés 20.300, 6 meses, 2% | (a) VP de las cuotas **2.034,16** → descuento por contado **244,16** (12%); (b) amortizado tras la 2ª cuota **6.500,51** | Máquina 210.000 amortizada en 3 años en un proyecto de 5, costos de estructura prorrateados | **15.042,09** al 15% (TIR 17,8%) |
| **2C2010** | Ahorro mensual + anual en caja de ahorro; el saldo se financia al 10% y se paga en 24 cuotas | Cuota **3.182,90**; deuda al año de recibido **36.286,56** | NIKITA: silbatos, comisión 10%, galpón propio alquilado a terceros, 20% de ventas a crédito | **39.904,64** al 10% (TIR 11,1%) |

> [!warning] 1C2023: la cuota 3 y la tasa real dependen de qué tasa uses
> La resolución usa 3,1% para el francés, pero en el enunciado ese tip está **tachado**: con 3,1% el VP de las 20 cuotas da 1.518.308, no 1.500.000. La tasa del préstamo sale de `=TASA(20;-103000;1500000)` = **3,232%**. Con esa tasa, la cuota 3 es **interés 44.901,17 + amortización 58.098,83**, y la tasa real con 1% de inflación es **2,21%** (la resolución da 42.942,70 + 60.057,30 y 2,08%). La conclusión (bullet) no cambia.

### Lo que piden siempre

**Problema financiero:**
1. Convertir la tasa del enunciado a la del período de pago. Aparece en los 6.
2. Armar el cuadro francés o alemán (cuota, interés, amortización, saldo).
3. Saldo después de *k* cuotas, para precancelar o refinanciar.
4. Comparar alternativas por **valor presente a la tasa de oportunidad**: conviene la de menor VP de pagos.
5. Cuotas con **refuerzos**: ecuación de valor $P = X\left[\sum v^t + k\sum v^{t_r}\right]$.
6. Tasa real con Fisher.

**Proyecto:**

| Trampa | En qué parciales | Qué hacer |
|---|---|---|
| Estudio de mercado o consultor ya contratado | 2C2010, 2C2018, 1C2023, 2C2024, 1C2025 | **Costo hundido**: no va. Si preguntan, el VAN no cambia |
| Ingresos que se pierden por el proyecto | 2C2018/1C2023 (gas que no se vende), 2C2024 (plateas viejas) | Restarlos: flujo **incremental** |
| Recurso propio que se podría alquilar | 2C2010 (galpón) | **Costo de oportunidad**: va como gasto |
| Fijos de estructura prorrateados | 1C2018 | Se pagan igual: no van |
| Vida contable ≠ horizonte | 1C2018 (3 vs 5), 2C2010 (4 vs 5), 2C2024 (10 vs 6) | Amortizar solo los años de vida contable; al final, resultado por venta = VRM − valor libro |
| KT que se recupera en parte | 1C2018, 2C2018, 1C2025 | Sale todo en 0, vuelve el %; la pérdida es deducible |
| Ventas a crédito | 2C2010 | Los créditos son una inversión en KT: sale en el año 1, vuelve al año siguiente al último |
| Inversión con fletes, instalación, puesta a punto | 2C2018, 2C2024 | Todo suma a la inversión en BU y se amortiza |
| Sensibilidad ("¿cuánto puede subir el alquiler?") | 1C2025 | $\Delta_{max} = VAN / [(1-t)\,a_{\overline{n}|i}]$ o **Buscar objetivo** |

## 2. Temas de los V/F por frecuencia

| Tema | Ítems (de 55) |
|---|---|
| Caja vs resultado, devengado, flujo de caja libre, dividendos | 16 |
| Capital de trabajo, NOF, ciclo de caja, rotación | 10 |
| Efecto de una operación en el activo o la liquidez, orden del balance | 8 |
| Punto de equilibrio, margen de contribución, pseudoequilibrio, eliminar productos | 7 |
| Costos: hundidos, fijo escalonado, ABC, costos de fabricación | 4 |
| Depreciación y amortizaciones acumuladas | 3 |
| Métodos de evaluación (payback, TIR con vidas distintas) | 3 |
| Rentabilidad: ROA, ROE, apalancamiento, endeudamiento | 3 |
| Sistemas de amortización de préstamos | 1 |

Los ítems se reciclan de un parcial al siguiente: **1C2025 repite 6 de los 10 de 2C2024**, y **1C2023 repite 5 de los 8 de 2C2018**. Lo más probable es que el tuyo recicle de 1C2025 y 2C2024.

## 3. Banco de V/F corregido

El *Compilado VoF* del drive junta 44 ítems. Las respuestas V/F están bien salvo una, pero **varias justificaciones están mal**, y en el parcial la justificación es lo que vale. Abajo va la versión corregida. ⚠ = la del compilado o del Excel estaba mal.

| # | Afirmación (resumida) | | Justificación |
|---|---|---|---|
| 1 | Un aumento del ciclo de caja indica mejor eficiencia | **F** | Ciclo de caja = días de inventario + días de cobro − días de pago. Más días = la plata queda más tiempo inmovilizada: peor liquidez y más necesidad de financiar KT |
| 2 | El flujo de caja libre no tiene en cuenta KT ni inversiones | **F** | FCL = FEO − inversión en BU − ΔKT |
| 3 | Reducir el costo variable unitario baja el MC y sube el PE | **F** ⚠ | $MC = p - c_v$: si baja $c_v$, el MC **sube** y $Q^* = CF/MC$ **baja**. El compilado (y 2C2024 n, 1C2025 c) justifica con un aumento de $c_v$ que "aumenta el MC": está invertido |
| 4 | Un endeudamiento bajo siempre es positivo | **F** | Si el rendimiento de los activos supera el costo de la deuda después de impuestos, endeudarse sube el ROE. Poca deuda puede desaprovechar ese efecto y el escudo fiscal |
| 5 | Los dividendos son un gasto en el estado de resultados | **F** | Son distribución de utilidades: bajan el PN (resultados acumulados), no el resultado |
| 6 | Si sube el plazo promedio de cobranza, sube el ciclo de caja | **V** | Los días de cobro suman en el ciclo |
| 7 | Bajar los costos fijos baja el PE | **V** | $Q^* = CF/(p - c_v)$ |
| 8 | La depreciación disminuye el efectivo | **F** | Es un cargo contable sin salida de caja. Solo ahorra impuesto ($t \cdot A$) |
| 9 | El activo total puede aumentar por comprar un BU 100% al contado | **F** | Es una permuta: baja Caja, sube BU por el mismo monto |
| 10 | Se puede tener utilidad positiva y problemas de liquidez | **V** | El resultado se devenga; la caja puede estar en créditos por ventas, stock o inversiones |
| 11 | Compra a crédito y vende al contado; ante una **contracción** sostenida de ventas la caja **disminuye** | **V** | Cobra menos al contado mientras sigue pagando proveedores por compras anteriores, que eran más altas |
| 11b | (1C2018 a) Mismo caso, pero dice que la caja **aumenta** | **F** ⚠ | El Excel de 1C2018 responde V con la justificación de 11, que dice lo contrario |
| 12 | La depreciación es una salida periódica de efectivo | **F** | Igual que 8 |
| 13 | En el balance, activos por liquidez y pasivos por exigibilidad | **V** | Corriente = realizable o exigible dentro de 12 meses |
| 14 | Un FCL negativo siempre indica problemas | **F** | Puede ser una inversión fuerte en BU o en KT por crecimiento |
| 15 | Las ventas se reconocen al entregar y cumplir el contrato | **V** | Devengado: cuando ocurre el hecho, no cuando se cobra |
| 16 | El KT (fondo de maniobra) es la parte del activo corriente financiada con recursos de largo plazo | **V** | $KT = AC - PC = (PN + PNC) - ANC$ |
| 17 | Una venta no cobrada todavía no es ingreso | **F** | Devengado |
| 18 | Vende a crédito y compra al contado; ante una **expansión** la caja aumenta en el corto plazo | **F** ⚠ | La caja **baja**: paga ya las compras para vender más y cobra después. El compilado dice "no cambia", que también es falso |
| 19 | Comprar mercadería a 45 días afecta el resultado al comprar | **F** | Permuta: sube Bienes de cambio y Proveedores. El costo va a resultados (CMV) cuando se vende |
| 20 | Eliminar un producto depende de los fijos de estructura prorrateados | **F** | Se pagan igual. Se decide con el **pseudoequilibrio**: si la contribución cubre los fijos **propios** |
| 21 | Las amortizaciones acumuladas son un ahorro en efectivo | **F** | Es una cuenta regularizadora del activo, no hay plata guardada |
| 22 | El KT operativo varía con el crédito a clientes | **V** ⚠ | Los **créditos por ventas son activo** corriente operativo. El compilado dice que aumentan los pasivos corrientes: mal |
| 22b | (2C2018 i) …con los créditos a clientes, los stocks y las deudas comerciales | **V** | $KT_{op}$ = créditos + bienes de cambio + caja mínima − proveedores − otras deudas operativas |
| 23 | Comprar un BU con deuda a 5 años bajó la liquidez | **F** (con matiz) | El BU es no corriente y la deuda es no corriente: AC y PC no cambian. **Matiz que conviene escribir**: si la deuda se paga en cuotas, la porción que vence en los próximos 12 meses es PC y la liquidez sí baja |
| 24 | El KT operativo (NOF) es la parte del activo no financiada con pasivos espontáneos | **V** | Activo corriente operativo menos proveedores, sueldos e impuestos a pagar; el resto se financia con fondos onerosos |
| 25 | Comprar un BU con un aporte de capital sube la liquidez | **F** | Entra caja por el aporte y sale por la compra: AC igual. Si el aporte es el bien mismo, tampoco cambia |
| 26 | El cuadro de resultados al 30/11 incluyó ventas de octubre cobradas en noviembre | **F** | Si es el cuadro mensual de noviembre, esas ventas se devengaron en octubre. Aclará el supuesto: en un ejercicio anual que incluye octubre, sí estarían |
| 27 | Terreno con hipoteca a 5 años y primera cuota a 365 días sube la liquidez corriente | **F** ⚠ | El terreno es no corriente: el AC no cambia. La primera cuota vence dentro de los 12 meses, así que es PC: la liquidez **baja** o, si se toma todo como no corriente, queda igual. Nunca sube. El compilado dice que no hay vencimientos en el año, y la primera cuota vence justo al año |
| 28 | Comprar un BU 50% contado y 50% a plazo baja el activo | **F** | Baja Caja 50%, sube BU 100%: el activo **sube** 50% (sube también el pasivo) |
| 29 | Entre excluyentes de igual duración, elegir el de menor payback nunca falla | **F** | Ignora el valor tiempo (el simple) y los flujos posteriores al recupero. Se elige por VAN |
| 30 | A está mejor que B si tiene mayor margen sobre ventas | **F** | $ROA = \text{margen} \times \text{rotación de activos}$ |
| 31 | Costos hundidos = máximo ingreso de usar el bien en otro fin | **F** | Eso es el **costo de oportunidad**. Hundido = ya incurrido e irrecuperable |
| 32 | RO 11% después de impuestos, crédito al 16%, IG 30%: sube el ROE | **F** | Costo de la deuda después de impuestos: $16\% \times 0{,}7 = 11{,}2\% > 11\%$. $ROE = RO + (RO - k_d)\frac{D}{PN}$ baja |
| 33 | Para excluyentes de 7 y 13 años (repetibles) lo mejor es la TIR | **F** | Usar **VAE** (o igualar vidas con el MCM) |
| 34 | Si la producción sube 50% y pide 50% más de superficie, el alquiler del galpón es fijo | **V** (discutible) | Es un costo **fijo escalonado**: no varía por unidad dentro del rango relevante; salta de nivel cuando se amplía la capacidad |
| 35 | El payback actualizado indica la rentabilidad, como el VAN | **F** | Mide en cuánto tiempo se recupera (liquidez, riesgo). Ignora lo posterior al recupero: no mide cuánto valor se crea |
| 37 | El estado de resultados refleja solo las ventas cobradas | **F** | Devengado |
| 38 | Las NOF pueden ser mayores que el fondo de maniobra | **V** | Si hay deuda bancaria de corto plazo, sube el PC y baja el FM, pero las NOF no cambian |
| 39 | Mayor rotación de inventario = mejor ciclo operativo | **V** | Días de inventario = 360 / rotación |
| 40 | Una empresa puede ser ilíquida aunque solvente | **V** | Puede tener activos > pasivos pero poco activo corriente para lo que vence ya |
| 41 | El VP de los pagos de francés, alemán y americano es siempre el mismo | **V** (con condición) | Descontados a la **tasa del préstamo**, todos dan el monto prestado. A otra tasa difieren (el que paga más tarde tiene menor VP si la tasa de descuento es mayor) |
| 42 | Todos los costos de fabricación son pagos en efectivo | **F** | La depreciación fabril es costo de fabricación y no es caja |
| 43 | ABC asigna los indirectos con una base de volumen (horas-hombre, horas-máquina, $ de material) | **F** ⚠ | Eso es el costeo **tradicional**. ABC asigna por **actividades** con un *cost driver* para cada una (órdenes, tests, preparaciones). El compilado dice V |
| 44 | Entre pseudoequilibrio y equilibrio el producto cubre variables y fijos propios y aporta a los generales | **V** | Zona B: mantenerlo a corto plazo |

> [!tip] Cómo justificar rápido
> Para "qué pasa con X", escribí el **asiento** o la **fórmula**: "Debe BU 100 / Haber Caja 100 → activo igual". Una línea con la fórmula vale más que un párrafo.

## 4. Ejercicios recomendados, en orden (80/20)

Hacelos **en Excel**. La guía práctica es `_Material/economia/practicas/12-05-07 GUIA_DE_EJERCICIOS…pdf` (rev. 2012); la resolución de 2C2024 la llama "Guía 6" (su ejercicio 5 es el VTD 5 de acá). Las respuestas están en la §5 y las de los parciales en la §1.

### Núcleo 80/20: 11 ítems

Elegidos contando qué aparece en los 6 parciales (tablas de la §1 y la §2). Con estos 11 cubrís **22 de 23** apariciones de técnicas del problema financiero, **17 de 20** apariciones de trampas del proyecto y los 4 temas que suman **41 de 55** V/F (75%).

| # | Ejercicio | Qué entrena | Frecuencia en los 6 parciales |
|---|---|---|---|
| 1 | **VTD 1** | TNA → TEM → TEA y cuota francesa | Pasar tasas: **6/6**. Cuadro francés o alemán: **6/6** |
| 2 | **VTD 4** | Cuadro francés, saldo después de *k* cuotas, refinanciar | Saldo/precancelar/refinanciar: **3/6** (1C2018, 2C2018, 1C2025) |
| 3 | **VTD 9** | Alemán vs francés vs contado a VP con la tasa de oportunidad (resuelto por el profe en `Book1.xlsx`) | Comparar alternativas por VP: **3/6** (1C2023, 2C2024, 1C2025). Alemán: **3/6** |
| 4 | **VTD 5** | Cuotas con refuerzos | **2/6**, incluido 2C2024 |
| 5 | **Proyectos 1** | FEO/FEE, vida contable ≠ horizonte | Vida contable ≠ horizonte: **3/6** |
| 6 | **Proyectos 6** | Costo hundido, venta con pérdida, recupero parcial del KT | Hundido: **5/6**. KT parcial: **3/6** |
| 7 | **Proyectos 7** | Flujo incremental: hundidos, ingresos/ahorros, qué va y qué no | Ingresos que se pierden: **3/6** |
| 8 | **Parcial 2C2018** | Francés + precancelación + alemán + Fisher; proyecto con ingreso perdido, fletes y KT parcial | Fisher **2/6**; el proyecto se repite en 1C2023 |
| 9 | **Parcial 2C2024** (cronometrado) | Refuerzos, alemán, VP; proyecto con abandono al año 6 | Fuente más probable de los V/F |
| 10 | **Parcial 1C2025** (cronometrado) | Alemán → refinanciación francesa; sensibilidad con Buscar objetivo | Repite **6 de 10** V/F de 2C2024 |
| 11 | **Banco de V/F de la §3** entero, tapando la justificación | Caja vs resultado (16), KT (10), efecto en el balance (8), punto de equilibrio (7) | Ese 75% de los V/F se resuelve con el banco, sin hacer la Guía 5 |

Lo que el núcleo **no** cubre son trampas que salieron una sola vez: costo de oportunidad de un recurso propio y ventas a crédito (2C2010), fijos prorrateados (1C2018) y costo efectivo con `TASA` (1C2023). Leé esas filas de la tabla de trampas de la §1; son una línea cada una.

### Si sobra tiempo, en este orden

12. **VTD 8**: tasas por días y tasa real.
13. **VTD 7**: costo efectivo de un préstamo con comisión (la `TASA` de 1C2023).
14. **Proyectos 4**: recompra de máquina y fijos prorrateados que no van.
15. **Parcial 1C2018** y **Parcial 2C2010**: las trampas que no están en el núcleo.
16. **Parcial 1C2023**: solo ejercicios 1 y 2.
17. **Proyectos 2** y **Proyectos 5**: reemplazo y ahorro de costos.
18. **VTD 10**, **Reemplazo 1**.
19. **Guía 5, ej. 1, 7 y 5** (contabilidad): solo si los V/F de caja y KT te cuestan con el banco.
20. Resto: VTD 2, 3 y 6, Proyectos 3, Reemplazo 2, Guía 5 ej. 2, 3, 4 y 6.

## 5. Respuestas de la guía para autocorregirte

Recalculadas en Python. Donde el enunciado es ambiguo, está el supuesto.

### Parte 1: valor del dinero en el tiempo

| Ej. | Respuesta |
|---|---|
| 1 | A: TEM 1,1667%, TEA 14,93%. B: TEM 1,478%, TEA 19,25%. **B** es más caro en los dos. Cuotas de $5.000 a 24 meses: A **240,06**, B **248,98** |
| 2 | Ahorro anual 10 años al 10%: (a) perpetuidad → necesitás 1.000.000 en el año 10 → **62.745,39**; (b) creciente al 2% → 1.250.000 → **78.431,74**; (c) 20 años → 851.356,37 → **53.418,69** |
| 3 | Alquilar 3 años y vender al 4: VP **94.643,44** < 100.000 → **vender ya**. Si se alquila también el año 4: **105.269,82** → alquilar |
| 4 | (a) cuota **86.303,90**; (b) amortizado tras la 2ª **53.133,87**; (c) saldo tras 20 **2.360.884,48**; (d) nueva cuota al 2,5% en 40 **94.048,74**; (e) con 2,5% y la misma cuota, **46,64 períodos** más (47 cuotas, la última menor) |
| 5 | $200 = X[a_{\overline{8}|3\%} + 2v^4 + 2v^8]$ → X = **19,28**; en el 4º trimestre se pagan **3X = 57,83** |
| 6 | Préstamo **137.648,31**; saldo tras la 12ª **108.276,03**; paga la mitad (54.138,02) y sigue con cuotas de **5.000**. Intereses totales **126.489,71** contra 162.351,69 sin el pago extra: ahorro **35.861,98** |
| 7 | Recibe 98; paga 10, 60, 5, 55 semestrales → TIR **10,83% semestral** = **22,83% anual** efectivo |
| 8 | (a) 80 días: **5,42%**. (b) Tasa de 180 días 3,452%, TEA 7,124%, real anual **4,004%**, real de 30 días **0,323%** |
| 9 | VP al 3,25%: HSBC 99.413,43 + Río 195.078,71 + proveedor (33.150 en t=4) 29.169,12 + contado 380.000 = **703.661,26** < 710.000 → **financiado es mejor**. El Excel del profesor descuenta lo del proveedor 3 períodos: da 704.609,25; la conclusión es la misma |
| 10 | Deuda **1.282,53** |

### Parte 2: evaluación de proyectos

| Ej. | Respuesta |
|---|---|
| 1 | Amortización (1.000 − 400)/10 = 60. FEO = 550·0,7 + 0,3·60 = **403**. FEE BU = 800·0,7 + 0,3·820 = **806**. FEE KT = 80·0,7 + 0,3·100 = **86**. VAN al 10% = **572,37** → se acepta |
| 2 | Flujos −47.000; 9.400; 11.800 ×3; 23.800 → VAN al 10% **3.000,52** (TIR 12,15%) → se acepta. Supuesto, igual que el Excel del profesor: el impuesto por la venta de la máquina vieja y el ahorro por la capacitación se pagan al cierre del año 1 |
| 3 | Diferencia de VAN = escudo fiscal de la diferencia de amortizaciones: 0,4·(15.000v + 5.000v² − 5.000v³ − 15.000v⁴) = **1.984,13** a favor del esquema acelerado |
| 4 | Supuesto: la máquina dura 5 años y se recompra en el año 5 para llegar a 10. EBITDA 360.000; flujos −280.000; 265.500 (años 1–4 y 6–9); 75.500 (año 5); 344.300 (año 10) → VAN al 15% **977.497,65**. Los 5.000 prorrateados no van |
| 5 | Estudio hundido. FEO = 22.000·0,66 + 0,34·16.000 = **19.960**; FEE = 20.000·0,66 = **13.200**. VAN al 10% **3.860,27** → se acepta |
| 6 | Estudio hundido. Amortización 100. FEO = 600·0,65 + 0,35·100 = **425**; FEE BU = 100·0,65 + 0,35·500 = **240**; FEE KT = 160·0,65 + 0,35·200 = **174**. VAN al 20% **237,39** → se acepta |
| 7 | Relevante: ahorro de 5M × 0,10 = 500.000/año, ingeniero −12.000, capacitación −2.000 en 0. No van: consultora (hundido), suba de precio (pasa igual), técnico (sigue igual). Tapitas excedentes: costarían 0,40 y se venden a 0,35, así que no conviene producirlas. FEO = 488.000·0,8 + 0,2·20.000 = **394.400**; FEE BU = 40.000·0,8 + 0,2·100.000 = **52.000**; FEE KT = 10.000·0,8 + 0,2·20.000 = **12.000**. VAN al 10% ≈ **1.313.189**. (c) Estudio de 100.000: no cambia nada (hundido). (d) Amortizar en 6 años adelanta el escudo fiscal: el VAN sube un poco (≈ 1.315.019) |

### Análisis de reemplazo

| Ej. | Respuesta |
|---|---|
| 1 | Costo anual equivalente después de impuestos por vida *n*: 19.500 · 17.727 · 16.305 · **16.043** · 16.320 → vida económica **4 años** |
| 2 | CAE: **42.500** · 43.182 · 43.819 · 44.411 · 44.961 → conviene reemplazar **cada año** con estos datos |

> [!warning] Supuestos del reemplazo
> CAE = [inversión + VP de los costos después de impuestos − escudo de la amortización − VP del valor de venta neto de impuesto] / $a_{\overline{n}|i}$. En el 2 se supone amortización de 20.000/año (100.000 en 5 años, VRC 0). Si en clase lo plantean distinto, puede cambiar el número pero no el método.

## 6. Errores en las resoluciones del drive

| Dónde | Error | Correcto |
|---|---|---|
| Compilado 3 · 2C2024 n · 1C2025 c | Justificación del PE invertida | Baja $c_v$ → sube MC → baja PE |
| Compilado 18 · 1C2023 c · 2C2018 d | "La caja no cambia" | La caja baja |
| Compilado 22 · 1C2023 g · 2C2018 i | Créditos a clientes como pasivo | Son activo corriente |
| Compilado 27 · 1C2018 f | "No hay vencimientos en el año" | La primera cuota vence a los 365 días: es PC |
| Compilado 43 · 2C2010 f | ABC = V | F: lo de la base de volumen es el costeo tradicional |
| 1C2018, Ejercicio 1 a | Responde V con una justificación que dice lo contrario | F |
| 1C2023, Problema 1 b y c | Usa 3,1% (tip tachado) | 3,232%: cuota 3 = 44.901,17 + 58.098,83; real 2,21% |
| 2C2018, Ejercicio 1 h | Justificación confusa del payback | Mide recupero, no rentabilidad |

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [Formulario y Excel del segundo parcial](Economia%20-%202P%20-%20Formulario%20y%20Excel.md) — todas las fórmulas, las funciones de Excel y qué conviene hacer a mano.
- [La empresa y la información contable](Economia%20-%20La%20empresa%20y%20la%20informaci%C3%B3n%20contable.md) — balance, partida doble, caso Patricia.
- [Información contable 2: registración y guía 5](Economia%20-%20Informaci%C3%B3n%20contable%202%20-%20Registraci%C3%B3n%20y%20gu%C3%ADa%205.md) — guía 5 resuelta entera, índices.
- [Capital de trabajo operativo y costos](Economia%20-%20Capital%20de%20trabajo%20operativo%20y%20costos.md) — NOF, absorción vs directo, ABC, pseudoequilibrio.
- [Cálculo financiero y valor tiempo del dinero](Economia%20-%20C%C3%A1lculo%20financiero%20y%20valor%20tiempo%20del%20dinero.md) — tasas, sistemas de amortización, CFT.
- [Materia - Economía](Materia%20-%20Economia.md)

<!-- notas-relacionadas:fin -->
