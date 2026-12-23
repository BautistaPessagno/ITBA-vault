---
categories:
  - "[[ITBA.base|ITBA]]"
Tags:
  - cheatsheet
Materia: "[[BD.base|BD]]"
temas:
  - Cheatsheet
  - SQL
  - psql
  - JOIN y subconsultas
  - WITH RECURSIVE
  - PL/pgSQL
  - Triggers
  - Transacciones
---
# BD - Cheatsheet de SQL

[BD](Categories/BD.base)

Sintaxis de **PostgreSQL**, que es el motor del TP. La teoría está en cada clase.

## Qué quiero hacer

| Quiero… | Uso | Detalle en |
|---|---|---|
| Crear o cambiar una tabla | `CREATE TABLE`, `ALTER TABLE` | [Clase 7](BD%20clase%207%20SQL%20DDL%20y%20DML.md) |
| Filas de A que no están en B | `LEFT JOIN … IS NULL` o `NOT EXISTS` | [Clase 8](BD%20clase%208%20SQL%20consultas.md) |
| Los que cumplen con **todos** | doble `NOT EXISTS`, o `HAVING COUNT` | [Clase 8](BD%20clase%208%20SQL%20consultas.md) |
| Filtrar por un total o promedio | `GROUP BY` + `HAVING` | [Clase 8](BD%20clase%208%20SQL%20consultas.md) |
| Caminos o jerarquías | `WITH RECURSIVE` | [Clase 9](BD%20clase%209%20SQL%20avanzado%20consultas.md) |
| Lógica con variables y ciclos | función `plpgsql` | [Clase 13](BD%20clase%2013%20SQL%20PSM.md) |
| Reaccionar a un cambio | trigger | [Clase 14](BD%20clase%2014%20triggers.md) |
| Que varias sentencias valgan juntas | `BEGIN … COMMIT` | [Clase 16](BD%20clase%2016%20programacion%20embebida.md) |

## psql

```bash
createdb mibase             # crear la base
psql mibase                 # entrar
psql mibase -f script.sql   # ejecutar un archivo
```

| Comando | Qué hace |
|---|---|
| `\l` | listar bases |
| `\dt` | listar tablas |
| `\d tabla` | columnas, claves y triggers de una tabla |
| `\df` | listar funciones |
| `\i archivo.sql` | ejecutar un archivo |
| `\copy tabla FROM 'datos.csv' CSV HEADER` | importar un CSV |
| `\timing` | medir cada consulta |
| `\q` | salir |

## Tablas y datos

```sql
CREATE TABLE editorial (
    cod     INT PRIMARY KEY,
    nombre  VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE libro (
    isbn    INT PRIMARY KEY,
    titulo  VARCHAR(80) NOT NULL,
    precio  DECIMAL(8,2) CHECK (precio >= 0),
    cod     INT,
    CONSTRAINT fk_editorial FOREIGN KEY (cod) REFERENCES editorial (cod)
        ON DELETE SET NULL ON UPDATE CASCADE
);

INSERT INTO editorial (cod, nombre) VALUES (1, 'Alfa'), (2, 'Beta');
INSERT INTO libro (isbn, titulo, precio, cod)
VALUES (10, 'Redes', 100, 1), (11, 'Bases', 300, 1), (12, 'Suelto', NULL, NULL);

UPDATE libro SET precio = precio * 1.1 WHERE cod = 1;
ALTER TABLE libro ADD COLUMN anio INT DEFAULT 2026;
```

`DELETE FROM t` vacía la tabla; `DROP TABLE t` la elimina.

## Consultas

Se escribe `SELECT, FROM, WHERE, GROUP BY, HAVING, ORDER BY`. Se piensa en este orden: `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`. Por eso un alias del `SELECT` no sirve en el `WHERE`.

```sql
-- Agrupar y filtrar grupos
SELECT e.nombre, COUNT(*) AS cantidad, AVG(l.precio) AS promedio
FROM editorial e JOIN libro l ON l.cod = e.cod
WHERE l.precio > 50
GROUP BY e.nombre
HAVING COUNT(*) >= 2
ORDER BY promedio DESC;

-- Editoriales sin libros
SELECT e.*
FROM editorial e LEFT JOIN libro l ON l.cod = e.cod
WHERE l.isbn IS NULL;

-- El más caro, sin funciones de agregación
SELECT * FROM libro
WHERE precio >= ALL (SELECT precio FROM libro WHERE precio IS NOT NULL);

-- Editoriales con TODOS sus libros por encima de 50
SELECT e.nombre FROM editorial e
WHERE EXISTS (SELECT 1 FROM libro l WHERE l.cod = e.cod)
  AND NOT EXISTS (SELECT 1 FROM libro l WHERE l.cod = e.cod AND l.precio <= 50);
```

| JOIN | Conserva |
|---|---|
| `JOIN … ON` | sólo las que coinciden |
| `LEFT JOIN` | todas las de la izquierda |
| `RIGHT JOIN` | todas las de la derecha |
| `FULL JOIN` | todas las de ambas |
| `CROSS JOIN` | todas las combinaciones |

`UNION`, `INTERSECT` y `EXCEPT` eliminan duplicados; con `ALL` los conservan.

## NULL

| Expresión | Resultado |
|---|---|
| `x = NULL` | `UNKNOWN`, no filtra nada: usar `IS NULL` |
| `COUNT(*)` | cuenta todas las filas |
| `COUNT(col)` | ignora los `NULL` |
| `AVG(col)` | ignora los `NULL`, también al dividir |
| `x NOT IN (…, NULL)` | nunca es verdadero: preferir `NOT EXISTS` |
| `COALESCE(x, 0)` | reemplaza `NULL` por 0 |

## Consulta recursiva

```sql
CREATE TABLE vuelo (origen VARCHAR(10), destino VARCHAR(10));
INSERT INTO vuelo VALUES ('EZE', 'MAD'), ('MAD', 'ROM'), ('ROM', 'ATH');

WITH RECURSIVE llega (origen, destino) AS (
    SELECT origen, destino FROM vuelo            -- caso base
    UNION                                        -- sin ALL: corta los ciclos
    SELECT l.origen, v.destino                   -- un paso más
    FROM llega l JOIN vuelo v ON l.destino = v.origen
)
SELECT * FROM llega WHERE origen = 'EZE';
```

## Funciones (PL/pgSQL)

```sql
CREATE OR REPLACE FUNCTION total_editorial(p_cod INT) RETURNS DECIMAL AS $$
DECLARE
    v_total DECIMAL := 0;
    v_fila  RECORD;
BEGIN
    FOR v_fila IN SELECT precio FROM libro WHERE cod = p_cod LOOP
        v_total := v_total + COALESCE(v_fila.precio, 0);
    END LOOP;

    IF v_total = 0 THEN
        RAISE NOTICE 'La editorial % no tiene libros con precio', p_cod;
    END IF;
    RETURN v_total;
END;
$$ LANGUAGE plpgsql;

SELECT total_editorial(1);
```

| Necesito | Sintaxis |
|---|---|
| Guardar una consulta en variables | `SELECT a, b INTO v_a, v_b FROM …` |
| Saber si encontró algo | `IF NOT FOUND THEN` |
| Tipo de una columna o fila | `libro.precio%TYPE`, `libro%ROWTYPE` |
| Llamar sin usar el resultado | `PERFORM funcion(x);` |
| Cortar con error | `RAISE EXCEPTION 'mensaje %', v;` |
| Atrapar errores | `EXCEPTION WHEN unique_violation THEN …` |

Los parámetros y variables no deben llamarse igual que las columnas: conviene el prefijo `p_` o `v_`.

## Triggers

```sql
CREATE OR REPLACE FUNCTION fn_validar_precio() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'UPDATE' AND NEW.precio > OLD.precio * 2 THEN
        RAISE EXCEPTION 'El precio no puede más que duplicarse';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_validar_precio
BEFORE INSERT OR UPDATE ON libro
FOR EACH ROW EXECUTE FUNCTION fn_validar_precio();
```

| | `BEFORE` | `AFTER` |
|---|---|---|
| Sirve para | validar o cambiar `NEW` | auditar o tocar otras tablas |
| `RETURN NULL` | cancela la operación en esa fila | se ignora |

`INSERT` sólo tiene `NEW`, `DELETE` sólo tiene `OLD` (y en `BEFORE` hay que devolver `OLD`) y `UPDATE` tiene los dos.

> [!note]
> Las clases usan `EXECUTE PROCEDURE`, la forma anterior. PostgreSQL acepta las dos.

## Transacciones

```sql
BEGIN;
UPDATE libro SET precio = 90 WHERE isbn = 10;
SAVEPOINT antes;
DELETE FROM libro WHERE isbn = 11;
ROLLBACK TO antes;     -- deshace sólo el DELETE
COMMIT;
```

---

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (BD)**

- [BD clase 7 SQL DDL y DML](BD%20clase%207%20SQL%20DDL%20y%20DML.md) — DDL y DML
- [BD clase 8 SQL consultas](BD%20clase%208%20SQL%20consultas.md) — consultas, joins y subconsultas
- [BD clase 9 SQL avanzado consultas](BD%20clase%209%20SQL%20avanzado%20consultas.md) — recursión
- [BD clase 13 SQL PSM](BD%20clase%2013%20SQL%20PSM.md) — funciones
- [BD clase 14 triggers](BD%20clase%2014%20triggers.md) — triggers
- [BD clase 16 programacion embebida](BD%20clase%2016%20programacion%20embebida.md) — transacciones y SQL embebido
- [TODO](TODO.md) — TP resuelto con funciones y triggers

<!-- notas-relacionadas:fin -->
