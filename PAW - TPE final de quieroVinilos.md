---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[PAW.base|PAW]]"
Tags: [TP]
temas:
  - entrega final
  - Jersey
  - SPA
  - HATEOAS
  - caché HTTP
  - despliegue con Maven
---
# PAW - TPE final de quieroVinilos

[PAW](Categories/PAW.base) · [Enunciado original de la cátedra](_Material/PAW/practicas/Enunciado_TPE_Final.pdf)

## Qué pide la cátedra

Partir de la segunda entrega y desplegar la aplicación conservando sus funcionalidades y los datos del servidor. Resolver todos los problemas de la primera devolución e incorporar el feedback de la segunda. Solo se exige funcionalidad nueva si esa devolución señala una ausencia.

El navegador debe ejecutar una SPA en AngularJS o equivalente. Jersey expone la API REST siguiendo los lineamientos de REST y HATEOAS de clase. Quedan prohibidas las vistas y los controllers de Spring. Se mantienen DDD, inyección de dependencias con Spring, Spring Security, JPA con Hibernate y PostgreSQL. Se requieren pruebas unitarias suficientes en ambos lados.

## Cómo se ve en una subasta

Al abrir un Post, la SPA pide su representación a Jersey. Una implementación posible incluye enlaces al álbum, al publicante y a las ofertas. La SPA sigue esos enlaces y presenta las acciones disponibles según el estado de la subasta y la cuenta. Ese uso de enlaces para descubrir recursos y acciones es HATEOAS. Al ofertar, el servicio vuelve a comprobar los permisos, el estado y el mínimo de la oferta antes de persistirla.

| Técnica obligatoria | Ejemplo de aplicación |
|---|---|
| Lazy loading | Descargar el módulo de administración recién al entrar a esa sección. |
| Minificación | Reducir el tamaño del JavaScript y CSS al compilar para producción. |
| Cache busting y caché incondicional | Poner un hash de contenido en el nombre del JS. El navegador reutiliza esa URL durante su vigencia y descarga una URL nueva cuando cambia el archivo. |
| Caché condicional | Para un recurso cacheable, enviar un ETag. Si coincide con If-None-Match en una consulta posterior, devolver 304 sin retransmitir el cuerpo. |

## Diferencias con el proyecto al 27/11/2026

Revisión del checkout local de paw2026b en main. El proyecto ya separa dominio, servicios, persistencia y contratos en módulos Maven. Usa JPA/Hibernate y Flyway gestiona el esquema. El módulo webapp todavía usa Spring MVC y JSP. La migración atraviesa también los formularios, los errores, el acceso por rol y las redirecciones de login. Los tests existentes de servicios y persistencia son un punto de partida. La lógica nueva del cliente necesita sus propios tests.

El README documenta el despliegue con el perfil explícito `-Ppampero`. El final exige que `mvn package` reproduzca el WAR completo y que `mvn clean package` funcione desde limpio. Hay que integrar los assets al build y verificar tanto la creación de tablas en una base vacía como la conservación de datos sobre una copia de la segunda entrega. El repo registra el feedback anterior en `docs/correcciones-catedra.md`.

## Entrega y evaluación

- Subir el código al Git de la cátedra, sin dependencias, archivos de IDE ni artefactos generados. Dejar la aplicación funcionando en el servidor provisto. El README debe indicar credenciales de prueba para cada nivel de acceso.
- Enviar por mail el hash exacto desplegado a más tardar el día y horario del final. El PDF no especifica la fecha. Hacer la demo online. Se auditan código, commits y contribuciones individuales.
- Penalizaciones máximas de 4 puntos por funcionalidad/usabilidad, 4 por arquitectura/implementación, 1 por tests y 1 por forma de entrega. Perder información cuesta 2 puntos. Cada corrección anterior pendiente puede costar hasta 1 punto.
- Se reprueba sin recuperatorio por faltar a la demo, indicar un commit posterior al inicio del examen, presentar un hash inconsistente, incumplir los requisitos técnicos o entregar una API que incumpla los lineamientos REST/HATEOAS.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (PAW)**

- [API REST con Jersey](PAW%20-%20API%20REST%20con%20Jersey.md) — desarrolla la sustitución de Spring MVC, el diseño de recursos, los códigos HTTP y la autenticación de la SPA.

<!-- notas-relacionadas:fin -->
