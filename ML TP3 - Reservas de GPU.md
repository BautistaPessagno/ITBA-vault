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
  - Data-centered
---
# ML TP3 - Reservas de GPU

[Machine Learning](Categories/Machine%20Learning.base)

TP3 "final" de la materia, en formato competencia. Predecir si una reserva de GPU se cancela (`canceled_job`). Grupo 11: Migliaro, Pessagno, Celestino.

## Estado (11/11/2026)

| Qué | Estado |
|---|---|
| Notebook, PPT y predictor `predictor_v1_Grupo_11.zip` | Hechos (repo `proyectos_itba/machine_learining/TP/machine-learning/entregas/tp3-gpu-reservations`, último commit 6f25ae4) |
| Envío 24 h antes (10/11) | Según el calendario de la cátedra; no verifiqué el mail de envío |
| Defensa | **Mié 11/11 16:40** (10 min de exposición + 10 de preguntas) |
| Predictor final | Se puede reenviar hasta el **18/11 a las 16 h**; cuenta la última submission |
| Nota | 90 % score del modelo (submission del 18/11) + 10 % presentación. Top 1 modelo y top 4 combinado eximidos del final; presentan el 25/11 |
| Pendiente después de la defensa | Si la cátedra aclara la métrica del Model Score, el formato de `X` o de salida, ajustar el predictor antes del 18/11 |

## Resumen del trabajo

- **Datos:** 47.842 reservas, 41,7 % canceladas. Test 20 % estratificado (9.569 filas), desarrollo 38.273.
- **Leakage excluido:** `execution_status`, `execution_status_date`, `assigned_gpu_type`, `queue_wait_time` (las dos últimas inflaban la AUC +0,0014).
- **Lotes:** 41 % de las filas en 3.499 grupos de filas idénticas; se conservan y se controla con `StratifiedGroupKFold`.
- **Métricas:** AUC (principal) + accuracy.
- **Baseline:** Random Forest sin límite de profundidad, AUC 0,956 (aleatoria) / 0,937 (agrupada).
- **Diagnóstico:** reservas individuales de `cloud_marketplace` = 41 % de filas y 77 % de errores; falta información (historial del cliente), no filas.
- **Modelo final:** promedio 50/50 de Random Forest (100 árboles, `max_features` 0,2) y `HistGradientBoostingClassifier`, umbral 0,5. Test: **AUC 0,960, accuracy 0,889**. Con reservas nuevas se espera ~0,94 / 0,86.

## Notas relacionadas

- [ML TP3 - Guion de defensa](ML%20TP3%20-%20Guion%20de%20defensa.md): guion completo, oradores A, B y C, y preguntas.
- [ML TP3 - Guion Orador A](ML%20TP3%20-%20Guion%20Orador%20A.md): parte de Bautista (asumido A, a confirmar).
- [ML Clase 11 - Diagnóstico de ML](ML%20Clase%2011%20-%20Diagnóstico%20de%20ML.md) y [ML Clase 12 - Algoritmos Avanzados y MLOps](ML%20Clase%2012%20-%20Algoritmos%20Avanzados%20y%20MLOps.md): teoría que usa el TP.
