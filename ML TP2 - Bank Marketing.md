---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: 2026-10-06
Materia: "[[Machine Learning.base|Machine Learning]]"
temas:
  - TP2
  - Clasificación supervisada
  - Hiperparámetros
  - Curvas de validación
  - Bank Marketing
  - Pipeline
  - Validación cruzada
  - Data leakage
  - AUC y recall
  - Umbral
  - Random Forest
  - KNN
  - SVM
  - Naive Bayes
  - Deriva temporal
---
# ML TP2 - Bank Marketing

[Machine Learning](Categories/Machine%20Learning.base)

## Resumen del trabajo

Con datos que se conocen **antes** de llamar, ordenar a los clientes según su propensión a contratar un plazo fijo, para que el banco llame primero a los más probables. Se compararon Naive Bayes, SVM, KNN y Random Forest, se eligió uno con validación cruzada y se midió una sola vez en test. El resultado sirve para una mezcla histórica parecida a la evaluada; no demuestra rendimiento en campañas futuras.

Para cada modelo se graficó el AUC de train y de validación en función de un hiperparámetro de complejidad:

| Modelo | Qué se ajustó | Elegido | AUC CV |
|---|---|---|---:|
| Random Forest | profundidad y cantidad de árboles | profundidad 10, 400 árboles | **0,798** |
| KNN | `k` y pesos | `k = 321`, uniforme | 0,782 |
| Naive Bayes categórico | (sin ajuste) | | 0,780 |
| SVM | `C`, kernel y balanceo | poly, `C = 0,1`, `balanced` | 0,777 |
| Naive Bayes gaussiano | (sin ajuste) | | 0,763 |

- **Sobreajuste en RF**: sin límite de profundidad, train 0,999 y validación 0,766.
- **Sobreajuste en KNN**: con `k = 1`, train 0,968 y validación 0,620. Aumentar `k` suaviza.
- En SVM lo decisivo fue **balancear las clases**, no `C`.
- Ganó **Random Forest** en AUC y en recall (0,690).

**Resultado en test:** AUC 0,809 y recall 0,718, llamando al 27 % de los clientes. **Limitación principal:** entrenando sólo con 2008–2009, el AUC sobre 2010 cae de 0,748 a 0,678 (sección 9).

## 1. Qué problema estamos resolviendo

La salida es `y = yes/no`: si se contrató un depósito a plazo fijo. Es clasificación binaria supervisada. La acción asociada es priorizar llamadas. El modelo produce un score y una regla de umbral lo convierte en llamar o no llamar. [P02, p. 1]

Hay 41.188 registros, 20 atributos candidatos y una etiqueta. Se eliminaron 12 duplicados exactos de la copia de trabajo, quedando 41.176 filas. Sólo 4.639 son positivas, aproximadamente 11,3 %. El CSV original se conserva. [D03] (notebook, §§1–2)

**Conocimiento general aplicado:** predecir que alguien contratará no demuestra que llamarlo cause la contratación. Este TP no estima el efecto causal de una campaña. Tampoco demuestra rentabilidad, porque no tiene costos y ganancias reales.

> [!important] Supuesto de uso que falta cerrar para producción
> Excluir `duration` es indispensable, pero hay que verificar la disponibilidad de todos los atributos al decidir. `campaign` incluye el último contacto, y `contact` y `month` describen el contacto registrado. [D03] Para usar el modelo antes de una llamada habría que conocer su canal, mes y número de intento planificado. No afirmar que sirve automáticamente antes del primer contacto de cualquier campaña.

## 2. Qué datos usamos en cada etapa

```mermaid
flowchart TD
  A["41.188 registros"] --> B["Quitar 12 duplicados exactos"]
  B --> C["Split estratificado 80/20"]
  C --> D["Desarrollo: 32.940 filas"]
  C --> T["Test: 8.236 filas reservadas"]
  D --> E["EDA y decisiones de variables"]
  E --> V["5 folds: ajustar pipeline y comparar modelos"]
  V --> H["Elegir hiperparámetros y umbral OOF"]
  H --> F["Reentrenar con todo desarrollo"]
  F --> R["Evaluación final"]
  T --> R
  D --> X["Experimento temporal aparte"]
```

En este proyecto, **desarrollo** es todo el 80 % disponible para elegir y ajustar. Dentro de cada fold, aproximadamente 26.352 filas entrenan y 6.588 validan. No hay un tercer conjunto fijo llamado validación. Hay cinco turnos de validación dentro de desarrollo. El test tiene 928 positivos y desarrollo 3.711. [Notebook, §§2 y 5]

- **Entrenar:** aprender parámetros del preprocesamiento y del modelo.
- **Validar:** comparar decisiones con ejemplos que ese ajuste no usó al entrenar.
- **Testear:** estimar el rendimiento de la configuración final, sin seguir eligiendo a partir del resultado. [T02, p. 88] [T02, p. 89]

`random_state = 42` fija la aleatoriedad para reproducir el experimento; no vuelve correcto un diseño incorrecto. Se usaron cinco folds estratificados con mezcla aleatoria. Cinco y diez son valores usuales; acá el costo de SVM inclinó la decisión hacia cinco. [T02, p. 85] (notebook, §5)

### Qué protege el pipeline y qué no

Cada fold clona y ajusta **el pipeline entero**, incluyendo escalado y codificación. El `preview.fit_transform(X_dev)` del notebook sólo inspecciona dimensiones; la CV no usa esa matriz ya transformada, sino que recibe `X_dev` y reajusta las transformaciones. [Notebook, §§4–5]

**Inferencia metodológica:** el EDA y la selección de variables usan todo desarrollo, y se reutiliza la CV para elegir hiperparámetros. Por eso sus resultados son estimaciones de selección, con posible optimismo. Que los scores sean out-of-fold no convierte toda la búsqueda en una evaluación independiente. Test sigue siendo la evaluación separada del modelo elegido. Para medir todo el proceso de selección con CV haría falta anidar la selección en folds externos.

También hay una precisión sobre el relato original: antes del split se analizaron integridad, balance y períodos para decidir la partición. El EDA de variables para modelar se hizo después, sobre desarrollo. No decir que absolutamente todo el análisis usó sólo desarrollo.

## 3. Del EDA a las decisiones

El EDA tiene que cambiar una decisión del pipeline o la interpretación. [P02, p. 1] Estos son hallazgos del proyecto, no reglas universales. [Notebook, §§3 y 6; decisiones]

| Observación | Decisión tomada | Qué tenés que entender |
|---|---|---|
| `duration` sólo se conoce al terminar la llamada | Excluirla del modelo operativo | La disponibilidad importa más que su poder predictivo. |
| No hay NaN, pero sí `unknown` | Conservar la información del faltante | `isna()` no detecta códigos de ausencia. |
| `default = yes` aparece sólo dos veces en desarrollo | Crear `default_no`, 1 si consta `no` | El cero agrupa mora y desconocido; no dice que sean lo mismo. |
| `education = illiterate` tiene 18 ejemplos | Agrupar con `basic.4y` | Decisión práctica para una categoría rara, no equivalencia educativa. |
| `campaign` y `previous` tienen colas largas | Aplicar `log1p` | Comprime extremos y conserva ceros y orden; no vuelve normal una distribución. |
| `housing`, `loan`, `day_of_week` cambian poco la tasa de `yes` | Excluir y verificar por CV | Poca señal marginal no prueba ausencia de interacciones. |
| `pdays = 999` domina la columna | Excluir y comprobar su aporte por CV | 999 es un código, no una distancia real de 999 días. |
| Variables macro muy correlacionadas | Excluir `emp.var.rate`; conservar `euribor3m` y reincorporar `nr.employed` | Correlación alta no implica información idéntica. |
| Edad con tasa alta en jóvenes y mayores | Conservar `age` | Un patrón en U puede quedar oculto si se mira sólo un orden creciente de edad. |

`pdays` y `poutcome` se solapan, pero no son copias exactas: hay registros `failure` con `pdays = 999`. No defender su exclusión diciendo que son idénticos. La evidencia práctica es que agregar `pdays` no mejoró apreciablemente la CV de los modelos probados. [Decisiones, integridad y verificación de exclusiones]

`housing`, `loan` y `day_of_week` mejoraban el RF por defecto, pero no el RF ajustado: 0,7979 frente a 0,7984 de AUC. `nr.employed` mejoraba NB gaussiano en aproximadamente 0,007 y NB categórico en 0,004. Las pruebas corrigieron la primera propuesta del EDA. [Notebook, §§6 y 8.4]

### Por qué duration es leakage

La documentación advierte que sólo se conoce al finalizar la llamada. [D03] Incluirla cambia el problema: se evalúa con información que falta al decidir a quién llamar. En el benchmark, el RF por defecto sube de AUC 0,766 a 0,938. Es una comparación ilustrativa; el RF final ajustado es otro experimento, con AUC CV 0,798. No comparar 0,938 y 0,798 como si sólo cambiara una columna. [Notebook, §6.2]

## 4. Cómo se convierte una fila en datos para el modelo

La función `prepare_features` elimina las seis columnas excluidas, transforma `default`, agrupa la categoría educativa y aplica logaritmos. Después `make_pipeline` aplica las transformaciones aprendidas y el clasificador. [Notebook, §4]

| Tipo final | Columnas |
|---|---|
| Siete numéricas | `age`, `campaign`, `previous`, `cons.price.idx`, `cons.conf.idx`, `euribor3m`, `nr.employed` |
| Seis categóricas | `job`, `marital`, `education`, `contact`, `month`, `poutcome` |
| Una binaria | `default_no` |

En RF, KNN, SVM y NB gaussiano se estandarizan las numéricas y se codifican las categóricas con one-hot. El resultado tiene 46 columnas. One-hot evita inventar un orden entre trabajos o estados civiles. Estandarizar evita que una variable domine distancias sólo por su unidad. RF no necesita escalado, pero **el pipeline implementado sí lo incluye** por ser compartido. [Notebook, §4]

NB categórico usa otra representación: discretiza las numéricas en cinco cuantiles y codifica las categorías con enteros. Esos enteros son identificadores de categorías para ese modelo, no distancias. Los límites de cuantiles se aprenden dentro de cada fold. [Notebook, §§4 y 6]

**Ejemplo conceptual:** si escalás usando todo desarrollo antes de separar folds, la media ya incluye las filas que después llamás validación. Si lo hacés dentro del pipeline de cada fold, sólo el entrenamiento de ese fold determina la media. La consigna exige separar antes de aprender transformaciones. [P02, p. 1]

**Matiz:** aplicar una regla fija no aprende parámetros al ejecutarse, pero elegir esa regla mirando etiquetas sí es parte de la selección del modelo. El hecho de que `log1p` no ajuste nada no justifica decidir transformaciones mirando test.

## 5. AUC, recall, precisión y umbral

**AUC** evalúa el orden de los scores a través de los umbrales de la curva ROC. No significa porcentaje de aciertos. **Recall** pregunta qué fracción de los positivos detectamos. **Precisión** pregunta qué fracción de los seleccionados era positiva. [T04, p. 31] [T04, p. 51]

El modelo final dio esta matriz en test. Los números vienen del JSON de resultados y del notebook, §10.

| Decisión del modelo | Realmente yes | Realmente no |
|---|---:|---:|
| Llamar | TP = 666 | FP = 1.555 |
| No llamar | FN = 262 | TN = 5.753 |

- Recall: `666 / (666 + 262) = 71,8 %` de los interesados detectados.
- Precisión: `666 / (666 + 1555) = 30,0 %` de éxito entre los seleccionados.
- Especificidad: `5753 / (5753 + 1555) = 78,7 %` de los negativos descartados.
- Fracción seleccionada: `2221 / 8236 = 27,0 %`.
- Accuracy: `(666 + 5753) / 8236 = 77,9 %`. Es inferior al 88,7 % de decir siempre no, pero ese clasificador tiene recall cero.

Elegimos AUC para comparar el orden y recall para priorizar la recuperación de interesados. Que un falso negativo cueste más es **un supuesto del proyecto**, no un costo aportado por el banco. Se reporta precisión para mostrar cuánto trabajo genera recuperar esos positivos. [Notebook, §5]

### Cómo se eligió 0,084

Cada fila de desarrollo recibe un score out-of-fold, producido por un ajuste que no la incluyó en su entrenamiento. Se reúnen esos scores, se recorre la curva ROC y se elige el umbral con menor distancia al punto ideal: FPR cero y recall uno. Ese criterio está explícito en la clase. [T04, p. 52] (notebook, `closest_to_ideal_threshold`)

El valor guardado es `0.0839995148185361`, mostrado como **0,084**. Si el score lo alcanza, se selecciona al cliente. Con umbral por defecto, el RF ajustado tenía recall de desarrollo cercano a 0,230; con el elegido, 0,690. [Resultados exportados]

**Ejemplo didáctico inventado:** alguien con score 0,12 sería seleccionado con 0,084 y rechazado con 0,5. Es la misma predicción numérica, con distinta política de llamadas.

> [!important] Umbral geométrico no equivale a costo óptimo
> Minimizar distancia al ideal ROC balancea tasas de error. No incorpora precios reales ni garantiza un presupuesto de llamadas. Tampoco 0,084 se deduce automáticamente de que haya 11,3 % de positivos. Es el resultado empírico del criterio elegido. El score de RF no fue calibrado como probabilidad individual.

**Inferencia metodológica:** como el mismo conjunto OOF se usa para elegir y reportar el umbral, el recall de desarrollo puede ser optimista. Fijarlo antes de test evita seleccionar el umbral sobre el test; no elimina ese optimismo de desarrollo.

## 6. Qué aprende cada modelo y por qué cambió

### Naive Bayes

Combina la frecuencia de cada clase con la evidencia de los atributos, suponiendo independencia **dada la clase**. [T06, p. 38] NB gaussiano representa cada variable con una normal por clase; NB categórico cuenta frecuencias de valores discretos y usa suavizado de Laplace para evitar probabilidades cero. [Notebook, §§6–7]

GaussianNB recibe muchas columnas binarias, incompatibles con una normal literal. CategoricalNB se ajusta mejor a esa representación discreta y obtiene AUC 0,780 frente a 0,763. Es una interpretación compatible con los resultados, no una prueba de que toda la diferencia venga de un único supuesto. La correlación global de las macro tampoco demuestra por sí sola dependencia dentro de cada clase; hay que distinguir correlación marginal e independencia condicional.

### KNN

Guarda ejemplos y usa los vecinos más cercanos para predecir. Con pocos vecinos es sensible a particularidades locales; con muchos, suaviza. [T09, p. 29] Por eso necesita escalado y sufre cuando muchas columnas agregan distancia sin señal útil. [T09, p. 39]

Con `k = 1`, AUC train es 0,968 y validación 0,620. Con **321 vecinos y pesos uniformes**, validación llega a 0,782. Son aproximadamente 1,2 % del entrenamiento de un fold. La CV sostiene la elección; la superposición de clases ayuda a interpretarla, pero no prueba que 321 sea un valor necesario para cualquier dataset.

Sin `duration`, hay filas con predictores idénticos y respuestas opuestas. Un modelo determinista que recibe exactamente las mismas entradas no puede distinguirlas. Eso limita el ajuste de estas observaciones con estas variables; no demuestra un límite universal del problema.

### SVM

Busca una frontera con margen y permite violaciones. El kernel modifica la forma de la frontera; el balanceo modifica cuánto pesan las clases durante el ajuste. En la implementación de este TP, un `C` pequeño regulariza más. No confundirlo con la notación de presupuesto de holguras de otra diapositiva. [Notebook, §8.3; conflicto ya registrado entre T08, p. 30 y T08, p. 49]

Sin balanceo, validación rondaba 0,70–0,71. El elegido usa **kernel polinómico, `C = 0,1` y `class_weight='balanced'`**, con AUC 0,777. El kernel RBF quedó casi empatado. [Resultados exportados]

**Conocimiento general aplicado:** balancear pondera el costo de errores durante el entrenamiento; cambiar el umbral actúa después sobre scores ya aprendidos. No son la misma intervención. La ponderación puede cambiar el orden y por eso mejorar AUC; mover sólo el umbral no cambia AUC.

### Random Forest

Combina árboles entrenados con muestras con reposición y subconjuntos aleatorios de variables. El pipeline usa su score de `predict_proba` y luego el umbral elegido. Un árbol puede representar cortes distintos para jóvenes y mayores, y condicionar un corte a preguntas anteriores. Eso permite no linealidades e interacciones. [Notebook, §§7–10; guía del proyecto]

Sin limitar profundidad, AUC train es 0,999 y validación 0,766. Con **profundidad 10 y 400 árboles**, validación es 0,798. La profundidad controla cuánto puede especializarse cada árbol; el número de árboles estabiliza la agregación. Más árboles no reemplazan el control de profundidad.

La capacidad para representar esos patrones ayuda a interpretar el resultado. No se hizo un experimento causal que demuestre exactamente por qué ganó RF.

## 7. Leer las curvas sin memorizar números

![Curvas de validación de RF y KNN](Attachments/ML-TP2-curvas-validacion.png)

Gráfico del proyecto, contrastado con la exportación. La curva de profundidad de RF usa 100 árboles; después se ajustó su cantidad. El AUC de train se calcula sobre una muestra de 5.000 filas de entrenamiento de cada fold. [Notebook, §§5 y 8]

En el panel izquierdo, aumentar profundidad mejora train constantemente, pero validación deja de mejorar y cae. Ésa es la evidencia de sobreajuste. Con profundidad muy baja ambas curvas son menores: el modelo es menos flexible. En KNN la dirección de complejidad se invierte: **aumentar k suaviza**. [T07, p. 50] [T09, p. 29]

| Modelo final de cada familia | AUC CV, media ± desvío entre folds | Recall con umbral OOF |
|---|---:|---:|
| RF, profundidad 10, 400 árboles | 0,798 ± 0,009 | 0,690 |
| KNN, 321, uniforme | 0,782 ± 0,010 | 0,671 |
| NB categórico | 0,780 ± 0,009 | 0,682 |
| SVM, poly, C 0,1, balanced | 0,777 ± 0,009 | 0,685 |
| NB gaussiano | 0,763 ± 0,010 | 0,683 |

Fuente: `resultados_ajustados` del JSON. El ± es desvío entre folds, **no** un intervalo de confianza del 95 %. No se realizó aquí una prueba formal de superioridad estadística. RF tiene la mayor media observada entre estas configuraciones.

### Cómo se lee una curva de validación

| Patrón | Lectura posible |
| --- | --- |
| Ambos scores bajos | Underfitting, representación insuficiente o información poco predictiva. |
| Entrenamiento alto y validación bastante menor | Indicio de overfitting. |
| Validación alta y relativamente estable | Región candidata para elegir. |
| Diferencias pequeñas frente a la dispersión | Evidencia débil para declarar un ganador. |

Una curva de validación varía un hiperparámetro; una curva de aprendizaje varía la cantidad de datos. El TP pide la primera. Si se cambia más de un parámetro simultáneamente, no se puede atribuir el efecto a uno solo.

## 8. Qué significa el resultado final

Se reentrena el pipeline elegido con las 32.940 filas de desarrollo y se evalúa en las 8.236 de test. [T02, p. 88] (notebook, §10)

| Métrica | Test | Intervalo bootstrap 95 % |
|---|---:|---:|
| AUC | 0,809 | 0,791 a 0,826 |
| Recall | 0,718 | 0,691 a 0,746 |
| Precisión | 0,300 | 0,281 a 0,317 |

**Traducción retrospectiva:** seleccionando el 27 % de este test se recupera el 71,8 % de sus positivos históricos, y el 30 % de los seleccionados son positivos. Es una simulación sobre etiquetas registradas, no una campaña nueva ejecutada.

Se hicieron 1.000 remuestreos con reposición de las filas de test, manteniendo fijo modelo y umbral. **Conocimiento general aplicado:** esto describe incertidumbre de muestreo de esa evaluación, condicionada al modelo; no incluye repetir toda la selección y entrenamiento, ni garantiza rendimiento bajo cambio temporal. Que el test dé 0,809 frente a CV 0,798 es compatible con variabilidad y con reentrenar sobre más datos; no prueba una mejora general.

Detalle para leer los archivos: el promedio de AUC por fold de RF es 0,798449; el AUC calculado juntando todos los scores OOF es 0,797780. Ambos se redondean a 0,798, pero son agregaciones distintas.

## 9. La limitación temporal y cómo defenderla

El dataset mezcla mayo de 2008 a noviembre de 2010 y sus filas están ordenadas por fecha. [D03] La partición aleatoria pone ejemplos de los distintos períodos a ambos lados. Por eso responde a una pregunta sobre una **mezcla histórica semejante**.

No decir que la consigna obliga a mezclar aleatoriamente: pide k-fold sobre entrenamiento y cuidado con leakage, pero no impone `shuffle=True`. [P02, p. 2] El cambio temporal no invalida un split temporal; justamente puede ser lo que interesa medir si el destino es una campaña futura.

El experimento adicional toma sólo desarrollo: entrena con 31.275 filas de 2008–2009 y evalúa en 1.665 de 2010. [Notebook, §11]

| Evaluación sobre las mismas filas de 2010 | AUC | Seleccionados con 0,084 |
|---|---:|---:|
| Scores OOF de CV aleatoria, cuyos entrenamientos incluyen otras filas de 2010 | 0,748 | 100 % |
| Entrenamiento sólo con 2008–2009 | 0,678 | 100 % |

La comparación más directa es **0,748 contra 0,678 sobre 2010**. Comparar 0,809 de todo test con 0,678 cambia tanto entrenamiento como población evaluada. El umbral selecciona al 100 % en ambos escenarios de 2010; no atribuirlo exclusivamente al entrenamiento temporal.

Las macro y `month` suman 59,1 % de importancia por reducción de impureza. Eso indica uso predictivo del contexto, no causalidad ni porcentaje de decisiones explicadas. Además, en 2010 `nr.employed` queda fuera del rango de 2008–2009. **Interpretación:** el cambio de distribución ayuda a entender por qué una evaluación aleatoria no alcanza para prometer rendimiento futuro. No se aisló experimentalmente la responsabilidad de cada variable.

**Frase defendible:** “Elegimos una evaluación aleatoria estratificada para comparar sobre la mezcla histórica. Su alcance es limitado. El experimento temporal mostró peor ranking y un umbral que selecciona a todos, así que falta validar y ajustar la política para una campaña futura”.

## 10. Dónde mirar en el notebook si te preguntan por el código

| Pregunta | Sección o función |
|---|---|
| ¿Cómo hicieron el split? | §2, `train_test_split` |
| ¿Dónde eliminan duration y transforman categorías? | §4, `prepare_features` |
| ¿Dónde se aprende el escalado por fold? | §4, `make_pipeline`; §5, `clone(pipeline).fit(...)` |
| ¿Cómo obtienen scores de SVM y RF? | §5, `positive_scores`: probabilidades o `decision_function` |
| ¿Cómo guardan predicciones de validación? | §5, `cross_validate_scores`, arreglo `oof` |
| ¿Cómo eligen el umbral? | §5, `closest_to_ideal_threshold` |
| ¿Cómo eligen complejidad? | §8, `validation_curve_auc` y comparación de curvas |
| ¿Dónde evalúan test? | §10, `final_pipeline`, `test_scores`, `test_pred` |
| ¿Dónde miden incertidumbre? | §10, remuestreos bootstrap |
| ¿Dónde prueban el futuro? | §11, experimento con años reconstruidos |

No hace falta ejecutar de nuevo todo el entrenamiento para estudiar los resultados guardados. La reproducción completa tiene instrucciones y dependencias en el README del proyecto.

## 11. Preguntas de repaso

> [!question]- ¿Por qué el modelo puede tener peor accuracy que “siempre no” y ser útil?
> Porque la clase negativa domina. Nuestro modelo encuentra 666 positivos; “siempre no” encuentra cero. Aceptamos falsos positivos para recuperar interesados.

> [!question]- ¿Es lo mismo mover el umbral que reentrenar SVM con pesos de clase?
> No. El umbral modifica decisiones sobre scores existentes; los pesos modifican el aprendizaje y pueden cambiar el ranking.

> [!question]- ¿Qué se filtra si escalo antes de hacer los folds?
> Información de las filas de validación entra en las medias y desvíos usados al entrenar. Se evita ajustando el preprocesamiento dentro de cada fold.

> [!question]- ¿El umbral 0,084 garantiza la mejor ganancia?
> No. Minimiza una distancia en ROC sobre desarrollo. Faltan costos reales, capacidad de llamadas y validación de la política.

> [!question]- ¿OOF significa que toda la evaluación está libre de optimismo?
> No. Cada ajuste no vio esa fila, pero se usaron resultados y etiquetas de desarrollo para elegir variables, configuración y umbral. La selección reutiliza información.

> [!question]- ¿Por qué sirve aumentar k en KNN y limitar profundidad en RF?
> Ambos reducen la capacidad de ajustarse a particularidades pequeñas de train. La evidencia es la mejora de validación mientras se reduce la brecha con train.

> [!question]- ¿Por qué no alcanza con que dos variables estén correlacionadas para borrar una?
> Pueden aportar información adicional al combinarse con otras. La comparación por CV hizo reincorporar `nr.employed`.

> [!question]- ¿El AUC 0,809 implica acertar 80,9 % de los clientes?
> No. Resume ranking a través de umbrales. La accuracy de la decisión concreta fue 77,9 %.

> [!question]- Si sólo pudiera llamar a 1.000 clientes, ¿qué cambiaría?
> Como propuesta, seleccionaría los 1.000 de mayor score y mediría precisión y recall a esa capacidad. AUC global no garantiza ser el mejor modelo justo en ese tramo.

> [!question]- ¿Qué habría que hacer antes de usarlo en una campaña nueva?
> Verificar atributos disponibles al decidir, evaluar con separación temporal, revisar calibración y elegir política de llamadas según costos o capacidad. Son mejoras propuestas, no trabajo ya realizado.

> [!question]- ¿Por qué no hicieron un split temporal si los datos están ordenados por fecha?
> Elegimos estimar rendimiento sobre una mezcla histórica similar mediante split aleatorio estratificado. No era obligatorio: la consigna pide k-fold, pero no obliga a shuffle. Un split temporal sería apropiado para evaluar campañas futuras, precisamente porque hay cambio de distribución. Medimos esa limitación aparte usando sólo desarrollo.

> [!question]- ¿Por qué 20 % de test y no 10 % como en el TP1?
> Porque con 11 % de positivos, un test de 10 % tendría unos 464 positivos. Con 20 % hay 928, y el recall y la precisión se estiman con menos variabilidad. Desarrollo sigue teniendo 32.940 filas.

> [!question]- ¿Por qué 5 folds y no 10?
> El material menciona 5 o 10 como valores usuales. [T02, p. 85] Con 33 mil filas, cada fold de validación tiene unos 742 positivos, suficiente para estimar AUC y recall. El límite práctico fue SVM: cada ajuste tarda hasta tres minutos.

> [!question]- ¿Por qué AUC y recall? ¿Por qué no F1?
> AUC porque el objetivo es ordenar clientes para priorizar llamadas, y no depende del umbral. Recall porque el error más caro es no llamar a quien habría contratado. F1 aparece nombrado en la clase 4 pero no se desarrolla. [T04, p. 24] Además, F1 le da el mismo peso a precisión y recall, y nosotros priorizamos recall. La precisión la reportamos igual, como contexto.

> [!question]- ¿Cómo eligieron el umbral? ¿No es leakage elegirlo con los mismos datos?
> Con las predicciones out-of-fold de desarrollo: cada cliente recibe el score de un modelo que no lo vio. Elegimos el punto de la curva ROC más cercano a (0, 1), el criterio de la clase. [T04, p. 52] Se fijó antes de mirar test. Esto evita elegirlo sobre test, aunque el recall de desarrollo puede ser optimista por elegir y medir el umbral sobre los mismos scores OOF.

> [!question]- ¿Por qué el umbral es tan bajo (0,084)?
> Porque ése fue el mínimo empírico del criterio ROC en desarrollo. La prevalencia influye en los scores, pero no determina por sí sola el valor óptimo. Con el umbral 0,5, el recall del RF ajustado es 0,23: se escaparía más de tres de cada cuatro interesados.

> [!question]- Si `duration` mejora tanto, ¿por qué no usarla?
> Porque se conoce al terminar la llamada, cuando el resultado ya se sabe. El modelo tiene que decidir antes de llamar. Usarla sería leakage: el 0,938 de AUC no es alcanzable en la práctica. [D03]

> [!question]- ¿Cómo evitaron el leakage en el preprocesamiento?
> Las transformaciones que aprenden de los datos (escalado, one-hot, discretización) están dentro del pipeline y se ajustan en cada fold sólo con su entrenamiento. Las transformaciones fijas no aprenden parámetros. Test se separó antes del EDA. [T02, pp. 94, 96]

> [!question]- ¿Por qué dejar `unknown` como categoría en vez de imputar o eliminar?
> Porque es informativo: `default = unknown` acepta 5,3 % frente a 12,8 % de `default = no`. Eliminar esas filas habría tirado el 21 % de los datos, e imputar con la moda habría borrado la señal. La documentación admite tratarlo como categoría. [D03]

> [!question]- ¿Por qué `default = yes` se agrupó con `unknown`?
> Porque había 2 filas en desarrollo: hay evidencia muy escasa para estimar esa categoría por separado. La variable quedó como "consta que no está en mora". Un cliente en mora no puede quedar del lado de `no`, así que se agrupa con `unknown`.

> [!question]- Si `nr.employed` y `euribor3m` tienen correlación 0,94, ¿por qué dejaron las dos?
> El EDA proponía excluir `nr.employed`, pero la verificación por CV mostró que agregarla mejora Naive Bayes (+0,007 el gaussiano, +0,004 el categórico) sin afectar a RF ni a KNN. Aporta información propia, así que la reincorporamos. `emp.var.rate` no sumaba nada encima y quedó afuera.

> [!question]- ¿No es exagerado `k = 321` en KNN?
> Con 26 mil clientes de entrenamiento por fold, 321 vecinos son el 1,2 %. La curva favoreció un vecindario amplio, compatible con clases superpuestas: sin `duration`, el 20,5 % de los clientes comparte exactamente sus predictores con otro, y 1.067 tienen un "gemelo" con la respuesta opuesta. Validación queda prácticamente igual entre `k = 161` y `k = 1281`.

> [!question]- ¿Por qué KNN con ponderación por distancia tiene AUC de train 0,999?
> Porque cada punto de entrenamiento es su propio vecino a distancia 0, con peso máximo, así que el modelo memoriza train. En validación rinde peor (0,748) que con pesos uniformes (0,782).

> [!question]- ¿Por qué SVM rindió tan mal sin balancear clases?
> SVM no estima probabilidades: busca un margen. Con 11 % de positivos y clases muy superpuestas, la solución favorece a la clase mayoritaria y el score ordena mal. Con `class_weight = balanced`, un error en un positivo pesa unas 8 veces más que en un negativo, y el AUC sube de 0,71 a 0,777.

> [!question]- ¿Qué significa `C`?
> En scikit-learn es el costo de violar el margen: un `C` chico regulariza más. Coincide con la diapositiva del kernel RBF. [T08, p. 49] La formulación del margen tolerante usa `C` como presupuesto de holguras, con el sentido opuesto. [T08, p. 30] En la curva, `C` grande sube train y baja validación: sobreajuste.

> [!question]- ¿Por qué Naive Bayes categórico le gana al gaussiano?
> Porque 39 de las 46 columnas son binarias y las numéricas son asimétricas: el supuesto de normalidad no se cumple. El categórico discretiza y estima frecuencias con Laplace, que se ajusta mejor a datos discretos. [T06, p. 43] Los dos suponen independencia condicionada a la clase. La correlación global de las macro sugiere revisarla, pero por sí sola no demuestra dependencia dentro de cada clase.

> [!question]- ¿Por qué test dio mejor que la validación cruzada?
> 0,809 contra 0,798 está dentro de la variabilidad. El desvío entre folds es 0,009 y el intervalo bootstrap de test va de 0,791 a 0,826. No cambiamos nada después de mirar test.

> [!question]- ¿Qué es el intervalo bootstrap?
> Remuestreamos con reposición las 8.236 filas de test 1.000 veces y recalculamos las métricas sin reentrenar. Los percentiles 2,5 y 97,5 forman el intervalo reportado, condicionado al modelo fijo y a esa población. No cubre cambio temporal ni repetir toda la selección.

> [!question]- ¿Cómo se lee la importancia de variables?
> Es la reducción de impureza acumulada en los cortes donde se usa cada variable. [T07, p. 71] Tiende a favorecer a las numéricas con muchos valores, así que el orden es orientativo. Lo robusto es la conclusión de que el contexto macro y el mes pesan mucho.

> [!question]- Entonces, ¿el modelo sirve para una campaña nueva?
> Sirve para clientes parecidos a los de 2008–2010. Para una campaña futura habría que validar temporalmente, reentrenar con datos recientes y recalibrar el umbral. Sin eso, como muestra el experimento, el umbral puede quedar inútil.

> [!question]- ¿Por qué no usaron oversampling o SMOTE?
> No está en el material de la materia. Trabajamos el desbalance con métricas que no se engañan (AUC y recall), con el umbral elegido por validación y, en SVM, con `class_weight`.

### Qué no demuestra el trabajo

- El análisis no usó sólo desarrollo en todo momento: integridad, balance y períodos se miraron antes del split.
- El modelo no prueba que llamar **cause** la contratación ni que la campaña sea rentable: no hay diseño causal ni costos reales.
- La consigna pide k-fold, pero no obliga a mezclar al azar: el split aleatorio fue una decisión.

## Fuentes y trazabilidad

Versión de estudio del 06/10/2026, basada en el repositorio `machine-learning`, commit `b42131f`. Los resultados se contrastaron con el código y la exportación guardada; no se volvió a entrenar el notebook. Las explicaciones marcadas como inferencia son interpretaciones, no resultados experimentales adicionales.

- [Notebook, implementación y resultados](../proyectos_itba/machine_learining/TP/machine-learning/entregas/tp2-bank-marketing/tp2_bank_marketing.ipynb).
- [Resultados exportados](../proyectos_itba/machine_learining/TP/machine-learning/entregas/tp2-bank-marketing/resultados_presentacion.json).
- [Decisiones del proyecto](../proyectos_itba/machine_learining/TP/machine-learning/entregas/tp2-bank-marketing/decisiones.md).
- [Guía original paso a paso](../proyectos_itba/machine_learining/TP/machine-learning/wiki/repaso/tp2-resolucion-paso-a-paso.md).
- [Presentación PDF](../proyectos_itba/machine_learining/TP/machine-learning/entregas/tp2-bank-marketing/presentacion_tp2_bank_marketing.pdf).

Los IDs siguientes son los del catálogo del repositorio. Las páginas son las del PDF. Los enlaces apuntan a los originales fuera del vault.

- Dataset: [UCI, Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing).
- [T01] [Introducción al Aprendizaje Automático](../proyectos_itba/machine_learining/TP/machine-learning/material/catedra/teoria/Clase%201.%20Introducci%C3%B3n%20al%20Aprendizaje%20Autom%C3%A1tico.pdf).
- [T02] [Datos, variables, overfitting y métricas](../proyectos_itba/machine_learining/TP/machine-learning/material/catedra/teoria/Clase%202%20Datos%2C%20variables%2C%20overfitting%20y%20m%C3%A9tricas.pptx.pdf).
- [T03] [EDA, feature selection, regularización y métricas](../proyectos_itba/machine_learining/TP/machine-learning/material/catedra/teoria/Clase%203.%20EDA%2C%20Feature%20selection%2C%20Regularizaci%C3%B3n%20y%20M%C3%A9tricas.pdf).
- [T04] [Regresión logística y métricas de evaluación](../proyectos_itba/machine_learining/TP/machine-learning/material/catedra/teoria/Clase%204.%20Regresi%C3%B3n%20Log%C3%ADstica%2C%20M%C3%A9tricas%20de%20Evaluaci%C3%B3n.pdf).
- [T06] [GDA y Naive Bayes](../proyectos_itba/machine_learining/TP/machine-learning/material/catedra/teoria/Clase%206.%20GDA%20y%20Naive%20Bayes%20%28WIP%20%29.pptx%20%284%29.pdf).
- [T07] [Árboles de decisión y Random Forest](../proyectos_itba/machine_learining/TP/machine-learning/material/catedra/teoria/Clase%207%20-%20%C3%81rboles%20de%20decisi%C3%B3n%20y%20Random%20Forest.pdf).
- [T08] [Máquinas de vectores de soporte (SVM)](../proyectos_itba/machine_learining/TP/machine-learning/material/catedra/teoria/Clase%208.%20SVM.pptx.pdf).
- [T09] [Aprendizaje basado en instancias](../proyectos_itba/machine_learining/TP/machine-learning/material/catedra/teoria/Clase%209.%20Aprendizaje%20Basado%20en%20Instancias.pdf).
- [P02] [TP2: Clasificación supervisada](../proyectos_itba/machine_learining/TP/machine-learning/material/catedra/practica/TP2.%20Clasificaci%C3%B3n%20supervisada.pdf).
- [D03] [Bank Marketing: descripción de atributos](../proyectos_itba/machine_learining/TP/machine-learning/material/externo/datasets/bank-additional-names.txt).

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Machine Learning)**

- [ML Clase 4 - Regresión Logística y Métricas de Evaluación](ML%20Clase%204%20-%20Regresión%20Logística%20y%20Métricas%20de%20Evaluación.md) — recall, precisión, ROC y elección del umbral
- [ML Clase 6 - GDA y Naive Bayes](ML%20Clase%206%20-%20GDA%20y%20Naive%20Bayes.md) — independencia condicional y variantes de Naive Bayes
- [ML Clase 7 - Arboles de decision](ML%20Clase%207%20-%20Arboles%20de%20decision.md) — árboles, Random Forest y control de la profundidad
- [ML Clase 8 - SVM](ML%20Clase%208%20-%20SVM.md) — margen, kernel y parámetro C
- [ML Clase 9 - Aprendizaje Basado en Instancias](ML%20Clase%209%20-%20Aprendizaje%20Basado%20en%20Instancias.md) — vecinos, escalado y elección de k
- [ML Clase 11 - Diagnóstico de ML](ML%20Clase%2011%20-%20Diagnóstico%20de%20ML.md) — validación por grupos y temporal: la limitación de la sección 9
- [ML TP1 - Insurance](ML%20TP1%20-%20Insurance.md) — antecedente: mismo esquema de train, CV y test con un target numérico

<!-- notas-relacionadas:fin -->
