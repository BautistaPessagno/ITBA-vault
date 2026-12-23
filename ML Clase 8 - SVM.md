---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: "2026-09-30"
Materia: "[[Machine Learning.base|Machine Learning]]"
temas:
  - Support Vector Machines
  - Hiperplano de separación
  - Separabilidad lineal
  - Margen maximal
  - Vectores de soporte
  - Hard margin y soft margin
  - Variables de holgura
  - Regularización y parámetro C
  - Kernel trick
  - Kernel lineal, polinómico y RBF
  - Gamma
  - Clasificación multiclase
  - One-vs-one y one-vs-rest
  - Escalado de atributos
  - One-Class SVM
  - Detección de anomalías
---
# ML Clase 8 - SVM

[Machine Learning.base](Categories/Machine%20Learning.base)

> [!info] Fuentes y numeración
> Resumen de Clase 8. SVM (archivado en `Pasados/A4C1/Machine_Learning/teoricas/Clase 8. SVM.pptx.pdf`), de la cátedra. Las referencias a páginas usan la posición dentro del PDF, porque algunas diapositivas tienen otra numeración impresa.
> La [nota de Wispr Flow compartida](https://notes.wisprflow.ai/shared/nfGTv2tEe7W1_l0SbjX1vb2-vZhtrx2-BOn1uVSNESc), creada el 17/09/2026, trata árboles de decisión y Random Forest. Ese contenido ya está en [Clase 7](ML%20Clase%207%20-%20Arboles%20de%20decision.md); no se usa como transcripción de SVM.

## Resumen

- SVM busca una frontera de separación con **margen amplio** respecto de los datos. En el caso lineal, la frontera es un hiperplano.
- Los vectores de soporte son las observaciones que sostienen la solución. En margen duro están sobre los bordes del margen.
- El margen duro exige separar todas las observaciones. El margen tolerante permite violaciones para no deformar toda la frontera por unos pocos puntos.
- Los kernels permiten construir fronteras no lineales en el espacio original mediante productos internos en un espacio de características transformado.
- Con RBF se ajustan conjuntamente $C$ y $\gamma$. También hay que escalar las variables.
- Para varias clases se combinan clasificadores binarios. One-Class SVM, en cambio, aprende una región de datos normales para detectar anomalías.

## 1. Hiperplano y regla de clasificación

Para una observación $x\in\mathbb{R}^p$, definimos:

$$
f(x)=b_0+b_1x_1+\cdots+b_px_p=b_0+b^\top x.
$$

La frontera es $H=\{x:f(x)=0\}$. En dos dimensiones es una recta; en tres, un plano; en $p$ dimensiones, un hiperplano de dimensión $p-1$.

Usamos etiquetas $y_i\in\{-1,+1\}$:

$$
\hat y=\operatorname{sign}(f(x)).
$$

- $f(x)>0$: clase $+1$.
- $f(x)<0$: clase $-1$.
- $f(x)=0$: el punto está sobre la frontera.

Un conjunto es linealmente separable si existe un hiperplano tal que:

$$
y_i f(x_i)>0\qquad\text{para todos los ejemplos.}
$$

La multiplicación por $y_i$ permite escribir las condiciones de ambas clases en una sola desigualdad.

### Ejemplo de las diapositivas

Para $f(x)=-2-4x_1+3x_2$:

| Punto | Clase real | $f(x)$ | $y f(x)$ | Resultado |
|---|---|---|---|---|
| $(2,10)$ | $+1$ | $20$ | $20$ | Correcto |
| $(6,4)$ | $-1$ | $-14$ | $14$ | Correcto |

### Score y distancia

La distancia geométrica al hiperplano es:

$$
d(x,H)=\frac{|f(x)|}{\|b\|_2}.
$$

Las slides usan $|f(x)|$ como indicador de cercanía. Para un mismo modelo es proporcional a la distancia; coincide con ella si $\|b\|_2=1$. Un valor grande indica que el punto está lejos de la frontera, pero **no es una probabilidad de acierto**.

## 2. Margen maximal y vectores de soporte

Cuando hay varias rectas que separan correctamente los datos, SVM elige la que maximiza la distancia al ejemplo más cercano.

En la convención de la cátedra, el **margen $M$** es la distancia desde $H$ hasta el punto más cercano. La franja completa entre $H^+$ y $H^-$ mide $2M$.

![Hiperplano separador y bordes del margen](Attachments/ML-C8-margen-maximal.png)

*Página 22 del PDF. La línea continua es la frontera; las discontinuas pasan por los vectores de soporte. El texto define el margen desde la frontera hasta cada borde; la flecha del dibujo abarca la franja completa, de ancho $2M$.*

La formulación de la página 24 es:

$$
\max_{b_0,b,M} M
$$

sujeto a:

$$
y_i(b_0+b^\top x_i)\ge M\quad\forall i,
\qquad \sum_{j=1}^{p}b_j^2=1.
$$

La normalización de $b$ evita aumentar artificialmente $M$ multiplicando todos los coeficientes por una constante, sin mover la frontera.

Los puntos sobre los hiperplanos de margen se llaman **vectores de soporte**. En el caso de margen duro, esos puntos determinan la frontera óptima.

**Pregunta de la clase:** si eliminamos el 80% de los datos que están muy lejos de la frontera y conservamos todos los vectores de soporte, ¿cambia el hiperplano? Bajo las condiciones del ejemplo de margen duro, no. Quitamos restricciones que no estaban determinando el óptimo.

La construcción geométrica inicial de las slides une los puntos más cercanos de las envolventes convexas de ambas clases y traza el hiperplano perpendicular por el punto medio. Esta intuición corresponde al caso separable.

## 3. Por qué hace falta un margen tolerante

Un único punto cercano a la otra clase puede achicar mucho el margen o impedir por completo la separación lineal. Exigir cero errores puede producir una frontera muy sensible a ese punto.

El **soft margin** permite que algunas observaciones invadan el margen o incluso queden mal clasificadas. Se busca una separación que generalice mejor.

### Formulación de la cátedra

En la página 30 se maximiza $M$ sujeto a:

$$
y_i(b_0+b^\top x_i)\ge M(1-\varepsilon_i),
$$

$$
\|b\|_2^2=1,\qquad
\varepsilon_i\ge0,\qquad
\sum_{i=1}^{n}\varepsilon_i\le C_{\text{presupuesto}}.
$$

Cada $\varepsilon_i$ mide una violación permitida. Si tomamos la holgura mínima necesaria para satisfacer la restricción:

| Holgura | Ubicación |
|---|---|
| $\varepsilon_i=0$ | Sobre el borde del margen o más lejos, del lado correcto |
| $0<\varepsilon_i<1$ | Dentro del margen, todavía bien clasificado |
| $\varepsilon_i=1$ | Sobre el hiperplano separador |
| $\varepsilon_i>1$ | Del lado incorrecto del hiperplano |

Una holgura positiva no significa necesariamente un error de clasificación. Puede ser solamente una invasión del margen.

### Atención: las slides usan dos convenciones para $C$

> [!warning] Identificar qué significa $C$ antes de interpretar su efecto
> En la página 30, $C$ limita la suma de violaciones: **más $C$ permite más tolerancia**. Con $C=0$ se recupera el margen duro, si los datos son separables.
> En la página 49, titulada "Cómo actúan C y γ", $C$ es el **costo** de violar el margen: **más $C$ penaliza más las violaciones**. Esta es la convención de `SVC`.

Como complemento, la formulación penalizada habitual es:

$$
\min_{w,b_0,\xi}\frac12\|w\|_2^2+C_{\text{penalización}}\sum_i\xi_i
$$

sujeto a $y_i(w^\top x_i+b_0)\ge1-\xi_i$ y $\xi_i\ge0$.

El primer término favorece un margen amplio; el segundo cobra por las violaciones. En esta convención, un $C$ pequeño regulariza más. No hay que trasladar el mismo valor numérico entre ambas formulaciones. [Referencia de SVM en scikit-learn](https://scikit-learn.org/stable/modules/svm.html#mathematical-formulation).

## 4. Separación no lineal mediante nuevas características

Si ninguna recta separa las clases en el espacio original, podemos transformar las características mediante $\phi(x)$ y buscar un hiperplano en ese nuevo espacio.

El ejemplo de las páginas 34 y 35 tiene:

- Clase $-1$: los cuatro puntos $(\pm2,\pm2)$.
- Clase $+1$: los cuatro puntos $(\pm1,\pm1)$.

La transformación usada es:

$$
\phi(x_1,x_2)=(x_1,x_2,x_1^2).
$$

La tercera coordenada vale $4$ para la primera clase y $1$ para la segunda. Por lo tanto, un plano como $z=2.5$ las separa. Es un ejemplo concreto de cómo una transformación no lineal puede volver separable un conjunto.

![Transformación de los puntos de dos a tres dimensiones](Attachments/ML-C8-transformacion-3D.png)

*Página 35 del PDF. Al agregar $x_1^2$, las clases quedan a distintas alturas y un plano horizontal puede separarlas.*

En general se pueden agregar cuadrados, potencias u otras funciones. Aumentar la dimensión también aumenta la flexibilidad del modelo y exige controlar el sobreajuste.

## 5. Kernels

Un kernel expresa el producto interno entre dos observaciones en un espacio transformado:

$$
K(x,z)=\langle\phi(x),\phi(z)\rangle.
$$

El **kernel trick** permite calcular esa similitud sin construir explícitamente todas las coordenadas de $\phi(x)$.

Las slides escriben la decisión como:

$$
f(x)=b_0+\sum_{i\in SV}\alpha_i K(x,x_i).
$$

La suma recorre los vectores de soporte. En esta notación, $\alpha_i$ incorpora el signo de la clase; en otros textos se escribe $\sum_i a_i y_i K(x,x_i)$ con $a_i\ge0$.

### Kernels de la clase

| Kernel | Expresión de las slides | Interpretación |
|---|---|---|
| Lineal | $K(x,z)=x^\top z$ | Hiperplano en el espacio original |
| Polinómico | $K(x,z)=(1+x^\top z)^d$ | Introduce combinaciones polinómicas; $d$ controla el grado |
| Radial o RBF | $K(x,z)=\exp(-\gamma\|x-z\|_2^2)$ | La similitud disminuye con la distancia |

Una frontera puede ser lineal en el espacio transformado y no lineal en el espacio original. Cambiar el kernel cambia la geometría de la separación.

## 6. Efecto de $C$ y $\gamma$ en RBF

En esta sección, $C$ es la **penalización** usada en la página 49.

| Parámetro | Valor pequeño | Valor grande |
|---|---|---|
| $C$ | Más regularización; tolera más violaciones | Penaliza más las violaciones y prioriza el ajuste |
| $\gamma$ | Influencia de mayor alcance; frontera más suave | Influencia más local; puede generar fronteras muy detalladas |

![](Attachments/ML-C8-C-y-gamma.png)

*Página 49 del PDF, numerada 73 en la diapositiva.*

La combinación importa. Un $C$ alto con $\gamma$ alto puede adaptar la frontera a puntos aislados. Valores demasiado restrictivos pueden producir underfitting. Se eligen conjuntamente mediante validación cruzada, no mirando solamente el resultado en entrenamiento.

## 7. Por qué hay que escalar los atributos

SVM usa productos internos y distancias. Una variable medida en millones puede dominar a otra medida en decenas, aunque no aporte más información.

La estandarización de la variable $j$ es:

$$
z_j=\frac{x_j-\mu_j}{\sigma_j}.
$$

> [!note] Fórmula de la diapositiva
> En la página 54 la fórmula aparece con caracteres defectuosos y no se ve la división. La estandarización divide por la desviación estándar, como se muestra arriba.

Para evitar filtración de información, se calculan $\mu_j$ y $\sigma_j$ con los datos de entrenamiento y se aplican al conjunto de validación o test. En validación cruzada, el escalado se ajusta dentro de cada fold. Este procedimiento retoma [EDA, regularización y métricas](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md).

## 8. Clasificación multiclase

El SVM binario distingue dos clases. Para $k$ clases, las diapositivas presentan dos estrategias:

| Estrategia | Entrenamiento | Cantidad de modelos | Predicción |
|---|---|---|---|
| Uno contra uno, OvO | Un modelo por cada par de clases; ignora las demás en ese modelo | $k(k-1)/2$ | Gana la clase más votada |
| Uno contra el resto, OvR | Un modelo distingue una clase de todas las demás | $k$ | Gana la clase cuyo clasificador tiene mayor score $f(x)$ |

Para siete clases, OvO necesita $21$ modelos y OvR necesita $7$.

## 9. Aplicación de las slides: MoodRec

La página 55 muestra un sistema para reconocer siete emociones faciales:

1. Detectar la cara y la región de interés.
2. Alinear la pose.
3. Preparar la imagen en gris y aplicar Sobel.
4. Extraer un vector de características HOG.
5. Clasificar con SVM RBF.
6. En video, combinar las predicciones usando la moda temporal.

El ejemplo usa KDEF con 4900 imágenes y reporta una búsqueda con `GridSearchCV` que seleccionó $C=10$ y $\gamma=0.01$. Para video menciona BAUM1, con 240 videos y seguimiento por centroides. Esos hiperparámetros pertenecen a ese ejemplo; no son valores universales.

## 10. One-Class SVM y anomalías

La última página presenta One-Class SVM mediante dos gráficos. La idea es aprender una región que describa datos normales y marcar como anomalías las observaciones que quedan fuera.

![](Attachments/ML-C8-one-class.png)

*Página 56 del PDF, numerada 78 en la diapositiva.*

En el espacio transformado, el esquema busca separar los datos del origen con margen, permitiendo excepciones. Con un kernel no lineal, esto puede producir una región cerrada alrededor de los datos en el espacio original.

**Complemento de implementación:** `OneClassSVM` predice $+1$ para observaciones normales y $-1$ para anomalías. Su parámetro `nu` limita por arriba la fracción de errores de entrenamiento y por abajo la fracción de vectores de soporte. No fija exactamente el porcentaje de anomalías futuras. [Documentación de OneClassSVM](https://scikit-learn.org/stable/modules/generated/sklearn.svm.OneClassSVM.html).

One-Class SVM no es lo mismo que uno contra el resto: OvR usa etiquetas de varias clases conocidas; One-Class SVM aprende qué observaciones se parecen a la distribución de referencia.

## Preguntas de repaso

1. **¿Qué diferencia hay entre separar correctamente y maximizar el margen?** Puede haber muchos hiperplanos sin errores; el de margen maximal maximiza la distancia al punto más cercano.
2. **¿Por qué normalizar $b$?** Para que agrandar los coeficientes sin mover la frontera no parezca una mejora del margen.
3. **¿Toda violación del margen es un error?** No. Un punto puede estar dentro del margen y seguir del lado correcto.
4. **¿Qué ocurre si aumento $C$?** Primero hay que identificar la convención: como presupuesto permite más violaciones; como penalización las castiga más.
5. **¿Qué hace un $\gamma$ grande?** Hace más local la influencia de cada observación en el kernel RBF.
6. **¿Por qué escalar antes de entrenar?** Porque las escalas afectan los productos internos y las distancias.
7. **¿El kernel entrega una clase?** No. Calcula una similitud que participa en la función de decisión.
8. **¿One-Class SVM necesita ejemplos etiquetados de cada anomalía?** No. Aprende una región de referencia y detecta desviaciones respecto de ella.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia, Machine Learning**

- [ML Clase 9 - Aprendizaje Basado en Instancias](ML%20Clase%209%20-%20Aprendizaje%20Basado%20en%20Instancias.md) — Próxima clase: aprendizaje basado en instancias y k-NN.
- [ML Clase 7 - Arboles de decision](ML%20Clase%207%20-%20Arboles%20de%20decision.md): clase anterior; permite comparar las particiones por umbrales con las fronteras y márgenes de SVM.

- [ML Clase 3 - EDA, Feature selection, Regularización y Métricas](ML%20Clase%203%20-%20EDA,%20Feature%20selection,%20Regularización%20y%20Métricas.md): escalado, regularización y validación para elegir hiperparámetros.
- [ML Clase 4 - Regresión Logística y Métricas de Evaluación](ML%20Clase%204%20-%20Regresión%20Logística%20y%20Métricas%20de%20Evaluación.md): compara scores, probabilidades y evaluación de clasificadores.

<!-- notas-relacionadas:fin -->
