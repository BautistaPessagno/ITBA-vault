---
categories:
  - "[[ITBA.base|ITBA]]"
Materia:
  - "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
  - "[[Economia.base|Economia]]"
  - "[[Machine Learning.base|Machine Learning]]"
Created: 2026-09-29
temas:
  - Casio fx-9750GIII
  - MicroPython
  - scripts de calculadora
  - aritmética modular
  - RSA
  - Diffie-Hellman
  - El Gamal
  - Shamir
  - Vigenère
  - Kasiski
  - índice de coincidencia
  - Hill
  - modos de cifrado en bloque
  - secreto perfecto
  - equilibrio de mercado
  - elasticidad
  - excedentes
  - impuestos y subsidios
  - monopolio
  - discriminación de precios
  - competencia perfecta
  - métricas de clasificación
  - Gini y entropía
---
# Casio fx-9750GIII - Scripts de calculadora

Scripts MicroPython para resolver en la calculadora la parte **numérica** de los ejercicios de las guías y los parciales viejos. Los `.py` están en `~/Desktop/proyectos_itba/casio/` (fuera del vault, como el resto del código).

[Criptografía y Seguridad](Categories/Criptografía%20y%20Seguridad.base) · [Economia](Categories/Economia.base) · [Machine Learning](Categories/Machine%20Learning.base)

> [!warning] Antes de usarlos en un parcial
> Confirmá con cada cátedra si se permite una calculadora programable con Python. Nada de esto sirve si no la dejan entrar.

## Veredicto por materia

| Materia | ¿Vale la pena? | Por qué |
|---|---|---|
| **Economía** | **Sí, mucho** | La micro de los parciales es casi toda cuenta: equilibrio, elasticidad, excedentes, impuestos, monopolio y competencia. Los ejercicios se repiten con distintos números. |
| **Cripto** | **Sí, en una parte** | Sirve para lo numérico: Vigenère, César, Kasiski, Hill, modos de bloque con cifrado de juguete, tablas de secreto perfecto, RSA, DH, El Gamal y Shamir. La mayoría del parcial es conceptual (protocolos, MAC-forge, CPA/CCA, V/F), y ahí la calculadora no ayuda. |
| **ML** | Poco | Solo cuentas cortas: matriz de confusión, Gini, entropía y ganancia de un split. Todavía no hay parciales viejos en `_Material` para saber si caen. |
| Derecho, PAW, Protos | No | Todo es teoría o código. |

## Qué script usar para cada tipo de ejercicio

### Criptografía

| Ejercicio típico | Dónde aparece | Script → opción |
|---|---|---|
| César con 27 letras, fuerza bruta | Guía 1 ej 3 | `CLASICO` → 1 (k=-1 lista todas) |
| Vigenère con operaciones modulares | Guía 1 ej 4a | `CLASICO` → 3 |
| Composición de dos Vigenère (mcm de las claves) | Guía 1 ej 4c | `CLASICO` → 4 |
| Transposición por columnas | Parcial 2016 ej 1, Guía 1 ej 7 | `CLASICO` → 5 |
| Frecuencias, IC, Kasiski y clave de Vigenère | Guía 1 ej 5 y 6 | `KASISKI` |
| Hill n×n (det, inversa mod q, cifrar/descifrar, también sobre Z₂) | Parcial 2015 ej 1 | `HILL` |
| Modos de bloque con E(K,M)=M·K mod 32 (ECB, CBC, CFB, OFB, CTR) | Guía 2 ej 7 | `MODOS` |
| Secreto perfecto: P(C), P(C\|M), P(M\|C) y mejor adversario PrivK-eav | Guía 2 ej 1, parciales 2014, 2015 y 2025 | `SECRETO` |
| Inverso modular, potencia modular, φ(n) | Guía 2 ej 7a | `MODAR` → 1, 2, 3 |
| RSA (d, cifrar, descifrar, firmar) | Guía 4 ej 16 y 17 | `MODAR` → 4 |
| Diffie-Hellman, tabla de potencias, generadores | Práctica clase 5 (Z₇, g=3) | `MODAR` → 5, 7 |
| El Gamal | V/F de parciales | `MODAR` → 6 |
| Shamir no-key (a⁻¹ mod p−1) | Parcial 2017 ej 2 | `MODAR` → 9 |
| Secreto compartido de Shamir: recuperar f(0), detectar al espía | Guía 6 (resuelto en el compilado 2C-2025) | `SHAMIR` |

### Economía

| Ejercicio típico | Dónde aparece | Script → opción |
|---|---|---|
| Equilibrio, EC, EP y elasticidad (demanda y oferta lineales) | GP1 ej 2, 3, 5; GP2 ej 4 y 5 | `MERCADO` → 1, 2 |
| Impuesto o subsidio por unidad (incidencia, recaudación, PIE) | GP2 ej 4 y 5b, parciales | `MERCADO` → 3 |
| Precio máximo o mínimo (faltante o excedente, detecta si no opera) | GP1 ej 5, GP2 ej 5c | `MERCADO` → 4 |
| Precio mundial, arancel, impuesto al consumo | GP2 ej 6 | `MERCADO` → 5 |
| Elasticidad de una función polinómica (directa, cruzada, renta, oferta) | GP1 ej 4 | `ECON` → 1 |
| Deflactar con el IPC | GP1 ej 1 | `ECON` → 2 |
| PT, PMe, PMg y máximo del PMe | GP2 ej 8 | `ECON` → 4 |
| Multiplicador del gasto y multiplicador del dinero | Macro, clases 3 y 4 | `ECON` → 5 |
| Monopolio (IMg=CMg, beneficio, Lerner, PIE contra competencia) | GP3 ej 5, 8, 9 y 10; parciales | `MONOPOL` → 1, 2 |
| Máximo de ventas, regulación P=CMe | GP3 ej 7 y 10b | `MONOPOL` → 3, 4 |
| Discriminación de 3er grado y comparación con precio único | GP3 ej 10d, parcial 1C-2022 | `MONOPOL` → 5 |
| Cierre (mín CVMe), largo plazo (mín CTMe), n empresas, entrada libre | GP3 ej 1, 3 y 4; parciales | `COMPET` |

### Economía: final (8/12/2026)

Scripts nuevos para el final, en `~/Desktop/proyectos_itba/casio-economia/final/` (con `LEEME.md` que explica cómo cargar cada dato):

| Ejercicio del final | Script |
|---|---|
| Convertir tasas (TNA, TNS, cuatrimestral, TEA, TEM, Fisher) | `TASAS` |
| VP y VF de cuotas, cuota desde VP o VF, tramos sumados | `ANUAL` |
| Francés, alemán, directo: cuota, fila k, saldo, precancelación | `PRESTAMO` |
| VAN, TIR, IR, recupero y CAE de un flujo | `VAN` |
| Proyecto completo: resultados, IG, flujo y VAN | `PROYECTO` |
| Competencia perfecta con impuesto o subsidio, EC, EP, PIE | `MICROCP` |
| Monopolio, regulación y discriminación | `MICROMON` |
| Deflactor, IPC ponderado, multiplicadores | `MACRO` |

Probados en Python 3 contra los 15 ejercicios de los finales 2023–2025 del [resumen del final](https://claude.ai/artifact/JpjM68vCYnhMEpZRAnHEqX). Falta probarlos en la calculadora.

### Machine Learning

| Ejercicio | Script |
|---|---|
| Accuracy, precision, recall, F1, especificidad, MCC | `METRICAS` → 1 |
| Gini, entropía y error de un nodo; impureza ponderada y ganancia de un split | `METRICAS` → 2, 3 |

## Cómo se verificó

Compilé **MicroPython 1.9.4**, la misma versión que trae la calculadora, y corrí cada script contra resultados que ya estaban resueltos:

- Guía 1: ej 3 (clave 6, "PERSEVERA…"), ej 4 (`VNXWÑOFSNEUO`, claves compuestas `KADPN` y `KADPNABMGÑJRNOE`), ej 6 (Kasiski da período 4, clave **JUAN**, "AMANECIA Y EL NUEVO SOL…") y ej 7 ("ESTETEXTO").
- Guía 2: ej 1 (éxito 0,75, sin secreto perfecto) y ej 7 (CBC da `13 4 18 13 7`, K⁻¹=23).
- Parcial 2015 (Hill `BAR`→`QIU`), parcial 2016 (transposición) y parcial 2025 (secreto perfecto).
- RSA p=61, q=53, e=17 da d=2753. DH p=23, g=5 da k=2. Tabla de Z₇ con g=3 como en la práctica 5.
- Economía: Qd=100−2p con Qs=60+3p y t=4 (p=10,4; recaudación 316,8; PIE 9,6); monopolio con Q=11000−1000P (P=5,5; π=22450; PIE=15125); GP3 ej 4 (P=18, q=3, 100 empresas; corto plazo P=22, π=14); GP3 ej 3 con impuesto (mín CTMe=80); GP3 ej 5 (Q=471, P=2119,5); GP3 ej 10.

Además, todos compilan con un heap de 32 KB en una máquina de 64 bits, que usa más memoria que la calculadora.

> [!bug] Cosas que aparecieron al verificar
> - **La matriz del ejemplo de Hill del parcial 2015** (`[[1,2,3],[4,5,6],[7,8,1]]`) tiene det = 24, que **no es invertible mod 26**. Cifra bien (`BAR`→`QIU`), pero con esa clave no se puede descifrar.
> - **GP3 ej 10a**: si se usa la demanda agregada y=48−4p, sale p=8,5. Pero a ese precio el segmento 2 no compra (y₂=24−3·8,5<0), así que la suma lineal ya no vale. El verdadero óptimo con precio único es p=14,5 vendiéndole solo al segmento 1 (π=87,25 contra 46). `MONOPOL` → 5 muestra ese valor.

## Límites de la calculadora (verificados)

- **MicroPython 1.9.4**, con los módulos `math` y `random` (y `casioplot`/`turtle`/`matplotlib` en OS 3.40+). **No trae `cmath`**. Tiene enteros grandes, así que RSA con números de varios dígitos anda. Heap de unos 95 KB, según la medición de TI-Planet.
- Por eso los scripts no usan f-strings, `pow(a,b,m)`, `set`, `reversed` ni slices con paso. Cada uno es independiente (no importa a otro) y pesa menos de 3,5 KB.
- **Teclado**: la Ñ no se puede tipear, así que se escribe `*`. Las listas se ingresan con comas (`24,17,26`). En `SECRETO` se aceptan fracciones (`1/4`). Si apretás EXE sin escribir nada, el script vuelve a preguntar en vez de romperse.

## Cómo cargarlos

1. Conectá la calculadora por USB y elegí el modo de almacenamiento (aparece como pendrive).
2. Copiá los `.py` a la raíz. Los nombres ya son cortos y en mayúsculas.
3. En la calculadora: menú **PYTHON** → elegí el archivo → **RUN**.

## Qué no cubren

- Demostraciones formales, protocolos, MAC-forge, CPA/CCA y V/F de Cripto: no son cuentas.
- Completar tablas de costos o de producción (GP2 ej 7 y 9): son restas y divisiones directas.
- Suma de demandas individuales distintas con quiebre (Néstor y Cristina, GP2 ej 1). Sí se pueden sumar agentes idénticos con "x cuantos agentes".
- Los scripts de MNA (`TL.py`, `EIG.py`, …): están en `~/Desktop/proyectos_itba/casio-mna/`, y qué hace cada uno, en [MNA - Cheatsheet de factorizaciones y scripts](MNA%20-%20Cheatsheet%20de%20factorizaciones%20y%20scripts.md#Scripts%20para%20verificar).
