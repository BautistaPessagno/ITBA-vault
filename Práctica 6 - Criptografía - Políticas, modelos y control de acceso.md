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
---
# Práctica 6 - Políticas, modelos y control de acceso

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Fuente
> Práctica del **5/10/2026** ([PDF, 23 diapositivas](%5FMaterial/criptografia_%26_seguridad/practicas/Clase%206.pdf)), en dos partes: modelos de seguridad y control de acceso. Nota armada el 5/11/2026 solo con las diapositivas. La teoría está en la [Clase 6 - Políticas y control de acceso](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md); los ejercicios tipo parcial, en el [Mega resumen del 2P](Cripto%20-%20Mega%20Resumen%20Segundo%20Parcial.md) (§1, §2, §5 y §10).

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

## Preguntas de repaso

1. Con BLP, ¿por qué un sujeto Secret no puede escribir un objeto Confidential?
2. ¿Qué variante de Biba deja leer todo y por qué no rompe la integridad?
3. En Clark-Wilson, ¿qué regla impide que un cajero modifique el saldo sin pasar por un TP?
4. Con la ACL del ejemplo, ¿qué puede $s_2$ con cada regla de conflicto? (Respuesta: $s_2 \notin G$ → solo la entrada $wx$: unión, grant all y first match dan **w, x**.)

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 6 - Políticas y control de acceso](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md) — teórica de los mismos modelos (BLP, Biba, Clark-Wilson) y de ACL.
- [Mega resumen del 2P](Cripto%20-%20Mega%20Resumen%20Segundo%20Parcial.md) — ejercicios tipo parcial de BLP y Biba (§1), matriz y ACL (§2), Clark-Wilson (§5) y RBAC jerárquico (§10).
- [Práctica 5 - Clave pública, Diffie-Hellman y RSA](Pr%C3%A1ctica%205%20-%20Criptograf%C3%ADa%20-%20Clave%20p%C3%BAblica%2C%20Diffie-Hellman%20y%20RSA.md) — práctica anterior (14/9).
- [Práctica 7 - Autenticación](Pr%C3%A1ctica%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md) — práctica siguiente (19/10); la autenticación es el paso previo al control de acceso (Clark-Wilson E3).

<!-- notas-relacionadas:fin -->
