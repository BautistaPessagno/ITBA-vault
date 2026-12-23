---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Economia.base|Economia]]"
Tags:
  - Clase
Created: 2026-10-19
Cuatri: "2C"
temas:
  - capital de trabajo operativo
  - activo y pasivo corriente operativo
  - contabilidad de costos
  - costos de fabricación
  - materia prima, mano de obra directa y GGF
  - costos del producto y costos del período
  - costos fijos y variables
  - clasificación de costos
  - costo hundido
  - costo de oportunidad
  - costo contable y costo efectivo
  - costeo por absorción
  - costeo directo
  - costeo estándar
  - costeo basado en actividades (ABC)
  - punto de equilibrio
  - punto de pseudoequilibrio
  - análisis marginal
---
# Capital de trabajo operativo y costos

[Economía](Categories/Economia.base)

> [!info] Fuente y alcance
> Grabación de Wispr Flow [*Operating Working Capital and Cost Accounting*](https://notes.wisprflow.ai/shared/z-5nh2rj6nJKHim9NdN5Q-jkKYcPJI44itVLjrmR9yw), del **19 de octubre de 2026**. La nota usa la transcripción de la clase (pegada en el hilo) y el material de la cátedra:
> - Presentación de costos (archivado en `Pasados/A4C1/Economia/teoricas/contabilidad/epi09_costos_09.pdf`) (23 páginas),
> - Apunte de Economía para Ingenieros (archivado en `Pasados/A4C1/Economia/teoricas/contabilidad/13-03-06 APUNTE EPI.pdf`), capítulo 2 (costos, ABC, punto de equilibrio y análisis marginal).
>
> La grabación sigue después del "gracias" del profesor con conversaciones que no son de la clase. **Quedaron afuera.** Los ejemplos numéricos de ABC y de punto de equilibrio no se desarrollaron en clase: el profesor pidió leerlos en el apunte, y acá están resueltos desde ahí.

## Resumen

- El **capital de trabajo operativo** es el activo corriente que necesita el giro (caja mínima, créditos, inventarios) menos los pasivos que el mismo giro genera sin costo (proveedores, sueldos e impuestos a pagar). Lo que no cubren esos pasivos hay que financiarlo con fondos **onerosos**, y en evaluación de proyectos aparece como una **inversión**.
- Los **costos de fabricación** (materia prima, mano de obra directa y gastos generales de fabricación) pasan primero por el **inventario** y llegan a resultados recién cuando se vende. Administración, comercialización y finanzas van **directo a resultados**.
- **Absorción** mete los gastos fijos de fabricación en el costo del producto; **directo** los manda al resultado del período. Si se produce más de lo que se vende, absorción muestra **más** utilidad.
- **ABC** asigna los costos indirectos según las actividades que consume cada producto. Suele mostrar que los productos especiales de bajo volumen eran más caros de lo que decía el costeo tradicional.
- **Punto de equilibrio:** el volumen con beneficio cero. El **pseudoequilibrio** solo considera los costos propios del producto y sirve para decidir si discontinuarlo.

## 1. Capital de trabajo operativo

En la [clase anterior de contabilidad](Economia%20-%20Informaci%C3%B3n%20contable%202%20-%20Registraci%C3%B3n%20y%20gu%C3%ADa%205.md) el capital de trabajo era contable: $AC - PC$. El **operativo** se queda solo con las partidas del giro del negocio.

$$KT_{op} = \underbrace{(\text{caja mínima} + \text{créditos por ventas} + \text{bienes de cambio})}_{\text{activo corriente operativo}} - \underbrace{(\text{proveedores} + \text{sueldos a pagar} + \text{impuestos a pagar})}_{\text{pasivo corriente operativo}}$$

| Queda afuera | Por qué |
|---|---|
| Inversiones financieras de corto plazo | No hacen falta para operar |
| Caja por encima de la mínima | Es un excedente, no una necesidad del giro |
| Deuda bancaria de corto plazo | Es financiación **onerosa**: es una de las formas de cubrir el $KT_{op}$, no algo que lo reduzca |

En clase también se lo llama **necesidades operativas de fondos**. Estas cuentas no las maneja el área financiera sino **la línea**: el gerente de operaciones, el de ventas, el comercial.

**Idea clave.** Cuando crecen las ventas, crecen los créditos y los inventarios, pero también crecen solos proveedores, sueldos e impuestos a pagar. Esos pasivos operativos financian parte de la necesidad sin costo explícito. **La parte que no cubren** hay que financiarla con recursos onerosos: deuda o aportes.

Es exactamente el ejercicio 7 de la guía 5: más ventas exigían $420 más de créditos y stock, la deuda comercial cubría $220 y faltaban **$200** de financiación.

> [!tip] Cómo reaparece en proyectos de inversión
> En la evaluación de proyectos (clases del 27/10 y 3/11 según el cronograma (archivado en `Pasados/A4C1/Economia/Crono 2 2026.pdf`)), el aumento del $KT_{op}$ se carga como **inversión** en el flujo de fondos. En palabras del profesor: en un proyecto no solo se invierte en máquinas, equipos y rodados, sino también, "muchas veces y de manera significativa", en capital de trabajo operativo.

## 2. Costos de fabricación

**Por qué le importa a un ingeniero:** el objetivo es **reducir los costos para aumentar el valor de la empresa**, y para reducirlos hay que conocer qué los genera.

Costo: medida de los recursos usados o sacrificados para un propósito ("un sacrificio de recursos en pos de un objetivo"). La **contabilidad de presentación** (para terceros) y la **de gestión** (para decidir) los miden con fines distintos.

| Componente | Qué es | Ejemplo de la cátedra | Directo o indirecto |
|---|---|---|---|
| Materia prima (MP) | Lo que pasa a ser parte del producto y se puede rastrear en él | La radio, el volante y las cinco ruedas de un auto | Directo |
| Mano de obra directa (MOD) | Trabajo rastreable al producto | Operarios de la línea de montaje | Directo |
| Gastos generales de fabricación (GGF) | Todo el resto de la fábrica: se **comparte** entre productos | Sueldo del supervisor de planta, mantenimiento, porteros y vigiladores, lubricantes, limpieza, amortización de máquinas que usan varios productos | Indirecto |

Criterio del profesor para reconocer un costo directo: **si desaparece el producto, desaparece ese costo**.

Fuera de la fábrica están los gastos de **comercialización** (conseguir y despachar el pedido), de **administración** y **financieros**. No tienen un producto como objetivo: se identifican con un **período**.

En una empresa industrial los inventarios (los "bienes de cambio" de la vinoteca de Patricia) se dividen en **materias primas, producción en proceso y producto terminado**.

### Costo del producto y costo del período

| Tipo | Qué incluye | Dónde aparece |
|---|---|---|
| Costo del **producto** | MP + MOD + GGF | Primero en **bienes de cambio** (balance). Pasa a **costo de mercadería vendida** (resultados) recién cuando se vende |
| Costo del **período** | Administración, ventas, finanzas | **Directo a resultados**, en el período en que se incurren |

Flujo: compras → MP → producción en proceso (+ MOD + GGF) → producto terminado → costo de mercadería vendida. Consecuencia: **el costo que entra al resultado depende de lo vendido, no de lo producido**.

### Fijos y variables (dentro del rango relevante)

| | Total | Por unidad |
|---|---|---|
| **Variable** | Cambia con el nivel de actividad | Constante |
| **Fijo** | Constante | Baja al aumentar la actividad |

El rango relevante importa: a largo plazo todos los costos son variables (lo mismo que en [Micro clase 3](Economia%20-%20Micro%20Clase%203%20-%20Producci%C3%B3n%20y%20costos.md)).

## 3. Otras clasificaciones de costos

| Clasificación | Definición | Para qué sirve |
|---|---|---|
| Recurrente / no recurrente | Se repite con la producción (alquiler, insumos) o es extraordinario (una campaña puntual) | Proyectar costos |
| Directo / indirecto | Se asigna fácilmente a un producto o requiere una regla de reparto | Costeo |
| Estándar (predeterminado) | Lo que **debería** costar en condiciones normales, fijado antes de producir | Proyectar, presupuestar y controlar desvíos |
| Histórico | Lo que efectivamente costó | Analizar lo que pasó |
| Contable / efectivo | El efectivo se paga (materia prima, mano de obra, electricidad, teléfono); el contable incluye además las amortizaciones, que no se pagan | En proyectos solo cuentan los efectivos; los contables afectan el impuesto a las ganancias |
| Hundido | Ya se incurrió y **pertenece a todas las alternativas** (por ejemplo, un estudio de mercado ya pagado) | **No** se considera al decidir |
| De oportunidad | Lo que vale la mejor alternativa rechazada. Para el profesor, "todo costo es un costo de oportunidad" | **Sí** se considera al decidir |
| Gasto / inversión | El gasto se refiere a un período (las lapiceras de la oficina); la inversión rinde en varios períodos (una máquina, una marca, capacitación) | Resultados vs activo |

## 4. Sistemas de costeo

### Absorción vs directo

La **única diferencia** es dónde van los **GGF fijos**.

| | Costeo por absorción | Costeo directo |
|---|---|---|
| MP, MOD, GGF variables | Costo del producto | Costo del producto |
| **GGF fijos** | **Costo del producto** (se prorratean entre lo producido) | **Gasto del período** |
| Gastos de administración, ventas y finanzas | Gasto del período | Gasto del período |
| La utilidad depende de… | Lo vendido **y lo producido** | Solo lo vendido |

En clase: con $100.000 por mes de GGF fijos, en costeo directo los $100.000 van enteros al resultado. En absorción pasan primero por los productos, y si se produce más de lo que se vende, parte queda en el inventario. **Cuando la producción supera la venta, el costeo directo da un resultado menor que el de absorción.**

> [!example] Con números (supuestos de estudio, no de la clase)
> Supongamos que con esos $100.000 se producen 1.000 unidades y se venden 800.
> - **Absorción:** cada unidad absorbe $100 de fijos. Las 200 que quedan en stock se llevan **$20.000** al balance. Al resultado van solo $80.000.
> - **Directo:** los $100.000 van enteros al resultado del mes.
>
> La utilidad por absorción es **$20.000 mayor**. Cuando se vendan esas 200 unidades, la diferencia se revierte: a largo plazo los dos sistemas dan el mismo costo total.

> [!warning] Por qué importa
> Con absorción se puede "mejorar" el resultado de un período **produciendo de más**: el stock esconde gastos fijos. Por eso para decisiones internas se prefiere el costeo directo y el análisis marginal.

> [!warning] Precisión sobre "solo los costos directos"
> En clase se dijo que en el costeo directo "solo los costos directos forman parte del producto". Según la presentación (archivado en `Pasados/A4C1/Economia/teoricas/contabilidad/epi09_costos_09.pdf`) (pág. 15) y el apunte (§2.3.2), el costo del producto incluye MP, MOD **y los GGF variables**, que son indirectos. Por eso también se lo llama **costeo variable**: la línea divisoria es fijo o variable, no directo o indirecto.

### Costeo estándar

Técnica para presupuestar y controlar. Ejemplo de clase: anticipar cuánto van a costar la materia prima, la mano de obra y los gastos generales para hacer 100.000 unidades. Se predetermina cuánto **deberían** valer los factores de fabricación a partir de estudios técnico-económicos, y después se compara lo real contra lo estándar para corregir desvíos.

### Costeo basado en actividades (ABC)

Es un **modelo gerencial, no contable**. Los recursos son consumidos por **actividades**, y las actividades por los **objetos de costo** (productos, clientes, regiones). Muestra la empresa como un conjunto de procesos más que como una jerarquía de departamentos. Puede ser histórico o predeterminado.

Lo que agregó el profesor:
- Se usa sobre todo en **empresas de servicios**, donde la mayoría de los costos son indirectos.
- Sirve para costear otros objetos además de productos: **cuánto cuesta un cliente o un canal de distribución**.
- Es **gerencial** porque para implementarlo hay que conocer a fondo las actividades. Eso deja ver cuáles se hacen mal y hay que mejorar, y cuáles se hacen "porque siempre se hicieron" sin agregar valor y hay que eliminar.

Pasos: identificar actividades → asignarles costos → definir el *cost driver* de cada una → tasa = costo de la actividad / unidades del driver → costo del producto = tasa × actividad consumida.

**Ejemplo del apunte: Citrus**, con $2.000.000 de costos indirectos. Es la lectura que el profesor dejó para los alumnos. Todos los números están verificados.

| Datos | Lujo | Regular |
|---|---|---|
| Materia prima | $150 | $112 |
| Mano de obra directa | $16 (1,6 h) | $8 (0,8 h) |
| Volumen | 5.000 u. | 40.000 u. |

**Tradicional:** se reparte por horas de MOD. Total de horas: 5.000 × 1,6 + 40.000 × 0,8 = 40.000. La tasa es $2.000.000 / 40.000 = **$50 por hora**.

**ABC:**

| Actividad | Driver | Costo | Unidades del driver | Tasa | Lujo | Regular |
|---|---|---|---|---|---|---|
| Abastecimiento | Órdenes | 84.000 | 1.200 | $70 | 400 → 28.000 | 800 → 56.000 |
| Reprocesamiento | Órdenes | 216.000 | 900 | $240 | 300 → 72.000 | 600 → 144.000 |
| Testeo | Tests | 450.000 | 15.000 | $30 | 4.000 → 120.000 | 11.000 → 330.000 |
| Máquinas | Horas | 1.250.000 | 50.000 | $25 | 20.000 → 500.000 | 30.000 → 750.000 |
| **Total** | | **2.000.000** | | | **720.000** (144/u.) | **1.280.000** (32/u.) |

| Costo unitario | Lujo tradicional | Lujo ABC | Regular tradicional | Regular ABC |
|---|---|---|---|---|
| MP + MOD | 166 | 166 | 120 | 120 |
| Indirectos | 80 | **144** | 40 | **32** |
| **Total** | **246** | **310** | **160** | **152** |

El costeo tradicional **subsidiaba al producto de lujo**: de bajo volumen, pide muchas más órdenes, tests y reprocesos por unidad de lo que reflejan sus horas de MOD.

## 5. Punto de equilibrio

Con precio constante y costos lineales:

$$IT = p\,q \qquad CT = CF + c_v\,q \qquad IT = CT \;\Rightarrow\; q^* = \frac{CF}{p - c_v}$$

Sirve sobre todo para **decisiones tácticas de corto plazo**. Las rectas suponen precio y costo variable medio constantes, algo razonable dentro de cierto rango. Se puede calcular por producto o para toda la empresa con promedios ponderados de volúmenes. Depende de la proporción de costos fijos, del precio y del costo variable medio.

$p - c_v$ es la **contribución marginal** por unidad: lo que aporta cada unidad para cubrir los fijos. Por encima de $q^*$ hay ganancia; por debajo, pérdida. Cuanto más bajo el punto de equilibrio, menos expuesta está la empresa a caídas de ventas.

### Pseudoequilibrio: ¿conviene discontinuar un producto?

Los costos fijos de un producto *i* se separan en **propios** ($F_i$), que desaparecen si se discontinúa, y **de estructura asignados** ($F_{ei}$), que la empresa paga igual. Ejemplo de clase: el sueldo del gerente general se reparte entre productos, pero si se elimina uno, el gerente sigue cobrando lo mismo. El pseudoequilibrio también se llama **punto de discontinuidad**: marca cuándo el producto "se paga por sí mismo".

$$Q_{i,\text{pseudoeq}} = \frac{F_i}{p_i - w_i} \qquad Q_{i,\text{eq}} = \frac{F_i + F_{ei}}{p_i - w_i}$$

![](Attachments/Economia%20-%20Costos%20-%20Punto%20de%20pseudoequilibrio%20y%20zonas.png)

| Zona | Volumen | Qué cubre el producto | Decisión |
|---|---|---|---|
| **A** | Menor que el pseudoequilibrio | Ni sus costos variables y fijos propios | Discontinuar, o subir el volumen con urgencia |
| **B** | Entre pseudoequilibrio y equilibrio | Lo propio, y **aporta algo** a la estructura | **Mantener a corto plazo**: discontinuarlo empeora el resultado total. A largo plazo tiene que pasar a C, y no sirve si todos los productos están en B |
| **C** | Mayor que el equilibrio | Todo, incluida su parte de la estructura | Buen producto |

Ejemplo del apunte: $p = 20$, $w = 10$, $F_i = 5.000$, $F_{ei} = 5.000$. Pseudoequilibrio en **500 u.**, equilibrio en **1.000 u.** Con 3.000 u. vendidas está en la zona C.

> [!bug] El gráfico del apunte rotula mal la recta de arriba (pág. 40)
> Las dos rectas punteadas dicen "$F_{i\,propios} + w_i Q_i$". La de arriba arranca en $F_{i\,propios} + F_{i\,asignados}$, así que debería decir **$F_{i\,propios} + F_{i\,asignados} + w_i Q_i$**. Si no, no se entiende por qué corta la recta de ventas más a la derecha.

### Análisis marginal

Utilidad unitaria "contable" con los mismos datos y 3.000 u.:

$$u_i = (p_i - w_i) - \frac{F_i + F_{ei}}{Q_i} = 10 - \frac{10.000}{3.000} = 6{,}67$$

Pero una unidad más **no** agrega $6,67: agrega $p_i - w_i = 10$, porque los fijos no cambian. Esa es la **utilidad marginal unitaria**. La **tasa de utilidad marginal** es $m_i = (p_i - w_i)/p_i = 50\%$: por cada $100 más de ventas por volumen, se ganan $50 más.

> [!bug] Signo cambiado en la fórmula de utilidad unitaria del apunte (pág. 37)
> El apunte escribe $u_i = (p_i - w_i) + (F_i + F_{ei})/Q_i$. Los fijos **se restan**. La cuenta numérica del mismo apunte sí los resta (da 6,67), así que es un error de tipeo en la fórmula.

## 6. Extra de la presentación: optimización de costos de diseño

**No se dio en clase.** La presentación (págs. 21–23) cierra con el costo del ciclo de vida: un cambio de diseño cuesta más cuanto más tarde se hace. También muestra un método para minimizar costos: escribir el costo en función de la variable de diseño, derivar e igualar a cero, y comprobar con la segunda derivada que es un mínimo.

Ejemplo: costo de operar un avión, $CT = 0{,}04\,n\,v^{3/2} + 300.000\,n/v$.

$$\frac{dCT}{dv} = 0{,}06\,n\,v^{1/2} - \frac{300.000\,n}{v^2} = 0 \;\Rightarrow\; v^{5/2} = 5.000.000 \;\Rightarrow\; v \approx 478{,}2 \text{ mph}$$

> [!bug] La velocidad óptima no es 490,68 mph (pág. 23)
> Despejando la derivada de la propia diapositiva da **v ≈ 478,18 mph** (verificado con Python). Con 490,68 la derivada no se anula. La segunda derivada también está mal escrita: es $0{,}03\,n/v^{1/2} + 600.000\,n/v^3$, no "$0{,}028/v^{1/2} - 300.000/v^3$". La conclusión se mantiene: es positiva, así que es un mínimo.

## Pendiente

- El profesor pidió leer en el apunte el ejemplo de **ABC vs costeo tradicional** (está desarrollado arriba) y el de **punto de equilibrio**. El ejemplo de *costeo marginal* que sigue en el apunte (pág. 41 en adelante) no se pasó a esta nota.

## Preguntas de repaso

1. ¿Por qué la deuda bancaria de corto plazo no se resta en el capital de trabajo operativo y los proveedores sí?
2. ¿En qué momento un sueldo de un operario de planta pasa a afectar el resultado? ¿Y el de un empleado administrativo?
3. Si una empresa produce más de lo que vende, ¿qué sistema de costeo muestra mayor utilidad y por qué?
4. ¿Por qué ABC le asigna más costo indirecto al producto de lujo de Citrus?
5. Un producto está entre su pseudoequilibrio y su equilibrio. ¿Conviene discontinuarlo? ¿Por qué no pueden estar todos los productos ahí?
6. ¿Por qué un costo hundido no entra en una decisión y un costo de oportunidad sí?

### Verdadero o falso y conceptos

> [!question]- Un aumento del ciclo de caja indica mejor eficiencia.
> **F.** Ciclo de caja = días de inventario + días de cobro − días de pago. Más días = la plata queda más tiempo inmovilizada: peor liquidez y más necesidad de financiar KT.

> [!question]- Reducir el costo variable unitario baja el MC y sube el PE.
> **F.** $MC = p - c_v$: si baja $c_v$, el MC **sube** y $Q^* = CF/MC$ **baja**.

> [!question]- Si sube el plazo promedio de cobranza, sube el ciclo de caja.
> **V.** Los días de cobro suman en el ciclo.

> [!question]- Bajar los costos fijos baja el PE.
> **V.** $Q^* = CF/(p - c_v)$.

> [!question]- Compra a crédito y vende al contado; ante una **contracción** sostenida de ventas la caja **disminuye**.
> **V.** Cobra menos al contado mientras sigue pagando proveedores por compras anteriores, que eran más altas.

> [!question]- El KT (fondo de maniobra) es la parte del activo corriente financiada con recursos de largo plazo.
> **V.** $KT = AC - PC = (PN + PNC) - ANC$.

> [!question]- Vende a crédito y compra al contado; ante una **expansión** la caja aumenta en el corto plazo.
> **F.** La caja **baja**: paga ya las compras para vender más y cobra después.

> [!question]- Eliminar un producto depende de los fijos de estructura prorrateados.
> **F.** Se pagan igual. Se decide con el **pseudoequilibrio**: si la contribución cubre los fijos **propios**.

> [!question]- El KT operativo varía con el crédito a clientes.
> **V.** Los **créditos por ventas son activo** corriente operativo.

> [!question]- El KT operativo varía con los créditos a clientes, los stocks y las deudas comerciales.
> **V.** $KT_{op}$ = créditos + bienes de cambio + caja mínima − proveedores − otras deudas operativas.

> [!question]- El KT operativo (NOF) es la parte del activo no financiada con pasivos espontáneos.
> **V.** Activo corriente operativo menos proveedores, sueldos e impuestos a pagar; el resto se financia con fondos onerosos.

> [!question]- Costos hundidos = máximo ingreso de usar el bien en otro fin.
> **F.** Eso es el **costo de oportunidad**. Hundido = ya incurrido e irrecuperable.

> [!question]- Si la producción sube 50% y pide 50% más de superficie, el alquiler del galpón es fijo.
> **V (discutible).** Es un costo **fijo escalonado**: no varía por unidad dentro del rango relevante; salta de nivel cuando se amplía la capacidad.

> [!question]- Las NOF pueden ser mayores que el fondo de maniobra.
> **V.** Si hay deuda bancaria de corto plazo, sube el PC y baja el FM, pero las NOF no cambian.

> [!question]- Mayor rotación de inventario = mejor ciclo operativo.
> **V.** Días de inventario = 360 / rotación.

> [!question]- Todos los costos de fabricación son pagos en efectivo.
> **F.** La depreciación fabril es costo de fabricación y no es caja.

> [!question]- ABC asigna los indirectos con una base de volumen (horas-hombre, horas-máquina, $ de material).
> **F.** Eso es el costeo **tradicional**. ABC asigna por **actividades** con un *cost driver* para cada una (órdenes, tests, preparaciones).

> [!question]- Entre pseudoequilibrio y equilibrio el producto cubre variables y fijos propios y aporta a los generales.
> **V.** Zona B: mantenerlo a corto plazo.

> [!question]- Las NOF pueden ser negativas sin que sea un problema. (1C2026)
> **V.** Si se cobra al contado y se paga a plazo (supermercados), proveedores > créditos + stock: la operación se financia con los proveedores.

> [!question]- ¿Qué empresa sufre un bache financiero cuando se expanden sus ventas? (1C2009)
> La que vende a crédito y compra al contado: paga hoy el volumen nuevo y cobra después. Ejemplo: vende 100 a 60 días y compra 70 al contado; si pasa a vender 150, este mes paga 105 y sigue cobrando las ventas viejas de 100.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [Información contable 2: registración y guía 5](Economia%20-%20Informaci%C3%B3n%20contable%202%20-%20Registraci%C3%B3n%20y%20gu%C3%ADa%205.md) — define el capital de trabajo contable y resuelve el ejercicio 7 de la guía 5, que es un cálculo de necesidad de financiación del capital de trabajo.
- [Micro clase 3: producción y costos](Economia%20-%20Micro%20Clase%203%20-%20Producci%C3%B3n%20y%20costos.md) — costos fijos, variables y marginales desde la microeconomía.
- [Micro clase 4: competencia perfecta](Economia%20-%20Micro%20Clase%204%20-%20Competencia%20perfecta.md) — la decisión de cierre compara precio con costo variable, la misma lógica que el pseudoequilibrio.

<!-- notas-relacionadas:fin -->
