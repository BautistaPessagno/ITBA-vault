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

Apunte elaborado a partir de Clase003.pdf (archivado en `Pasados/A4C1/Economia/teoricas/mirco/Clase003.pdf`), 46 páginas. El cronograma (archivado en `Pasados/A4C1/Economia/Crono 2 2026.pdf`) ubica estos temas el **11 de agosto de 2026**. Esa es la fecha programada; no hay una grabación de esa clase entre las fuentes usadas aquí. La numeración del título corresponde al PDF.

## 1. Producción y función de producción

**Producción**: cualquier actividad que crea **utilidad** actual o futura; el proceso que **transforma
insumos y factores** en productos.

- **Insumos**: elementos que se **transforman** para lograr el producto.
- **Factores de producción**: elementos que **participan** en la producción.
  - **Capital**: físico, natural (→ tierra y otros) y financiero.
  - **Trabajo** → capital humano.

**Función de producción**: relación que indica la cantidad de factores e insumos necesarios para obtener
un cierto nivel de producto **en una unidad de tiempo**, con una **tecnología dada**. Entran servicios de
factores e insumos (o productos intermedios) y salen servicios o productos finales; lo que el proceso
agrega es el **valor agregado**. Con dos factores:

$$Q = F(K, L)$$

| Plazo | Definición de la cátedra | En la práctica |
|---|---|---|
| **Corto plazo** | El lapso **más largo** durante el cual **no** es posible alterar **al menos uno** de los factores | Hay un factor fijo (normalmente K) |
| **Largo plazo** | El lapso **más corto** necesario para alterar **todos** los factores | Todo es variable, incluida la escala de planta |

> [!tip] No es calendario
> Corto y largo plazo no son "6 meses" y "5 años": se definen por **qué factores se pueden variar**.

## 2. Producto total, medio y marginal

Con un factor fijo (tierra/capital, $K = 10$) y uno variable (trabajo):

$$PMe_L = \frac{Q}{L} \qquad\qquad PMg_L = \frac{\Delta Q}{\Delta L}\ \left(=\frac{dQ}{dL}\right)$$

| L | Q | PMe | PMg |
|---|---|---|---|
| 0 | 0 | — | — |
| 1 | 10 | 10 | 10 |
| 2 | 30 | 15 | 20 |
| 3 | 60 | 20 | **30** ← máx. PMg |
| 4 | 80 | **20** ← máx. PMe (empata con L = 3) | 20 |
| 5 | 95 | 19 | 15 |
| 6 | 108 | 18 | 13 |
| 7 | 112 | 16 | 4 |
| 8 | 112 | 14 | **0** ← máx. PT |
| 9 | 108 | 12 | −4 |
| 10 | 100 | 10 | −8 |

**Lectura geométrica sobre la curva de producto total:**

- **PMe** = pendiente del **rayo desde el origen** hasta el punto de la curva.
- **PMg** = pendiente de la **tangente** a la curva en ese punto.
- A (L = 2): tangente con pendiente 20 = PMg. B (L = 3): rayo con pendiente 20 = PMe.
  **C (L = 4): el rayo es tangente → PMg = PMe.** D (L = 8): PT máximo (112), PMg = 0.

**Relación PMg–PMe** (el punto E del gráfico):

- A la izquierda de E: **PMg > PMe** y el PMe **crece**.
- A la derecha de E: **PMg < PMe** y el PMe **cae**.
- En E: **PMg = PMe** y el PMe es **máximo**.

> [!tip] La regla del promedio
> Es la misma lógica que un promedio de notas: si la nota que agregás (marginal) es mayor que tu promedio,
> el promedio sube; si es menor, baja. Por eso el marginal corta al medio **en su máximo**. Vuelve a
> aparecer idéntica con los costos (§6), pero en el **mínimo**.

## 3. Etapas de la producción

![](Attachments/Economia%20-%20Clase003%20-%20Etapas%20de%20la%20producción.png)

| Etapa | En el ejemplo | Qué pasa | ¿Conviene? |
|---|---|---|---|
| **I** | L de 0 a 4 | El **PMe crece** hasta su máximo (E). Con rendimientos constantes a escala, el **PMg del factor fijo es < 0** | No: sobra capital → conviene **aumentar la relación trabajo/capital** |
| **II** | L de 4 a 8 | El PMe cae, el **PMg es positivo pero decreciente**; el PT sube hasta que **PMg = 0** | **Sí: acá opera el productor racional** |
| **III** | L > 8 | **PMg < 0**: el PT cae | No: sobra trabajo → conviene **usar menos trabajo por unidad de capital** |

> [!bug] Slide 10: dónde termina la Etapa I
> El texto dice que en la Etapa I "el PMe es creciente hasta que el PMg comienza a descender". Pero el PMg
> empieza a caer en **L = 3** (su máximo, 30) y el PMe recién llega a su máximo en **E**, en **L = 4**
> (gráfico de la slide 8). El límite de la Etapa I —y el que dibuja la slide 9— es el **máximo del PMe**,
> donde **PMg = PMe**.

## 4. Rendimientos marginales decrecientes y tecnología

**Ley de los rendimientos marginales decrecientes**: en el corto plazo, con un factor fijo y uno
variable, a medida que se agregan unidades del factor variable, el aumento del producto de **cada unidad
adicional es menor**, a partir de cierta cantidad límite. Pasa porque el factor fijo se **"satura"**: la
concentración de factor variable aumenta los costos de **sincronización y uso**.

**Mejora tecnológica**: la curva de producto se desplaza hacia arriba ($O_1 \to O_2 \to O_3$; en el
gráfico, de ≈ 50 en A a ≈ 80 en B y ≈ 120 en C). La productividad del trabajo puede **crecer aunque cada
proceso tenga rendimientos decrecientes**.

**Malthus y la crisis alimentaria** (ejemplo del Pindyck): Malthus usó los rendimientos decrecientes para
predecir hambre masiva — más bocas y productividad del trabajo en caída. **Se equivocó** (aunque los
rendimientos decrecientes eran ciertos): la tecnología cambió la producción de alimentos. El índice mundial
de producción de alimentos **per cápita** pasó de **100 (1961–64) a 151 (2013)**, los rindes de cereales
subieron, y el precio mundial de los alimentos tuvo un pico a principios de los 70 y después bajó. El
hambre que persiste se explica en parte por **baja productividad del trabajo** en esas zonas.

## 5. Costos: qué costos importan

**Costos** = valoración de las cantidades de factores e insumos usados. Incluyen los **explícitos** (se
muestran de manera directa) y los **de oportunidad** (surgen por comparación con otras alternativas).
Ejemplo financiero: el interés de la deuda es explícito; el interés que el accionista deja de ganar por
invertir en la empresa y no en su mejor alternativa es de oportunidad.

| Costo | Qué es | Para decidir |
|---|---|---|
| **Contable** | Gastos reales + depreciación del equipo | Lo que muestra la contabilidad |
| **Económico** | Costo de usar los recursos, **incluido el costo de oportunidad** | **El relevante** |
| **Irrecuperable** (*sunk*) | Gasto que no puede recuperarse una vez hecho | **No debe influir** en las decisiones |

**Ejemplo — fijos, variables e irrecuperables:**

- **Computadoras**: producto muy parecido, competencia intensa → la rentabilidad depende de bajar costos;
  pesan los **componentes y el trabajo** (variables).
- **Software**: gran gasto de **desarrollo** (irrecuperable); se recupera vendiendo la mayor cantidad de
  copias posible.
- **Pizzería**: irrecuperables **bajos** (el equipo se revende); variables bajos (ingredientes, algún
  salario).
- **El propio libro de texto**: casi todo **irrecuperable** (tiempo de los autores, edición); como con el
  software, el costo tiene poca relación con el precio que pagás.

## 6. Costos de corto plazo

| Costo | Total | Medio | Marginal |
|---|---|---|---|
| **Fijo** (no varía con la producción de corto plazo) | $CF$ | $CFMe = CF/Q$ | — |
| **Variable** (varía con la producción) | $CV$ | $CVMe = CV/Q$ | $CMg = \Delta CV/\Delta Q$ |
| **Total** = fijo + variable | $CT = CF + CV$ | $CTMe = CT/Q = CFMe + CVMe$ | $CMg = \Delta CT/\Delta Q$ |

El CMg es el mismo calculado con CT o con CV, porque el CF no cambia al producir una unidad más.

| Q | CF | CV | CT | CMg | CFMe | CVMe | CTMe |
|---|---|---|---|---|---|---|---|
| 0 | 50 | 0 | 50 | — | — | — | — |
| 1 | 50 | 50 | 100 | 50 | 50 | 50 | 100 |
| 2 | 50 | 78 | 128 | 28 | 25 | 39 | 64 |
| 3 | 50 | 98 | 148 | 20 | 16,7 | 32,7 | 49,3 |
| 4 | 50 | 112 | 162 | **14** ← mín. CMg | 12,5 | 28 | 40,5 |
| 5 | 50 | 130 | 180 | 18 | 10 | 26 | 36 |
| 6 | 50 | 150 | 200 | 20 | 8,3 | 25 | 33,3 |
| 7 | 50 | 175 | 225 | 25 | 7,1 | **25** ← mín. CVMe (empata con Q = 6) | 32,1 |
| 8 | 50 | 204 | 254 | 29 | 6,3 | 25,5 | **31,8** ← mín. CTMe |
| 9 | 50 | 242 | 292 | 38 | 5,6 | 26,9 | 32,4 |
| 10 | 50 | 300 | 350 | 58 | 5 | 30 | 35 |
| 11 | 50 | 385 | 435 | 85 | 4,5 | 35 | 39,5 |

![](Attachments/Economia%20-%20Clase003%20-%20Curvas%20de%20costo%20de%20corto%20plazo.png)

- El **CT es la suma vertical** de CF (horizontal en 50) y CV.
- El **CMg corta al CVMe y al CTMe en sus mínimos** (CVMe en Q ≈ 7, CTMe en Q ≈ 8): la regla del promedio
  otra vez.
- El **CFMe siempre baja** (el mismo CF repartido entre más unidades), así que la distancia entre CTMe y
  CVMe se achica.
- Por qué la forma de U: con **rendimientos crecientes** la producción crece más que el costo variable y el
  costo por unidad cae; con **rendimientos decrecientes**, al revés.

**Del producto al costo marginal.** Si el salario $w$ es fijo y el trabajo es el único factor variable:

$$CV = wL \;\Rightarrow\; \Delta CV = w\,\Delta L \;\Rightarrow\; CMg = \frac{w\,\Delta L}{\Delta Q} = \frac{w}{PMg_L}$$

porque para una unidad adicional de producto hacen falta $\Delta L = 1/PMg_L$ unidades de trabajo.
**Cuando el PMg es bajo, el CMg es alto, y viceversa**: los rendimientos marginales decrecientes de §4
son lo que hace subir el CMg.

### De la función de producción a la de costos

Con $K$ fijo en $\bar K$, se despeja $L(Q)$ de $Q = F(\bar K, L)$ y queda $CT(Q) = r\bar K + w\,L(Q)$. Ejemplo (GP2 ej. 10): $Q = 2\sqrt{KL}$ con $\bar K = 100$ da $L = Q^2/400$ y, con $r = 1$ y $w = 4$, $CT = 100 + Q^2/100$.

De la misma forma, $CVMe = wL/Q = w/PMe_L$: el mínimo del CVMe corresponde al máximo del producto medio.

> [!warning] Fijo no es lo mismo que hundido
> Una máquina puede ser un costo fijo a corto plazo y tener valor de reventa. Para decidir se comparan los ingresos y costos que **cambian** entre alternativas, sin contar dos veces un mismo costo de oportunidad.

### Rendimientos marginales y rendimientos a escala

| | **Rendimientos marginales decrecientes** | **Rendimientos a escala** |
|---|---|---|
| Plazo | **Corto** (un factor fijo) | **Largo** (todos los factores) |
| Pregunta | ¿Qué pasa si agrego **una** unidad de L con K fijo? | ¿Qué pasa si **multiplico todos** los factores por $\lambda$? |
| Causa | Saturación del factor fijo | Especialización, indivisibilidades / coordinación |

- Duplicar todos los factores: la producción se duplica → **constantes**; más que se duplica →
  **crecientes**; menos → **decrecientes**. (Aerolínea que duplica aviones y personal y duplica plazas →
  **constantes**, V/F 2C-2024.)
- Con $Q = A\,K^{\alpha}L^{\beta}$: $\alpha + \beta > 1$ crecientes, $= 1$ constantes, $< 1$ decrecientes
  *(complemento: no está en las slides, pero lo usan los ejercicios con Cobb-Douglas)*.

## 7. Costos de largo plazo

- No hay factores fijos: la empresa elige **cualquier escala** de planta.
- Para cada escala hay una curva de **costo medio de corto plazo** ($CMe_{CP}$).
- La curva de **costo medio de largo plazo** ($CMe_{LP}$) es la **envolvente**: tangente a todas las de corto
  plazo. El **costo marginal de largo plazo** la corta en su **mínimo** (punto A).

**Ejemplo con 4 tamaños de planta** (CMe según Q; en negrita, el mínimo de cada planta):

| Planta | Q → CMe |
|---|---|
| 1 | 1→20 · 2→17 · 3→15,5 · **4→15** · 5→16 · 6→18 |
| 2 | 3→16 · 4→13 · 5→12,2 · **6→12** · 7→13 · 8→15 |
| 3 | 5→13 · 6→11,5 · 7→10,5 · **8→10** · 9→10,5 · 10→11 · 11→12 |
| 4 | 9→12 · **10→11,5** · 11→11,7 · 12→12 · 13→13,5 |

![](Attachments/Economia%20-%20Clase003%20-%20Tamaño%20de%20planta%20y%20EEM.png)

- En **A** la empresa produce 2 unidades con la planta 1 (CMe 17).
- Si quiere producir 4, en el **corto plazo** tiene que ir a **A'** (CMe 15, misma planta).
- Para sostener 4 en el **largo plazo** conviene ampliar a la planta 2 y producir en **B** (CMe 13).
- Pero su óptimo de largo plazo es **E\*** con la planta 3: **Q = 8, CMe = 10**, el mínimo de toda la
  envolvente.

**Escala eficiente mínima (EEM)**: el nivel de producción necesario para que el $CMe_{LP}$ sea mínimo (E\*
en el ejemplo). La forma del $CMe_{LP}$ y la EEM determinan la **estructura de la industria**: cuán
concentrada está y cuánta competencia hay.

**Rendimientos de escala:**

| Si se duplican todos los factores… | Rendimientos | $CMe_{LP}$ |
|---|---|---|
| La producción **se duplica** | Constantes | Constante |
| La producción **más que se duplica** | Crecientes | **Decreciente** |
| La producción crece **menos que el doble** | Decrecientes | **Creciente** |

A largo plazo las empresas pasan primero por rendimientos crecientes y después por decrecientes → el
$CMe_{LP}$ tiene forma de **U**.

> [!bug] Slide 33: rendimientos crecientes
> Para rendimientos **crecientes** la slide dice "una duplicación de los factores provoca una
> **duplicación** de la producción" — la misma frase que para constantes. Tiene que decir **más que una
> duplicación**; si no, el costo medio no podría bajar.

**Medición de las economías de escala:**

$$E_c = \frac{\Delta C / C}{\Delta Q / Q} = \frac{\Delta C/\Delta Q}{C/Q} = \frac{CMg}{CMe}$$

La slide da solo la fórmula. La lectura sale de la regla del promedio: $E_c < 1$ (CMg < CMe, el CMe baja)
→ **economías de escala**; $E_c = 1$ → ni una ni otra; $E_c > 1$ → **deseconomías**.

**Estructura de la industria según el $CMe_{LP}$:**

| Forma del $CMe_{LP}$ | Resultado | Por qué |
|---|---|---|
| **Decreciente** en todo el rango | Una sola empresa → **monopolio natural** | La que más crece tiene cada vez menores costos; cualquier rival está en desventaja |
| En U con **EEM alta** (porción importante del mercado) | **Pocas empresas → oligopolio** | Las chicas no sobreviven (salvo nichos), pero como los rendimientos caen a escalas muy grandes no hay incentivo a ser monopolio |
| En U con **EEM baja**, horizontal, o que sube pasando un umbral bajo | **Muchas empresas** | Una escala pequeña es compatible con la supervivencia |

## 8. Maximización del beneficio

Supuesto central: las empresas buscan maximizar el **beneficio económico** = ingresos totales − costos
totales, con costos **explícitos** (contabilidad) e **implícitos** (de oportunidad). No significa que todas
lo hagan siempre: suponer que actúan *como si* lo hicieran es una herramienta explicativa.

$$\pi(q) = I(q) - C(q) \qquad I(q) = P(q)\,q$$

- **Ingreso marginal** $IM = dI/dq$: pendiente del ingreso total; lo que entra por una unidad más.
- **Costo marginal** $CM = dC/dq$: pendiente del costo total; lo que cuesta una unidad más.
- $C(0) > 0$ porque aunque no produzca paga los **costos fijos**.

![](Attachments/Economia%20-%20Clase003%20-%20Maximización%20del%20beneficio.png)

- Entre 0 y $q_0$: $C(q) > I(q)$ (CF + CV > I) → beneficio negativo, pero **IM > CM**: producir más
  aumenta el beneficio.
- En $q^*$ las tangentes a $I(q)$ y $C(q)$ son **paralelas** (A y B): la distancia entre las curvas es
  máxima.

$$\frac{d\pi}{dq} = \frac{dI}{dq} - \frac{dC}{dq} = 0 \quad\Longrightarrow\quad \boxed{IM(q) = CM(q)}$$

> [!warning] Máximo, no mínimo
> $IM = CM$ también se cumple donde el CM todavía **baja** (el $q_0$ del gráfico de la Clase 004). Ahí el
> beneficio es **mínimo**. El óptimo es donde el CM **corta al IM desde abajo**.

**Estimación de costos** (cómo se consiguen los números en la práctica): opinión de expertos,
comparación con instalaciones conocidas, experiencia pasada en el campo, índices de costos, análisis de
regresión, y combinaciones de los anteriores.

## Preguntas de repaso

1. ¿Cómo puede caer el producto marginal mientras sigue creciendo el total? Mientras el marginal sea positivo, cada trabajador todavía agrega producción.
2. ¿Por qué el costo marginal no incluye el costo fijo? Porque el fijo no cambia con la unidad adicional.
3. ¿Una empresa con beneficio contable positivo puede tener beneficio económico negativo? Sí, si no cubre los costos de oportunidad.
4. ¿Es lo mismo el mínimo costo medio que el máximo beneficio? No. El segundo depende también del ingreso marginal.

> [!question]- ¿En qué etapa de la producción opera un productor racional y por qué?
> En la **Etapa II** (entre el máximo del PMe y PMg = 0). En la I le sobra capital (conviene más trabajo por
> unidad de capital); en la III le sobra trabajo, que tiene PMg negativo (§3).

> [!question]- ¿Por qué el costo marginal termina subiendo?
> Porque $CMg = w/PMg_L$ y, por los **rendimientos marginales decrecientes**, el PMg del trabajo cae a
> medida que se agrega trabajo a un factor fijo (§4 y §6).

> [!question]- ¿Qué es la escala eficiente mínima y qué tiene que ver con cuántas empresas hay?
> Es la producción a la que el $CMe_{LP}$ llega a su mínimo. Si el $CMe_{LP}$ baja siempre → monopolio
> natural; si la EEM es una porción grande del mercado → oligopolio; si es chica → muchas empresas (§7).

> [!question]- Si la PMg decrece, necesariamente el PMe también decrece. (2C-2024)
> **F.** El PMe baja solo cuando $PMg < PMe$. Entre el máximo del PMg y el máximo del PMe, el PMg cae y el PMe
> todavía sube.

> [!question]- Los rendimientos marginales decrecientes implican rendimientos decrecientes a escala.
> **F.** Uno es de corto plazo (un factor fijo); el otro de largo plazo (todos los factores cambian en la misma
> proporción). Una Cobb-Douglas $K^{1/2}L^{1/2}$ tiene PMg decreciente y rendimientos **constantes** a escala.

> [!question]- Una empresa con economías de escala tiene un costo marginal mayor que su costo medio.
> **F.** Economías de escala ⇔ $E_c = CMg/CMe < 1$ ⇔ $CMg < CMe$ (por eso el CMe baja).

> [!question]- Una aerolínea que duplica aviones y personal para duplicar sus plazas tiene rendimientos crecientes a escala. (2C-2024)
> **F.** Duplicar factores y duplicar producción = rendimientos **constantes**.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [Oferta, demanda y mercado](Economia%20-%20Oferta%2C%20Demanda%20y%20Mercado.md) — la tecnología y los costos explican las decisiones que hay detrás de la oferta.
- [Micro clase 4: competencia perfecta](Economia%20-%20Micro%20Clase%204%20-%20Competencia%20perfecta.md) — aplica el costo marginal y los costos medios a producir, cerrar o salir.
- [La empresa y la información contable](Economia%20-%20La%20empresa%20y%20la%20informaci%C3%B3n%20contable.md) — permite distinguir amortización, desembolso y costo de oportunidad en el caso Patricia.

<!-- notas-relacionadas:fin -->
