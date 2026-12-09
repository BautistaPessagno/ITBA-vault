---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: 2026-10-07
Materia: "[[Machine Learning.base|Machine Learning]]"
temas:
  - TP2
  - Bank Marketing
  - Defensa oral
  - Orador A
---
# ML TP2 - Guion Orador A

[Machine Learning](Categories/Machine%20Learning.base)

Tu parte de la defensa del TP2. El guion completo, con los bloques de B y C y todas las preguntas, está en [ML TP2 - Guion de defensa](ML%20TP2%20-%20Guion%20de%20defensa.md).

**Tu bloque:** el problema y los datos. Unos **3:10** sobre un total de 9:55.
Armás el contexto: el desbalance, la decisión del split por la deriva temporal y el paso del EDA a las decisiones.

| Diapositiva | Tiempo |
|---|---:|
| 1. Portada | 0:15 |
| 2. Problema y datos | 0:50 |
| 3. Los datos cambian con el tiempo | 0:55 |
| 4. Del EDA a las decisiones | 1:10 |

---

## 1. Portada (15 s)

"El objetivo del trabajo es decidir a qué clientes conviene llamar en una campaña de plazo fijo. Comparamos Naive Bayes, SVM, KNN y Random Forest con validación cruzada, y estimamos cómo funcionaría el modelo elegido con clientes nuevos."

## 2. Problema y datos (50 s)

"El dataset tiene 41.188 llamadas y 20 variables. Sólo el 11,3 % de los clientes contrató, así que las clases están desbalanceadas. Quitamos 12 filas exactamente duplicadas para que una copia no quedara en entrenamiento y otra en validación o test. Reservamos 20 % para test con un split estratificado por `y`. Elegimos 20 % porque deja unos 928 positivos para estimar el recall con estabilidad. El EDA para modelar se hizo sólo con desarrollo; antes del split revisamos integridad, balance y períodos para diseñar la partición. Modelo, hiperparámetros y umbral se eligieron con validación cruzada de 5 folds, y test se usó una sola vez al final."

## 3. Los datos cambian con el tiempo (55 s)

"La documentación dice que las filas están ordenadas por fecha, de mayo de 2008 a noviembre de 2010. El gráfico muestra que la tasa de éxito pasa de 4,8 % en 2008 a 52,1 % en 2010, acompañando la caída del euribor. Las cinco variables macro casi no varían entre clientes de una misma fecha: funcionan como un reloj. Teníamos que decidir el split. Un split temporal hubiera dejado test con 31 a 46 % de positivos contra 6 a 7 % en desarrollo; eso evalúa otro escenario, relevante para campañas futuras. Elegimos el split aleatorio estratificado para comparar sobre la mezcla histórica, sabiendo que no demuestra rendimiento en campañas futuras. La consigna pide k-fold, pero no obliga a mezclar aleatoriamente. Al final lo cuantificamos."

## 4. Del EDA a las decisiones (1 min 10 s)

"El EDA lo usamos para decidir. A la izquierda está cuánto cambia la tasa de `yes` entre las categorías de cada variable. `housing`, `loan` y `day_of_week` la mueven menos de 2 puntos, así que las excluimos. En KNN, una variable sin información igual entra en la distancia y agrega ruido. También excluimos `pdays`: el 96 % vale 999, se solapa con `poutcome` y no mejoró la CV al reincorporarlo. Y excluimos `emp.var.rate`, que tiene correlación 0,97 con `euribor3m`. Dejamos `unknown` como categoría porque es informativo: los clientes con `default` desconocido aceptan 5,3 % contra 12,8 % de los que no están en mora. Aplicamos `log1p` a `campaign` y `previous`, que tienen colas largas. A la derecha, la edad tiene una relación en U: jóvenes y mayores de 60 aceptan mucho más. Es una no linealidad. Las exclusiones las verificamos después por validación cruzada, y eso nos hizo reincorporar `nr.employed`, que mejoraba a Naive Bayes."

**Pase a B:** "Con los datos preparados, [nombre de B] cuenta cómo evitamos que el modelo haga trampa y cómo lo evaluamos."

---

## Si se reparten las conclusiones (opción 1 del guion)

Para equilibrar tiempos, el guion propone que en la diapositiva 11 vos digas las mejoras, porque retoman la deriva que mostraste. Si el grupo elige esa opción, tu frase es:

"Como mejoras: validación temporal y reentrenamiento, un umbral basado en el costo real, y más información previa a la llamada."

---

## Preguntas que te tocan primero

**¿Por qué no hicieron un split temporal si los datos están ordenados por fecha?**
Elegimos estimar rendimiento sobre una mezcla histórica similar mediante split aleatorio estratificado. No era obligatorio: la consigna pide k-fold, pero no obliga a shuffle. Un split temporal sería apropiado para evaluar campañas futuras, precisamente porque hay cambio de distribución (test hubiera tenido 31 a 46 % de positivos contra 6 a 7 % en desarrollo). Medimos esa limitación aparte usando sólo desarrollo.

**¿Por qué 20 % de test y no 10 % como en el TP1?**
Con 11 % de positivos, un test de 10 % tendría unos 464 positivos. Con 20 % hay 928, y el recall y la precisión se estiman con menos variabilidad. Desarrollo sigue teniendo 32.940 filas.

**¿Por qué dejar `unknown` como categoría en vez de imputar o eliminar?**
Porque es informativo: `default = unknown` acepta 5,3 % frente a 12,8 % de `default = no`. Eliminar esas filas habría tirado el 21 % de los datos, e imputar con la moda habría borrado la señal. La documentación admite tratarlo como categoría.

**¿Por qué `default = yes` se agrupó con `unknown`?**
Porque había 2 filas en desarrollo: hay evidencia muy escasa para estimar esa categoría por separado. La variable quedó como "consta que no está en mora". Un cliente en mora no puede quedar del lado de `no`, así que se agrupa con `unknown`.

**Si `nr.employed` y `euribor3m` tienen correlación 0,94, ¿por qué dejaron las dos?**
El EDA proponía excluir `nr.employed`, pero la verificación por CV mostró que agregarla mejora Naive Bayes (+0,007 el gaussiano, +0,004 el categórico) sin afectar a RF ni a KNN. Aporta información propia, así que la reincorporamos. `emp.var.rate` no sumaba nada encima y quedó afuera.

---

## Fuentes

- Reparto de oradores: [guion original](../proyectos_itba/machine_learining/TP/machine-learning/entregas/tp2-bank-marketing/guion_defensa.md) del repositorio `machine-learning`, commit `7acbf29` (06/10/2026).
- Texto de las diapositivas 2 a 4 y de las respuestas: la versión con precisiones metodológicas de [ML TP2 - Guion de defensa](ML%20TP2%20-%20Guion%20de%20defensa.md). En el repo, la diapositiva 3 dice que el split aleatorio "es lo que supone la consigna con k-fold"; acá se usa la corrección del vault: la consigna pide k-fold pero no obliga a mezclar al azar.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Machine Learning)**

- [ML TP2 - Guion de defensa](ML%20TP2%20-%20Guion%20de%20defensa.md): Guion completo, con los tres oradores y todas las preguntas.
- [ML TP2 - Entender el proyecto Bank Marketing](ML%20TP2%20-%20Entender%20el%20proyecto%20Bank%20Marketing.md): Explicación de las decisiones y sus límites.
- [ML TP2 - Resumen para clasificación supervisada](ML%20TP2%20-%20Resumen%20para%20clasificaci%C3%B3n%20supervisada.md): Preparación teórica y requisitos de la consigna.

<!-- notas-relacionadas:fin -->
