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

Fuente: Clase005.pdf (archivado en `Pasados/A4C1/Economia/teoricas/mirco/Clase005.pdf`), 50 páginas. El cronograma (archivado en `Pasados/A4C1/Economia/Crono 2 2026.pdf`) programa estos temas para el **25 de agosto de 2026**. El título sigue la numeración del PDF; no se dispone aquí de una grabación de esa fecha.

## 1. Monopolio: qué es y de dónde sale

Una empresa competitiva es **precio-aceptante**; un monopolio es **precio-decisor**: tiene **poder de
mercado**.

**Monopolio**: forma de organización en la que **una sola empresa** vende un bien o servicio **sin
sustituto cercano**.

- La empresa **es** la industria → enfrenta la **demanda de mercado**, con pendiente negativa.
- Para **vender más tiene que bajar el precio**.
- Hay **limitaciones a la entrada** de nuevas empresas.

**Causa fundamental: barreras de entrada**, con tres orígenes:

1. Un **recurso clave** es propiedad de una única empresa.
2. Las **autoridades conceden** a una única empresa el derecho exclusivo a producir (patentes,
   concesiones).
3. Los **costos** hacen que un único productor sea más eficiente que muchos → **monopolio natural**
   (el $CMe_{LP}$ decreciente de [Micro clase 3](Economia%20-%20Micro%20Clase%203%20-%20Producción%20y%20costos.md) §7).

**La diferencia clave con la competencia**: el monopolio puede **influir en el precio alterando la
cantidad** que ofrece. La empresa competitiva ve una demanda horizontal; el monopolista, toda la curva.

## 2. Ingreso medio y marginal

Con la demanda $P = 6 - Q$:

| P | Q | Ingreso total | Ingreso marginal | Ingreso medio |
|---|---|---|---|---|
| 6 | 0 | 0 | — | — |
| 5 | 1 | 5 | 5 | 5 |
| 4 | 2 | 8 | 3 | 4 |
| 3 | 3 | **9** ← máximo | 1 | 3 |
| 2 | 4 | 8 | −1 | 2 |
| 1 | 5 | 5 | −3 | 1 |

- El **ingreso medio es el precio**: la curva de demanda **es** la curva de IMe.
- El **IM es menor que el precio**: para vender una unidad más hay que bajarle el precio **a todas**.
- Con demanda lineal $P = a - bQ$, el ingreso marginal es $IM = a - 2bQ$: **mismo intercepto, doble
  pendiente**. Acá $IM = 6 - 2Q$, que se hace cero en $Q = 3$, justo donde el ingreso total es máximo.

> [!tip] IM de la tabla vs. IM de la recta
> La tabla usa el IM **discreto** ($\Delta IT$ al pasar de $Q-1$ a $Q$) y el gráfico la recta
> $IM = 6 - 2Q$. No coinciden en los enteros sino en el **punto medio**: el IM discreto de la 2.ª unidad
> (3) es el IM de la recta en $Q = 1{,}5$. Si un ejercicio da una tabla, usá diferencias; si da una
> función, derivá.

## 3. La decisión del monopolista

El beneficio se maximiza donde **IM = CM**: con menos cantidad ($IM > CM$) o con más ($CM > IM$) se
pierden beneficios. **La cantidad sale de IM = CM; el precio sale de la demanda** en esa cantidad.

**Ejemplo de clase:** $C(Q) = 50 + Q^2$, demanda $P(Q) = 40 - Q$.

$$CM = \frac{dC}{dQ} = 2Q \qquad I(Q) = 40Q - Q^2 \qquad IM = \frac{dI}{dQ} = 40 - 2Q$$

$$IM = CM:\quad 40 - 2Q = 2Q \;\Rightarrow\; Q = 10 \;\Rightarrow\; P = 40 - 10 = 30$$

![](Attachments/Economia%20-%20Clase005%20-%20Ejemplo%20de%20monopolio.png)

$$CT = 50 + 10^2 = 150 \qquad CMe = 15 \qquad \pi = IT - CT = 300 - 150 = 150 = (P - CMe)\cdot Q = (30 - 15)\cdot 10$$

> [!bug] Slide 9
> Escribe "Beneficios = IT **=** CT = 300 − 150": es IT **−** CT. Y el eje vertical del gráfico dice
> "Q" cuando son **pesos por unidad** (\$/Q).

> [!example] Extensión verificada (no está en la slide)
> Si ese mercado fuera competitivo, se produciría donde $P = CM$: $40 - Q = 2Q \Rightarrow Q_c = 13{,}33$,
> $P_c = 26{,}67$. El monopolio produce **menos** (10) y cobra **más** (30). La pérdida irrecuperable es el
> área entre demanda y CM de 10 a 13,33: $\int_{10}^{40/3}(40 - 3Q)\,dQ = 16{,}67$.
> Y cumple el margen de Lerner: en el óptimo $\lvert E_d\rvert = \frac{P}{Q}\cdot\frac{1}{\lvert\text{pendiente}\rvert} = \frac{30}{10} = 3$ y
> $\frac{P - CM}{P} = \frac{30 - 20}{30} = \frac13 = \frac{1}{\lvert E_d\rvert}$.

## 4. Precio del monopolio, elasticidad y desplazamientos de la demanda

| | Condición |
|---|---|
| **Monopolio** | $P > CM$ |
| **Competencia perfecta** | $P = CM$ |

- **Cuanto más elástica la demanda, más se acerca el precio al costo marginal** (menor margen). Si $E_d$
  es un número negativo muy grande, $P \approx CM$.
- *(Complemento: la fórmula que lo resume es el margen de Lerner, $\frac{P - CM}{P} = \frac{1}{\lvert E_d\rvert}$.
  Por eso el monopolista nunca produce en el tramo inelástico: ahí el IM es negativo.)*

**El monopolio no tiene curva de oferta.** En competencia, el CM **es** la oferta. En monopolio, la
decisión depende del CM **y de la forma de la demanda**: un mismo precio puede corresponder a distintas
cantidades y viceversa.

![](Attachments/Economia%20-%20Clase005%20-%20Desplazamientos%20de%20la%20demanda.png)

- **Izquierda**: la demanda pasa de $D_1$ a $D_2$ (más plana) y **cambia el precio sin que cambie la
  cantidad** ($Q_1 = Q_2$, $P_1 \to P_2$).
- **Derecha**: la demanda cambia y **cambia la cantidad sin que cambie el precio** ($P_1 = P_2$,
  $Q_1 \to Q_2$).

## 5. Costos sociales del monopolio

Con poder de monopolio los precios son **más altos** y la cantidad **menor**. ¿Mejora o empeora el
bienestar de consumidores y productores **en conjunto**?

![](Attachments/Economia%20-%20Clase005%20-%20Pérdida%20irrecuperable.png)

| | Cambio al pasar de competencia ($P_C$, $Q_C$) a monopolio ($P_m$, $Q_m$) |
|---|---|
| Consumidores | Pierden **A + B** |
| Productor | Gana **A** y pierde **C** → neto **A − C** |
| **Sociedad** | Pierde **B + C** = **pérdida irrecuperable de eficiencia** |

**A** es una transferencia (lo que paga de más el consumidor lo cobra el monopolista); **B + C** son las
unidades entre $Q_m$ y $Q_C$ que alguien valoraba más de lo que cuesta producirlas y **no se producen**.

## 6. Regulación de precios en un monopolio

En un mercado **competitivo**, regular el precio **genera** pérdida irrecuperable ([Oferta, demanda y mercado](Economia%20-%20Oferta,%20Demanda%20y%20Mercado.md)). En un
**monopolio** puede **reducirla**:

![](Attachments/Economia%20-%20Clase005%20-%20Regulación%20de%20precios.png)

| Precio máximo | Qué pasa |
|---|---|
| Sin regular | Produce $Q_m$ y cobra $P_m$ |
| $P_1$ (< $P_m$) | La producción **aumenta** a $Q_1$ |
| $P_2 = P_C$ | La producción sube a su **máximo** $Q_C$ y **no hay pérdida irrecuperable** |
| $P_3$ (< $P_C$) | La empresa produce $Q_3$ (donde CM = $P_3$) pero se demanda $Q'_3$ → **escasez** |
| Debajo de $P_4$ (mínimo del CMe) | **Pérdidas** para la empresa |

> [!tip] Por qué un techo sube la producción del monopolista
> Con un precio máximo, hasta la cantidad donde el techo corta la demanda cada unidad adicional se vende
> **al mismo precio**: el IM pasa a ser horizontal e igual al techo, como en competencia. Por eso deja de
> convenirle restringir la cantidad.

## 7. Monopolio natural

![](Attachments/Economia%20-%20Clase005%20-%20Monopolio%20natural.png)

El CMe es **decreciente** en todo el rango relevante, así que el **CM está por debajo del CMe**.

- Sin regular: produce $Q_m$ y cobra $P_m$.
- Si se lo obliga a cobrar $P_C$ (donde $P = CM$): como $CM < CMe$, **pierde dinero y quiebra**.
- Si se fija $P_r$ (donde la demanda corta al **CMe**): logra **el mayor nivel de producción posible**
  sin pérdidas; el **exceso de beneficios es nulo**.

**Herramientas para regular monopolios:** apertura de la competencia (apertura del mercado, promoción
de mercados de bienes sustitutos), impuestos de suma fija, subsidios, precios máximos.

## 8. Monopsonio

- **Monopsonio**: mercado con **un único comprador**. **Oligopsonio**: **pocos** compradores.
- **Poder de monopsonio**: capacidad del comprador de influir en el precio y **pagar menos** que lo que
  regiría en un mercado competitivo. Es el espejo del monopolio, del lado de la demanda.

## 9. Discriminación de precios

![](Attachments/Economia%20-%20Clase005%20-%20Captura%20del%20excedente.png)

Con **un solo precio** ($P^*$, $Q^*$ donde IM = CM) el monopolista deja plata sobre la mesa:

- **A**: excedente del consumidor a $P^*$ (gente que habría pagado más, hasta $P_{max}$).
- **B**: consumidores que comprarían a precios **más bajos** que $P^*$ pero todavía **por encima del CM**.
- Si sube el precio a $P_1$: vende menos y gana menos. Si lo baja a $P_2$: vende más pero cae el ingreso
  de las unidades que ya vendía. $P_C$ es el precio competitivo.

La salida es **discriminar**: cobrar **precios distintos a clientes diferentes por bienes similares**.

| Grado | Cómo | Ejemplo de la clase |
|---|---|---|
| **Primer grado** | A **cada cliente** su **precio de reserva** (el máximo que está dispuesto a pagar) | — |
| **Segundo grado** | Según la **cantidad** consumida o **por bloques** | Cartel "camiseta: una 6 €, dos 15 €" |
| **Tercer grado** | Divide a los consumidores en **grupos**, cada uno con su demanda; viable cuando los grupos tienen **distintas elasticidades** | Peluquería: mujeres pagan 1000 y hombres 50 — el precio depende del grupo, no del trabajo hecho |

La clase también muestra dos anteojos de sol iguales a \$10 y a \$200 (el de \$200 con logo): el mismo
bien, precios muy distintos. *(Esas slides son solo imágenes, sin texto: la asignación de cada ejemplo a un
grado es mía.)*

> [!note] El chiste del cartel de las camisetas
> Un precio por bloques normal hace **más barata** la segunda unidad. Acá dos salen 15 € contra
> 2 × 6 = 12 € comprando de a una: la "oferta" es más cara.

![](Attachments/Economia%20-%20Clase005%20-%20Discriminación%20de%20tercer%20grado.png)

**Discriminación de tercer grado:**

$$IM_1 = IM_2 = CM$$

- La cantidad total $Q_T$ sale de $CM = IM_T$ (IM total = suma horizontal de $IM_1$ e $IM_2$): **$Q_T$
  controla el CM**.
- Cada grupo recibe la cantidad donde su IM iguala ese CM y paga el precio de **su** demanda.
- El grupo **más inelástico** (1) paga **más** ($P_1$); el **más elástico** (2) paga **menos** ($P_2$).

## 10. Competencia monopolística

**Características:** (1) **muchas** empresas, (2) **libre entrada y salida**, (3) **productos
diferenciados** pero **fácilmente sustituibles**. El poder de monopolio de cada una depende del **éxito
de su diferenciación**. Ejemplos: pasta dentífrica, jabón, remedios para el catarro.

![](Attachments/Economia%20-%20Clase005%20-%20Competencia%20monopolística.png)

| | Corto plazo | Largo plazo |
|---|---|---|
| Demanda de la empresa | Pendiente negativa (producto diferenciado) y **relativamente elástica** (buenos sustitutos) | Baja hasta $D_{LP}$ porque **entran empresas** atraídas por los beneficios |
| Óptimo | $IM = CM$, con $IM < P$ | $IM = CM$ |
| Beneficio | **Positivo** ($P_{CP} > CMe$) | **Nulo** ($P = CMe$) |
| Precio vs. CM | $P > CM$ | $P > CM$ → **sigue teniendo poder de monopolio** |
| Industria | — | La producción de la empresa y su precio caen; la de la **industria** aumenta |

![](Attachments/Economia%20-%20Clase005%20-%20Competencia%20monopolística%20vs%20perfecta.png)

**Comparación con competencia perfecta** (ambas a largo plazo, beneficio cero):

- **CP**: $P_C = CM = \min CMe$, sin pérdida irrecuperable.
- **Competencia monopolística**: $P_{CM} > CM$ → hay **pérdida irrecuperable** (el triángulo amarillo) y
  la empresa produce a la **izquierda del mínimo del CMe** *(eso último es el llamado "exceso de
  capacidad"; el nombre no está en la slide)*.

## 11. Oligopolio

**Características:** **pocas** empresas; el producto **puede o no** estar diferenciado; **barreras a la
entrada**. Ejemplos: automóviles, siderurgia, aluminio, productos petroquímicos, equipo eléctrico,
computadoras.

**Barreras a la entrada:**

- **Naturales**: economías de escala ([Micro clase 3](Economia%20-%20Micro%20Clase%203%20-%20Producción%20y%20costos.md) §7), patentes, tecnología, reconocimiento de una marca.
- **Medidas estratégicas**: inundar el mercado, controlar la entrada de empresas.

**Lo que lo hace distinto:** en competencia perfecta, monopolio y competencia monopolística nadie tiene que
pensar en cómo reaccionan los rivales. En el oligopolio, **cada productor tiene que considerar la reacción
de sus competidoras** al elegir cantidad y precio.

**Equilibrio:** las empresas consiguen el mejor resultado posible y no tienen razón para cambiar precio ni
cantidad; cada una tiene en cuenta a sus competidoras y supone que ellas hacen lo mismo.

> [!important] Equilibrio de Nash
> Cada empresa obtiene el **mejor resultado posible dados los resultados de las competidoras**.

**Conductas observadas:**

1. Una fijación de precios **predecible** permite una **colusión implícita**.
2. Donde compiten **ferozmente** y no hay colusión, las empresas son reacias a cambiar precios por miedo
   a la reacción de las rivales → **rigidez de precios**.

## 12. Cárteles

**Características:**

1. **Acuerdo explícito** para fijar precios y niveles de producción.
2. Puede que **no estén todas** las empresas.
3. Suelen ser **internacionales**:

| Cárteles eficaces | Cárteles que fracasaron |
|---|---|
| OPEP · Asociación Internacional de la Bauxita · Mercurio Europeo | Cobre · Estaño · Café · Té · Cacao |

4. **Condiciones para que tenga éxito**: que se pueda sostener el acuerdo aunque **cada miembro se sienta
   tentado a "hacer trampas"** (vender más a escondidas al precio alto), y que haya **posibilidad de poder
   de monopolio**: **demanda inelástica**.

> [!warning] Leer bien la slide 45
> La slide pone "cada miembro se siente tentado a hacer trampas" como *condición de éxito*. Es al revés:
> es el **obstáculo** que el cártel tiene que poder controlar para durar.

![](Attachments/Economia%20-%20Clase005%20-%20Cárteles%20OPEP%20y%20CIPEC.png)

| | **OPEP** (petróleo) | **CIPEC** (cobre) |
|---|---|---|
| Demanda del cártel | $D_{OPEP} = D_T - S_C$ (demanda mundial menos la oferta competitiva de los que no están en el cártel) | Igual: $D_{CIPEC}$ |
| Demanda total y oferta de no-miembros | **Inelásticas** | **Relativamente elásticas** |
| Demanda que enfrenta el cártel | **Relativamente inelástica** | **Elástica** |
| Costo marginal | **Muy bajo** | — |
| Poder de monopolio | Alto: $P^* \gg P_C$ | **Poco**: $P^*$ parecido a $P_C$ |

- El cártel produce donde **$IM_{cártel} = CM_{cártel}$** y cobra $P^*$ sobre su demanda.
- **Sin cártel**, el precio sería el competitivo $P_C$, donde $D_{OPEP} = CM_{OPEP}$.

**Para tener éxito un cártel necesita:** que la **demanda total no sea muy elástica**, y que **controle
casi toda la oferta mundial** o que la oferta de los que no son miembros **no sea elástica**. Es la misma
lógica de elasticidades de la aplicación OPEP de la Clase 002 ([Oferta, demanda y mercado](Economia%20-%20Oferta,%20Demanda%20y%20Mercado.md)).

## 13. Casos que aparecen en los ejercicios

### Impuesto, subsidio y precio máximo

- **Impuesto $t$ por unidad**: $CMg' = CMg + t$ → cae $Q$, sube $P$. Con demanda lineal y CMg constante, el
  precio sube **$t/2$** (menos que $t$) y aumenta la PIE.
- **Subsidio para llevarlo al óptimo social**: $s = CMg - IM(Q_c)$. Con $P = a - bQ$ y $CMg = c$ constante:
  $s = a - c$. Es **un subsidio, no un impuesto** (un impuesto solo reduce más $Q$).
- **Precio máximo** en monopolio: entre $P_C$ y $P_m$ **aumenta** la producción (el IM se vuelve horizontal
  hasta la demanda); en $P_C$ elimina la PIE; debajo de $P_C$ genera escasez.
- **Monopolio natural** ($CMe$ decreciente, $CMg < CMe$): con $P = CMg$ **pierde plata** → se regula con
  **$P = CMe$** (la mayor producción sin pérdidas, $\pi = 0$), o $P = CMg$ + subsidio.

### Demanda con quiebres (varios grupos de consumidores)

Si la demanda de mercado es suma de grupos con **distintos precios de reserva**, $IM$ es **discontinuo**.
Hay que resolver $IM = CMg$ **en cada tramo**, quedarse con los candidatos que caen dentro de su tramo y
**comparar beneficios**. A veces conviene cobrar caro y **atender solo al grupo de mayor valoración**.

> [!example] Verificado — 2C-2011 ej. 3b ($D_1: Q = 24 - p$; $D_2: Q = 24 - 2p$; $CMg = 6$)
> Tramo con los dos grupos ($p \le 12$): $Q = 48 - 3p$ → $p = 11$, $Q = 15$, $\pi = 75$.
> Tramo solo con el grupo 1 ($p > 12$): $p = 15$, $Q = 9$, $\pi = 81$. **El óptimo con precio único es
> $p = 15$** y el grupo 2 no compra.

### Monopolio con varias plantas

$$IM(Q_T) = CMg_1(Q_1) = CMg_2(Q_2) \qquad Q_T = Q_1 + Q_2$$

El CMg total es la **suma horizontal** de los CMg de cada planta. **Solución de esquina**: si en una planta
$CMg_i(0) \ge IM$ en el óptimo, esa planta **no produce**. Si el sistema da una cantidad **negativa**, es
exactamente eso.

> [!example] Verificado — 2C-2019 ej. 3 (farmacéutica)
> $CMg_1 = 20 + 2Q_1$, $CMg_2 = 10 + 5Q_2$, $P = 20 - 3Q$ → $IM = 20 - 6Q$. Como $CMg_1(0) = 20$ ya es el máximo
> posible del IM, **la planta 1 no produce**. Planta 2: $10 + 5Q = 20 - 6Q$ → $Q_2 = 10/11 \approx 0{,}909$
> (miles), $P \approx 17{,}27$ USD. $EC = \tfrac12\cdot 0{,}909\cdot(20 - 17{,}27) \approx 1{,}24$ y
> $EP = \int_0^{0,909}(P - CMg_2)\,dQ \approx 4{,}55$ (miles de USD).

### Bienestar con discriminación de tercer grado

- Con CMg **constante** cada mercado se resuelve por separado ($IM_i = c$). Con CMg **creciente**, primero sale $Q_T$ de $IM_T = CMg$ y después se reparte. Si una cantidad da negativa, ese grupo queda afuera.
- El beneficio nunca es menor que con precio único, que es un caso particular.
- **Bienestar social: depende.**
  - Con demandas **lineales** y los dos grupos atendidos en ambos casos, la $Q$ total **es la misma** → la
    discriminación **reduce** el bienestar (las mismas unidades se reparten peor: unos pagan más de lo que
    otros valoran). Verificado en 2C-2011 (con $p = 11$): PIE 49,5 vs 37,5, y en 1C-2022: $W$ cae de 699 a 684.
  - Si con precio único un grupo **no compraba** y la discriminación **abre ese mercado**, el bienestar puede
    **subir** (2C-2011 con el óptimo correcto $p = 15$: PIE 76,5 → 49,5).

Con discriminación **perfecta** (primer grado) la cantidad es la eficiente ($P = CMg$ en la última unidad), no hay pérdida irrecuperable y el excedente del consumidor es cero.

## Preguntas de repaso

1. ¿Por qué $IMg<P$ con precio uniforme? Vender una unidad más obliga a bajar el precio de las anteriores.
2. ¿Por qué el monopolio puede tener pérdidas? El poder de mercado no garantiza cubrir costos totales.
3. ¿Beneficio económico cero implica $P=CMg$? No; la competencia monopolística de largo plazo es un contraejemplo.
4. ¿Qué impide que un cártel funcione automáticamente como un monopolio? La oferta externa y los incentivos de sus miembros a incumplir.

> [!question]- ¿Por qué el monopolista no tiene curva de oferta?
> Porque su cantidad depende del CM **y de la forma de la demanda** (vía el IM). Un desplazamiento de la
> demanda puede cambiar el precio sin cambiar la cantidad, o la cantidad sin cambiar el precio (§4).

> [!question]- Competencia perfecta y competencia monopolística tienen beneficio cero a largo plazo. ¿En qué se diferencian?
> En CP, $P = CM = \min CMe$: no hay pérdida irrecuperable. En competencia monopolística, $P = CMe$ pero
> $P > CM$: la empresa conserva poder de mercado, produce a la izquierda del mínimo del CMe y hay pérdida
> irrecuperable (§10).

> [!question]- ¿Un precio máximo siempre genera escasez?
> En competencia, si está por debajo del equilibrio, sí ([Oferta, demanda y mercado](Economia%20-%20Oferta,%20Demanda%20y%20Mercado.md)). En monopolio, un techo entre $P_C$ y $P_m$
> **aumenta** la producción y reduce la pérdida irrecuperable; en $P_C$ la elimina. Solo por debajo de $P_C$
> aparece escasez (§6).

> [!question]- ¿Por qué no se puede regular un monopolio natural con P = CM? ¿Qué se hace?
> Porque su CM está por debajo del CMe: a $P = CM$ pierde plata y quiebra. Se fija $P_r$ donde la
> demanda corta al **CMe**: máxima producción posible con beneficio económico nulo (§7).

> [!question]- En la discriminación de tercer grado, ¿qué grupo paga más?
> El de demanda **más inelástica**. Se reparte la cantidad para que $IM_1 = IM_2 = CM$, y cada grupo paga
> el precio de su propia demanda (§9).

> [!question]- ¿Por qué la OPEP tuvo éxito como cártel y el CIPEC no?
> La OPEP enfrenta una demanda total inelástica, una oferta de no-miembros inelástica y tiene CM muy bajo:
> su demanda residual es inelástica y le da mucho poder ($P^* \gg P_C$). En el cobre, demanda y oferta de
> no-miembros son elásticas, y $P^*$ queda cerca de $P_C$ (§12).

> [!question]- Un monopolista maximizador de beneficios puede producir en el tramo inelástico de su demanda.
> **F.** Ahí $IM = P(1 + 1/E) < 0$ y como $CMg > 0$ nunca se cumple $IM = CMg$: reducir $Q$ sube el ingreso y
> baja el costo.

> [!question]- Si un monopolista produce donde el ingreso marginal es cero, está maximizando ingresos. (1C-2022, 2C-2019)
> **V.** $IM = 0$ ⇔ $IT$ máximo ($\lvert E\rvert = 1$). Ojo: maximiza **beneficios** solo si además $CMg = 0$.

> [!question]- La discriminación de precios de tercer grado siempre aumenta el bienestar social.
> **F.** Siempre aumenta el **beneficio**. El bienestar puede caer (misma $Q$ total, peor repartida) o subir
> (si abre un mercado que con precio único no se atendía).

> [!question]- Un oligopolio presenta barreras de entrada más altas que un mercado de competencia monopolística. (2C-2011)
> **V.** La competencia monopolística tiene libre entrada; el oligopolio tiene barreras naturales (escala,
> patentes, marca) y estratégicas.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economía)**

- [Micro clase 4: competencia perfecta](Economia%20-%20Micro%20Clase%204%20-%20Competencia%20perfecta.md) — proporciona el resultado de comparación para precio, cantidad y eficiencia.
- [Micro clase 3: producción y costos](Economia%20-%20Micro%20Clase%203%20-%20Producci%C3%B3n%20y%20costos.md) — las economías de escala explican el monopolio natural y las barreras de entrada.
- [Oferta, demanda y mercado](Economia%20-%20Oferta%2C%20Demanda%20y%20Mercado.md) — desarrolla la elasticidad utilizada en márgenes y discriminación de precios.
- [Guía de resolución de Microeconomía](Economia%20-%20Gu%C3%ADa%20de%20resoluci%C3%B3n%20de%20Microeconom%C3%ADa.md) — lleva el modelo a ejercicios de monopolio y mercados segmentados.

<!-- notas-relacionadas:fin -->
