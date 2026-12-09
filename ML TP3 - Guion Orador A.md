---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: 2026-11-11
Materia: "[[Machine Learning.base|Machine Learning]]"
temas:
  - TP3
  - Reservas de GPU
  - Defensa oral
---
# ML TP3 - Guion de Bautista (diapos 1 a 6)

Tu parte de la defensa del TP3 (reservas de GPU, Grupo 11, mié 11/11 16:40). El guion completo está en [ML TP3 - Guion de defensa](ML%20TP3%20-%20Guion%20de%20defensa.md), pero **su reparto A/B/C no es el que usa el grupo**: Bautista confirmó el 11/11 que el grupo se divide en dos mitades: él hace las **diapositivas 1 a 6** y el compañero de la 7 a la 13.

**Tu bloque:** datos, validación, baseline y análisis de errores. Unos **4:25**. Abrís con la portada y le pasás la palabra a quien hace la 7, "Curvas de aprendizaje".

## Números para tener en la cabeza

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

## 1. ¿Se va a cancelar esta reserva de GPU? (0:20)

> Tenemos 47.842 reservas de GPU y queremos saber cuáles se van a cancelar: se cancela el 41,7 %. El modelo final acierta el 88,9 % en test y ordena muy bien por riesgo, con AUC 0,96. Pero la conclusión principal es otra: lo que limita al sistema es la información de las variables, y vamos a mostrar cómo llegamos a eso.

## 2. Dos hallazgos de los datos definieron el diseño (0:50)

> Antes de modelar encontramos dos cosas. Primero, columnas con leakage: `execution_status` es el objetivo con otro nombre, y la GPU asignada y la espera en cola se conocen recién al asignar los recursos. Las sacamos; medimos una sola vez que dejarlas inflaba la AUC en 0,0014.
>
> Segundo, el 41 % de las filas son copias exactas de otras: reservas en lote, y los grupos de más de 50 copias se cancelan en un 95 %. No son errores de carga, así que las dejamos, pero cambian cómo hay que validar.

La diapo también nombra `execution_status_date` (cae ~90 días antes en las canceladas): es la cuarta columna excluida.

## 3. Dos validaciones (0:50)

> Con tantas copias, una validación aleatoria premia memorizar: si una copia está en entrenamiento, la otra se acierta gratis. Por eso usamos dos validaciones con los mismos folds. La aleatoria imita lo que suponemos de la competencia, que son filas del mismo conjunto de reservas. La agrupada mantiene cada lote junto y estima cómo le va al modelo con reservas nuevas.
>
> AUC es la métrica principal porque mide el orden por riesgo sin depender del umbral; accuracy, porque es la decisión que entrega el predictor. Antes de optimizar fijamos una regla: un cambio se adopta solo si mejora en al menos 4 de los 5 folds y no empeora con reservas nuevas.

## 4. Baseline (0:45)

> Probamos dos clasificadores vistos en clase. La regresión logística se queda en 0,913 y casi no se separa de entrenamiento: es sesgo por la forma lineal. Random Forest capta interacciones, como la del tipo de cliente con el compromiso, y llega a 0,956.
>
> Con más profundidad crece la brecha entre las dos validaciones, de 0,006 a 0,018, porque los árboles profundos memorizan los lotes. Aun así, el bosque sin límite también es el mejor con reservas nuevas, y por eso es el baseline.

## 5. Dónde se equivoca el modelo (0:50)

> Cruzamos el tipo de cliente con si la reserva es parte de un lote. Las reservas individuales de `cloud_marketplace` son el 41 % de las filas y tienen el 77 % de los errores: 21,4 % de error contra 4,6 % en el resto.
>
> Las cohortes que pide la consigna, `basic` y `GPU_T4`, tienen casi el doble de error. Pero casi toda esa diferencia viene de que son mayormente `cloud_marketplace`: heredan su error.

## 6. Por qué se equivoca (0:50)

> En esa región el modelo no tiene con qué decidir. Solo el 0,9 % tiene cancelaciones previas, contra 10,9 % en el resto, y casi ninguna es de un cliente que vuelve o tiene organización. Tampoco tienen las dos señales fuertes, el compromiso `locked_allocation` y el lote. El resultado son casos dudosos: el 38 % tiene probabilidad entre 0,3 y 0,7.
>
> En la operación, ahí están el 71 % de los falsos negativos, GPUs que quedan ociosas, y el 87 % de los falsos positivos, clientes que se quedarían sin recursos si se reasigna la GPU. Descartamos el umbral: ajustarlo en la región gana 0,2 puntos.

**Pase:** "Con esto, [compañero] muestra qué pasa si le damos más datos al modelo."

## Tus preguntas probables

> [!question]- ¿Por qué no usaron el dataset público del que parece venir este?
> Columnas, valores y período coinciden con *Hotel Booking Demand* con nombres cambiados (inferencia). Si es el origen, probablemente contiene las filas del test oculto con sus etiquetas, y usarlo invalidaría la competencia. Solo lo usamos como fuente de hipótesis.

> [!question]- ¿Por qué no eliminaron los duplicados?
> Son reservas en lote reales: casi todas `locked_allocation` o `research_consortium`, y la cancelación crece con el tamaño del grupo. Sacarlas cambiaría la distribución que va a ver el predictor. La memorización se controla con la validación agrupada. 79 grupos (531 filas) con features idénticos y etiquetas distintas: error irreducible.

> [!question]- ¿Por qué split aleatorio y no temporal?
> No sabemos cómo arma la cátedra el conjunto del Model Score; período y columnas sugieren que viene del mismo conjunto de reservas, y un split aleatorio imita mejor eso. Para reservas nuevas está la validación agrupada y las filas de test sin gemela. Fechas posteriores a 2017: riesgo no medido.

> [!question]- ¿Por qué AUC y accuracy y no F1?
> AUC mide el orden por riesgo sin depender del umbral. Accuracy es la decisión 0/1 del predictor; con 41,7 % de canceladas no engaña (la trivial da 0,583). F1 no cuenta los aciertos en no cancelaciones y su umbral óptimo es más bajo, empuja a predecir más cancelaciones. El límite de accuracy se cubre mirando FP y FN por separado.

> [!question]- Si `assigned_gpu_type` y `queue_wait_time` casi no cambian el resultado, ¿cómo saben que son leakage?
> Por definición: describen la asignación definitiva de recursos, posterior al momento de predecir. Medimos una vez cuánto inflaban: +0,0014 de AUC.

> [!question]- ¿El RF sin límite no sobreajusta? AUC 0,9997 en entrenamiento.
> La brecha con entrenamiento es estructural en un bosque de árboles completos. Decide la validación, y sin límite es lo mejor en los dos esquemas, también con reservas nuevas. La varianza la controla el bosque: `max_features` decorrelaciona los árboles y el promedio atenúa errores.

> [!question]- ¿Cómo definieron la región elegida?
> Reservas con `client_type = cloud_marketplace` sin ninguna fila idéntica en desarrollo: 15.855 reservas, 41 % de desarrollo, 77 % de los errores. En test, misma definición contando filas idénticas en todo el archivo.

> [!question]- ¿Por qué no un modelo separado para la región, o SMOTE?
> Un modelo separado no agrega información, y el RF ya puede separar por `client_type` en los primeros cortes (inferencia). SMOTE no ataca el problema: la región no está desbalanceada (36 % de cancelaciones), y en tabulares puede generar combinaciones imposibles.

> [!question]- ¿Por qué no bajar el umbral para detectar más cancelaciones?
> Con costos iguales, 0,5 es el óptimo. Si un FP costara el doble que un FN, el umbral subiría a ~0,62, no bajaría. En la región el mejor umbral (0,48) gana solo 0,2 puntos.

> [!question]- ¿Por qué `basic` y `GPU_T4` no son la región problemática si la consigna las pide?
> Tienen casi el doble de error que `standard` y `GPU_T1`, pero el 93 % y el 79 % de sus filas son `cloud_marketplace`; dentro de esa cohorte la diferencia casi desaparece (`basic` 19,5 % contra `standard` 18,6 %). Heredan el error por composición.

## Verificación

Números contrastados el 11/11 contra el notebook ejecutado (`tp3_gpu_reservations.ipynb`) y las diapos HTML del repo.
