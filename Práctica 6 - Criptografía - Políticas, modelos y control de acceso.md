---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Práctica
Created: 2026-11-05
temas:
  - tríada CIA
  - políticas y mecanismos
  - DAC y MAC
  - modelos de seguridad
  - Bell-LaPadula
  - read down y write up
  - dominancia
  - Biba
  - Biba estricto
  - ring policy
  - low-watermark
  - Clark-Wilson
  - CDI, UDI, TP e IVP
  - reglas de certificación y aplicación
  - matriz de accesos
  - ACL
  - capability lists
  - conflictos en ACL
  - override y augment
  - delegación y revocación
  - RBAC
  - ABAC
  - permisos Unix
  - RBAC jerárquico
  - low-water-mark
  - elección de modelo
---
# Práctica 6 - Políticas, modelos y control de acceso

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Fuente
> Práctica del **5/10/2026** (PDF, 23 diapositivas (archivado en `Pasados/A4C1/Criptografia_y_Seguridad/practicas/Clase 6.pdf`)), en dos partes: modelos de seguridad y control de acceso. Nota armada el 5/11/2026 solo con las diapositivas. La teoría está en la [Clase 6 - Políticas y control de acceso](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md); abajo están resueltos los ejercicios de la Guía 6.

## Resumen

La seguridad informática preserva la **tríada CIA**. Una **política** dice qué acciones están permitidas; un **mecanismo** la hace cumplir (prevenir, detectar, recuperar). Un **modelo** es la definición formal de una política: Bell-LaPadula para confidencialidad, Biba y Clark-Wilson para integridad. La segunda parte ve cómo se implementa el control de acceso: matriz, ACL, capabilities, RBAC y ABAC.

## Conceptos base

| | |
|---|---|
| **Confidencialidad** | Guardar la información en secreto (acceso solo a autorizados) |
| **Integridad** | Confiabilidad: integridad de los **datos** y del **origen** |
| **Disponibilidad** | Poder usar la información |
| **Política** | Qué acciones son seguras (permitidas) e inseguras (prohibidas) |
| **Mecanismo** | Procedimiento, herramienta o método para que se cumpla la política |

| DAC (discrecional) | MAC (mandatorio) |
|---|---|
| Basado en **identidad** | Basado en **reglas** |
| Las políticas se definen para el **usuario**; a discreción del dueño del objeto o de un administrador | Las define el **sistema**; obligatorio para todos los accesos |

> [!warning] MAC de control de acceso ≠ MAC criptográfico
> Acá MAC es *Mandatory Access Control*, no *Message Authentication Code* de la [Práctica 4](Pr%C3%A1ctica%204%20-%20Criptograf%C3%ADa%20-%20MACs%2C%20hash%20y%20cifrado%20autenticado.md).

## Bell-LaPadula (confidencialidad)

**Objetivo:** prevenir el acceso no autorizado a la información; las modificaciones no autorizadas son secundarias. Combina acceso mandatorio y discrecional.

**Elementos:** sujetos, objetos, modos de acceso (read, write…), clasificaciones (TS > S > C > U) y **niveles de seguridad** = clasificación × conjunto de categorías. Ej.: (Top Secret, {OTAN, MERCOSUR}), (Confidencial, {MERCOSUR}).

**Dominancia:** $(L, C)$ **dom** $(L', C')$ si y solo si $L' \le L$ y $C' \subseteq C$.

| Regla | Condición | Sentido |
|---|---|---|
| **Seguridad simple** (*no read up*) | $s$ lee $o$ sii $L(s)$ dom $L(o)$ y tiene permiso discrecional | **Read down** |
| **Propiedad \*** (*no write down*) | $s$ escribe $o$ sii $L(o)$ dom $L(s)$ y tiene permiso discrecional | **Write up** |

La información solo **sube**: nadie puede pasar algo secreto a un nivel más bajo.

**Ejemplo:** $s$ = (S, {OTAN}), $o_1$ = (C, {OTAN}), $o_2$ = (TS, {OTAN, MERCOSUR}), $o_3$ = (C, {MERCOSUR}).
- $o_1$: $s$ dom $o_1$ → puede **leer**, no escribir.
- $o_2$: $o_2$ dom $s$ → puede **escribir**, no leer.
- $o_3$: no son comparables ({OTAN} y {MERCOSUR} no se contienen) → **ni leer ni escribir**.

## Biba (integridad)

**Objetivo:** preservar los datos y su integridad. Es el **dual** de Bell-LaPadula: niveles de integridad $i(\cdot)$, a mayor nivel, más confianza. La información solo **baja** (lo poco confiable no contamina lo confiable).

**Escritura (en las tres variantes) — write down:** $s$ modifica $o$ sii $i(s) \ge i(o)$.

| Variante | Lectura |
|---|---|
| **Biba estricto** | **Read up**: $s$ lee $o$ sii $i(o) \ge i(s)$ |
| **Ring policy** | Cualquier $s$ lee cualquier $o$ |
| **Low-watermark** | Si $s$ lee $o$, baja: $i(s) := \min(i(s), i(o))$ |

## Clark-Wilson (integridad comercial)

**Objetivo:** integridad en entornos **comerciales** (transacciones bien formadas y separación de tareas).

- **CDI** (*Constrained Data Items*): datos restringidos. **UDI** (*Unconstrained*): no restringidos.
- **TP** (*Transformation Procedure*): lleva los datos de un estado válido a otro válido.
- **IVP** (*Integrity Verification Procedure*): verifica que los CDI estén en estado válido.
- Un usuario **no puede modificar un CDI directamente**: tiene que usar un TP. Sí puede acceder a UDI sin TP.

**Reglas de certificación (CR)** — monitoreo de integridad, discrecionales, las aplica el **administrador**:

| | |
|---|---|
| C1 (certificación) | Los IVP aseguran que los CDI están en estado válido |
| C2 (validez) | Un TP lleva un estado válido a otro válido: relaciones (TP, {CDI…}) |
| C3 (separación de tareas) | Las relaciones certificadas la cumplen |
| C4 (journal) | Los TP guardan en un CDI-bitácora lo necesario para reconstruir la operación |
| C5 (validación de UDI) | Un TP que toma un UDI lo convierte en CDI válido o lo rechaza |

**Reglas de aplicación (ER)** — preservación de integridad, mandatorias, las aplica el **sistema**:

| | |
|---|---|
| E1 | El sistema mantiene la lista de relaciones certificadas: TP$_f$ opera sobre CDI$_o$ ⇔ $(f, o) \in C$ |
| E2 | Lista de relaciones permitidas (usuario, TP, {CDI…}) |
| E3 | El sistema autentica a quien intenta ejecutar un TP |
| E4 | Las autorizaciones solo las cambia el administrador (y quien certifica un TP no puede ejecutarlo) |

### ¿Qué sistemas usan cada modelo?

La diapositiva responde: Bell-LaPadula → sistemas médicos; Biba → fiscal, judicial, prensa; Clark-Wilson → sistemas operativos como Unix.

> [!bug] Clark-Wilson no es el modelo de Unix
> El paper original de Clark y Wilson (*A Comparison of Commercial and Military Computer Security Policies*, 1987, la lectura recomendada) lo plantea para sistemas **comerciales** como contabilidad y banca. Unix usa **DAC** (permisos `rwx` por dueño, grupo y otros). Bell-LaPadula nació para sistemas **militares/gubernamentales**; aplicarlo a historias clínicas es razonable porque el objetivo es confidencialidad. Si toman esta pregunta, justificá la respuesta.

Lecturas: Bell76.pdf, Biba75.pdf, A_Comparison_of_commercial_and_military.pdf.

## Control de acceso (segunda parte)

Regula **quién** accede a **qué** y bajo **qué condiciones**.

**Matriz de accesos:** filas = sujetos, columnas = objetos, celdas = permisos. Se implementa por columnas (**ACL**) o por filas (**capability lists**) por escalabilidad, eficiencia, mantenimiento y almacenamiento.

### ACL

$ACL(o) = \{(s_i, p_i) \mid s_i \in S,\ p_i \subseteq R\}$ (una columna de la matriz).

- **Denegar por defecto:** si $s$ no está en $ACL(o)$, no tiene permiso.
- **Grupos:** $ACL(o) = \{(s_1, r), (G, rw), \dots\}$.
- **Comodines:** $(s_2, *)$.

**Conflictos** (varias entradas le dan permisos distintos a $s$). Ejemplo de la práctica: $ACL(o) = \{(G, rw), (s_1, w), (\{s_1, s_2\}, wx)\}$ con $s_1 \in G$:

| Regla | Qué hace | $s_1$ puede |
|---|---|---|
| Permitir si alguna entrada permite | Unión | **r, w, x** |
| **Grant all** (todas tienen que permitir) | Intersección: $rw \cap w \cap wx$ | **w** |
| **First match** | La primera entrada que aplica | **r, w** (la de $G$) |

**Derechos por defecto:** con $ACL(o) = \{(s_1, x), (*, r)\}$:

| Regla | $s_1$ puede |
|---|---|
| **Override / best match**: si hay entrada específica, se usa esa | **x** |
| **Augment**: se parte del default y se suman las explícitas | **r, x** |

### Privilegios, transferencia y revocación

- **Usuarios privilegiados:** root/administrador, y el **owner**, que puede cambiar la ACL de su objeto.
- **Transferencia:** el derecho pasa de $s_1$ a $s_2$; $s_1$ lo pierde.
- **Delegación:** $s_1$ le da derechos a $s_2$ sin perderlos.
- **Revocación:** el owner quita la entrada o derechos. Si hubo delegación, la revocación es **en cascada**.

### RBAC y ABAC

- **RBAC** (por roles): los roles se asignan a sujetos y los permisos a roles; admite **jerarquías** de roles.
- **ABAC** (por atributos): decide con atributos del sujeto (rol, edad…), del objeto (tipo, clasificación…), de la acción y del contexto (hora, ubicación…).

## Bell-LaPadula y Biba: receta y ejercicios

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

### Ejercicios de la guía 6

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

## Matriz, ACL y permisos Unix: receta y ejercicios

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

> [!warning] Dos matices
> - En (a), la respuesta es root solo porque dick **no** está en admin: en Unix el **dueño** puede hacer `chgrp` hacia un grupo **al que pertenece**.
> - En (c), sobre el file1 original `a+r` **no cambia nada**, porque los tres ya tenían `r`. Solo tiene efecto si antes se ejecutó (b).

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

## Clark-Wilson: reglas y ejercicios

| Elemento | Qué es | Ejemplo en una BD (Guía 6, ej 8) |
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

**Guía 6, ej 6:**

| Objetivo | Reglas |
|---|---|
| a) Modificar de forma segura | C1, C2, C5, E1, E4 |
| b) Controlar el acceso | C3, E2, E3 |
| c) Seguir los cambios | C4 |
| d) Responsabilidad (*accountability*) | E3 |

**Guía 6, ej 7.** Biba solo evita que **no autorizados** modifiquen. Clark-Wilson cubre los tres objetivos: no autorizados (E1/E2), modificaciones incorrectas de autorizados (TP certificados + separación de funciones) y coherencia interna y externa (IVP).

**Guía 6, ej 8 d.** `WITH GRANT OPTION` deja que cualquier usuario re-delegue sus permisos. Eso viola la separación de funciones (**C3**) y también **E4**, porque las ternas dejan de estar bajo control exclusivo del certificador.

## RBAC jerárquico

Los permisos se **heredan hacia arriba**: un rol superior tiene todo lo de sus subordinados.

Jerarquía de la Guía 6, ej 13:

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

## Elegir un modelo para un caso

1. **Qué protege el caso.** Ejércitos y secretos → **confidencialidad**. Contenido, pagos o sueldos → **integridad**. Disponibilidad casi nunca la resuelve un modelo de acceso.
2. **Modelo.** Confidencialidad → **Bell-LaPadula**. Integridad con niveles → **Biba**. Integridad de **transacciones** con separación de funciones → **Clark-Wilson**. Organización con puestos → **RBAC**. Se pueden combinar: decilo.
3. **Tipo de control.** **MAC** si la política la impone la organización y el usuario no la puede cambiar (militar). **DAC** si el dueño decide. **RBAC** si los permisos dependen del puesto.
4. **Reglas concretas del caso.** BLP: *no read up, no write down*, con **categorías** por compartimento (un ejército no ve lo de otro). Biba: *no read down, no write up*. CW: solo TPs certificados tocan CDIs, quien carga no aprueba.
5. **Una debilidad o complemento.** BLP no protege integridad; Biba no protege confidencialidad; los dos juntos con las mismas etiquetas aíslan todo (Guía 6, ej 5, arriba).

**Modelo vs política vs regla**: la **política** dice qué estados o usos son seguros ("ningún empleado ve el sueldo de otro"). El **modelo** es la formalización que permite razonar y probar que una política se cumple (BLP, Biba). La **regla** es la implementación operativa concreta que permite o deniega una acción (`GRANT SELECT …`, una política de RLS).

### Casos resueltos

**Una empresa de datos que trabaja para varios ejércitos.** Confidencialidad → **BLP** con **MAC**. Reglas: *no read up, no write down*, más **categorías por ejército y por proyecto** (necesidad de saber): un ejército no ve lo de otro aunque tenga el mismo nivel.

**Un organismo que publica contenido verificado contra deepfakes.** Integridad → **Biba**: quien produce contenido de menor confianza no puede escribir en lo verificado (*no write up*). Roles: redactor, verificador, editor que aprueba y publica, auditor. Conviene sumar **Clark-Wilson**: publicar es un TP, y quien redacta **no** puede aprobar (separación de funciones). Leer todo está bien, porque no se busca confidencialidad.

**Firma de pagos de gerentes.** Integridad y no repudio: **Biba** o **Clark-Wilson** (quien carga el pago ≠ quien firma). El pendrive con la clave es "algo que tengo" y, si es un token que firma adentro, la clave privada no se puede copiar.

**Startup con una sola base de datos.** Política: mínimo privilegio y **RBAC** (roles por puesto). Reglas: `GRANT` por rol y **row level security** para que cada usuario vea solo sus filas, como en PostgreSQL ([Clase 6](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md)).

## Preguntas de repaso

1. Con BLP, ¿por qué un sujeto Secret no puede escribir un objeto Confidential?
2. ¿Qué variante de Biba deja leer todo y por qué no rompe la integridad?
3. En Clark-Wilson, ¿qué regla impide que un cajero modifique el saldo sin pasar por un TP?
4. Con la ACL del ejemplo, ¿qué puede $s_2$ con cada regla de conflicto? (Respuesta: $s_2 \notin G$ → solo la entrada $wx$: unión, grant all y first match dan **w, x**.)

### Afirmaciones para corregir

| Afirmación o pregunta | Respuesta |
|---|---|
| Los modelos de seguridad mantienen confidencialidad, integridad y/o **autenticidad** | "autenticidad" → **disponibilidad** (tríada CIA) |
| En Biba *low-water-mark* se puede escribir a niveles inferiores y la lectura es irrestricta | **V**: leer baja el nivel del sujeto |
| Con agrupamientos de usuarios, resolver conflictos con GRANT-ALL implica darle a **todos los usuarios** los permisos | **F**: resuelve el conflicto del **usuario**, según los permisos de sus grupos; no se les da a todos los usuarios. Ojo con el nombre: en esta práctica *grant all* exige que **todas** las entradas permitan (intersección) |
| Condición simple de BLP: un usuario lee un objeto **si y solo si** su nivel ≥ el del objeto | **F**: además del nivel hacen falta las **categorías** ($K_s \supseteq K_o$) y el permiso **discrecional** |
| ¿A qué aplica Clark-Wilson? | A la integridad de **datos modificados por transacciones** (TP) |

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 6 - Políticas y control de acceso](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md) — teórica de los mismos modelos (BLP, Biba, Clark-Wilson) y de ACL.
- [Práctica 5 - Clave pública, Diffie-Hellman y RSA](Pr%C3%A1ctica%205%20-%20Criptograf%C3%ADa%20-%20Clave%20p%C3%BAblica%2C%20Diffie-Hellman%20y%20RSA.md) — práctica anterior (14/9).
- [Práctica 7 - Autenticación](Pr%C3%A1ctica%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md) — práctica siguiente (19/10); la autenticación es el paso previo al control de acceso (Clark-Wilson E3).

<!-- notas-relacionadas:fin -->
