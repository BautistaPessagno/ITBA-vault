---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: "2026-11-03"
Materia: "[[Machine Learning.base|Machine Learning]]"
temas:
  - TP3 y ML competition
  - Gradient Boosting
  - XGBoost, LightGBM, CatBoost
  - HistGradientBoosting (scikit-learn)
  - Approximate Nearest Neighbors (LSH, HNSW, FAISS, ANNOY)
  - Embeddings y retrieval
  - Ensembles (bagging, boosting, stacking, blending)
  - Out-of-fold predictions
  - Pipeline de un proyecto de ML
  - MLOps
  - POC to production gap
  - Ciclo de vida de un proyecto ML
  - Data drift y concept drift
  - Shadow mode, canary y blue-green deployment
  - Grados de automatización (human in the loop)
  - Función predictor (entrenamiento vs inferencia)
  - Monitoreo, métricas y alarmas
  - Mantenimiento y reentrenamiento
---
# ML Clase 12 - Algoritmos Avanzados y MLOps

[Machine Learning.base](Categories/Machine%20Learning.base)

> [!info] Fuentes y numeración
> Resumen de Clase 12. Algoritmos Avanzados y MLOps (archivado en `Pasados/A4C1/Machine_Learning/teoricas/Clase 12. Algoritmos Avanzados y MLOps.pdf`) (58 slides, Carlos Bibián). "Slide N" es la página del PDF.
> **No hay grabación** de esta clase: la nota sale solo de las slides. Lo marcado *(complemento)* no está en las slides y lo agregué para entender mejor.
> La fecha de la clase no figura en el PDF. Por el plan de la slide 1 (repasa lo de la [Clase 11](ML%20Clase%2011%20-%20Diagnóstico%20de%20ML.md)) y porque la primera entrega del TP3 es el 04/11, probablemente fue el **miércoles 28/10**.

> [!abstract] Resumen de la clase
> - **TP3 = competencia de ML.** Se entrega una función `predictor(X)`, notebook y PPT. Submissions el **04/11, 11/11 y 18/11** antes de las 16 h. Top 1 por modelo y top 4 por puntaje combinado **quedan eximidos del final**.
> - **Gradient Boosting:** árboles **secuenciales**, cada uno ajusta los **errores (residuos)** del ensemble anterior. Ataca el **sesgo** (RF ataca la varianza). Implementaciones: **XGBoost** (regularización), **LightGBM** (histogramas + leaf-wise, rápido), **CatBoost** (categóricas).
> - **Vecinos aproximados:** LSH, **HNSW** (grafo jerárquico), **FAISS** (Meta, embeddings) y ANNOY (Spotify). Son la base de buscadores y recomendadores.
> - **Ensembles:** bagging (baja varianza), boosting (baja sesgo), **stacking** (meta-modelo entrenado sobre predicciones **out-of-fold**) y **blending** (stacking con un solo split).
> - **MLOps:** el código de ML es una parte chica del sistema. Ciclo: scoping → datos → modelado → deploy → monitoreo. **Data drift** (cambia $x$) vs **concept drift** (cambia $x\to y$).
> - **Deploy gradual:** shadow mode, canary, blue-green, y cinco grados de automatización. Después: **monitoreo** con métricas y umbrales, y **reentrenamiento**.

---

## TP3 y ML competition

(slide 2)

> [!todo] Fechas del TP3
> - **Entregables:** función `predictor` (con la que se evalúa en la competencia) + notebook + presentación (PPT), con el formato de siempre.
> - **Submissions:** tres oportunidades, **04/11, 11/11 y 18/11**, antes de las **16:00**. El leaderboard se actualiza en cada fecha. Según el anuncio del 30/10, cada grupo puede mandar solo una (la de su defensa) o las tres; **cuenta la última**. Notebook y PPT se mandan **el día antes de la defensa** de cada grupo.
> - El guión del TP3 está en Campus (carpeta TPs) y el dataset en la carpeta "Competición".
> - **Competition Score** $= 90\,\% \times \text{Score de la submission del 18/11} + 10\,\% \times \text{Nota de la presentación}$.
> - **Premios (eximidos del final de diciembre):**
>   - **Top 1 – Model Score:** el mejor rendimiento predictivo.
>   - **Top 4 – Competition Score:** los cuatro mejores por puntaje combinado.
> - Los premiados presentan el **25/11** (último día de clase), versión técnica + no técnica.

Lo que tiene que cumplir la función `predictor` está en la [sección 6](#La%20función%20predictor%20del%20TP3).

---

## 1. Gradient Boosting

### Idea

(slides 4–5)

Los árboles **no se entrenan independientes** (como en RF) sino **en secuencia**. Cada uno corrige los errores del anterior: el modelo aprende iterativamente sobre los **residuos**.

1. El primer árbol da una predicción inicial.
2. Un segundo árbol se entrena sobre los errores del primero.
3. Un tercero sobre los errores del ensemble 1+2.
4. Y así sucesivamente.

> [!warning] Por qué se llama "gradient"
> La slide 4 dice que se llama así "ya que reduce progresivamente el error". Eso lo hace cualquier boosting. El nombre viene de que cada árbol se ajusta al **gradiente negativo de la función de pérdida** respecto de la predicción actual: es descenso por gradiente, pero sumando funciones (árboles) en vez de mover parámetros. Con pérdida cuadrática $L=\tfrac12(y-F)^2$, el gradiente negativo es $y-F$, **el residuo**. Por eso "entrenar sobre los errores" y "seguir el gradiente" son lo mismo en regresión *(complemento; Friedman, 2001)*.

$$F_m(x) = F_{m-1}(x) + \eta \, h_m(x), \qquad h_m \approx -\frac{\partial L(y, F)}{\partial F}\Big|_{F=F_{m-1}}$$

donde $\eta$ es el *learning rate* (cuánto se le cree a cada árbol nuevo).

> [!example] Ejemplo a mano (verificado con `GradientBoostingRegressor`)
> Datos: $x = 1,\dots,6$, $y = (2, 4, 5, 9, 10, 12)$. Stumps (profundidad 1), $\eta = 0.5$, pérdida cuadrática.
>
> | Paso | Residuos $y - F$ | Árbol $h$ (corte en $x$) | Nueva predicción $F$ | MSE |
> |---|---|---|---|---|
> | $F_0$ = media | | | $7, 7, 7, 7, 7, 7$ | 12.67 |
> | 1 | $-5, -3, -2, 2, 3, 5$ | $-3.33$ / $+3.33$ (corte 3.5) | $5.33, 5.33, 5.33, 8.67, 8.67, 8.67$ | 4.33 |
> | 2 | $-3.33, -1.33, -0.33, 0.33, 1.33, 3.33$ | $-1.67$ / $+1.67$ (corte 3.5) | $4.5, 4.5, 4.5, 9.5, 9.5, 9.5$ | 2.25 |
> | 3 | $-2.5, -0.5, 0.5, -0.5, 0.5, 2.5$ | $-2.5$ / $+0.5$ (corte 1.5) | $3.25, 4.75, 4.75, 9.75, 9.75, 9.75$ | 1.31 |
>
> Cada árbol solo ve los residuos, y el error baja en cada paso. scikit-learn con los mismos parámetros da exactamente $3.25, 4.75, 4.75, 9.75, 9.75, 9.75$. (En el paso 3 cortar en 1.5 o en 5.5 da la misma mejora; scikit-learn elige el primero.)

### Ventajas frente a Random Forest

(slide 6)

- Los árboles **interactúan** en vez de ser independientes, y el modelo se enfoca en los **ejemplos difíciles**.
- Mejor precisión con **menos árboles**.
- Muy fuerte en **datos tabulares** con variables heterogéneas (como RF), porque cada split mira una variable por vez.
- **Reduce el sesgo.** En RF, agregar árboles baja la varianza pero casi no el sesgo. Boosting, al ir sobre los errores, ataca el sesgo.

> [!note] Matiz *(complemento)*
> Que use menos árboles no lo hace siempre más rápido de entrenar: los árboles de boosting van **en serie**, mientras que los de RF se pueden entrenar **en paralelo**. Y como ataca el sesgo, con muchos árboles o un $\eta$ grande **puede sobreajustar**, cosa que en RF casi no pasa al agregar árboles. Por eso se usan $\eta$ chico, árboles poco profundos y *early stopping*.

### Implementaciones

(slides 7–10)

| | XGBoost | LightGBM | CatBoost |
|---|---|---|---|
| **De** | (comunidad, Chen & Guestrin 2016) | Microsoft | Yandex |
| **Idea clave** | **Regularización explícita**: penaliza árboles con muchas hojas; minimiza error + complejidad | **Velocidad y escala**: agrupa valores en **histogramas** en vez de probar todos los cortes; crecimiento **leaf-wise** | **Variables categóricas**: *ordered boosting* y codificaciones estadísticas que no usan "información futura" |
| **Extras** | Pérdida diferenciable, paralelización, manejo eficiente de memoria, **missing values automáticos** | Expande primero la hoja que más reduce el error, no nivel por nivel | Menos preprocesamiento manual, más estable |
| **Cuidado** | | **Riesgo de overfitting en datasets chicos** | |
| **Uso típico** | Estándar de la industria en tabular, poco tuning | Datasets enormes | Datos empresariales con muchas categóricas |

**En scikit-learn** (slide 10): `GradientBoostingClassifier`, `GradientBoostingRegressor` y `HistGradientBoostingClassifier` / `HistGradientBoostingRegressor`. Estos últimos están inspirados en LightGBM (bins por histograma, más rápidos, escalan mejor). XGBoost, LightGBM y CatBoost **no vienen** en scikit-learn: se instalan aparte (`pip install xgboost lightgbm catboost`).

> [!tip] Para el TP3 *(complemento)*
> `HistGradientBoostingClassifier` acepta **missing values** sin imputar y tiene `early_stopping` incorporado. Es una buena primera opción sin instalar nada.

---

## 2. Métodos avanzados basados en vecinos

(slides 11–17) Repaso de la [Clase 9](ML%20Clase%209%20-%20Aprendizaje%20Basado%20en%20Instancias.md) con dos métodos nuevos.

**Limitaciones de k-NN** (slide 13):
- **Costo alto en la predicción**: hay que medir la distancia a **todos** los puntos.
- En alta dimensión las distancias pierden sentido: todas las dimensiones pesan igual y la información se diluye. A los árboles les afecta mucho menos porque cada nodo mira una feature.

### LSH (repaso)

(slide 14)

1. Se generan $k$ hiperplanos aleatorios. Para cada punto se anota de qué lado de cada uno cae: queda un hash, p. ej. $h(x) = (1,0,0,0,1,0)$.
2. Para clasificar un punto, se busca su **bucket** (los puntos con el mismo $h(x)$).
3. Se pueden usar $L$ tablas con distintos hiperplanos; se marcan los puntos que comparten bucket **al menos una vez**.
4. Sobre esos candidatos se calcula la distancia **en el espacio original** (no en el hash) y se aplica k-NN.

### HNSW (Hierarchical Navigable Small World)

(slide 15)

- Uno de los métodos ANN más usados hoy.
- Arma un **grafo** donde los puntos parecidos quedan conectados, en **varios niveles**: los de arriba tienen pocos nodos y permiten **saltos largos**; los de abajo **refinan** la búsqueda localmente.
- La búsqueda navega el grafo hacia regiones cada vez más cercanas. Muy buena precisión con **latencia muy baja**.

> [!note] Analogía *(complemento)*
> Es como una skip list en grafo: arriba "autopistas" para acercarte rápido a la zona, abajo "calles" para encontrar el vecino exacto.

### FAISS (Facebook AI Similarity Search)

(slide 16)

- Desarrollado por **Meta** para búsqueda eficiente de similitud sobre **embeddings**.
- **Embeddings:** objetos complejos (canciones, textos, imágenes) representados como **vectores densos**. Cercanía geométrica = similitud semántica: dos canciones cercanas "suenan parecidas".
- ANN permite buscar rápido en esos espacios. Es infraestructura estándar de **retrieval**: buscadores y recomendación de productos similares.

> [!bug] "Millones o billones"
> La slide dice que FAISS maneja "millones o **billones**" de embeddings. Viene del inglés *billion*, que es **mil millones** ($10^9$), no un billón en español ($10^{12}$). El paper de FAISS habla de búsqueda a escala *billion*.

### ANNOY (Spotify)

(slide 17) Misma slide que en la Clase 9: recomendar canciones entre millones, a millones de usuarios, en tiempo real. Ver ahí la aclaración de que **el índice de Annoy es estático** (no se agregan ítems después de `build`; se reconstruye).

| Método | Estructura | Lo destacado |
|---|---|---|
| KD-Tree | Cortes por la mediana, perpendiculares a los ejes | Exacto con backtracking; malo en alta dimensión |
| LSH | Hiperplanos aleatorios → buckets | Simple, parámetros $k$ y $L$ |
| ANNOY | Bosque de árboles con cortes aleatorios | Índice estático en memoria compartida |
| HNSW | Grafo jerárquico | Muy rápido y preciso; el más usado hoy |
| FAISS | Librería (varios índices, GPU) | Escala a miles de millones de vectores |

---

## 3. Combinación de modelos (ensembles)

(slides 18–19)

Distintos algoritmos capturan distintos patrones: uno acierta donde el otro falla. Combinarlos suele dar más **robustez y precisión**.

| | Bagging | Boosting | Stacking |
|---|---|---|---|
| **Objetivo** | Reducir **varianza** | Reducir **sesgo** | Explotar las fortalezas de cada modelo |
| **Cómo entrena** | Varias veces, **en paralelo**, sobre muestras bootstrap | Varias veces, **en secuencia**, enfocándose en lo mal predicho | Modelos base distintos + un **meta-modelo** |
| **Cómo combina** | Votación o promedio | Promedio ponderado | El meta-modelo aprende a combinar |
| **Ejemplo** | DT → **Random Forest** ([Clase 7](ML%20Clase%207%20-%20Arboles%20de%20decision.md)) | AdaBoost, Gradient Boosting | Netflix Prize |

(slides 20–22)

### Stacking

(slides 22–23)

1. Los **modelos base** (nivel 1) generan predicciones, mejor **probabilísticas** ($\hat y = 0.31$ en vez de $\hat y = 0$).
2. Se entrena un **meta-modelo** (nivel 2) sobre esas predicciones: **las $y$ de los modelos base son las $x$ del meta-modelo**.

Arquitectura típica:
- **Nivel 1:** LDA, XGBoost, SVM, ANN (acá *ANN* es **red neuronal artificial**, no vecinos aproximados).
- **Nivel 2:** algo simple: regresión logística, Ridge, un gradient boosting suave.

### Overfitting y leakage en stacking

(slides 24–25)

> [!important] El meta-modelo se entrena sobre predicciones **out-of-fold**
> Si se entrena con las predicciones de los modelos base **sobre su propio training**, esas predicciones están sesgadas (demasiado buenas) y el meta-modelo sobreajusta. Lo correcto:
> 1. En cada fold del CV, entrenar los modelos base en train y **predecir en la validación** de ese fold.
> 2. Juntando las validaciones de todos los folds se obtiene una predicción **out-of-fold (OOF)** para cada dato de train, sin sesgo.
> 3. Entrenar el meta-modelo con esas predicciones OOF.

Como ya no queda otra validación, al meta-modelo se lo ajusta poco o nada (o se usa **nested CV**).

### Qué modelos combinar

(slide 26)

1. Buscar los mejores hiperparámetros de cada modelo por separado.
2. Medir **qué tan parecidos son sus errores** (p. ej. correlación entre las salidas):
   - Muy correlacionados → combinarlos aporta poco.
   - **Buena performance y poca correlación** → el caso ideal para stacking.

### Blending

(slide 27)

Stacking **sin CV**: un único split. El meta-modelo se entrena sobre las predicciones de un solo hold-out. Más rápido, pero usa menos datos. Usarlo para una versión rápida; si no, stacking.

> [!note] En scikit-learn *(complemento)*
> `StackingClassifier` / `StackingRegressor` hacen el esquema OOF solos (parámetro `cv`). `cross_val_predict` devuelve las predicciones OOF si querés armarlo a mano.

### Netflix Prize

(slide 28)

Competencia de tres años (2006–2009), USD 1 millón. Ganó **BellKor's Pragmatic Chaos**, que mejoró un 10 % al sistema de Netflix con un blending de muchos modelos (k-NN, factorización de matrices…).

> [!note] Lo que pasó después *(complemento)*
> Netflix **nunca puso en producción** la solución ganadora completa. En 2012 explicó que la mejora extra no justificaba el costo de ingeniería. Es justo el tema de la segunda mitad de la clase: un buen modelo no es un buen producto. ([BGR, 2012](https://bgr.com/2012/04/13/netflix-paid-1-million-for-a-recommendation-algorithm-it-never-used))

---

## 4. Pipeline de un proyecto de ML

(slide 30)

![Pipeline clásico de un proyecto de ML](Attachments/ML-C12-pipeline-proyecto.png)

1. Definición del problema → 2. Recolección de datos → 3. **Data splitting** (train / validation / test) → 4. Limpieza (missing, outliers, inconsistencias) → 5. EDA → 6. Feature engineering / selection → 7. Modelado → 8. Regularización → 9. Evaluación en dev → ¿resultado OK? **No** → 10. Iteración / mejora (vuelve al 3). **Sí** → 11. Selección del modelo y evaluación final en **test**.

> [!tip] Fijate dónde está el split
> El split va **antes** de la limpieza y el EDA. Así, imputaciones, escalados y decisiones del EDA se aprenden solo con train y no hay leakage (ver [Clase 2](ML%20Clase%202%20-%20Datos,%20variables,%20overfitting%20y%20métricas.md)).

---

## 5. MLOps

### Qué es y por qué importa

(slides 32–34)

**ML Operations:** herramientas y prácticas para todo el ciclo de vida de un proyecto de ML, sobre todo datos, modelado y deploy. Una pregunta típica en entrevistas: **¿desplegaste alguna vez un modelo en producción?** El objetivo no es solo entrenar, sino ponerlo en producción, monitorearlo y mantenerlo andando.

![Paisaje de un proyecto de ML](Attachments/ML-C12-paisaje-proyecto.png)

*Slide 34. El código de ML (la cajita negra del medio) es una parte chica del sistema: configuración, recolección y verificación de datos, extracción de features, infraestructura de serving, monitoreo… La figura viene del paper "Hidden Technical Debt in Machine Learning Systems" (Sculley et al., NeurIPS 2015).*

A la distancia entre el notebook y el sistema en producción se le dice **POC to Production Gap**.

### Ciclo de vida

(slides 35–39)

![Ciclo de vida de un proyecto ML](Attachments/ML-C12-ciclo-vida.png)

*Slide 36: versión data-centric del ciclo (las flechas de vuelta van a los datos).*

| Etapa | Qué incluye |
|---|---|
| **Scoping** | Definir proyecto, objetivos, alcance, prioridades, errores a evitar, cómo interactúa con otros sistemas y qué datos verá en producción |
| **Data** | Datos y etiquetas **consistentes**. En la vida real hay mucho trabajo de calidad (¿normalizar volumen de audios? ¿brillo de imágenes?) |
| **Modeling** | Modelo + hiperparámetros + datos. En academia: **model-centric**. En producción suele rendir más **data-centric**. Análisis de errores para saber qué datos mejorar o recolectar |
| **Deployment** | Que funcione en tiempo real (software, transformación de datos). Comprobar que los datos se parecen a los de diseño → **drift** |
| **Monitoreo y mantenimiento** | ¿Funciona igual que en diseño? Evaluar métricas periódicamente y detectar errores inesperados |

### Data drift y concept drift

(slides 40–41)

| | Data drift | Concept drift |
|---|---|---|
| **Qué cambia** | La distribución de $x$ | La relación $x \to y$ |
| **En probabilidad** *(complemento)* | Cambia $P(x)$ | Cambia $P(y \mid x)$ |
| **Ejemplos** | Cambia la iluminación de las fotos; cambian los micrófonos de los celulares o el idioma de a poco (speech recognition) | **COVID-19:** gente que nunca compraba online empezó a comprar mucho, y los sistemas antifraude marcaban fraudes que no lo eran. Hubo que reentrenarlos |

Hay que poder detectar los dos **durante y después** del deploy.

---

## 6. Deployment

### Dos tareas

(slides 42–43)

1. El **software** para el deploy.
2. **Monitoreo y mantenimiento** (para detectar drifts).

### Patrones

(slide 44)

Casos típicos:
1. **Producto nuevo:** empezar con poco tráfico.
2. **Automatizar o asistir una tarea manual:** ideal para **shadow mode**.
3. **Reemplazar un sistema de ML anterior.**

Ideas comunes: **crecer el tráfico de a poco** con monitoreo, y tener **rollback** (volver al modelo anterior si algo sale mal).

### Tipos de deployment

(slides 45–47)

| | Shadow mode | Canary | Blue-green |
|---|---|---|---|
| **Cómo funciona** | El modelo corre **en paralelo** con el humano; su salida **no se usa** para decidir | El modelo recibe una **fracción chica** del tráfico (p. ej. 5 %) y se va aumentando | Conviven la versión vieja (**blue**) y la nueva (**green**); el tráfico va a una u otra |
| **Para qué** | Verificar si funcionaría antes de dejarlo decidir | Primer paso en que el modelo **decide solo**, minimizando el impacto de un error | Comparar versiones y hacer **rollback** fácil |
| **Ejemplo** | Detección de piezas defectuosas | El canario que llevaban los mineros: moría primero si había gas | Reemplazar un modelo por otro |

> [!warning] Blue-green "de forma aleatoria"
> La slide 47 dice que los inputs se mandan a la versión vieja o la nueva **de forma aleatoria**. En la definición habitual ([Martin Fowler](https://www.martinfowler.com/bliki/BlueGreenDeployment.html)) el router manda **todo** el tráfico a una versión y en el deploy se **cambia de golpe** de blue a green; blue queda prendida para volver atrás. Repartir el tráfico al azar entre las dos se parece más a un canary o a un test A/B. En el curso de MLOps de Andrew Ng, en el que se basa esta parte, también se presenta como un cambio del router, que puede hacerse de a poco. Para el examen, quedate con lo central: **dos versiones vivas y rollback inmediato**.

### Grados de automatización

(slide 48)

![Grados de automatización](Attachments/ML-C12-grados-automatizacion.png)

1. **Humano solo** → 2. **Shadow mode** → 3. **AI assistance** (el modelo sugiere, el humano decide) → 4. **Partial automation** (decide el modelo si confía; si no, pasa al humano) → 5. **Full automation**.

El deploy **no es 0 o 1**, es gradual. Y **no hay que llegar siempre a full automation**: se puede quedar en un punto con **human in the loop** (3 o 4).

### La función predictor del TP3

(slides 49–50)

```python
def predictor(X):
    ...
    return y_pred
```

La función debe:
- **Recibir los datos** crudos.
- **Aplicar el preprocesamiento** (p. ej. escalar con la media y el desvío **de train**).
- **Contener el modelo ya entrenado.**
- **Producir las predicciones.**
- **Funcionar sola**, sin acceso al notebook.
- **No** usar labels, **no** reentrenar adentro, **no** usar variables globales del notebook.

En ML real, **entrenamiento e inferencia son etapas separadas**: se entrena una vez (o cada tanto) y se infiere de forma continua, sobre datos nuevos, en otro entorno. **Lo importante pasa fuera del notebook.**

> [!tip] Cómo se suele armar *(complemento)*
> Meter preprocesamiento y modelo en un `sklearn.pipeline.Pipeline`, entrenarlo, guardarlo con `joblib.dump` y que `predictor` haga `joblib.load(...)` y `pipe.predict(X)`. Así el escalado usa los parámetros de train y no hay variables globales.

---

## 7. Monitoreo y mantenimiento

### Qué métricas mirar

(slides 52–53)

Primero un **brainstorm**: ¿qué puede salir mal? ¿qué métrica lo detectaría? Son métricas muy específicas del problema. Está bien empezar con muchas e ir sacando las que no sirven.

| Tipo | Ejemplos |
|---|---|
| **Software** | Memoria, latencia, carga del servidor |
| **Input ($x$)** | Duración o volumen promedio del audio, brillo promedio de las imágenes, cantidad de missing values |
| **Output ($y$)** | Cuántas veces el modelo devuelve null; cuántas veces el usuario repite la búsqueda; cuántas veces deja de usar la voz y escribe la misma consulta |

### Umbrales y alarmas

(slide 54)

A algunas métricas no hace falta mirarlas todo el tiempo: alcanza con un **umbral** que avise si se cruza (superior, inferior o ambos). Ej.: "carga del servidor demasiado alta", "accuracy demasiado baja". Los umbrales pueden necesitar ajustes con el tiempo.

### Mantenimiento

(slide 55)

- **Manual:** un equipo de ML engineers reentrena el modelo para resolver el problema. **Es lo más común.**
- **Automático:** a partir del análisis de errores se automatiza el reentrenamiento contra las debilidades y los drifts, con alarmas para los casos graves.

### Sistemas en serie

(slide 56)

A veces hay dos modelos en cadena, como detector de voz → reconocimiento de habla, o:

clickstream → perfil de usuario → recomendador → recomendaciones

Si cambia el input del primero, hay un **efecto cascada** sobre los siguientes. Por eso hay que monitorear también las **métricas intermedias** entre sistemas.

### Velocidad de cambio

(slide 57)

- **Datos de usuarios:** suelen cambiar **lento** (son la suma de muchas decisiones individuales), salvo shocks como el COVID.
- **Datos de negocio (B2B):** pueden cambiar **de golpe**, porque una empresa decide cambiar de teléfono o de software.

### Reflexión final

(slide 58)

> [!quote] Construir un modelo no es lo mismo que crear un producto
> Los sistemas de IA funcionan cuando modelos, datos, infraestructura, deploy, monitoreo y trabajo humano se diseñan juntos.

---

## Preguntas de repaso

> [!question] ¿Qué diferencia hay entre Random Forest y Gradient Boosting en cómo se entrenan los árboles y qué error atacan?
> > [!success]- Respuesta
> > RF entrena árboles independientes (en paralelo) sobre muestras bootstrap y promedia: baja la **varianza**. GB los entrena en secuencia, cada uno sobre los residuos del ensemble anterior: baja el **sesgo**.

> [!question] Con pérdida cuadrática, ¿qué ajusta cada árbol nuevo de gradient boosting?
> > [!success]- Respuesta
> > Los residuos $y - F_{m-1}(x)$, que son el gradiente negativo de $\tfrac12 (y-F)^2$.

> [!question] Tu dataset tiene 500 filas. ¿LightGBM con parámetros por defecto es buena idea?
> > [!success]- Respuesta
> > Con cuidado: el crecimiento leaf-wise puede sobreajustar en datasets chicos. Hay que limitar `num_leaves`, `min_data_in_leaf` o la profundidad, o probar XGBoost / `HistGradientBoosting`.

> [!question] ¿Por qué el meta-modelo del stacking no se entrena con las predicciones de los modelos base sobre su propio train?
> > [!success]- Respuesta
> > Porque esas predicciones son demasiado buenas (el modelo ya vio esos datos). El meta-modelo aprendería a confiar de más y sobreajustaría. Se usan las predicciones out-of-fold del CV.

> [!question] Dos modelos con 90 % de accuracy y salidas con correlación 0.98. ¿Vale la pena apilarlos?
> > [!success]- Respuesta
> > Poco: cometen casi los mismos errores. Conviene combinar modelos buenos y **poco correlacionados**.

> [!question] Un detector de fraude empieza a marcar muchas compras legítimas cuando cambian los hábitos de compra. ¿Data drift o concept drift?
> > [!success]- Respuesta
> > Concept drift: cambió la relación entre el comportamiento ($x$) y que sea fraude ($y$). Hay que reentrenar con datos nuevos.

> [!question] Querés automatizar la inspección que hoy hace un operario. ¿Con qué tipo de deploy arrancás?
> > [!success]- Respuesta
> > Shadow mode: el modelo corre en paralelo y se comparan sus salidas con las del operario sin que decida nada. Si anda bien, se pasa a AI assistance o a canary.

> [!question] ¿Qué está mal en esta función? `def predictor(X): scaler.fit(X); return model.predict(scaler.transform(X))`
> > [!success]- Respuesta
> > Ajusta el escalador con los datos nuevos en vez de usar media y desvío de train, y usa `scaler` y `model` como variables globales del notebook. Tiene que cargar un pipeline ya entrenado y solo aplicar `transform` / `predict`.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Machine Learning)**

- [ML Clase 11 - Diagnóstico de ML](ML%20Clase%2011%20-%20Diagnóstico%20de%20ML.md) — Clase anterior: diagnóstico, validación avanzada, data-centric y data augmentation. El data drift y el concept drift se anuncian ahí
- [ML Clase 9 - Aprendizaje Basado en Instancias](ML%20Clase%209%20-%20Aprendizaje%20Basado%20en%20Instancias.md) — k-NN, KD-Trees, LSH y ANNOY en detalle
- [ML Clase 7 - Arboles de decision](ML%20Clase%207%20-%20Arboles%20de%20decision.md) — Árboles, bagging y Random Forest: la base de gradient boosting
- [ML Clase 6 - GDA y Naive Bayes](ML%20Clase%206%20-%20GDA%20y%20Naive%20Bayes.md) — LDA, uno de los modelos base del ejemplo de stacking
- [ML Clase 2 - Datos, variables, overfitting y métricas](ML%20Clase%202%20-%20Datos,%20variables,%20overfitting%20y%20métricas.md) — Data splits y leakage en el preprocesamiento

<!-- notas-relacionadas:fin -->
