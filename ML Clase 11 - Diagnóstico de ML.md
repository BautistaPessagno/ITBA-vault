---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: "2026-11-03"
Materia: "[[Machine Learning.base|Machine Learning]]"
temas:
  - Fuentes de error (varianza, sesgo, error irreducible)
  - Diagnóstico de underfitting y overfitting
  - Generalization gap
  - Validación cruzada estratificada
  - Group K-Fold y Leave-One-Group-Out (LOGO)
  - Cohortes temporales (Time-Series CV, Walk-Forward)
  - Elección del split según el deployment
  - Human Level Performance (HLP)
  - Bias vs varianza
  - Curvas de validación
  - Curvas de aprendizaje
  - Model-centric vs data-centric
  - Análisis de errores por tags
  - Data augmentation
  - Test-time augmentation (TTA)
  - Big data vs good data
---
# ML Clase 11 - Diagnóstico de ML

[Machine Learning.base](Categories/Machine%20Learning.base)

> [!info] Fuentes y numeración
> Resumen de Clase 11. Diagnóstico de ML (archivado en `Pasados/A4C1/Machine_Learning/teoricas/Clase 11. Diagnóstico de ML.pdf`) (84 slides, Carlos Bibián). "Slide N" es la página del PDF. Muchas slides se repiten con animaciones (por ejemplo 43–48 y 54–57 son la misma slide).
> Lo que se dijo en clase sale del [note de Wispr Flow](https://notes.wisprflow.ai/shared/iTko_1iAIMOi5FbfT8PO5rjTzUardRP4tLlo5mgp1zI) (21/10/2026). Solo se pudo leer el **resumen** del note, no la transcripción. Los aportes van marcados como **En clase**.

> [!warning] Versión incompleta de las slides
> En clase el profesor dijo que se había compartido una **versión anterior incompleta** y que iba a subir la final. El PDF del vault es del 21/10 y tiene un hueco que lo confirma: la slide 7 solo dice "SLIDE DE OVERFITTING VS UNDERFITTING Y TRAIN-VALIDATION ERRORS". Si bajás la versión final, conviene revisar esta nota contra ella.

> [!abstract] Resumen de la clase
> - **Pregunta de la clase:** ya entrené, validé y elegí modelo, pero el rendimiento no alcanza. **¿Dónde invierto el esfuerzo?** La métrica final dice *que* hay un problema, no *cuál*.
> - **Tres fuentes de error:** muestra finita (**varianza**), modelo elegido (**sesgo**) y error **irreducible** (X no alcanza para predecir Y).
> - **Diagnóstico:** primero mirar train. Train malo → **underfitting** (falta información o falta capacidad). Train bueno y validación mala → **overfitting** (aprende ruido o aprende algo real que no generaliza).
> - **Validación avanzada:** la relación train–validación tiene que ser **la misma** que train–deployment. Estratificada para desbalance, **Group K-Fold / LOGO** para hospitales, escuelas o dispositivos, **Time-Series CV** cuando importa el futuro.
> - **HLP** (Human Level Performance) como referencia, sobre todo en datos no estructurados. **Curvas de validación** y **curvas de aprendizaje** para decidir entre más datos, más o menos features, o más o menos regularización.
> - **Data-centric:** se fija un modelo razonable y se mejoran los **datos**. **Análisis de errores por tags**: contribución al gap = gap con HLP × % de datos.
> - **Data augmentation:** solo en **train**, preservando etiqueta, física y distribución. Si se aumenta antes del split hay **leakage**.

---

## 1. El problema: un número no dice qué arreglar

(slides 2–4)

Dos clasificadores con **el mismo F1** pueden necesitar arreglos completamente distintos:

- Uno no tiene **capacidad** suficiente para representar la relación $X \to Y$.
- Otro aprende perfecto el training pero **generaliza mal**.
- Otro discrimina bien positivos de negativos pero usa un **umbral** inadecuado (ver [Clase 4](ML%20Clase%204%20-%20Regresión%20Logística%20y%20Métricas%20de%20Evaluación.md)).
- Otro tiene buena performance global pero **falla sistemáticamente** en un tipo de observación.

**En clase:** el objetivo es guiar las próximas horas de trabajo cuando el resultado (por ejemplo 81 %) no llega a la meta (85 %, 90 %). Mejores features suelen importar más que un $N$ más grande, y el **EDA no es un sanity check**: buscar y combinar features es donde más diferencia se hace.

### Tres fuentes de error

(slides 5–6)

El training set es una muestra finita de la distribución real. Eso introduce tres errores conceptualmente distintos:

| Fuente | Nombre | Qué es |
|---|---|---|
| Aprender de una muestra finita | **Varianza** | Con otra muestra, el modelo sería otro |
| El modelo o hipótesis elegida | **Sesgo** | El modelo no puede representar la relación real |
| El problema en sí | **Error irreducible** | La parte de $Y$ que no se puede explicar con $X$ |

Lo primero es un diagnóstico para saber **cuál domina**.

---

## 2. Diagnóstico: underfitting vs overfitting

### ¿Aprendemos, al menos, el training set?

(slides 8–9 y 13)

No es el objetivo final, pero es el primer paso. Si la performance en **train** ya es mala, ahí está la primera limitación: **high bias (underfitting)**. La combinación features + clasificador + hiperparámetros no logra extraer suficiente información.

| Capacidad insuficiente para extraer la información de X | Información insuficiente en X para predecir Y |
|---|---|
| Modelo demasiado simple o inadecuado | Features poco informativas |
| Regularización excesiva / hiperparámetros muy restrictivos | Demasiado ruido respecto a la señal (en X **o en Y**) |
| Optimización insuficiente (redes neuronales) | Límite intrínseco del problema |

En una frase (slide 13): **o falta información, o falta capacidad para extraerla.**

### ¿Generalizamos a datos nuevos?

(slides 10–11)

Si hay diferencia entre train y validación hay **generalization gap**: el modelo explica el training, pero parte de lo que usa no está en validación. Es **high variance (overfitting)**: repitiendo con otros subconjuntos, el error variaría mucho.

| El modelo aprende ruido | Aprende información real que no generaliza |
|---|---|
| Modelo demasiado flexible / complejo | **Distribution shift** |
| Alta dimensionalidad: muchas features para pocos datos | **Leakage** |

> [!bug] Título de las slides 10–11
> Las slides de overfitting se titulan "Overfitting - **high bias**". Es un error de copiar y pegar: overfitting es **high variance**, como dice el propio texto de la slide.

**En clase:**
- Que **test supere a train** suele ser azar por un test chico. No hay que reaccionar al test.
- Overfitting no siempre es aprender ruido: puede ser **concept drift**. Ejemplo: los detectores de fraude durante el COVID, cuando gente que nunca compraba online empezó a hacerlo (se retoma en la [Clase 12](ML%20Clase%2012%20-%20Algoritmos%20Avanzados%20y%20MLOps.md)).

### El árbol de diagnóstico

![Árbol de diagnóstico: rendimiento insuficiente en validación](Attachments/ML-C11-arbol-diagnostico.png)

*Slide 12. Es el resumen de toda la sección.*

| | Subajuste: información insuficiente | Subajuste: capacidad insuficiente | Sobreajuste: aprende ruido | Sobreajuste: señal que no generaliza |
|---|---|---|---|---|
| **Causa** | Variables, relación señal-ruido, datos | Modelo simple, exceso de regularización | Modelo muy complejo, $N$ bajo respecto a $X$ | Cambio de dominio, grupos, tiempo, sitio, cámara |
| **Evaluar con** | Curva de aprendizaje + análisis de la información | Curva de validación | Curvas de aprendizaje + validación | CV por grupos / temporal / por dominio |
| **Entonces** | Mejorar variables, recopilar mejores datos | Aumentar capacidad, reducir regularización | Simplificar, regularizar, reducir dimensionalidad | CV relevante al objetivo, datos del dominio objetivo |

**En clase:** el profesor ofreció repasar este árbol la semana siguiente si quedaban dudas.

---

## 3. Validación cruzada avanzada

### Repaso: para qué sirve la validación

(slides 15–16)

- Mide la **capacidad de generalización**: cómo se va a comportar el modelo con datos nuevos.
- Se evalúan y eligen **modelos** (features + algoritmo + hiperparámetros), **no fronteras de decisión**. La pregunta es "¿un RF con estas features generaliza lo suficiente?".
- Una vez respondida, se **reentrena el algoritmo elegido con todos los datos menos test**, y ese es el modelo final para deploy.

![k-fold aleatorio](Attachments/ML-C11-kfold.png)

*Slide 21. k-fold: cada dato cae en validación exactamente una vez. Test queda aparte.*

### La regla de oro

(slides 17–20)

> [!important] La relación Train–Validación debe ser la misma que habrá entre Train–Test (y Train–Deployment)
> La elección del split define el uso que le vas a dar al modelo. O al revés: **el uso del modelo define qué split hay que usar.**

### k-fold estratificado

(slide 22)

Con un split aleatorio, la proporción de clases puede variar según la semilla (por ejemplo, fold A con 5 % de positivos y fold B con 20 %). **Stratified k-fold** mantiene la proporción en cada fold. Conviene usarlo siempre, y sobre todo en datasets **chicos o desbalanceados** (medicina, fraude, diagnóstico).

### Grupos / cohortes

(slides 23–27)

A veces las muestras **no son independientes**: comparten hospital, escuela, país o dispositivo. Esos grupos comparten sesgos y correlaciones, y aparece **leakage indirecto**: el modelo aprende **el hospital, el scanner o el país** en vez del problema.

¿Es un problema? **Sí, si en deployment no se mantiene esa relación**: el modelo usa información que después no va a tener.

![Group K-Fold](Attachments/ML-C11-group-kfold.png)

*Slide 26.*

- **Group K-Fold:** cada fold contiene grupos enteros; un grupo nunca está en train y validación a la vez.
- **Leave-One-Group-Out (LOGO):** en cada iteración, la validación son los datos de **un** grupo.

> [!example] Ejemplo de la slide 27
> El dataset tiene datos de 5 escuelas y el sistema se va a usar en **otras** escuelas. Hay que validar con **Group K-Fold por escuela**. Si no, el modelo puede aprender a funcionar en esas 5 y fallar en las nuevas.

> [!bug] Escuelas u hospitales
> La slide 27 empieza hablando de 5 **escuelas** y termina con "aprenda a funcionar en esos 5 **hospitales**". Es el mismo ejemplo: la idea no cambia.

### Cohortes temporales

(slides 28–29)

Si el tiempo importa, hay que comprobar que el modelo generaliza **al futuro**. La validación contiene **siempre datos posteriores** al train.

![Time-Series CV](Attachments/ML-C11-time-series-cv.png)

*Slide 29. En cada fold, train son los datos hasta cierto momento y validación el período siguiente.*

- **Time-Series Cross-Validation:** la ventana de train crece y se valida en el bloque siguiente.
- **Walk-Forward Validation:** se avanza en el tiempo, reentrenando y validando en el período inmediatamente posterior.

> [!note] En scikit-learn *(complemento)*
> `StratifiedKFold`, `GroupKFold`, `LeaveOneGroupOut` y `TimeSeriesSplit` (en `sklearn.model_selection`). También existe `StratifiedGroupKFold` para combinar grupos y estratificación.

### ¿Qué split elegir?

(slides 30–31)

Siempre responder: **¿a qué queremos que generalice el sistema cuando se use?** No existe un split universalmente correcto, y **elegir bien el split puede importar más que elegir uno u otro modelo**.

---

## 4. ML Diagnostics

### Human Level Performance (HLP) y baseline

(slides 33–34)

Al principio del proyecto conviene saber cuál es el **HLP**, para decidir dónde poner el esfuerzo.

| Tipo de datos | ¿HLP sirve? |
|---|---|
| **No estructurados** (imágenes, audio, texto) | Sí: los humanos somos muy buenos, es un buen baseline |
| **Estructurados** (tablas de usuarios, productos) | Poco: los humanos no somos buenos en esto |

Cómo conseguirlo: literatura o internet/open source (que además puede dar un primer modelo de referencia), o la performance de una versión previa. A veces el HLP da una idea del **error irreducible**.

**En clase:** en datos tabulares, usar la bibliografía o Kaggle como referencia.

> [!tip] No pedir 90 % de entrada
> Exigir un 90 % sin conocer el baseline, el estado del arte o el HLP no tiene sentido. Primero el baseline, después el objetivo.

### ¿Cómo seguimos?

(slides 35–36)

Las opciones típicas cuando el modelo no alcanza: **más datos**, **menos features**, **más features (o variaciones)**, **hiperparámetros más o menos restrictivos**. El diagnóstico es una serie de tests para elegir entre ellas. Es "artesanal" y lleva tiempo, pero tiene mucho impacto.

### Bias vs varianza

(slides 37–39)

![Bias y varianza: fronteras y dianas](Attachments/ML-C11-bias-varianza.png)

*Slide 37. Izquierda: frontera lineal que no capta la forma (high bias). Centro: frontera que rodea cada punto (high variance). Derecha: las cuatro combinaciones de sesgo y varianza como tiros a una diana.*

- **High bias:** predicciones con error **elevado y consistente** (underfitting).
- **High variance:** el modelo es demasiado sensible al training y genera predicciones **ruidosas** (overfitting).

![Curva de validación según la profundidad del árbol](Attachments/ML-C11-curva-validacion.png)

*Slide 39. Underfitting: errores parecidos y altos en train y validación. Overfitting: errores distintos (gap) entre train y validación.*

> [!bug] "La precisión en el entrenamiento siempre se reduce" (slide 38)
> La slide dice que la **precisión** de entrenamiento se reduce al aumentar la capacidad, pero el gráfico de al lado muestra lo contrario: la accuracy de train **sube** hasta 1.0. Lo que baja es el **error** de entrenamiento. Además, "precisión" acá significa **accuracy**, no la *precision* de la [Clase 4](ML%20Clase%204%20-%20Regresión%20Logística%20y%20Métricas%20de%20Evaluación.md).

Es la misma curva de validación de la [Clase 7](ML%20Clase%207%20-%20Arboles%20de%20decision.md): con profundidad 1–2 el árbol subajusta, alrededor de 2–3 está el mejor punto de validación (~0.90), y desde ahí train sube a 1.0 mientras validación cae a ~0.855.

### Curvas de aprendizaje

(slides 40–42)

Grafican la performance en función del **tamaño del training set**.

![Curvas de aprendizaje](Attachments/ML-C11-curvas-aprendizaje.png)

*Slide 42.*

| Forma de la curva | Diagnóstico | ¿Sirven más datos? |
|---|---|---|
| Train y validación **se juntan** en un valor **bajo** | Underfitting | **No**: ya convergieron. Hacen falta features o capacidad |
| **Gap grande**, y validación **sigue subiendo** al agregar datos | Overfitting | **Sí**: la tendencia indica que más datos achican el gap |

**En clase:** se arman entrenando con subconjuntos del 10 % al 100 % de los datos.

### Siguientes pasos según el diagnóstico

(slides 43–48)

| Acción | Cuándo conviene |
|---|---|
| Conseguir más datos | Overfitting, y la curva de aprendizaje muestra que train y validación siguen acercándose |
| Usar menos features | Overfitting: menos oportunidades de encontrar patrones espurios |
| Agregar features | Underfitting: más información para aprender |
| Combinar features | Underfitting |
| Hiperparámetros más restrictivos | Overfitting |
| Hiperparámetros más permisivos | Underfitting *(no está en la lista de la slide, sí en el árbol de la slide 12 y en clase)* |

---

## 5. Desarrollo centrado en los datos

### Model-centric vs data-centric

(slide 50)

| Model-centric | Data-centric |
|---|---|
| Datos **fijos**; se itera sobre el modelo y los hiperparámetros | Modelo **fijo** (uno que funcione razonablemente bien); se mejora la calidad o cantidad de los datos |
| Típico de academia, con datasets estándar | Típico de producción |

Agregar features **también** es mejorar los datos.

### Análisis de errores

(slides 51–53)

Ir más allá de la matriz de confusión: entender **qué tienen en común los errores**. Se puede hacer a mano, mirando las predicciones incorrectas y anotando **tags**.

Tags posibles:
- **Clase específica:** más errores en una clase (matriz de confusión).
- **Propiedades del dato:** imagen borrosa, oscura, con reflejos.
- **Metadatos:** modelo de cámara o celular, empresa, tipo de usuario.
- **Un tipo de dato:** por ejemplo, recomendaciones a jóvenes.

Para cada tag, dos preguntas:
1. **¿Qué % de los errores tiene este tag?** Cuánto mejoraría la performance si se resolviera.
2. **De los datos con ese tag, ¿cuántos están mal clasificados?** Si es alto, el modelo funciona mal ahí (comparar con los que no tienen el tag).

**En clase:** ejemplos de tags: bajo contraste, movimiento, oclusión, edad.

### ¿En qué tag trabajar?

(slides 54–57 y 60–61)

| Tipo de imagen | Accuracy | HLP | Gap con HLP | % de datos | Contribución al gap |
|---|---|---|---|---|---|
| Imagen limpia | 96 % | 97 % | 1 % | 50 % | 0.5 % |
| Bajo contraste | 88 % | 94 % | 6 % | 20 % | **1.2 %** |
| Artefacto de movimiento | 82 % | 90 % | 8 % | 15 % | **1.2 %** |
| Dispositivo distinto | 85 % | 92 % | 7 % | 10 % | 0.7 % |
| Recortada / parcial | 70 % | 80 % | 10 % | 5 % | 0.5 % |

$$\text{Contribución al gap} = \text{Gap con HLP} \times \%\text{ de datos}$$

> [!check] Verificado
> Las cinco contribuciones de la tabla están bien calculadas. Además, la accuracy global es $0.5\cdot 96 + 0.2\cdot 88 + 0.15\cdot 82 + 0.1\cdot 85 + 0.05\cdot 70 = 89.9\,\%$ y el HLP global es $94.0\,\%$. El gap total, $4.1\,\%$, es exactamente la suma de las contribuciones ($0.5+1.2+1.2+0.7+0.5$).

La lectura: el tag con **más gap** (recortada, 10 %) **no** es el que más aporta, porque es solo el 5 % de los datos. Los que más aportan son **bajo contraste** y **artefacto de movimiento**.

![Análisis de errores por tag](Attachments/ML-C11-analisis-errores-tags.png)

*Slide 61.*

> [!note] Comentario de la slide 61
> Al lado del gráfico, la slide dice "si conseguimos más datos de distintos dispositivos, mejorará el error". Es cierto, pero según la tabla ese tag aporta 0.7 %, menos que bajo contraste o movimiento (1.2 % cada uno). Por la contribución al gap, convendría empezar por esos dos.

**En clase:** ponderar por cantidad de datos es **opcional**. Lo que más importa es **cuán grave es fallar** en cada caso de uso.

### Cómo decidir el siguiente paso

(slides 58–59)

Criterios:
- Cuánto **margen de mejora** hay (gap con HLP).
- Con qué **frecuencia** aparece esa categoría.
- Qué tan **fácil** es mejorarla (quizás una feature específica alcanza).
- Qué tan **importante** es (si lo es mucho, se puede agregar una métrica específica para esa categoría en la selección de modelo).

Una vez elegida la categoría, tres caminos (en el orden de la slide 59):
1. **Mejorar la calidad de las etiquetas o datos** de esa categoría (revisar etiquetas ruidosas).
2. **Conseguir más datos** de ese tipo.
3. **Data augmentation**.

**Tags vecinos** (slide 61): mejorar uno suele mejorar otros relacionados, por ejemplo artefacto de movimiento, imagen desenfocada e imagen recortada.

### El loop de iteración

(slides 62–65)

| Diseño centrado en el modelo | Diseño centrado en los datos |
|---|---|
| 1. Entreno modelo | 1. Entreno modelo |
| 2. Evalúo | 2. Evalúo + **análisis de errores** |
| 3. Aplico cambios (al modelo) | 3. Agrego / mejoro / modifico **los datos** |
| 4. Vuelvo al 1 | 4. Vuelvo al 1 |

Para muchas aplicaciones el loop de datos mejora más rápido, **siempre que haya búsqueda de hiperparámetros y un clasificador robusto**. Sin HLP el análisis de errores es más difícil; se pueden buscar features útiles en papers o problemas parecidos. Y cuando no se pueden conseguir datos nuevos → **data augmentation**.

---

## 6. Data augmentation

### Definición

(slide 67)

Crear **datos sintéticos** combinando señal y ruido obtenidos por separado. Es muy efectiva, sobre todo en **datos no estructurados**. Antes de usarla conviene comprobar:
- Que el dato sintético sea **realista**.
- Que un humano pueda hacer la tarea (el mapeo $x \to y$ existe).
- Que el modelo **ande mal en ese tipo de dato** según el análisis de errores. Si no, no hace falta.

Es especialmente útil en medicina, problemas industriales y datasets chicos o medianos.

### Ejemplos

(slides 68–70)

| Datos | Transformaciones |
|---|---|
| **Audio** | Agregar ruido de distintos tipos o niveles, recortar un segmento (*windowing*) |
| **Imagen** | Rotar, cambiar brillo, desenfocar (*blur*), recortar (*crop*), agregar ruido |
| **NLP** | Reemplazar por sinónimos, borrar palabras al azar, parafrasear con un LLM |

**En clase:** el ejemplo de audio fue agregar **ruido de subte** a grabaciones de voz.

### Restricciones

(slide 71)

Los datos nuevos tienen que:
- **Preservar la etiqueta** $y$.
- **Respetar la física / fisiología** del problema.
- **No cambiar la distribución esperada** del problema.

### Riesgos

(slides 72–74)

| Garbage in, garbage out | Leakage | Cambio de distribución |
|---|---|---|
| La augmentation no simula datos reales y confunde al modelo. Ej.: rotar dígitos 180° confunde un 6 con un 9 | Se generan datos a partir de un paciente y quedan **datos del mismo paciente en train y validación**: el modelo "aprende al paciente" (como en Group CV / LOGO) | Aplicada en exceso (cantidad o tamaño de las perturbaciones), aleja los datos del escenario real |

### Datos tabulares

(slide 75)

Con una "tabla de números" es mucho más difícil, porque se pueden generar **relaciones imposibles** entre variables. Ahí suele ser mejor el **feature engineering**. Existen métodos como **SMOTE** (interpola entre vecinos) o **GANs**, que funcionan pero pueden generar datos imposibles.

Ejemplo EEG: si se aumenta **después** de calcular la potencia por banda de frecuencia, se pierde la coherencia fisiológica. Es mejor aumentar la **señal cruda**.

**En clase:** en tabulares no se puede validar a ojo si el dato sintético es plausible; usar augmentation **solo como último recurso**.

### ¿En qué momento del pipeline?

(slides 76–80)

![Augmentation antes del split: mal](Attachments/ML-C11-augmentation-mal.png)

*Slide 78. Si se aumenta todo el dataset y después se hace CV, quedan "hijos" sintéticos del mismo dato real en train y en validación: **leakage**.*

![Augmentation dentro de cada fold: bien](Attachments/ML-C11-augmentation-bien.png)

*Slide 79. Primero el split; la augmentation se aplica **solo al train de cada fold**.*

> [!important] Regla
> Augmentation **solo en train**. Validación y test se quedan con datos **reales**. Si no, la estimación de generalización sale sesgada hacia arriba (el profe comentó que pasa seguido en papers).

### Test-time augmentation (TTA)

(slide 81)

En vez de predecir sobre un solo dato, se predice sobre el dato **y sus variaciones**, y se combinan las predicciones (promedio o votación). **En clase:** útil en competencias.

### Cuándo usarla

(slides 82–83)

Útil cuando hay **pocos datos**, **riesgo de overfitting** o **recolectar es caro** (neurociencia, medicina). Menos útil con datasets grandes o datos tabulares con features abstractas.

---

## 7. De big data a good data

(slide 84)

Más datos siempre ayudan (si hay recursos para procesarlos), pero **buenos datos ayudan siempre y son más fáciles de conseguir**. Un algoritmo correcto con buenos datos le gana a uno muy bueno con datos malos. No obsesionarse con el modelo al principio: empezar a iterar el loop enseña más rápido sobre los datos.

"Buenos datos" significa:
- La relación $x \to y$ es **consistente** (HLP mejor que el azar).
- **Cubren los casos importantes** de uso (tipos de cliente, etc.).
- Tienen un **tamaño razonable**.
- Se mantiene la relación **train–validación, train–test y train–deployment** (data drift y concept drift: [Clase 12](ML%20Clase%2012%20-%20Algoritmos%20Avanzados%20y%20MLOps.md)).

---

## Preguntas de repaso

> [!question] Tu modelo da 70 % en train y 69 % en validación, y el objetivo es 85 %. ¿Qué pasa y qué hacés?
> > [!success]- Respuesta
> > Underfitting (high bias): train ya es malo y casi no hay gap. Conseguir más datos no ayuda. Hay que agregar o combinar features, usar un modelo con más capacidad o relajar la regularización. Antes conviene mirar el HLP: si los humanos también rinden ~70 %, puede ser error irreducible.

> [!question] Train 99 %, validación 80 %, y la curva de aprendizaje de validación sigue subiendo. ¿Qué hacés?
> > [!success]- Respuesta
> > Overfitting con margen para mejorar con más datos: conseguir más datos sirve. También: menos features, más regularización o un modelo más simple.

> [!question] Tenés datos de 8 hospitales y el sistema se va a usar en hospitales nuevos. ¿Qué validación usás?
> > [!success]- Respuesta
> > Group K-Fold (o LOGO) agrupando por hospital. Con k-fold aleatorio, datos del mismo hospital quedarían en train y validación y el modelo podría aprender el hospital en vez del problema. La estimación saldría optimista.

> [!question] ¿Por qué el test puede dar mejor que el train?
> > [!success]- Respuesta
> > Normalmente por azar: un test chico tiene mucha varianza. No hay que tomar decisiones mirando el test.

> [!question] Un tag tiene gap con HLP de 10 % pero es el 5 % de los datos; otro tiene gap de 6 % y es el 20 %. ¿Cuál priorizás?
> > [!success]- Respuesta
> > Por contribución al gap, el segundo: $6 \times 0.2 = 1.2\,\%$ contra $10 \times 0.05 = 0.5\,\%$. Pero si fallar en el primero es muy grave para el caso de uso, puede convenir priorizarlo igual.

> [!question] ¿Por qué no se aumenta el dataset antes de hacer el split?
> > [!success]- Respuesta
> > Porque variaciones del mismo dato real terminarían en train y validación. El modelo vería en validación casi lo mismo que en train y la métrica saldría inflada (leakage).

> [!question] ¿Qué tres condiciones tiene que cumplir un dato aumentado?
> > [!success]- Respuesta
> > Preservar la etiqueta, respetar la física del problema y no cambiar la distribución esperada. Rotar un 6 180° viola la primera: se convierte en un 9.

> [!question] ¿Cómo validás un modelo que predice demanda el mes que viene?
> > [!success]- Respuesta
> > Con Time-Series CV o Walk-Forward: validación siempre con datos posteriores al train. Mezclar al azar dejaría al modelo "ver el futuro".

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Machine Learning)**

- [ML Clase 12 - Algoritmos Avanzados y MLOps](ML%20Clase%2012%20-%20Algoritmos%20Avanzados%20y%20MLOps.md) — Clase siguiente: gradient boosting, stacking, MLOps, data drift y concept drift
- [ML Clase 9 - Aprendizaje Basado en Instancias](ML%20Clase%209%20-%20Aprendizaje%20Basado%20en%20Instancias.md) — Última teórica con nota antes de esta (según la slide 1, la sesión anterior fue el TP2)
- [ML Clase 7 - Arboles de decision](ML%20Clase%207%20-%20Arboles%20de%20decision.md) — Curvas de validación, gap de generalización y overfitting a la validación
- [ML Clase 3 - EDA, Feature selection, Regularización y Métricas](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md) — EDA, selección de features y regularización: las herramientas para atacar under y overfitting
- [ML Clase 2 - Datos, variables, overfitting y métricas](ML%20Clase%202%20-%20Datos,%20variables,%20overfitting%20y%20métricas.md) — Primeras curvas de aprendizaje, data splits y k-fold
- [ML Clase 4 - Regresión Logística y Métricas de Evaluación](ML%20Clase%204%20-%20Regresión%20Logística%20y%20Métricas%20de%20Evaluación.md) — Umbral de decisión y métricas con desbalance (estratificación)
- [ML TP3 - Reservas de GPU](ML%20TP3%20-%20Reservas%20de%20GPU.md) — aplica el análisis de errores por cohorte, las curvas de aprendizaje y la validación por grupos de esta clase

<!-- notas-relacionadas:fin -->
