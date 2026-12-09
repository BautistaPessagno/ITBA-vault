---
categories:
  - "[[ITBA.base|ITBA]]"
Tags:
  - Clase
Created: 2026-10-12
Materia: "[[Economia.base|Economia]]"
temas:
  - monopolio
  - poder de mercado
  - ingreso marginal y elasticidad
  - pérdida de eficiencia
  - regulación y monopolio natural
  - monopsonio
  - discriminación de precios
  - competencia monopolística
  - oligopolio y equilibrio de Nash
  - cárteles y demanda residual
---
# Economía - Micro clase 5: competencia imperfecta

[Economía](Categories/Economia.base)

## Resumen

Una empresa con poder de mercado enfrenta una demanda descendente: para vender más debe aceptar un precio menor, si cobra un precio uniforme. Elige cantidad igualando ingreso marginal y costo marginal, y obtiene el precio de la curva de demanda. La competencia monopolística agrega diferenciación y entrada libre; el oligopolio exige considerar las respuestas de los competidores.

Fuente: [Clase005.pdf](%5FMaterial/economia/teoricas/mirco/Clase005.pdf), 50 páginas. El [cronograma](%5FMaterial/economia/Crono%202%202026.pdf) programa estos temas para el **25 de agosto de 2026**. El título sigue la numeración del PDF; no se dispone aquí de una grabación de esa fecha.

## 1. Monopolio y barreras de entrada

Un monopolio tiene un único vendedor y no enfrenta sustitutos cercanos. La demanda de la empresa es la del mercado. Puede influir sobre el precio, pero sigue limitado por cuánto están dispuestos a comprar los consumidores a cada precio.

El PDF distingue tres orígenes de las barreras de entrada: control de un recurso clave, exclusividad otorgada por las autoridades y una estructura de costos que hace más eficiente a un solo productor. El último caso es el monopolio natural.

## 2. Ingreso marginal y decisión de producción

Con precio uniforme:

$$IT(Q)=P(Q)Q\qquad IMg(Q)=P(Q)+Q P'(Q)$$

Si la demanda es descendente, $P'(Q)<0$, por lo que $IMg<P$. La unidad adicional aporta su precio, pero obliga a bajar el precio de todas las unidades vendidas.

Para una demanda lineal:

$$P=a-bQ\qquad IT=aQ-bQ^2\qquad IMg=a-2bQ$$

El ingreso marginal tiene la misma ordenada al origen y el doble de pendiente que la demanda. El procedimiento es:

1. Obtener $IT$, $IMg$ y $CMg$.
2. Resolver $IMg=CMg$ para encontrar la cantidad candidata.
3. Sustituir esa cantidad en la demanda para hallar el precio.
4. Calcular $\pi=PQ-CT$ y verificar máximo, factibilidad y conveniencia frente a no producir.

**El precio no se lee sobre el ingreso marginal.** La igualdad marginal elige $Q$; la demanda determina cuánto se puede cobrar por esa cantidad.

### Ejemplo del PDF, páginas 8 y 9

$$P=40-Q\qquad CT=50+Q^2$$
$$IMg=40-2Q\qquad CMg=2Q$$
$$40-2Q=2Q\quad\Rightarrow\quad Q^*=10,\quad P^*=30$$

Entonces $IT=300$, $CT=150$, $CMe=15$ y:

$$\pi=300-150=(30-15)10=150$$

![Ejemplo de monopolio](Attachments/Economia%20-%20Clase005%20-%20Ejemplo%20de%20monopolio.png)

*La página 9 imprime "beneficios = IT = CT". Es una errata: corresponde $IT-CT$.*

## 3. Elasticidad y margen sobre el costo

Con elasticidad precio de la demanda $\varepsilon_d<0$:

$$IMg=P\left(1+\frac{1}{\varepsilon_d}\right)$$

En un óptimo interior con precio uniforme:

$$\frac{P-CMg}{P}=-\frac{1}{\varepsilon_d}$$

Esta forma algebraica desarrolla la relación de las páginas 10 y 14: cuanto más elástica es la demanda en el punto elegido, menor es el margen sobre el costo marginal. Si $CMg>0$, el óptimo interior debe estar en el tramo elástico, $|\varepsilon_d|>1$. En el tramo inelástico, reducir cantidad aumenta el ingreso total y ahorra costos.

### Por qué no hay una curva de oferta independiente de la demanda

En competencia, el precio dado se compara con el marginal. En monopolio, el ingreso marginal depende de la demanda completa. Un desplazamiento de demanda puede cambiar el precio sin cambiar la cantidad, o la cantidad sin cambiar el precio, como muestran las páginas 12 y 13.

Por eso no corresponde identificar $CMg$ con una curva de oferta del monopolio.

## 4. Bienestar y regulación

Frente al resultado competitivo con los mismos costos, el monopolio de precio uniforme suele producir menos y cobrar más. Parte de lo que pierde el consumidor pasa al productor, pero otra parte se pierde porque dejan de realizarse intercambios cuyo valor para el comprador supera su costo de producción.

La **pérdida irrecuperable de eficiencia** es esa reducción del excedente total. No es igual a toda la caída del excedente del consumidor ni al beneficio del monopolista.

Como extensión calculada del ejemplo anterior, el resultado competitivo cumpliría:

$$40-Q_C=2Q_C\quad\Rightarrow\quad Q_C=\frac{40}{3},\quad P_C=\frac{80}{3}$$

Con curvas lineales, la pérdida del monopolio es el triángulo entre demanda y marginal desde $Q_M=10$ hasta $Q_C$:

$$PE=\frac{1}{2}\left(\frac{40}{3}-10\right)(30-20)=\frac{50}{3}\approx16{,}67$$

### Precio máximo y monopolio natural

Un precio máximo bien elegido puede aumentar la producción de un monopolio y reducir la pérdida de eficiencia. Si se fija demasiado bajo, puede reducir la oferta o hacer inviable la operación. La respuesta difiere del caso competitivo porque cambia el ingreso marginal relevante del monopolista.

![Regulación del precio](Attachments/Economia%20-%20Clase005%20-%20Regulaci%C3%B3n%20de%20precios.png)

En un monopolio natural, el costo medio cae en el rango relevante de demanda y $CMg<CMe$. Regular con $P=CMg$ logra la cantidad eficiente, pero puede dejar ingresos insuficientes para cubrir los costos totales. Regular con $P=CMe$ permite cubrirlos, a costa de una cantidad menor que la eficiente. La comparación está en la página 19.

Las páginas 17 a 20 también mencionan apertura de mercados, sustitutos, impuestos de suma fija y subsidios. No todos afectan igual a la cantidad: un impuesto fijo reduce beneficio sin cambiar directamente el costo marginal.

## 5. Monopsonio

El monopsonio tiene un único comprador; el oligopsonio, pocos compradores. El poder de mercado está del lado de quien compra y puede permitirle influir sobre el precio que paga. La página 21 lo presenta como contraste con el monopolio; no desarrolla aquí un modelo algebraico adicional.

## 6. Discriminación de precios

Consiste en cobrar precios diferentes por bienes similares según el comprador o las condiciones de compra. Para sostenerla hace falta poder de mercado y limitar la reventa que permitiría arbitrar entre precios.

| Grado | Cómo diferencia precios | Idea económica |
|---|---|---|
| Primero | Cobra por cada unidad la disposición máxima a pagar | En el caso perfecto, captura el excedente del consumidor |
| Segundo | Ofrece cantidades, bloques o planes diferentes | El comprador se selecciona mediante su elección |
| Tercero | Separa grupos identificables con demandas distintas | Cobra precios según la elasticidad de cada grupo |

La discriminación perfecta de primer grado puede llevar la cantidad hasta donde la disposición marginal a pagar iguala al costo marginal. No se debe trasladar a ese caso la cantidad del monopolio de precio único.

### Tercer grado

Con dos grupos servidos y un costo que depende de la producción total:

$$Q_T=Q_1+Q_2$$
$$IMg_1(Q_1)=IMg_2(Q_2)=CMg(Q_T)$$

Se calculan ambos ingresos marginales, se asignan cantidades hasta igualarlos al marginal total y se obtiene cada precio en su propia demanda. Si aparece una cantidad negativa, ese grupo no pertenece a la solución interior y hay que revisar la esquina correspondiente.

![Discriminación de tercer grado](Attachments/Economia%20-%20Clase005%20-%20Discriminaci%C3%B3n%20de%20tercer%20grado.png)

*PDF, página 29. Al mismo costo marginal, el grupo con demanda menos elástica en su óptimo paga un precio mayor. No se comparan solamente las pendientes.*

## 7. Competencia monopolística

Hay muchas empresas, productos diferenciados y libertad de entrada y salida. Cada empresa tiene cierto poder de precio porque su producto no es idéntico al de las demás, aunque enfrenta sustitutos cercanos.

En el corto plazo elige $IMg=CMg$ y puede tener beneficios o pérdidas. Si hay beneficios, entran competidores y disminuye la demanda de cada empresa existente.

En el equilibrio de largo plazo del modelo:

$$P=CMe\qquad P>CMg\qquad\pi_{\text{económica}}=0$$

![Competencia monopolística](Attachments/Economia%20-%20Clase005%20-%20Competencia%20monopol%C3%ADstica.png)

La demanda es tangente al costo medio. La empresa suele producir por debajo de la escala que minimiza ese costo, lo que se llama capacidad excedente. Beneficio económico cero no implica ausencia de poder de mercado.

## 8. Oligopolio, Nash y cárteles

En un oligopolio hay pocas empresas, barreras de entrada y productos que pueden ser homogéneos o diferenciados. Cada firma debe anticipar cómo reaccionarán las otras cuando cambie su precio o cantidad.

En un equilibrio de Nash, ninguna empresa mejora su resultado cambiando unilateralmente su decisión, dadas las decisiones de sus rivales. No exige que el resultado sea el mejor para todas en conjunto.

Un cártel acuerda explícitamente precios o cantidades para aumentar el beneficio conjunto. Tiene dos dificultades: controlar la oferta relevante y evitar que sus miembros se desvíen. A un miembro puede convenirle vender más aprovechando el precio alto que sostienen los demás.

**Corrección de la página 45.** La tentación de hacer trampa es un obstáculo para sostener el acuerdo, no una condición favorable.

### Demanda residual

La demanda que enfrenta el cártel es la demanda total menos lo que ofrecen quienes están fuera:

$$Q_{D,\text{cártel}}(P)=Q_{D,\text{total}}(P)-Q_{S,\text{resto}}(P)$$

![Cárteles: OPEP y CIPEC](Attachments/Economia%20-%20Clase005%20-%20C%C3%A1rteles%20OPEP%20y%20CIPEC.png)

*Ejemplos históricos del PDF, páginas 46 a 50. Se usan para comparar elasticidades, no como diagnóstico actual de esas organizaciones.*

Si los consumidores sustituyen poco y los productores externos responden poco al precio, la demanda residual es menos elástica y el cártel tiene más poder. Una oferta externa muy elástica o una demanda total elástica limitan su capacidad de subir precios.

## Preguntas de repaso

1. ¿Por qué $IMg<P$ con precio uniforme? Vender una unidad más obliga a bajar el precio de las anteriores.
2. ¿Por qué el monopolio puede tener pérdidas? El poder de mercado no garantiza cubrir costos totales.
3. ¿Beneficio económico cero implica $P=CMg$? No; la competencia monopolística de largo plazo es un contraejemplo.
4. ¿Qué impide que un cártel funcione automáticamente como un monopolio? La oferta externa y los incentivos de sus miembros a incumplir.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [Micro clase 4: competencia perfecta](Economia%20-%20Micro%20Clase%204%20-%20Competencia%20perfecta.md) — proporciona el resultado de comparación para precio, cantidad y eficiencia.
- [Micro clase 3: producción y costos](Economia%20-%20Micro%20Clase%203%20-%20Producci%C3%B3n%20y%20costos.md) — las economías de escala explican el monopolio natural y las barreras de entrada.
- [Oferta, demanda y mercado](Economia%20-%20Oferta%2C%20Demanda%20y%20Mercado.md) — desarrolla la elasticidad utilizada en márgenes y discriminación de precios.
- [Guía de resolución de Microeconomía](Economia%20-%20Gu%C3%ADa%20de%20resoluci%C3%B3n%20de%20Microeconom%C3%ADa.md) — lleva el modelo a ejercicios de monopolio y mercados segmentados.

<!-- notas-relacionadas:fin -->
