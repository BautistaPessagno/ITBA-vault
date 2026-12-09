---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: 2026-10-03
Materia: "[[Machine Learning.base|Machine Learning]]"
temas:
  - TP2
  - Clasificación supervisada
  - Bank Marketing
  - Análisis exploratorio
  - Preprocesamiento
  - Data leakage
  - Validación cruzada
  - Naive Bayes
  - SVM
  - KNN
  - Random Forest
  - Precision y recall
  - F1 y ROC AUC
  - Hiperparámetros
  - Curvas de validación
  - Overfitting y underfitting
---
# ML TP2 - Resumen para clasificación supervisada

[Machine Learning](Categories/Machine%20Learning.base)


> [!info] Resolución disponible, 06/10/2026
> Esta nota conserva la preparación teórica previa. El proyecto ya está resuelto: seguí [Entender el proyecto Bank Marketing](ML%20TP2%20-%20Entender%20el%20proyecto%20Bank%20Marketing.md) para estudiar decisiones y resultados, y el [Guion de defensa](ML%20TP2%20-%20Guion%20de%20defensa.md) para ensayar.

## Resumen y alcance

El TP busca predecir si un cliente contratará un depósito a plazo fijo, con `y = yes` como clase positiva. Hay que comparar **Naive Bayes, SVM, KNN y Random Forest**, justificar dos métricas, ajustar hiperparámetros mediante curvas de validación y evaluar el modelo elegido en datos reservados.

Esta nota reúne la teoría necesaria y la conecta con las decisiones del TP. Las propuestas de esta nota son orientativas y corresponden a la etapa previa al análisis y entrenamiento. Los resultados posteriores están en las notas enlazadas arriba.

> [!info] Fuentes y límite de esta versión
> Se leyeron la [consigna del TP2](%5FMaterial/machine_learining/TP/TP2/TP2.%20Clasificación%20supervisada.pdf) y el [apunte de la clase 4](ML%20Clase%204%20-%20Regresión%20Logística%20y%20Métricas%20de%20Evaluación.md). Las demás notas de ML y las teóricas PDF figuraban en iCloud sin contenido local y su lectura no terminó. Por eso las explicaciones de algoritmos y algunas precisiones metodológicas se completan con documentación oficial enlazada en cada sección. Queda pendiente contrastarlas con la notación y el desarrollo de esas clases.

> [!warning] Contradicción en la consigna
> La introducción habla de regresión y de una variable numérica, pero el título, el target `yes/no` y los puntos obligatorios describen clasificación supervisada. Esta nota sigue esos requisitos de clasificación.

## 1. Qué hay que entregar

| Punto de la consigna | Qué debe quedar demostrado |
| --- | --- |
| EDA y preprocesamiento | Observaciones sobre los datos que justifiquen decisiones concretas. |
| Cuatro clasificadores | Comparación de NB, SVM, KNN y RF implementados con Scikit-learn. |
| Validación cruzada | K-fold usando solo entrenamiento, sin filtraciones entre folds. |
| Dos métricas | Justificación según el problema y uso para comparar y elegir. |
| Hiperparámetros | Al menos uno de SVM, uno de KNN y uno de RF, con curvas de validación. |
| Modelo final | Entrenamiento final y estimación del desempeño en datos nuevos. |
| Conclusiones | Relación entre resultados, EDA, supuestos, errores y limitaciones. |

La consigna indica defensa el **7 de octubre de 2026**, con **10 minutos de presentación y 10 de preguntas**. Pide enviar código y presentación 24 horas antes de la clase. La hora exacta depende del horario de esa clase.

## 2. Definir qué información existe al predecir

Antes de modelar, completar esta frase: "El modelo se ejecuta ___ y usa información disponible hasta ___".

Una propuesta coherente con priorizar contactos es predecir **antes de realizar la llamada**. Esa decisión determina qué variables son utilizables.

`duration` representa la duración del último contacto. Si corresponde a la llamada cuyo resultado se quiere anticipar, todavía no existe al decidir a quién llamar. Incluirla produciría una evaluación que usa información futura. Excluirla del modelo operativo; una comparación con ella puede ilustrar el problema, pero no justificar su uso previo a la llamada.

Revisar también el significado temporal de los datos de campaña: que una columna esté en el CSV no garantiza que esté disponible en el momento elegido.

Hay varias versiones de Bank Marketing. Registrar el archivo, las dimensiones y el diccionario efectivamente usados; no copiar cantidades de otra versión. El significado de los códigos de ausencia de contacto previo también debe verificarse. Fuente de referencia: [UCI, Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing).

## 3. EDA que cambie una decisión

Hacer el análisis que guía decisiones sobre entrenamiento, preservando test para el cierre.

| Qué mirar | Pregunta para el TP | Decisión posible, a verificar |
| --- | --- | --- |
| Frecuencias de `yes/no` | ¿Cuántos positivos hay? | Elegir métricas que expongan errores sobre positivos. |
| Nulos y categorías como `unknown` | ¿Ausencia real o categoría informativa? | Imputar o conservar una categoría explícita. |
| Variables numéricas | ¿Tienen escalas y valores extremos distintos? | Justificar escalado para métodos basados en distancias. |
| Variables categóricas | ¿Existe un orden real? | Evitar imponer un orden arbitrario a categorías nominales. |
| Tasas de aceptación por grupo | ¿Hay diferencias y con cuántos casos se sostienen? | Interpretar patrones sin confundir grupos pequeños con evidencia fuerte. |
| Variables redundantes | ¿Aportan información repetida? | Considerar su efecto sobre supuestos y distancias. |
| Disponibilidad temporal | ¿Se conoce la variable al predecir? | Excluir información futura. |

Estas son preguntas para analizar, no hallazgos sobre el dataset. Para cada gráfico útil, escribir una conclusión y la decisión que fundamenta.

## 4. Separar entrenamiento, validación y test

La consigna exige dividir antes de ajustar transformaciones. El escalado, la imputación y la codificación deben aprenderse dentro del pipeline de entrenamiento.

```text
Datos originales
    ├── Entrenamiento
    │     └── K folds: comparar modelos e hiperparámetros
    │           En cada iteración:
    │           ajustar preprocesamiento + modelo en K−1 folds
    │           evaluar en el fold reservado
    └── Test reservado: evaluar una vez cerradas las decisiones
```

Como propuesta inicial, usar una división estratificada y cinco folds estratificados si hay suficientes positivos. La estratificación mantiene aproximadamente la proporción de clases. Usar las mismas particiones para comparar modelos. Si existen clientes repetidos o una estructura temporal que impide tratar las filas como independientes, revisar la estrategia de separación. [Documentación de validación cruzada](https://scikit-learn.org/stable/modules/cross_validation.html).

**Separar train/test no alcanza si después se ajusta el preprocesamiento con todo train antes de la validación cruzada.** En ese caso cada fold de validación ya influyó en las transformaciones.

La unidad que entra a la validación debe ser el pipeline completo. Ajustar cada transformación con el subconjunto de entrenamiento del fold y aplicarla al subconjunto de validación sin volver a ajustarla. Lo mismo vale para selección de variables aprendida a partir de datos. [Prevención de data leakage](https://scikit-learn.org/stable/common_pitfalls.html).

## 5. Los cuatro modelos

### Naive Bayes

Aplica Bayes suponiendo independencia de las variables **condicionada a la clase**:

$$
\hat y=\arg\max_c P(y=c)\prod_{j=1}^{p}P(x_j\mid y=c).
$$

Aprende la frecuencia de cada clase y distribuciones por variable y clase. Es rápido y sirve como referencia inicial.

La variante importa. `GaussianNB` supone distribuciones gaussianas por variable dentro de cada clase; `CategoricalNB` modela categorías; `BernoulliNB`, variables binarias. La consigna no impone una variante.

Para datos mixtos hay que explicar la representación elegida. Aplicar GaussianNB a indicadores one-hot es una aproximación: esos indicadores no son gaussianos. Tampoco estandarizar una variable vuelve gaussiana su distribución.

Al interpretar resultados, revisar dependencia entre variables dentro de cada clase y adecuación de las distribuciones. Incumplir supuestos puede perjudicar al modelo, pero no permite anticipar su desempeño sin medirlo. Sus probabilidades pueden ser poco fiables aunque clasifique razonablemente.

Fuente complementaria: [Naive Bayes en Scikit-learn](https://scikit-learn.org/stable/modules/naive_bayes.html).

### SVM

Busca una separación con margen amplio, permitiendo violaciones del margen. Los vectores soporte determinan la frontera. Con kernel lineal la frontera es lineal; con RBF puede representar relaciones no lineales.

- `C` pequeño penaliza menos las violaciones y aumenta la regularización.
- `C` grande penaliza más esas violaciones y puede favorecer un ajuste excesivo.
- En RBF, `gamma` grande hace más local la influencia de cada muestra.

Escalar las variables numéricas es relevante porque la escala afecta la geometría y el kernel. Una propuesta de curva es probar `C = 0.01, 0.1, 1, 10, 100`, manteniendo explícitos los demás parámetros. Son valores iniciales, no valores óptimos.

Para ROC AUC se pueden usar scores de `decision_function`; no hace falta convertirlos en probabilidades. El costo de entrenamiento también puede limitar la búsqueda.

Fuente complementaria: [SVM en Scikit-learn](https://scikit-learn.org/stable/modules/svm.html).

### KNN

Clasifica según las etiquetas de los vecinos más cercanos. Conserva ejemplos de entrenamiento y calcula cercanía al predecir.

$$
d(x,z)=\sqrt{\sum_j(x_j-z_j)^2}
$$

Con distancia euclídea, una variable de gran escala puede dominar la suma. Por eso hay que justificar escalado y codificación.

- Pocos vecinos producen fronteras sensibles al ruido y mayor riesgo de sobreajuste.
- Muchos vecinos suavizan la frontera y pueden perder patrones locales.
- `weights='distance'` da más peso a vecinos cercanos; `uniform` los trata igual.

Propuesta de curva: `n_neighbors = 1, 3, 5, 11, 21, 51`, siempre menores que el tamaño de entrenamiento de cada fold. Revisar el efecto de muchas dimensiones después de codificar categorías y de mayorías locales de la clase negativa. Predecir puede ser costoso porque requiere buscar vecinos.

Fuente complementaria: [Vecinos más cercanos en Scikit-learn](https://scikit-learn.org/stable/modules/neighbors.html).

### Random Forest

Combina árboles entrenados con aleatoriedad en las muestras y en las variables candidatas a cada división. Esa diversidad reduce la dependencia entre árboles y permite reducir la varianza al agregarlos. En Scikit-learn se promedian sus probabilidades de clase.

Captura relaciones no lineales e interacciones. No depende de distancias, por lo que el escalado numérico no es necesario del mismo modo que en SVM o KNN.

- `max_depth` limita la profundidad y complejidad de cada árbol.
- `min_samples_leaf` evita hojas sostenidas por muy pocos ejemplos.
- `n_estimators` controla cuántos árboles se agregan y el costo computacional.

Propuesta de curva: `max_depth = 2, 4, 8, 16, 32`, con los demás parámetros fijos. Aumentar el número de árboles no equivale a aumentar su profundidad; no interpretar automáticamente "más árboles" como "más overfitting".

Fuente complementaria: [Random Forest en Scikit-learn](https://scikit-learn.org/stable/modules/ensemble.html#forest).

## 6. Elegir dos métricas y explicar qué errores importan

Con `yes` como positivo:

| Resultado | Interpretación |
| --- | --- |
| TP | Se predice aceptación y el cliente acepta. |
| FP | Se predice aceptación y el cliente no acepta. |
| FN | Se predice rechazo y el cliente acepta. |
| TN | Se predice rechazo y el cliente no acepta. |

Para priorizar llamadas, FP representa recursos destinados a un contacto que no convierte; FN, una oportunidad que el modelo dejaría fuera. Su importancia relativa depende del uso. La consigna no da costos numéricos.

$$
\mathrm{Precision}=\frac{TP}{TP+FP},\qquad
\mathrm{Recall}=\frac{TP}{TP+FN}
$$

Precision responde qué proporción de los seleccionados acepta. Recall responde qué proporción de quienes aceptan se identifica.

$$
F_1=\frac{2TP}{2TP+FP+FN},\qquad
\mathrm{Accuracy}=\frac{TP+TN}{TP+TN+FP+FN}.
$$

Si predominan los negativos, una accuracy alta puede ocultar que no se detecta ningún positivo. Calcular como referencia qué accuracy tendría predecir siempre la clase mayoritaria, sin inventar el porcentaje.

**Propuesta para el TP: F1 y ROC AUC.** F1 resume precision y recall para la decisión concreta de clasificación. ROC AUC evalúa la capacidad de ordenar positivos por encima de negativos al variar el umbral. Usar F1 como criterio principal y AUC como información complementaria es una elección defendible si se quiere equilibrar oportunidades detectadas y contactos improductivos. No significa que FP y FN tengan el mismo costo económico.

La clase 4 menciona F1 y el apunte explica su fórmula; ROC AUC se desarrolla con más detalle. Otra elección válida es precision y recall, acompañadas de una regla explícita para resolver su compromiso.

Ejemplo ilustrativo: con `TP=40`, `FP=60`, `FN=10`, precision es 0,40, recall es 0,80 y F1 es aproximadamente 0,53. Detectar muchos positivos no garantiza que la lista de contactos sea eficiente.

ROC usa $TPR=Recall$ y $FPR=FP/(FP+TN)$. El AUC requiere scores, no etiquetas finales 0/1. Una buena ordenación no garantiza un buen umbral ni probabilidades calibradas.

El umbral también se elige en validación. El apunte resume que al bajarlo aumenta recall y suele bajar precision. La precisión puede fluctuar en una muestra concreta; el descenso no es una garantía matemática. Esta precisión no cambia el compromiso práctico explicado en clase.

Fuente local: [Clase 4, métricas de evaluación](ML%20Clase%204%20-%20Regresión%20Logística%20y%20Métricas%20de%20Evaluación.md).

## 7. Curvas de validación y selección

Para cada valor del hiperparámetro, entrenar y evaluar mediante CV. Graficar el valor en el eje horizontal y el score en el vertical, con curvas de entrenamiento y validación, más dispersión entre folds.

| Patrón | Lectura posible |
| --- | --- |
| Ambos scores bajos | Underfitting, representación insuficiente o información poco predictiva. |
| Entrenamiento alto y validación bastante menor | Indicio de overfitting. |
| Validación alta y relativamente estable | Región candidata para elegir. |
| Diferencias pequeñas frente a la dispersión | Evidencia débil para declarar un ganador. |

Una curva de validación varía un hiperparámetro; una curva de aprendizaje varía la cantidad de datos. El TP pide la primera. Si se cambia más de un parámetro simultáneamente, no se puede atribuir el efecto a uno solo.

Elegir con validación y la regla de métricas fijada. El mejor score de una búsqueda puede ser optimista porque se usó para seleccionar; el test reservado permite la evaluación final. Fuente: [Curvas de validación](https://scikit-learn.org/stable/modules/learning_curve.html).

## 8. Cerrar el modelo y presentar resultados

1. Registrar qué variables, transformaciones y particiones se utilizaron.
2. Comparar los cuatro modelos con las dos métricas y la misma estrategia de validación.
3. Mostrar las curvas de SVM, KNN y RF y justificar la selección.
4. Cerrar modelo, hiperparámetros y cualquier umbral elegido.
5. Ajustar el pipeline elegido con todo entrenamiento.
6. Evaluarlo en test y reportar ambas métricas, matriz de confusión y cantidad de ejemplos.
7. Explicar qué errores quedan y qué limita la generalización a campañas futuras.

El desempeño de test es una estimación bajo condiciones parecidas a las de esos datos. No asegura el mismo resultado si cambian la población o la campaña. Si se vuelve a elegir el modelo mirando test, ese conjunto deja de ser una evaluación independiente.

### Guion sugerido para los 10 minutos

| Tiempo | Contenido |
| --- | --- |
| 1 minuto | Objetivo, clase positiva y momento de predicción. |
| 2 minutos | EDA y decisiones de preprocesamiento. |
| 1 minuto | Separación de datos, CV y métricas. |
| 3 minutos | Comparación y curvas de validación. |
| 2 minutos | Modelo elegido y resultados finales. |
| 1 minuto | Limitaciones y conclusiones. |

La consigna recomienda gráficos y exige incluir números en las slides. Mostrar los resultados calculados, diferenciando validación y test.

## Preguntas para preparar la defensa

- ¿Qué dato conoce el modelo al ejecutarse y cuál estaría usando información futura?
- ¿Qué se vuelve a ajustar dentro de cada fold?
- ¿Por qué estas dos métricas sirven para priorizar contactos?
- ¿Qué cambia al aumentar `C`, el número de vecinos o la profundidad?
- ¿Qué observación del EDA ayuda a explicar el desempeño de cada modelo?
- ¿Qué supuesto hace la variante de Naive Bayes elegida?
- ¿Qué parte de la curva muestra sobreajuste y con qué evidencia?
- ¿Por qué el score final de test no se usó para elegir?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Machine Learning)**

- [Clase 2, datos y overfitting](ML%20Clase%202%20-%20Datos,%20variables,%20overfitting%20y%20métricas.md) — fundamento de la separación de datos y la generalización.
- [Clase 3, EDA y selección de variables](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md) — preparación de variables y decisiones guiadas por los datos.
- [Clase 4, métricas de clasificación](ML%20Clase%204%20-%20Regresión%20Logística%20y%20Métricas%20de%20Evaluación.md) — fuente local para errores, umbrales, precision, recall y ROC AUC.
- [Clase 6, GDA y Naive Bayes](ML%20Clase%206%20-%20GDA%20y%20Naive%20Bayes.md) — apunte a consultar para contrastar los supuestos probabilísticos.
- [Clase 7, árboles de decisión](ML%20Clase%207%20-%20Arboles%20de%20decision.md) — apunte a consultar para profundizar la base de Random Forest.
- [Clase 8, SVM](ML%20Clase%208%20-%20SVM.md) — apunte a consultar para margen, kernels y regularización.
- [Clase 9, aprendizaje basado en instancias](ML%20Clase%209%20-%20Aprendizaje%20Basado%20en%20Instancias.md) — apunte a consultar para vecinos y distancias.
- [TP1, Insurance](ML%20TP1%20-%20Insurance.md) — antecedente de entrenamiento y evaluación, ahora aplicado a un target categórico.

<!-- notas-relacionadas:fin -->
