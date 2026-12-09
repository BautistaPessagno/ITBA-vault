---
categories:
  - "[[ITBA.base|ITBA]]"
Tags:
  - Clase
Created: 2026-10-12
Materia: "[[Economia.base|Economia]]"
temas:
  - IPC e inflación
  - deflación y desinflación
  - costos de la inflación
  - mercado de trabajo y PEA
  - desempleo friccional estructural y cíclico
  - pobreza e indigencia
  - distribución del ingreso y Gini
  - política fiscal
  - multiplicadores del gasto impuestos y transferencias
  - estabilizadores automáticos
  - resultado fiscal y sostenibilidad de la deuda
---
# Economía - Macro clase 2: inflación, empleo y política fiscal

[Economía](Categories/Economia.base)

## Resumen

El IPC mide la evolución de precios de consumo; las tasas laborales distinguen ocupación, búsqueda de empleo e inactividad; los indicadores sociales describen pobreza y distribución. La política fiscal modifica gasto, impuestos y transferencias para influir sobre la demanda agregada, con efectos multiplicadores y restricciones de financiación.

Fuente: [Macro, Clase 2.pdf](%5FMaterial/economia/teoricas/macro/Clase%202.pdf), 82 páginas. Indicadores en páginas 5 a 49 y política fiscal en 51 a 81. El [cronograma](%5FMaterial/economia/Crono%202%202026.pdf) distribuye estos temas entre el 1 y el 8 de septiembre de 2026; esta nota sigue el PDF y no fija una fecha única de dictado. Los datos de coyuntura del archivo se toman como ejemplos históricos.

## 1. Nivel de precios e inflación

El nivel de precios es una medida agregada. La inflación es su aumento sostenido y generalizado; no se identifica por el cambio de precio de un solo bien. Un aumento aislado puede ser un cambio de precios relativos.

El índice de precios al consumidor sigue el costo de una canasta con ponderaciones. En el modelo de canasta fija utilizado para estudiar:

$$IPC_t=\frac{\sum_i p_{i,t}q_{i,0}}{\sum_i p_{i,0}q_{i,0}}\times100$$
$$\pi_t=\frac{IPC_t-IPC_{t-1}}{IPC_{t-1}}$$

La última fórmula da una tasa decimal. Para expresarla en porcentaje, se multiplica por 100. Si el IPC pasa de 200 a 210, la inflación es 5%, no 10%: diez es el aumento en puntos del índice.

| Concepto | Qué ocurre |
|---|---|
| Inflación | Sube el nivel general de precios |
| Desinflación | Baja la tasa de inflación; con tasa todavía positiva, los precios siguen subiendo |
| Deflación | Cae el nivel general de precios |

Como complemento de cálculo para ejercicios:

$$1+\pi_{\text{acumulada}}=\prod_t(1+\pi_t)$$

Dos meses de 5% implican $1{,}05^2-1=10{,}25\%$, no 10%. El índice de base no debe confundirse con la fecha en que se relevaron las ponderaciones de la canasta.

### IPC frente a deflactor

El IPC sigue bienes y servicios de consumo, incluidos importados. El deflactor del PBI corresponde a la producción interna y, en el esquema de precios constantes, utiliza las cantidades producidas en el período. No se reemplaza automáticamente uno por otro.

Para medir la variación real de un ingreso nominal:

$$g_{\text{real}}=\frac{1+g_{\text{nominal}}}{1+\pi}-1$$

Un salario que aumenta 5% frente a precios que aumentan 10% pierde aproximadamente 4,55% de poder adquisitivo.

## 2. Costos de la inflación

| Costo del PDF | Mecanismo |
|---|---|
| Suela de zapatos | Tiempo y recursos dedicados a reducir saldos de dinero que pierden poder adquisitivo |
| Menú | Recursos necesarios para modificar listas, sistemas y precios con frecuencia |
| Unidad de cuenta | Dificultad para comparar valores, interpretar resultados y fijar contratos en una unidad inestable |

La inflación inesperada también altera el valor real de contratos nominales: una deuda fija se devuelve con dinero de menor poder adquisitivo del previsto. El efecto depende de la indexación y de lo pactado, por lo que no se aplica igual a todos los contratos.

La página 14 explica que reducir inflación puede tener costos de actividad y empleo. El costo de la desinflación depende del contexto y de las políticas; el umbral de 2–3% mencionado allí es una referencia del ejemplo, no una ley universal.

## 3. Mercado de trabajo

![Clasificación del mercado laboral](Attachments/Economia%20-%20Macro%20Clase2%20-%20Mercado%20de%20trabajo.png)

*Fuente: página 17 del PDF. Esquema didáctico de población activa e inactiva.*

$$PEA=O+D$$

La población económicamente activa reúne ocupados y desocupados. Estar sin trabajo no alcanza para ser clasificado como desocupado: se requiere búsqueda activa y disponibilidad para trabajar.

| Categoría | Criterio utilizado en el material |
|---|---|
| Ocupado | Tiene una ocupación; la referencia básica es haber trabajado al menos una hora en la semana |
| Desocupado | No tiene ocupación y busca trabajo activamente |
| Subocupado horario | Trabaja menos de 35 horas por causas involuntarias y está dispuesto a trabajar más |
| Sobreocupado | Trabaja más de 45 horas semanales |
| Inactivo | No tiene ocupación ni busca activamente |

Un subocupado sigue siendo ocupado. No se suma de nuevo al construir la PEA.

### Tasas y denominadores

$$\text{Actividad}=\frac{PEA}{Población}\times100$$
$$\text{Empleo}=\frac{O}{Población}\times100$$
$$\text{Desocupación}=\frac{D}{PEA}\times100\qquad
\text{Subocupación}=\frac{O_{sub}}{PEA}\times100$$

**Diferencia con la página 19.** La diapositiva llama "demandantes" a $(D+O_{sub})/PEA$ y hace una referencia general a mayores de 14 años. Esa expresión no debe confundirse con la tasa oficial de **ocupados demandantes de empleo**, cuyo numerador son ocupados que buscan otra ocupación. Subocupación y búsqueda no son equivalentes. Además, las tasas generales de actividad y empleo de la EPH usan población total de referencia; las tasas por edad usan su universo específico. Véanse las definiciones del [INDEC, aspectos metodológicos](https://www.indec.gob.ar/uploads/informesdeprensa/mercado_trabajo_eph_2trim25C42A813B2A.pdf#page=19). En un ejercicio, explicitar el universo y la convención pedida.

### Ejemplo de estudio: cae el desempleo sin crearse trabajo

Supongamos población de referencia de 1.000 personas, con 600 ocupados y 60 desocupados. La PEA es 660, la actividad 66%, el empleo 60% y la desocupación $60/660=9{,}09\%$.

Si 20 desocupados dejan de buscar, quedan 40 desocupados y una PEA de 640. La desocupación baja a 6,25%, pero siguen existiendo 600 puestos ocupados. La tasa de empleo no cambió y cayó la participación.

Este es el efecto del trabajador desanimado. El trabajador adicional es otro mecanismo: ante una pérdida de ingresos del hogar, un miembro que antes estaba inactivo empieza a buscar empleo y aumenta la PEA. Por eso hay que mirar varias tasas juntas.

## 4. Tipos de desempleo

| Tipo | Explicación |
|---|---|
| Friccional | Buscar un puesto y emparejar trabajadores con vacantes lleva tiempo |
| Estructural | Desajustes de habilidades, ubicación o condiciones del mercado impiden que coincidan oferta y demanda laboral |
| Cíclico | La caída de actividad reduce la demanda de trabajo |

En la descomposición de la clase:

$$u_{\text{natural}}=u_{\text{friccional}}+u_{\text{estructural}}$$
$$u_{\text{efectivo}}=u_{\text{natural}}+u_{\text{cíclico}}$$

La tasa natural no es cero ni constante: cambia con la demografía, las instituciones, la información y la capacitación. El componente cíclico expresa la desviación respecto de ella.

El PDF discute salarios de eficiencia, sindicatos, salarios mínimos y desajustes como mecanismos posibles del componente estructural. Son explicaciones dentro del modelo; no permiten atribuir todo el desempleo observado a una sola causa.

El crecimiento suele asociarse con menor desempleo cíclico, pero una tasa baja no describe por sí sola calidad del empleo, horas, informalidad ni salarios.

## 5. Pobreza, indigencia y distribución

El método de la línea compara el ingreso del hogar con una canasta correspondiente a su composición:

- La canasta básica alimentaria, CBA, determina el umbral de indigencia.
- La canasta básica total, CBT, agrega necesidades no alimentarias y determina el umbral de pobreza.

Los dos conceptos no equivalen a desigualdad. Una economía puede mejorar ingresos de todos sin cambiar sus participaciones relativas, o cambiar la distribución sin eliminar la pobreza.

### Curva de Lorenz y Gini

![Curva de Lorenz y coeficiente de Gini](Attachments/Economia%20-%20Macro%20Clase2%20-%20Curva%20de%20Lorenz.png)

*Fuente: página 41. El eje horizontal acumula personas u hogares de menor a mayor ingreso; el vertical acumula su participación en el ingreso.*

$$Gini=\frac{A}{A+B}$$

$A$ es el área entre la diagonal de igualdad y Lorenz; $B$ es el área debajo de Lorenz. En el esquema usual, 0 corresponde a igualdad perfecta y 1 al extremo de concentración. Cuanto más se aleja la curva de la diagonal, mayor es la desigualdad.

La brecha de ingresos compara el ingreso del decil 10 con el del decil 1. Hay que mantener la misma unidad de análisis y definición de ingreso en ambos grupos. A diferencia del Gini, esta brecha no describe lo que sucede en los deciles intermedios.

## 6. Instrumentos de política fiscal

El Estado modifica compras de bienes y servicios $G$, impuestos $T$ y transferencias $TR$. En este bloque, el PDF incluye consumo e inversión públicos dentro de $G$.

$$Y_D=Y-T+TR$$

Las transferencias aumentan el ingreso disponible, pero no son una compra directa de producción. Afectan la demanda cuando sus receptores gastan parte de ese ingreso.

| Política | Instrumentos, manteniendo lo demás constante | Efecto inicial sobre DA |
|---|---|---|
| Expansiva | Subir $G$, bajar $T$ o subir $TR$ | Desplazamiento a la derecha |
| Contractiva | Bajar $G$, subir $T$ o bajar $TR$ | Desplazamiento a la izquierda |

![Política fiscal expansiva](Attachments/Economia%20-%20Macro%20Clase2%20-%20Politica%20fiscal%20expansiva.png)

*Fuente: página 60. El ejemplo parte de una brecha recesiva y desplaza DA hacia el producto potencial.*

Ante una brecha recesiva, la expansión puede aumentar actividad y empleo. Si la economía ya está por encima de su producto potencial, esa misma expansión puede agravar la presión sobre precios. El diagnóstico inicial importa.

## 7. Multiplicadores

La propensión marginal a consumir es la parte de cada peso adicional de ingreso disponible que se destina a consumo:

$$c=PMC=\frac{\Delta C}{\Delta Y_D},\qquad0<c<1$$

En el modelo simple de precios dados, capacidad para responder con producción, economía cerrada, inversión autónoma e impuestos de suma fija:

$$C=C_0+c(Y-T+TR)\qquad Y=C+I+G$$

Al despejar:

$$Y=\frac{C_0+I+G-cT+cTR}{1-c}$$

| Cambio | Multiplicador | Motivo |
|---|---:|---|
| Gasto público | $k_G=1/(1-c)$ | La primera ronda entra completa a la demanda |
| Transferencias | $k_{TR}=c/(1-c)$ | Primero se consume solo una fracción de la transferencia |
| Impuestos de suma fija | $k_T=-c/(1-c)$ | Subir impuestos reduce ingreso disponible y consumo |

Con $c=0{,}5$, aumentar $G$ en 10 aumenta $Y$ en 20. Aumentar transferencias en 10 o bajar impuestos en 10 aumenta $Y$ en 10, bajo esos supuestos.

![Comparación de multiplicadores](Attachments/Economia%20-%20Macro%20Clase2%20-%20Multiplicadores.png)

*Fuente: página 67. El mecanismo es una sucesión de rondas de gasto. La figura mezcla las etiquetas "MM" y "billion"; para los cálculos conservar una sola unidad monetaria.*

### Impuestos proporcionales y estabilizadores automáticos

Si $T=T_0+tY$, parte de cada aumento de ingreso se recauda automáticamente. El consumo adicional de cada ronda es menor. Como desarrollo algebraico de la explicación de la página 68:

$$k_G=\frac{1}{1-c(1-t)}$$

Para $c=0{,}8$ y $t=0{,}25$, el multiplicador baja de 5 a 2,5. Esta derivación conserva los demás supuestos del modelo simple.

Los estabilizadores automáticos operan sin aprobar una medida nueva cada vez que cambia el ciclo: en recesión cae la recaudación y pueden aumentar prestaciones ligadas a pérdida de ingresos; en expansión sucede lo contrario. Cambia el monto recaudado por la base económica, sin requerir que cambie la alícuota.

**Límite del cálculo.** El multiplicador simple no es una predicción exacta para cualquier economía. Importaciones, cambios de tasas de interés, reacción monetaria y restricciones de capacidad pueden alterar su magnitud. El modelo OA–DA permite estudiar también el efecto sobre precios.

## 8. Resultado fiscal y deuda

La página 70 usa el esquema:

$$RF=T-G-TR$$

$RF>0$ es superávit y $RF<0$, déficit. Para comparar resultados primarios y financieros hay que indicar si se incluyen intereses. Una política expansiva deteriora inicialmente el resultado fiscal si lo demás se mantiene constante; también el propio ciclo modifica recaudación y prestaciones.

El déficit es un flujo del período. La deuda es un stock a una fecha. El cociente deuda/PBI relaciona ese stock con la escala anual de la economía; por eso puede aumentar por nueva deuda o por una caída del producto.

El PDF menciona deuda, emisión y venta de activos como fuentes de financiación. Su disponibilidad y sus consecuencias son distintas: vender activos no es una fuente ilimitada, y emitir no elimina la restricción real de recursos.

### Sostenibilidad en el ejemplo de la cátedra

Con $b$ igual a deuda/PBI, $r$ tasa de interés real, $g$ crecimiento real y $d$ déficit primario como proporción del PBI, el esquema aproximado de la página 74 es:

$$\Delta b\approx d+(r-g)b$$

Para estabilizar la razón de deuda:

$$d\approx-(r-g)b$$

Si $r=6\%$, $g=5\%$ y $b=0{,}60$:

$$d=-(0{,}06-0{,}05)0{,}60=-0{,}006$$

Se necesita un **superávit primario de aproximadamente 0,6% del PBI**. El signo negativo aparece porque $d$ se definió como déficit. Es una aproximación que omite, entre otros factores, cambios de valuación de deuda en moneda extranjera.

Las obligaciones futuras del sistema previsional son un ejemplo de compromisos que afectan las cuentas públicas aunque no estén enteramente registrados en el stock de deuda convencional. El envejecimiento de la población puede modificar esa carga.

## Preguntas de repaso

1. ¿Bajar de 10% a 5% de inflación significa que bajaron los precios? No, aumentan más lentamente.
2. ¿Puede caer la tasa de desocupación porque la gente está peor? Sí, si deja de buscar y pasa a inactividad.
3. ¿Por qué $k_G$ supera a $k_{TR}$ en el modelo simple? El gasto entra completo en la primera ronda y la transferencia solo en la parte consumida.
4. ¿Un déficit mayor prueba una nueva política expansiva? No, puede resultar del funcionamiento automático del presupuesto durante una recesión.
5. ¿Basta con que crezca el PBI para estabilizar deuda/PBI? No, importa su relación con intereses y resultado primario.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [Macro clase 1: introducción y cuentas nacionales](Economia%20-%20Macro%20Clase%201%20-%20Introducci%C3%B3n%20y%20cuentas%20nacionales.md) — define producto, ingreso, deflactor y las identidades que usa el modelo fiscal.
- [Macro clase 3: política monetaria](Economia%20-%20Macro%20Clase%203%20-%20Pol%C3%ADtica%20Monetaria.md) — relaciona inflación, tasas reales y decisiones del banco central.
- [Macro clase 4: oferta y demanda agregada y sector externo](Economia%20-%20Macro%20Clase%204%20-%20Oferta%20y%20Demanda%20Agregada%20y%20Sector%20Externo.md) — permite interpretar las brechas recesivas e inflacionarias y los desplazamientos de DA.
- [La empresa y la información contable](Economia%20-%20La%20empresa%20y%20la%20informaci%C3%B3n%20contable.md) — retoma la inflación como problema de comparabilidad entre importes de distintas fechas.

<!-- notas-relacionadas:fin -->
