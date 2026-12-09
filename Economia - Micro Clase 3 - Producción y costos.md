---
categories:
  - "[[ITBA.base|ITBA]]"
Tags:
  - Clase
Created: 2026-10-12
Materia: "[[Economia.base|Economia]]"
temas:
  - función de producción
  - producto total medio y marginal
  - rendimientos marginales decrecientes
  - costos contables y económicos
  - costos hundidos y de oportunidad
  - costos de corto y largo plazo
  - economías de escala
  - maximización del beneficio
---
# Economía - Micro clase 3: producción y costos

[Economía](Categories/Economia.base)

## Resumen

La función de producción relaciona factores e insumos con cantidades producidas. Al valorar esos recursos aparecen los costos. La empresa compara el ingreso y el costo de producir una unidad adicional para elegir cuánto producir.

Apunte elaborado a partir de [Clase003.pdf](%5FMaterial/economia/teoricas/mirco/Clase003.pdf), 46 páginas. El [cronograma](%5FMaterial/economia/Crono%202%202026.pdf) ubica estos temas el **11 de agosto de 2026**. Esa es la fecha programada; no hay una grabación de esa clase entre las fuentes usadas aquí. La numeración del título corresponde al PDF.

## 1. Producción y horizonte de decisión

Producir es transformar insumos y servicios de los factores en bienes o servicios que crean utilidad presente o futura. Con capital $K$, trabajo $L$ y una tecnología dada:

$$Q=F(K,L)$$

En el corto plazo hay al menos un factor fijo. En el largo plazo pueden ajustarse todos. No son cantidades universales de meses o años: dependen de cuánto tarda cada actividad en modificar sus instalaciones y recursos.

Con capital fijo, $Q=F(\bar K,L)$. Contratar trabajadores mueve a la empresa sobre esa función; mejorar la tecnología cambia la función.

## 2. Producto total, medio y marginal

El producto total es $Q$. El producto medio mide cuánto produce cada unidad de trabajo en promedio; el marginal, cuánto agrega una unidad adicional.

$$PMe_L=\frac{Q}{L}\qquad PMg_L=\frac{\Delta Q}{\Delta L}$$

Si la función es continua, $PMg_L=\partial Q/\partial L$. En un gráfico de $Q$ contra $L$, el producto medio es la pendiente de la recta desde el origen y el marginal es la pendiente de la tangente.

Ejemplo del PDF, página 6, con $K=10$:

| Trabajo $L$ | Producto $Q$ | $PMe_L$ | $PMg_L$ |
|---:|---:|---:|---:|
| 0 | 0 | No definido | No definido |
| 1 | 10 | 10 | 10 |
| 2 | 30 | 15 | 20 |
| 3 | 60 | 20 | 30 |
| 4 | 80 | 20 | 20 |
| 5 | 95 | 19 | 15 |
| 6 | 108 | 18 | 13 |
| 7 | 112 | 16 | 4 |
| 8 | 112 | 14 | 0 |
| 9 | 108 | 12 | −4 |
| 10 | 100 | 10 | −8 |

- Si $PMg>PMe$, la unidad nueva eleva el promedio.
- Si $PMg<PMe$, lo reduce.
- En el máximo interior del producto medio, $PMg=PMe$.
- Cuando $PMg=0$, el producto total deja de crecer; si pasa a ser negativo, el total cae.

### Las tres etapas

| Etapa | Límite y comportamiento | Interpretación |
|---|---|---|
| I | Hasta el máximo del producto medio | Aumenta el aprovechamiento del factor fijo por unidad de trabajo |
| II | Desde ese máximo hasta $PMg=0$ | El producto total crece, con producto marginal positivo y decreciente en el esquema de la clase |
| III | $PMg<0$ | Agregar trabajo reduce el producto total |

El planteo de la cátedra sitúa la operación racional en la etapa II. El punto elegido dentro de ella depende también de los precios del producto y de los factores.

**Corrección del PDF, página 10.** La etapa I no termina cuando el marginal empieza a bajar, sino cuando el medio alcanza su máximo. En la tabla, el marginal alcanza 30 con $L=3$ y luego baja; la igualdad $PMg=PMe=20$ aparece en $L=4$. Por ser datos discretos, el promedio máximo también se alcanza en $L=3$.

### Rendimientos marginales decrecientes

Con tecnología y algún factor fijos, a partir de cierto punto cada unidad adicional del factor variable aporta menos producción que la anterior. Esto no exige que el producto total caiga: mientras el marginal sea positivo, el total sigue aumentando.

Una mejora tecnológica puede elevar la producción para cada $L$, aunque dentro de cada tecnología sigan existiendo rendimientos marginales decrecientes. Ese es el argumento de las páginas 12 a 14 frente a la predicción de escasez alimentaria de Malthus.

## 3. Qué costos importan

| Concepto | Qué representa | Ejemplo |
|---|---|---|
| Contable | Gastos reconocidos contablemente, incluida depreciación | Sueldos, intereses y amortización |
| Económico | Costo de los recursos, incluidas las alternativas sacrificadas | Rendimiento al que renuncia el dueño por aportar su capital |
| Hundido o irrecuperable | Desembolso pasado que ya no cambia entre las alternativas actuales | Desarrollo de un programa que no puede revenderse |
| Fijo | No cambia con $Q$ en el horizonte analizado | Alquiler comprometido de la planta |
| Variable | Cambia con la producción | Materias primas consumidas |

Un costo fijo no es necesariamente hundido. Una máquina puede ser fija en el corto plazo y tener un valor de reventa. Para decidir se comparan ingresos y costos que cambian entre alternativas, evitando sumar dos veces un mismo costo de oportunidad.

## 4. Costos de corto plazo

$$CT(Q)=CF+CV(Q)$$
$$CFMe=\frac{CF}{Q}\qquad CVMe=\frac{CV}{Q}\qquad CTMe=\frac{CT}{Q}=CFMe+CVMe$$
$$CMg=\frac{\Delta CT}{\Delta Q}=\frac{\Delta CV}{\Delta Q}$$

El costo fijo desaparece de la variación marginal porque no cambia al producir una unidad más. En $Q=0$ no se calculan costos medios, porque implicaría dividir por cero.

Ejemplo de la página 18: para $Q=5$, $CF=50$, $CV=130$ y $CT=180$. Entonces $CFMe=10$, $CVMe=26$ y $CTMe=36$. Pasar de cuatro a cinco unidades cuesta $180-162=18$: ese es el costo marginal de la quinta unidad, no su costo medio.

![Curvas de costo de corto plazo](Attachments/Economia%20-%20Clase003%20-%20Curvas%20de%20costo%20de%20corto%20plazo.png)

*Gráfico del PDF ya incorporado al vault. El costo marginal cruza a los costos medios variable y total en sus respectivos mínimos, en el caso continuo usual.*

Cuando $CMg<CMe$, producir otra unidad baja el promedio. Cuando $CMg>CMe$, lo sube. El costo fijo medio siempre cae al aumentar $Q$ si $CF>0$.

### De productividad a costos

Si el trabajo es el único factor variable y el salario unitario $w$ es constante:

$$CV=wL\qquad CMg=w\frac{dL}{dQ}=\frac{w}{PMg_L}$$
$$CVMe=\frac{wL}{Q}=\frac{w}{PMe_L}$$

Menor producto marginal significa que hace falta más trabajo para producir otra unidad y, por lo tanto, mayor costo marginal. Estas relaciones suponen productividad positiva en el tramo considerado.

## 5. Largo plazo y escala

Al poder elegir todos los factores, la empresa puede cambiar el tamaño de planta. El costo medio de largo plazo es la envolvente inferior de los costos medios de corto plazo: para cada cantidad se elige la planta que permite producirla al menor costo. No se obtiene uniendo sin más los mínimos de cada curva de corto plazo.

| Al multiplicar todos los factores por $a>1$ | Rendimientos a escala | Costos medios con precios de factores constantes |
|---|---|---|
| El producto aumenta más que $a$ veces | Crecientes | Decrecientes |
| Aumenta exactamente $a$ veces | Constantes | Constantes |
| Aumenta menos que $a$ veces | Decrecientes | Crecientes |

**Errata de la página 33.** En rendimientos crecientes debe decir que duplicar los factores produce **más del doble**, no exactamente el doble. Los rendimientos a escala cambian todos los factores; los rendimientos marginales mantienen alguno fijo.

La elasticidad del costo respecto del producto es:

$$E_C=\frac{dCT}{dQ}\frac{Q}{CT}=\frac{CMg}{CMe}$$

$E_C<1$ indica economías de escala; $E_C=1$, costo medio constante; $E_C>1$, deseconomías.

La escala eficiente mínima es la menor cantidad que permite alcanzar el mínimo costo medio de largo plazo. Comparada con el tamaño del mercado, ayuda a entender su estructura: una escala eficiente grande limita el número de empresas viables; una pequeña permite que operen muchas. Si el costo medio sigue cayendo en todo el rango relevante de demanda, aparece el caso de monopolio natural.

## 6. Maximización del beneficio

$$\pi(Q)=IT(Q)-CT(Q)=P(Q)Q-CT(Q)$$
$$\frac{d\pi}{dQ}=IMg-CMg$$

Si $IMg>CMg$, aumentar la producción mejora el beneficio. Si $IMg<CMg$, conviene reducirla. Un óptimo interior cumple:

$$IMg(Q^*)=CMg(Q^*)$$

Hay que comprobar que es un máximo y comparar con las alternativas factibles, incluida no producir. La igualdad sola también puede señalar un mínimo. Tampoco implica beneficio cero: el beneficio compara ingresos y costos **totales**.

![Maximización del beneficio](Attachments/Economia%20-%20Clase003%20-%20Maximizaci%C3%B3n%20del%20beneficio.png)

*Páginas 41 a 45: en el óptimo la distancia vertical entre ingreso total y costo total es máxima; sus pendientes coinciden.*

El PDF termina con métodos para estimar costos: experiencia previa, instalaciones comparables, opinión de expertos, índices y regresión. La fórmula que se use debe representar la tecnología y el rango de producción estudiados.

## Preguntas de repaso

1. ¿Cómo puede caer el producto marginal mientras sigue creciendo el total? Mientras el marginal sea positivo, cada trabajador todavía agrega producción.
2. ¿Por qué el costo marginal no incluye el costo fijo? Porque el fijo no cambia con la unidad adicional.
3. ¿Una empresa con beneficio contable positivo puede tener beneficio económico negativo? Sí, si no cubre los costos de oportunidad.
4. ¿Es lo mismo el mínimo costo medio que el máximo beneficio? No. El segundo depende también del ingreso marginal.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [Oferta, demanda y mercado](Economia%20-%20Oferta%2C%20Demanda%20y%20Mercado.md) — la tecnología y los costos explican las decisiones que hay detrás de la oferta.
- [Micro clase 4: competencia perfecta](Economia%20-%20Micro%20Clase%204%20-%20Competencia%20perfecta.md) — aplica el costo marginal y los costos medios a producir, cerrar o salir.
- [Resumen de Microeconomía](Economia%20-%20Resumen%20Microeconom%C3%ADa.md) — reúne producción, costos y estructuras de mercado para el repaso.
- [La empresa y la información contable](Economia%20-%20La%20empresa%20y%20la%20informaci%C3%B3n%20contable.md) — permite distinguir amortización, desembolso y costo de oportunidad en el caso Patricia.

<!-- notas-relacionadas:fin -->
