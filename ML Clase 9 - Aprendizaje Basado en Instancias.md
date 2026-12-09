---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: "2026-09-30"
Materia: "[[Machine Learning.base|Machine Learning]]"
temas:
  - Aprendizaje basado en instancias
  - Instance-based vs model-based learning
  - Lazy learning (aprendizaje perezoso)
  - Métodos basados en vecinos
  - k-vecinos más cercanos (k-NN)
  - Métricas de distancia
  - Distancia euclídea
  - Distancia Manhattan
  - Similitud coseno
  - Codificación cíclica (seno y coseno)
  - Elección de k
  - Sesgo y varianza en k-NN
  - Escalado de features (min-max, z-score)
  - Weighted k-NN (ponderación por distancia)
  - Maldición de la dimensionalidad
  - Reducción de dimensionalidad
  - Approximate Nearest Neighbors (ANN)
  - KD-Trees
  - Backtracking en KD-Trees
  - Locality-Sensitive Hashing (LSH)
  - ANNOY (Spotify)
  - k-NN como regresor
  - Árbol de decisión como regresor
  - Random Forest como regresor
  - DT vs RF vs Extra Trees
---
# ML Clase 9 - Aprendizaje Basado en Instancias

[Machine Learning.base](Categories/Machine%20Learning.base)

> [!info] Fuentes y numeración
> Resumen de [Clase 9. Aprendizaje Basado en Instancias](_Material/machine_learining/teoricas/Clase%209.%20Aprendizaje%20Basado%20en%20Instancias.pdf) (72 slides, Carlos Bibián). "Slide N" es la página del PDF, que acá coincide con el número impreso.
> Varias slides (30, 35, 57) eran **animaciones**: en el PDF solo queda el primer cuadro (p. ej. solo $k=1$). Para esas partes hay figuras propias hechas con scikit-learn, marcadas *(figura propia)*.
> Lo que se dijo en clase sale del [note de Wispr Flow](https://notes.wisprflow.ai/shared/dXxMtP4z2THPJfgQxS2oT0GmhiYM8PPVDOaS7PwKCC8) (30/09/2026). Solo se pudo leer el **resumen** del note, no la transcripción. Los aportes van marcados como **En clase**.

> [!abstract] Resumen de la clase
> - **Aprendizaje basado en instancias**: no se construye un modelo explícito; se **guardan los datos** y todo el cómputo se hace al predecir (*lazy learning*). Supuesto de fondo: **continuidad local**: puntos cercanos se parecen.
> - **k-NN**: para un punto nuevo, se buscan los $k$ ejemplos de entrenamiento más cercanos y se vota (clasificación) o se promedia (regresión).
> - Las dos decisiones que definen el modelo son **la distancia** (euclídea, Manhattan, coseno… o mejor representación de los datos) y **$k$** (chico → baja sesgo / alta varianza; grande → al revés). Se elige con validación cruzada. **Hay que escalar** las features.
> - **Weighted k-NN**: cada vecino vota con peso $1/d$. Con un $k$ moderado (10–20) suele ser más estable que achicar $k$.
> - Limitaciones: **predicción cara** ($O(n\cdot p)$ por consulta) y **maldición de la dimensionalidad** (las distancias se parecen todas).
> - Soluciones: reducir dimensionalidad y **búsqueda aproximada (ANN)**: **KD-Trees** (cortes por la mediana + backtracking), **LSH** (hiperplanos aleatorios → buckets) y **ANNOY** (Spotify).
> - Como regresores: k-NN promedia las $y$ de los vecinos; un **árbol** predice la $y$ promedio de la hoja (función escalonada) y un **RF** promedia muchos árboles (más suave y robusto).

## Avisos y feedback del TP1 (en clase)

> [!todo] Logística
> - **TP2 ya disponible**: el primer grupo tiene que abrir la boleta; entrega en 1 o 2 semanas.
> - Un grupo de la fecha 2 pidió pasarse a la fecha 1 y hay otro grupo dispuesto a intercambiar.
> - Ya están subidas las clases grabadas, incluida la de Random Forests.
> - Para el TP2: **escalar/normalizar todas las variables** antes de k-NN y probar **varias métricas** y **valores impares de $k$** como hiperparámetros.
> - Usar la cross-validation de scikit-learn está bien, pero recomiendan **implementarla a mano al menos una vez**.

> [!tip] Feedback de las presentaciones del TP1
> - **Contar una historia** del proyecto, no recitar el enunciado paso a paso.
> - **Priorizar**: no gastar los 10 minutos en lo menos jugoso y quedarse sin tiempo para lo importante.
> - El **EDA tiene que llevar a decisiones y transformaciones**, no solo describir distribuciones curiosas.
> - Gráficos: **colores consistentes por clase**; no comparar solo medias sin contexto (mostrar la distribución); lo accesorio va al **anexo**.
>
> Ver [ML TP1 - Insurance](ML%20TP1%20-%20Insurance.md) y [ML TP1 - Preguntas de defensa](ML%20TP1%20-%20Preguntas%20de%20defensa.md).

## Recap de la clase anterior: árboles y Random Forest

La clase arranca repasando [Clase 7](ML%20Clase%207%20-%20Arboles%20de%20decision.md) (slides 3–6): un árbol predice recorriendo preguntas binarias $x_j < t$ hasta una hoja; los hiperparámetros (`max_depth`, `min_samples_split`, `min_samples_leaf`) se eligen con curvas de validación.

| | Decision Tree | Random Forest | Extra Trees |
|---|---|---|---|
| **Selección de feature** | Todas las features disponibles | Subconjunto aleatorio de features | Subconjunto aleatorio de features |
| **Selección de umbral** | Mejor umbral (óptimo) | Mejor umbral (óptimo) | **Un umbral aleatorio por cada feature** |
| **¿Qué optimiza?** | Mejor split global | Mejor split dentro de las features elegidas | Mejor split entre esos candidatos aleatorios |

![Random Forest vs árbol con los mismos datos](Attachments/ML-C9-rf-vs-arbol.png)

*Slide 6. Con solo dos features, el RF (acc. validación 0.89) no le saca ventaja al árbol podado (0.89): el sorteo de features en cada nodo tiene muy poco para elegir.*

> [!note] Por qué el RF no gana acá
> El truco del RF es **decorrelacionar** los árboles haciendo que cada nodo vea un subconjunto de features. Con $p=2$, `max_features` $=\sqrt{2}\approx 1$: cada nodo elige una de dos features al azar, y los árboles siguen siendo parecidos entre sí. El promedio reduce poca varianza.

---

## 1. Métodos basados en vecinos

**Idea:** estimar o clasificar un punto a partir de las **propiedades de los puntos cercanos** (slide 8).

Formalizado (slide 9): suponemos **continuidad local**. Instancias cercanas en el espacio de features deberían tener propiedades (clase, valor de $y$) similares. Si esto no se cumple, porque la clase cambia caóticamente de un punto a otro o porque "cercano" no significa nada en esas features, ningún método de vecinos va a funcionar.

**En clase:** como k-NN predice copiando a los vecinos, la **calidad de los datos importa mucho más** que en los modelos que aprenden una frontera. Un punto mal etiquetado o ruidoso afecta directamente a las predicciones de su zona. A cambio, puede capturar **fronteras arbitrariamente complejas** sin asumir gaussianidad (como GDA) ni separabilidad lineal (como regresión logística o SVM lineal).

### Lazy learning (aprendizaje perezoso)

(slides 10–11)

- **No construyen un modelo explícito** a partir de los datos.
- **Posponen todo el cómputo** al momento de la predicción.
- Ante un dato nuevo, **consultan el conjunto de entrenamiento** para encontrar las instancias cercanas e inferir el output.

Lo opuesto es *eager learning*: regresión logística, SVM, árboles o GDA "compilan" los datos en parámetros ($\beta$, vectores de soporte, cortes, $\mu$ y $\Sigma$) y después pueden tirar el dataset.

### Instance-based vs model-based

(slides 12–13)

| | Instance-Based Learning | Model-Based Learning |
|---|---|---|
| Idea | Literalmente "aprender de memoria" | A partir de los datos crea un modelo que los representa |
| Qué se usa para predecir | Los **datos**: cuál es y cómo es el dato más parecido | El **modelo**, para generalizar a datos nuevos |
| Qué hay que definir | **Cómo se mide la similitud** entre datos | **Cómo construir el modelo** a partir de los datos |
| Ejemplos | k-NN, weighted k-NN | Regresión lineal/logística, GDA, Naive Bayes, árboles, SVM |

**Implicaciones** (slide 14):

- Fase de entrenamiento **prácticamente inexistente**: "entrenar" = guardar los datos (y, como mucho, armar un índice).
- La **complejidad se traslada a la inferencia**.
- La calidad de la predicción **depende mucho de los datos** y de elegir bien hiperparámetros y métrica.

> [!question] Pregunta que había quedado de la Clase 1
> "¿KNN es instance-based y SVM model-based? ¿Hay algoritmos que combinen las dos?" (ver [Clase 1](ML%20Clase%201%20-%20Machine%20Learning%20Intro.md)).
> > [!success]- Respuesta
> > Sí: k-NN es el caso típico de instance-based y SVM es model-based. Pero SVM tiene algo de instancias: la función de decisión $f(x)=b_0+\sum_{i\in SV}\alpha_i K(x,x_i)$ **guarda los vectores de soporte** y compara el punto nuevo contra ellos con un kernel (una similitud). Es un modelo "entrenado" que igual predice comparando contra ejemplos guardados. Las redes RBF y los métodos de kernel en general están en ese punto intermedio. Ver [Clase 8](ML%20Clase%208%20-%20SVM.md).

---

## 2. k-vecinos más cercanos (k-NN)

(slides 16–18)

- Es el algoritmo más característico de la familia.
- Dada una instancia nueva, identifica los **$k$ vecinos más cercanos** en el train y le asigna la **clase más frecuente** entre ellos.
- $k$ es un **hiperparámetro**: cuántos vecinos mirar.
- Simple, pero **muy competitivo** y capaz de captar estructuras complejas (la frontera puede tener cualquier forma).

### Algoritmo

1. Calcular la **distancia** desde la nueva instancia $x$ a **cada** dato de entrenamiento $x_i$.
2. **Ordenar** por distancia y quedarse con los $k$ más cercanos: $N_k(x)$.
3. Asignar la **clase más frecuente** entre esos $k$ vecinos.

$$
\hat y(x)=\arg\max_{c}\sum_{i\in N_k(x)}\mathbb{1}[y_i=c]
$$

Los $k$ vecinos más cercanos son las $k$ instancias de entrenamiento con las **distancias más pequeñas** (slide 19).

> [!tip] Costo
> Entrenar: $O(1)$ (guardar). Predecir **un** punto por fuerza bruta: calcular $n$ distancias en $p$ dimensiones, $O(n\cdot p)$, más elegir los $k$ menores ($O(n)$ con selección parcial u $O(n\log n)$ ordenando todo). Para $m$ consultas: $O(m\cdot n\cdot p)$. Por eso más adelante aparecen los KD-Trees y ANN.

---

## 3. ¿Más cercanos según qué? Métricas de distancia

(slides 20–25)

Hay que definir una **métrica de distancia**. Esa métrica determina la **geometría del espacio** de features y, por lo tanto, **qué instancias se consideran vecinas**.

| Métrica | Fórmula | Cuándo usarla (slides 22–25) |
|---|---|---|
| **Euclídea** ($L_2$) | $d(x,y)=\sqrt{\sum_{i=1}^{n}(x_i-y_i)^2}$ | **Medidas físicas**: dimensiones con interpretación geométrica comparable |
| **Manhattan** ($L_1$) | $d(x,y)=\sum_{i=1}^{n}\lvert x_i-y_i\rvert$ | **Datos dispersos / conteos**: cuando interesa **acumular diferencias coordenada por coordenada** |
| **Similitud coseno** | $\cos(\theta)=\dfrac{x\cdot y}{\lVert x\rVert\,\lVert y\rVert}$ | **Embeddings**: importa más la **dirección** o el patrón del vector que su magnitud |

Las dos primeras son casos de la **distancia de Minkowski** $d_q(x,y)=\left(\sum_i\lvert x_i-y_i\rvert^q\right)^{1/q}$ con $q=2$ y $q=1$. Es lo que scikit-learn llama `metric="minkowski", p=q`. El default de `KNeighborsClassifier` es $p=2$, o sea euclídea.

![Distancias euclídea, Manhattan y coseno](Attachments/ML-C9-distancias.png)

*(figura propia)* Izquierda: el "círculo unidad" de cada distancia. Con $L_1$ es un rombo, así que cambia **quiénes quedan dentro de un radio**. Centro: el ejemplo del mapa de la slide 20 (ir en diagonal vs ir por cuadras). Derecha: $a$ y $b=3a$ tienen similitud coseno 1 aunque estén lejos en euclídea.

> [!warning] El coseno es una **similitud**, no una distancia
> Vale $1$ cuando los vectores apuntan igual y $-1$ cuando son opuestos: **más grande = más parecido**. Para usarlo en k-NN se toma la *distancia coseno* $1-\cos\theta$. (La slide pone las tres en la misma fila como "distancias".)
> Si los vectores están normalizados ($\lVert x\rVert=\lVert y\rVert=1$), $\lVert x-y\rVert_2^2=2-2\cos\theta$: euclídea y coseno ordenan igual a los vecinos.

### Elegir la distancia o cambiar la representación

(slides 26–27)

- La métrica puede tratarse como **un hiperparámetro más** y elegirse por validación cruzada.
- También podemos **transformar el espacio de features** para que la euclídea sea más informativa.
- Ejemplo: una variable **cíclica** como "día del año" se codifica con **seno y coseno**. Así, valores cercanos en el ciclo quedan cercanos en euclídea.

$$
x_{\sin}=\sin\!\left(\frac{2\pi\,\text{día}}{365}\right),\qquad
x_{\cos}=\cos\!\left(\frac{2\pi\,\text{día}}{365}\right)
$$

![Codificación cíclica del día del año](Attachments/ML-C9-codificacion-ciclica.png)

*(figura propia)* Con el número crudo, el día 2 (2 de enero) y el 364 (30 de diciembre) están a 362 de distancia. En el círculo están a $0.052$, prácticamente vecinos. El día 180, que sí está lejos, queda en el lado opuesto (distancia $\approx 2$, el diámetro).

**En clase:** antes de cambiar la métrica, conviene **transformar la variable problemática**. El profe quedó en compartir la fórmula de la codificación cíclica; es la de arriba (con $365$ o $366$ según el año, o el período que corresponda: 24 para horas, 7 para días de la semana, 12 para meses).

> [!tip] La moraleja de la slide 27
> "A veces no necesitamos cambiar la distancia: necesitamos una **mejor representación** de los datos." Hacen falta **las dos** coordenadas: con solo el seno, el día 60 (1 de marzo) y el 122 (2 de mayo) dan casi lo mismo ($0.859$ y $0.863$) y quedarían como vecinos. El coseno es lo que los distingue.

---

## 4. Elección de $k$

(slides 28–31)

Es el **principal hiperparámetro** de k-NN.

| $k$ | Sesgo | Varianza | Qué pasa |
|---|---|---|---|
| **Chico** (p. ej. $k=1$) | Bajo | **Alta** | Frontera muy local, "islas" alrededor de puntos sueltos → **sobreajuste** |
| **Grande** | **Alto** | Baja | Más estable, pero pierde **sensibilidad a estructuras locales** → subajuste |
| $k=n$ | Máximo | Nula | Predice siempre la clase mayoritaria del dataset |

![Frontera de k-NN según k](Attachments/ML-C9-k-fronteras.png)

*(figura propia; la slide 30 era una animación con el mismo experimento y en el PDF solo quedó $k=1$.)* Fila de arriba, voto uniforme: con $k=1$ la accuracy de train es $1.00$ (cada punto es su propio vecino) y aparecen islas; al subir $k$ la frontera se suaviza. La fila de abajo se explica en la sección 6 (weighted k-NN).

**En clase:** "un $k$ pequeño **abraza los puntos**" (overfitting); un $k$ grande suaviza pero **sesga hacia las clases mayoritarias**.

**Cómo elegirlo:** igual que cualquier hiperparámetro, con **validación cruzada** (ver [Clase 2](ML%20Clase%202%20-%20Datos,%20variables,%20overfitting%20y%20métricas.md) y [Clase 7](ML%20Clase%207%20-%20Arboles%20de%20decision.md#Ajuste%20de%20hiperparametro)).

Consideraciones adicionales (slide 31):

- **Clases desbalanceadas:** un $k$ alto puede favorecer sistemáticamente a la **clase mayoritaria**. En el límite $k=n$, siempre gana la mayoritaria.
- **Alta dimensionalidad:** la noción de vecindad **pierde fuerza** (ver sección 7). Conviene ajustar $k$ junto con reducción de dimensionalidad.
- **$k$ impar** para reducir empates. En binario, un $k$ impar **garantiza** que no haya empate de votos. En multiclase, evitar múltiplos del número de clases ayuda, pero **no garantiza** nada. Por ejemplo, con 3 clases y $k=5$ puede salir 2–2–1.

> [!note] ¿Y qué hace scikit-learn con un empate?
> Con voto uniforme, `KNeighborsClassifier` se queda con la **primera clase en orden** entre las empatadas (por el `argmax`). Es arbitrario. Por eso conviene evitar los empates desde el diseño, o ponderar por distancia (un empate exacto de pesos es mucho menos probable).

---

## 5. Escalado: obligatorio en k-NN

(slide 32)

k-NN se basa en distancias, así que es **fundamental** que las features estén en **escalas comparables**. Si no, las de mayor magnitud **dominan la distancia** y tienen una influencia desproporcionada en la predicción.

| Normalización Min-Max | Estandarización (z-score) |
|---|---|
| $x'=\dfrac{x-\min(x)}{\max(x)-\min(x)}\in[0,1]$ | $x'=\dfrac{x-\bar x}{s_x}$ (media 0, desvío 1) |

> [!example] Ejemplo numérico
> Consulta: edad 30, sueldo \$50 000. Candidatos: $P_1=(31,\ 58\,000)$ y $P_2=(60,\ 50\,500)$.
> - **Sin escalar:** $d(q,P_1)=\sqrt{1^2+8000^2}\approx 8000$ y $d(q,P_2)=\sqrt{30^2+500^2}\approx 501$. El "vecino" es la persona de **60 años**, porque el sueldo aplasta a la edad.
> - **Estandarizando** (desvío de edad 10, de sueldo 10 000): $P_1\to(0.1,\ 0.8)$, $d\approx 0.81$; $P_2\to(3,\ 0.05)$, $d\approx 3.0$. Ahora el vecino es el de 31 años.

Como en todo preprocesamiento, los parámetros del escalado (min/max o media/desvío) se ajustan **solo con train** y se aplican a validación y test. En validación cruzada, dentro de cada fold: si no, hay *data leakage*. Detalle en [Clase 3 - Escalado de variables](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md#Escalado%20de%20variables).

---

## 6. Weighted k-NN (ponderación por distancia)

(slides 34–36)

- El k-NN convencional da **la misma importancia a todos** los vecinos dentro de los $k$, estén a la distancia que estén.
- **Ponderación por distancia:** al contar la clase más presente, cada vecino pesa **la inversa de su distancia** al punto.

$$
w_i=\frac{1}{d(x,x_i)},\qquad
\hat y(x)=\arg\max_{c}\sum_{i\in N_k(x)}w_i\,\mathbb{1}[y_i=c]
$$

> [!example] Ejemplo resuelto (verificado con `KNeighborsClassifier`)
> Consulta $x=(0,0)$. Train: $A$ en $(1,0)$, $B$ en $(0,2)$, $B$ en $(-2.5,0)$, y tres puntos más lejos: $A$ en $(2,-3)$, $A$ en $(3,3)$, $B$ en $(-3,-3)$.
> Distancias a los 3 más cercanos: $1$ (A), $2$ (B), $2.5$ (B).
>
> | $k=3$ | Votos A | Votos B | Predicción |
> |---|---|---|---|
> | Uniforme | $1$ | $2$ | **B** ($P=0.67$) |
> | Ponderado $1/d$ | $1/1=1$ | $1/2+1/2.5=0.9$ | **A** ($P=1/1.9=0.53$) |
>
> El vecino más cercano, que está a la mitad de distancia, pesa más que los otros dos juntos y da vuelta el resultado.

> [!warning] El caso $d=0$
> Si el punto a predecir **coincide** con un punto de train, $1/d=\infty$. scikit-learn lo resuelve así: si algún vecino está a distancia 0, **esos vecinos pesan 1 y todos los demás 0** (se copia su etiqueta).
> Consecuencia, visible en la fila de abajo de la [figura de fronteras](Attachments/ML-C9-k-fronteras.png): con `weights="distance"`, la **accuracy de train es 1.00 para cualquier $k$**. Cada punto de train se predice a sí mismo. **La accuracy de train no sirve para elegir $k$ en weighted k-NN**: hay que mirar validación.

### ¿Achicar $k$ o ponderar?

(slide 36) Las dos cosas dan **más importancia a los vecinos más cercanos**, pero **no son equivalentes**:

- Un $k$ **muy pequeño** es más **inestable**: un solo outlier o punto ruidoso decide la predicción.
- Un $k$ **moderado (10–20) combinado con ponderación** suele ser más **estable y robusto**: los cercanos pesan más, pero hay suficientes votos para amortiguar el ruido.

Esta combinación es especialmente útil en:

- regiones de **alta variabilidad**, como cerca de las **fronteras de decisión**;
- espacios con **densidad heterogénea** (zonas con muchos puntos y zonas con pocos, donde un $k$ fijo abarca radios muy distintos);
- **datos ruidosos**.

---

## 7. Limitaciones

(slides 37–39)

**1. Costo computacional elevado, sobre todo al predecir.** Para clasificar un punto nuevo, k-NN calcula la distancia a **todos** los puntos del train. Con millones de puntos y muchas consultas por segundo, no escala.

**2. Las distancias pierden capacidad discriminativa en alta dimensión.**

- Al aumentar el número de dimensiones, las distancias entre puntos tienden a **parecerse todas**, y la noción de "vecino cercano" pierde significado.
- Además, **todas** las features contribuyen a la distancia, incluso las poco informativas. Cada feature irrelevante suma ruido a todas las distancias.
- Esto afecta **menos a los árboles**, porque cada split evalúa **una sola feature** a la vez y las irrelevantes simplemente no se eligen.

![Concentración de distancias al subir la dimensión](Attachments/ML-C9-maldicion-dimensionalidad.png)

*(figura propia)* 1000 puntos uniformes en $[0,1]^D$ y 50 consultas. En $D=2$ el más lejano está ~95 veces más lejos que el más cercano; en $D=100$, solo 1.45 veces ($d_{\min}/d_{\max}\approx 0.69$); en $D=1000$, $d_{\min}/d_{\max}\approx 0.89$. "El más cercano" y "uno cualquiera" están casi a la misma distancia.

Es la [maldición de la dimensionalidad de la Clase 3](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md#La%20maldición%20de%20la%20dimensionalidad) vista desde k-NN.

> [!note] Detalle de la slide 38
> La slide 38 mezcla los dos problemas: numera "1-" el costo y pega abajo el de dimensionalidad sin número. La 39 lo repite como "2-". Son **dos** limitaciones distintas: una de **eficiencia** y otra de **calidad** de la predicción.

---

## 8. Soluciones de eficiencia

(slides 40–61)

### 8.1 Reducción de dimensionalidad

(slide 42) Reducir dimensiones baja el costo **y** hace más informativa la distancia. Como en la [Clase 3](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md):

- estudiar la **separabilidad entre clases** que aporta cada feature y quedarse con las mejores;
- evaluar la **correlación entre features** (las redundantes suman dos veces la misma diferencia a la distancia);
- **PCA** o **autoencoders** para proyectar a un espacio nuevo de menos dimensiones.

### 8.2 Approximate Nearest Neighbors (ANN)

(slides 43–44)

- La familia más usada para buscar vecinos eficientemente.
- Encuentra vecinos **aproximados**, no exactos, pero **mucho más rápido**, sobre todo en alta dimensión o con grandes volúmenes de datos.

Funcionamiento general:

1. **Preprocesa** los datos y arma una estructura que **divide el espacio en subespacios**. Este es el "entrenamiento" que k-NN puro no tenía.
2. Calcula distancias **solo contra los puntos del mismo subespacio** que la consulta.

**Sacrifica un poco de precisión en los vecinos a cambio de muchísima velocidad.**

### 8.3 KD-Trees

(slides 45–50)

- Divide el espacio de features con un árbol binario.
- En cada nodo parte el subespacio en 2 según el **valor mediano de una dimensión**. La dimensión **va rotando** de nivel en nivel ($x_1$, $x_2$, $x_1$, …).
- Resultado: el espacio queda dividido en **regiones rectangulares** con pocos puntos cada una.

![KD-Tree dividiendo el espacio](Attachments/ML-C9-kdtree.png)

*Slide 48: primer corte por la mediana de $b$ (vertical) y después uno por la mediana de $a$ en cada mitad (horizontales).*

> [!warning] "Utiliza árboles de decisión (DT)" (slides 45–50)
> La estructura se parece a un árbol de decisión (cortes binarios perpendiculares a los ejes), pero **no es un DT de la Clase 7**:
>
> | | Árbol de decisión (Clase 7) | KD-Tree |
> |---|---|---|
> | Usa las etiquetas $y$ | Sí (minimiza impureza) | **No** (solo mira las $x$) |
> | Criterio de corte | Mejor umbral por Gini/entropía, en la mejor feature | **Mediana**, en una dimensión que **rota** |
> | Para qué sirve | Predecir | **Indexar** para buscar vecinos rápido |
>
> Es un índice espacial, como un BST pero en $k$ dimensiones (el nombre viene de *k-dimensional tree*).

**¿Cuándo funciona mal esta división?** (slides 49–50) **Cuando la consulta está muy cerca de un corte.** Su vecino verdadero puede estar del otro lado, en otra hoja. Por eso hace falta el backtracking.

#### KD-Tree + k-NN: búsqueda con backtracking

(slide 51)

1. Dividir el espacio con el árbol (una vez, al "entrenar").
2. Para evaluar un punto, **bajar por el árbol** hasta la hoja que lo contiene.
3. Calcular distancias **en esa hoja**; sea $d$ la distancia al mejor vecino encontrado.
4. **Backtracking:**
   1. Subir por el árbol, evaluando en cada nodo si la **distancia del punto al corte** es menor que $d$.
   2. Si es menor, la bola de radio $d$ **cruza** el corte y puede haber un vecino mejor del otro lado: bajar por esa rama y calcular distancias en las hojas cercanas.
5. Con todos esos candidatos, quedarse con los más cercanos.

![Backtracking en un KD-Tree](Attachments/ML-C9-kdtree-backtracking.png)

*(figura propia)* La consulta (estrella) cae en la hoja de arriba a la izquierda, cuyo mejor candidato está a $d=1.67$. Pero la consulta está a solo $0.29$ del corte vertical: la bola de radio $d$ lo cruza, se revisa la rama derecha y aparece el vecino real a $d=1.35$. Si la distancia al corte hubiera sido mayor que $d$, toda esa rama se **poda** sin calcular nada.

> [!tip] Exacto vs aproximado
> Con backtracking completo, el KD-Tree devuelve el vecino **exacto**; solo ahorra cálculos. Es lo que hace `algorithm="kd_tree"` en scikit-learn. Se vuelve aproximado si se **limita** el backtracking (p. ej. revisar solo algunas hojas vecinas).
> En dimensión baja, cada consulta cuesta del orden de $O(\log n)$ en lugar de $O(n)$. En dimensión alta la bola de radio $d$ cruza casi todos los cortes, se termina revisando casi todo y la ventaja desaparece: la slide 67 (sección 10) habla de más de 20 dimensiones.

### 8.4 Locality-Sensitive Hashing (LSH)

(slides 52–60)

*Hashing: "picar / dividir en trozos".* LSH busca una división (hash) del espacio **donde la cercanía se mantenga**: puntos cercanos deberían caer en el mismo trozo (*bucket*).

**Pasos:**

1. Generar **$k$ hiperplanos aleatorios** y ver de **qué lado** de cada uno está cada punto. Eso da un **vector hash** de $k$ bits por punto, p. ej. $h(x)=(1,0,0,0,1,0)$:
   $$
   h_j(x)=\mathbb{1}[\,w_j\cdot x>0\,],\qquad w_j\ \text{aleatorio},\quad j=1,\dots,k
   $$
2. Para clasificar un punto, calcular a qué **bucket** pertenece: los puntos que **comparten el mismo $h(x)$**.
   - Se pueden crear **varios $h(x)$** con distintos grupos de hiperplanos aleatorios ($L$ tablas). Se buscan los buckets del punto en cada espacio hash y se **marcan los puntos que coinciden en el mismo bucket al menos una vez**.
3. Sobre esos candidatos, calcular la distancia **en el espacio original de features, no en el hash**, y aplicar k-NN.

![LSH con 3 hiperplanos aleatorios](Attachments/ML-C9-lsh-buckets.png)

*(figura propia; la slide 57 era una animación y solo quedó el primer hiperplano.)* Tres hiperplanos por el origen parten el plano en 6 regiones. La consulta tiene hash $(1,1,0)$ y solo se calculan distancias contra los 8 puntos naranjas de su bucket, no contra los 60.

> [!note] Por qué "preserva la cercanía" *(complemento)*
> Para hiperplanos aleatorios por el origen, la probabilidad de que dos vectores caigan del mismo lado de **un** hiperplano es
> $$
> P\big[h_j(x)=h_j(y)\big]=1-\frac{\theta(x,y)}{\pi},
> $$
> donde $\theta$ es el ángulo entre ellos (Charikar, 2002). Lo verifiqué por simulación: con $\theta=60^\circ$ da $0.664$ contra $2/3$ teórico. Cuanto más cercanos (en ángulo), más probable que compartan cada bit. Con $k$ bits, la probabilidad de compartir **todo** el hash es $\left(1-\theta/\pi\right)^k$.
> Por eso este LSH aproxima la **similitud coseno**, y funciona bien con datos centrados o embeddings.

#### Los 3 hiperparámetros de LSH

(slides 58–60)

| Hiperparámetro | Si lo aumento… |
|---|---|
| **$k$**: número de hiperplanos por hash (longitud del vector hash) | Buckets **más chicos** → **más rápido** pero **menos preciso** (es más fácil que un vecino verdadero quede en otro bucket) |
| **$L$**: cantidad de hashes distintos (grupos de $k$ hiperplanos, "cantidad de buckets" en la slide) | **Menos riesgo** de perder los mejores vecinos, pero **más costo** computacional |
| **Número de vecinos** (el $k$ del k-NN de siempre) | Lo de la sección 4 |

> [!warning] Dos $k$ distintos
> En las slides de LSH, "$k$" es el **número de hiperplanos**, y el número de vecinos también se llama $k$. Son independientes.

Con la fórmula de arriba se ve el trade-off: la probabilidad de que un vecino a ángulo $\theta$ aparezca en **al menos una** de las $L$ tablas es $1-\left[1-(1-\theta/\pi)^k\right]^L$. Subir $k$ la baja (buckets finos) y subir $L$ la recupera (más tablas).

### 8.5 Caso real: ANNOY (Spotify)

(slide 61) *Approximate Nearest Neighbors Oh Yeah.* Se creó para **recomendar canciones similares** entre millones de canciones, a millones de usuarios y **en tiempo real**. Implicaciones:

- **Miles de búsquedas por segundo.**
- Construcción del índice **razonablemente rápida**, porque se actualiza seguido.
- Poder incorporar ítems nuevos **sin rehacer todo**.

**En clase:** Spotify aplica Annoy sobre un **clustering de usuarios tipo**, no sobre cada usuario suelto. El profe remarcó que lo que más diferencia hace en estos sistemas es la **ingeniería de características**, o sea cómo se representa cada canción o usuario como vector, más que el algoritmo de búsqueda.

*Complemento, según el [README de Annoy](https://github.com/spotify/annoy):* construye un **bosque de árboles de proyecciones aleatorias**. En cada nodo elige dos puntos al azar y corta por el **hiperplano equidistante** entre ellos. Es una mezcla de las dos ideas anteriores: árbol como el KD-Tree, pero con cortes aleatorios oblicuos como LSH. Tiene dos parámetros: `n_trees` (más árboles, más precisión, índice más grande) y `search_k` (más nodos revisados, más precisión, búsqueda más lenta).

> [!warning] El tercer punto de la slide vs la librería
> El README de Annoy dice que **después de `build` no se pueden agregar ítems**: el índice es estático, de solo lectura y mapeado en memoria (varios procesos pueden compartirlo). En la práctica, "indexar nuevos ítems" se resuelve **reconstruyendo** el índice periódicamente, y por eso importa que la construcción sea rápida (punto 2). Leer el punto 3 como un **requisito del problema**, no como algo que Annoy haga incrementalmente.

> [!note] Ball Trees
> El separador de la slide 41 anuncia "ANN, Ball Trees y ANNOY", pero no hay ninguna slide de Ball Trees. *(Complemento:* es la variante del KD-Tree que agrupa puntos en **hiperesferas** anidadas en vez de rectángulos. Suele andar mejor que el KD-Tree en dimensiones más altas y admite más métricas. Es la otra opción de `algorithm` en scikit-learn: `"ball_tree"`.*)*

---

## 9. Comparación: métodos de búsqueda de vecinos

| | Fuerza bruta | KD-Tree | LSH | ANNOY |
|---|---|---|---|---|
| Resultado | Exacto | Exacto (con backtracking completo) | Aproximado | Aproximado |
| "Entrenamiento" | Nada | Construir árbol (medianas) | Sortear hiperplanos y armar tablas | Construir bosque de árboles aleatorios |
| Cómo parte el espacio | — | Cortes por la mediana, ejes que rotan | Hiperplanos aleatorios (buckets) | Hiperplanos entre pares de puntos al azar |
| Anda bien en | $n$ chico | Dimensión baja (< ~20) | Alta dimensión, similitud coseno | Muchísimos ítems, consultas en tiempo real |
| Hiperparámetros | — | Tamaño de hoja | $k$ hiperplanos, $L$ tablas | `n_trees`, `search_k` |

---

## 10. k-NN como regresor

(slides 63–67)

- **Clasificador:** clase más votada entre los $k$ vecinos.
- **Regresor:** promedio de las $y$ de los $k$ vecinos.

$$
\hat y(x)=\frac{1}{k}\sum_{i\in N_k(x)}y_i
$$

- **Weighted k-NN regresor:** promedio ponderado por la inversa de la distancia.

$$
\hat y(x)=\frac{\sum_{i\in N_k(x)}\frac{1}{d(x,x_i)}\,y_i}{\sum_{i\in N_k(x)}\frac{1}{d(x,x_i)}}
$$

> [!example] Mismo ejemplo de la sección 6, ahora con $y$ numérica
> Vecinos de $x=(0,0)$ a distancias $1$, $2$ y $2.5$, con $y=10$, $20$ y $30$.
> - Uniforme: $\hat y=(10+20+30)/3=20$.
> - Ponderado: $\hat y=\dfrac{10/1+20/2+30/2.5}{1+0.5+0.4}=\dfrac{32}{1.9}\approx 16.84$, más cerca del vecino más próximo. Coincide con `KNeighborsRegressor(3, weights="distance")`.

![k-NN regresor con k=3 y k=10](Attachments/ML-C9-knn-regresor-k.png)

*Slide 65.* La predicción es una **función escalonada**: solo cambia cuando cambia el conjunto de vecinos.

- Un **$k$ alto** da una regresión **más suave** pero **atenúa los máximos**. El pico cerca de $x\approx1.3$ llega a ~0.87 con $k=3$ y a ~0.75 con $k=10$, porque promedia con puntos más bajos.
- Igual que en clasificación, un **$k$ chico** tiende al **overfitting**.

![k-NN vs weighted k-NN como regresor](Attachments/ML-C9-knn-vs-weighted-regresion.png)

*Slide 66.* Con la misma $k=10$, el weighted k-NN sigue mucho más los datos. Pasa **exactamente por cada punto de train** (por la regla de $d=0$), y por eso el pico espurio en $x\approx 2.3$ sigue al outlier. También se ve un efecto de borde: en $x<0.5$ el k-NN uniforme queda plano en ~0.5, porque los 10 vecinos de cualquier punto de esa zona son los mismos.

Características (slide 66):

- **Modelo no paramétrico**: no asume ninguna forma de la función.
- **No aprende una función global**; cada predicción es local.
- **Muy sensible a escala y ruido.**
- Puede modelar relaciones **muy complejas**.
- Igual que en clasificación: **muy costoso** y **escala mal** con datasets grandes y muchas features.

**Eficiencia** (slide 67):

- Se pueden usar **KD-Trees**, pero con muchas dimensiones (**> 20**) no son tan efectivos, porque las distancias son cada vez menos informativas.
- Se puede usar **ANN**, pero la **regresión se ve más afectada** que la clasificación. En clasificación, si un vecino aproximado reemplaza a uno exacto pero es de la misma clase, el voto no cambia. En regresión, cualquier vecino distinto cambia el promedio.

---

## 11. Árbol de decisión (y RF) como regresor

(slides 69–72)

El árbol divide el espacio en hojas igual que en clasificación. La predicción para un $x$ es la **$y$ promedio de los datos de entrenamiento de esa hoja**:

$$
\hat y(x)=\frac{1}{\lvert R_m\rvert}\sum_{x_i\in R_m}y_i,\qquad x\in R_m
$$

*Complemento:* en regresión el criterio de corte ya no es Gini ni entropía, sino la **reducción del error cuadrático** (varianza) de $y$ en los hijos. En scikit-learn es `criterion="squared_error"` de `DecisionTreeRegressor`. El promedio de la hoja es justamente la constante que minimiza ese error.

![Árbol regresor con max_depth=2](Attachments/ML-C9-dt-regresor-splits.png)

*Slides 69–70.* Con `max_depth=2` hay 3 cortes ($x=2.48$, $3.27$ y $3.78$) y 4 hojas, así que la predicción son 4 escalones.

- **`max_depth`** permite más divisiones del espacio de features. La salida se vuelve **más ruidosa y sensible a los datos**.

![Árbol regresor max_depth=2 vs 5](Attachments/ML-C9-dt-regresor-profundidad.png)

*Slide 71.* Con `max_depth=5` hay hasta 32 hojas y la escalera sigue cada grupito de puntos.

| | DT regresor (slide 71) | RF regresor (slide 72) |
|---|---|---|
| Geometrías complejas | Puede capturarlas | Puede capturarlas |
| Interpretabilidad | **Muy** interpretable | **Menos** interpretable |
| Overfitting | **Propenso** | **Menos** propenso |
| Estabilidad | **Inestable** | **Robusto** |

![Regresión: árbol vs Random Forest](Attachments/ML-C9-dt-vs-rf-regresion.png)

*Slide 72.* El RF **promedia** las escaleras de muchos árboles entrenados con bootstrap. Los escalones se vuelven más finos y la curva menos sensible a cada punto. Es el mismo argumento de reducción de varianza de [Random Forest en la Clase 7](ML%20Clase%207%20-%20Arboles%20de%20decision.md#Random%20Forest).

> [!warning] Ni k-NN ni árboles extrapolan
> Ambos predicen **promedios de $y$ de train**, así que la predicción nunca sale del rango $[\min y_{\text{train}},\ \max y_{\text{train}}]$. Fuera del rango de $x$ visto, la predicción queda **plana** (el último escalón o los últimos $k$ vecinos). Una regresión lineal sí extrapola una tendencia. Es algo a tener en cuenta si el test puede caer fuera del rango de train.

---

## 12. Comparación: k-NN vs árbol vs RF

| | k-NN | Árbol de decisión | Random Forest |
|---|---|---|---|
| Tipo | Instance-based (lazy) | Model-based | Model-based (ensemble) |
| Entrenar | Casi gratis | Rápido | Más caro (muchos árboles) |
| Predecir | **Caro** ($O(n\cdot p)$ sin índice) | Muy rápido (profundidad) | Rápido (profundidad × árboles) |
| Necesita escalado | **Sí** | No | No |
| Features irrelevantes | Lo afectan mucho (entran a la distancia) | Poco (no las elige) | Poco |
| Forma de la frontera | Cualquiera, suave según $k$ | Rectángulos (cortes perpendiculares) | Rectángulos promediados |
| Hiperparámetro principal | $k$, distancia, pesos | `max_depth`, `min_samples_*` | + `n_estimators`, `max_features` |
| Regresión | Promedio de vecinos (escalones) | Promedio de la hoja (escalones) | Promedio de árboles |

---

## Preguntas de repaso

> [!question] ¿Por qué se dice que k-NN "no entrena"?
> > [!success]- Respuesta
> > Porque no estima parámetros: solo guarda el dataset. Todo el trabajo (calcular distancias, ordenar, votar) se hace al predecir. Es *lazy learning*. Con ANN sí aparece una etapa previa (armar el índice), pero sigue sin ser un modelo de la función.

> [!question] Con $k=1$, ¿cuánto da la accuracy de train? ¿Sirve para algo?
> > [!success]- Respuesta
> > $1.00$ (salvo que haya puntos duplicados con etiquetas distintas): cada punto es su propio vecino más cercano. No dice nada sobre generalización. Con `weights="distance"` pasa lo mismo para **cualquier** $k$. Hay que mirar validación.

> [!question] ¿Qué efecto tiene subir $k$ en sesgo y varianza?
> > [!success]- Respuesta
> > Sube el sesgo (se promedia sobre una región más grande y se pierden detalles locales) y baja la varianza (la predicción depende menos de puntos individuales). Con $k=n$ se predice siempre la clase mayoritaria.

> [!question] Tengo una feature en metros y otra en milímetros. ¿Qué pasa si no escalo?
> > [!success]- Respuesta
> > La de milímetros tiene números 1000 veces más grandes y domina la distancia: los "vecinos" se eligen casi solo por esa feature. Hay que escalar (min-max o z-score), ajustando el escalador solo con train.

> [!question] ¿Por qué un $k$ impar evita empates en binario pero no en multiclase?
> > [!success]- Respuesta
> > Con 2 clases y $k$ impar, los votos no pueden repartirse en partes iguales. Con 3 clases y $k=5$ puede salir 2–2–1: hay empate igual.

> [!question] ¿Cuándo tiene que hacer backtracking un KD-Tree?
> > [!success]- Respuesta
> > Cuando la distancia de la consulta a algún corte es **menor** que la distancia $d$ al mejor candidato encontrado: la bola de radio $d$ cruza al otro lado y puede haber un vecino más cercano en esa rama. Si es mayor, esa rama se descarta entera.

> [!question] En LSH, ¿qué pasa si aumento el número de hiperplanos? ¿Y el número de tablas?
> > [!success]- Respuesta
> > Más hiperplanos ($k$) → hash más largo → buckets más chicos → menos candidatos → más rápido pero más riesgo de perder vecinos verdaderos. Más tablas ($L$) → más oportunidades de coincidir → menos riesgo de perder vecinos pero más costo.

> [!question] ¿Por qué la distancia final en LSH se calcula en el espacio original y no en el hash?
> > [!success]- Respuesta
> > Porque el hash es una aproximación muy gruesa (unos pocos bits). Solo sirve para **filtrar candidatos**. Para ordenarlos por cercanía real hay que usar la distancia en las features originales.

> [!question] ¿Por qué la maldición de la dimensionalidad afecta más a k-NN que a un árbol?
> > [!success]- Respuesta
> > En k-NN todas las features entran a la distancia, incluso las irrelevantes, y en alta dimensión las distancias se concentran. El árbol evalúa una feature por split y elige las informativas: las irrelevantes casi no se usan.

> [!question] ¿Por qué ANN perjudica más a la regresión que a la clasificación?
> > [!success]- Respuesta
> > En clasificación, un vecino aproximado de la misma clase no cambia el voto. En regresión, cualquier vecino distinto cambia el promedio de $y$.

> [!question] Un árbol regresor con `max_depth=3`, ¿cuántos valores distintos puede predecir como máximo?
> > [!success]- Respuesta
> > $2^3=8$, uno por hoja: el promedio de $y$ en cada hoja. Por eso la predicción es escalonada.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Machine Learning)**

- [ML Clase 11 - Diagnóstico de ML](ML%20Clase%2011%20-%20Diagnóstico%20de%20ML.md) — Siguiente teórica: diagnóstico de under/overfitting, validación cruzada avanzada y data augmentation
- [ML Clase 8 - SVM](ML%20Clase%208%20-%20SVM.md) — Clase pasada: SVM. Esta clase continúa con aprendizaje basado en instancias.
- [ML Clase 7 - Arboles de decision](ML%20Clase%207%20-%20Arboles%20de%20decision.md) — el recap de esta clase y la base del árbol/RF regresor. El KD-Tree reusa la idea de cortes perpendiculares a los ejes, pero sin etiquetas. El **blending RF + KNN** de esa clase combina lo global del RF con lo local del k-NN
- [ML Clase 3 - EDA, Feature selection, Regularización y Métricas](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md) — **escalado** (min-max, z-score), **maldición de la dimensionalidad** y selección de features: las tres cosas que k-NN necesita para funcionar
- [ML Clase 2 - Datos, variables, overfitting y métricas](ML%20Clase%202%20-%20Datos,%20variables,%20overfitting%20y%20métricas.md) — overfitting y k-fold para elegir $k$. Ahí también aparece la **imputación con KNN** (rellenar un faltante con los vecinos) y su riesgo de leakage
- [ML Clase 6 - GDA y Naive Bayes](ML%20Clase%206%20-%20GDA%20y%20Naive%20Bayes.md) — el extremo opuesto: modelo paramétrico que resume cada clase en $\mu$ y $\Sigma$, contra k-NN que no asume ninguna distribución y guarda todos los datos
- [ML Clase 1 - Machine Learning Intro](ML%20Clase%201%20-%20Machine%20Learning%20Intro.md) — ahí quedó planteada la pregunta instance-based vs model-based (resuelta en la sección 1)
- [Terminologia ML](Terminologia%20ML.md) — k-NN casi no tiene **parámetros** (los datos son el modelo); $k$, la métrica y los pesos son **hiperparámetros**

**Otras materias**

- **Data Structures and Algorithms** — [EDA - Árboles](EDA%20-%20Árboles.md) — Retoma árboles binarios de búsqueda al introducir KD-Trees y búsqueda por coordenadas.

- **MNA** — [Resumen MNA](Resumen%20MNA.md) — Retoma normas y producto interno para definir distancias y similitud coseno.

<!-- notas-relacionadas:fin -->
