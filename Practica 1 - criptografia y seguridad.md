---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: 2026-08-1016:09
Materia: "[[Criptografía y Seguridad.base|Criptografia y seguridad]]"
temas:
  - cifrados clásicos
  - sustitución
  - transposición
  - Vigenère
  - Kasiski
  - índice de coincidencia
  - confusión y difusión
  - modelos de ataque
---
# Practica 1 criptografia y seguridad

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

Esquemas clasicos de encripcion 

$$
\pi(Gen,Enc,Dec)_{priv} 
$$
k <- Gen()
c <- $Enc_k(m)$
m:=$Dec_k(c)$

la seguridad debe recaer en que la clave se mantenga en secreto

es mas facil cambiar la clave que el algoritmo
## Esquemas clasicos
### cifrado simetrico
mismo k para encriptar que desencriptar

### Sustitucion
intercambiar 
**monoalfabetico**: usa un unico alfabeto (ejs: rotacion, Cesar)
es bastante inseguro debido a la frecuencia de letras

se puede calcular las letras

**Polialfabetico:** Cada letra usa un alfabeto distinto

### Trasposicion
cambiar las cosas de lugar
"Este es un mensaje" con k=3
EST
EES
UNM
ENS
AJE

c = EEUEASENNJTSMSE

![cifrados](Excalidraw/cifrados.md)

# Ataques
## Pasivo
### Ataque de texto cifrado solo
ataque de texto cifrado solo
- Dato: cifrado
- Obtiene todo el plano
### Ataque de texto plano conocido
- datos: pares (Cifrado,plano)
- Obtiene todo el plano

## Activo
### Ataque de texto plano elegido
- obtiene pares (cifrado, plano)
- obtiene todo el plano
### Ataque de texto cifrado elegido
obtiene pares(cifrado, plano)
obtiene todo el plano

# Criptoanálisis clásico

> [!example] Receta: ¿qué tipo de cifrado es? (Guía 1, ej 5)
> Contar las frecuencias del criptograma y compararlas con las del idioma:
> - **Mismas letras con las mismas frecuencias** (muchas E, A, O…) → **transposición**: solo cambió el orden.
> - **Otras letras, pero igual de "picudo"** (IC ≈ 0,077 en castellano) → **sustitución monoalfabética**; si los picos aparecen corridos en bloque → rotación (César).
> - **Histograma plano** (IC cerca de $1/26 \approx 0{,}038$) → **polialfabética** (Vigenère).
>
> $$IC = \frac{\sum_i F_i(F_i - 1)}{N(N-1)}$$

> [!example] Receta: romper Vigenère
> 1. **Kasiski**: buscar secuencias repetidas (de 3 letras o más si se puede) y medir distancias. El largo de la clave divide al **MCD** de las distancias.
> 2. **Confirmar con el IC**: partir el texto en $L$ columnas ($c_j, c_{j+L}, c_{j+2L},\dots$). Con el $L$ correcto cada columna tiene IC de idioma; con uno incorrecto, IC de texto al azar.
> 3. **Cada columna es un César**: la letra más frecuente probablemente es E o A. Mejor: probar los 26 corrimientos y quedarse con el que maximiza la suma de las frecuencias del idioma de las letras descifradas.
> 4. Leer la clave, descifrar y corregir con sentido común (palabras, digramas).

## Vigenère resuelto

`GWAOESFENITLAGEUGEDRVPHJVCDFDR`, en castellano, alfabeto de 26 letras.

1. **Kasiski**: `DR` aparece en las posiciones 18 y 28 → distancia 10 → $L \in \{2, 5, 10\}$. Con 30 letras la evidencia es poca; el enunciado da la pista escondida ("encriptado **con clave**").
2. **Columnas con $L = 5$**: `GSTUVC` · `WFLGPD` · `AEAEHF` · `ONGDJD` · `EIERVR`.
3. **Corrimientos**: probando los 26 en cada columna contra la tabla de frecuencias del enunciado, el mejor de cada una da **C, L, A, V, E**.
4. Con la clave **CLAVE**: `ELATAQUESERAALASVEINTEHORASFIN` → *"El ataque será a las veinte horas. Fin."*

> [!success] Verificado con Python
> Con $L=5$ el corrimiento que maximiza la frecuencia en cada columna es exactamente CLAVE. Con $L=2$ o $L=10$ sale basura.

**César (Guía 1, ej 3)**: la K aparece en el 25 % del criptograma → K = E → corrimiento 6.

## Contar claves, componer y atacar

- **Contar claves**: con bloques de 3 bits hay $3! = 6$ transposiciones (permutar 3 posiciones) y $8! = 40320$ sustituciones (biyecciones de los $2^3 = 8$ valores). La afirmación "hay más transposiciones que sustituciones" es **falsa**. Con un alfabeto de $q$ símbolos: rotación $q$, sustitución $q!$, Vigenère de largo $t$: $q^t$.
- **Composición (Guía 1, ej 2 y 4c)**: sustitución∘sustitución es otra sustitución, no suma seguridad. Vigenère∘Vigenère es un Vigenère con clave suma, de largo $\operatorname{mcm}(p,q)$.
- **Transposición + rotación (Guía 1, ej 7)**: primero la rotación por frecuencias (la transposición no las altera), después se prueban anchos de columna. Fuerza bruta: $q\cdot m$ pruebas.
- **CPA contra los clásicos (Guía 1, ej 8)**: sustitución → cifrar `abc…y` (25 letras) revela toda la permutación. Vigenère → cifrar `aaaa…` devuelve la clave.

## Base64, confusión, difusión y linealidad

- **a)** **No** es un sistema de cifrado: no tiene clave. Es una **codificación** pública y reversible; por Kerckhoffs, conocer el algoritmo alcanza para "descifrar".
- **b)** **Confusión** (Shannon): que la relación entre la clave y el cifrado sea compleja — cada bit del cifrado depende de muchos bits de la clave (en AES, SubBytes). **Difusión**: que cada bit del plano influya en muchos bits del cifrado y se disperse la estadística del idioma (ShiftRows y MixColumns; efecto avalancha). Base64 no tiene ninguna: cada 6 bits van a un carácter, de forma local y sin clave.
- **c)** **Lineal**: el cifrado se escribe como combinación lineal (o afín) de los símbolos del plano y de la clave, como $c = K\cdot m$ o $c = m + k$. Con pocos pares (plano, cifrado) se arma un sistema lineal y sale la clave. Ejemplos: César y afín, Vigenère, **Hill** ($c = K\cdot m \bmod 26$), OTP, el esquema $c = (r,\,ar+b+m)$. AES es no lineal gracias a la S-box.

# Guía 1 resuelta

## Ej 3
![](Attachments/Pasted%20image%2020260810165519.png)

V K X Y K B K X G KS G 
W A K
Q Q GY I U YG YW AK X K G QR KS Z KJ K YK K Y I U S Y K M A Ñ X

VKXYKBKXG 
KS 
GWAKQQGY
IUYGY
WAK 
XKGQRKSZK
JKYKKYI 
USYKMAÑX

veo cual es la palabra que mas se repite es la K y asume que es el E entonces hago el mapeo de -6 y llego a:

"Persevera en aquellas cosas que realmente deseas conseguir"

## ej 4
![](Attachments/Pasted%20image%2020260810170742.png)

a) VNX XWÑO FS NEVO
b) COMPADRE, porque queremos que el periodo de cifrado sea lo mas grande posible.
c) SKIP

## ej 5
![](Attachments/Pasted%20image%2020260810171913.png)

el 1 es una rotacion ya que los mas frecuentes son vecinas
luego la 2 es polialfabetico
y el tercero es de transposicion

## ej 6
![](Attachments/Pasted%20image%2020260810174317.png)
![](Attachments/Pasted%20image%2020260810174402.png)

con las ayudas y con el MND se que es de longitud 4
![imagen|330](Attachments/Pasted%20image%2020260810174828.png)
![](Attachments/Pasted%20image%2020260810174908.png)

## ej 7
![](Attachments/Pasted%20image%2020260810180159.png)

primero el rotacion con las frecuencias y luego alterno las filas por fuerza bruta hasta obtener un mensaje

b)
$$
\#A*m, \space \#A=tamaño \space alfabeto
$$

---

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Criptografia y seguridad intro](Criptografia%20y%20seguridad%20intro.md) — teórica de los cifrados clásicos, con Kasiski y las tablas de frecuencias
- [Práctica 3 - Criptografía - Seudoaleatoriedad, CPA y DES](Práctica%203%20-%20Criptografía%20-%20Seudoaleatoriedad,%20CPA%20y%20DES.md) — el experimento CPA formaliza el ataque de texto plano elegido

<!-- notas-relacionadas:fin -->
