---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[PAW.base|PAW]]"
Tags:
  - Clase
Created: 2026-11-05
temas:
  - Spring Security
  - autenticación
  - autorización
  - filter chain
  - DelegatingFilterProxy
  - authorizeRequests
  - form login
  - remember me
  - UserDetailsService
  - PasswordEncoder
  - BCrypt
  - roles y authorities
  - CSRF
  - logging
  - SLF4J
  - Logback
---
# PAW - Spring Security y Logging

[PAW](Categories/PAW.base)

> [!info] Fuente
> [Apunte de la cátedra "PAW - clase 5"](%5FMaterial/PAW/teoricas/PAW%20-%20clase%205.pdf) (7 páginas). Es un apunte escrito de una edición anterior (Spring Security **5.3**, `mvn eclipse:eclipse`): la numeración no coincide con las clases de 2026 (en la [Clase 4](Clase%204%20-%20PAW.md) de este año ya se presentó Spring Security). Nota armada el 5/11/2026 con el apunte; lo que cambió en versiones nuevas está marcado.

## Resumen

Spring Security agrega **autenticación y control de acceso** como una cadena de filtros que intercepta todos los requests. Se configura en una clase `@Configuration` aparte (`WebAuthConfig`): reglas por URL (gana la primera que coincide), login por formulario, remember-me, logout y página de 403. Para validar usuarios delega en un `UserDetailsService` propio y en un `PasswordEncoder`. La segunda parte configura **Logback** (implementación nativa de SLF4J) para loguear.

![Flujo de Spring Security](Excalidraw/PAW%20-%20Spring%20Security.excalidraw.md)

## Spring Security

**Origen:** nació como proyecto de la comunidad llamado **Acegi Security** y Spring lo adoptó. Es un proyecto aparte: sus versiones acompañan los *major* de Spring pero no salen juntas.

El apunte lo presenta como implementación del patrón **ACL** con tres conceptos: **roles**, **recursos** y **permisos** de un rol sobre un recurso.

> [!note] Autenticación vs autorización
> El apunte dice que el patrón ACL resuelve "necesidades de autenticación". Más preciso: la ACL resuelve **autorización** (¿qué puede hacer?); la **autenticación** (¿quién sos?) la hacen los providers y el `UserDetailsService`. Spring Security cubre las dos.

### Dependencias

En el pom padre, `spring-security-core`, `spring-security-web` y `spring-security-config` (versión `5.3.13.RELEASE`). En el pom de **webapp** las mismas sin versión, porque el control de acceso se valida en esa capa.

### Registrar la configuración y el filtro

1. En `web.xml`, sumar `WebAuthConfig` al `contextConfigLocation`, junto a `WebConfig`.
2. Al final de `web.xml`, el filtro que intercepta todo:

```xml
<filter>
  <filter-name>springSecurityFilterChain</filter-name>
  <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
</filter>
<filter-mapping>
  <filter-name>springSecurityFilterChain</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>
```

### `WebAuthConfig`

```java
@Configuration
@EnableWebSecurity
@ComponentScan("ar.edu.itba.paw.webapp.auth")
public class WebAuthConfig extends WebSecurityConfigurerAdapter {
  @Autowired private PawUserDetailsService userDetailsService;

  @Override
  protected void configure(final HttpSecurity http) throws Exception {
    http.userDetailsService(userDetailsService)
      .sessionManagement().invalidSessionUrl("/login")
      .and().authorizeRequests()
        .antMatchers("/login").anonymous()
        .antMatchers("/admin/**").hasRole("ADMIN")
        .antMatchers("/**").authenticated()
      .and().formLogin()
        .usernameParameter("j_username").passwordParameter("j_password")
        .defaultSuccessUrl("/", false).loginPage("/login")
      .and().rememberMe()
        .rememberMeParameter("j_rememberme")
        .userDetailsService(userDetailsService)
        .key("mysupersecretketthatnobodyknowsabout")
        .tokenValiditySeconds((int) TimeUnit.DAYS.toSeconds(30))
      .and().logout().logoutUrl("/logout").logoutSuccessUrl("/login")
      .and().exceptionHandling().accessDeniedPage("/403")
      .and().csrf().disable();
  }

  @Override
  public void configure(final WebSecurity web) throws Exception {
    web.ignoring().antMatchers("/css/**", "/js/**", "/img/**", "/favicon.ico", "/403");
  }
}
```

| Pieza | Qué hace |
|---|---|
| `authorizeRequests()` | Reglas por URL. **Gana la primera que coincide** y no se evalúan las demás: por eso `/**` va **última** |
| `anonymous()` / `hasRole("ADMIN")` / `authenticated()` | Solo sin loguear / con rol ADMIN / cualquier usuario logueado |
| `formLogin()` | Login con formulario: nombres de los campos, página de login, a dónde ir después |
| `rememberMe()` | Cookie que mantiene la sesión 30 días; la `key` firma el token |
| `logout()` | URL de logout y a dónde redirigir |
| `accessDeniedPage("/403")` | Página cuando el usuario no tiene permiso |
| `csrf().disable()` | Desactivado **por ahora**; se retoma en seguridad web |
| `web.ignoring()` | Recursos estáticos que ni pasan por la cadena |

> [!warning] Cosas que en el TP no conviene copiar tal cual
> - La `key` de remember-me hardcodeada en el código: va en configuración, no en el repo.
> - `csrf().disable()` es temporal: sin CSRF, cualquier sitio puede hacer que el navegador del usuario mande un POST logueado.
> - `WebSecurityConfigurerAdapter` quedó **deprecado en Spring Security 5.7 y se eliminó en la 6**; en versiones nuevas se define un `@Bean SecurityFilterChain`. Con la 5.3 del apunte funciona.

### Cómo se autentica un usuario

Spring arma varios **providers** según la configuración (usuario y password, cookie de remember-me, OAuth, HTTP auth…). Todos terminan con un **username** y:

1. Llaman al `UserDetailsService` para obtener el usuario.
2. Si hace falta, usan un `PasswordEncoder` para hashear la password ingresada y compararla con la guardada.

```java
@Component
public class PawUserDetailsService implements UserDetailsService {
  @Autowired private UserService us;

  @Override
  public UserDetails loadUserByUsername(final String username) throws UsernameNotFoundException {
    final User user = us.findByUsername(username);
    if (user == null) throw new UsernameNotFoundException("No user by the name " + username);
    final Collection<? extends GrantedAuthority> authorities = Arrays.asList(
        new SimpleGrantedAuthority("ROLE_USER"),
        new SimpleGrantedAuthority("ROLE_ADMIN"));
    return new org.springframework.security.core.userdetails.User(username, user.getPassword(), authorities);
  }
}
```

- El `User` de Spring Security tiene constructores para usuarios **bloqueados, desactivados o con password vencida**.
- En el ejemplo todos tienen `ROLE_USER` y `ROLE_ADMIN`; en la práctica se calcula con datos del sistema.
- Las authorities son un **Set**: conviene que un usuario tenga varios roles (`ROLE_USER`, `ROLE_ADMIN`, `ROLE_TEAM_OWNER`…) en vez de suponer herencias entre roles. `hasRole("ADMIN")` busca la authority `ROLE_ADMIN`.

> [!bug] El `PasswordEncoder` por defecto ya no es texto plano
> El apunte dice que el default es `PlainTextPasswordEncoder`. Esa clase era de Spring Security 4 y **se eliminó en la 5.0**. Desde la 5.0, `DaoAuthenticationProvider` usa un `DelegatingPasswordEncoder` que espera el prefijo del algoritmo (`{bcrypt}…`, `{noop}…`); con una password guardada sin prefijo tira *"There is no PasswordEncoder mapped for the id null"*. En el TP: declarar un `BCryptPasswordEncoder` y usarlo **también al crear y cambiar passwords**, como recomienda el apunte.

### Vistas del ejemplo

- `GET /login` → `login.jsp`: formulario `POST` a `/login` con `j_username`, `j_password` y el checkbox `j_rememberme`.
- `AdminController` en `/admin` → `admin/index.jsp`.
- `ErrorController` en `/403` → `403.jsp` ("You shall not pass!").

## Logging con Logback

**Logback** es del mismo autor que Log4J, rediseñada para evitar sus problemas. Es una implementación **nativa de SLF4J** (no necesita un wrapper para cumplir su API).

**Dependencias** (pom padre con versión, webapp sin versión): `slf4j-api`, `logback-classic`, `logback-core`, `jcl-over-slf4j` (redirige el *commons-logging* que usa Spring a SLF4J) y `logback-ext-spring` (scope `runtime`).

**Configuración** en `src/main/resources/logback.xml`:

```xml
<configuration>
  <property name="defaultPattern" value="%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n" />
  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder><pattern>${defaultPattern:-}</pattern></encoder>
  </appender>
  <root level="DEBUG">
    <appender-ref ref="STDOUT" />
  </root>
</configuration>
```

Un **root logger** recibe todos los mensajes, filtra desde **DEBUG** y los manda al **appender** `STDOUT` (la consola). Sirve para desarrollar, pero **en producción no se loguea a consola ni en DEBUG**: la mejora está en [Logging en producción y AOP](PAW%20-%20Logging%20en%20producci%C3%B3n%20y%20AOP.md).

## Preguntas de repaso

1. ¿Qué pasa si la regla `antMatchers("/**").authenticated()` se pone primera?
2. ¿Por qué `/css/**` va en `web.ignoring()` y no en `authorizeRequests()`?
3. ¿Qué diferencia hay entre `hasRole("ADMIN")` y la authority `ROLE_ADMIN`?
4. ¿Por qué el `UserDetailsService` no compara la password?
5. ¿Qué hace `jcl-over-slf4j`?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (PAW)**

- [Clase 4 - PAW](Clase%204%20-%20PAW.md) — clase de 2026 donde se presentó Spring Security (sección "Spring Security").
- [PAW - Logging en producción y AOP](PAW%20-%20Logging%20en%20producci%C3%B3n%20y%20AOP.md) — apunte siguiente: separa la configuración de Logback de desarrollo y producción.
- [Clase 3 - PAW](Clase%203%20-%20PAW.md) — estructura en módulos (webapp, services, persistence) sobre la que se agrega la configuración de seguridad.

**Otras materias**

- **Criptografía y Seguridad** [Práctica 6 - Políticas, modelos y control de acceso](Pr%C3%A1ctica%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%2C%20modelos%20y%20control%20de%20acceso.md) — ACL, RBAC y orden de reglas (*first match*), los mismos conceptos que usan `authorizeRequests()` y los roles.
- **Criptografía y Seguridad** [Práctica 7 - Autenticación](Pr%C3%A1ctica%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md) — componentes de un sistema de autenticación: el hash de la password guardado es la "información complementaria" que compara el `PasswordEncoder`.

<!-- notas-relacionadas:fin -->
