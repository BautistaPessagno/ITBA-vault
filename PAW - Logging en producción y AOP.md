---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[PAW.base|PAW]]"
Tags:
  - Clase
Created: 2026-11-05
temas:
  - logging
  - Logback
  - logback-test.xml
  - RollingFileAppender
  - niveles de log
  - additivity
  - maven-war-plugin
  - SLF4J
  - AOP
  - programación orientada a aspectos
  - proxy
  - weaving
  - transacciones
  - "@Transactional"
  - PlatformTransactionManager
  - "@Rollback"
  - "@Scheduled"
---
# PAW - Logging en producción y AOP

[PAW](Categories/PAW.base)

> [!info] Fuente
> [Apunte de la cátedra "PAW - clase 6"](%5FMaterial/PAW/teoricas/PAW%20-%20clase%206.md.pdf) (10 páginas), de una edición anterior. Nota armada el 5/11/2026 con el apunte.

## Resumen

Dos temas. **Logging:** tener una configuración de desarrollo (consola, DEBUG) y otra de producción (archivos rotados, WARN), y dejar la de desarrollo fuera del `war`. **AOP:** las transacciones (como los logs de auditoría o medir tiempos) son un comportamiento **transversal** que no encaja en herencia; Spring lo resuelve con anotaciones y **proxies**, y así se usa `@Transactional`.

![AOP y Logback](Excalidraw/PAW%20-%20AOP%20y%20Logback.excalidraw.md)

## Logging: desarrollo vs producción

Logback, **antes** de cargar `logback.xml`, busca `logback-test.xml`. La idea original es tener una configuración aparte para los tests en `src/test/resources`. El apunte la aprovecha así:

1. Renombrar el `logback.xml` de la clase pasada (consola, DEBUG) a **`logback-test.xml`**, en `src/main/resources`. Al correr Jetty desde Eclipse se encuentra **primero** y se usa.
2. Crear un `logback.xml` nuevo de **producción**.
3. Configurar el `maven-war-plugin` para **excluir** `logback-test.xml` del `war`. En Tomcat solo existe `logback.xml`.

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-war-plugin</artifactId>
  <version>${maven-war-plugin.version}</version> <!-- 2.6 -->
  <configuration>
    <packagingExcludes>**/logback-test.xml</packagingExcludes>
  </configuration>
</plugin>
```

Verificación: con `mvn package`, en `WEB-INF/classes/` del war está `logback.xml` pero no `logback-test.xml`. (Otra opción es usar *profiles* y *filtering* de Maven.)

### `logback.xml` de producción

```xml
<configuration>
  <property name="defaultPattern" value="%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n" />
  <appender name="root-appender" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
      <maxHistory>5</maxHistory>
      <fileNamePattern>logs/warnings.%d{yyyy-MM-dd}.log</fileNamePattern>
    </rollingPolicy>
    <encoder><pattern>${defaultPattern:-}</pattern></encoder>
  </appender>
  <appender name="paw-appender" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
      <maxHistory>5</maxHistory>
      <fileNamePattern>logs/paw.%d{yyyy-MM-dd}.log</fileNamePattern>
    </rollingPolicy>
    <encoder><pattern>${defaultPattern:-}</pattern></encoder>
  </appender>
  <root level="WARN"><appender-ref ref="root-appender" /></root>
  <logger name="ar.edu.itba" level="DEBUG" additivity="false">
    <appender-ref ref="paw-appender"/>
  </logger>
</configuration>
```

| Pieza | Para qué |
|---|---|
| `RollingFileAppender` + `TimeBasedRollingPolicy` | Un archivo por día; `maxHistory=5` guarda 5 y borra los viejos, para no llenar el disco |
| `root level="WARN"` | Las librerías (Spring, Hibernate…) solo loguean WARN o más grave |
| `logger "ar.edu.itba" level="DEBUG"` | El código propio loguea más detalle, en su propio archivo |
| `additivity="false"` | Los mensajes de `ar.edu.itba` **no** suben también al root (no se duplican en `warnings.log`) |

### Loguear desde el código

```java
private static final Logger LOGGER = LoggerFactory.getLogger(UserController.class);

@ModelAttribute
public User loggedUser() {
  final Authentication auth = SecurityContextHolder.getContext().getAuthentication();
  final User user = us.getByUsername((String) auth.getName());
  LOGGER.debug("Logged user is {}", user);
  return user;
}
```

- Usar `Logger` y `LoggerFactory` de **SLF4J**, no de Logback: así el código no depende de la implementación.
- **No concatenar strings**: usar el placeholder `{}`. Si el nivel está apagado, no se arma el string ni se llama a `toString()`.

## Aspect Oriented Programming (AOP)

**El problema:** agregar transacciones a mano (`begin`, `commit`, `rollback` con `jdbcTemplate`) es engorroso, repetitivo y propenso a errores. Lo que se quiere es **decorar** cada llamada:

```java
try {
  beginTransaction();
  callMyOwnMethod();
  doCommit();
} catch (final Throwable e) {
  doRollback();
  throw e;
}
```

Hacerlo con herencia (un `AbstractDao` padre) es mala idea: relaciona clases que no comparten nada salvo ese código, y como Java tiene **herencia simple**, ata el diseño a futuro.

Funciones así (**logs de auditoría, medir performance, transacciones, adquirir locks**) son **transversales** a la jerarquía de clases. Para "reusar código horizontalmente" nace la **programación orientada a aspectos**. Ideas parecidas: los *traits* (Groovy, PHP), implementables con *default methods* de Java 8.

### Cómo lo hace Spring

Se anotan clases y métodos, y Spring agrega el comportamiento en runtime. Dos formas:

| | **Proxy** (default) | **Weaving** |
|---|---|---|
| Cómo | Al inyectar, crea un proxy que **decora** la implementación real y cumple la misma interfaz | Reescribe el **bytecode** al cargar la clase |
| Ventajas | Simple, transparente | Más eficiente (sin reflection) y sin restricciones |
| Contras | Las dos restricciones de abajo | Necesita un *classloader* propio; difícil de configurar |

El apunte usa **proxies**. Restricciones:

1. El proxy solo conoce los **métodos públicos de la interfaz**: una anotación en otro método se **ignora en silencio**.
2. Como es un *decorator*, solo intercepta llamadas **desde afuera**. Si la implementación llama a otro método suyo con `this`, esa llamada **no pasa por el proxy** y no tiene el comportamiento (por ejemplo, no abre transacción).

### Transacciones con `@Transactional`

1. Dependencia `spring-tx` en el pom padre y en el módulo de **servicios** (ahí se controla el alcance de las transacciones).
2. En `WebConfig`: anotar con `@EnableTransactionManagement` y definir el transaction manager:

```java
@Bean
public PlatformTransactionManager transactionManager(final DataSource ds) {
  return new DataSourceTransactionManager(ds);
}
```

3. Anotar clases o métodos del servicio con `@Transactional`. Si se anota la **clase**, todos sus métodos públicos corren en una transacción (hagan o no queries).

> [!tip] ¿Transacción en el DAO o en el servicio?
> En el **servicio**: así se puede revertir lo hecho en la base si falla una operación de negocio que no toca la base (mandar un mail, llamar a un web service).

**En tests:** con transacciones por AOP, la anotación `@Rollback` hace que al terminar cada test se deshagan los cambios, sin limpiar a mano.

> [!note] `@Rollback` necesita una transacción
> El apunte dice que `@Rollback` indica que los métodos corren dentro de una transacción. Lo que abre la transacción del test es **`@Transactional`** en la clase o el método de test; `@Rollback` solo decide si al final se hace rollback (que ya es el default). Ver la [documentación de Spring TestContext](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/tx.html).

Otros aspectos listos de Spring: en clase se vio **`@Scheduled`**, para ejecutar métodos automáticamente en forma recurrente.

(Errata menor del apunte: en el pom del módulo de servicios escribe `<artifactId>spring<-tx/artifactId>`; es `<artifactId>spring-tx</artifactId>`.)

## Preguntas de repaso

1. ¿Cómo se logra que Eclipse use una configuración de logs y Tomcat otra?
2. ¿Qué pasa con un mensaje DEBUG de Hibernate con esta configuración de producción? ¿Y uno de `ar.edu.itba.paw.UserController`?
3. Un `register()` con `@Transactional` llama a `this.sendWelcomeMail()`, también `@Transactional(propagation = REQUIRES_NEW)`. ¿Se abre una transacción nueva? ¿Por qué?
4. ¿Por qué conviene poner `@Transactional` en el servicio y no en el DAO?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (PAW)**

- [PAW - Spring Security y Logging](PAW%20-%20Spring%20Security%20y%20Logging.md) — apunte anterior: ahí se crea el `logback.xml` de consola que acá pasa a ser `logback-test.xml`.
- [PAW - Relaciones con JPA](PAW%20-%20Relaciones%20con%20JPA.md) — usa `@Transactional` para que el contexto de persistencia detecte cambios sin llamar al DAO.
- [Clase 4 - PAW](Clase%204%20-%20PAW.md) — su sección "Transacciones y migraciones" es la clase de 2026 sobre el mismo tema.

<!-- notas-relacionadas:fin -->
