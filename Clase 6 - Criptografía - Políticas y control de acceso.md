---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: "2026-10-09"
FechaClase: "2026-10-08"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
temas:
  - Políticas de seguridad
  - Confidencialidad, integridad y disponibilidad
  - Control de acceso
  - Bell-LaPadula
  - Compartimentos, dominancia y reticulados
  - Biba
  - Clark-Wilson
  - Separación de funciones
  - MAC y DAC
  - Matriz de accesos y ACL
  - RBAC, RuBAC y ABAC
  - Resolución de conflictos entre reglas
  - Contexto y prevención de fraude
  - Open Policy Agent y Rego
  - SELinux
  - OAuth 2.0 y scopes
---
# Clase 6 - Criptografía - Políticas y control de acceso

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

## Resumen

La segunda parte de la materia pasa de las herramientas criptográficas a la seguridad de aplicaciones. Una política define qué estados y usos del sistema son seguros; el control de acceso implementa buena parte de esa política regulando **qué sujeto puede realizar qué acción sobre qué objeto**.

Bell-LaPadula protege la confidencialidad, Biba la integridad y Clark-Wilson la integridad mediante transformaciones controladas. En sistemas reales se combinan modelos, permisos, roles y reglas. Hay que definir cómo se resuelven sus superposiciones.

## Fuentes y alcance

- Diapositivas de la clase 6 (archivado en `Pasados/A4C1/Criptografia_y_Seguridad/teoricas/Clase 06 - Politicas y Control de acceso.pdf`), 66 páginas.
- [Grabación de Wispr Flow: Access Control and Bell-LaPadula Model](https://notes.wisprflow.ai/shared/ThjjELdD4bHLHmZ0ngw59Tn0yI5WFkX9hfXjX4D_T_E), 8 de octubre de 2026, 14:10 a 15:37, hora argentina. Se usó la transcripción completa, además del resumen.
- Lectura indicada por la cátedra: Matt Bishop, *Computer Security: Art and Science*, capítulo 4; secciones 5.1–5.4, 6.1–6.2, 7.1 y 8.1.

Las aclaraciones técnicas que corrigen simplificaciones de la explicación están identificadas junto al tema correspondiente.

## Notas

### 1. Qué significa que una aplicación sea segura

No hay una definición universal de seguridad. La política depende del contexto y de los requerimientos del sistema.

Podemos modelar una aplicación mediante estados y transiciones. Si $E$ es el conjunto de estados y $E_s\subseteq E$ el subconjunto considerado seguro, la condición buscada es:

$$
e\in E_s\land e\rightarrow e'\quad\Longrightarrow\quad e'\in E_s.
$$

Partiendo de un estado seguro, las transiciones permitidas deben mantener al sistema dentro de los estados seguros. Primero se define qué se quiere preservar; después se construyen los mecanismos que lo preservan.

![](Attachments/Pasted%20image%2020261026172227.png)

En la explicación oral apareció la preocupación por un servidor comprometido: recuperar una apariencia de funcionamiento normal no demuestra que se hayan eliminado las modificaciones del atacante. Puede ser necesario reconstruirlo desde una base confiable. Esto es una dificultad práctica para volver a establecer garantías, no una imposibilidad matemática de recuperar un sistema.

### 2. La tríada de seguridad

| Servicio | Qué se intenta garantizar | Lectura desde el control de acceso |
|---|---|---|
| Confidencialidad | Restringir quién conoce la información | Ciertos sujetos no pueden leer ciertos objetos |
| Integridad | Evitar modificaciones no autorizadas y preservar propiedades de los datos | Solo sujetos o procesos autorizados pueden modificar los objetos |
| Disponibilidad | Que los recursos puedan utilizarse cuando se necesitan | Los sujetos autorizados deben poder acceder en el momento requerido |

En esta parte de la materia interesa especialmente la disponibilidad frente a un atacante activo que intenta impedir el servicio. También existen fallas accidentales de disponibilidad, pero no son el foco de esta explicación.

### 3. Sujeto, objeto y acceso

- **Sujeto:** entidad que solicita una operación. Puede representar una persona, un proceso, otro servicio o un dispositivo.
- **Objeto:** recurso sobre el que se opera, como un archivo, una historia clínica, una fila o un servicio.
- **Acceso:** forma de interacción, como leer, escribir, ejecutar, borrar o transferir.

La decisión tiene la forma:

$$\operatorname{permitir}(s,o,a,\text{contexto})\in\{\text{sí},\text{no}\}.$$

En Unix, por ejemplo, se consideran usuarios y grupos, archivos y permisos de lectura, escritura y ejecución. En una aplicación médica, las acciones pueden ser consultar una historia clínica o agregar una entrada.

![](Attachments/Pasted%20image%2020261026172331.png)
![](Attachments/Pasted%20image%2020261026172350.png)
El sistema necesita identificar al sujeto. La [clase 7](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md) desarrolla cómo asociar la identidad externa con su representación interna.

### 4. Modelos formales de seguridad

Un modelo formal define reglas con propiedades que se pueden analizar y demostrar. Permite razonar sobre el flujo de información sin enumerar todos los accesos posibles.

Sus garantías dependen de cumplir las hipótesis del modelo. La clase insiste en que las aplicaciones suelen combinar modelos y aplicarlos a partes del sistema.

#### Bell-LaPadula: confidencialidad

Se asigna un nivel de confidencialidad a cada sujeto y objeto. El ejemplo de la clase ordena:

$$\text{Unclassified}<\text{Confidential}<\text{Secret}<\text{Top Secret}.$$

En la versión simplificada por niveles, con $L(s)$ y $L(o)$:

| Operación | Condición | Regla para recordar |
|---|---|---|
| Leer | $L(s)\geq L(o)$ | No leer hacia arriba, *no read up* |
| Escribir | $L(s)\leq L(o)$ | No escribir hacia abajo, *no write down* |
| Leer y escribir el mismo objeto | $L(s)=L(o)$ | Interacción bidireccional al mismo nivel |

![](Attachments/Pasted%20image%2020261026172508.png)

La primera regla limita quién puede conocer la información. La segunda evita que alguien que ya leyó información sensible la copie a un objeto menos restringido.

**Ejemplo:** un sujeto de nivel `Secret` puede leer un documento `Confidential`. Si pudiera escribir en un archivo `Unclassified`, podría copiar allí contenido secreto. La regla de escritura impide esa fuga dentro del modelo.

Escribir hacia arriba no supone poder leer el resultado. En esta abstracción, un analista puede aportar información a un documento de mayor nivel sin obtener acceso a todo su contenido.

#### Compartimentos y dominancia

El nivel por sí solo es demasiado general. Un usuario con acceso a secretos de criptografía no necesita conocer los secretos del área nuclear. Se agregan categorías para expresar *need-to-know*.

Un compartimento es un par:

$$C=(L,K),$$

donde $L$ es el nivel y $K$ el conjunto de categorías. Se define:

$$C_1\succeq C_2\iff L_1\geq L_2\ \land\ K_1\supseteq K_2.$$

Es decir, $C_1$ domina a $C_2$ si tiene un nivel suficiente **y** contiene todas sus categorías.

![Compartimentos y dominancia de Bell-LaPadula](Attachments/Cripto-C6-compartimentos.png)

*Diapositiva 14. Las categorías introducen compartimentos incomparables.*

Ejemplos:

- `(Top Secret, {nuclear, cripto})` domina a `(Secret, {cripto})`.
- `(Top Secret, {nuclear})` y `(Top Secret, {cripto})` no se dominan mutuamente.
- Un nivel superior no compensa la ausencia de una categoría necesaria.

El orden es parcial, y la estructura de compartimentos forma un reticulado. Las reglas se reformulan así:

$$\text{Leer: }C_s\succeq C_o\qquad\text{Escribir: }C_o\succeq C_s.$$

La explicación oral introduce al **censor** como agente confiable que revisa una divulgación excepcional. El ejemplo empresarial es relaciones públicas revisando un comunicado. Ese paso no queda justificado por las reglas ordinarias de lectura y escritura: requiere confianza adicional.

#### Biba: integridad

La clase presenta la variante estricta de Biba. Los niveles representan **confianza o integridad**, no confidencialidad.

| Operación | Condición | Regla para recordar |
|---|---|---|
| Leer | $I(s)\leq I(o)$ | No leer hacia abajo, *no read down* |
| Escribir | $I(s)\geq I(o)$ | No escribir hacia arriba, *no write up* |
![](Attachments/Pasted%20image%2020261026174238.png)
Un sujeto no puede producir información de mayor integridad que la que se le atribuye. Además, se evita que un sujeto confiable se contamine con información menos confiable.

El ejemplo oral fue una redacción periodística: una noticia sin verificar no debería alimentar directamente una publicación tratada como altamente confiable. La clase menciona al **curador** para la revisión y reclasificación excepcional de información.

| Modelo | Qué protege | Lectura permitida | Escritura permitida |
|---|---|---|---|
| Bell-LaPadula | Confidencialidad | Hacia abajo o al mismo nivel | Hacia arriba o al mismo nivel |
| Biba estricto | Integridad | Hacia arriba o al mismo nivel | Hacia abajo o al mismo nivel |

No alcanza con memorizar las flechas: en Bell-LaPadula se impide divulgar secretos; en Biba se impide elevar información poco confiable sin control.

#### Clark-Wilson: transformaciones controladas

Clark-Wilson protege la integridad restringiendo **cómo pueden modificarse los datos**.

| Componente | Función |
|---|---|
| UDI, *Unconstrained Data Item* | Entrada que todavía no tiene las garantías exigidas |
| CDI, *Constrained Data Item* | Dato sujeto a restricciones de integridad |
| TP, *Transformation Procedure* | Procedimiento autorizado que transforma datos y preserva las restricciones |
| IVP, *Integrity Verification Procedure* | Procedimiento que comprueba que los CDI están en un estado válido |

![Transformaciones y verificaciones de Clark-Wilson](Attachments/Cripto-C6-clark-wilson.png)

*Diapositiva 19. Los datos restringidos solo se modifican mediante procedimientos autorizados.*

No basta con convertir un dato a un formato nuevo. Hay que validar las propiedades necesarias, controlar quién ejecuta la transformación y conservar la integridad de los resultados. El esquema formal también contempla autenticación, autorizaciones, registros de auditoría y separación de funciones.

La clase lo conectó con tres ejemplos:

1. **Entrada de usuario.** Validar tipos, campos requeridos y restricciones antes de que el resto de la aplicación use el dato.
2. **System calls.** Mediar entre user space y kernel space, verificar el pedido y evitar que el usuario cambie los datos entre su comprobación y uso. Es una analogía de diseño presentada en clase, no la descripción completa de todo sistema operativo.
3. **Maker-checker.** Una persona carga una operación bancaria crítica y otra la aprueba. Quien inicia no puede aprobar su propia operación.

La **separación de funciones**, *separation of duties*, distribuye responsabilidades para que un solo actor no controle todos los pasos de una operación sensible.

### 5. Control mandatorio y discrecional

| Aspecto | MAC, *Mandatory Access Control* | DAC, *Discretionary Access Control* |
|---|---|---|
| Quién determina el acceso | Política obligatoria del sistema | Dueño del recurso o administrador autorizado |
| Margen del usuario | No puede exceptuarse de la política por ser dueño | Puede administrar permisos dentro de sus facultades |
| Ejemplo | Restricciones por etiquetas de seguridad | Compartir un archivo con otros usuarios |

En MAC también deben controlarse los cambios de reglas y atributos que podrían permitir eludir la política. DAC distribuye la administración de permisos, algo útil en repositorios donde los usuarios crean objetos.

> [!note] Dos significados de MAC
> Aquí significa *Mandatory Access Control*. En la clase 3, MAC significa *Message Authentication Code*. Son conceptos distintos.

### 6. Representar permisos por extensión

#### Matriz de accesos

Las filas representan sujetos; las columnas, objetos. Cada celda contiene las acciones permitidas.

| Sujeto / objeto | Documento A | Documento B |
|---|---|---|
| Ana | Leer, escribir | Leer |
| Bruno | Leer | Ninguna |

Para $n$ sujetos y $m$ objetos hay $n\cdot m$ celdas potenciales. Con 100 usuarios y 10.000 documentos son un millón. Un usuario nuevo agrega 10.000 combinaciones; un documento nuevo agrega 100.

El problema combina tamaño, mantenimiento y dificultad para entender la política que representa la matriz. Además, suele ser **dispersa**: muchas combinaciones no tienen ningún permiso.

#### Listas de control de acceso

Una ACL representa, para cada objeto, los sujetos y acciones que interesan. Permite almacenar la parte relevante de la matriz sin guardar todas sus celdas vacías.

Para el documento A del ejemplo: `Ana → leer, escribir`; `Bruno → leer`.

Las ACL reducen el costo de representación. No eliminan por sí solas la complejidad de administrar muchos permisos ni de entender sus efectos. Las diapositivas también mencionan permisos por defecto y patrones de objetos, como `/users/*`.

### 7. Representar permisos por comprensión

En vez de enumerar cada acceso, se expresan las propiedades que lo habilitan o bloquean.

| Mecanismo | Idea | Ejemplo |
|---|---|---|
| RBAC, por roles | Agrupar permisos según funciones | El rol de gestor de pacientes permite consultar historias clínicas |
| RuBAC, por reglas | Expresar condiciones de acceso y su resultado | Permitir cierta acción para un sujeto sobre un recurso |
| ABAC, por atributos | Evaluar atributos del sujeto, recurso o entorno | Permitir administrar servidores cuya etiqueta corresponda al área autorizada |
![](Attachments/Pasted%20image%2020261026174734.png)
En clase se presentó RBAC mediante una simplificación de roles y categorías. La idea a retener es la asignación de permisos por función, no exigir que toda implementación tenga exactamente un rol por usuario.

El ejemplo del account manager muestra la necesidad de granularidad: tener el rol permite entrar al CRM, pero otra condición restringe el acceso a **sus propios clientes**. En sistemas grandes, etiquetas como `financiero` permiten expresar políticas sobre muchos recursos sin enumerarlos uno a uno.

MAC/DAC responde quién gobierna los permisos; extensión/comprensión responde cómo se representan. No son la misma clasificación.

### 8. Qué pasa cuando dos reglas se contradicen

No alcanza con escribir reglas correctas por separado. Hay que definir cómo se combinan.

| Política de resolución | Criterio | Qué hay que precisar |
|---|---|---|
| First match | Se aplica la primera regla que coincide | El orden de evaluación |
| Best match | Se aplica la regla más específica | Cómo medir especificidad y resolver empates |
| Deny over allow | Una denegación explícita prevalece | Qué significa una denegación y qué ocurre si ninguna regla aplica |

**Ejemplo didáctico:** una regla permite a Ana leer un archivo concreto y otra deniega leer todos los archivos del directorio.

- Con *first match*, el resultado depende del orden.
- Con *best match*, si se define que la regla por archivo es más específica, se permite.
- Con *deny over allow*, se deniega.

La clase desaconseja que una autorización genérica neutralice una prohibición explícita. Las colisiones entre políticas son puntos que conviene revisar al evaluar la seguridad de una aplicación.

### 9. Contexto, anomalías y OPA

El contexto incluye hora, red de origen, ubicación, dispositivo, situación laboral y otras condiciones del pedido. Puede cambiar aunque la regla siga siendo la misma.

Ejemplos de anomalías mencionadas:

- Ingresos desde Argentina y China con cinco minutos de diferencia.
- Una cuenta de licencia que realiza un acceso privilegiado.
- Dos conexiones VPN casi simultáneas desde distintas direcciones.

Una anomalía no demuestra por sí sola un ataque. Una VPN puede alterar la ubicación aparente y una señal de geolocalización puede manipularse. El docente distinguió la política de seguridad de los mecanismos de prevención de fraude y remarcó la dificultad de confiar en el contexto.

**Open Policy Agent**, OPA, separa la decisión de acceso de la aplicación que realiza la operación. Sus políticas se escriben en Rego, un lenguaje declarativo.

El flujo conceptual es:

1. La aplicación envía los datos del pedido.
2. OPA evalúa las reglas junto con los datos disponibles.
3. Devuelve una decisión.
4. La aplicación hace cumplir esa decisión.

El ejemplo de las diapositivas parte de denegar y permite una transferencia si las cuentas corresponden a las partes indicadas, el plazo cumple el límite y el saldo alcanza. Sirve para mostrar la separación entre pedido, datos y política; no constituye por sí solo una política bancaria completa.

> [!note] Aclaración sobre Kubernetes
> La explicación oral vinculó Kubernetes con Rego. OPA puede integrarse con Kubernetes para evaluar políticas de admisión; eso no significa que todo Kubernetes use Rego obligatoriamente. [Documentación oficial de OPA](https://www.openpolicyagent.org/docs/kubernetes).

### 10. Ejemplos de implementación vistos

| Sistema | Qué ilustra |
|---|---|
| Unix | Permisos `rwx` por propietario, grupo y otros |
| SELinux | Una capa mandatoria adicional que restringe accesos mediante contextos y políticas |
| Windows | Permisos por usuario o grupo, permisos explícitos y heredados, cálculo de permisos efectivos |
| PostgreSQL | Roles y políticas sobre filas para restringir qué registros puede ver o modificar un usuario |
| Squid | Reglas ordenadas para controlar navegación por dominio, URL y otros atributos |
| AWS | Combinación de políticas asociadas a identidades y recursos |
| API gateway | Control de pedidos por URL, método, headers y límites de consumo |

En el ejemplo de PostgreSQL, la condición relaciona `salesperson_id` con `current_user`. La base restringe los registros según la política, aunque la consulta no agregue ese filtro explícitamente.

En Windows hay que considerar tanto el efecto de permitir/denegar como la procedencia explícita o heredada de los permisos. La clase destacó el uso de la vista de permisos efectivos para revisar el resultado.

> [!note] Corrección de la transcripción
> Wispr escribió "CLinux" y la explicación oral lo llamó discrecional en un pasaje. El nombre es **SELinux** y agrega **control mandatorio** sobre los permisos DAC tradicionales. [Documentación de Red Hat](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/selinux_users_and_administrators_guide/chap-security-enhanced_linux-introduction).

### 11. OAuth 2.0: delegar acceso a un tercero

OAuth permite que una aplicación acceda a recursos de otra plataforma en nombre de un usuario sin recibir la contraseña de ese usuario.

Ejemplo de la clase: una aplicación que necesita acceder a fotos almacenadas en otro proveedor. El usuario autoriza el acceso en el proveedor; la aplicación obtiene credenciales de acceso limitadas.

![Flujo de autorización OAuth 2.0](Attachments/Cripto-C6-oauth.png)

*Diapositiva 62. Flujo conceptual de código de autorización.*

Los roles del esquema son el dueño del recurso, la aplicación cliente, el servidor de autorización y el servidor de recursos. Los dos servidores pueden pertenecer al mismo proveedor.

En el flujo mostrado, el usuario autoriza el pedido, la aplicación recibe un **código de autorización**, lo intercambia por un **access token** y presenta ese token al solicitar el recurso. El **scope** expresa los permisos solicitados y concedidos, como leer un calendario o modificarlo.

Un **refresh token**, cuando se emite, permite solicitar un nuevo access token al servidor de autorización. No se envía al servidor de recursos. La duración y las condiciones de renovación dependen de la política del proveedor.

OAuth es autorización. Que una interacción incluya identificar al usuario no convierte al access token en una prueba de identidad para cualquier aplicación. La clase siguiente conecta esto con OpenID Connect. Este esquema es un resumen de estudio, no una receta completa de implementación. [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749).

## Preguntas de repaso

1. ¿Quién determina qué estados son seguros y qué deben cumplir las transiciones?
2. ¿Por qué controlar solo la lectura no alcanza para proteger la confidencialidad?
3. ¿Puede `(Top Secret, {cripto})` leer `(Secret, {nuclear})`? ¿Qué condición falla?
4. ¿Por qué Biba estricto impide a un sujeto confiable leer datos de baja integridad?
5. ¿En qué se diferencia una transformación autorizada de permitir una modificación directa?
6. ¿Qué mejora una ACL respecto de una matriz y qué problema no resuelve?
7. ¿Cómo cambia una misma decisión entre first match y deny over allow?
8. ¿Por qué el rol de account manager puede no alcanzar para restringir el acceso a sus clientes?
9. ¿Por qué una ubicación inesperada es una señal y no una prueba suficiente de suplantación?
10. ¿Qué diferencia hay entre un código de autorización, un access token, un refresh token y un scope?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 7 - Autenticación](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md) — establece qué identidad hay detrás del principal al que se aplican los permisos.
- [Protocolos](Clase%205%20-%20Criptograf%C3%ADa%20-%20Protocolos.md) — TLS aporta el canal protegido sobre el que se apoya el flujo OAuth presentado.

- [Bibliografía de Criptografía](Cripto%20-%20Bibliograf%C3%ADa.md) — ubica los capítulos de Bishop sobre políticas y modelos de seguridad.
- [Práctica 6 - Políticas, modelos y control de acceso](Práctica%206%20-%20Criptografía%20-%20Políticas,%20modelos%20y%20control%20de%20acceso.md) — ejercicios resueltos de BLP, Biba, ACL, Clark-Wilson y RBAC

**Otras materias**

- **SO** [Memoria](Memoria.md) — la interposición del sistema operativo y el aislamiento de procesos restringen qué recursos puede acceder cada sujeto.
- **PAW** [Clase 4 - PAW](Clase%204%20-%20PAW.md) — Spring Security aplica roles, ACL y reglas evaluadas en orden en una aplicación web.

<!-- notas-relacionadas:fin -->
