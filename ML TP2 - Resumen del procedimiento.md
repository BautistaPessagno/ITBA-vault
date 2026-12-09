---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: 2026-10-07
Materia: "[[Machine Learning.base|Machine Learning]]"
temas:
  - TP2
  - Bank Marketing
  - Procedimiento
  - Pipeline
  - Validación cruzada
  - Data leakage
---
# ML TP2 - Resumen del procedimiento

[Machine Learning](Categories/Machine%20Learning.base)

Versión corta, paso a paso, de qué se hizo en el TP2 y por qué. Cada decisión está desarrollada en [Entender el proyecto Bank Marketing](ML%20TP2%20-%20Entender%20el%20proyecto%20Bank%20Marketing.md), y la defensa oral está en el [guion completo](ML%20TP2%20-%20Guion%20de%20defensa.md) y en [tu parte como orador A](ML%20TP2%20-%20Guion%20Orador%20A.md).

## La idea en una frase

Con datos que se conocen **antes** de llamar, ordenar a los clientes según su propensión a contratar un plazo fijo, para que el banco llame primero a los más probables. Se compararon cuatro clasificadores, se eligió uno con validación cruzada y se midió una sola vez en test.

## Qué pedía la consigna

| Requisito | Dónde se cumple |
|---|---|
| EDA que justifique decisiones | Pasos 3 y 4 |
| Naive Bayes, SVM, KNN y Random Forest con scikit-learn | Pasos 7 y 8 |
| K-fold sólo con entrenamiento, sin filtraciones | Pasos 2 y 5 |
| Dos métricas justificadas | Paso 6 |
| Al menos un hiperparámetro de SVM, KNN y RF, con curvas de validación | Paso 8 |
| Modelo final y estimación en datos nuevos | Paso 9 |
| Conclusiones: supuestos, errores y limitaciones | Pasos 10 y 11 |

## El procedimiento, paso a paso

```mermaid
flowchart TD
  A["1. Entender datos y problema"] --> B["2. Split 80/20 estratificado"]
  B --> C["3. EDA sobre desarrollo"]
  C --> D["4. Preparar variables"]
  D --> E["5. Pipeline + CV de 5 folds"]
  E --> F["6. Métricas: AUC y recall, umbral OOF"]
  F --> G["7. Modelos por defecto"]
  G --> H["8. Ajuste con curvas de validación"]
  H --> I["9. Reentrenar y evaluar test una vez"]
  I --> J["10. Experimento temporal"]
  J --> K["11. Conclusiones"]
```

### 1. Entender el problema y los datos

- Dataset Bank Marketing: **41.188 llamadas**, 20 variables y la etiqueta `y` (contrató o no).
- Clasificación binaria con clases desbalanceadas: sólo el **11,3 %** dice que sí.
- Se quitaron **12 filas duplicadas** exactas para que una copia no quedara en entrenamiento y otra en test.
- Antes de partir se revisó integridad, balance y períodos: las filas están ordenadas por fecha (mayo 2008 a noviembre 2010).

### 2. Separar test antes de mirar nada más

- Split **80/20 estratificado por `y`**: desarrollo de **32.940** filas y test de **8.236**.
- 20 % y no 10 %, para tener unos **928 positivos** en test y estimar el recall con estabilidad.
- Test queda guardado hasta el final. Todo lo demás se decide con desarrollo.
- Se eligió split aleatorio y no temporal, para evaluar sobre la mezcla histórica. La limitación se mide en el paso 10.

### 3. EDA para decidir

El EDA se usó para cambiar decisiones, no para describir:

- **`duration` es leakage**: se conoce al terminar la llamada. Con ella el RF pasa de AUC 0,766 a 0,938, un número imposible de alcanzar al decidir a quién llamar. Se excluye.
- `housing`, `loan` y `day_of_week` mueven la tasa de `yes` menos de 2 puntos: se excluyen.
- `pdays` vale 999 en el 96 % de las filas y se solapa con `poutcome`: se excluye.
- `emp.var.rate` tiene correlación 0,97 con `euribor3m`: se excluye.
- `unknown` se deja como categoría porque es informativo (`default` desconocido acepta 5,3 % contra 12,8 %).
- La edad tiene relación en U: hay una no linealidad que un modelo lineal no captaría.
- Las variables macro casi no varían dentro de una misma fecha: funcionan como un reloj.

### 4. Preparar las variables

- `log1p` en `campaign` y `previous`, por sus colas largas.
- `default` pasa a `default_no` (1 si consta que no está en mora), porque `default = yes` aparece sólo 2 veces.
- `education = illiterate` (18 casos) se agrupa con `basic.4y`.
- Las exclusiones se **verificaron con CV**: eso hizo reincorporar `nr.employed`, que mejoraba Naive Bayes.
- Quedan 7 numéricas, 6 categóricas y 1 binaria; con one-hot son **46 columnas**.

### 5. Pipeline y validación cruzada

- Escalado y one-hot van **dentro del pipeline**, así se ajustan en cada fold sólo con su parte de entrenamiento. Eso evita filtrar información de validación.
- **5 folds estratificados** sobre desarrollo (unas 26.352 filas entrenan y 6.588 validan en cada uno). 5 y no 10 por el costo de SVM.
- Naive Bayes categórico usa otra representación: discretiza las numéricas en 5 cuantiles.

### 6. Métricas y umbral

- **AUC** como métrica principal: mide qué tan bien el modelo ordena clientes, sin depender del umbral.
- **Recall** como segunda: se asume que perder un interesado cuesta más que una llamada de más.
- Se descarta accuracy: decir siempre "no" acierta 88,7 % sin encontrar a nadie.
- El **umbral** se elige con las predicciones out-of-fold de desarrollo, en el punto de la curva ROC más cercano a (0, 1). Resultó **0,084**. Con 0,5 el recall sería 0,23.

### 7. Modelos por defecto

Primero se corrieron los cuatro modelos con hiperparámetros por defecto, para tener una línea de base. Por ejemplo, KNN con `k = 5` dio AUC 0,728 y SVM sin balancear, alrededor de 0,70.

### 8. Ajuste de hiperparámetros con curvas de validación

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

### 9. Modelo final en test

- Se congela RF (profundidad 10, 400 árboles, umbral 0,084), se reentrena con todo desarrollo y se evalúa en test **una sola vez**.
- **AUC 0,809** (bootstrap 95 %: 0,791 a 0,826) y **recall 0,718** (0,691 a 0,746). Precisión 0,300.
- Matriz de confusión: 666 TP, 262 FN, 1.555 FP y 5.753 TN.
- Traducido: llamando al **27 %** de los clientes se encuentra al **72 %** de los interesados, con 30 % de éxito por llamada contra 11,3 % si se llamara a todos.

### 10. Experimento temporal (la limitación)

- Las variables macro y el mes suman el **59 %** de la importancia del RF: en parte, el modelo aprende *cuándo* se llamó.
- Sólo con desarrollo: entrenar con 2008–2009 y evaluar en 2010.
- Sobre esas mismas filas de 2010, el AUC cae de **0,748** (CV aleatoria) a **0,678** (sólo pasado). El umbral 0,084 selecciona al 100 % de 2010.
- `nr.employed` toma en 2010 valores nunca vistos, y un árbol no extrapola.

### 11. Conclusiones

- RF ganó porque captura no linealidades (la edad) e interacciones, y limitar la profundidad controló el sobreajuste.
- Cada modelo perdió por un supuesto: NB por la independencia condicional y la normalidad; KNN por la superposición de clases y las 46 dimensiones; SVM por el desbalance.
- Sirve para clientes parecidos a los de 2008–2010. Para campañas futuras falta validación temporal, reentrenamiento, un umbral basado en costos reales y más información previa a la llamada.

## Tres cosas que no hay que decir

- Que **todo** el análisis usó sólo desarrollo: integridad, balance y períodos se miraron antes del split.
- Que la consigna **obliga** a mezclar al azar: pide k-fold, pero no impone shuffle.
- Que el modelo demuestra que llamar **causa** la contratación, o que es rentable: no hay costos reales ni diseño causal.

## Fuentes

Números contrastados con `resultados_presentacion.json` del repositorio `machine-learning` (commit `7acbf29`) y con [Entender el proyecto Bank Marketing](ML%20TP2%20-%20Entender%20el%20proyecto%20Bank%20Marketing.md). Consigna: [TP2. Clasificación supervisada](%5FMaterial/machine_learining/TP/TP2/TP2.%20Clasificación%20supervisada.pdf).

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Machine Learning)**

- [ML TP2 - Entender el proyecto Bank Marketing](ML%20TP2%20-%20Entender%20el%20proyecto%20Bank%20Marketing.md): Cada decisión explicada en detalle, con sus límites.
- [ML TP2 - Guion de defensa](ML%20TP2%20-%20Guion%20de%20defensa.md): Guion completo con los tres oradores.
- [ML TP2 - Guion Orador A](ML%20TP2%20-%20Guion%20Orador%20A.md): Sólo la parte de Bautista.
- [ML TP2 - Resumen para clasificación supervisada](ML%20TP2%20-%20Resumen%20para%20clasificaci%C3%B3n%20supervisada.md): Teoría y requisitos de la consigna.

<!-- notas-relacionadas:fin -->
