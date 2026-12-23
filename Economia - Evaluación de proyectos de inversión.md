---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Economia.base|Economia]]"
Tags:
  - Clase
Created: 2026-11-05
Cuatri: "2C"
temas:
  - evaluación de proyectos
  - proyecto de inversión
  - flujo de caja libre
  - flujo incremental
  - costo hundido
  - costo de oportunidad
  - canibalización
  - tasa de descuento
  - TREMA
  - WACC
  - CAPM
  - riesgo país
  - tasa nominal y tasa real
  - VAN
  - TIR
  - TIR múltiples
  - TIR modificada (TIRM)
  - tasa externa de retorno (TER)
  - índice de rentabilidad
  - racionamiento de capital
  - período de recupero simple y descontado
  - máxima exposición
  - valor anual equivalente
  - costo anual equivalente
  - tasa contable de retorno
  - proyectos mutuamente excluyentes
  - análisis incremental
---
# Evaluación de proyectos de inversión

[Economía](Categories/Economia.base)

> [!info] Fuente y fecha
> Clases del **27/10 y 3/11/2026** según el cronograma (archivado en `Pasados/A4C1/Economia/Crono 2 2026.pdf`) ("Evaluación de proyectos"). Nota armada el **5/11/2026** solo con la presentación de la cátedra (archivado en `Pasados/A4C1/Economia/teoricas/contabilidad/9_Eval Proy - C2 2026.pdf`) (79 diapositivas). No hay grabación de estas clases en el vault. **Todas las cuentas de las diapositivas se recalcularon en Python** y coinciden, salvo lo marcado con `[!bug]`.
>
> Lo práctico (qué entra en el flujo, esquema del Excel, funciones) está en [Formulario](Economia%20-%20Formulario.md#4.%20Evaluaci%C3%B3n%20de%20proyectos). Esta nota es la teoría de la clase.

## Resumen

- Un **proyecto de inversión** es "cualquier sacrificio de recursos hoy, con la esperanza de recibir algún beneficio en el futuro": se posterga consumo, hay tiempo de por medio, riesgo, y se espera **recupero + retorno**.
- Para evaluarlo hacen falta dos insumos: el **flujo de caja libre** del proyecto (lo más probable de ingresos y egresos en el tiempo) y la **tasa de descuento** (TREMA, normalmente el WACC).
- El criterio central es el **VAN**: si es positivo, el proyecto devuelve la inversión, paga la TREMA y además genera un excedente. La **TIR** da la misma decisión en proyectos simples pero falla con flujos que cambian de signo, con desinversiones y con proyectos excluyentes de distinta escala.
- Los otros criterios (recupero, máxima exposición, VAE/CAE, IR, TCR) son complementarios: miden liquidez, riesgo o comparan alternativas con vidas o presupuestos distintos.

## 1. El proyecto y el rol de la evaluación financiera

**Alcance del estudio de un proyecto:** viabilidad comercial (mercado), técnica, legal, operativa y de gestión, económica, estudio financiero, e impacto ambiental y evaluación social. La evaluación financiera es una parte.

**El embudo de la cátedra:** de 100 ideas, 20 son viables, se aprueban 5 y 2 crean valor. La evaluación financiera sirve para:

| Objetivo | Qué evita |
|---|---|
| Evitar malos proyectos | Destruir valor |
| No rechazar los buenos | Perder creación de valor futuro |
| Medir riesgos | No entender cuánta incertidumbre hay |
| Chequear consistencia | Que lo técnico, lo comercial y lo económico no cierren entre sí |

**Antes de evaluar:** detectar las **alternativas disponibles** (cada una puede ser un proyecto).

| Tipo de proyectos | Regla | Ejemplo de la clase |
|---|---|---|
| **Dependientes** | Se aceptan ambos o ninguno | ERP + infraestructura de servidores |
| **Independientes** | Si hay fondos, se aprueban todos los rentables | Sucursal Córdoba y sucursal Mendoza |
| **Mutuamente excluyentes** | Si se acepta A, se rechaza B | Máquina alemana o china |

## 2. La tasa de descuento (TREMA)

**Tasa de descuento:** la tasa $i$ que deja al decisor indiferente entre \$1 hoy y \$$(1+i)$ dentro de un período.

**TREMA** (Tasa de Retorno Esperada Mínima Aceptable): el porcentaje de ganancia mínimo que un inversor exige para financiar el proyecto, considerando inflación y riesgo. Depende de de dónde vienen los fondos, cuánto cuesta la deuda, cuánto exigen los accionistas, el riesgo y el horizonte.

### Datos de actualidad que mostró la cátedra (oct-2026)

| Dato | Valor |
|---|---|
| Inflación INDEC ago-2026 | 1,7% mensual; 33,5% interanual; 21,3% acumulada 2026 |
| Riesgo país (7-oct-2026) | 586 pb |
| Bono del Tesoro EE.UU. 10 años | 5,28% |
| Plazo fijo 30 días | ≈ 21% TNA → TEA ≈ 23% |
| Rendimiento real del plazo fijo | ≈ −8% |

Verificación: $(1 + 0{,}21 \cdot 30/365)^{365/30} - 1 = 23{,}1\%$ y $1{,}231 / 1{,}335 - 1 = -7{,}8\%$.

### Nominal o real: el flujo y la tasa tienen que ser coherentes

$$(1 + i_{nominal}) = (1 + i_{real}) \times (1 + \pi)$$

Ejemplo de la clase (inflación 33,5%, tasa real 8% → nominal $1{,}08 \times 1{,}335 - 1 = 44{,}2\%$):

| Flujo | Año 0 | Año 1 | Año 2 | Tasa | VAN |
|---|---|---|---|---|---|
| Real (pesos de hoy) | −100 | 60 | 60 | real 8% | **7,0** |
| Nominal | −100 | 80,1 | 106,9 | nominal 44,2% | **7,0** |
| Nominal | −100 | 80,1 | 106,9 | real 8% (**error**) | 65,8 |

> [!important] Regla
> Flujos nominales → tasa nominal. Flujos reales → tasa real. Flujos en US\$ → tasa en US\$. Mezclarlos cuenta dos veces la inflación (o ninguna).

### WACC: costo promedio ponderado del capital

La tasa apropiada para el VAN es el **WACC**: el promedio de lo que exigen quienes aportan fondos, ponderado por la proporción que aporta cada uno.

$$WACC = \frac{E}{E+D} \cdot K_e + \frac{D}{E+D} \cdot K_d \cdot (1 - t)$$

- **$K_d$ (costo de la deuda):** préstamos, obligaciones. Se usa **después de impuestos** porque los intereses son deducibles (escudo fiscal).
- **$K_e$ (costo del capital propio):** lo que exigen los accionistas. Modelos: **CAPM**, Gordon, ROE.

**Ejemplo básico:** deuda \$10.000 al 6% (después de impuestos) y acciones \$20.000 al 9% → $\tfrac13 \cdot 6\% + \tfrac23 \cdot 9\% = 2\% + 6\% = $ **8%**.

**Ejemplo en dólares para un proyecto en Argentina (CAPM + riesgo país):**

$$K_e = r_f + \beta \cdot PRM + \text{riesgo país} = 5{,}28\% + 1{,}10 \times 4{,}23\% + 5{,}86\% = 15{,}79\%$$

| Componente | Valor |
|---|---|
| $K_d$ antes de impuestos (supuesto) | 9,00% |
| $K_d$ después de impuestos (35%) | $9\% \times 0{,}65 = 5{,}85\%$ |
| Estructura capital propio / deuda | 60% / 40% |
| **WACC en US\$** | $0{,}60 \times 15{,}79\% + 0{,}40 \times 5{,}85\% = $ **11,82%** |

Sensibilidad: +100 pb de riesgo país suben $K_e$ 1 punto y el WACC $0{,}6 \times 1 = $ **0,6 pp**. Beta, $K_d$ y estructura son supuestos didácticos; $r_f$, riesgo país y prima de mercado (Damodaran, ene-2026) son datos.

## 3. El flujo de caja libre

| Beneficio contable | Flujo de caja libre |
|---|---|
| Incluye devengamientos y depreciaciones | Dinero que efectivamente entra y sale |
| Depende de criterios contables | Elimina diferencias de criterio |
| | Considera el valor tiempo del dinero |
| Es una **opinión** | Es un **hecho** |

- **Empresa nueva:** se consideran todos los ingresos y egresos.
- **Proyecto en una empresa existente:** se trabaja con el **flujo incremental** = flujo de la empresa **con** proyecto − flujo **sin** proyecto.

Casos reales de la clase (inversión por unidad de capacidad, recalculada):

| Proyecto | Inversión | Capacidad | US\$ por unidad |
|---|---|---|---|
| Rincón (Salta), nuevo | US\$ 2.744 M | 60.000 t/año | 45.733 por t/año |
| Fénix 1B (Catamarca), ampliación | US\$ 251,3 M | +9.500 t/año | 26.453 por t/año |
| Los Toldos II Este, petróleo | US\$ 6.400 M | 70.000 bpd | 91.429 por bpd |

La ampliación se evalúa por lo que **agrega** (+9.500 t) y cuesta 42% menos por tonelada. Pero menor inversión por unidad **no implica** mayor VAN: faltan ingresos y tasa.

### Del beneficio contable al flujo de caja libre (ejemplo, \$ millones)

| Concepto | \$ |
|---|---|
| Ventas | 1.000 |
| − Costos operativos | −600 |
| − Amortización (no es caja) | −100 |
| **= EBIT** | 300 |
| − Impuesto a las ganancias (35%) | −105 |
| **= NOPAT** | 195 |
| + Amortización | +100 |
| − Aumento de capital de trabajo | −30 |
| − Inversión en bienes de capital | −50 |
| **= Flujo de caja libre** | **215** |

> [!tip] Por qué no se restan los intereses
> El costo del financiamiento ya está en la tasa de descuento (WACC). Restarlo en el flujo lo contaría dos veces.

### ¿Qué entra y qué no?

| Partida | ¿Entra? | Por qué |
|---|---|---|
| Estudio de mercado ya pagado | **No** | Costo hundido: no cambia con la decisión |
| Terreno propio ocioso | **Sí** | Costo de oportunidad (alquilarlo o venderlo) |
| Capital de trabajo | **Sí** | Es inversión; se recupera al final |
| Intereses del préstamo | **No** | Ya están en la tasa |
| Ventas que se le quitan a otro producto | **Sí** | Canibalización: es parte del flujo incremental |
| Amortización contable | **Solo su efecto fiscal** | No es egreso de caja pero baja el impuesto |
| Impuesto a las ganancias del proyecto | **Sí** | El flujo es después de impuestos |

"Garbage in, garbage out": el flujo necesita proyecciones cuidadosas de ventas, precios, costos, inversiones y reinversiones, y conocer el proyecto y sus riesgos.

## 4. Valor actual neto (VAN)

$$VAN = \sum_{j=0}^{n} \frac{FC_j}{(1+i)^j} = P - I$$

$P$ = valor presente de los flujos futuros; $I$ = valor presente de la inversión. Es el beneficio del proyecto **en pesos de hoy**, después de pagar el costo de financiarlo (explícito o de oportunidad).

**Ejemplo de la clase:** −22.000 hoy, +10.000 en el año 1, +20.000 en el año 2, tasa 12%.

$$VAN = -22.000 + \frac{10.000}{1{,}12} + \frac{20.000}{1{,}12^2} = -22.000 + 8.928{,}6 + 15.943{,}9 = 2.872{,}4$$

(La diapositiva da \$2.870 porque redondea los factores a 0,893 y 0,797.)

**Proyecto Lomas** (tasa 10%): −100, +10, +60, +80 → VP 9,09 + 49,59 + 60,11 → **VAN = +18,78** (TIR 18,1%).

### Qué significa el VAN: el proyecto como un préstamo

Es como si el inversor le **prestara** la inversión al proyecto a la tasa de descuento. Cada flujo paga primero el interés y después devuelve capital; lo que sobra es el **remanente**.

| Año | Saldo | Cuota (flujo) | Interés 12% | Amortización | Remanente |
|---|---|---|---|---|---|
| 0 | −22.000 | | | | |
| 1 | −14.640 | 10.000 | 2.640 | 7.360 | |
| 2 | 0 | 20.000 | 1.757 | 14.640 | 3.603 |
| Total | | 30.000 | 4.397 | 22.000 | 3.603 |

El remanente traído a hoy: $3.603 / 1{,}12^2 = 2.872 = VAN$. Los \$30.000 que da el proyecto se reparten en **inversión** (22.000) + **costo del dinero** (4.397) + **remanente** (3.603).

Otra forma (Lomas): si financio los \$100 al 10%, el flujo combinado es 0, 0, +50, −30; su valor presente es $41{,}32 - 22{,}54 = 18{,}78$.

El VAN aumenta el **MVA** (valor de mercado de la firma − capital aportado). Casi todo va a los accionistas vía precio de la acción, salvo que haya deuda riesgosa: ahí parte del VAN se comparte con los acreedores.

### Regla de decisión

| VAN > 0 | VAN = 0 | VAN < 0 |
|---|---|---|
| Recupera la inversión, rinde la TREMA y genera excedente → **aceptar** | Recupera y rinde exactamente la TREMA | Puede no recuperar el capital o no llegar a la TREMA → **rechazar** |

**Hipótesis de reinversión del VAN:** los flujos intermedios se reinvierten a la **tasa de descuento**. Verificación: \$10.000 reinvertidos un año al 12% → 11.200; más 20.000 → 31.200. Los \$22.000 colocados al 12% dos años → 27.597. Diferencia 3.603 → hoy 2.872.

### Caso: un pozo de Vaca Muerta

Supuestos: costo US\$ 14 M, 1.000 bpd iniciales, declinación 60%, 40%, 30% y luego 8% anual, 20 años (≈ 1 M de barriles), opex US\$ 5/bbl, otros costos US\$ 13,3/bbl, tasa mínima 15% en US\$.

| Precio realizado (US\$/bbl) | 45 | 60 | 75 |
|---|---|---|---|
| VAN al 15% (US\$ M) | 0,0 | 7,8 | 15,7 |
| TIR | 15,0% | 35,6% | 59,1% |
| Recupero simple (años) | 4,3 | 1,7 | 1,0 |

A US\$ 45 el pozo apenas paga el 15% (es el precio de equilibrio). Es un modelo didáctico de la cátedra calibrado con un estudio de Aleph Energy; no se pudo reproducir exacto porque no da el perfil de producción año a año.

## 5. Tasa interna de retorno (TIR)

La TIR es la tasa que hace **VAN = 0** (o sea, $P = I$):

$$\sum_{j=0}^{n} \frac{FC_j}{(1+TIR)^j} = 0$$

- Ejemplo simple: −10.000 hoy, +12.000 en un año → $1 + TIR = 1{,}2$ → **20%**.
- Ejemplo de 22.000: **TIR = 20,74%** (Excel: `=TIR(-22000;10000;20000)`). Con esa tasa, el "préstamo" se cancela justo y el remanente es 0: los \$30.000 son 22.000 de inversión + 8.000 de interés.

Es lo que rinde el proyecto por encima de la inversión, expresado como tasa. Los ingresos se descomponen en: devolución de la inversión, lo que ya se ganaba en la alternativa (costo de oportunidad) y el remanente.

**Regla:** TIR > TREMA → aceptar; TIR < TREMA → rechazar. La pregunta clave: *¿rinde este proyecto más de lo que me cuesta conseguir el dinero?*

**Hipótesis de reinversión de la TIR:** los flujos intermedios se reinvierten **a la propia TIR**. Verificación: $10.000 \times 1{,}2074 + 20.000 = 32.074 = 22.000 \times 1{,}2074^2$.

### VAN vs TIR

| | VAN | TIR |
|---|---|---|
| Reinversión | A la tasa de descuento | A la misma TIR |
| Unidad | Pesos absolutos | % por período |
| Depende del inversor | **Sí**: cada uno usa su tasa | **No**: es propia de la inversión |

**Perfil del VAN:** el VAN baja cuando sube la tasa; la TIR es donde la curva corta el eje. Con −100, +120: VAN(10%) = 9,09 y TIR = 20%.

### Problemas de la TIR

1. **TIR múltiples:** si el flujo cambia de signo más de una vez puede haber varias TIR y ninguna se descarta fácilmente. Se resuelve con la TER/TIRM.
2. **Inversión vs desinversión:** el criterio se invierte.

| Proyecto | Flujo (años 0 a 5) | VAN 10% | TIR | Decisión |
|---|---|---|---|---|
| Inversión | −1000, 200, 300, 400, 500, 600 | 444,34 | 23,3% | Aceptar: TIR **>** TREMA |
| Desinversión | +800, −100, −150, −200, −250, −300 | 77,83 | 6,7% | Aceptar: TIR **<** TREMA |

En una desinversión recibo plata hoy y "pago" después: es como pedir prestado al 6,7% cuando mi costo es 10%, y eso conviene. El VAN > 0 sirve en los dos casos sin cambiar la regla.

3. **Excluyentes de distinta escala → análisis incremental.**

| | Inversión | Flujo año 1 | TIR | VAN 10% |
|---|---|---|---|---|
| A (línea chica) | 100 | 130 | 30,0% | 18,18 |
| B (planta nueva) | 1.000 | 1.250 | 25,0% | 136,36 |
| **B − A** | 900 | 1.120 | 24,4% | 118,18 |

La TIR elige A, el VAN elige B. La TIR ignora la escala. Se evalúa el **incremental** B − A: los 900 extra rinden 24,4% > 10% → se elige **B**, como dice el VAN.

### TIR modificada (TIRM) y tasa externa de retorno (TER)

Corrige la hipótesis de reinversión y da un valor único:

1. Lleva los **egresos** al momento 0 con la **tasa de financiamiento**.
2. Lleva los **ingresos** al momento final con la **TREMA** (tasa de reinversión).
3. Calcula la tasa que iguala ese VP con ese VF: $TIRM = (VF_{ingresos} / VP_{egresos})^{1/n} - 1$.

Si TIR > TREMA, la TIRM es **menor** que la TIR; si el proyecto era malo, es mayor. Es más realista.

**Ejemplo de dos bonos** (precio 100, tasa 10%):

| | Flujo | VAN 10% | TIR | TIRM |
|---|---|---|---|---|
| Bono I | paga 250 al año 5 | 55,23 | 20,1% | 20,1% |
| Bono II | paga 40 por año 5 años | 51,63 | **28,6%** | **19,6%** |

La TIR dice que II es mejor, pero supone reinvertir los 40 al 28,6%. Reinvirtiendo al 10%: $40 \times 6{,}1051 = 244{,}2$ al año 5 → $(2{,}442)^{1/5} - 1 = 19{,}6\%$. Ahora gana I, coherente con el VAN.

**TER de Lomas (TREMA 10%):** $10 \times 1{,}1^2 + 60 \times 1{,}1 + 80 = 12{,}1 + 66 + 80 = 158{,}1$ → $(158{,}1/100)^{1/3} - 1 = $ **16,5%** (contra TIR 18,1%).

## 6. Índice de rentabilidad (IR) y racionamiento de capital

$$IR = \frac{VP \text{ de los flujos futuros}}{I} = 1 + \frac{VAN}{I}$$

Aceptar si IR > 1. Con presupuesto limitado, se ordena por IR y se llena el presupuesto.

| Proyecto | Inversión | VP flujos | VAN | IR |
|---|---|---|---|---|
| P1 | 40 | 55 | 15 | 1,38 |
| P2 | 60 | 75 | 15 | 1,25 |
| P4 | 50 | 62 | 12 | 1,24 |
| P3 | 30 | 36 | 6 | 1,20 |

Presupuesto US\$ 100 M → P1 + P2 usan 100 y suman VAN 30 (verificado: ninguna otra combinación que entre en 100 supera 30). Con proyectos indivisibles o excluyentes hay que comparar **todas** las combinaciones.

## 7. Período de recupero y máxima exposición

**Recupero simple:** tiempo hasta devolver la inversión con los flujos acumulados. Mide **riesgo y liquidez** (¿cuándo dejo de estar expuesto?).

| Año | Flujo | Acumulado | Descontado 10% | Acum. descontado |
|---|---|---|---|---|
| 0 | −100 | −100 | −100 | −100 |
| 1 | +40 | −60 | +36,4 | −63,6 |
| 2 | +50 | −10 | +41,3 | −22,3 |
| 3 | +30 | +20 | +22,5 | +0,2 |
| 4 | +100 | (ignorado) | +68,3 | (ignorado) |

- Simple: $2 + 10/30 = 2{,}33$ años = **2 años y 4 meses**.
- Descontado: $2 + 22{,}3/22{,}5 = 2{,}99$ años = **2 años, 11 meses y 26 días**.

Otro ejemplo (−100, 10, 20, 30, 40, 50, 60 al 10%): recupero simple **4 años**, descontado **4,8 años**.

**Por qué se usa:** controla el riesgo de flujos inciertos, el impacto en la liquidez, el riesgo de obsolescencia y el efecto en medidas de desempeño.

**Deficiencias:** el simple ignora el valor tiempo, y los dos ignoran lo que pasa después del recupero.

| Año | A | B | C |
|---|---|---|---|
| 0 | −1.000 | −2.500 | −1.000 |
| 1 | 400 | 200 | 1.000 |
| 2 | 400 | 700 | |
| 3 | 400 | 1.200 | |
| 4 | 400 | 2.000 | |
| **Recupero** | 2,5 | 3,2 | **1** |

El recupero elige C, pero C solo devuelve lo invertido (VAN < 0 con cualquier tasa positiva). Es el ejemplo de la cátedra de por qué el criterio engaña.

**Máxima exposición:** el valor más negativo del flujo **acumulado**: el máximo endeudamiento que genera el proyecto. Con −200, −70, +110, +120, +150, +200 → acumulado −200, **−270**, −160, −40, … → máxima exposición **\$270**. En el pozo de Vaca Muerta es US\$ 14 M (el año 0); recupero simple 1,69 años y descontado al 15% 2,52 años.

## 8. Valor anual equivalente (VAE) y costo anual equivalente (CAE)

Convierte el VAN en una renta anual equivalente:

$$VAE = \frac{VAN}{a_{n,i}} \qquad a_{n,i} = \frac{1 - (1+i)^{-n}}{i}$$

Aceptar si VAE ≥ 0. Ejemplo: $2.872 / a_{2;12\%} = 2.872 / 1{,}690 = $ **\$1.699,6 por año**.

En proyectos de solo costos es el **CAE**, y sirve para comparar alternativas con **vidas distintas** (supone que el proyecto se repite):

| | Equipo A | Equipo B |
|---|---|---|
| Inversión | 100.000 | 150.000 |
| Costo operativo anual | 20.000 | 12.000 |
| Vida útil | 3 años | 5 años |
| VP de costos al 12% | 148.037 | 193.257 |
| **CAE** | **61.635** | **53.611** |

B tiene más VP de costos, pero dura más: por año cuesta menos → conviene **B**.

## 9. Tasa contable de retorno (TCR)

$$TCR = \frac{\text{Utilidad promedio anual}}{\text{Inversión promedio}}$$

Ejemplo: equipo de \$80.000, utilidad \$12.000 por año durante 5 años → inversión promedio 40.000 → **TCR = 30%**.

> [!bug] Fórmula de la inversión promedio
> La diapositiva escribe "(VO – VR)/2". La inversión promedio de un activo que se amortiza en línea recta es **(VO + VR)/2**. En el ejemplo da lo mismo porque VR = 0.

Se usa para que una inversión no baje la utilidad contable (o para cobrar un bono atado a ella). La deficiencia: **no tiene en cuenta el valor tiempo** y usa criterios contables.

**Mismo proyecto, dos mensajes:** si los \$12.000 son utilidad después de amortizar \$16.000 por año, el flujo de caja es \$28.000. Entonces TIR = **22,1%** y VAN al 12% = **\$20.934**. La TCR (30%) no se compara con el costo del capital; la TIR y el VAN sí.

## 10. Síntesis: qué criterio usar

| Criterio | Qué mide | Regla | Limitación |
|---|---|---|---|
| **VAN** | Valor creado en pesos de hoy | VAN > 0 | Depende de la tasa; no da % |
| **TIR** | Rentabilidad en % | TIR > costo del capital | Múltiples TIR; escala; reinversión |
| **TIRM / TER** | TIR con reinversión explícita | Comparar con TREMA | Requiere la tasa de reinversión |
| **IR** | VAN por peso invertido | IR > 1; ordenar con presupuesto | Excluyentes e indivisibles |
| **Recupero** | Tiempo de repago | Menor es mejor | Ignora valor tiempo (simple) y flujos posteriores |
| **VAE / CAE** | VAN como renta anual | Mayor VAE / menor CAE | Supone que el proyecto se repite |
| **TCR** | Utilidad contable / inversión | Mayor es mejor | Base contable, sin valor tiempo |

## 11. Ejemplo completo: sucursal de una heladería

Miles de \$, IG 30%, TREMA 15%.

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

### Los otros criterios sobre el mismo ejemplo

| Criterio | Fórmula | Resultado |
|---|---|---|
| TIR | tasa con VAN = 0 | 22,16% |
| Recupero simple | acumulado −1.200, −810, −420, −30, +360 → $3 + 30/390$ | 3,08 años |
| Recupero descontado | $4 + 86{,}56/311{,}73$ | 4,28 años |
| VAE | $VAN / a_{\overline{5}\|15\%} = 225{,}17/3{,}3522$ | 67,17 por año |
| IR | $1 + VAN/I$ | 1,19 |

## Ejercicios propuestos por la cátedra (resueltos)

Las soluciones oficiales están en las notas del orador, que no salen en el PDF. Estas están calculadas y verificadas en Python.

**1. VAN, TIR y recupero.** −500 hoy; +200, +250, +300 en los años 1 a 3; tasa 12%.

- VAN = $-500 + 178{,}57 + 199{,}30 + 213{,}53 = $ **91,40**
- TIR = **21,65%**
- Recupero simple: acumulado −300, −50, +250 → $2 + 50/300 = $ **2,17 años** (≈ 2 años y 2 meses)
- Recupero descontado: acumulado −321,4, −122,1, +91,4 → $2 + 122{,}1/213{,}5 = $ **2,57 años**
- **Se acepta** (VAN > 0 y TIR > 12%).

**2. Tasa real y nominal.** Inflación 30%, tasa real 8% → nominal $1{,}08 \times 1{,}30 - 1 = $ **40,4%**.
- Real: −100, +60, +60 al 8% → VAN **7,00**.
- Nominal: −100, +78, +101,4 al 40,4% → VAN **7,00**. Coinciden.

**3. El pozo a US\$ 40.** En la tabla, el VAN al 15% sube 7,8 → 15,7 por cada US\$ 15 (≈ 0,52 M por dólar), es decir, es casi lineal en el precio porque los costos están por barril. A US\$ 40 (5 debajo del equilibrio): VAN ≈ $-5 \times 0{,}52 = $ **−2,6 M** → **no se perfora** a ese precio (la TIR queda por debajo del 15%). Es una extrapolación de la tabla, no el modelo completo.

## Preguntas de repaso

1. ¿Por qué un estudio de mercado ya pagado no entra en el flujo y un terreno propio ocioso sí?
2. ¿Por qué no se restan los intereses del préstamo en el flujo de caja libre?
3. Descontaste flujos nominales con una tasa real. ¿El VAN te da más o menos de lo que debería? ¿Por qué?
4. Si el riesgo país sube 200 pb, ¿cuánto sube el WACC del ejemplo (60% capital propio)?
5. ¿En qué caso conviene aceptar un proyecto con TIR menor que la TREMA?
6. A tiene TIR 30% y B 25%, pero B tiene más VAN. ¿Cómo se resuelve con la TIR?
7. ¿Por qué la TIRM de un proyecto bueno es menor que su TIR?
8. ¿Qué criterio usarías para comparar dos máquinas con vidas útiles de 3 y 5 años?

### Verdadero o falso y conceptos

> [!question]- Entre excluyentes de igual duración, elegir el de menor payback nunca falla.
> **F.** Ignora el valor tiempo (el simple) y los flujos posteriores al recupero. Se elige por VAN.

> [!question]- Para excluyentes de 7 y 13 años (repetibles) lo mejor es la TIR.
> **F.** Usar **VAE** (o igualar vidas con el MCM).

> [!question]- El payback actualizado indica la rentabilidad, como el VAN.
> **F.** Mide en cuánto tiempo se recupera (liquidez, riesgo). Ignora lo posterior al recupero: no mide cuánto valor se crea.

> [!question]- El valor de una empresa depende de sus flujos de caja futuros y no de su resultado contable. (1C2026)
> **V.** Es el valor presente de esos flujos, el mismo criterio que el VAN. El resultado contable mira el pasado e incluye partidas que no son caja.

> [!question]- Una mayor amortización reduce el flujo operativo. (1C2026)
> **F.** No es salida de caja: $FEO = EBITDA(1-t) + tA$, así que más amortización da más ahorro de impuesto.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [Cálculo financiero y valor tiempo del dinero](Economia%20-%20C%C3%A1lculo%20financiero%20y%20valor%20tiempo%20del%20dinero.md) — clase pasada según el cronograma (20/10); ahí se presentan valor presente, Fisher, VAN y TIR que esta clase aplica a proyectos.
- [Formulario](Economia%20-%20Formulario.md) — su sección 4 resume qué entra en el flujo, los tres enfoques del apunte EPI y el esquema del Excel para el problema de proyectos.
- [Práctica de cálculo financiero y proyectos](Economia%20-%20Práctica%20de%20cálculo%20financiero%20y%20proyectos.md) — problemas de años anteriores resueltos y trampas frecuentes (costo hundido, ingresos que se pierden, KT).
- [Capital de trabajo operativo y costos](Economia%20-%20Capital%20de%20trabajo%20operativo%20y%20costos.md) — el aumento de capital de trabajo que se resta en el flujo libre es el KT operativo de esa clase.

<!-- notas-relacionadas:fin -->
