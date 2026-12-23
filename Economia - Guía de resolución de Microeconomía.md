---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Economia.base|Economia]]"
Created: 2026-08-27
temas:
  - Guías prácticas de Microeconomía
  - Oferta y demanda
  - Equilibrio de mercado
  - Elasticidades
  - Excedente del consumidor y del productor
  - Controles de precios
  - Impuestos y subsidios
  - Comercio internacional y aranceles
  - Producción total, media y marginal
  - Costos de corto y largo plazo
  - Competencia perfecta
  - Monopolio
  - Regulación
  - Discriminación de precios
---
# Economia - Guía de resolución de Microeconomía

> Resumen operativo para resolver las GP1, GP2 y GP3. Reúne las fórmulas, los criterios de decisión y el orden de resolución que se repite en los ejercicios.

[Economia](Categories/Economia.base)

> [!note] Alcance de las fuentes
> La notación y los criterios económicos siguen las clases 001 a 005 y las tres guías prácticas. El ajuste por IPC, los subsidios, los aranceles y parte del comercio exterior aparecen como ejercicios, pero no están desarrollados en las filminas disponibles. En esos puntos se completa el procedimiento algebraico estándar.

## Mapa rápido

| Si el ejercicio pide... | Herramienta principal |
|---|---|
| Comparar precios de distintos años | Deflactar con el IPC |
| Equilibrio | Igualar $Q_D(P)=Q_S(P)$ |
| Sensibilidad en un punto | Elasticidad $\frac{dQ}{dX}\frac{X}{Q}$ |
| Sumar consumidores o empresas | Suma horizontal, cuidando los tramos activos |
| Precio máximo o mínimo | Comparar primero con $P^*$; después calcular escasez o excedente |
| Excedentes | Áreas entre precio, demanda y oferta |
| Producción | $PMe=Q/L$ y $PMg=dQ/dL$ |
| Completar costos | $CT=CF+CV$ y sus versiones medias y marginales |
| Producción óptima | $IM=CMg$ |
| Empresa competitiva | $P=IM=CMg$, sujeto a la condición de cierre |
| Monopolio | Hallar $IM$ desde la demanda, igualar $IM=CMg$ y volver a la demanda para obtener $P$ |
| Regulación de monopolio natural | Comparar $P=CMg$ con $P=CMe$ |
| Discriminación de tercer grado | $IM_1=IM_2=CMg$ |

## Método general

1. Identificar quién decide: mercado, consumidor, empresa competitiva o monopolista.
2. Escribir todas las ecuaciones en la misma variable. Conviene usar cantidades como función del precio para agregar y precio como función de la cantidad para calcular ingresos.
3. Resolver el punto candidato.
4. Verificar restricciones: $Q\ge 0$, tramo activo, precio regulado vinculante, condición de cierre y máximo en vez de mínimo.
5. Recién después calcular beneficios, excedentes, recaudación o pérdida social.
6. En el gráfico, marcar ambos ejes, el equilibrio inicial, la intervención y la distancia vertical entre los precios que paga y recibe cada lado.

## 1. Precios nominales y reales

Para expresar un precio nominal del período $t$ en pesos del período base $b$:

$$
P_t^{\text{real, base }b}=P_t^{\text{nominal}}\frac{IPC_b}{IPC_t}
$$

Algoritmo:

1. Elegir el IPC del año cuyos pesos pide el enunciado.
2. Multiplicar el precio nominal por $IPC_b/IPC_t$.
3. Comparar precios reales, no nominales.

Chequeo: si hubo inflación entre $b$ y $t$, entonces $IPC_t>IPC_b$ y el precio expresado en pesos antiguos debe ser menor que el nominal de $t$.

>[!important] Aclaracion
>base b: el año sobre donde nos queremos parar a hacer la comparacion (precios del año b)
>t: el ipc con el que comparamos

## 2. Oferta, demanda y equilibrio

### Equilibrio algebraico

Con funciones directas $Q_D(P)$ y $Q_S(P)$:

$$
Q_D(P^*)=Q_S(P^*)
$$

Primero se obtiene $P^*$ y luego:

$$
Q^*=Q_D(P^*)=Q_S(P^*)
$$

Si las funciones vienen en forma inversa, $P_D(Q)$ y $P_S(Q)$, se igualan directamente en $Q$.

### Movimiento o desplazamiento

| Cambio | Qué ocurre |
|---|---|
| Cambia el precio del propio bien | Movimiento sobre la curva |
| Cambia ingreso, gustos, población, expectativas o precio de otro bien | Se desplaza la demanda |
| Cambia tecnología, costo de factores, clima o expectativas del productor | Se desplaza la oferta |

Reglas de signo:

- Sube la demanda: suben $P^*$ y $Q^*$.
- Baja la demanda: bajan $P^*$ y $Q^*$.
- Sube la oferta: baja $P^*$ y sube $Q^*$.
- Baja la oferta: sube $P^*$ y baja $Q^*$.

Cuando cambian las dos curvas, el efecto común es seguro y el otro puede quedar indeterminado. Por ejemplo, si suben oferta y demanda, $Q^*$ aumenta, pero el efecto sobre $P^*$ depende de la magnitud de ambos desplazamientos.

![](Attachments/Economia%20-%20Equilibrio%20y%20controles%20de%20precios.svg)

### Complementarios y sustitutos

- Si $X$ e $Y$ son sustitutos, una suba de $P_Y$ aumenta la demanda de $X$.
- Si son complementarios, una suba de $P_Y$ reduce la demanda de $X$.
- Un cambio en el costo de producir $X$ desplaza la oferta de $X$, no su demanda.

Para compensar un shock de oferta negativo:

- Mantener el precio inicial requiere una contracción de la demanda.
- Mantener la cantidad inicial requiere una expansión de la demanda.

En pasajes y valijas, las valijas son complementarias del viaje. Subir el precio de las valijas contrae la demanda de pasajes; bajarlo la expande.

## 3. Elasticidades

### Fórmula única

La elasticidad de $Q$ respecto de cualquier variable $X$ en un punto es:

$$
\varepsilon_{Q,X}=\frac{dQ}{dX}\frac{X}{Q}
$$

Si el cambio es discreto:

$$
\varepsilon_{Q,X}\approx\frac{\Delta Q/Q}{\Delta X/X}
$$

Para cambios grandes entre dos puntos conviene usar el método del punto medio:

$$
\varepsilon\approx
\frac{\Delta Q/\left(\frac{Q_1+Q_2}{2}\right)}
{\Delta X/\left(\frac{X_1+X_2}{2}\right)}
$$

### Elasticidad precio de la demanda

$$
\varepsilon_D=\frac{dQ_D}{dP}\frac{P}{Q_D}<0
$$

La cátedra suele clasificar con el valor absoluto $|\varepsilon_D|$:

| Valor | Tipo | Si baja el precio, el ingreso total $IT=P\cdot Q$... |
|---|---|---|
| $|\varepsilon_D|>1$ | Elástica | Aumenta |
| $|\varepsilon_D|=1$ | Unitaria | Es máximo local |
| $|\varepsilon_D|<1$ | Inelástica | Disminuye |

En una demanda lineal, la pendiente es constante pero la elasticidad cambia porque cambia $P/Q$.

![](Attachments/Economia%20-%20Elasticidad%20e%20ingreso%20total.svg)

### Elasticidad ingreso

$$
\varepsilon_Y=\frac{\partial Q}{\partial Y}\frac{Y}{Q}
$$

| Signo o valor | Tipo de bien |
|---|---|
| $\varepsilon_Y<0$ | Inferior |
| $0<\varepsilon_Y<1$ | Normal necesario o básico |
| $\varepsilon_Y>1$ | Normal de lujo |

### Elasticidad cruzada

$$
\varepsilon_{X,Y}=\frac{\partial Q_X}{\partial P_Y}\frac{P_Y}{Q_X}
$$

| Signo | Relación entre bienes |
|---|---|
| $\varepsilon_{X,Y}>0$ | Sustitutos |
| $\varepsilon_{X,Y}<0$ | Complementarios |
| $\varepsilon_{X,Y}=0$ | No relacionados localmente |

### Elasticidad de la oferta

$$
\varepsilon_S=\frac{dQ_S}{dP}\frac{P}{Q_S}>0
$$

La oferta suele ser más elástica a largo plazo porque la empresa puede variar todos los factores.

### Reconstruir una demanda lineal

Si $Q=a-bP$ y se conoce el punto $(Q_0,P_0)$ y la elasticidad con signo $\varepsilon_0$:

$$
\varepsilon_0=-b\frac{P_0}{Q_0}
\qquad\Rightarrow\qquad
b=-\varepsilon_0\frac{Q_0}{P_0}
$$

Después:

$$
a=Q_0+bP_0
$$

Chequeo: en una demanda decreciente debe resultar $b>0$.

## 4. Agregación horizontal

### Demanda de mercado

Para cada precio se suman cantidades, no precios:

$$
Q_D^{M}(P)=\sum_i \max\{Q_{D,i}(P),0\}
$$

El `max` importa. Si un consumidor tiene cantidad negativa a cierto precio, en realidad demanda cero. Por eso la demanda de mercado puede quedar definida por tramos.

Procedimiento:

1. Hallar el precio de reserva de cada consumidor, donde $Q_i=0$.
2. Ordenar esos precios.
3. En cada tramo, sumar sólo las demandas positivas.
4. Verificar continuidad en los puntos donde entra otro consumidor.

### Oferta de mercado

También se suman cantidades a cada precio:

$$
Q_S^{M}(P)=\sum_i Q_{S,i}(P)
$$

En competencia perfecta de corto plazo cada empresa ofrece sólo donde:

$$
P=CMg_i(q_i)
\quad\text{y}\quad
P\ge \min CVMe_i
$$

Si hay grupos de empresas con distintos costos, la oferta queda por tramos. En cada tramo se incluyen sólo los grupos cuyo precio cubre el mínimo del $CVMe$.

## 5. Controles de precios

### Precio máximo

Un techo $P_{max}$ es vinculante sólo si:

$$
P_{max}<P^*
$$

Si es vinculante:

$$
\text{escasez}=Q_D(P_{max})-Q_S(P_{max})
$$

La cantidad efectivamente transada no puede superar el lado corto:

$$
Q_{transada}=\min\{Q_D,Q_S\}=Q_S
$$

### Precio mínimo

Un piso $P_{min}$ es vinculante sólo si:

$$
P_{min}>P^*
$$

Entonces:

$$
\text{exceso de oferta}=Q_S(P_{min})-Q_D(P_{min})
$$

Error típico: aplicar el precio regulado sin comprobar antes si altera el equilibrio.

## 6. Excedentes, bienestar e ingreso

### Excedente del consumidor

En datos discretos:

$$
EC=\sum_{j\text{ comprado}}(P_j^{reserva}-P_{mercado})
$$

En una demanda continua:

$$
EC=\int_0^{Q^*}[P_D(Q)-P^*]dQ
$$

Con demanda lineal:

$$
EC=\frac{1}{2}(P_{intercepto}-P^*)Q^*
$$

Si se cobra una tarifa fija y el precio por unidad es cero, la tarifa máxima que acepta el consumidor es su excedente a precio cero, equivalente a su disposición total a pagar por las unidades consumidas.

### Excedente del productor

$$
EP=\int_0^{Q^*}[P^*-P_S(Q)]dQ
$$

En una oferta lineal es el área triangular sobre la oferta y debajo del precio. Para una empresa:

$$
EP=IT-CV
\qquad\text{y}\qquad
\pi=EP-CF
$$

### Bienestar y pérdida social

$$
BT=EC+EP
$$

La pérdida irrecuperable de eficiencia entre una cantidad distorsionada $Q_d$ y la competitiva $Q_c$ es:

$$
DWL=\int_{Q_d}^{Q_c}[P_D(Q)-CMg(Q)]dQ
$$

Si las curvas son lineales, suele ser un triángulo.

## 7. Impuestos, subsidios y aranceles

### Regla de la cuña

Conviene distinguir:

- $P_d$: precio pagado por el demandante.
- $P_o$: precio recibido por el oferente.

Con un impuesto unitario $t$:

$$
P_d-P_o=t
$$

Con un subsidio unitario $s$:

$$
P_o-P_d=s
$$

Se resuelve el sistema formado por demanda, oferta y cuña. La incidencia económica no depende de a quién le entregue o cobre el gobierno el monto en forma administrativa. Para el mismo subsidio por unidad, subsidiar al productor o al consumidor genera la misma cantidad de equilibrio. Cambia la forma de escribir la cuña.

Recaudación o costo fiscal:

$$
R=tQ
\qquad
G=sQ
$$

La parte menos elástica del mercado absorbe una mayor parte de la carga del impuesto o del beneficio del subsidio.

### Impuesto sobre la producción de una empresa

Un impuesto unitario se agrega al costo variable:

$$
CT_t(q)=CT(q)+tq
$$

Por lo tanto:

$$
CMg_t(q)=CMg(q)+t
$$

$$
CVMe_t(q)=CVMe(q)+t
\qquad
CTMe_t(q)=CTMe(q)+t
$$

Un impuesto fijo, en cambio, aumenta $CF$ y $CTMe$, pero no cambia $CMg$ ni $CVMe$.

### Comercio exterior con precio mundial

Si la oferta internacional es perfectamente elástica a $P_w$ y hay importaciones:

$$
P_d=P_o=P_w
$$

$$
M=Q_D(P_w)-Q_S(P_w)
$$

Sin importaciones, el país vuelve al equilibrio de autarquía:

$$
Q_D(P)=Q_S(P)
$$

Con un impuesto general al consumo $t$:

$$
P_d=P_o+t
$$

Si siguen entrando importaciones, el precio recibido por el oferente queda anclado en el precio mundial.

Con un arancel $a$ sólo a las importaciones y si todavía se importa:

$$
P_d=P_o=P_w+a
$$

Después se recalculan demanda nacional, oferta nacional e importaciones. Si el precio con arancel supera el precio de autarquía, las importaciones caen a cero y el precio relevante es el de autarquía.

Magnitudes pedidas con frecuencia:

$$
\text{Gasto demandantes}=P_dQ_D
$$

$$
\text{Ingreso productores nacionales}=P_oQ_S
$$

$$
\text{Recaudación arancelaria}=aM
$$

## 8. Producción de corto plazo

Con capital fijo $\bar K$ y trabajo variable $L$:

$$
Q=f(\bar K,L)
$$

### Producto total, medio y marginal

$$
PT=Q
$$

$$
PMe_L=\frac{Q}{L}
$$

$$
PMg_L=\frac{dQ}{dL}
\quad\text{o, en tabla,}\quad
PMg_L=\frac{\Delta Q}{\Delta L}
$$

Relaciones para completar tablas y gráficos:

- Si $PMg>PMe$, el $PMe$ sube.
- Si $PMg<PMe$, el $PMe$ baja.
- El $PMe$ alcanza su máximo cuando $PMg=PMe$.
- El producto total alcanza su máximo cuando $PMg=0$.
- Un productor racional opera en la etapa II, donde $PMg>0$ y ya actúan los rendimientos marginales decrecientes.

Para maximizar $PMe(L)=Q(L)/L$, se puede derivar e igualar a cero. El resultado interior satisface $PMg=PMe$.

## 9. Costos

### Identidades básicas

$$
CT=CF+CV
$$

$$
CFMe=\frac{CF}{Q}
\qquad
CVMe=\frac{CV}{Q}
\qquad
CTMe=\frac{CT}{Q}=CFMe+CVMe
$$

$$
CMg=\frac{dCT}{dQ}=\frac{dCV}{dQ}
$$

En una tabla discreta:

$$
CMg(Q)=\frac{\Delta CT}{\Delta Q}=\frac{\Delta CV}{\Delta Q}
$$

Si $\Delta Q=1$, el costo marginal es simplemente la diferencia entre costos totales consecutivos.

### Cómo completar una tabla

1. Copiar el mismo $CF$ en todas las filas.
2. Usar $CT=CF+CV$.
3. Dividir por $Q$ para obtener los costos medios.
4. Usar diferencias entre filas para obtener $CMg$.
5. Si falta un $CV$ pero se conoce $CVMe$, usar $CV=Q\cdot CVMe$.
6. Revisar que $CTMe=CFMe+CVMe$ en cada fila.

### Relación entre producto y costo marginal

Si el único factor variable es trabajo y su salario es $w$:

$$
CV=wL
$$

$$
CMg=\frac{w}{PMg_L}
$$

Cuando cae el producto marginal del trabajo, sube el costo marginal.

### Derivar costos desde una función de producción

Con $Q=f(\bar K,L)$, alquiler del capital $r$ y salario $w$:

1. Fijar $K=\bar K$.
2. Despejar la demanda condicionada de trabajo $L(Q)$.
3. Escribir:

$$
CT(Q)=r\bar K+wL(Q)
$$

4. Identificar $CF=r\bar K$ y $CV(Q)=wL(Q)$.
5. Calcular $CTMe=CT/Q$ y $CMg=dCT/dQ$.

En el mínimo interior del costo medio:

$$
CMg=CTMe
$$

## 10. Beneficio y condición marginal

$$
IT(q)=P(q)q
$$

$$
IM(q)=\frac{dIT}{dq}
$$

$$
\pi(q)=IT(q)-CT(q)
$$

La condición de primer orden es:

$$
\frac{d\pi}{dq}=IM-CMg=0
\qquad\Rightarrow\qquad
IM=CMg
$$

Interpretación alrededor del óptimo:

- Si $IM>CMg$, conviene aumentar $q$.
- Si $IM<CMg$, conviene reducir $q$.
- Para que sea un máximo, al cruzarse las curvas el $CMg$ debe quedar por encima del $IM$.

## 11. Competencia perfecta

La empresa es precio-aceptante:

$$
P=IM=IMe
$$

Por eso el nivel óptimo cumple:

$$
P=CMg(q^*)
$$

Se usa el tramo creciente del costo marginal.

### Decisión de producir o cerrar

| Condición en $q^*$ | Decisión de corto plazo |
|---|---|
| $P>CTMe$ | Produce con beneficio positivo |
| $CVMe\le P<CTMe$ | Produce con pérdida; cubre los costos variables y parte de los fijos |
| $P<CVMe$ | Cierra temporalmente |

La condición exacta de cierre compara el precio con el mínimo del costo variable medio:

$$
q(P)=
\begin{cases}
0, & P<\min CVMe\\
CMg^{-1}(P), & P\ge\min CVMe
\end{cases}
$$

Error típico: cerrar porque el precio está debajo del costo total medio. A corto plazo se produce con pérdida si todavía se cubren los costos variables.

![](Attachments/Economia%20-%20Costos%20y%20cierre%20competitivo.svg)

### Beneficio

$$
\pi=(P-CTMe(q^*))q^*
$$

### Equilibrio competitivo de largo plazo

Con libre entrada y salida, empresas idénticas e industria de costos constantes:

$$
P^{LP}=\min CMe_{LP}=CMg(q_e)
$$

$$
\pi^{LP}=0
$$

Procedimiento:

1. Minimizar el costo medio de la empresa para hallar $q_e$ y $P^{LP}$.
2. Evaluar la demanda de mercado a ese precio para hallar $Q^{LP}$.
3. Calcular el número de empresas:

$$
N=\frac{Q^{LP}}{q_e}
$$

Ante un aumento de demanda:

- Corto plazo: suben precio, producción y beneficio.
- Largo plazo: entran empresas, el precio vuelve al mínimo del costo medio, el beneficio vuelve a cero y aumenta la producción total.

## 12. Monopolio

El monopolista enfrenta la demanda de mercado. No tiene una curva de oferta independiente de la demanda.

### Demanda lineal

Si la demanda inversa es:

$$
P(Q)=a-bQ
$$

entonces:

$$
IT(Q)=aQ-bQ^2
$$

$$
IM(Q)=a-2bQ
$$

El $IM$ tiene el mismo intercepto vertical que la demanda y el doble de pendiente.

### Algoritmo del monopolista

1. Pasar la demanda a forma inversa $P(Q)$.
2. Calcular $IT=P(Q)Q$.
3. Derivar $IM=dIT/dQ$.
4. Calcular $CMg=dCT/dQ$.
5. Resolver $IM=CMg$ para hallar $Q_m$.
6. Reemplazar $Q_m$ en la demanda, no en el $IM$, para hallar $P_m$.
7. Calcular:

$$
\pi_m=P_mQ_m-CT(Q_m)
$$

En el óptimo interior con demanda decreciente:

$$
P_m>CMg
$$

El margen de Lerner relaciona poder de mercado y elasticidad:

$$
\frac{P-CMg}{P}=\frac{1}{|\varepsilon_D|}
$$

El monopolista maximizador de beneficios nunca elige el tramo inelástico de la demanda, porque allí podría subir el ingreso y reducir costos bajando la cantidad.

### Costo a partir de una función de producción

Si el capital está fijo en $\bar K$:

1. Despejar $L(q)$ desde $q=f(\bar K,L)$.
2. Escribir $CT(q)=wL(q)+r\bar K$.
3. Derivar $CMg(q)$.
4. Seguir el algoritmo $IM=CMg$.

La demanda de trabajo que maximiza beneficio es $L^*=L(q_m)$.

### Competencia frente a monopolio

- Competencia: $P_c=CMg(Q_c)$.
- Monopolio: $IM(Q_m)=CMg(Q_m)$.
- Normalmente $Q_m<Q_c$ y $P_m>P_c$.
- La pérdida social es el área entre demanda y costo marginal desde $Q_m$ hasta $Q_c$.

![](Attachments/Economia%20-%20Monopolio%20y%20pérdida%20social.svg)

### Regulación

Si se busca eficiencia asignativa:

$$
P=CMg
$$

En un monopolio natural puede ocurrir $CMe>CMg$, por lo que ese precio genera pérdidas. Si además se exige equilibrio económico sin subsidio, se usa:

$$
P=CMe
$$

Este es el precio más bajo compatible con beneficio económico nulo. El orden práctico es:

1. Resolver demanda $P(Q)$ igual a $CMe(Q)$.
2. Elegir la intersección económicamente válida.
3. Verificar que el ingreso total cubra el costo total.

### Impuesto unitario al monopolio

Agregar el impuesto al costo marginal:

$$
CMg_t=CMg+t
$$

Después se vuelve a resolver $IM=CMg_t$. El aumento del precio no tiene por qué ser igual al impuesto.

### Maximización de ventas

Si "ventas" significa ingreso total, el punto se obtiene con:

$$
IM=0
$$

En una demanda lineal corresponde a $|\varepsilon_D|=1$. Si el enunciado usa "ventas" como cantidad física, el máximo está en la mayor cantidad admisible, normalmente el intercepto donde $P=0$. Conviene aclarar la interpretación.

### Discriminación de precios de tercer grado

Cada segmento tiene su propia demanda e ingreso marginal. Si el costo depende de la producción total $Q=q_1+q_2$:

$$
IM_1(q_1)=IM_2(q_2)=CMg(q_1+q_2)
$$

Procedimiento:

1. Invertir cada demanda y obtener $IM_i$.
2. Igualar los ingresos marginales entre sí y con el costo marginal total.
3. Resolver $q_1$, $q_2$ y $Q$.
4. Volver a cada demanda para hallar $P_1$ y $P_2$.
5. Comparar el beneficio discriminando con el beneficio de precio único.

El segmento menos elástico paga el precio más alto.

## 13. Errores frecuentes

- Usar la pendiente como si fuera la elasticidad. Falta multiplicar por $X/Q$.
- Sumar precios en vez de cantidades al construir una curva de mercado.
- Permitir cantidades negativas al agregar demandas u ofertas.
- Confundir movimiento sobre la curva con desplazamiento.
- Aplicar un precio máximo o mínimo sin revisar si es vinculante.
- Igualar demanda con $IM$ en monopolio. La cantidad sale de $IM=CMg$ y el precio sale de la demanda.
- Usar $P=CMg$ para un monopolio cuando el ejercicio exige equilibrio económico sin subsidio. En ese caso se busca $P=CMe$.
- Cerrar una empresa competitiva sólo porque tiene pérdidas. El cierre de corto plazo depende de $CVMe$.
- Agregar un impuesto unitario al costo fijo. Se agrega a $CV$, $CVMe$, $CTMe$ y $CMg$.
- Calcular áreas antes de ordenar bien los precios y cantidades relevantes.

## 14. Ejercicios resueltos

### Receta corta por situación

| Situación | Condición | Qué sale |
| --- | --- | --- |
| Competencia perfecta | P = CMg, con P ≥ mín CVMe (cierre) | Oferta individual q(P); oferta de mercado = N · q(P) |
| Equilibrio de mercado | N · q(P) = QD(P) | P\*, Q\*, q\* = Q\*/N; N = QD(P)/q si te dan P |
| Beneficio | π = IT − CT = (P − CTMe) · q | Si te dan CTMe, CT = CTMe · q |
| Impuesto t por unidad al productor | Pc = CMg + t (el productor recibe Pp = Pc − t) | Carga del consumidor = (Pc − P0)/t; recaudación = t · Q |
| Subsidio s por unidad | El productor recibe P + s: P + s = CMg | Costo fiscal = s · Q |
| Monopolio | IMg = CMg; con P = a − bq, IMg = a − 2bq | El precio sale de la demanda, no del CMg |
| Máximo ingreso | IMg = 0 | Es el punto de elasticidad unitaria |
| Regulación eficiente | P = CMg | Si CMg < CMe, hay pérdida igual al CF: necesita subsidio |
| Regulación sin subsidio | P = CMe (π = 0) | Queda una PIE chica. Alternativa: tarifa en dos partes (P = CMg + cargo fijo = CF) con PIE = 0 |
| Discriminación de 3.er grado | IMg₁ = IMg₂ = CMg | Cada segmento con su precio. Más beneficio que el monopolio simple |

Excedentes con demanda y oferta lineales: EC = ½ · Q · (P máx − P), EP = ½ · Q · (P − P mín de oferta), o (P − CMg) · Q si el CMg es constante. La PIE es el triángulo entre la cantidad eficiente (P = CMg) y la cantidad del caso. Con un subsidio: PIE = costo fiscal − ΔEC − ΔEP.

Trampas que aparecen:

- La oferta individual se escribe como función de P y con la condición de cierre: q = (P − 5)/2 para P ≥ 5, no solo "CMg = 2q + 5".
- Con CT cúbico, CMg puede ser un cuadrado perfecto (jul 2024: CMg = (Q + 20)²/100). Despejás Q = 10√P − 20 y en el equilibrio usás t = √P.
- En monopolio, el EP con CMg constante es (P − CMg) · q, un rectángulo, y no incluye el CF.

### Resultados verificados

Todas las cuentas se rehicieron (python/sympy). ✔: la resolución que circula está bien; ✘: tiene un error.

| Parcial · ej. | Datos | Resultado verificado | PDF |
|---|---|---|---|
| 2C-2024 · 2 (puente) | $Q = 11.000 - 1.000P$, $CF = 7.800$, $CMg = 0$ | a) $P = 2{,}5$: $IT = 21.250$, $E = -0{,}294$ → subir el precio. b) $P = 5{,}5$, $Q = 5.500$, $\pi = 22.450$, $E = -1$ (maximizar $\pi$ = maximizar IT porque $CMg = 0$). c) $P = 0$, $Q = 11.000$, subsidio 7.800. d) PIE 15.125; $W$ 37.575 vs 52.700 | ✔ |
| 2C-2024 · 3 (Econolandia) | $P = 100 - Q$, $C = 10q^2 + 50q + 40$, 20 empresas | $P = 75$, $Q = 25$, $q = 1{,}25$, $\pi = -24{,}375$ (pero $P > CVMe = 62{,}5$ → **sigue produciendo**). LP: $q = 2$, $P = 90$ → $Q = 10$ y quedan **5 empresas** | ✔ (no pide lo último) |
| 1C-2023 · 2 (monopolio) | $C = 30 + 10Q$, $Q = 60 - 3p$ | $Q = 15$, $P = 15$, $E = -3$, $\pi = 45$, **CMe = 12**, PIE = 37,5. Con $t = 3$: $Q = 10{,}5$, $P = 16{,}5$, $\pi = 6{,}75$. Óptimo social $Q = 30$ → hace falta un **subsidio de 10** | ✘ CMe |
| 1C-2023 · 3 (impuesto) | $Q_d = 100 - 2p$, $Q_s = 60 + 3p$, $t = 4$ | $P^* = 8$, $Q^* = 84$ → $P_c = 10{,}4$, $P_v = 6{,}4$, $Q = 79{,}2$; consumidor paga 2,4 (60 %), productor 1,6; recaudación 316,8; PIE 9,6 | ✔ |
| 1C-2022 · 2 (Cobb-Douglas) | $Q = K^{1/4}L^{3/4}$, $K = 650$, $Q = 400 - 40p$ | $CT = 650 + Q^{4/3}/8{,}66$; $Q \approx 182{,}5$, $P \approx 5{,}44$, $CTMe \approx 4{,}22$. Discriminando: $Q_A \approx 60{,}6$ ($P_A \approx 6{,}94$), $Q_B \approx 121{,}9$ ($P_B \approx 4{,}94$) | ✘ conclusión |
| 1C-2022 · 3 (asfalto) | 100 × $q = 471 - 40p$, $Q_s = 200p - 225$, $t = 1$ | $P^* = 11{,}268$, $Q^* = 2.028{,}6$, **EP = 10.288** (es excedente del **productor**). Con $t$: $P_v = 10{,}315$, $P_c = 11{,}315$, **$Q = 1.838$**, recaudación **1.838** | ✘ redondeo |
| 2C-2019 · 2 (Tom) | Datos de costos por puntos | $P = 100$ → $Q = 2.500$, $IT = 250.000$, $CT = 200.000$, $\pi = 50.000$; cierre si $P < 60$ | ✔ |
| 2C-2019 · 3 (farmacéutica) | $CMg_1 = 20 + 2Q_1$, $CMg_2 = 10 + 5Q_2$, $P = 20 - 3Q$ | **Planta 1 no produce**; $Q_2 = 10/11$, $P \approx 17{,}27$, $EC \approx 1{,}24$, $EP \approx 4{,}55$ (miles de USD) | ✘ sin terminar |
| 2C-2018 · 2 (Cabernero) | $CT_B = 0{,}04Q^3 - 0{,}8Q^2 + 10Q$; $CMe_T = 0{,}04Q^2 - 0{,}8Q + 20$ | Blanco: oferta si $P \ge 6$; tinto: si $P \ge 16$ (mín. CMe en $Q = 10$). A $P = 13{,}6$ solo blanco: $Q = 15{,}29$, $\pi = 99{,}09$ | ✔ |
| 2C-2018 · 3 (BMW) | $CMg = 15$, $CF = 20.000$ | Europa $Q = 6.000$, $P = 30$, $E = -2$; EEUU $Q = 2.000$, $P = 35$, $E = -1{,}75$; $\pi = 110.000$. Precio único $P = 31$, $Q = 8.000$, $\pi = 108.000$ | ✔ (el "9000" de Europa es 90.000) |
| 2C-2011 · 2 (industria) | $C = 43.200 + 3q^2$, $Q = 19.200 - 20p$, 24 empresas | $P = 800$, $Q = 3.200$, $q = 133{,}3$, $\pi = 10.133$; LP: $q = 120$, $P = 720$, $Q = 4.800$, **40 empresas** | ✔ |
| 2C-2011 · 3 (dos mercados) | $Q_1 = 24 - p$, $Q_2 = 24 - 2p$, $CMg = 6$ | Discriminando: $p_1 = 15$, $p_2 = 9$, $\pi = 99$. **Precio único: $p = 15$, solo compra el grupo 1, $\pi = 81$** | ✘ óptimo local |

> [!bug] 2C-2011 · 3b — precio único: el óptimo es $p = 15$, no $p = 11$
> La demanda agregada $Q = 48 - 3p$ vale solo para $p \le 12$ (arriba de 12 el grupo 2 no compra y $Q = 24 - p$).
> En ese tramo sale $p = 11$ con $\pi = 75$, pero en el otro tramo $p = 15$ da $\pi = 81$. Con el óptimo
> correcto, la PIE de precio único es $40{,}5 + 36 = 76{,}5$ (el mercado 2 se pierde entero) y la
> discriminación la **baja** a 49,5: acá discriminar **mejora** el bienestar porque abre un mercado.

> [!bug] 1C-2022 · 2c — "discriminar aumenta el excedente social": falso en este caso
> La $Q$ total es la misma con y sin discriminación (183 en los dos: con demandas lineales la suma horizontal
> de los IM coincide con el IM agregado). Recalculado: $\pi$ sube de 223 a 253, pero el $EC$ cae de 476 a 431
> y el **bienestar total baja de 699 a 684**. Reasignar las mismas unidades hacia el grupo que paga más no
> agrega valor: lo **reparte peor**.

Correcciones a las cuentas de esas resoluciones:

- **1C-2023 · 2b**: $CMe(15) = (30 + 10\cdot 15)/15 = 12$ (la resolución usó $Q = 30$ y puso 11). El CMe
  tampoco es una recta horizontal: es $10 + 30/Q$, decreciente.
- **1C-2022 · 3**: lo que se pide y se calcula es el excedente del **productor** (el PDF lo rotula EC). Con
  $t = 1$ la cantidad es 1.838 (redondear $P_c$ a 11,32 la llevó a 1.820).
- **2C-2019 · 3**: el sistema da $Q_2 < 0$ porque la planta 1 no produce (solución de esquina).
- **2C-2019 · 2a**: en el punto de cierre no es "$P < CVMe < CTMe$" sino $P = \min CVMe = CMg = 60$
  (en $Q = 1.500$), con $CVMe < CTMe$.
- **1C-2023 · 2c**: la línea del beneficio suma el costo en vez de restarlo (el 6,75 igual está bien).
  La PIE con $t = 3$ (no calculada en el PDF) es $\tfrac12(30 - 10{,}5)(16{,}5 - 10) = 63{,}4$.

### Problemas completos

**Jul 2025: competencia perfecta con subsidio.** QD = 450 − 10P, C(q) = 50 + 5q + q², P = 15.

1. CMg = 2q + 5, CVMe = 5 + q (mínimo 5). Oferta individual: q = (P − 5)/2 para P ≥ 5.
2. Con P = 15: q = 5, Q = 450 − 150 = 300, N = 300/5 = 60 empresas.
3. Subsidio de 5: el productor recibe P + 5, así que q = P/2 y la oferta de mercado es 30P. Con 30P = 450 − 10P: P = 11,25, q = 5,625, Q = 337,5.
4. Costo fiscal = 5 · 337,5 = 1.687,5.
5. EC: de 4.500 a 5.695,31 (Δ = +1.195,31). EP: de 1.500 a 1.898,44 (Δ = +398,44, con el productor cobrando 16,25). PIE = 1.687,5 − 1.195,31 − 398,44 = 93,75 = ½ · 5 · 37,5.

**2024: monopolio natural regulado.** q = 50 − p, CT = 10q + 100.

| Caso | q | p | π | EC | EP | PIE |
| --- | --- | --- | --- | --- | --- | --- |
| a) Máx. beneficio (IMg = CMg: 50 − 2q = 10) | 20 | 30 | 300 | 200 | 400 | 200 |
| b) Máx. ingreso (IMg = 0) | 25 | 25 | 275 | 312,5 | 375 | 112,5 |
| c) P = CMg | 40 | 10 | −100 (necesita subsidio de 100) | 800 | 0 | 0 |
| d) P = CMe (q² − 40q + 100 = 0) | 37,32 | 12,68 | 0 | 696,4 | 100 | 3,59 |

Las diferencias: el monopolio restringe la cantidad para subir el precio (PIE 200). Con P = CMg la PIE desaparece pero la empresa pierde el CF. P = CMe es la regulación sin subsidio: casi eficiente, con π = 0.

**Jul 2024: competencia perfecta con CT cúbico.** 100 empresas, C = Q³/300 + 0,2Q² + 4Q + 10, demanda Q = −200P + 8.000.

1. CMg = Q²/100 + 0,4Q + 4 = (Q + 20)²/100. CVMe mínimo = 4 (en Q = 0). Oferta: Q = 10√P − 20 para P ≥ 4.
2. Mercado: Q = 1.000√P − 2.000.
3. Con t = √P: 1.000t − 2.000 = −200t² + 8.000, o sea t² + 5t − 50 = 0, t = 5. P = 25, Q = 3.000, q = 30 por empresa.

**Dic 2023 (2.ª): monopolio, impuesto y discriminación.** P = 100 − Q, C = 6Q, T = 4Q, segmentos P₁ = 80 − 2Q₁ y P₂ = 120 − 2Q₂.

1. Sin impuesto: 100 − 2q = 6, q = 47, P = 53, π = 2.209, PIE = ½ · (94 − 47) · 47 = 1.104,5.
2. Con impuesto: CMg = 10, q = 45, P = 55. PIE = ½ · (94 − 45) · (55 − 6) = 1.200,5 (la recaudación de 180 no es pérdida).
3. Discriminación: 80 − 4q₁ = 6, q₁ = 18,5, P₁ = 43; 120 − 4q₂ = 6, q₂ = 28,5, P₂ = 63. π = 684,5 + 1.624,5 = 2.309.
4. Comparación: la discriminación sube π de 2.209 a 2.309 y la PIE de 1.104,5 a 1.154,5 (342,25 + 812,25).

**Dic 2023 (1.ª): competencia perfecta con impuesto.** 20 empresas, CTMe = 2Q + 5, Qd = 200 − 2P, t = 3.

1. CT = 2Q² + 5Q, CMg = 4Q + 5, oferta de mercado 5P − 25. Equilibrio: P = 225/7 = 32,14, Q = 135,71, q = 6,79, π = (32,14 − 18,57) · 6,79 = 92,09.
2. Con t = 3: la oferta en precio al consumidor es 5Pc − 40. Pc = 240/7 = 34,29, Pp = 31,29, Q = 131,43, q = 6,57.
3. Empresa: IT = 31,29 · 6,57 = 205,59, CT = 119,22, π = 86,37.
4. Carga: consumidor 2,14/3 = 71%, productor 0,86/3 = 29%. Recaudación 394,29. PIE = ½ · 3 · 4,29 = 6,43.
5. Discusión: el impuesto sube el precio al consumidor, baja el del productor y la cantidad, y genera una PIE chica (6,43) porque el impuesto es chico frente al precio y la cantidad cae solo 4,29.

## Fuentes trabajadas

- Clases 001 a 005 de Economía para Ingenieros.
- `GP1_ePI_24.pdf`.
- `GP2_ePI_2024.pdf`.
- `GP3_ePI_2026.pdf`.
- [Economia Intro](Economia%20Intro.md) y [Economia - Oferta, Demanda y Mercado](Economia%20-%20Oferta,%20Demanda%20y%20Mercado.md), que conservan la notación y el recorte de la cátedra dentro del vault.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economia)**

- [Economia - Oferta, Demanda y Mercado](Economia%20-%20Oferta,%20Demanda%20y%20Mercado.md) - desarrolla oferta, demanda, equilibrio, controles de precios, excedente del consumidor y elasticidades usados en GP1 y GP2
- [Economia Intro](Economia%20Intro.md) - aporta costo de oportunidad, análisis marginal y el mapa general que conecta consumidor, productor y mercados

<!-- notas-relacionadas:fin -->
