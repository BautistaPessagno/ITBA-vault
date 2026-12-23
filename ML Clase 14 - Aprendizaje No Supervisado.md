---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: "2026-11-05"
FechaClase: "2026-11-04"
Materia: "[[Machine Learning.base|Machine Learning]]"
temas:
  - Aprendizaje no supervisado
  - Clustering (partición vs jerárquico, prototipos)
  - K-means (K-medias)
  - WSS / inercia
  - Inicialización y mínimos locales (k-means++, farthest point)
  - Método del codo
  - Coeficiente de silhouette
  - Compresión de imágenes con K-means
  - DBSCAN (ε, minPts, núcleo, frontera, ruido)
  - Reducción de dimensionalidad
  - Maldición de la dimensionalidad
  - PCA (covarianza, autovectores, varianza explicada, scree plot, biplot, loadings)
  - t-SNE (perplejidad, divergencia KL, t de Student)
---
# ML Clase 14 - Aprendizaje No Supervisado

[Machine Learning.base](Categories/Machine%20Learning.base)

> [!info] Fuentes y numeración
> Resumen de Clase 14. Aprendizaje No Supervisado (archivado en `Pasados/A4C1/Machine_Learning/teoricas/Clase 14. Aprendizaje No Supervisado.pptx.pdf`) (54 slides, Francisco Pérez Sammartino) + el **resumen de Wispr Flow** de la clase del **miércoles 04/11**. La transcripción completa no se pudo leer (el link compartido solo da el resumen), así que lo que dijo el profe sale de ese resumen.
> "Slide N" es la página del PDF. Lo marcado *(complemento)* no está en las slides ni en la clase: lo agregué para entender mejor. Los gráficos `ML-C14-*` los generé con scikit-learn y los números que aparecen están calculados, no inventados.

> [!abstract] Resumen de la clase
> - **No supervisado = sin la variable respuesta.** Se buscan estructuras en las $X$: grupos (**clustering**), menos dimensiones (**reducción de dimensionalidad**) o reglas si/entonces (**asociación**, Apriori).
> - **K-means:** partición en $K$ grupos (K se fija **a priori**). Alterna **asignar** cada punto al centroide más cercano y **mover** cada centroide al promedio. Minimiza la **suma de cuadrados intra-cluster** $W$. Converge a un **mínimo local** que depende de la inicialización → correrlo varias veces (o k-means++ / farthest point).
> - **Elegir K:** método del **codo** y coeficiente de **silhouette**. Ninguno funciona siempre.
> - **Límites de K-means:** clusters esféricos y de tamaño parecido, sensible a outliers, no anda con lunas o anillos.
> - **DBSCAN:** clusters por **densidad**. Hiperparámetros $\varepsilon$ y minPts. Puntos **núcleo, frontera y ruido**. No pide K, encuentra formas raras y outliers, pero falla si los grupos tienen **densidades distintas**.
> - **PCA:** cambio de base **lineal** a ejes ortogonales ordenados por **varianza explicada** (autovectores de la covarianza). Hay que **estandarizar**. Ejemplo vinos: PC1 36 %, PC2 19 %, 8 de 13 componentes explican el 92 %.
> - **t-SNE:** método **no lineal** para **visualizar** en 2D/3D. Preserva **vecindades locales** (gaussiana arriba, t de Student abajo, minimiza KL). Hiperparámetro: **perplejidad** (5–50, default 30). **Las distancias y tamaños entre clusters no significan nada.**
> - **Para el TP3:** el profe sugirió usar PCA y t-SNE en el análisis exploratorio, **sacando la variable target**.

---

## 1. Supervisado vs no supervisado

(slides 3–6)

| | Supervisado | No supervisado |
|---|---|---|
| Datos | $(x_i, y_i)$, la respuesta se conoce | Solo $x_i$, sin etiquetas |
| Objetivo | Predecir $y$ | Encontrar estructura en las $x$ |
| Evaluación | Contra la $y$ real (accuracy, AUC…) | No hay "respuesta correcta": se evalúa con medidas internas (W, silhouette) o con el uso que se le da |

**Aplicaciones** (slide 4): segmentación de usuarios (campañas de marketing), sistemas de recomendación (streaming), detección de anomalías.

**Tres familias** (slide 5):
1. **Agrupamiento (clustering):** juntar por similitud. Ej.: agrupar pacientes en síndromes.
2. **Reducción de dimensiones:** encontrar dependencias ocultas para trabajar con menos variables y armar mejores modelos.
3. **Asociación:** reglas del tipo *si compra A, entonces compra B*. Algoritmo **Apriori**. *(No se desarrolla en la clase.)*

---

## 2. Clustering

(slides 6–12)

**Objetivo:** agrupar las observaciones para que se parezcan mucho **dentro** del grupo y poco **entre** grupos.

- **Minimizar** la distancia **intra-cluster** (grupos compactos).
- **Maximizar** la distancia **inter-cluster** (grupos separados).

> [!tip] No hay una única agrupación correcta (slides 8–10)
> Con los mismos personajes de Los Simpson se puede agrupar en *niños / adultos* o en *van a la primaria / no van*. Las dos son válidas. **La mejor agrupación depende del objetivo del análisis**, y eso lo decide uno, no el algoritmo.

**Tipos de métodos** (slide 11). Hay varios ejes para clasificarlos:

| Eje | Opción A | Opción B |
|---|---|---|
| Estructura | **Partición:** divide el espacio y encuentra todos los clusters a la vez (K-means) | **Jerárquico:** genera clusters anidados, se representa con un dendrograma |
| Asignación | **Hard:** cada punto pertenece a un solo cluster | **Soft:** cada punto tiene un grado de pertenencia a cada cluster (ej. mezcla de gaussianas) *(complemento)* |
| Criterio | **Por prototipos** (cercanía a un representante) | **Por densidad** (DBSCAN) |

**Clusters basados en prototipos** (slide 12): cada objeto está más cerca del prototipo de su cluster que del de cualquier otro.
- Atributos **continuos** → el prototipo suele ser el **centroide** (promedio).
- Atributos **categóricos** → el prototipo es el objeto **más representativo** (medoide / moda).

---

## 3. K-means (K-medias)

### Idea y formulación

(slides 14–21)

K-means arma una **partición** de $n$ observaciones $x_i \in \mathbb{R}^p$ en $K$ grupos $C_1,\dots,C_K$. Cada grupo se representa por su **centroide** $\mu_k$ (el promedio de sus puntos). **$K$ es un hiperparámetro que se fija antes.**

Que sea partición significa:

$$C_1 \cup C_2 \cup \dots \cup C_K = \{1,\dots,n\}, \qquad C_i \cap C_j = \emptyset \ \ \forall i \neq j$$

Todo punto está en **exactamente un** cluster (slide 17: el ejemplo de elipses que se pisan *no* es una partición).

**Función objetivo** (slide 15): minimizar la suma de cuadrados **intra-cluster** (WSS, *within-cluster sum of squares*, en scikit-learn `inertia_`):

$$\arg\min_{S} \sum_{k=1}^{K} \sum_{x \in C_k} \lVert x - \mu_k \rVert^2$$

Las slides 19–21 usan la versión "de a pares" (la de ISLR):

$$W(C_k) = \frac{1}{|C_k|} \sum_{i,j \in C_k} \sum_{l=1}^{p} (x_{il} - x_{jl})^2 \qquad\qquad \min_{C_1,\dots,C_K} \sum_{k=1}^{K} W(C_k)$$

> [!warning] Las dos fórmulas no dan el mismo número, pero sí el mismo óptimo
> La slide 19 dice que $W$ "se mide como la suma de las distancias euclidianas al cuadrado entre los elementos y su respectivo centroide", pero la fórmula que muestra suma **distancias entre pares de puntos**. Las dos están relacionadas por una identidad *(complemento; ISLR ec. 12.18)*:
> $$\frac{1}{|C_k|}\sum_{i,j\in C_k}\lVert x_i-x_j\rVert^2 = 2\sum_{i\in C_k}\lVert x_i-\mu_k\rVert^2$$
> O sea, la versión de a pares es **el doble** de la versión con centroide. Como es un factor constante, la partición que minimiza una minimiza la otra. Lo verifiqué numéricamente (un cluster de 7 puntos al azar: 28.198 en ambos lados).

> [!bug] Slide 20: índice mal escrito
> En la explicación de la WSSC dice "la segunda sumatoria, $\sum_{i=1}^{p}$". El índice de esa suma es $l$ (las dimensiones), no $i$: debería ser $\sum_{l=1}^{p}$, como en la fórmula de arriba. $i$ ya se usa para los puntos.

### El algoritmo paso a paso

(slides 22–25)

Dado $K$:
1. **Inicializar:** asignar al azar un número de 1 a $K$ a cada observación (o elegir $K$ puntos al azar como centroides).
2. Repetir hasta que las asignaciones no cambien:
   1. **Actualizar:** para cada cluster, calcular el centroide $c_k = \frac{1}{|C_k|}\sum_{i \in C_k} x_i$.
   2. **Asignar:** mandar cada observación al cluster cuyo centroide está **más cerca** en distancia euclídea.

![K-means iterando: asignar y mover centroides hasta converger](Attachments/ML-C14-kmeans-iteraciones.gif)

*En el GIF: 300 puntos, K = 3, centroides iniciales tomados al azar entre los datos. Los centroides (✖) se mueven siguiendo la línea punteada, y el valor de $W$ baja en cada paso (4956 → … → 1047). Converge en la iteración 5.*

> [!note] Por qué siempre converge (slide 24)
> Cada uno de los dos pasos **no puede aumentar** $W$:
> - Con los centroides fijos, mandar cada punto al más cercano es lo mejor posible.
> - Con las asignaciones fijas, el promedio es el punto que minimiza la suma de distancias al cuadrado.
>
> Entonces $W$ baja (o queda igual) en cada iteración. Como hay una cantidad finita de particiones, en algún momento deja de cambiar. Ese punto fijo es un **mínimo local**, no necesariamente el global.

> [!example] Ejemplo a mano (verificado con `KMeans` de scikit-learn)
> 7 puntos, $K = 2$, centroides iniciales $c_1 = (1, 1)$ y $c_2 = (5, 7)$.
>
> | Punto | P1 | P2 | P3 | P4 | P5 | P6 | P7 |
> |---|---|---|---|---|---|---|---|
> | Coordenadas | (1, 1) | (1.5, 2) | (3.2, 3.8) | (5, 7) | (3.5, 5) | (4.5, 5) | (3.5, 4.5) |
>
> **Iteración 1 – asignar.** Distancias al cuadrado de P3: a $c_1$ = $2.2^2 + 2.8^2 = 12.68$; a $c_2$ = $1.8^2 + 3.2^2 = 13.48$ → va con $c_1$. Queda $C_1 = \{P1, P2, P3\}$, $C_2 = \{P4, P5, P6, P7\}$.
> **Iteración 1 – actualizar.** $c_1 = (1.9,\ 2.267)$, $c_2 = (4.125,\ 5.375)$.
>
> **Iteración 2 – asignar.** P3 ahora: a $c_1$ = 4.04; a $c_2$ = 3.34 → **se cambia** a $C_2$. Queda $C_1 = \{P1, P2\}$, $C_2 = \{P3, \dots, P7\}$.
> **Iteración 2 – actualizar.** $c_1 = (1.25,\ 1.5)$, $c_2 = (3.94,\ 5.06)$.
>
> **Iteración 3 – asignar.** Nadie cambia → **convergió**. $W = 8.669$ (scikit-learn da los mismos centroides y `inertia_ = 8.669`).

### Problema de la inicialización

(slides 26–27)

El resultado **depende mucho de la inicialización**. Con los mismos datos y el mismo $K$, distintos arranques terminan en distintos mínimos locales:

![Distintas inicializaciones, distintos mínimos locales](Attachments/ML-C14-kmeans-inicializaciones.png)

*Corriendo K-means 300 veces con inicialización aleatoria sobre 5 grupos: 189 veces llega al óptimo (W ≈ 507) y el resto queda trabado con dos centroides en un mismo grupo y uno solo para dos grupos (W ≈ 1343 o 1396).*

**Soluciones:**
- **Correrlo varias veces** y quedarse con la partición de menor $\sum_k W(C_k)$ (slide 27).
- **Inicializar mejor.** En clase se mencionó **Farthest Point**: elegir el primer centroide al azar y cada siguiente como el punto **más lejano** a los ya elegidos. El problema es que es muy sensible a outliers (el punto más lejano suele ser uno raro). **k-means++** es la versión probabilística: elige el siguiente centroide con probabilidad proporcional a $D(x)^2$ (distancia al cuadrado al centroide más cercano), así casi siempre cae lejos pero no siempre en un outlier *(complemento; Arthur & Vassilvitskii, 2007)*.

> [!tip] En scikit-learn *(complemento, verificado en la versión 1.9)*
> `KMeans(n_clusters=8, init='k-means++', n_init='auto')`. Con `n_init='auto'` hace **1 corrida** si usás k-means++ y **10** si usás `init='random'`. Si querés más seguridad, poné `n_init=10` a mano.

### Elección de K

(slides 28–30)

Al aumentar $K$, $W$ **siempre baja** (con $K = n$, $W = 0$: cada punto es su propio cluster). Entonces no se puede elegir $K$ minimizando $W$: hay que buscar un equilibrio sin sobre-segmentar.

**1. Método del codo.** Graficar $W$ en función de $K$ y buscar el "codo": el punto a partir del cual agregar clusters casi no reduce $W$.

**2. Coeficiente de silhouette.** Para cada punto $i$:
- $a(i)$ = distancia promedio de $i$ a los **demás puntos de su cluster** (qué tan cohesionado está).
- $b(i)$ = distancia promedio de $i$ a los puntos del **cluster más cercano que no es el suyo** (qué tan separado está).

$$s(i) = \frac{b(i) - a(i)}{\max\{a(i),\ b(i)\}} \in [-1, 1]$$

- $s \approx 1$: bien agrupado. $s \approx 0$: está en la frontera entre dos clusters. $s < 0$: probablemente está en el cluster equivocado.
- Se promedia $s(i)$ sobre todos los puntos y se elige el $K$ con **mayor silhouette promedio**.

![Método del codo y silhouette](Attachments/ML-C14-codo-silhouette.png)

*Con datos generados con 4 grupos, el codo y el máximo de silhouette coinciden en K = 4 (silhouette 0.79). En datos reales rara vez es tan claro.*

> [!example] Silhouette a mano: P3 del ejemplo anterior
> ![Silhouette de P3](Attachments/ML-C14-silhouette-ejemplo.png)
> P3 = (3.2, 3.8) quedó en $C_2 = \{P3,\dots,P7\}$.
> - $a = \frac{3.672 + 1.237 + 1.769 + 0.762}{4} = 1.860$ (distancias euclídeas, **sin** cuadrado, a P4–P7)
> - $b = \frac{3.561 + 2.476}{2} = 3.018$ (a P1 y P2)
> - $s = \frac{3.018 - 1.860}{3.018} = 0.384$ → bien asignado pero bastante cerca de la frontera. (scikit-learn `silhouette_samples` da 0.384.)

> [!warning] Ninguno funciona siempre (slide 30)
> El profe remarcó que en muchos datasets reales el codo no se ve y la silhouette no tiene un máximo claro. Al final, $K$ se elige también por **el objetivo del análisis** (ej. cuántos segmentos de clientes puede manejar marketing).

### Limitaciones y pros/contras

(slides 31–32)

K-means asume clusters **esféricos (convexos)**, de **tamaño y dispersión parecidos**. Con medias lunas o anillos concéntricos corta "por la mitad" con una recta, porque cada cluster es la región más cercana a un centroide (un diagrama de Voronoi). Ver la fila de arriba del gráfico de la [sección de DBSCAN](#Comparación%20con%20K-means).

| Pros | Contras |
|---|---|
| Simple y fácil de implementar | Depende de la inicialización |
| Rápido: cada iteración es lineal en $n$ | Cae en mínimos locales |
| | Sensible a **outliers** (el promedio se los "come") |
| | Clusters tienen que ser esféricos |
| | No se aplica directo a datos categóricos |

> [!warning] "Orden del algoritmo es lineal" (slide 32)
> Lo lineal es **cada iteración**: $O(n \cdot K \cdot p)$ (para cada uno de los $n$ puntos, calcular la distancia a $K$ centroides en $p$ dimensiones). La **cantidad de iteraciones** en el peor caso puede ser exponencial (Vattani, 2011, incluso en el plano). En la práctica converge en pocas iteraciones, por eso se dice que es lineal *(complemento)*.

> [!note] Datos categóricos (slide 32)
> K-means estándar no sirve porque el "promedio" de categorías no existe. Pero hay variantes: **k-modes** (usa la moda y cuenta desacuerdos) y **k-prototypes** para datos mixtos (Huang, 1998). Es lo que adelanta la slide 12 con "el objeto más representativo" *(complemento)*.

### Uso en compresión de imágenes

(slides 33–34)

Cada píxel es un punto en $\mathbb{R}^3$ (R, G, B). Se corre K-means con $K$ colores y cada píxel se reemplaza por su **centroide**. Así hay que guardar solo la **paleta** de $K$ colores y, por píxel, el **índice** del color: $\lceil \log_2 K \rceil$ bits en vez de 24.

- La slide 33 pasa de **16,77 millones** de colores ($2^{24} = 16\,777\,216$, todos los colores RGB posibles con 8 bits por canal ✓) a **16** (4 bits por píxel).
- La slide 34 hace lo mismo con una imagen en escala de grises y $K = 5, 10, 70, 100, 200$.
- El profe quedó en subir un ejemplo con **K = 2**. Acá va uno:

![Compresión de imagen con K-means](Attachments/ML-C14-kmeans-compresion-imagen.png)

*Imagen de ejemplo de scikit-learn (`china.jpg`). Con K = 16 casi no se nota la diferencia y cada píxel pasa de 24 bits a 4 (6 veces menos, sin contar la paleta).*

---

## 4. DBSCAN

**D**ensity-**B**ased **S**patial **C**lustering of **A**pplications with **N**oise (Ester et al., 1996).

(slides 35–41)

**Idea:** un cluster es una **región densa** de puntos. Los puntos con suficientes vecinos cerca forman grupos, y los aislados son **ruido** (anomalías).

### Hiperparámetros y tipos de puntos

(slides 37–38)

- **$\varepsilon$ (epsilon):** radio de vecindad. Dos puntos a distancia $\le \varepsilon$ son vecinos.
- **minPts:** cantidad mínima de puntos dentro del radio $\varepsilon$ para ser **núcleo**.

| Tipo | Condición |
|---|---|
| **Núcleo** (*core*) | Tiene **al menos minPts** puntos a distancia $\le \varepsilon$, **contándose a sí mismo** |
| **Frontera / alcanzable** (*border*) | No es núcleo, pero está a distancia $\le \varepsilon$ de **algún núcleo** |
| **Ruido** (*noise*) | Ni núcleo ni cerca de un núcleo. No pertenece a ningún cluster |

![DBSCAN: núcleo, frontera y ruido](Attachments/ML-C14-dbscan-tipos-puntos.png)

*Con ε = 0.75 y minPts = 4 hay solo dos núcleos (rojo, círculo relleno): cada uno tiene 4 puntos o más dentro de su círculo, contándose. Los naranjas caen dentro del círculo de un núcleo pero no tienen 4 vecinos propios. Los blancos no llegan a ningún núcleo.*

> [!tip] "Contándose a sí mismo"
> Es la convención de la slide 38 y también la de scikit-learn (`min_samples` incluye al punto). En otras fuentes no lo cuentan, así que minPts puede estar corrido en 1 según el libro.

### Algoritmo

(slide 39)

1. Marcar todos los puntos como **no visitados**.
2. Elegir un punto $p$ no visitado y marcarlo como visitado.
3. Buscar sus vecinos a distancia $\le \varepsilon$.
   - Si tiene **menos de minPts** → marcarlo como **ruido (por ahora)**.
   - Si tiene **minPts o más** → crear un **cluster nuevo** con $p$.
4. **Expandir el cluster:** agregar los vecinos $q$ de $p$. Para cada $q$:
   - Si no fue visitado, marcarlo como visitado.
   - Si $q$ tiene **minPts o más** vecinos (es núcleo), agregar **sus** vecinos a la lista para seguir expandiendo.
   - Si $q$ tiene **menos de minPts** vecinos, queda como **frontera** y la expansión no sigue por ahí.
   - Si $q$ estaba marcado como ruido, pasa a ser **frontera** de este cluster.
5. Repetir hasta visitar todos los puntos.

![DBSCAN expandiendo clusters](Attachments/ML-C14-dbscan-expansion.gif)

*La estrella roja es el punto que se está mirando y el círculo es su radio ε. El cluster crece "contagiándose" de núcleo en núcleo. Al final quedan las dos lunas como clusters y algunos puntos sueltos como ruido (negro).*

> [!bug] Slide 39: doble negación
> Dice "Si q **no** tiene **menos** de minPts vecinos se marca como punto frontera". Eso sería "tiene minPts o más", que es justo el caso de núcleo. Lo correcto es "**si q tiene menos de minPts** vecinos, se marca como frontera y no se expande desde él".

> [!note] El ruido no es definitivo
> Por eso dice "ruido (por ahora)" en el paso 3. Un punto que no es núcleo puede quedar marcado como ruido al principio y después aparecer dentro del radio de un núcleo de un cluster que se está expandiendo. Ahí pasa a ser **frontera** (el profe lo remarcó en clase). Esto también hace que un punto frontera cerca de dos clusters quede en el que llegó **primero**: DBSCAN es determinista para núcleos y ruido, pero no siempre para los puntos frontera.

### Comparación con K-means

(slides 31, 35, 40)

![K-means vs DBSCAN en formas no esféricas y densidades distintas](Attachments/ML-C14-kmeans-vs-dbscan.png)

*Arriba K-means con K = 2, abajo DBSCAN. En las lunas y los anillos DBSCAN encuentra los dos grupos y K-means los corta con una recta. En el tercer caso (un grupo muy denso y otro muy disperso) se invierte: con un ε que sirve para el grupo denso, el disperso se rompe en pedazos y 181 puntos quedan como ruido.*

### Ventajas y desventajas

(slide 41)

| Ventajas | Desventajas |
|---|---|
| **No pide el número de clusters** | Hay que elegir $\varepsilon$ y minPts, y el resultado es sensible a eso |
| **Detecta outliers** (los marca como ruido) | **Un solo $\varepsilon$ para todo el dataset**: no sirve si los grupos tienen densidades distintas |
| Encuentra clusters de **formas arbitrarias** | Costoso en datasets grandes y en alta dimensión |

> [!tip] Cómo elegir ε y minPts *(complemento)*
> - **minPts:** una regla práctica es minPts $\ge p + 1$ (dimensiones + 1); para datos 2D se suele usar 4. Para datos con ruido, más grande.
> - **ε:** gráfico de **k-distancias**. Para cada punto calcular la distancia a su vecino número $k$ = minPts, ordenarlas y graficarlas. Elegir ε en el "codo" de esa curva (Ester et al., 1996; Schubert et al., 2017).
> - **Costo:** con un índice espacial (KD-tree, ball tree, como en la [Clase 9](ML%20Clase%209%20-%20Aprendizaje%20Basado%20en%20Instancias.md)) es cerca de $O(n \log n)$ en baja dimensión; en el peor caso o en alta dimensión es $O(n^2)$ porque los índices dejan de servir.
> - **HDBSCAN** (scikit-learn ≥ 1.3) resuelve el problema de densidades distintas probando muchos ε a la vez.

---

## 5. Reducción de dimensionalidad

(slides 43–44)

**¿Por qué reducir dimensiones?**
- **Maldición de la dimensionalidad:** el volumen del espacio crece exponencialmente con la dimensión, entonces los datos quedan **dispersos** y las distancias pierden sentido (todo está "lejos" de todo). Pega directo en métodos basados en distancias como k-NN, K-means y DBSCAN.
- **Ruido y redundancia:** muchas variables correlacionadas no aportan información nueva.
- **Costo computacional:** más dimensiones, más tiempo de entrenamiento.
- **Visualización:** solo podemos ver 2D o 3D.

**Dos objetivos distintos:** **comprimir** (PCA, para usar después en un modelo) y **visualizar** (t-SNE, para explorar).

---

## 6. PCA — Análisis de Componentes Principales

### Qué es

(slide 45)

Método **lineal** que transforma las $p$ variables originales en **componentes principales**: nuevas variables, combinaciones lineales de las originales, **ordenadas por la varianza que explican**.

- Las componentes son **ortogonales** entre sí, y los datos proyectados sobre ellas quedan **no correlacionados**.
- La **PC1** captura la mayor varianza posible; cada siguiente captura la mayor varianza **restante**.
- Es **no supervisado**: no usa etiquetas.

### Idea geométrica y algoritmo

(slide 46)

PCA busca los ejes donde los datos están **más dispersos**. Proyectar sobre esos ejes conserva la mayor cantidad posible de información (varianza).

![PCA: ejes de máxima varianza y cambio de base](Attachments/ML-C14-pca-geometria.png)

*Izquierda: datos 2D correlacionados. PC1 (rojo) va en la dirección de máxima dispersión y explica el 93 % de la varianza; PC2 (verde) es perpendicular y explica el 7 %. Derecha: los mismos datos en la nueva base. La correlación entre PC1 y PC2 es 0.*

**Pasos:**
1. **Estandarizar** los datos (media 0, desvío 1 en cada variable).
2. Calcular la **matriz de covarianza** $\Sigma = \frac{1}{n-1} X^\top X$ ($p \times p$).
3. Obtener sus **autovectores** $v_j$ y **autovalores** $\lambda_j$: $\Sigma v_j = \lambda_j v_j$.
4. Ordenar los autovectores por autovalor **descendente** → esas son las componentes principales.
5. **Proyectar** los datos sobre las primeras $k$: $Z = X V_k$ (de $n \times p$ a $n \times k$).

El resultado es un **cambio de base**: de $p$ variables originales a $k \le p$ componentes.

> [!note] Por qué los autovectores *(complemento)*
> La varianza de los datos proyectados sobre una dirección unitaria $v$ es $v^\top \Sigma v$. Maximizarla con $\lVert v \rVert = 1$ (multiplicadores de Lagrange) da $\Sigma v = \lambda v$: la mejor dirección es un autovector, y la varianza que captura es su autovalor $\lambda$. Por eso la **varianza explicada** por la componente $j$ es $\lambda_j / \sum_i \lambda_i$.

> [!warning] Estandarizar: depende, pero casi siempre sí (slides 46 y 48)
> Lo que PCA **siempre** necesita es **centrar** (restar la media). **Escalar** (dividir por el desvío) hace falta cuando las variables están en **unidades distintas**, que es lo habitual. Si no se escala, la variable con números más grandes se lleva toda la varianza.
> Lo verifiqué con el dataset de vinos: **sin estandarizar, PC1 explica el 99.8 %** de la varianza y es prácticamente la variable *prolina* sola (loading 0.9998), porque la prolina se mide en cientos y el resto en unidades. Estandarizando, PC1 baja a 36 % y mezcla muchas variables.

### Varianza explicada: cuántas componentes elegir

(slide 47)

Cada componente explica una **proporción de la varianza total**. Criterios:
- **Umbral de varianza acumulada:** elegir el $k$ más chico tal que las primeras $k$ expliquen al menos un x % (ej. 90 %).
- **Scree plot (codo):** graficar la varianza explicada por componente y cortar en el codo. Es lo mismo que el método del codo de K-means.

No hay criterio universal: depende del problema.

> [!example] Ejemplo de la clase: dataset de vinos (verificado con scikit-learn)
> 178 vinos, 13 variables químicas, estandarizadas. El profe mostró PC1 ≈ 36 % y PC2 ≈ 19 %, y que con 8 de las 13 componentes se explica el 92 %. Recalculado:
>
> | Componente | 1 | 2 | 3 | 4 | 5 | 6 | 7 | **8** | … | 13 |
> |---|---|---|---|---|---|---|---|---|---|---|
> | Varianza (%) | 36.2 | 19.2 | 11.1 | 7.1 | 6.6 | 4.9 | 4.2 | 2.7 | … | 0.8 |
> | Acumulada (%) | 36.2 | 55.4 | 66.5 | 73.6 | 80.2 | 85.1 | 89.3 | **92.0** | … | 100 |
>
> Con 2 componentes ya se ve 55 % de la información y, aunque PCA no usa la etiqueta, los 3 cultivares quedan bastante separados:
>
> ![Vinos: scree plot y biplot](Attachments/ML-C14-pca-vinos.png)

**Biplot y loadings.** El biplot muestra a la vez los **puntos** proyectados y las **flechas de las variables originales**. Las coordenadas de cada flecha son sus **loadings** (sus pesos en PC1 y PC2):
- Flecha larga en la dirección de PC1 → esa variable pesa mucho en PC1. En los vinos, PC1 está dominada por **flavonoides (0.42), fenoles totales (0.39) y OD280 (0.38)**; PC2 por **intensidad de color (0.53) y alcohol (0.48)**.
- Flechas que apuntan para el mismo lado → variables **correlacionadas positivamente**. Opuestas → correlación negativa. Perpendiculares → poco correlacionadas.

> [!note] Variable duplicada (lo comentó el profe)
> Si una variable está repetida (o es combinación lineal exacta de otras), la matriz de covarianza tiene un autovalor **0**: aparece una componente que **no tiene varianza**. PCA la "descubre" y se puede tirar sin perder nada. Lo verifiqué agregando una copia de *alcohol* al dataset de vinos: la componente 14 tiene varianza 0.

### Pros y contras

(slide 48)

| Ventajas | Limitaciones |
|---|---|
| Reduce dimensión manteniendo la mayor varianza posible | Solo captura relaciones **lineales** |
| Elimina correlaciones entre variables | Las componentes pueden ser **difíciles de interpretar** (mezclan muchas variables) |
| Útil como preprocesamiento para otros modelos | Sensible a la **escala** (requiere estandarizar) |
| Se puede interpretar con los loadings | No preserva estructuras **no lineales** (clusters curvos) |
| Computacionalmente eficiente | Al quedarse con pocas componentes, se pierde información |

> [!warning] PCA en un pipeline supervisado *(complemento, igual que en [Clase 2](ML%20Clase%202%20-%20Datos,%20variables,%20overfitting%20y%20métricas.md))*
> El escalador y el PCA se ajustan **solo con train** (`Pipeline([('scaler', StandardScaler()), ('pca', PCA(0.9)), ('modelo', ...)])`) y en test o en la función `predictor` del TP3 solo se aplica `transform`. Si no, hay leakage. Además, que una componente tenga poca varianza no implica que no sirva para predecir $y$: PCA no mira la etiqueta.

---

## 7. t-SNE

**t**-distributed **S**tochastic **N**eighbor **E**mbedding (van der Maaten & Hinton, 2008).

### Qué es

(slide 50)

Método **no lineal** pensado específicamente para **explorar y visualizar** datos de alta dimensión en **2D o 3D**.

**Idea central:** preservar las **vecindades locales**. Puntos que están cerca en el espacio original tienden a quedar cerca en el gráfico 2D.

### Cómo funciona

(slides 50–51)

**Paso 1 — Vecindades en el espacio original (gaussiana).** Para cada par de puntos, la probabilidad de que $i$ "elija" a $j$ como vecino:

$$p_{j|i} = \frac{\exp\left(-\lVert x_i - x_j\rVert^2 / 2\sigma_i^2\right)}{\sum_{k \neq i}\exp\left(-\lVert x_i - x_k\rVert^2 / 2\sigma_i^2\right)}, \qquad p_{ij} = \frac{p_{j|i} + p_{i|j}}{2n}$$

Cercanos → probabilidad alta. El ancho $\sigma_i$ de cada gaussiana se ajusta para que cada punto tenga la **perplejidad** pedida.

**Paso 2 — Vecindades en 2D (t de Student).** Se ubican los puntos $y_i$ al azar en 2D y se calcula:

$$q_{ij} = \frac{\left(1 + \lVert y_i - y_j\rVert^2\right)^{-1}}{\sum_{k \neq l}\left(1 + \lVert y_k - y_l\rVert^2\right)^{-1}}$$

**Paso 3 — Optimizar.** Mover los $y_i$ con descenso por gradiente para que $Q$ se parezca a $P$, minimizando la **divergencia de Kullback-Leibler**:

$$C = \sum_i KL(P_i \,\|\, Q_i) = \sum_i \sum_j p_{ij} \log \frac{p_{ij}}{q_{ij}}, \qquad \frac{\partial C}{\partial y_i} = 4\sum_j (p_{ij} - q_{ij})(y_i - y_j)\left(1 + \lVert y_i - y_j\rVert^2\right)^{-1}$$

> [!note] Por qué una t de Student abajo *(complemento)*
> La t con 1 grado de libertad tiene **colas mucho más pesadas** que la gaussiana. En 2D no hay lugar para poner a todos a la distancia "correcta" (problema de *crowding*). Con colas pesadas, puntos moderadamente lejos en el original pueden quedar **bien lejos** en 2D sin pagar mucho en la KL, y eso **separa los clusters**. Además, la KL castiga mucho poner lejos a dos puntos que eran vecinos ($p$ alto, $q$ bajo) y poco lo contrario: por eso t-SNE cuida la estructura **local** y no la global.

### Hiperparámetro: perplejidad

(slide 52)

La **perplejidad** controla el balance entre estructura local y global. Informalmente, es **cuántos vecinos** considera cada punto (técnicamente, $2^{H(P_i)}$, con $H$ la entropía de la distribución de vecinos de $i$).

- **Valores típicos: 5 a 50, default 30** (✓ coincide con el paper y con el default de scikit-learn).
- **Baja (5–10):** estructura muy local; puede **fragmentar** clusters reales.
- **Media (30):** balance recomendado para la mayoría de los datasets.
- **Alta (50+):** más estructura global; los clusters pueden **solaparse** más.

![t-SNE con distintas perplejidades](Attachments/ML-C14-tsne-perplexity.png)

*Mismos 1797 dígitos con perplejidad 2, 5, 30 y 100. Con 2 casi no hay grupos; con 30 se separan los 10 dígitos. Además, t-SNE es estocástico: otra semilla da otra disposición.*

> [!danger] Cómo NO leer un gráfico de t-SNE (slide 52 + clase)
> - Las **distancias entre clusters no significan nada**: que el 0 quede lejos del 6 no quiere decir que sean más distintos que el 3 y el 5.
> - El **tamaño** de cada cluster tampoco: t-SNE agranda los grupos densos y achica los dispersos.
> - Solo es significativo **qué puntos quedan juntos** (la cohesión de cada grupo).
> - No sirve como preprocesamiento para un modelo: no tiene `transform` para datos nuevos, es lento y el resultado cambia con la semilla *(complemento; Wattenberg et al., "How to Use t-SNE Effectively", Distill 2016)*.

### PCA vs t-SNE

(slides 53–54)

![PCA vs t-SNE en dígitos](Attachments/ML-C14-pca-vs-tsne-digitos.png)

*Dígitos manuscritos 8×8 (64 variables). PCA, al ser lineal, deja casi todos los dígitos encimados en el centro. t-SNE separa los 10. Las slides muestran lo mismo con MNIST (28×28). En ninguno de los dos se usó la etiqueta: el color se agrega después para ver si la estructura coincide.*

| | PCA | t-SNE |
|---|---|---|
| Tipo | **Lineal** | **No lineal** |
| Preserva | Varianza global | Vecindades **locales** |
| Para qué | **Comprimir**, preprocesar, interpretar (loadings) | **Visualizar** y explorar |
| Determinista | Sí | No (depende de la semilla) |
| Datos nuevos | `transform` directo | No (hay que recalcular todo) |
| Costo | Bajo | Alto (Barnes-Hut: $O(n \log n)$) |
| Ejes | Interpretables (varianza explicada) | **Sin significado** |

> [!tip] Combinación típica *(complemento)*
> Con muchas variables, se suele aplicar **PCA primero** (ej. a 50 componentes) para sacar ruido y acelerar, y después **t-SNE** sobre eso para visualizar. Es lo que recomienda el paper original.

---

## 8. Para el TP3

> [!todo] Sugerencia del profe para el challenge
> Usar **PCA y t-SNE en el análisis exploratorio** del dataset de la competencia, **sacando la variable target** antes de proyectar. Después se puede pintar el gráfico con el target para ver si las clases se separan en las direcciones de mayor varianza (PCA) o en vecindades (t-SNE). Recordar estandarizar antes de PCA.

**Pendientes que quedaron de la clase:**
- El profe va a compartir el **paper de t-SNE** (van der Maaten & Hinton, 2008, *JMLR* 9: "Visualizing Data using t-SNE").
- Iba a cargar un ejemplo de **compresión de imagen con K = 2** (acá hay uno en la [sección 3](#Uso%20en%20compresión%20de%20imágenes)).

> [!note] Consulta del final (no entra)
> Un compañero preguntó cómo categorizar ~20.000 documentos de fallas en texto libre sin etiquetas. El profe sugirió arrancar con **Naive Bayes basado en palabras clave** (ver [Clase 6](ML%20Clase%206%20-%20GDA%20y%20Naive%20Bayes.md)). El resto se vio compartiendo pantalla sin grabar.

---

## Preguntas de repaso

> [!question] ¿Por qué no se puede elegir K minimizando W?
> > [!success]- Respuesta
> > Porque $W$ siempre baja al aumentar $K$, y con $K = n$ vale 0. Hay que buscar el codo o usar otra medida, como silhouette, que castiga clusters partidos.

> [!question] Corriste K-means dos veces sobre los mismos datos y te dio distinto. ¿Hay un bug?
> > [!success]- Respuesta
> > No. K-means converge a un mínimo local que depende de la inicialización. Se corre varias veces (`n_init`) y se queda con el de menor $W$, o se usa k-means++.

> [!question] Un punto tiene silhouette −0.2. ¿Qué significa?
> > [!success]- Respuesta
> > Que en promedio está más cerca de los puntos de otro cluster ($b$) que de los del suyo ($a$): $b < a$. Probablemente esté mal asignado.

> [!question] Tenés datos con forma de anillos concéntricos y algunos outliers. ¿K-means o DBSCAN?
> > [!success]- Respuesta
> > DBSCAN: encuentra clusters de forma arbitraria por densidad y marca los outliers como ruido. K-means cortaría los anillos con rectas y los outliers le moverían los centroides.

> [!question] En DBSCAN con minPts = 4, un punto tiene 2 vecinos (contándose) pero uno de ellos es núcleo. ¿Qué tipo es?
> > [!success]- Respuesta
> > Frontera (alcanzable): no llega a minPts, pero está dentro del radio ε de un núcleo. Pertenece al cluster, pero no expande.

> [!question] ¿Cuándo falla DBSCAN?
> > [!success]- Respuesta
> > Cuando los clusters tienen densidades muy distintas, porque usa un solo ε para todo el dataset. También en alta dimensión, donde las distancias dejan de discriminar.

> [!question] Aplicás PCA sin estandarizar y PC1 explica el 99 %. ¿Es buena noticia?
> > [!success]- Respuesta
> > Probablemente no: casi seguro una variable tiene una escala mucho mayor y PC1 es esa variable sola. Pasa con los vinos (prolina). Hay que estandarizar.

> [!question] Las primeras 8 de 13 componentes explican el 92 % de la varianza. ¿Qué quiere decir y qué hacés?
> > [!success]- Respuesta
> > Que proyectando a 8 dimensiones se conserva el 92 % de la variabilidad. Si el umbral elegido es 90 %, te quedás con 8 componentes (con 7 tenés 89.3 %).

> [!question] En un t-SNE el cluster A está pegado al B y lejos del C. ¿Concluís que A se parece más a B que a C?
> > [!success]- Respuesta
> > No. En t-SNE las distancias entre clusters (y sus tamaños) no son interpretables; solo importa qué puntos quedan juntos dentro de cada grupo.

> [!question] ¿Por qué t-SNE usa una t de Student en 2D y no una gaussiana?
> > [!success]- Respuesta
> > Por las colas pesadas: permite poner lejos puntos moderadamente distantes sin mucho costo, resuelve el *crowding problem* y separa mejor los clusters.

> [!question] ¿Podés usar t-SNE como paso de preprocesamiento en la función `predictor` del TP3?
> > [!success]- Respuesta
> > No conviene: t-SNE no tiene `transform` para datos nuevos y el resultado cambia con la semilla. Para eso se usa PCA (ajustado solo con train). t-SNE es para explorar.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Machine Learning)**

- [ML Clase 12 - Algoritmos Avanzados y MLOps](ML%20Clase%2012%20-%20Algoritmos%20Avanzados%20y%20MLOps.md) — Clase anterior: gradient boosting, ensembles, MLOps y el TP3
- [ML Clase 9 - Aprendizaje Basado en Instancias](ML%20Clase%209%20-%20Aprendizaje%20Basado%20en%20Instancias.md) — Distancias, k-NN, maldición de la dimensionalidad y KD-Trees (los usa DBSCAN para buscar vecinos)
- [ML Clase 6 - GDA y Naive Bayes](ML%20Clase%206%20-%20GDA%20y%20Naive%20Bayes.md) — Naive Bayes, sugerido para la consulta de clasificar texto
- [ML Clase 2 - Datos, variables, overfitting y métricas](ML%20Clase%202%20-%20Datos,%20variables,%20overfitting%20y%20métricas.md) — Escalado y leakage en el preprocesamiento
- [ML Clase 3 - EDA, Feature selection, Regularización y Métricas](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md) — EDA y selección de variables, donde entra PCA

<!-- notas-relacionadas:fin -->
