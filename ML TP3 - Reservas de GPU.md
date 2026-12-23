---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: 2026-11-11
Materia: "[[Machine Learning.base|Machine Learning]]"
temas:
  - TP3
  - Competencia
  - Clasificación
  - Data-centric
  - Data leakage
  - Validación agrupada
  - Análisis de errores
  - Curvas de aprendizaje
  - Random Forest
  - Gradient Boosting
  - Ensembles
---
# ML TP3 - Reservas de GPU

[Machine Learning](Categories/Machine%20Learning.base)

TP3 de la materia, en formato competencia: predecir si una reserva de GPU se cancela (`canceled_job`). Grupo 11. Notebook, presentación y predictor en el repo `proyectos_itba/machine_learining/TP/machine-learning/entregas/tp3-gpu-reservations`; [diapositivas](https://claude.ai/artifact/RTKkJodPsGvyJakUPFCy26).

> [!abstract] La conclusión en una línea
> El modelo final acierta el 88,9 % en test (AUC 0,960), pero **lo que limita al sistema es la información de las variables, no el modelo**: optimizar dio milésimas.

## 1. Datos: dos hallazgos que definieron el diseño

- **47.842 reservas, 41,7 % canceladas.** Test 20 % estratificado (9.569 filas), desarrollo 38.273.
- **Leakage.** Se excluyen cuatro columnas: `execution_status` (es el objetivo con otro nombre), `execution_status_date` (cae unos 90 días antes en las canceladas), y `assigned_gpu_type` y `queue_wait_time`, que se conocen recién al asignar los recursos. Dejar las dos últimas inflaba la AUC en 0,0014.
- **Lotes.** El 41 % de las filas son copias exactas de otras: 3.499 grupos de reservas idénticas. Los grupos de más de 50 copias se cancelan en un 95 %, contra 28 % de las reservas únicas. No son errores de carga, así que se conservan, pero cambian cómo hay que validar.

## 2. Dos validaciones

Con tantas copias, una validación aleatoria premia memorizar: si una copia está en entrenamiento, la otra se acierta gratis. Por eso se usan dos esquemas de 5 folds:

| Validación | Qué imita |
|---|---|
| **Aleatoria** estratificada | La competencia: filas del mismo conjunto de reservas (supuesto) |
| **Agrupada** (`StratifiedGroupKFold`) | Reservas realmente nuevas: cada lote queda entero de un solo lado |

**Métricas:** AUC como principal, porque mide el orden por riesgo sin depender del umbral; accuracy, porque es la decisión que entrega el predictor. La referencia trivial ("nunca se cancela") da accuracy 0,583.

**Regla fijada antes de optimizar:** un cambio se adopta sólo si mejora en al menos 4 de los 5 folds y no empeora con reservas nuevas.

## 3. Baseline

| Modelo | AUC aleatoria | Lectura |
|---|---:|---|
| Regresión logística | 0,913 | Casi no se separa de train: es sesgo por la forma lineal |
| Random Forest sin límite de profundidad | 0,956 (0,937 agrupada) | Capta interacciones, como tipo de cliente con compromiso |

Al crecer la profundidad, la brecha entre las dos validaciones pasa de 0,006 a 0,018, porque los árboles profundos memorizan los lotes. Aun así, el bosque sin límite también es el mejor con reservas nuevas, y por eso es el baseline.

## 4. Diagnóstico: dónde y por qué se equivoca

- **Dónde.** Las reservas individuales de `cloud_marketplace` son el 41 % de las filas y tienen el **77 % de los errores**: 21,4 % de error contra 4,6 % en el resto. `basic` y `GPU_T4` tienen casi el doble de error que sus pares, pero lo heredan por ser mayormente `cloud_marketplace`.
- **Por qué.** En esa región faltan datos para decidir: sólo el 0,9 % tiene cancelaciones previas (10,9 % en el resto), casi ninguna es de un cliente que vuelve o tiene organización, y no tienen las dos señales fuertes, el compromiso `locked_allocation` y el lote. El 38 % queda con probabilidad entre 0,3 y 0,7.
- **Qué implica en la operación.** Ahí están el 71 % de los falsos negativos (GPUs ociosas) y el 87 % de los falsos positivos (clientes que se quedarían sin recursos si se reasigna la GPU). Ajustar el umbral en la región gana 0,2 puntos: no alcanza.
- **Curvas de aprendizaje.** En train la AUC es casi 1 siempre: no falta capacidad. Con reservas nuevas, duplicar de 15.300 a 30.600 filas sumó 0,004. **No faltan filas, falta otra información.**

## 5. Enfoque data-centric

La región se eligió con los criterios de la [Clase 11](ML%20Clase%2011%20-%20Diagnóstico%20de%20ML.md): es frecuente, tiene el mayor margen, cada punto de error que baje suma 0,41 puntos de accuracy global y su error no depende de memorizar lotes. Datos que convendría registrar, por prioridad:

1. **Historial del cliente**: cuando una reserva única lo trae, la AUC sube de 0,876 a 0,916 (asociación, no prueba).
2. **Identificador de lote.**
3. **Actividad entre la reserva y la ejecución**, con fecha, para no meter leakage.
4. **Condiciones comerciales.**

## 6. Optimización y modelo final

- Las variables derivadas no ayudaron: son funciones de columnas que el modelo ya tiene.
- Gradient boosting pierde con validación aleatoria, pero es el mejor con reservas nuevas porque memoriza menos. Por eso se combina.
- **Modelo final:** promedio 50/50 de Random Forest (100 árboles, `max_features` 0,2) y `HistGradientBoostingClassifier`, umbral 0,5. En total +0,0018 de AUC en validación, concentrado en las cohortes difíciles; en los lotes el error sube 0,2 puntos.

| Escenario | AUC | Accuracy |
|---|---:|---:|
| Test (una sola vez) | **0,960** | **0,889** |
| Esperado con el mismo conjunto de reservas | ~0,96 | ~0,89 |
| Esperado con reservas realmente nuevas | ~0,94 | ~0,86 |

Frente al baseline, la mejora de AUC se confirma en test; la de accuracy no se distingue de cero. El predictor se reentrenó con todas las filas, con la misma receta y el mismo umbral.

## 7. Números de referencia

| Dato | Valor |
|---|---|
| Reservas | 47.842 (desarrollo 38.273, test 9.569); 41,7 % se cancela |
| Leakage medido | +0,0014 de AUC si se dejan `assigned_gpu_type` y `queue_wait_time` |
| Lotes | 41 % de las filas en 3.499 grupos idénticos; 28 % de cancelación si es única, 95 % si el grupo tiene más de 50 |
| Referencia trivial | "nunca se cancela" da accuracy 0,583 |
| Regresión logística / Random Forest | AUC 0,913 / 0,956 (aleatoria); RF 0,937 agrupada |
| Brecha aleatoria − agrupada | 0,006 (profundidad 8) → 0,018 (sin límite) |
| Región problemática | reservas individuales de `cloud_marketplace`: 15.855 filas, 41 % de filas, 77 % de errores, 21,4 % de error contra 4,6 % |
| Historial | 0,9 % con cancelaciones previas en la región, contra 10,9 % en el resto |
| Casos dudosos | 38 % de la región con probabilidad entre 0,3 y 0,7 |
| FN / FP en la región | 71 % de los falsos negativos y 87 % de los falsos positivos |
| Umbral en la región | el óptimo (0,48) gana solo 0,2 puntos |

## 8. Preguntas de repaso

### Datos y evaluación

> [!question]- ¿Por qué no usaron el dataset público del que parece venir este?
> Columnas, valores y período coinciden con el dataset público *Hotel Booking Demand*, con los nombres cambiados (**inferencia**). Si es el origen, probablemente contiene las filas del test oculto con sus etiquetas, y usarlo invalidaría la competencia. Solo lo tomamos como fuente de hipótesis.

> [!question]- ¿Por qué no eliminaron los duplicados?
> Son reservas en lote reales: casi todas son `locked_allocation` o `research_consortium`, y la tasa de cancelación crece con el tamaño del grupo. Eliminarlas cambiaría la distribución que va a ver el predictor. La memorización se controla con la validación agrupada. Hay 79 grupos con etiquetas distintas (531 filas): son error irreducible.

> [!question]- ¿Por qué un split aleatorio y no temporal?
> No sabemos cómo arma la cátedra el conjunto del Model Score. El período y las columnas sugieren que viene del mismo conjunto de reservas, y un split aleatorio imita mejor esa evaluación. Para reservas nuevas usamos la validación agrupada y las filas de test sin gemela en desarrollo. Las fechas posteriores a 2017 quedan como riesgo no medido.

> [!question]- ¿Por qué AUC y accuracy y no F1?
> AUC mide el orden por riesgo sin depender del umbral. [T04, p. 51] Accuracy es la decisión 0/1 que entrega el predictor; con 41,7 % de canceladas no engaña, porque la referencia trivial da 0,583. F1 no cuenta los aciertos en no cancelaciones, y su umbral óptimo es más bajo, lo que empuja a predecir más cancelaciones. El límite de accuracy, que no distingue el tipo de error [T04, p. 26], se cubre analizando falsos positivos y falsos negativos por separado.

> [!question]- ¿Cómo saben que `assigned_gpu_type` y `queue_wait_time` son leakage si casi no cambian el resultado?
> Se excluyen por definición: describen la asignación definitiva de recursos, que ocurre después del momento de predecir. [P03, p. 5] Medimos una sola vez cuánto inflaban: +0,0014 de AUC. Excluirlas casi no cuesta rendimiento.

> [!question]- ¿El Random Forest sin límite de profundidad no sobreajusta? Tiene AUC 0,9997 en entrenamiento.
> La brecha con entrenamiento es estructural: un bosque de árboles completos siempre ajusta lo que ve. Lo que decide es la validación, y la configuración sin límite es la mejor en los dos esquemas, también con reservas nuevas. La varianza la controla el bosque: `max_features` hace que los árboles sean distintos [T07, p. 61], y el promedio atenúa sus errores. [T07, p. 62]

### Diagnóstico y datos

> [!question]- ¿Cómo definieron la región elegida?
> Reservas de `client_type = cloud_marketplace` que no tienen ninguna fila idéntica en desarrollo. Son 15.855 reservas, el 41 % de desarrollo, con el 77 % de los errores. En test se usa la misma definición, contando las filas idénticas en todo el archivo.

> [!question]- ¿Por qué no entrenaron un modelo separado para la región, o usaron SMOTE?
> Un modelo separado no agrega información, y un Random Forest ya puede separar por `client_type` en sus primeros cortes (**inferencia**). SMOTE no ataca el problema: la región no está desbalanceada (36 % de cancelaciones), y en datos tabulares puede generar combinaciones imposibles de variables. [T11, p. 56]

> [!question]- ¿Cómo saben que falta información y no filas?
> Por tres evidencias:
> - con reservas nuevas, duplicar las filas sumó 0,004 de AUC;
> - en la región, la accuracy pasó de 0,784 a 0,786 entre la mitad y el total de las filas;
> - en entrenamiento la AUC es casi 1, así que no falta capacidad.
>
> Además, ni el feature engineering ni otro modelo mejoraron más que milésimas.

> [!question]- ¿El historial del cliente realmente mejoraría el modelo?
> Hay evidencia, no prueba. En las reservas únicas, cuando hay algún dato del cliente la AUC es 0,916, y sin él 0,876. Es una asociación: los clientes con historial pueden ser distintos por otros motivos. Para confirmarlo se mediría con la misma validación cruzada y diferencias pareadas, globalmente y en la región.

> [!question]- ¿Por qué no bajar el umbral para detectar más cancelaciones?
> Con costos iguales, 0,5 es el óptimo. Si un falso positivo costara el doble que un falso negativo, el umbral subiría a alrededor de 0,62, no bajaría (sección 7.4). Es una decisión operativa que se puede cambiar sin reentrenar. En la región, el mejor umbral (0,48) gana solo 0,2 puntos.

> [!question]- ¿Por qué `basic` y `GPU_T4` no son la región problemática, si la consigna las pide?
> Se analizaron y tienen casi el doble de error que `standard` y `GPU_T1`. Pero el 93 % y el 79 % de sus filas son `cloud_marketplace`, y dentro de esa cohorte la diferencia casi desaparece: `basic` tiene 19,5 % de error y `standard` 18,6 %. Heredan el error por composición: mejorar `cloud_marketplace` las mejora también. [T11, p. 42]

### Optimización y resultado

> [!question]- ¿Por qué no probaron XGBoost o LightGBM?
> `HistGradientBoostingClassifier` está inspirado en LightGBM. [T12, p. 10] Gradient boosting no superó a Random Forest en la validación principal, y el diagnóstico dice que el límite es la información, no la implementación. Además, agregaría una dependencia al predictor que la cátedra tiene que instalar.

> [!question]- ¿Por qué promedio 50/50 y no pesos optimizados o stacking?
> El 75/25 da casi lo mismo, dentro del ruido entre folds. Elegir pesos con los mismos datos que se usan para evaluar es sobreajustar la combinación. Stacking necesita otra capa de validación, y con predicciones tan correlacionadas (0,976) un meta-modelo tiene poco que aprender. [T12, p. 26]

> [!question]- ¿Por qué 100 árboles y no 300?
> Por el tamaño del archivo que se envía por mail. Con 300 árboles el bosque pesa 37 MB comprimido, y con 100, 12 MB. Dentro del promedio, la AUC pasa de 0,9576 a 0,9575.

> [!question]- ¿Por qué test da mejor que la validación cruzada?
> El modelo de test se entrenó con todo desarrollo (38.273 filas), contra unas 30.600 en cada fold, y la curva aleatoria todavía sube con más filas. La diferencia está dentro del intervalo bootstrap.

> [!question]- ¿La mejora frente al baseline es significativa?
> - En AUC sí: +0,0013 en test, con un intervalo de 0,0003 a 0,0023, positiva en el 99 % de los remuestreos.
> - En accuracy no se distingue de cero.
>
> El bootstrap remuestrea filas y no tiene en cuenta que las filas de un lote están correlacionadas, así que probablemente subestima algo la incertidumbre.

> [!question]- ¿No es trampa reentrenar el predictor con test?
> No: test se usó una sola vez para evaluar, y nada se eligió con él. Después se reentrena la misma receta con más filas. El rendimiento informado es el del modelo entrenado solo con desarrollo, así que, si cambia algo, es conservador.

> [!question]- ¿Por qué el umbral es 0,5?
> Es el que maximiza la accuracy *out-of-fold* en las dos validaciones. La curva es plana: entre 0,44 y 0,54 queda a menos de 0,001 del máximo, y el mejor umbral de cada fold varía de 0,43 a 0,55.

> [!question]- ¿Qué pasa si el predictor no carga en la máquina de la cátedra?
> El paquete trae las versiones exactas en `requirements.txt`. Si igual falla, `python predictor_v1_Grupo_11.py entrenar gpu_resource_reservations.csv` regenera el modelo con la misma receta; lo probamos y da las mismas predicciones.

> [!question]- ¿Qué pasa con reservas de 2018 en adelante?
> `execution_year` tomaría valores que el modelo no vio. **Inferencia:** los árboles las tratarían como el último año conocido, y puede haber deriva. No lo medimos: es un riesgo documentado.

> [!note] Referencias
> [P03] es la consigna del TP3; [T04], [T07], [T11] y [T12] son las teóricas de las clases 4, 7, 11 y 12.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Machine Learning)**

- [ML Clase 11 - Diagnóstico de ML](ML%20Clase%2011%20-%20Diagnóstico%20de%20ML.md) — grupos, curvas de aprendizaje y análisis de errores por cohorte: es la clase que guía el diagnóstico del TP
- [ML Clase 12 - Algoritmos Avanzados y MLOps](ML%20Clase%2012%20-%20Algoritmos%20Avanzados%20y%20MLOps.md) — gradient boosting, combinación de modelos y la función predictor que pide el TP3
- [ML Clase 7 - Arboles de decision](ML%20Clase%207%20-%20Arboles%20de%20decision.md) — Random Forest, el baseline del TP
- [ML TP2 - Bank Marketing](ML%20TP2%20-%20Bank%20Marketing.md) — TP anterior: mismo problema de clasificación con leakage y elección de umbral

<!-- notas-relacionadas:fin -->
