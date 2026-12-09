---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[PAW.base|PAW]]"
Tags:
  - Clase
Created: 2026-11-05
temas:
  - single-page application
  - API REST
  - stateless
  - códigos de estado HTTP
  - paginación
  - content types propios
  - versionado de API
  - autenticación con token
  - JWT
  - OAuth
  - HMAC
  - JAX-RS
  - Jersey
  - "@Path"
  - Response
  - orden de filtros
---
# PAW - API REST con Jersey

[PAW](Categories/PAW.base)

> [!info] Fuente
> [Apunte de la cátedra "PAW - clases 9 y 10"](%5FMaterial/PAW/teoricas/PAW%20-%20clases%209%20y%2010.pdf) (4 páginas), de una edición anterior. Nota armada el 5/11/2026 con el apunte; lo que no coincide está marcado.

## Resumen

Para la entrega final, la webapp pasa a ser una **single-page application** que consume una **API REST**. La API tiene que ser **stateless** (nada de sesión ni cookie para autenticar: token en header). Se implementa con **Jersey** (JAX-RS), que reemplaza a Spring MVC en los controllers; Spring sigue a cargo de seguridad, servicios y persistencia.

![API REST con Jersey](Excalidraw/PAW%20-%20API%20REST%20con%20Jersey.excalidraw.md)

## Por qué una SPA y una API

| A favor | En contra |
|---|---|
| Obliga a tener una **API**: se pueden integrar terceros y es más fácil sumar apps móviles | La **descarga inicial** de la app es más grande |
| Mejores tiempos de respuesta: se transfiere menos contenido por request | Hay que cuidar el cacheo ante cambios (se ve con el framework de frontend) |

## Diseño de la API REST (lo charlado en clase)

- Modelar bien los **paths** de cada recurso.
- Usar los **status codes** esperables para cada acción.
- Resolver problemas recurrentes como la **paginación**.
- Definir y **documentar content-types propios**, lo que además facilita **versionar** la API.
- Referencia recomendada: la **API de GitHub**.

**Stateless:** si la API es realmente RESTful, no puede depender de sesiones ni cookies. Dos opciones:

1. Un **token** enviado idealmente **en un header**, sobre **HTTPS**: esquemas como **OAuth** y **JWT** (el recomendado para el TP).
2. **Firmar cada request** con HMAC o similar, con un token descartable (HTTPS deseable).

(En el servidor de la materia no hay HTTPS; no afecta la evaluación.)

## Jersey

Jersey implementa el estándar **JAX-RS 2.0 (JSR 339)**. Reemplaza al `DispatcherServlet` de Spring MVC en los controllers.

> [!bug] Datos de Jersey en el apunte
> - Dice que Jersey es "de la gente de JBoss". Jersey es la **implementación de referencia** de JAX-RS, hecha por Sun/Oracle y hoy en la **Eclipse Foundation**; la de JBoss/Red Hat es **RESTEasy**.
> - Dice que se usa "la versión 3.0-SNAPSHOT, única compatible con Spring 4", pero el pom del mismo apunte define `jersey.version` **2.43** y usa `jersey-spring5`. Vale el pom: Jersey 2.x con `javax.ws.rs` y Spring 5. (Jersey 3.x usa `jakarta.ws.rs`.)

### Dependencias

Pom padre (con `${jersey.version}` = 2.43) y webapp (sin versión):

| Artefacto | Para qué |
|---|---|
| `jersey-container-servlet-core` | Correr Jersey dentro del contenedor de servlets |
| `jersey-spring5` | Integración con Spring (inyectar beans en los recursos) |
| `jersey-server` | Núcleo (excluyendo `javax.validation:validation-api`) |
| `jersey-media-moxy` | JSON |
| `jersey-media-jaxb` | XML / JAXB |

### `web.xml`

Se elimina el `DispatcherServlet` y su mapeo, y se agrega Jersey como **filtro**:

```xml
<filter>
  <filter-name>jersey</filter-name>
  <filter-class>org.glassfish.jersey.servlet.ServletContainer</filter-class>
  <init-param>
    <param-name>jersey.config.server.provider.packages</param-name>
    <param-value>ar.edu.itba.paw.webapp.controller</param-value>
  </init-param>
  <!-- pass to next filter if Jersey/App returns 404 -->
  <init-param>
    <param-name>jersey.config.servlet.filter.forwardOn404</param-name>
    <param-value>true</param-value>
  </init-param>
</filter>
<filter-mapping>
  <url-pattern>/*</url-pattern>
  <filter-name>jersey</filter-name>
</filter-mapping>
```

> [!important] El orden de los filtros importa
> El `filter-mapping` de Jersey va **último**, después de `OpenEntityManagerInView` y de Spring Security, para que esos se apliquen primero. `forwardOn404` deja pasar al siguiente filtro lo que Jersey no atiende (por ejemplo, archivos estáticos).

### Un recurso

```java
@Path("users")
@Component
public class UserController {
  @Autowired private UserService us;
  @Context private UriInfo uriInfo;

  @GET
  @Produces(value = { MediaType.APPLICATION_JSON })
  public Response listUsers() {
    final List<User> allUsers = us.getAll();
    return Response.ok(new GenericEntity<List<User>>(allUsers) {}).build();
  }

  @POST
  @Produces(value = { MediaType.APPLICATION_JSON })
  public Response createUser(final UserDTO userDto) {
    final User user = us.register(userDto.getUsername(), userDto.getPassword());
    final URI uri = uriInfo.getAbsolutePathBuilder().path(String.valueOf(user.getId())).build();
    return Response.created(uri).build();
  }

  @GET
  @Path("/{id}")
  @Produces(value = { MediaType.APPLICATION_JSON })
  public Response getById(@PathParam("id") final long id) {
    final User user = us.getById(id);
    if (user != null) return Response.ok(new UserDTO(user)).build();
    return Response.status(Status.NOT_FOUND).build();
  }

  @DELETE
  @Path("/{id}")
  @Produces(value = { MediaType.APPLICATION_JSON })
  public Response deleteById(@PathParam("id") final long id) {
    us.deleteById(id);
    return Response.noContent().build();
  }
}
```

| Endpoint | Respuesta |
|---|---|
| `GET /users` | **200** con la lista. `GenericEntity` conserva el tipo genérico `List<User>` (se pierde por *type erasure*) |
| `POST /users` | **201 Created** con header **`Location`** apuntando al recurso nuevo (`/users/{id}`) |
| `GET /users/{id}` | **200** con un `UserDTO`, o **404** |
| `DELETE /users/{id}` | **204 No Content** |

- `@Component` para que Spring lo maneje e inyecte el servicio.
- `@Context UriInfo` da la URL del request para armar el `Location`.
- Se devuelven **DTOs** (`UserDTO`) y no la entidad, para no exponer la password ni el modelo interno.

> [!warning] Inconsistencia menor
> `GET /users` devuelve las entidades `User` directamente, mientras que `GET /users/{id}` devuelve `UserDTO`. En una API real conviene devolver siempre DTOs (la entidad puede incluir el hash de la password).

## Preguntas de repaso

1. ¿Por qué una API REST no debería autenticar con la cookie de sesión?
2. ¿Qué código y qué header devuelve un `POST` que crea un recurso?
3. ¿Qué pasa si el filtro de Jersey se pone antes que el de Spring Security?
4. ¿Para qué sirve `forwardOn404`?
5. ¿Por qué hace falta `GenericEntity` para devolver una `List<User>`?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (PAW)**

- [PAW - Spring Security y Logging](PAW%20-%20Spring%20Security%20y%20Logging.md) — la `springSecurityFilterChain` que tiene que ir antes que Jersey.
- [PAW - Relaciones con JPA](PAW%20-%20Relaciones%20con%20JPA.md) — apunte anterior; el filtro `OpenEntityManagerInView` mantiene abierto el contexto de persistencia para el *lazy loading*.

**Otras materias**

- **Criptografía y Seguridad** [Práctica 4 - MACs, hash y cifrado autenticado](Pr%C3%A1ctica%204%20-%20Criptograf%C3%ADa%20-%20MACs%2C%20hash%20y%20cifrado%20autenticado.md) — HMAC, el mecanismo que propone el apunte para firmar cada request.
- **Protocolos de Comunicación** [2. Protos - HTTP](2.%20Protos%20-%20HTTP.md) — métodos y códigos de estado HTTP que usa la API.

<!-- notas-relacionadas:fin -->
