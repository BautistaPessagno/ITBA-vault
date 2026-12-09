---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[PAW.base|PAW]]"
Tags:
  - Clase
Created: 2026-11-05
temas:
  - JPA
  - Hibernate
  - "@Entity"
  - "@ManyToOne"
  - "@OneToMany"
  - mappedBy
  - lado dueño de la relación
  - FetchType LAZY y EAGER
  - orphanRemoval
  - "@Enumerated"
  - "@SequenceGenerator"
  - contexto de persistencia
  - dirty checking
  - LazyInitializationException
  - open session in view
---
# PAW - Relaciones con JPA

[PAW](Categories/PAW.base)

> [!info] Fuente
> [Apunte de la cátedra "PAW - clase 8"](%5FMaterial/PAW/teoricas/PAW%20-%20clase%208.md.pdf) (7 páginas), de una edición anterior. Continúa la implementación de Hibernate (el apunte de la clase 7, la introducción a JPA, no está en `_Material`). Nota armada el 5/11/2026.

## Resumen

Se mapea una entidad `Issue` relacionada con `User` dos veces (quién la creó y a quién está asignada). El mensaje central: **JPA da mucho poder para escribir menos código, pero no hay que desentenderse de la base**. Un `fetch` mal elegido trae tablas enteras sin que se note en local, y el **contexto de persistencia** guarda cambios "solos", lo que es cómodo pero quita control.

![Relaciones JPA](Excalidraw/PAW%20-%20Relaciones%20JPA.excalidraw.md)

## La entidad `Issue`

```java
@Entity
public class Issue {
  @Id
  @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "issue_id_seq")
  @SequenceGenerator(sequenceName = "issue_id_seq", name = "issue_id_seq", allocationSize = 1)
  private Long id;

  @Column(length = 1024, nullable = false)
  private String description;

  @ManyToOne(fetch = FetchType.EAGER, optional = false)
  private User createdBy;

  @ManyToOne(fetch = FetchType.EAGER, optional = true)
  private User assignedTo;

  @Enumerated(EnumType.STRING)
  private Priority priority;

  /* default */ Issue() { /* Just for Hibernate */ }
  // constructor con description, createdBy y priority; getters y setters
}

public enum Priority { LOW, MEDIUM, HIGH, UNBREAK_NOW }
```

| Anotación | Qué decide |
|---|---|
| `@SequenceGenerator(allocationSize = 1)` | Usa la secuencia `issue_id_seq` de a un valor (coincide con un `SERIAL` de Postgres) |
| `@Column(length = 1024, nullable = false)` | Tamaño y `NOT NULL` de la columna |
| `@ManyToOne(optional = false)` en `createdBy` | Relación **requerida**: alguien tuvo que crear el issue |
| `@ManyToOne(optional = true)` en `assignedTo` | Relación **opcional**: puede haber issues sin asignar |
| `@Enumerated(EnumType.STRING)` | Guarda el **nombre** del enum (`"HIGH"`) y no el ordinal (2) |
| Constructor sin argumentos (no público) | Lo exige JPA para instanciar la entidad |

**¿Por qué `STRING`?** Los datos se leen bien en la base (lo mismo que en Bases de Datos). Con `ORDINAL`, reordenar el enum cambia el significado de las filas ya guardadas. Cuidado: si se agrega un valor con nombre largo, tiene que entrar en el ancho de columna que generó Hibernate.

## El lado inverso en `User`

```java
@OneToMany(fetch = FetchType.LAZY, orphanRemoval = false, mappedBy = "assignedTo")
private List<Issue> assignedIssues;

@OneToMany(fetch = FetchType.LAZY, orphanRemoval = true, mappedBy = "createdBy")
private List<Issue> createdIssues;
```

- **`mappedBy`**: indica que la relación ya está mapeada del otro lado. El **dueño** es `@ManyToOne` en `Issue`, donde vive la FK; `User` es el lado **inverso**.
- **`orphanRemoval = true`** en `createdIssues`: si un issue sale de esa lista (o se borra el usuario), se borra el issue. En `assignedIssues` es `false`: desasignar no borra.

## `fetch`: cuándo se traen los datos

| | Qué hace | Riesgo |
|---|---|---|
| `EAGER` | Trae la relación siempre, junto con la entidad | Cargar un issue trae su usuario, y si ese usuario trae sus issues en EAGER… se trae media base |
| `LAZY` | La trae recién cuando se accede a ella | Si se accede fuera del contexto de persistencia: `LazyInitializationException` |

Mirando los logs en clase se vio que, sin darse cuenta, se traían **todos los usuarios e issues asignados**. Local funciona; en producción, con miles o millones de filas, esto **degrada la performance o tira el servicio**. Hay que **auditar las queries** cada vez que se cambia un modelo o un mapeo.

## Conexión vs contexto de persistencia

```java
@Transactional
@Override
public void orderIssuesByPriority(final long id) {
  final User user = userDao.findById(id);
  Collections.sort(user.getPendingFixes(),
      (o1, o2) -> o2.getPriority().ordinal() - o1.getPriority().ordinal());
}
```

(El apunte usa una clase anónima `Comparator<IssueTPE>`; acá va como lambda. Ordena de mayor a menor prioridad: `UNBREAK_NOW` primero.)

**Nunca se llama al DAO para guardar** y aun así el nuevo orden se persiste: el `User` lo creó el `EntityManager` dentro de la misma transacción, es una entidad **manejada**; Hibernate detecta que el atributo quedó **"dirty"** y lo escribe al cerrar la transacción.

| Ventaja | Costos |
|---|---|
| Mucho menos código | Te atás a JPA/Hibernate: si volvés a JDBC, el código **sigue compilando** pero deja de persistir |
| | Poco control de **cuándo** y **qué** queries se ejecutan. Con un filtro *open session in view*, recién se escriben al terminar de renderizar la respuesta |

**Solo funciona si la entidad es del contexto actual.** Si el `User` llega por parámetro (de otro contexto) y nada mantiene abierta la sesión, `user.getPendingFixes()` puede tirar excepción al hacer el *lazy loading*. El `EntityManager` tiene métodos para reasociar la instancia (`merge`), pero usarlos desde el servicio expone detalles del DAO.

**Cómo persiste Hibernate el nuevo orden:** borra todas las filas de la relación entre el usuario y sus issues y las vuelve a insertar en el orden nuevo, porque el orden de la lista depende del orden de inserción.

> [!note] Inconsistencias del apunte
> - El ejemplo usa `user.getPendingFixes()` y la clase `IssueTPE`, que no están en el mapeo mostrado (`assignedIssues`, `createdIssues`, `Issue`): parece de otra versión del proyecto.
> - Una lista mapeada con `mappedBy` es el lado **inverso**: Hibernate **no** persiste cambios en ella (solo mira la FK del lado dueño). Para que el reordenamiento se guarde, `pendingFixes` tiene que ser una relación propia del `User` (por ejemplo, con tabla intermedia). El "borra y re-inserta todo" es el comportamiento de Hibernate con una lista sin `@OrderColumn` (un *bag*); con `@OrderColumn` guarda el índice en una columna.

## Preguntas de repaso

1. ¿Qué pasa si `createdBy` se mapea con `optional = true`?
2. ¿Por qué `orphanRemoval` es `true` en un lado y `false` en el otro?
3. ¿Por qué el método de ordenar persiste cambios sin llamar al DAO? ¿Qué pasa si se saca `@Transactional`?
4. ¿Qué riesgo tiene `EnumType.ORDINAL`?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (PAW)**

- [PAW - Logging en producción y AOP](PAW%20-%20Logging%20en%20producci%C3%B3n%20y%20AOP.md) — explica `@Transactional`, que abre el contexto de persistencia del que depende el *dirty checking*.
- [PAW - API REST con Jersey](PAW%20-%20API%20REST%20con%20Jersey.md) — apunte siguiente; ubica el filtro `OpenEntityManagerInView` antes de Jersey.
- [Clase 3 - PAW](Clase%203%20-%20PAW.md) — la persistencia con Spring JDBC (`JdbcTemplate`, `RowMapper`) que JPA reemplaza.

**Otras materias**

- **Bases de Datos** [Mapeo del diagrama MER al modelo relacional](Mapeo%20del%20diagrama%20MER%20al%20modelo%20relacional.md) — una relación 1:N se implementa con la FK del lado N, que es el lado dueño (`@ManyToOne`) en JPA.

<!-- notas-relacionadas:fin -->
