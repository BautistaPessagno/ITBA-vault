---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Economia.base|Economia]]"
Tags:
  - Resumen
  - Final
Created: 2026-12-08
Cuatri: "2C"
temas:
  - final
  - finales resueltos
  - competencia perfecta
  - monopolio
  - impuestos y subsidios
  - excedentes y PIE
  - discriminación de precios
  - verdadero o falso de macro
  - PBI
  - IPC y deflactor
  - multiplicador keynesiano
  - multiplicador monetario
  - base monetaria
  - cálculo financiero
  - sistema francés
  - sistema alemán
  - evaluación de proyectos
  - VAN
  - costos hundidos
  - costo de oportunidad
---
# Economía - Final 14/12 - Resumen y finales resueltos

[Economia](Categories/Economia.base)

> [!info] Origen
> Copia del Claude Doc [Economía - Final 14/12 - Resumen y finales resueltos](https://claude.ai/artifact/JpjM68vCYnhMEpZRAnHEqX) del 2/12/2026, pasada al vault el 8/12/2026 sin resumir: tablas, erratas y verificaciones tal cual. Si cambia una, cambiá también la otra.

> [!tip] Calculadora
> Los scripts de la Casio para el final (TASAS, ANUAL, PRESTAMO, VAN, PROYECTO, MICROCP, MICROMON, MACRO) están en la sección "Economía: final (8/12/2026)" de [Casio fx-9750GIII - Scripts de calculadora](Casio%20fx-9750GIII%20-%20Scripts%20de%20calculadora.md). No se duplican acá.

## Cómo es el final

El final (lun 14/12, 13 h) toma toda la materia en 3 partes fijas: un problema de Micro, V/F justificados de Macro y Economía empresaria (un ejercicio financiero y un proyecto con VAN). Los 5 finales de 2023 a 2025 que hay en el drive repiten exactamente ese formato, y los V/F de Macro salen siempre del mismo banco de 30 preguntas (sección Parte 2).

Reglas impresas en el final de dic 2023: no se prestan calculadoras, no se contesta ninguna pregunta, ante una duda se hace un supuesto y se justifica, y cada parte va en hojas separadas. En los V/F, "sin una adecuada justificación no se validará la pregunta".

| Final | Parte 1 Micro | Parte 2 Macro | Parte 3a financiero | Parte 3b proyecto |
| --- | --- | --- | --- | --- |
| 1.ª fecha jul 2025 | Competencia perfecta con subsidio de \$5 por unidad | 7 V/F (banco 1–7) | Edificio en cuotas trimestrales: VP, cuota anual, VF y saldo | Bombardier: moto, 4 años, externalidad positiva |
| 2024, 2.ª fecha | Monopolio natural regulado (máx. beneficio, máx. ingreso, P = CMg, P = CMe) | 7 V/F (banco 8–14) | Ahorro mensual con refuerzo y retiro en 5 cuotas anuales | S&A parque de diversiones frente a la competencia |
| 1.ª fecha jul 2024 | Competencia perfecta, 100 empresas, CT cúbico | 8 V/F (banco 15–22) | Francés con TNA cuatrimestral, saldo y cambio a sistema directo | S&A nuevo producto: canibalización, alquiler, amortización lineal vs acelerada |
| 2.ª fecha dic 2023 | Monopolio con impuesto y discriminación de precios | 8 V/F (banco 15–22) | Francés con precancelación | iPhone: franquicia, máquina y KT no recuperable |
| 1.ª fecha dic 2023 | Competencia perfecta, 20 empresas, impuesto t = 3 | 9 V/F (banco 15 y 23–30) | (dentro del proyecto) alemán: valor contado desde la última cuota | Heisenberg: producir local vs importar, costo de oportunidad de una línea propia |

Los finales anteriores a 2017 del drive del CEITBA tenían otro formato (solo V/F y un ejercicio de micro), así que no sirven como modelo.

### Qué hay que saber hacer, según lo que se repite

- **Micro:** pasar de CT a CMg, sacar la oferta individual y de mercado, cortar con la demanda, y medir EC, EP y PIE con triángulos. Variantes: impuesto o subsidio por unidad, monopolio, regulación y discriminación.
- **Macro:** el banco de 30 V/F con la justificación correcta. Varias justificaciones del drive están mal (ver Parte 2).
- **Financiero:** convertir tasas (TNA, TNS, cuatrimestral, TEA, TEM), anualidades de VP y VF, francés y alemán (cuota, interés, saldo) y comparar alternativas.
- **Proyecto:** cuadro de resultados, IG y flujo de fondos con valor residual, capital de trabajo, costo de oportunidad y costos hundidos. Después, VAN a la TREMA y conclusión.

### Errores en las resoluciones del drive

Las resoluciones son de un alumno ("Finales Viejos", jul 2025). Recalculé todo en Python y estas son las diferencias:

| Final | Ejercicio | Dice el drive | Correcto |
| --- | --- | --- | --- |
| Jul 2025 | Micro e) | Falta la PIE | PIE = ½ · 5 · (337,5 − 300) = 93,75 |
| Jul 2025 | Macro e) | "Una baja en la tasa implica política contractiva" | Subir encaje y redescuento es contractivo, y eso es lo que sube la tasa. Falso porque no es expansiva |
| Jul 2025 | Proyecto | CF = 50 (aplica la cláusula del 50% tachada) | Con la cláusula tachada, CF = 100: VAN = 27,0 (no 126,9). Sigue conviniendo |
| 2024 | Financiero a) | TEM redondeada a 0,0083: VF = 22.879,35 | VF = 22.934,95 (TEM = 5%/6 sin redondear) |
| 2024 | Financiero b) | TEA = 10,43%, cuota 6.101,96 | TEA = 10,47%, cuota 6.123,20 |
| 2024 | Macro a) | Verdadero | Falso: una actividad imputada sí se incluye en el PBI. La poda del vecino es una actividad fuera del mercado, no imputada |
| Jul 2024 / dic 2023 | Macro (encaje) | Verdadero | Falso según la cátedra: el encaje mueve el multiplicador y el dinero secundario, no la base monetaria |
| Dic 2023 (2.ª) | Financiero | TEM = 0,03% | TEM = 3% (el resultado 7.105,78 está bien) |
| Dic 2023 (2.ª) | Proyecto | FF0 = −130 y sin la franquicia | FF0 = −250 − 120 − 4.500 = −4.870 (en miles): VAN = 2.492.134 |
| Dic 2023 (1.ª) | Proyecto | VAN = −534,68 | VAN = −530,03 (misma conclusión: no conviene) |
| Dic 2023 (1.ª) | Macro (dinero secundario) | "El multiplicador es 1/PMA" | 1/PMA es el multiplicador keynesiano. El monetario es m = (e + 1)/(e + r) |

## Parte 1: Micro

En los 5 finales el problema es competencia perfecta o monopolio, siempre con la misma receta: CMg, cantidad óptima, precio, beneficio y después excedentes y PIE con triángulos.

### Fórmulas y receta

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

### Finales resueltos (verificados)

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

## Parte 2: Macro (V/F justificados)

Los 39 V/F de los 5 finales salen de un banco de 30 afirmaciones: si sabés estas 30 con la justificación, cubrís todo lo que se tomó. Sin justificación no suma, así que cada respuesta lleva una fórmula o un mecanismo.

Fórmulas que sirven para justificar:

- PBI = C + I + G + (X − M) = Σ VA = R + CKF + (imp. indirectos − subsidios) + EE.
- Deflactor = PBI nominal / PBI real · 100. IPC = Σ (peso · variación de cada precio).
- C = C₀ + c · (Y − T); S = Yd − C, con pendiente 1 − c. Multiplicador keynesiano k = 1/(1 − c) = 1/PMA; ΔY = k · ΔG.
- BM = efectivo + reservas (encajes). M = m · BM con m = (e + 1)/(e + r) (e = efectivo/depósitos, r = encaje).
- Teoría cuantitativa: M · V = P · Y.

| # | Afirmación (resumida) | Resp. | Justificación |
| --- | --- | --- | --- |
| 1 | Fiat produce 1.000 autos más para existencias: sube el PBI | V | La variación de existencias es inversión (I) |
| 2 | Nominal 167,6 y real 97,9: el IPC fue 190 | F | Con esos datos sale el deflactor, 167,6/97,9 · 100 = 171,2, no el IPC |
| 3 | El método del ingreso a precios de mercado excluye los impuestos directos | F (ambigua) | PBIpm = R + CKF + (imp. ind. − subs.) + EE. Los directos no se suman aparte porque ya están dentro de R y EE, que se toman brutos. Escribí esa fórmula sea cual sea tu respuesta |
| 4 | La renta crece más con política fiscal expansiva cuanto menor es la desocupación | F | Crece más con desocupación alta (capacidad ociosa). Cerca del pleno empleo el impulso se va a precios |
| 5 | Para subir la tasa, el BC hace política expansiva subiendo encaje y redescuento | F | Subir encaje y redescuento es contractiva: baja la oferta monetaria y por eso sube la tasa |
| 6 | Vino 10% (+5%), carne 80% (+3%), naranjas 10% (0%): IPC +4% | F | Ponderado: 0,1 · 5 + 0,8 · 3 + 0,1 · 0 = 2,9% |
| 7 | VA = facturación − materias primas + intereses − salarios | F | VA = valor de producción − consumo intermedio. Salarios e intereses son parte del VA |
| 8 | La poda del vecino es una actividad imputada que no se incluye en el PBI | F (el drive dice V) | Las actividades imputadas (alquiler de la vivienda propia, autoconsumo) sí se incluyen. La poda gratis es una actividad fuera del mercado y por eso no se computa |
| 9 | Un sector sin valor agregado no contribuye al producto | V | PBI = Σ VA |
| 10 | IPC y deflactor tienen distintos usos, métodos y años base | V | IPC: canasta fija de consumo, incluye importados. Deflactor: toda la producción interna con cantidades del período |
| 11 | En auge conviene bajar las tasas | F | La política es anticíclica: en auge, contractiva (subir tasas) |
| 12 | La DA se desplaza a la derecha cuando el ministro de economía hace política monetaria expansiva | V con salvedad | El mecanismo es V (baja la tasa, suben C e I). Aclará que la política monetaria la decide el Banco Central, no el ministro: si buscan esa trampa, es F |
| 13 | La función consumo no tiene en cuenta la tasa de interés | F | La tasa afecta el costo de oportunidad y el crédito para consumir. La versión keynesiana simple C = C₀ + cYd no la incluye: mencionalo |
| 14 | El dinero bancario no tiene valor intrínseco | V | Es fiduciario: vale por aceptación y respaldo legal |
| 15 | Producto real × IPC = PNI nominal | F | Real × deflactor = nominal. El IPC mide solo una canasta de consumo. Además, el neto resta amortizaciones |
| 16 | Según la teoría cuantitativa, más dinero sube los precios en la misma proporción | V | MV = PY con V e Y constantes: Δ%M = Δ%P |
| 17 | El encaje afecta la base monetaria al regular las reservas | F (el drive dice V) | Según la cátedra, la BM se mueve con operaciones cambiarias, OMA, adelantos y redescuento. El encaje cambia m y el dinero secundario |
| 18 | Bajar impuestos estimula la DA en recesión (Keynes) | V | C = C₀ + c(Y − T): baja T, sube Yd, C y DA |
| 19 | El PBI nominal está ajustado por inflación | F | El nominal va a precios corrientes. El ajustado es el real |
| 20 | El desempleo estructural es el desajuste entre habilidades y requisitos | V | Distinto del friccional (búsqueda) y del cíclico (recesión) |
| 21 | El IPC se usa para estimar la inflación y el costo de vida | V | Mide el precio de una canasta de consumo representativa |
| 22 | Desinflación es una baja sostenida de la tasa de inflación | V | Los precios suben menos. Deflación es que bajen |
| 23 | En la DA se restan las importaciones por los aranceles | F | Se restan porque son producción de otro país incluida en C, I y G |
| 24 | El dinero secundario es mayor si sube la propensión marginal al ahorro | F | Depende de m = (e + 1)/(e + r): encaje y preferencia por efectivo. 1/PMA es el multiplicador keynesiano del gasto (el drive los confunde) |
| 25 | Si el público quiere más efectivo, sube la BM | F | Pasa depósitos a efectivo: E sube y R baja lo mismo, la BM no cambia. Baja m y baja M |
| 26 | Las clases particulares no entran en el PBI por lo mismo que la limpieza del ama de casa | F | Las clases son un servicio remunerado y entran. Lo del ama de casa no se paga y no entra |
| 27 | Los créditos de un banco = BM − depósitos | F | Un banco presta depósitos − encajes. La BM es de toda la economía e incluye efectivo |
| 28 | El deflactor transforma PNI a costo de factores en PNB a precios de mercado | F | El deflactor pasa de nominal a real. Esos pasos se hacen con amortizaciones, ingresos netos del exterior e impuestos indirectos netos |
| 29 | C y S son paralelas y el equilibrio es C = S | F | Pendientes c y 1 − c (paralelas solo si c = 0,5). El equilibrio es Y = DA, o S = I |
| 30 | Con multiplicador 5, para llegar al pleno empleo hay que subir G un 100% | F | ΔG = brecha recesiva / 5. Depende del tamaño de la brecha |

Las respuestas de las filas 3, 12 y 13 dependen de cómo lo lea el corrector. En esas, la justificación con la fórmula es lo que te da el punto.

## Parte 3: Economía empresaria

Siempre son dos ejercicios: uno de cálculo financiero (tasas, anualidades, francés, alemán o directo) y un proyecto que se decide con el VAN a la TREMA. Es el mismo contenido del 2.º parcial, así que la guía y la planilla de fórmulas del parcial siguen sirviendo.

### Fórmulas financieras

- Tasa del período con capitalización m: i = TNA/m. TNS es semestral: TNA = 2 · TNS. Una tasa cuatrimestral es TNA/3.
- TEA = (1 + TNA/m)^m − 1. Tasa equivalente de k períodos por año: (1 + TEA)^(1/k) − 1.
- No redondees la tasa del período: en el final de 2024 el drive usó 0,0083 en vez de 0,08333 y erró el VF por 55.

$$
VP = C\,\frac{1-(1+i)^{-n}}{i} \qquad VF = C\,\frac{(1+i)^{n}-1}{i}
$$

| Sistema | Amortización A | Interés | Cuota | Saldo después de k cuotas |
| --- | --- | --- | --- | --- |
| Francés | C − I (creciente) | saldo · i | C = VP · i / (1 − (1 + i)^−n), constante | C · a(n − k; i) |
| Alemán | M/n (constante) | saldo · i | A + I (decreciente); última = A · (1 + i) | M − k · A |
| Directo | M/n | M · i sobre el capital inicial, siempre igual | M/n + M · i | M − k · A |

Para comparar dos financiaciones, traelas a valor presente con la misma tasa o compará sus costos (TIR). La más cara es la de mayor costo efectivo.

En Excel (en inglés y castellano): PMT/PAGO, PV/VA, FV/VF, NPV/VNA (descuenta desde el año 1: el FF del año 0 se suma aparte) e IRR/TIR.

### Plantilla del proyecto

| Cuadro de resultados | Flujo de fondos |
| --- | --- |
| Ventas incrementales | EBITDA |
| − CV, − CF incrementales | − Inversión en activos (año 0) |
| ± Externalidades (ingresos en otros proyectos, canibalización) | − Capital de trabajo (año 0) |
| − Costos de oportunidad (alquiler que se deja de cobrar) | + Valor de mercado del activo al final |
| = EBITDA | + KT recuperado al final |
| − Amortizaciones = (VO − VRC)/VUC | − IG |
| ± Resultado por venta = VRM − valor libros | = FF; VAN = Σ FFₜ/(1 + TREMA)^t |
| − Pérdida de KT no recuperado |  |
| = EBIT; IG = tasa · EBIT |  |

Reglas que se toman en todos los finales:

- **Costos hundidos:** estudios de mercado, consultoras y prototipos ya hechos o ya contratados no van, aunque se paguen después (Bombardier, iPhone, S&A, Heisenberg).
- **Activo propio que podría venderse hoy:** su costo de oportunidad va en el año 0 y es lo que se deja de cobrar después de impuestos: CO = precio de venta + (valor libros − precio) · t si la venta daría pérdida.
- **EBIT negativo:** genera ahorro fiscal (IG positivo) si la empresa tiene otras ganancias. Escribí ese supuesto.
- **Amortización acelerada:** a igual total, adelantar amortización adelanta el ahorro fiscal y sube el VAN.

### Finales resueltos (verificados)

**Jul 2025a: edificio.** Tasa 6% anual con capitalización trimestral: i = 1,5% trimestral.

1. VP = 5.000 + 1.000/1,015⁴ + 200 · a(36; 1,5%)/1,015⁴ = 5.000 + 942,18 + 5.212,29 = **11.154,48**.
2. 10 cuotas anuales: TEA = 1,015⁴ − 1 = 6,136%, C = 11.154,48/a(10; 6,136%) = **1.525,34**.
3. Pago único a los 10 años: 11.154,48 · 1,015⁴⁰ = **20.234,43**.
4. En el mes 24 debe la cuota del mes 12 capitalizada y las 32 trimestrales que faltan: 1.000 · 1,015⁴ + 200 · a(32; 1,5%) = 1.061,36 + 5.053,43 = **6.114,79**.

**Jul 2025b: Bombardier (millones).** Ventas 15.000 · 30.000 = 450; CV 50% = 225; CF 100 (la cláusula del 50% está tachada); externalidad +200/año; IG 30%; TREMA 15%.

1. Amortización (1.000 − 200)/5 = 160. Valor libros año 4 = 360; se vende a 500, ganancia gravada 140.
2. FF: año 0 = −1.000 − 50 = −1.050; años 1–3 = 325 − 0,3 · 165 = 275,5; año 4 = 325 + 500 + 50 − 0,3 · 305 = 783,5.
3. **VAN = 27,0 > 0** (TIR 16,1%): conviene. Con CF 50, como el drive, VAN = 126,9.
4. b) Los estudios (150) son hundidos: pagarlos todos en el año 0 no cambia el VAN.

**2024a: ahorro para el retiro.** TNS 5% con capitalización mensual: TEM = 5%/6 = 0,8333%.

1. VF = 100 · s(120; 0,8333%) + 1.000 · 1,008333¹⁰⁸ = 20.484,50 + 2.450,45 = **22.934,95**.
2. TEA = 1,008333¹² − 1 = 10,47%. Primer retiro un año después: cuotas vencidas, C = 22.934,95/a(5; 10,47%) = **6.123,20**.

**2024b: S&A parque (miles).** Sin competencia: 1.000.000 clientes · 50 = 50.000. Con competencia y nueva atracción: 2.200.000 · 50% = 1.100.000 clientes · 70 = 77.000.

1. Diferencia de ventas 27.000; CV 25% = 6.750; CF 18.000 no cambia; EBITDA = 20.250.
2. Atracción 20.000, amortización 2.000/año; en el año 5 vale 10.000 en libros y se vende a 5.000 (pérdida 5.000).
3. FF: −20.000; años 1–4 = 20.250 − 0,35 · 18.250 = 13.862,5; año 5 = 20.250 + 5.000 − 0,35 · 13.250 = 20.612,5.
4. **VAN = 29.825 > 0**: la competencia, con cooperación, le conviene. Se refuta el prejuicio. El estudio de 1.000 es hundido.

**Jul 2024a: francés y directo.** TNA 64% cuatrimestral: i = 21,33% por cuatrimestre, TEA = 78,62%, TEM = 4,953%.

1. Cuota = 500.000/a(10; 4,953%) = **64.604,71**. Interés de la cuota 2 = **22.791,94** (el de la 1 es 24.765,21).
2. Saldo después de la cuota 7 = 64.604,71 · a(3) = **176.089,57**.
3. Directo al 4%: A = 58.696,52, I = 7.043,58, cuota 65.740,10. Su costo es 5,89% mensual, mayor que 4,95%: **no conviene**, mantener el francés.

**Jul 2024b: S&A nuevo producto (miles).**

1. Ventas: 2025, 150 u · (50% · 5 + 50% · 2,5) = 562,5; 2026–2029, 120 u = 450. CV 1/u.
2. Canibalización −400 + complementarios +300 = −100/año. Alquiler que se deja de cobrar −120/año.
3. Máquina 250 + activación 25 = 275 (supuesto: se activa). VRM 60 en el año 5 con libros 0: ganancia 60. El estudio de 20 está contratado: hundido.
4. Lineal (55/año): FF −275; 144,38; 90,75 × 3; 129,75. **VAN = 95,23**.
5. Acelerada (60% y 10% × 4): FF −275; 182,88; 81,13 × 3; 120,13. **VAN = 104,81**. Conviene el proyecto con amortización acelerada.

**Dic 2023 (2.ª) a: precancelación.** TNA 36% con capitalización mensual: TEM = 3%. Saldo después de la cuota 15 = 12.000 · a(45; 3%) = 294.224,55. Menos 120.000 = 174.224,55. Nueva cuota = 174.224,55/a(45; 3%) = **7.105,78**.

**Dic 2023 (2.ª) b: iPhone (miles).**

1. Ventas 1.200.000; CV 100.000 · 1,05 = 105.000; CF 2.000; EBITDA 1.093.000.
2. Amortización: franquicia 4.500/5 = 900 y máquina (250 − 50)/5 = 40. En el año 4 la máquina vale 90 en libros y se vende a 110 (+20). El KT de 120 se pierde (−120 deducible).
3. FF: año 0 = −250 − 120 − 4.500 = **−4.870** (el drive olvida la franquicia); años 1–3 = 874.588; año 4 = 874.718.
4. **VAN = 2.492.134 > 0**: conviene. El estudio de 50 es hundido.

**Dic 2023 (1.ª): Heisenberg (miles).**

1. a) Alemán: última cuota = A · 1,12 = 89.600, A = 80.000, valor contado = **240.000**.
2. EBITDA incremental: hoy 600.000 kg · (5 − 2,50) = 1.500; local 720.000 · (5 − 2,90) = 1.512. Diferencia **+12/año**.
3. Línea propia: libros 800 − 5 · 80 = 400; venderla hoy da 300 + 20% · 100 = 320, que es el costo de oportunidad del año 0. Sigue amortizando 80 en los años 1–5, más 48 del equipo nuevo.
4. FF: −240 − 150 − 320 = −710; años 1–5 = 12 + 23,2 = 35,2; años 6–9 = 9,6; año 10 = 12 + 60 + 135 − 11,4 = 195,6.
5. **VAN = −530,03 < 0**: no conviene producir localmente. El estudio de 30 es hundido.

## Plan hasta el 14/12

Son 5 bloques de estudio antes del final de Derecho (vie 11/12) y 2 simulacros el fin de semana. Hacé cada ejercicio sin mirar y compará con los números de este doc.

- [ ] Jue 3/12: banco de 30 V/F de Macro, escribiendo la justificación de cada uno (1 h)
- [ ] Vie 4/12: los 5 problemas de Micro
- [ ] Sáb 5/12: los 5 financieros (edificio, ahorro, francés con directo, precancelación, alemán)
- [ ] Dom 6/12: proyectos Bombardier y S&A parque
- [ ] Lun 7/12: proyectos S&A nuevo producto, iPhone y Heisenberg
- [ ] Mar 8/12 a jue 10/12: Derecho, con 20 min por día del banco de V/F
- [ ] Sáb 12/12: simulacro con el final de jul 2025 entero, en papel y con tiempo
- [ ] Dom 13/12: simulacro con el de dic 2023 (2.ª), repaso de errores y del banco de V/F

Preguntas para la cátedra: si el final de 2026 se rinde en papel (como en 2023) o con la plantilla de Excel del parcial, y cuánto dura.

Fuentes: "Economía - Finales Viejos.pdf" y "Economía - VoF Final" (drive de la materia, también en el vault en `_Material/economia/examenes/Finales/`). Los cálculos se verificaron con un script de Python el 2/12.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Economia)**

- [Economia - Micro Clase 4 - Competencia perfecta](Economia%20-%20Micro%20Clase%204%20-%20Competencia%20perfecta.md) — teoría de la Parte 1: CMg, oferta individual y de mercado
- [Economia - Micro Clase 5 - Competencia imperfecta](Economia%20-%20Micro%20Clase%205%20-%20Competencia%20imperfecta.md) — teoría de monopolio y discriminación de precios de la Parte 1
- [Economia - Macro Clase 3 - Política Monetaria](Economia%20-%20Macro%20Clase%203%20-%20Pol%C3%ADtica%20Monetaria.md) — tabla de la cátedra sobre encaje y base monetaria que corrige los V/F 17 y 24
- [Economia - Cálculo financiero y valor tiempo del dinero](Economia%20-%20C%C3%A1lculo%20financiero%20y%20valor%20tiempo%20del%20dinero.md) — tasas, anualidades y sistemas de amortización de la Parte 3a
- [Economia - Evaluación de proyectos de inversión](Economia%20-%20Evaluaci%C3%B3n%20de%20proyectos%20de%20inversi%C3%B3n.md) — flujo de fondos, VAN y costos hundidos de la Parte 3b
- [Economia - 2P - Guía de estudio y parciales](Economia%20-%202P%20-%20Gu%C3%ADa%20de%20estudio%20y%20parciales.md) — la Parte 3 es el mismo contenido del 2do parcial, como dice la nota
- [Casio fx-9750GIII - Scripts de calculadora](Casio%20fx-9750GIII%20-%20Scripts%20de%20calculadora.md) — scripts de calculadora para la parte numérica del final

<!-- notas-relacionadas:fin -->
