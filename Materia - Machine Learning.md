---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Machine Learning.base|Machine Learning]]"
Cuatrimestre: "2C"
Año: 2026
temas:
  - Aprendizaje supervisado
  - Preparación de datos y EDA
  - Regresión, regularización y métricas
  - Clasificadores (regresión logística, Naive Bayes, LDA, árboles, SVM, KNN)
  - Diagnóstico y mejora de modelos
  - Ensembles y MLOps
  - Aprendizaje no supervisado (K-means, DBSCAN, PCA, t-SNE)
---
# Materia - Machine Learning

[Materias.base](Categories/Materias.base) · [Todas las notas de la materia](Categories/Machine%20Learning.base)

Cómo aprender una regla a partir de datos y saber si va a funcionar con datos nuevos. La materia recorre el pipeline completo: preparar los datos, elegir y entrenar un modelo, medirlo sin engañarse, diagnosticar qué mejorar y llevarlo a producción. Cierra con aprendizaje no supervisado.

**Ir a:** [Resumen](#Resumen%20por%20tema) · [Índice de clases](#Índice%20de%20clases) · [Qué usar según el problema](#Qué%20usar%20según%20el%20problema) · [TPs](#Trabajos%20prácticos) · [Material](#Material%20archivado)

## Resumen por tema

### 1. Fundamentos ([Clase 1](ML%20Clase%201%20-%20Machine%20Learning%20Intro.md), [Clase 2](ML%20Clase%202%20-%20Datos,%20variables,%20overfitting%20y%20métricas.md))

- En la programación tradicional se dan datos y programa; en ML se dan **datos y respuestas, y se obtiene el programa**. Los tipos se clasifican por supervisión, por batch u online y por cómo generalizan (instancias o modelo).
- **Underfitting** es sesgo alto: el modelo no puede representar la relación. **Overfitting** es varianza alta: memoriza ruido. El *generalization gap* es $E_{test} - E_{train}$.
- **Train ajusta parámetros, dev elige hiperparámetros, test estima una sola vez.** Con pocos datos se usa k-fold (k = 5 o 10).
- **Data leakage**: cualquier transformación que aprende de los datos (escalado, imputación, encoding) se ajusta sólo con el train de cada fold.
- Vocabulario (parámetro, hiperparámetro, pipeline): [Terminologia ML](Terminologia%20ML.md).

### 2. Preparar los datos ([Clase 2](ML%20Clase%202%20-%20Datos,%20variables,%20overfitting%20y%20métricas.md), [Clase 3](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md))

- **Categóricas**: ordinal sólo si hay orden real; si no, one-hot, frequency o target encoding (regularizado).
- **Faltantes y outliers**: IQR o z-score para detectar. Un outlier se borra si es un error, se conserva si es un caso real.
- **EDA** para decidir, no para describir. **Escalar** con z-score por defecto.
- **Selección de variables**: filtros (Pearson, información mutua, ANOVA, Chi²), wrappers (RFE) y embedded (Lasso). Más variables no es mejor: maldición de la dimensionalidad.

### 3. Regresión y regularización ([Clase 2](ML%20Clase%202%20-%20Datos,%20variables,%20overfitting%20y%20métricas.md), [Clase 3](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md))

- Regresión lineal y polinómica, medidas con **RMSE** (en unidades del target) y **R²**.
- **L1 (Lasso)** lleva coeficientes a cero y selecciona; **L2 (Ridge)** los encoge y estabiliza; Elastic Net mezcla. λ se elige en validación.

### 4. Clasificación y métricas ([Clase 4](ML%20Clase%204%20-%20Regresión%20Logística%20y%20Métricas%20de%20Evaluación.md))

- **Regresión logística**: modela el logit como función lineal; la sigmoidea lo pasa a probabilidad y un **umbral** decide.
- Con clases desbalanceadas, accuracy engaña. **Precision** $= TP/(TP+FP)$, **recall** $= TP/(TP+FN)$, **especificidad** $= TN/(TN+FP)$.
- **ROC** grafica TPR contra FPR para todos los umbrales; **AUC** mide qué tan bien ordena. El umbral se elige en validación, por ejemplo el punto más cercano a (0, 1).

### 5. Los clasificadores

| Modelo | Idea | Cuidado con | Nota |
|---|---|---|---|
| **LDA, QDA** | Una gaussiana por clase; covarianza común (LDA, frontera lineal) o propia (QDA) | Supuesto de normalidad, cantidad de parámetros | [Clase 6](ML%20Clase%206%20-%20GDA%20y%20Naive%20Bayes.md) |
| **Naive Bayes** | Bayes con independencia condicional a la clase | Frecuencias cero: corrección de Laplace | [Clase 6](ML%20Clase%206%20-%20GDA%20y%20Naive%20Bayes.md) |
| **Árbol de decisión** | Cortes $x_j < t$ que minimizan la impureza (Gini, entropía) | Sobreajusta: limitar profundidad y hojas | [Clase 7](ML%20Clase%207%20-%20Arboles%20de%20decision.md) |
| **Random Forest** | Muchos árboles sobre bootstrap y features al azar, votan | Baja la varianza, no el sesgo | [Clase 7](ML%20Clase%207%20-%20Arboles%20de%20decision.md) |
| **SVM** | Frontera de margen máximo; kernels para lo no lineal | Escalar; ajustar $C$ y $\gamma$ juntos; dos convenciones de $C$ | [Clase 8](ML%20Clase%208%20-%20SVM.md) |
| **k-NN** | Votan los $k$ vecinos más cercanos | Escalar; caro al predecir; dimensionalidad | [Clase 9](ML%20Clase%209%20-%20Aprendizaje%20Basado%20en%20Instancias.md) |
| **Gradient Boosting** | Árboles secuenciales que corrigen residuos | Baja el sesgo; puede sobreajustar | [Clase 12](ML%20Clase%2012%20-%20Algoritmos%20Avanzados%20y%20MLOps.md) |

### 6. Diagnosticar y mejorar ([Clase 11](ML%20Clase%2011%20-%20Diagnóstico%20de%20ML.md))

- Mirar primero train: si es malo, falta capacidad o información (underfitting). Si train es bueno y validación mala, overfitting.
- La separación train/validación tiene que imitar la de producción: **estratificada**, **por grupos** o **temporal**.
- **Curvas de aprendizaje** para saber si sirven más datos; **análisis de errores por tags** para saber en qué cohorte trabajar.
- Data augmentation sólo en train y después del split.

### 7. Ensembles y producción ([Clase 12](ML%20Clase%2012%20-%20Algoritmos%20Avanzados%20y%20MLOps.md))

- Bagging baja varianza, boosting baja sesgo, **stacking** entrena un meta-modelo con predicciones out-of-fold.
- Vecinos aproximados a escala: LSH, HNSW, FAISS, ANNOY.
- **MLOps**: scoping, datos, modelado, deploy (shadow, canary, blue-green) y monitoreo. *Data drift* cambia $x$; *concept drift* cambia la relación $x \to y$.

### 8. No supervisado ([Clase 14](ML%20Clase%2014%20-%20Aprendizaje%20No%20Supervisado.md))

- **K-means** minimiza la suma de cuadrados intra-cluster; $K$ se elige con codo o silhouette. **DBSCAN** agrupa por densidad, no pide $K$ y detecta ruido.
- **PCA** es lineal y ordena ejes por varianza explicada (estandarizar antes). **t-SNE** es sólo para visualizar: las distancias entre clusters no significan nada.

## Índice de clases

| Clase | Temas |
|---|---|
| [1. Introducción](ML%20Clase%201%20-%20Machine%20Learning%20Intro.md) | Qué es aprender, tipos de ML, IA/ML/DL, pasos de un proyecto, principales retos |
| [2. Datos, variables y overfitting](ML%20Clase%202%20-%20Datos,%20variables,%20overfitting%20y%20métricas.md) | Encodings, limpieza, outliers, regresión, data splits, k-fold, learning theory |
| [3. EDA, selección y regularización](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md) | EDA, escalado, filtros y wrappers, L1, L2, Elastic Net, RMSE, R² |
| [4. Regresión logística y métricas](ML%20Clase%204%20-%20Regresión%20Logística%20y%20Métricas%20de%20Evaluación.md) | Sigmoidea, logit, matriz de confusión, precision, recall, ROC, AUC, umbral |
| [6. GDA y Naive Bayes](ML%20Clase%206%20-%20GDA%20y%20Naive%20Bayes.md) | Bayes, MAP y ML, LDA, QDA, Fisher, Naive Bayes, Laplace |
| [7. Árboles y Random Forest](ML%20Clase%207%20-%20Arboles%20de%20decision.md) | Gini, entropía, CART, poda, grid search, bagging, Extra Trees |
| [8. SVM](ML%20Clase%208%20-%20SVM.md) | Margen, vectores de soporte, kernels, C y γ, multiclase, One-Class SVM |
| [9. Aprendizaje basado en instancias](ML%20Clase%209%20-%20Aprendizaje%20Basado%20en%20Instancias.md) | k-NN, distancias, KD-Trees, LSH, ANNOY, árboles y k-NN como regresores |
| [11. Diagnóstico de ML](ML%20Clase%2011%20-%20Diagnóstico%20de%20ML.md) | Bias y varianza, validación por grupos y temporal, HLP, análisis de errores, data augmentation |
| [12. Algoritmos avanzados y MLOps](ML%20Clase%2012%20-%20Algoritmos%20Avanzados%20y%20MLOps.md) | Gradient Boosting, stacking, blending, drift, deploy, monitoreo |
| [14. Aprendizaje no supervisado](ML%20Clase%2014%20-%20Aprendizaje%20No%20Supervisado.md) | K-means, DBSCAN, PCA, t-SNE |

No hay apunte ni teórica de las clases 5, 10 y 13.

## Qué usar según el problema

| Si te piden… | Está en |
|---|---|
| Calcular Gini, entropía o ganancia de un split | [Clase 7, ejemplo de Gini](ML%20Clase%207%20-%20Arboles%20de%20decision.md#ejemplo%20calculo%20de%20Gini) |
| Clasificar a mano con Naive Bayes, con Laplace | [Clase 6, tenis, spam, inglés o escocés](ML%20Clase%206%20-%20GDA%20y%20Naive%20Bayes.md#8.%20Naive%20Bayes%20%28atributos%20categóricos%29) |
| Calcular una discriminante de LDA | [Clase 6, ejercicio resuelto](ML%20Clase%206%20-%20GDA%20y%20Naive%20Bayes.md#Ejercicio%20%28slide%2029%29,%20resuelto) |
| Armar la matriz de confusión y sus métricas | [Clase 4, matriz de confusión](ML%20Clase%204%20-%20Regresión%20Logística%20y%20Métricas%20de%20Evaluación.md#Matriz%20de%20confusión) |
| Elegir un umbral | [Clase 4, elección del umbral](ML%20Clase%204%20-%20Regresión%20Logística%20y%20Métricas%20de%20Evaluación.md#Elección%20del%20mejor%20umbral), y aplicado en [TP2](ML%20TP2%20-%20Bank%20Marketing.md) |
| Elegir λ | [Clase 3, cómo elegir λ](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md#Ejemplo%20—%20¿cómo%20elegir%20λ?) |
| Construir un KD-Tree | [Clase 9, KD-Trees](ML%20Clase%209%20-%20Aprendizaje%20Basado%20en%20Instancias.md#8.3%20KD-Trees) |
| Decidir qué hacer con un modelo que rinde mal | [Clase 11, árbol de diagnóstico](ML%20Clase%2011%20-%20Diagnóstico%20de%20ML.md#El%20árbol%20de%20diagnóstico) |
| Elegir K en K-means | [Clase 14, elección de K](ML%20Clase%2014%20-%20Aprendizaje%20No%20Supervisado.md#Elección%20de%20K) |
| Repasar con preguntas | Al final de las clases [8](ML%20Clase%208%20-%20SVM.md), [9](ML%20Clase%209%20-%20Aprendizaje%20Basado%20en%20Instancias.md), [11](ML%20Clase%2011%20-%20Diagnóstico%20de%20ML.md), [12](ML%20Clase%2012%20-%20Algoritmos%20Avanzados%20y%20MLOps.md) y [14](ML%20Clase%2014%20-%20Aprendizaje%20No%20Supervisado.md), y de los tres TPs |

## Trabajos prácticos

| TP | Problema | Resultado y aprendizaje |
|---|---|---|
| [TP1, Insurance](ML%20TP1%20-%20Insurance.md) | Regresión: costo médico anual | Polinomio grado 2 con Lasso, RMSE 5.021. La interacción `bmi × smoker` explica la mejora |
| [TP2, Bank Marketing](ML%20TP2%20-%20Bank%20Marketing.md) | Clasificación desbalanceada: a quién llamar | Random Forest, AUC 0,809. Leakage de `duration` y deriva temporal |
| [TP3, Reservas de GPU](ML%20TP3%20-%20Reservas%20de%20GPU.md) | Competencia: qué reservas se cancelan | RF + gradient boosting, AUC 0,960. El límite es la información, no el modelo |

Código: repo `proyectos_itba/machine_learining/TP/machine-learning`.

## Libros y fuentes

En `_Material/machine_learining/bibliografia/`, las lecturas que cita la clase 3:

- [Zinkevich, *Rules of Machine Learning*](_Material/machine_learining/bibliografia/Zinkevich%20-%20Rules%20of%20Machine%20Learning.pdf)
- [Sculley et al., *Hidden Technical Debt in Machine Learning Systems* (2015)](_Material/machine_learining/bibliografia/Sculley%20et%20al%20%282015%29%20-%20Hidden%20Technical%20Debt%20in%20ML%20Systems.pdf)

La cátedra también cita *Hands-On Machine Learning* (Géron) y *Designing Machine Learning Systems* (Huyen), que son comerciales. *Deep Learning* (Goodfellow, Bengio y Courville), mencionado en la clase 2, se lee gratis en [deeplearningbook.org](https://www.deeplearningbook.org/).

## Material archivado

En el Kingston, carpeta `ITBA/Pasados/A4C1/Machine_Learning/`: teóricas en `teoricas/`, consignas y datos de los TPs en `TP/`, y los guiones de defensa originales en `notas-parciales/`.
