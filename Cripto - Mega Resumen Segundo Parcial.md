---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Created: "2026-10-26"
temas:
  - Resumen segundo parcial
  - Pareto de guías
  - Bell-LaPadula
  - Biba y low-water-mark
  - Clark-Wilson
  - Matriz de accesos y ACL
  - Permisos Unix
  - RBAC
  - Secreto compartido de Shamir
  - Autenticación y contraseñas
  - Fórmula de Anderson y salt
  - Principios de diseño
  - Flujo de información y entropía
  - Canales encubiertos
  - OpenSSL
---
# Cripto - Mega Resumen Segundo Parcial

Resumen para retomar la materia **después del primer parcial (24/09)**, armado sobre los ejercicios de las guías 5 a 8. Primero va el Pareto (qué tipos de ejercicio pesan más). Después, cada tipo con su **receta** y los ejercicios de la guía **resueltos y verificados**.

Parte de [Criptografía y Seguridad](Categories/Crip­tograf%C3%ADa%20y%20Seguridad.base) · índice en [Materia - Criptografía y Seguridad](Materia%20-%20Criptograf%C3%ADa%20y%20Seguridad.md).

> [!info] Alcance y fechas (cronograma 2C 2026)
> - Entra: clases 6 a 11 y guías 5 a 10. **Segundo parcial: 19/11.** Consultas: 12/11. Entrega del TP: 16/11.
> - Al 26/10 existían las guías 5–8. Las guías 9 (vulnerabilidades, 02/11) y 10 (seguridad en la empresa, 09/11) y la clase 11 todavía no salieron (al 30/10). La clase 10 está en su propia nota (ver la actualización de abajo).
> - No hay segundos parciales viejos en `_Material/` (solo primeros), así que el Pareto se hace sobre las guías.
> - Guías 5 y 8 no tienen solución oficial: esas respuestas son propias y están marcadas. Las cuentas se verificaron con scripts y los descifrados de OpenSSL se corrieron de verdad.

> [!tip] Actualización 29/10: aparecieron 6 segundos parciales viejos
> El Pareto por parciales, los parciales resueltos y los temas de las clases 10–11 están en [Cripto - 2P - Guía de estudio y parciales](Cripto%20-%202P%20-%20Gu%C3%ADa%20de%20estudio%20y%20parciales.md). Ojo: canales encubiertos, permisos Unix y OpenSSL **no salieron en ningún parcial**; las cuentas (Anderson, Shamir, entropía) sí, en 4 de 6.

> [!tip] Actualización 30/10: slides de las clases 9 y 10
> - **Clase 10 (seguridad en la empresa) y 10b (pentesting):** nota nueva, [Clase 10 - Seguridad en la empresa y pentesting](Clase%2010%20-%20Criptograf%C3%ADa%20-%20Seguridad%20en%20la%20empresa%20y%20pentesting.md). Es el tema con más ítems de los parciales (11 de 48).
> - **Clase 9:** la nota quedó completa con las slides ([Clase 9](Clase%209%20-%20Criptograf%C3%ADa%20-%20Flujo%20de%20informaci%C3%B3n%20y%20malware.md)). El ejemplo de entropía `y = x + z` de la cátedra está en la §4 de acá abajo.
> - La lista de ejercicios en orden (guías 5 → 10 y después los parciales, cada uno marcado según cuánto pesa) está en la **§0** de la guía 2P.

---

## 0. Pareto 80/20 de las guías

Inventario de los 42 ejercicios de las guías 5–8, agrupados por tipo.

| # | Tipo de ejercicio | Dónde | Ejercicios | Peso para el parcial |
|---|---|---|---|---|
| 1 | Etiquetas de seguridad: dominancia en **Bell-LaPadula** y **Biba** (estricto y *low-water-mark*) | G6 ej 1–5 | 5 | 🔴 Alto: es mecánico y se repite |
| 2 | **Matriz de accesos, ACL y permisos Unix** (`ls -l`, `chmod`) | G6 ej 9–12 | 4 | 🔴 Alto |
| 3 | **Canales encubiertos**: *storage* vs *timing*, seguir un protocolo | G8 F1, F5–F7 | 4 | 🔴 Alto |
| 4 | **Flujo de información con entropía** (explícito / implícito) | G8 F2–F4 | 3 | 🔴 Alto: hay cuentas |
| 5 | **Clark-Wilson**: CDI/UDI/TP/IVP y reglas C/E | G6 ej 6–8 | 3 | 🟠 Medio-alto |
| 6 | **Principios de diseño**: identificar cuál se viola | G8 P1 (5 ítems), P2 | 2 (6 ítems) | 🟠 Medio-alto |
| 7 | **Contraseñas**: probabilidad de Anderson y salt | G7 ej 2 (+3 ejercicios de la clase 7) | 1 (+3) | 🟠 Medio-alto: hay cuentas |
| 8 | Autenticación conceptual: componentes A/C/F/L/S, MFA vs multicanal, password manager | G7 ej 1, 3, 5 | 3 | 🟡 Medio |
| 9 | Secreto compartido de **Shamir** | G6 ej 14–15 | 2 | 🟡 Medio |
| 10 | **RBAC** con jerarquía de roles | G6 ej 13 | 1 | 🟡 Medio |
| 11 | OpenSSL / JCA (laboratorio) | G5 ej 1–13 | 13 | 🟢 Bajo como ejercicio, pero repasa conceptos del 1er parcial |
| 12 | Investigar sitios (qué login usan) | G7 ej 4 | 1 | ⚪ Muy bajo |

**Cómo leerlo.** Sacando el laboratorio de OpenSSL y la investigación de sitios, quedan 28 ejercicios (31 contando los de la clase 7). Los **tipos 1 a 7 suman 25 de 31, un 80 %**. Y casi todo eso se resuelve con **cuatro recetas**:

| Receta | Resuelve |
|---|---|
| Dominancia $(L,K)$ y "¿quién domina a quién?" | Tipos 1 y parte del 5 |
| Leer `rwx` en el orden dueño → grupo → otros | Tipo 2 |
| $H(x)$ vs $H(x\mid y')$ | Tipo 4 |
| ¿Se escribe un **atributo** o se modula el **tiempo/orden**? | Tipo 3 |

Orden sugerido de estudio: secciones 1 → 2 → 3 → 4 → 5 → 6 → 7, y el resto si sobra tiempo.

---

## 1. Bell-LaPadula y Biba (tipo 1) 🔴

Teoría completa en [Clase 6](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md#4.%20Modelos%20formales%20de%20seguridad).

### Receta

1. Escribí cada etiqueta como $(L, K)$: nivel y conjunto de categorías.
2. **Dominancia:** $A \succeq B \iff L_A \ge L_B \;\land\; K_A \supseteq K_B$. Si no se cumple en ningún sentido, son **incomparables**: no se puede ni leer ni escribir.
3. Aplicá la tabla del modelo, y **además** exigí el permiso discrecional (DAC). La política mandatoria nunca alcanza sola.

| Modelo | Protege | Leer si… | Escribir si… | Frase |
|---|---|---|---|---|
| Bell-LaPadula | Confidencialidad | $s \succeq o$ | $o \succeq s$ | *No read up, no write down* |
| Biba estricto | Integridad | $o \succeq s$ | $s \succeq o$ | *No read down, no write up* |
| Biba *low-water-mark* | Integridad | **Siempre**, pero el sujeto **baja** a $\text{glb}(s,o)$ | $s \succeq o$ | Leer basura te "ensucia" |

$\text{glb}$ (cota inferior) = nivel mínimo e **intersección** de categorías. Ejemplo: $\text{glb}((\text{PRI},\{\text{ADMIN},\text{ACAD}\}),(\text{PRI},\{\text{ADMIN}\})) = (\text{PRI},\{\text{ADMIN}\})$.

> [!warning] Low-water-mark no está en las diapositivas
> La clase 6 solo presenta Biba estricto. La guía 6 pide *low-water-mark* (sale de Bishop, cap. 6). Ojo: lo que baja es el nivel **del sujeto**, y el cambio es permanente para el resto de la secuencia.

### Ejercicios de la guía 6 resueltos

**Ej 1 (BLP, niveles sin categorías).** AS > S > C > NC.

| Pregunta | Respuesta | Por qué |
|---|---|---|
| Tamara (AS) lee legajos (AS) / correos (S) | Sí / Sí | Lee igual o abajo, con permiso DAC |
| Simón (S) lee legajos (AS) | No | Sería leer hacia arriba |
| Simón escribe legajos | Sí, si tiene permiso DAC | Escribir hacia arriba está permitido |
| Clara (C) lee correos (S) | No | Aunque tenga el permiso DAC, el MAC lo prohíbe |
| Vladimir (NC) lee guía (NC) | Sí, si tiene permiso DAC | Mismo nivel |

**Ej 2 (BLP con categorías).**

| Caso | Sujeto | Objeto | ¿Quién domina? | Acceso |
|---|---|---|---|---|
| a | (TS,{A,C}) | (S,{B,C}) | Nadie: falta B | Ninguno |
| b | (C,{C}) | (C,{B}) | Nadie | Ninguno |
| c | (S,{C}) | (C,{C}) | Sujeto | Leer |
| d | (TS,{A,C}) | (C,{A}) | Sujeto | Leer |
| e | (U,{}) | (C,{B}) | Objeto | Escribir (*write up*) |

> [!tip] Trampa típica
> En (a), TS > S **no compensa** que falte la categoría B.

**Ej 3 (Alice S, Bob C, cada uno opera a su nivel máximo).** Lo que escribe alguien queda con **su** nivel.

| Operación | ¿Permitida? |
|---|---|
| a. Alice lee lo que escribió Bob (C) | Sí: lee hacia abajo |
| b. Bob lee lo que escribió Alice (S) | **No** |
| c. Bob le envía a Alice un documento suyo | Sí: Alice lo lee (C ≤ S) y Bob puede escribir hacia arriba |
| d. Alice le envía a Bob un documento suyo | **No**: Alice no puede escribir hacia abajo |
| e. Alice lee un documento "secreto" | Sí |
| f. Bob lee algo desclasificado y se lo envía a Alice | Sí |

**Ej 4 (Biba).** Etiquetas: s1 = (PRI,{ADMIN,ACAD}), s2 = (PRI,{ADMIN}), s3 = (PUB,{}); o1 = (PRI,{ADMIN}), o2 = (PUB,{}).

A) Reticulado: (PRI,{ADMIN,ACAD}) arriba; debajo (PRI,{ADMIN}), (PRI,{ACAD}) y (PUB,{ADMIN,ACAD}); luego (PRI,{}), (PUB,{ADMIN}), (PUB,{ACAD}); abajo (PUB,{}). Son 2 niveles × 4 subconjuntos = 8 etiquetas.

B y C) Se verificó acción por acción y coincide con la solución oficial:

| # | Acción | Low-water-mark | Biba estricto |
|---|---|---|---|
| 1 | s1 lee o1 | ✓, s1 baja a (PRI,{ADMIN}) | ✗ (o1 no domina a s1) |
| 2 | s1 escribe o1 | ✓ | ✓ |
| 3 | s1 lee o2 | ✓, s1 baja a (PUB,{}) | ✗ |
| 4 | s1 escribe o1 | ✗ (s1 ya es PUB) | ✓ |
| 5 | s1 lee o1 | ✓ (sigue PUB) | ✗ |
| 6 | s2 lee o2 | ✓, s2 baja a (PUB,{}) | ✗ |
| 7 | s2 escribe o1 | ✗ | ✓ |
| 8 | s2 lee o1 | ✓ | ✓ |
| 9 | s3 lee o1 | ✓ | ✓ (lee hacia arriba) |
| 10 | s3 escribe o1 | ✗ | ✗ |

**Ej 5.** Si BLP y Biba usan **las mismas etiquetas**, BLP pide $s\succeq o$ para leer y Biba pide $o\succeq s$. Las dos juntas solo se cumplen con **etiquetas iguales**, y lo mismo pasa al escribir. Resultado: aislamiento, no se comparte nada entre niveles.

---

## 2. Matriz de accesos, ACL y permisos Unix (tipo 2) 🔴

### Receta

- **Matriz:** filas = sujetos, columnas = objetos.
- **ACL** = una **columna** de la matriz: `ACL(obj) = {(sujeto, derechos), …}`.
- **Capacidades** = una **fila** de la matriz (lo que tiene cada sujeto).
- Para revocar todo a un usuario con ACL, hay que recorrer **todas** las ACL y borrar sus entradas. Con capacidades, alcanza con borrar su fila.
- **Unix `-rwxr-x---`:** dueño | grupo | otros. Se usa **la primera clase que aplica, y no se suma**:
  1. ¿Sos el dueño? Usás los bits del dueño.
  2. ¿Sos del grupo? Usás los bits del grupo, **aunque "otros" tenga más**.
  3. Si no, usás los bits de otros.
- root ignora los bits (en la matriz se pone rwx).
- En directorios: `r` = listar, `w` = crear o borrar entradas, `x` = atravesar.

### Ejercicios de la guía 6

**Ej 9.** `ACL(x) = {(Alice, rw), (Bob, r)}` · `ACL(y) = {(Alice, r), (Bob, rw)}` · `ACL(z) = {(Alice, x)}`. Para revocar todo a Alice, se borra su entrada de cada ACL.

**Ej 10.** Las cuentas son dick, jane, sally y root (la guía escribe "jaen" y "rally"). El grupo admin = {root, jane}.

| | file1 `-rwxr-xr--` dick:admin | file2 `-rw-rw----` root:admin | file3 `-rwxrwxr-x` jane:jane |
|---|---|---|---|
| dick | rwxo | – | rx |
| jane | rx | rw | rwxo |
| sally | r | – | rx |
| root | rwx | rwxo | rwx |

- a) Solo root pudo asignar el grupo admin a file1.
- b) `chmod o-rwx file1` le saca todo a "otros" (sally queda sin acceso). Dueño y grupo no cambian.
- c) `chmod a+r file1` agrega lectura a todos.

> [!bug] Solución oficial, ej 10 a y c
> - (a) dice "sólo el usuario root puede cambiar el grupo de un archivo". Es una generalización falsa: en Unix el **dueño** puede hacer `chgrp` hacia un grupo **al que pertenece**. Acá la respuesta "root" es correcta solo porque dick **no** está en admin.
> - (c) Sobre el file1 original, `a+r` **no cambia nada**, porque los tres ya tenían `r`. Solo tiene efecto si antes se ejecutó (b).

**Ej 11.** Alice y hm están en infsec; bob está en hack. Se verificó la matriz oficial contra el listado:

| | `.` rwxrwxrwx | `..` r-xr-xr-x root | docs rwxr-xr-x | group rwxrwxr-x | HOWTO rw----r-- | private rwx------ | private.tar rw-rw-rw- |
|---|---|---|---|---|---|---|---|
| hm | rwxo | rx | rwxo | rwxo | rwo | rwxo | rwo |
| alice | rwx | rx | rx | rwx | **–** | – | rw |
| bob | rwx | rx | rx | rx | r | – | rw |

- **HOWTO:** Alice **no** puede leerlo aunque Bob (otros) sí. Al ser del grupo infsec, le tocan los bits de grupo (`---`), y "otros" ya no se mira. Es la trampa del ejercicio.
- **3)** `private.tar` es legible por todos. Alice lo extrae en `.` o en `group`, donde tiene `w` y `x`, y ve el contenido sin entrar nunca a `private/`. La protección del directorio no sirve si la copia empaquetada queda abierta.

**Ej 12.** Bob es ingeniero **y** administrador.

| | Diseños | Financieros | Configuración |
|---|---|---|---|
| Alice | rw | – | – |
| Bob | rw | – | rw |
| Carol | – | rw | – |
| Dave | – | – | rw |
| Ellen (CEO) | r | r | – |

ACL por roles: `diseños = {(ing, rw), (CEO, r)}`, `financieros = {(finanzas, rw), (CEO, r)}`, `config = {(admin, rw)}`. Para la emergencia (c), hay que darle a Ellen los derechos de **tomar posesión (own)** y **delegar (grant)**, o una segunda cuenta de emergencia.

---

## 3. Canales encubiertos (tipo 3) 🔴

Teoría en [Clase 9](Clase%209%20-%20Criptograf%C3%ADa%20-%20Flujo%20de%20informaci%C3%B3n%20y%20malware.md#2.%20Canales%20encubiertos%20y%20canales%20laterales).

### Receta

| Pregunta | Si la respuesta es sí… |
|---|---|
| ¿El receptor **lee un atributo** del recurso compartido (existencia de un archivo, tamaño, lock, un campo de un paquete)? | **Storage** (espacial) |
| ¿El receptor **mide tiempo** o el **orden** en que se atienden los accesos? | **Timing** (temporal) |

- **Encubierto** = hay un emisor cómplice. **Lateral** = fuga involuntaria.
- Defensas: la ideal es el aislamiento total, que es imposible. En la práctica: confinamiento, VMs, sandboxes, y reducir el ancho de banda del canal metiendo ruido o fijando los tiempos.

### Guía 8, ej 1: transmitir k = "10" con archivos y errores

Reglas: q **no ve** los archivos de p, pero si intenta crear un archivo que ya existe, **recibe error**. Ese error es el bit. Es un canal **storage** (atributo: existencia del archivo). El protocolo usa tres archivos:

- `huhu`: lo maneja q y significa "estoy listo".
- `ready`: lo maneja p y significa "ya mandé".
- `hoho`: es el dato. Si existe, el bit es 1.

| Paso | Quién | Acción | Directorio después |
|---|---|---|---|
| i=1 (flags en 0) | q | crea `huhu`; prueba crear `ready` en bucle mientras **no** haya error | {huhu_q} |
| | p | ve `huhu`; como k[1]=1, crea `hoho`; crea `ready`; flag=1 | {huhu_q, hoho_p, ready_p} |
| | q | crear `ready` da **error**, sale del bucle; crear `hoho` da **error** → **rec[1]=1**; flag=1 | igual |
| i=2 (flags en 1) | q | borra `huhu`; prueba crear `ready` hasta que **no** dé error | {hoho_p, ready_p} |
| | p | ve que `huhu` desapareció; como k[2]=0, **borra** `hoho`; borra `ready`; flag=0 | {} |
| | q | crea `ready` sin error y lo borra; crear `hoho` **sin error** → **rec[2]=0**; borra `hoho` | {} |

q recibió "10", igual a k. ✓ (Traza propia: la guía 8 no tiene solución.)

### Guía 8, ej 5 a 7 (respuestas propias)

| Situación | Tipo | Por qué |
|---|---|---|
| 1. Archivos `ready`/`done`/`1bit` con `create_file` | **Storage** | Se usa el atributo `file_existence` |
| 2. KVM/370, disco con SCAN y orden 139/161 | **Timing** según Bishop | Bishop define timing como "relación **temporal o de orden** entre accesos". Acá se lee el **orden** en que se atienden los pedidos |
| 3. Igual, pero con un timer | **Timing** | Se mide directamente cuánto tarda |
| 6. LOKI | **Storage** | Mete datos en el *payload* de ICMP echo (ping), un campo que nadie revisa. Se mitiga bloqueando o filtrando ICMP, o inspeccionando y normalizando el payload |
| 7. RAMBO | Más cerca de **timing** (es físico) | Malware en una PC aislada (air-gap) modula la actividad de la RAM. Las ondas de radio que emite se prenden y apagan en el tiempo (OOK) y un receptor SDR las capta. Se mitiga con zonas de exclusión, jaulas de Faraday, *jamming* o ruido en el bus de memoria |

> [!warning] Situación 2 es discutible
> Se puede argumentar *storage*, si se piensa que se lee la "posición del cabezal". Pero la definición de la cátedra ("relación temporal entre los accesos") y la de Bishop ("temporal u **orden**") lo ponen como **timing**. En el parcial, justificá con la definición.

---

## 4. Flujo de información con entropía (tipo 4) 🔴

### Fórmulas

$$H(x)=-\sum_i p(x_i)\log_2 p(x_i)\qquad H(x\mid y)=-\sum_j p(y_j)\sum_i p(x_i\mid y_j)\log_2 p(x_i\mid y_j)$$

Criterio de la cátedra: hay flujo de $x$ a $y$ si $H(x_s\mid y_t) < H(x_s)$, es decir si conocer $y$ al final **reduce** la incertidumbre sobre $x$ al inicio. Los bits que fluyen son $H(x_s) - H(x_s\mid y_t)$.

### Receta

1. Armá la tabla de **todos los casos** de entrada con su probabilidad, y calculá el valor final $y'$ en cada uno.
2. Calculá $P(y'=j)$ y $P(x=i\mid y'=j)=\frac{P(x=i,\,y'=j)}{P(y'=j)}$.
3. Para cada valor de $y'$, la entropía de lo que queda de $x$, ponderada por $P(y'=j)$.
4. Atajo: $H(\tfrac23,\tfrac13)=0{,}9183$; $H(\tfrac12,\tfrac12)=1$; un valor seguro aporta $0$.

> [!bug] Diapositiva de la práctica (clase de flujo)
> Dice: "Recordar: entropía máxima es 1/n". Está mal. La entropía máxima de una variable con $n$ valores es **$\log_2 n$** y se alcanza cuando son equiprobables. Ejemplo: un dado tiene $H=\log_2 6=2{,}585$ bits, que es el mismo número que usa esa diapositiva. El ejemplo del dado azul y la suma da $H(X\mid Y)=1{,}8955$ bits (verificado ✓).

### Ejemplo de la teórica: `y = x + z` (slides clase 9)

$x$ uniforme en $\{0..7\}$ → $H(x)=3$. $z$: $p(1)=0{,}5$, $p(2)=p(3)=0{,}25$. Conociendo $y$, $x \in \{y-1,\,y-2,\,y-3\}$ con las probabilidades de $z$, así que la slide da $H(x\mid y)=H(z)=1{,}5$ bits $<3$: **hay flujo**. Valor exacto promediando los bordes: $1{,}27$ bits (verificado con script). Los otros dos ejemplos de la slide: `if (x==0) y=1 else y=0` y `while (x==0) {}` dan $H(x\mid y)=0$ (flujo total sin asignación). Detalle en la [Clase 9](Clase%209%20-%20Criptograf%C3%ADa%20-%20Flujo%20de%20informaci%C3%B3n%20y%20malware.md) §3.

### Ejercicios de la guía 8 (respuestas propias, verificadas con un script)

**Ej 2: `flowinfo`.** Si x=0, entonces z=1 y y queda en 0. Si x=1, entonces z=0 y y=1. O sea **y' = x**: hay **flujo implícito total** (1 bit), aunque nunca se asigna x a y. $H(x\mid y')=0$.

**Ej 3: `if (x==1 && y==1) z=1`**, con x e y equiprobables y z=0 al inicio.

- a) $H(x)=H(y)=1$ bit.
- b) $z'=1$ solo si x=y=1, así que $P(z'=1)=\tfrac14$ y $P(z'=0)=\tfrac34$.

| | $z'=0$ | $z'=1$ |
|---|---|---|
| $P(x=0\mid z')$ | 2/3 | 0 |
| $P(x=1\mid z')$ | 1/3 | 1 |

(Para y es igual, por simetría.)

- c) $H(x\mid z')=\tfrac34\cdot H(\tfrac23,\tfrac13)+\tfrac14\cdot 0=\tfrac34\cdot0{,}9183=\mathbf{0{,}689}$ bits, y lo mismo para $H(y\mid z')$. Como 0,689 < 1, **hay flujo** de 0,311 bits desde cada variable.

**Ej 4: `if (x>1) y=1`**, con $P(x)=(0{,}5;\ 0{,}25;\ 0{,}25)$.

- a) $H(x)=0{,}5\cdot1+0{,}25\cdot2+0{,}25\cdot2=\mathbf{1{,}5}$ bits.
- b) $y'=1 \iff x=2$, con probabilidad 0,25. Si $y'=0$, x vale 0 o 1 con probabilidades 2/3 y 1/3. Entonces $H(x\mid y')=0{,}75\cdot0{,}9183=\mathbf{0{,}689}$ bits, y fluyen 0,811 bits.

> [!bug] Enunciado del ej 4
> Dice "inicialmente **x** vale 0". Debe ser **y**: x tiene la distribución dada. Con y=0 al inicio salen las cuentas de arriba.

---

## 5. Clark-Wilson (tipo 5) 🟠

| Elemento | Qué es | Ejemplo en una BD (G6 ej 8) |
|---|---|---|
| UDI | Dato sin garantías (entrada) | Lo que llega de afuera y todavía no se cargó |
| CDI | Dato con restricciones de integridad | Lo que ya está en la BD |
| TP | Única forma de modificar un CDI | `INSERT`, `UPDATE` de procedimientos certificados |
| IVP | Verifica que los CDI sean válidos | Chequeo de precondiciones, *triggers*, constraints |

Las reglas (de Bishop; las diapositivas no las enumeran) se dividen en **C** (certificación, la hace un humano) y **E** (*enforcement*, la hace el sistema):

| Regla | Qué dice |
|---|---|
| C1 | Los IVP aseguran que todos los CDI estén en estado válido |
| C2 | Cada TP certificado lleva CDI válidos a CDI válidos |
| E1 | Solo los TP certificados para un CDI pueden manipularlo |
| E2 | El sistema guarda las ternas (usuario, TP, {CDI}) |
| C3 | Esas ternas respetan la **separación de funciones** |
| E3 | El sistema **autentica** a cada usuario que ejecuta un TP |
| C4 | Cada TP escribe en un log *append-only* (que es un CDI) |
| C5 | Un TP que recibe un UDI lo convierte en CDI válido o lo rechaza |
| E4 | Solo el certificador cambia las ternas de un TP, y **no puede ejecutarlo** |

**G6 ej 6 (solución oficial):**

| Objetivo | Reglas |
|---|---|
| a) Modificar de forma segura | C1, C2, C5, E1, E4 |
| b) Controlar el acceso | C3, E2, E3 |
| c) Seguir los cambios | C4 |
| d) Responsabilidad (*accountability*) | E3 |

**G6 ej 7.** Biba solo evita que **no autorizados** modifiquen. Clark-Wilson cubre los tres objetivos: no autorizados (E1/E2), modificaciones incorrectas de autorizados (TP certificados + separación de funciones) y coherencia interna y externa (IVP).

**G6 ej 8 d.** `WITH GRANT OPTION` deja que cualquier usuario re-delegue sus permisos. Eso viola la separación de funciones (**C3**) y también **E4**, porque las ternas dejan de estar bajo control exclusivo del certificador. La solución oficial menciona solo C3.

---

## 6. Principios de diseño (tipo 6) 🟠

Teoría en [Clase 8](Clase%208%20-%20Criptograf%C3%ADa%20-%20Principios%20de%20dise%C3%B1o%20y%20vulnerabilidades.md#2.%20Los%20principios%20de%20Saltzer%20%26%20Schroeder). Saltzer & Schroeder, 8 principios:

| Principio | Pista para reconocerlo en un enunciado |
|---|---|
| Mínimo privilegio | Pide **más permisos de los que necesita** |
| Valores por defecto seguros (*fail-safe*) | Si algo falla o no está configurado, ¿queda **denegado**? |
| Mecanismos simples | Complejidad innecesaria |
| **Mediación completa** | **No se chequea en cada acceso**: cachés de permisos, URL directa, IDOR |
| Diseño abierto | La seguridad depende de que el diseño sea **secreto** |
| Separación de privilegios | **Una sola llave o contraseña** abre todo, sin doble control |
| Mecanismos exclusivos (*least common mechanism*) | Recursos compartidos = canal entre usuarios |
| Aceptación psicológica | Al usuario le resulta **molesto o difícil**, y lo esquiva |

**G8, principios, ej 1 (respuestas propias):** 1 → **b** (aceptación psicológica: anotan la contraseña). 2 → **c** (mínimo privilegio: la linterna pide GPS y contactos). 3 → **b** (separación de privilegios: una sola contraseña). 4 → **d** (aceptación psicológica: se le carga al usuario una verificación difícil). 5 → **a** (mediación completa: cada acceso al valor pasa por dos controles).

> [!warning] Ítem 5
> Lo que describe es "defensa en profundidad", que no está entre las opciones. Elegí **a** como la más cercana. Si en el parcial aparece "separación de privilegios" o "defensa en profundidad", esa es mejor.

**G8, principios, ej 2 (`Reclamo.aspx?ID=12345` sin login):** **Mediación completa**. El acceso al reclamo no se vuelve a verificar, y basta con cambiar el ID (IDOR, *Insecure Direct Object Reference*). También falla *fail-safe defaults*, porque sin sesión debería denegar.

---

## 7. Contraseñas: Anderson y salt (tipo 7) 🟠

Teoría en [Clase 7](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md#8.%20F%C3%B3rmula%20de%20Anderson%20y%20ejercicios).

$$P=\frac{T\cdot G}{N},\qquad N=q^{d},\qquad \text{si } P\ge1 \Rightarrow 100\,\%$$

Un año son $T=31.536.000$ s.

**G7 ej 2** (8 caracteres, $G=16.000$/s, 1 año, así que $T\cdot G=5{,}0458\cdot10^{11}$):

| Caso | $N$ | $P$ |
|---|---|---|
| a) dígitos | $10^8$ | 5045,76 → **100 %** |
| b) A–Z + 0–9 | $36^8=2{,}8211\cdot10^{12}$ | **17,9 %** |
| c) b + 10 bits de salt | $36^8\cdot2^{10}=2{,}8888\cdot10^{15}$ | **0,0175 %** |
| c) a + 10 bits de salt | $10^8\cdot2^{10}=1{,}024\cdot10^{11}$ | 4,93 → sigue **100 %** |

> [!bug] Solución oficial, G7 ej 2 c
> - Escribe $(26+10)^8\cdot2^{10}=208827064576\cdot1024$. Pero 208.827.064.576 es $26^8$, no $36^8$. Lo correcto es $36^8\cdot2^{10}\approx2{,}89\cdot10^{15}$.
> - En la fórmula pone "15265 pass/seg". Debería ser $16000/1024=15{,}625$. El resultado final (0,017 %) sí está bien.
> - La solución no calcula el caso (a) con salt, que sigue dando 100 %.

> [!warning] Supuesto del salt
> La cuenta de la cátedra asume que el atacante **no conoce** el salt. En la práctica el salt se guarda junto al hash. Lo que realmente logra es inutilizar las tablas precalculadas (hash y *rainbow tables*) y obligar a atacar a cada usuario por separado. **No** hace más lenta la fuerza bruta contra **una** cuenta. Para eso están PBKDF2, bcrypt o Argon2 (muchas iteraciones).

---

## 8. Autenticación conceptual (tipo 8) 🟡

**G7 ej 1: componentes con huella dactilar (solución oficial).**

| Componente | Huella |
|---|---|
| A, info de autenticación | La huella que se presenta |
| C, info complementaria | El *template* guardado |
| F, complementación | Lo que genera el template a partir de la huella |
| L, autenticación | Compara huella y template y devuelve V/F |
| S, selección | Enrolamiento: alta y cambio de huellas |

Falsa aceptación: template clonado, canal escáner–base alterado, templates parecidos, dedo de silicona. Falso rechazo: escáner sucio, imagen dañada, dedo lastimado o huellas gastadas. ¿Robo de identidad? Sí: si roban el template, **no se puede "cambiar" la huella** como una contraseña. Mitigación: cifrar los templates y los canales, y guardar el template en una smartcard.

**G7 ej 3: multifactor vs multicanal.** Factores: algo que **sabés**, algo que **tenés**, algo que **sos** (más contexto). Multifactor = factores de **tipos distintos**. Multicanal = un factor viaja por **otro canal**.

| Caso | ¿Multifactor? | ¿Multicanal? |
|---|---|---|
| a) password + fecha de nacimiento | No (sabe + sabe) | No |
| b) password + PIN por SMS | Sí (sabe + tiene) | Sí |
| c) password + iris | Sí (sabe + es) | Solo si el iris se captura por otro dispositivo o canal |
| d) huella + iris | No (es + es) | – |

> [!bug] Solución oficial, G7 ej 3 c
> La solución responde otro enunciado: "número de tarjeta de débito y luego iris". La guía dice "**password** y luego iris". Con password, sigue siendo multifactor (sabe + es). Que sea multicanal no sale del enunciado.

**G7 ej 5: password manager (LastPass para Android).** Guarda todas las contraseñas cifradas bajo una sola contraseña maestra. Según el tweet, la app permitía reemplazar la contraseña maestra por un **PIN de 4 a 14 dígitos** (desde $10^4$ combinaciones, trivial por fuerza bruta). Peor todavía: la clave que cifra la contraseña maestra y el PIN estaba **hardcodeada en el código fuente**. Quien tenga el archivo de preferencias (acceso al dispositivo) y descompile la app descifra la maestra y con ella todas las contraseñas. Viola **diseño abierto** (la seguridad dependía de un secreto en el código).

---

## 9. Shamir (tipo 9) 🟡

Esquema $(k,n)$: el secreto es $S=f(0)$ de un polinomio de grado $k-1$ módulo $p$. Con $k$ puntos se interpola; con menos no se sabe nada.

**G6 ej 14** (k=2, o sea una recta, mod 11). Puntos: A(1,4), B(3,7), C(5,1), D(7,2). Se busca la recta por cada par:

| Par | Pendiente | $f(0)$ |
|---|---|---|
| A,B · A,D · B,D | 7 | **8** |
| A,C | 2 | 2 |
| B,C | 8 | 5 |
| C,D | 6 | 4 |

A, B y D están sobre $f(x)=8+7x \bmod 11$. Comprobación: f(1)=15≡4, f(3)=29≡7, f(7)=57≡2. El agente extranjero es **C (5,1)** y el **mensaje es 8**.

> [!bug] Solución oficial, G6 ej 14
> Solo identifica al agente (5,1). **No da el mensaje**, que es **S = 8** (verificado con script).

**G6 ej 15.** Esquema $(30,10)$: general 10 partes, cada coronel 5, cada suboficial 2. Comprobación: general = 10 ✓; 2 coroneles = 10 ✓; 5 suboficiales = 10 ✓; 1 coronel + 3 suboficiales = 11 ✓. Combinaciones que no deben alcanzar: 1 coronel + 2 suboficiales = 9 ✗, 4 suboficiales = 8 ✗. Funciona.

---

## 10. RBAC jerárquico (tipo 10) 🟡

Los permisos se **heredan hacia arriba**: un rol superior tiene todo lo de sus subordinados.

Jerarquía de G6 ej 13:

- Cirujano pediátrico > {Cirujano, Pediatra}
- Cirujano > Doctor
- Pediatra > Doctor
- Doctor > Staff médico
- Enf. pediátrica > Enfermera > Staff médico

Respuestas:

- a) Sí: el cirujano pediátrico hereda "asistir cirugías" de Cirujano.
- b) Sí: Pediatra hereda de Doctor.
- c) Se le da el permiso a **Doctor**, el rol **más bajo** que los cubre a todos (Staff médico no lo recibe).
- d) Cambia más seguido la tabla **usuario → rol**.
- e) Con "Grant All" (criterio de la solución: el permiso tiene que estar explícito en cada rol), hay que cargarlo en Doctor, Cirujano, Pediatra y Cirujano pediátrico.

(En la solución oficial dice "los de **mejor** jerarquía" donde quiere decir "menor".)

---

## 11. OpenSSL (guía 5): lo conceptual que puede caer 🟢

| Concepto | Qué saber |
|---|---|
| `-k` vs `-K` | `-k` = password, de la que se **derivan** clave e IV (con `-pbkdf2`). `-K`/`-iv` = clave e IV en **hexa** |
| Salt | Con salt (lo default), la misma password cifra distinto cada vez. La salida empieza con `Salted__` + 8 bytes de salt. `-nosalt` la vuelve determinística |
| Tamaño de clave | AES-128 = **16 bytes** = 32 dígitos hexa |
| ECB vs CBC | ECB: bloques de texto iguales dan bloques cifrados iguales (se ven patrones). CBC: no, gracias al encadenamiento y al IV |
| Clave privada vs pública | El PEM privado es más grande porque guarda n, e, d, p, q, dP, dQ, qInv. El público solo tiene n y e |
| Cifrar con pública | Cualquiera con tu pública te puede escribir, y **cualquiera** puede hacerse pasar por otro: cifrar no autentica |
| "Cifrar" con privada (`-sign`) | Se verifica con tu pública: da autenticidad, integridad y no repudio, **sin** confidencialidad |
| Firma | `dgst -sha256 -sign priv.pem` = hash + firma en un paso. Cambiar 1 byte hace fallar la verificación |

Ejercicios verificados corriendo OpenSSL 3:

- **Ej 3:** `openssl enc -d -aes-128-cbc -a -nosalt -pbkdf2 -k margarita` → **"ya tenemos la tercera"**. Sin `-pbkdf2` (derivación vieja con MD5) da *bad decrypt*: hay que usarlo, como dice la nota al pie.
- **Ej 4:** con `-K 1234A -iv AAFF` en CBC → **"por ahora es fácil Criptografia"**.
  - a) La clave de AES-128 tiene 16 bytes.
  - b) OpenSSL completa con ceros a la derecha: la clave real es **`1234A000000000000000000000000000`** y el IV, **`AAFF0000000000000000000000000000`**.
- **Ej 2 d:** "buen dia" mide 8 bytes, así que cada bloque de 16 es "buen diabuen dia". En ECB salen **dos bloques cifrados idénticos** (más uno de padding). En CBC salen distintos.

---

## 12. Erratas encontradas (resumen)

| Dónde | Error | Correcto |
|---|---|---|
| Diapositiva práctica de flujo | "entropía máxima es 1/n" | $\log_2 n$ |
| G7 sol. ej 2 c | $(26+10)^8=208827064576$ y "15265 pass/s" | $36^8=2{,}82\cdot10^{12}$ y 15,625 pass/s |
| G7 sol. ej 3 c | Responde "tarjeta + iris" | El enunciado es "password + iris" |
| G6 sol. ej 10 a | "Solo root puede cambiar el grupo" | El dueño puede, hacia grupos a los que pertenece |
| G6 sol. ej 10 c | Presenta `a+r` como cambio | Sobre el original no cambia nada |
| G6 sol. ej 14 | Falta el mensaje | S = 8 |
| G6 sol. ej 13 c | "mejor jerarquía" | Menor jerarquía (Doctor) |
| G8 ej 4 | "inicialmente x vale 0" | y vale 0 |
| G6 ej 10 | "jaen", "rally" | jane, sally |
| Slides clase 9 | Windows "User Mode Scheduling" como equivalente de namespaces | UMS planifica hilos; el equivalente son Server Silos / AppContainers (Job Objects ≈ cgroups sí está bien) |
| Slides clase 9 | Última etapa del ataque titulada "Mantener la persistencia" | Es "Completar la misión" (exfiltrar o cifrar) |
| Slides clase 10 | Defensa en profundidad protege "confidencialidad, integridad y **accesibilidad**" | **Disponibilidad** |
| Slides clase 10 | "CWSS: Cloud **Workflow** Protection Platform" | **CWPP: Cloud Workload Protection Platform** |
| Slides clase 9, 10b | Bishop caps. 16-17 y 23 | Numeración de la 1ª ed.; en la 2ª: 17-18 (flujo, confinamiento), 23 (malware), 24 (vulnerabilidades) |

---

## Pendiente

- Guía 9 (vulnerabilidades, 02/11) y guía 10 (seguridad en la empresa, 09/11): cuando salgan, agregarlas al Pareto. La práctica de 2026-1C sobre CWE Top 25 (`practicas/Clase 9.pdf`) anticipa la guía 9.
- Clase 11 (protección de datos, 05/11). ~~Clase 10~~: hecha el 30/10.

Fuentes: guías 5–8 y sus soluciones en `_Material/criptografia_&_seguridad/guias/`, prácticas en `practicas/`, `Cronograma.pdf`. Investigación de los ej 6–7 de la guía 8: [Phrack 49 — Project LOKI](https://phrack.org/issues/49/project-loki-icmp-tunneling), [SecurityWeek — RAMBO](https://www.securityweek.com/new-rambo-attack-allows-air-gapped-data-theft-via-ram-radio-signals/).

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Cripto - Resumen Primer Parcial](Cripto%20-%20Resumen%20Primer%20Parcial.md) — el resumen anterior; este retoma desde el 24/09
- [Clase 6 - Políticas y control de acceso](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md) — teoría de BLP, Biba, Clark-Wilson, ACL y RBAC (secciones 1, 2, 5 y 10)
- [Clase 7 - Autenticación](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md) — componentes A/C/F/L/S, Anderson y salt (secciones 7 y 8)
- [Clase 8 - Principios de diseño y vulnerabilidades](Clase%208%20-%20Criptograf%C3%ADa%20-%20Principios%20de%20dise%C3%B1o%20y%20vulnerabilidades.md) — los 8 principios de Saltzer & Schroeder (sección 6)
- [Clase 9 - Flujo de información y malware](Clase%209%20-%20Criptograf%C3%ADa%20-%20Flujo%20de%20informaci%C3%B3n%20y%20malware.md) — entropía y canales encubiertos (secciones 3 y 4)
- [Clase 10 - Seguridad en la empresa y pentesting](Clase%2010%20-%20Criptograf%C3%ADa%20-%20Seguridad%20en%20la%20empresa%20y%20pentesting.md) — zero trust, DevSecOps, PAM, tipos de pentest y metodología de hipótesis de falla

<!-- notas-relacionadas:fin -->
