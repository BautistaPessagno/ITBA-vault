---
categories:
  - "[[ITBA.base|ITBA]]"
Tags:
  - Clase
Created: 2026-10-12
Materia: "[[Economia.base|Economia]]"
temas:
  - competencia perfecta
  - empresa precio aceptante
  - maximización del beneficio
  - cierre y salida del mercado
  - oferta de la empresa y de la industria
  - excedente del productor
  - equilibrio de largo plazo
  - impuesto unitario
---
# Economía - Micro clase 4: competencia perfecta

[Economía](Categories/Economia.base)

## Resumen

Una empresa competitiva toma el precio como dado y elige cuánto producir. En el corto plazo puede seguir operando con pérdidas si cubre sus costos variables. En el largo plazo, la entrada y salida de empresas elimina los beneficios económicos extraordinarios bajo los supuestos del modelo.

Fuente: [Clase004.pdf](%5FMaterial/economia/teoricas/mirco/Clase004.pdf), 27 páginas. Tema programado para el **18 de agosto de 2026** en el [cronograma](%5FMaterial/economia/Crono%202%202026.pdf). La fecha es programada y la numeración del título es la del PDF; el apunte no atribuye explicaciones a una grabación de esa fecha.

## 1. Empresa e industria

La competencia perfecta supone productos homogéneos, empresas precio aceptantes, información suficiente y movilidad de los factores. Para el ajuste de largo plazo se agrega libre entrada y salida.

La demanda del mercado puede tener pendiente negativa, pero una empresa pequeña enfrenta una demanda horizontal al precio de mercado. Puede variar su propia cantidad sin afectar ese precio en el modelo.

$$IT=Pq\qquad IMe=\frac{IT}{q}=P\qquad IMg=\frac{dIT}{dq}=P$$

Usaremos $q$ para la empresa y $Q$ para el mercado. El equilibrio del mercado determina $P$ mediante $Q_D(P)=Q_S(P)$; después cada empresa responde a ese precio.

## 2. Cuánto producir

La regla marginal general es $IMg=CMg$. En competencia se convierte en:

$$P=CMg(q^*)$$

Se busca la intersección en el tramo creciente del costo marginal y se verifica que producir convenga frente al cierre. Si $P>CMg$, la unidad adicional agrega más ingreso que costo; si $P<CMg$, reduce el beneficio.

El beneficio total se calcula por separado:

$$\pi=Pq^*-CT(q^*)=[P-CTMe(q^*)]q^*$$

![Empresa competitiva con beneficios](Attachments/Economia%20-%20Clase004%20-%20Empresa%20con%20beneficios.png)

*PDF, página 9. La altura del rectángulo es $P-CTMe$ y su base es $q^*$. Una intersección con $CMg$ decreciente no es el máximo buscado.*

## 3. Producir, cerrar y salir

En el modelo de corto plazo de la clase, los costos fijos comprometidos se pagan aun cerrando. Cerrar significa producir cero por un período; salir significa abandonar el mercado en el largo plazo, cuando se pueden evitar los compromisos correspondientes.

$$\pi_{\text{producir}}=Pq-CV(q)-CF\qquad \pi_{\text{cerrar}}=-CF$$

Producir conviene si el ingreso cubre el costo variable y deja algo para pagar los costos fijos:

$$Pq\geq CV(q)\qquad\Longleftrightarrow\qquad P\geq CVMe(q)$$

La comparación se hace en la cantidad óptima candidata. Con las curvas usuales, el precio de cierre es $\min CVMe$.

| Situación en la cantidad elegida | Resultado | Decisión de corto plazo |
|---|---|---|
| $P>CTMe$ | Beneficio económico positivo | Producir |
| $P=CTMe$ | Beneficio económico cero | Producir |
| $CVMe<P<CTMe$ | Pérdida menor que $CF$ | Producir |
| $P=\min CVMe$ | Pérdida igual a $CF$ | Indiferencia entre producir en el mínimo y cerrar |
| $P<\min CVMe$ | Ninguna cantidad cubre los variables | Cerrar |

Tener pérdidas no basta para decidir el cierre. La pregunta es qué alternativa pierde menos.

### Ejemplo de estudio

Este ejemplo se agrega para practicar la regla; no es un dato del PDF:

$$CT(q)=100+10q+q^2,\qquad P=20$$
$$CMg=10+2q\quad\Rightarrow\quad q^*=5$$

En esa cantidad, $IT=100$, $CV=75$ y $CT=175$. El beneficio es $-75$. Cerrar daría $-100$, por lo que producir mejora el resultado en $25$.

También puede comprobarse con los costos medios: $CVMe=15<P=20<CTMe=35$.

## 4. Oferta de corto plazo

La oferta de la empresa es el tramo creciente de su costo marginal ubicado por encima del mínimo costo variable medio. Por debajo del precio de cierre, ofrece cero.

![Oferta de la empresa](Attachments/Economia%20-%20Clase004%20-%20Oferta%20de%20corto%20plazo%20de%20la%20empresa.png)

*PDF, páginas 13 a 15. No toda la curva de costo marginal es oferta.*

La oferta de la industria se obtiene sumando horizontalmente las cantidades ofrecidas por las empresas a cada precio:

$$Q_S(P)=\sum_{i=1}^{n}q_i(P)$$

Si son idénticas, $Q_S(P)=nq(P)$. Esto supone que la expansión conjunta no cambia los precios de los insumos que se usaron para construir las curvas individuales; si los cambia, hay que incorporar ese efecto.

## 5. Excedente del productor

Para una empresa con $CV(0)=0$ y una curva marginal integrable:

$$EP=Pq-\int_0^q CMg(x)\,dx=Pq-CV(q)$$
$$\pi=EP-CF$$

El excedente mide lo que queda después de pagar los costos variables. El beneficio descuenta también los fijos. En el ejemplo anterior, $EP=25$ y $\pi=-75$.

En el gráfico de mercado, el excedente se representa como el área entre el precio y la curva de oferta hasta la cantidad transada, bajo los supuestos competitivos de la clase.

## 6. Ajuste de largo plazo

Si existen beneficios económicos positivos, entran empresas o se amplían las existentes. La oferta de mercado aumenta y el precio tiende a bajar. Si hay pérdidas persistentes, salen empresas, disminuye la oferta y el precio tiende a subir.

Con empresas idénticas, libre entrada y salida y las curvas de costos usuales:

$$P=CMg_{LP}=\min CMe_{LP}\qquad\pi_{\text{económica}}=0$$

![Ajuste competitivo de largo plazo](Attachments/Economia%20-%20Clase004%20-%20Ajuste%20de%20largo%20plazo%20de%20la%20empresa.png)

Beneficio económico cero significa que se cubren los costos explícitos y de oportunidad. El dueño obtiene una remuneración normal por sus recursos, aunque no una ganancia extraordinaria. No significa que los ingresos sean cero ni que el beneficio contable deba ser cero.

La oferta de largo plazo de la industria depende de cómo la expansión afecte los precios de sus factores: puede ser horizontal con costos constantes, creciente si los insumos se encarecen o decreciente si existen economías externas. No hay que confundir esta curva con la de una empresa.

## 7. Impuesto por unidad producida

Un impuesto $t$ por unidad modifica los costos:

$$CT_t(q)=CT(q)+tq\qquad CMg_t=CMg+t\qquad CVMe_t=CVMe+t$$

Si una empresa aislada sigue tomando el mismo precio como dado, elige la cantidad donde $P=CMg+t$, menor que antes para un marginal creciente.

Si el impuesto alcanza a toda la industria, se desplaza la oferta de mercado y cambia también el precio de equilibrio. Se distingue el precio del comprador $P_c$ del ingreso neto unitario del vendedor $P_v$:

$$P_c-P_v=t$$

El reparto de la carga depende de las elasticidades. No se puede trasladar automáticamente al mercado la conclusión de una empresa que enfrenta un precio fijo.

Un impuesto de suma fija es diferente: no cambia el costo marginal. Si la empresa continúa operando, no cambia su cantidad óptima interior, aunque reduce su beneficio y puede afectar la entrada o salida.

## Precisiones sobre el material

- Página 7: los ejes de empresa e industria repiten la escala de millones de kilos. Usar cantidades distintas para la empresa y el mercado; la figura pretende comparar las pendientes de sus demandas.
- Página 12: que los costos fijos sean irrecuperables corresponde al supuesto del ejemplo de cierre. No es una identidad general entre costo fijo y hundido.
- Página 22: las expresiones con $wL$ y $rK$ son un modelo simplificado. En una empresa real hay otros costos contables, incluidas amortizaciones.
- Página 27: donde dice que el "impuesto se eleva de $S_1$ a $S_2$", se refiere al desplazamiento de la **oferta**.

## Preguntas de repaso

1. ¿Por qué la empresa enfrenta una demanda horizontal y el mercado no? La empresa toma el precio que determina el mercado.
2. ¿Por qué no se usa $P=CTMe$ para elegir $q$? Esa igualdad identifica beneficio cero; la cantidad óptima surge de la comparación marginal.
3. ¿Puede haber excedente positivo y beneficio negativo? Sí, si el excedente no alcanza a cubrir los costos fijos.
4. ¿Qué elimina el beneficio extraordinario a largo plazo? La entrada de competidores y el ajuste de la oferta, bajo los supuestos del modelo.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [Micro clase 3: producción y costos](Economia%20-%20Micro%20Clase%203%20-%20Producci%C3%B3n%20y%20costos.md) — define los costos medios y marginales usados en las decisiones de producción.
- [Micro clase 5: competencia imperfecta](Economia%20-%20Micro%20Clase%205%20-%20Competencia%20imperfecta.md) — muestra cómo cambia la regla de precio cuando la empresa tiene poder de mercado.
- [Guía de resolución de Microeconomía](Economia%20-%20Gu%C3%ADa%20de%20resoluci%C3%B3n%20de%20Microeconom%C3%ADa.md) — aplica cierre, oferta y beneficio a ejercicios de parcial.

<!-- notas-relacionadas:fin -->
