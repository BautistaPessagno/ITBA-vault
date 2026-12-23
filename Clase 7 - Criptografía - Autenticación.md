---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: "2026-10-09"
FechaClase: "2026-10-08"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
temas:
  - Autenticación e identidad
  - Principal y spoofing
  - Factores de autenticación
  - Biometría y contexto
  - MFA y 2FA
  - Revocación y recuperación de cuentas
  - Contraseñas y passphrases
  - Ataques online y offline
  - Fórmula de Anderson
  - Salting
  - PBKDF2
  - Challenge-response
  - EKE
  - OTP, HOTP y TOTP
  - SSO y OpenID Connect
---
# Clase 7 - Criptografía - Autenticación

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

## Resumen

Autenticar consiste en asociar con garantías una identidad externa con un **principal**, su representación dentro del sistema. El control de acceso usa después ese principal para decidir qué operaciones permite.

La clase distingue factores de conocimiento, posesión, biometría y contexto. Combinar factores de distinta naturaleza dificulta que un mismo ataque comprometa todo el proceso. También hay que analizar la revocación y la recuperación: una alternativa débil puede permitir saltarse la autenticación habitual.

## Fuentes y alcance

- Diapositivas de la clase 7 (archivado en `Pasados/A4C1/Criptografia_y_Seguridad/teoricas/Clase 07 - Autenticación.pdf`), 39 páginas.
- [Grabación de Wispr Flow: Authentication and Access Control](https://notes.wisprflow.ai/shared/FHjtisShLIOUG-ZN69DIzizhIqYPGhJfTFufA0A-UCA), 8 de octubre de 2026, 16:02 a 17:02, hora argentina. Se usó la transcripción completa.
- Lectura indicada por la cátedra: Matt Bishop, *Computer Security: Art and Science*, capítulos 12 y 13.

> [!info] Hasta dónde llega la grabación
> La grabación termina al anunciar la pausa. Cubre la definición, el modelo formal, los factores, el ejemplo con hashes, MFA y la recuperación de cuentas. El desarrollo de contraseñas, ataques, salting, PBKDF2, challenge-response, OTP y SSO de esta nota se completa con las diapositivas; no se atribuye a la explicación oral registrada.

## Notas de la explicación oral

### 1. Identidad, principal y autorización

La **identidad** corresponde a una entidad externa, como una persona u otro sistema. El **principal** es la representación que usa la aplicación, por ejemplo una cuenta con un identificador interno.

El nombre de usuario permite señalar qué identidad se reclama. La autenticación evalúa evidencia para aceptar o rechazar esa asociación.

| Pregunta | Concepto |
|---|---|
| ¿Quién decís ser? | Identificación |
| ¿Qué evidencia permite asociarte con esa cuenta? | Autenticación |
| ¿Puede esa cuenta realizar esta acción sobre este recurso? | Autorización o control de acceso |

Ejemplo de la clase: un home banking puede permitir transferencias solo desde cuentas asociadas al usuario autenticado. La regla no sirve para proteger al titular si cualquiera puede presentarse como ese usuario sin demostrar nada.

Una asociación fraudulenta de identidad se denomina **spoofing** o suplantación.

### 2. Proceso y modelo formal

El proceso obtiene información de identidad, la analiza y emite una decisión. Para hacerlo, el sistema debe almacenar información de referencia y contar con mecanismos para procesarla. También importa dónde se ejecuta la verificación y quién puede manipular ese entorno.

La cátedra presenta cinco componentes:

| Símbolo   | Componente                                                     | Qué representa                                                       |
| --------- | -------------------------------------------------------------- | -------------------------------------------------------------------- |
| $A=\{a\}$ | Información de autenticación                                   | Designación de la entidad y evidencia provista desde afuera          |
| $C=\{c\}$ | Información complementaria                                     | Principal e información de referencia almacenada                     |
| $F$       | Funciones de complementación, $f:A\rightarrow C$               | Relacionan la información recibida con la información complementaria |
| $L$       | Funciones de autenticación, $\ell:A\times C\rightarrow\{0,1\}$ | Deciden si la asociación es válida                                   |
| $S$       | Funciones de selección                                         | Permiten crear y actualizar los datos de autenticación               |

#### Ejemplo ilustrativo con contraseña

Sea $a$ la contraseña ingresada. El sistema guarda un verificador $c=h(a_{\text{registrada}})$ y evalúa:

$$\ell(a,c)=1\iff h(a)=c.$$

En el ejemplo de las diapositivas:

- $A$ es el conjunto de contraseñas posibles.
- $C=h(A)$ representa los valores transformados.
- La función de complementación es $h$.
- La decisión compara el valor calculado con el almacenado.
- `adduser`, `removeuser` y `passwd` ejemplifican operaciones de selección.

El nombre de usuario ayuda a ubicar el registro correspondiente. El ejemplo aísla el papel de la contraseña y su transformación; todavía no incorpora salt ni costo de cómputo.

### 3. Factores de autenticación

La clasificación depende de la **naturaleza de la evidencia**, no del nombre comercial del mecanismo.

| Factor de la cátedra | Ejemplos | De qué depende su confiabilidad |
|---|---|---|
| Algo que conozco | Contraseña, passphrase, pregunta secreta | Mantener el secreto fuera del alcance del atacante |
| Algo que tengo | Token USB, smart card, celular, tarjeta de coordenadas | Custodia del elemento y dificultad para copiar o suplantar su evidencia |
| Algo que soy | Huella, rostro, retina, voz | Calidad de la medición, decisión de coincidencia y protección del sensor |
| Contexto | Red, ubicación, dispositivo, horario | Confiabilidad de la señal y validez de la inferencia que se hace con ella |

#### Conocimiento

La contraseña y las preguntas secretas pertenecen al mismo factor. Cambia cómo se expresa el secreto, pero no el tipo de evidencia.

Una pregunta personal no necesariamente tiene una respuesta secreta. El nombre de una mascota o de una escuela puede conocerse mediante redes sociales o personas cercanas.

El sistema debe proteger la información almacenada para verificar la prueba. Eso no exige conservar la contraseña original en texto claro: puede conservar un verificador derivado.

#### Posesión

El ejemplo físico más directo es la llave de una casa. En un sistema informático, el objeto debe producir una señal digital que pruebe su posesión.

La clase remarcó tres problemas:

1. Distribuir, reemplazar y custodiar dispositivos a gran escala.
2. La posibilidad de copiar o clonar el elemento o su secreto.
3. La posibilidad de capturar o suplantar la información que viaja desde el dispositivo.

Una tarjeta de coordenadas contiene información estática. Un generador de códigos produce evidencia variable, útil para que una captura anterior no sirva indefinidamente.

> [!note] Código capturado y secreto copiado
> Que un código viejo venza no implica que copiar el secreto del generador sea inocuo. Con el secreto compartido de TOTP se pueden calcular códigos futuros. La protección depende de qué obtuvo el atacante.

#### Biometría

Los factores biométricos usan características de la persona. Son relativamente estables, pero justamente por eso resulta difícil reemplazarlas si se comprometen.

A diferencia de comparar dos cadenas, el reconocimiento biométrico puede trabajar con una medida de similitud y un umbral. Hay que equilibrar aceptar a la persona correcta y rechazar a otras.

Además, el sistema debe confiar en el sensor y en el recorrido de su señal. Un atacante podría imitar la entrada física o manipular el dispositivo para inyectar información digital. La clase mencionó la supervisión del sensor como control adicional en accesos físicos sensibles.

#### Contexto

La cátedra incluye el contexto como cuarto factor. Lo presenta como evidencia habitualmente más débil y complementaria.

- Una conexión desde la red privada esperada puede aumentar la confianza.
- Accesos desde países lejanos con pocos minutos de diferencia pueden reducirla.

Una ubicación aparente no identifica de forma inequívoca a una persona. La misma persona puede usar una VPN, y varias personas pueden compartir una red. La decisión debe considerar la confiabilidad real de la señal.

### 4. Por qué combinar factores distintos

Dos mecanismos del mismo factor pueden caer ante técnicas de ataque parecidas. Una contraseña y una pregunta secreta exigen conocimiento; no constituyen dos factores distintos.

**MFA** requiere evidencia de más de una categoría. **2FA** utiliza dos factores. Las combinaciones de las diapositivas incluyen conocimiento con posesión, conocimiento con biometría y posesión con biometría.

La explicación oral lo comparó con comprometer dos canales diferentes: el objetivo es que superar una barrera no entregue automáticamente todo lo necesario para superar la otra. La independencia efectiva importa; no se puede asumir una reducción matemática fija del riesgo solo por contar factores.

También hay que distinguir la combinación de requisitos de una lista de alternativas:

| Esquema | Qué exige |
|---|---|
| Contraseña **y** token | Superar ambas verificaciones |
| Contraseña **o** pregunta secreta | Superar cualquiera de las alternativas |

Un teléfono que admite huella **o** PIN como vías de desbloqueo no está exigiendo dos factores por tener ambos configurados.

### 5. Revocación y recuperación

Además del acceso normal, hacen falta procedimientos para:

- **Revocar:** invalidar un mecanismo comprometido, como una contraseña robada o un token perdido.
- **Recuperar:** restablecer el acceso legítimo cuando ya no se dispone del mecanismo habitual.

En un sistema pequeño puede intervenir un administrador que conoce personalmente al usuario. En un servicio masivo hacen falta mecanismos sistematizados, como canales de recuperación o atención al cliente.

El ejemplo central fue una cuenta con contraseña difícil de obtener, pero recuperable respondiendo preguntas fáciles de averiguar. El atacante puede entrar por recuperación en vez de atacar el login.

La idea del "eslabón más débil" aplica a esas vías alternativas que permiten llegar al mismo acceso. Hay que evaluar el proceso completo, incluido el restablecimiento de credenciales.

## Complemento de las diapositivas

### 6. Tipos de claves y almacenamiento

Las diapositivas distinguen secuencias de caracteres, frases de palabras y mecanismos algorítmicos, como challenge-response y contraseñas de un solo uso.

| Almacenamiento | Qué ocurre ante el acceso a los datos | Observación de la cátedra |
|---|---|---|
| Texto claro | Las contraseñas quedan directamente expuestas | No recomendado |
| Cifrado reversible | Se necesita proteger también la clave de descifrado | Reservado a casos donde se necesita recuperar el original |
| Verificador de una vía | Se comprueban candidatos sin almacenar el original | Enfoque recomendado para verificar contraseñas |

Las diapositivas nombran PBKDF2, Argon2, scrypt y bcrypt como funciones diseñadas para este problema. El objetivo no es solo aplicar una función de una vía: también se busca encarecer las pruebas de candidatos mediante costo de CPU o memoria y usar salt.

La "prueba de conocimiento" de esta sección describe la verificación de la contraseña; no debe confundirse automáticamente con un protocolo formal de conocimiento cero.

### 7. Ataques online y offline

El atacante busca una entrada $a$ que el sistema acepte para una entidad que quiere suplantar.

| Modalidad | Qué tiene o usa el atacante | Dónde verifica sus candidatos |
|---|---|---|
| Offline | Verificador almacenado y función de derivación | En sus propios recursos de cómputo |
| Online | Interfaz de autenticación | Contra el servicio real |

En un ataque offline puede evaluar $f(a)$ y compararlo con $c$ sin enviar cada intento al servidor. En un ataque online depende de las respuestas y restricciones de la interfaz de login.

Los ataques no suelen probar solo cadenas aleatorias. El material incluye diccionarios, contraseñas filtradas, sufijos, reemplazos previsibles y datos personales.

Las contramedidas actúan en puntos distintos:

- Proteger el archivo o base de verificadores dificulta obtener material para un ataque offline.
- Encarecer la derivación aumenta el costo de probar cada candidato.
- Limitar intentos o agregar demoras actúa sobre las pruebas online.
- Mejorar la elección de claves reduce la eficacia de diccionarios y patrones.

Una limitación de intentos en el login no frena a quien ya verifica contraseñas offline. Un bloqueo de cuentas también debe analizarse por su posible efecto sobre la disponibilidad.

### 8. Fórmula de Anderson y ejercicios

El material usa:

$$P=\frac{TG}{N},$$

donde $P$ es la probabilidad de encontrar la clave, $T$ el tiempo de búsqueda, $G$ los intentos por segundo y $N$ el tamaño del espacio de claves.

Para interpretar el modelo se supone una contraseña uniforme entre las $N$ posibles y pruebas distintas, sin repetir candidatos. Hasta agotar el espacio, se cubren aproximadamente $TG$ opciones; la probabilidad se limita a 1. Si las contraseñas son previsibles, contar todas las cadenas posibles sobreestima la resistencia real.

Para un alfabeto de $q$ símbolos y longitud $d$:

$$N=q^d\qquad T=\frac{PN}{G}.$$

#### Ejercicio 1: diez dígitos

Con $N=10^{10}$, $G=10.000$ y $P=0,5$:

$$T=\frac{0,5\cdot10^{10}}{10.000}=500.000\ \text{s}\approx5,79\ \text{días}.$$

Es el umbral para alcanzar 0,5 en este modelo; para una probabilidad estrictamente mayor se necesita superar ese número de pruebas.

#### Ejercicio 2: ocho letras

Con 26 letras posibles y $G=10.000$:

$$N=26^8=208.827.064.576,$$

$$T=\frac{0,5\cdot26^8}{10.000}=10.441.353,2288\ \text{s}\approx120,85\ \text{días}.$$

> [!warning] Errata de la diapositiva 21
> El PDF escribe `1.044.135 s ≈ 121 días`. El resultado en segundos tiene un error de un factor de diez. El cálculo correcto es aproximadamente **10.441.353 segundos**, que sí equivale a **121 días**.

#### Ejercicio 3: longitud mínima

Se pide un alfabeto de 36 símbolos, $G=100.000$ intentos por segundo y una probabilidad menor que 0,5 tras un año de 365 días.

$$\frac{365\cdot24\cdot60\cdot60\cdot100.000}{36^d}<0,5.$$

Por lo tanto:

$$36^d>6,3072\cdot10^{12},\qquad d>\log_{36}(6,3072\cdot10^{12})\approx8,2245.$$

La longitud mínima entera es **9 caracteres**, bajo los supuestos del ejercicio.

### 9. Selección, revisión y expiración de contraseñas

La selección aleatoria aproxima el supuesto de equiprobabilidad, pero puede resultar difícil de memorizar. Las claves pronunciables facilitan el recuerdo a costa de reducir el espacio de posibilidades. Si el usuario elige libremente, tienden a aparecer patrones predecibles.

La **revisión proactiva** analiza la contraseña al crearla: busca palabras comunes, patrones y datos relacionados con el usuario para rechazar candidatos fáciles de adivinar.

Las diapositivas presentan la expiración por tiempo o por evento y discuten evitar la reutilización, impedir cambios repetidos para sortear el historial y avisar antes del vencimiento.

> [!note] Material de clase y recomendación actual
> La diapositiva describe políticas de expiración periódica. NIST SP 800-63B-4 indica que no se debe exigir el cambio periódico arbitrario y sí forzarlo cuando existe evidencia de compromiso. Se conserva el contenido de la cátedra como tema de estudio, con esta diferencia explícita. [NIST, requisitos para contraseñas](https://pages.nist.gov/800-63-4/sp800-63b.html#passwordver).

### 10. Salting

Sin salt, si dos usuarios tienen la misma contraseña y usan la misma función, producen el mismo verificador. Además, cada hash de una contraseña candidata puede compararse contra muchos registros.

Con una perturbación $x$ diferente por registro, el material representa:

$$f(a)=x\parallel f'(a,x).$$

El salt se almacena junto al resultado. Al verificar, se usa el salt de esa cuenta para derivar el valor del candidato y compararlo.

El beneficio es que una misma contraseña produce resultados distintos con sales distintas. El atacante ya no puede reutilizar una sola derivación para contrastarla directamente contra todas las cuentas.

El salt no necesita ser secreto ni impide probar candidatos contra una cuenta concreta. Se complementa con el costo de la función de derivación y con la calidad de la contraseña.

### 11. PBKDF2

PBKDF2 deriva una clave a partir de una contraseña, un salt y un número de iteraciones. La diapositiva 28 usa:

$$K=\operatorname{PBKDF2}(\operatorname{PRF},pass,salt,c,len).$$

La PRF puede implementarse mediante HMAC. Para cada bloque $i$:

$$U_1=\operatorname{PRF}(pass,salt\parallel\operatorname{INT32\_BE}(i)),$$

$$U_j=\operatorname{PRF}(pass,U_{j-1})\quad\text{para }2\leq j\leq c,$$

$$T_i=U_1\oplus U_2\oplus\cdots\oplus U_c.$$

Se concatenan los bloques necesarios y se conservan los primeros $len$ bytes:

$$K=(T_1\parallel T_2\parallel\cdots\parallel T_n)[0:len],\qquad n=\left\lceil\frac{len}{hLen}\right\rceil.$$

Aquí $hLen$ es la longitud de salida de la PRF en bytes. El redondeo hacia arriba es necesario cuando la longitud solicitada no es un múltiplo exacto; la fórmula abreviada de la diapositiva omite ese detalle. [RFC 8018, sección 5.2](https://www.rfc-editor.org/rfc/rfc8018).

El salt impide compartir el mismo cálculo entre registros con sales distintas; las iteraciones encarecen cada derivación. La clave final no es simplemente $U_c$: cada bloque combina los resultados mediante XOR.

#### Ejemplo Unix legacy

El material incluye un ejemplo histórico basado en DES, con claves de hasta ocho caracteres y un resultado textual de 13 caracteres: dos identifican una de 4096 variantes y once contienen el resultado. Sirve para mapear los componentes del modelo formal. Está rotulado como **legacy**, no como esquema a adoptar en un sistema nuevo.

### 12. Challenge-response y EKE

En challenge-response, el verificador envía un desafío $r$ y la entidad responde una función del desafío y de su secreto $k$:

$$B\rightarrow A:r\qquad A\rightarrow B:f(k,r).$$

La clave no se envía directamente. La frescura del desafío es necesaria para que una respuesta capturada antes no alcance para repetir la autenticación. Aun así, no cualquier función $f$ construye un protocolo seguro.

La diapositiva de **EKE**, *Encrypted Key Exchange*, ilustra un intercambio protegido y el objetivo de impedir que una captura de red permita verificar libremente candidatos de contraseña.

> [!note] Alcance del esquema de EKE
> La diapositiva es conceptual. EKE es una familia de intercambios de claves autenticados por contraseña; no equivale simplemente a cifrar cualquier challenge-response. La resistencia a ataques de diccionario offline depende del diseño completo. Como contraste técnico, EAP-EKE describe esa propiedad y mantiene la necesidad de limitar los intentos activos. [RFC 6124](https://www.rfc-editor.org/rfc/rfc6124).

### 13. OTP: contraseñas de un solo uso

Aquí OTP significa **One-Time Password**. No confundir con **One-Time Pad**, el cifrado de la primera parte de la materia.

El generador y el verificador comparten un secreto $K$. A partir de un valor cambiante calculan códigos cortos que el usuario presenta al autenticarse.

#### HOTP

HOTP usa un contador $C$:

$$\operatorname{HOTP}(K,C)=\operatorname{Truncate}(\operatorname{HMAC\!\text{-}\!SHA1}(K,C)).$$

La diapositiva describe el truncamiento dinámico:

1. Tomar los cuatro bits bajos del último byte del HMAC como desplazamiento.
2. Extraer cuatro bytes a partir de esa posición.
3. Aplicar `0x7fffffff`, de modo que queda un entero de 31 bits.
4. Calcular el resto módulo $10^d$, para un código de $d$ dígitos, completando con ceros iniciales cuando haga falta.

El enmascaramiento deja 31 bits útiles, aunque inicialmente se extraigan cuatro bytes. [RFC 4226, sección 5.3](https://www.rfc-editor.org/rfc/rfc4226).

El contador avanza con las generaciones o usos según el lado del sistema. El servidor puede necesitar una ventana de búsqueda hacia adelante para tolerar códigos generados y no usados. Las diapositivas recomiendan al menos seis dígitos y limitación de intentos.

#### TOTP

TOTP usa como contador un intervalo de tiempo:

$$T=\left\lfloor\frac{t-T_0}{X}\right\rfloor,\qquad\operatorname{TOTP}(K,t)=\operatorname{HOTP}(K,T).$$

- $t$ es el tiempo Unix actual.
- $T_0$ es el origen de referencia, usualmente 0.
- $X$ es la duración del intervalo, usualmente 30 segundos.

La frase de la diapositiva "no requiere un contador" significa que no hace falta sincronizar un contador de eventos independiente: el contador se deriva del reloj.

Una ventana de tolerancia permite aceptar cierto desfase entre relojes, pero también amplía el conjunto de códigos aceptables. Se mantiene la necesidad de limitar intentos.

> [!note] Un código que sigue visible no debe poder reutilizarse
> Dentro de un intervalo, el generador puede mostrar el mismo TOTP. Para que el uso sea único, el verificador debe rechazar su reutilización después de una validación exitosa. [RFC 6238, sección 5.2](https://www.rfc-editor.org/rfc/rfc6238).

| Aspecto | HOTP | TOTP |
|---|---|---|
| Valor cambiante | Contador de eventos | Intervalo del reloj |
| Problema de sincronización | Contadores desfasados | Relojes desfasados |
| Tolerancia | Ventana hacia adelante | Ventana de intervalos |
| Secreto compartido | $K$ | $K$ |

### 14. Autenticación remota y SSO

Las diapositivas presentan la delegación de autenticación en un sistema externo. La aplicación debe confiar en ese sistema y en la evidencia que recibe de él.

Los ejemplos del material son Active Directory Federation Services, CAS y Siteminder. También distingue OpenID 1 y 2, señalados como obsoletos, de **OpenID Connect**, basado en OAuth 2.0.

La conexión con la clase anterior es la distinción entre problemas: OAuth trata la autorización de acceso a recursos; OpenID Connect añade una capa de identidad para autenticación. Delegar la autenticación no elimina las reglas de autorización propias de la aplicación.

## Preguntas de repaso

1. ¿Por qué el identificador de usuario por sí solo no autentica?
2. ¿Cómo se representan $A$, $C$, $F$, $L$ y $S$ en un login con contraseña?
3. ¿Por qué contraseña y pregunta secreta son dos mecanismos del mismo factor?
4. ¿Qué diferencia hay entre exigir dos factores y permitir dos caminos alternativos?
5. ¿Por qué proteger el sensor importa aunque el algoritmo biométrico sea preciso?
6. ¿Cómo puede la recuperación debilitar un login robusto?
7. ¿Qué controles frenan intentos online pero no offline?
8. ¿Qué supuestos hacen válido usar $P=TG/N$?
9. ¿Qué evita el salt y qué aporta el costo de PBKDF2?
10. ¿Por qué el resultado de PBKDF2 no es simplemente la última iteración?
11. ¿Qué necesita un desafío para que una respuesta vieja no pueda reutilizarse?
12. ¿Qué se compromete si un atacante copia el secreto de TOTP en lugar de un solo código?
13. ¿Qué debe recordar el verificador para evitar que un TOTP se use dos veces?
14. ¿Qué problema resuelve OAuth y qué agrega OpenID Connect?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 6 - Políticas y control de acceso](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md) — la autenticación determina el principal al que después se aplican las políticas de autorización.
- [Clase 3 - MACs y modo autenticado](Clase%203%20-%20Criptografia%20-%20MACs%20y%20modo%20autenticado.md) — HMAC reaparece en HOTP y puede ser la PRF de PBKDF2.
- [Protocolos](Clase%205%20-%20Criptograf%C3%ADa%20-%20Protocolos.md) — conecta desafíos, frescura, replay y protección del canal con autenticación remota.
- [Clase 4 - Cifrado asimétrico y firma digital](Clase%204%20-%20Criptograf%C3%ADa%20-%20Cifrado%20asim%C3%A9trico%20y%20Firma%20digital.md) — ofrece mecanismos criptográficos para demostrar posesión de claves y construir relaciones de confianza.
- [Bibliografía de Criptografía](Cripto%20-%20Bibliograf%C3%ADa.md) — ubica las lecturas de Bishop sobre identidad y autenticación.
- [Práctica 7 - Autenticación](Práctica%207%20-%20Criptografía%20-%20Autenticación.md) — cuentas con la fórmula de Anderson, salt y multifactor

**Otras materias**

- **Protos** [SSH](9.%20Protos%20-%20SSH.md) — aplica autenticación remota mediante claves y otras formas de identificar al cliente.
- **PAW** [Clase 4 - PAW](Clase%204%20-%20PAW.md) — relaciona usuarios de la aplicación con `UserDetails`, roles y la implementación de seguridad web.

<!-- notas-relacionadas:fin -->
