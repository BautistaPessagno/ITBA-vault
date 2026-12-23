# CLAUDE.md

Guía para agentes que trabajan en este vault.

## Qué es esto

Un vault de Obsidian con **apuntes universitarios** (ITBA): notas de clase, prácticas,
resúmenes de parcial/final, TPs y guías de ejercicios.

El vault **crece cada cuatrimestre**: se agregan materias, se archivan otras, y los temas
cambian. Por eso este archivo describe **convenciones**, no un inventario. Nunca asumas
qué materias existen — averigualo (ver abajo).

## Antes de responder

Para cualquier pregunta teórica, académica o técnica, **buscá primero en el vault**
antes de contestar desde conocimiento general. Si existe una nota del tema, esa es la
fuente de verdad: refleja cómo lo dio *esta* cátedra, con su notación y su recorte.
Si el vault y tu conocimiento general difieren, decilo explícitamente en vez de elegir
en silencio.

## Cómo descubrir el estado actual del vault

No hay una lista fija de materias. Derivala en el momento:

1. **Materias existentes** → los archivos `Categories/*.base`. Casi todos son una materia,
   con dos excepciones: `ITBA.base` (vista global) y cualquier `.base` temático o de índice
   (p. ej. `OSI.base`, `Materias.base`) — estos no representan una materia en sí.
2. **Materia de una nota** → la propiedad `Materia` de su frontmatter, que apunta al
   `.base` correspondiente.
3. **Notas de una materia** → las que linkean a ese `.base`.
4. **Temas cubiertos** → la propiedad `temas` del frontmatter, más los headings.
5. **Resumen + cuatrimestre de cada materia** → `Categories/Materias.base` (ver abajo).

Un `grep` sobre `^Materia:` en la raíz da el censo completo en una pasada.

### `Categories/Materias.base`

Índice de materias con cuatrimestre y año de cursada. Cada materia tiene **una** nota
`Materia - <Nombre>.md` en la raíz con:

```yaml
---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[<materia>.base|<alias>]]"
Cuatrimestre: "1C"   # o "2C"
Año: 2026
temas:
  - <tema principal 1>
  - <tema principal 2>
---
# Materia - <Nombre>

Resumen MUY breve (2-3 líneas) de los temas de la materia.

[Materias.base](Categories/Materias.base)
```

El link a `Materias.base` en el cuerpo es lo que hace que la nota entre en ese índice
(mismo mecanismo que cualquier otro `.base`). `Materias.base` agrupa por una fórmula
`Año + " - " + Cuatrimestre` — **el año va primero** para que el orden alfabético
coincida con el orden cronológico (si se agrupara por `Cuatrimestre + Año`, "2C 2024"
ordenaría antes que "1C 2026", que es incorrecto).

Al agregar una materia nueva, creá también su nota `Materia - <Nombre>.md`.

## Organización

**Estructura plana, bottom-up** (estilo Steph Ango): las notas de contenido viven en la
**raíz del vault**, nunca en subcarpetas. La organización es por propiedades de
frontmatter y por links, no por carpetas.

Carpetas administrativas — **no poner notas de contenido acá**:
`_Claude/`, `_Material/`, `Attachments/`, `Excalidraw/`, `Templates/`, `Categories/`

### `_Material/`

Archivos fuente de la cursada, **no notas**: PDFs de teóricas, guías, prácticas, exámenes y
cronogramas, en una subcarpeta por materia. Es la fuente primaria para completar o
verificar una nota contra lo que dio la cátedra.

- Los nombres de las subcarpetas son heredados y **no coinciden** con los `.base`
  (p. ej. `criptografia_&_seguridad/` ↔ `Criptografía y Seguridad.base`). Resolvé la
  materia por similitud, no por igualdad exacta.
- Los libros, lecturas y apuntes de referencia de cada materia quedan siempre acá, en
  `<materia>/bibliografia/`, aunque la materia haya terminado. No se borran al archivar.
- Del resto, sólo queda acá el material de lo que está en uso. El de las materias terminadas está en el
  pendrive `KINGSTON`, en `/Volumes/KINGSTON/ITBA/Pasados/A<año>C<cuatri>/` (p. ej. `A4C1` =
  2C 2026, `A3C2` = 1C 2026). Cada nota `Materia - <Nombre>.md` dice dónde está el suyo. Si el
  pendrive no está conectado, avisá en vez de asumir que el material no existe.
- No está versionado (está en `.gitignore`): lo que se borre o pise acá no se recupera con
  git. No borres ni renombres archivos de `_Material/` sin pedirlo.
- Puede haber archivos que están solo en la nube (no descargados). Si uno no se puede
  leer, avisá en vez de asumir que está vacío.
- Los proyectos de código de la facultad (repos de TPs) viven **fuera del vault**, en
  `~/Desktop/proyectos_itba/`. No los traigas al vault.

## Frontmatter

Contrato mínimo de toda nota de contenido:

```yaml
---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[<materia>.base|<alias>]]"
temas:
  - <tema>
---
```

- `categories` incluye siempre `ITBA.base` — es lo que la hace aparecer en la vista global.
- `Materia` apunta al `.base` de la materia. **El alias después del `|` no es estable**
  (hay variantes históricas y espacios de más); parseá el nombre del `.base`, no el alias.
- `temas` alimenta la búsqueda y el repaso. Vale la pena que sea generoso.
- Campos opcionales que aparecen en notas existentes: `Tags`, `Created`, `Cuatri`.

## Links

- **En el cuerpo de la nota, links Markdown** con path relativo a la nota y los espacios
  como `%20`: `[DNS](3.%20Protos%20-%20DNS.md)`, `[alias](Nota.md#Un%20heading)`,
  `![](Attachments/Pasted%20image%2020260305194701.png)`, `![imagen|300](Attachments/x.png)`
  para fijar el ancho. Así los links funcionan igual en Obsidian y en GitHub.
- **En el frontmatter, wikilinks** (`"[[ITBA.base|ITBA]]"`). Es la única excepción:
  Obsidian solo reconoce wikilinks dentro de propiedades, y los `.base` filtran por esos
  links. Pasarlos a Markdown vacía todas las vistas.
- No uses `[[...]]` en el cuerpo. Obsidian ya está configurado para generar links Markdown
  relativos (`useMarkdownLinks` y `newLinkFormat: relative` en `.obsidian/app.json`).

## Crear notas

1. Ubicarla en la **raíz**.
2. Partir del template `Templates/Nota de Clase.md`.
3. Completar `categories`, `Materia` y `temas`.
4. **Escribir en español**, salvo que estés editando una nota que ya está en inglés.
5. Linkear al `.base` de la materia en el cuerpo para que aparezca en esa vista.
6. Agregar el bloque de notas relacionadas (abajo).

## Organizar por contenido, no por examen

Las notas permanentes se ordenan por **tema**. No crees notas permanentes por parcial, final o
defensa: la teoría va a la nota del tema, los ejercicios a la práctica (agrupados por tipo) y los
V/F a un bloque "Preguntas de repaso" del tema. Los planes de estudio y fechas no se guardan.

Al terminar una materia:

1. Integrar lo que quedó en notas de examen y archivar los originales en `notas-parciales/`,
   dentro de la carpeta de la materia en el Kingston.
2. Completar `Materia - <Nombre>.md`: resumen por tema, índice de clases, "Qué usar según el
   problema" y "Material archivado". Molde: `Materia - TLA.md`.
3. Si la materia tiene muchos comandos o fórmulas, armar una nota de cheatsheet
   (molde: `Protos - Cheatsheet de comandos.md`).

## Notas relacionadas

Cada nota de contenido termina con un bloque delimitado por marcadores:

```markdown
---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (<Materia>)**

- [Nota vecina](Nota%20vecina.md) — razón corta

**Otras materias**

- **<Materia>**  [Nota de otra materia](Nota%20de%20otra%20materia.md) — qué concepto comparten

<!-- notas-relacionadas:fin -->
```

Reglas:

- **Todo link lleva una razón verificable.** Indicá si es clase pasada, próxima clase,
  continuación de un tema o una mención concreta. Nombrá el tema y comprobá que el destino
  realmente lo desarrolla.
- Los links cruzados llevan la materia en negrita adelante, porque los nombres de nota
  no siempre dejan claro de qué materia son.
- Los marcadores HTML existen para que el bloque sea **regenerable**: reemplazá lo que
  está entre ellos, nunca lo apilas ni tocás el contenido de arriba.
- Obsidian ya muestra backlinks, así que no hace falta que cada link tenga su recíproco
  explícito. Priorizá el sentido en que uno realmente navegaría.

Relaciones permitidas:

1. **Clase pasada.** La anterior en una secuencia comprobada de la cursada.
2. **Próxima clase.** La siguiente en esa secuencia. Un salto de numeración o la ausencia
   de otros apuntes no permite suponer que dos clases fueron consecutivas.
3. **Retoma o continúa un tema.** En la misma materia o en otra, con el mismo concepto y
   significado. Incluye teoría, práctica, resumen y TP cuando trabajan ese contenido.
4. **Menciona un tema de otra nota.** El cuerpo usa o menciona un concepto que el destino
   explica. Identificá el pasaje pertinente en ambas notas antes de enlazarlas.

Para auditar o agregar relaciones, leé el contexto de origen y destino, no solo títulos,
tags o palabras coincidentes. Si el contenido decisivo está en una imagen, revisala.
Compartir una palabra, sigla, herramienta, formato de apunte o materia no alcanza.
Tampoco una analogía que podría inventarse entre dos temas distintos.

Conservá diferencias de significado: por ejemplo, MAC de control de acceso y MAC
criptográfico no son el mismo concepto. Una aclaración de vocabulario puede quedar como
texto sin crear un enlace. Un árbol de decisión tampoco debe presentarse como un BST:
si se enlaza por la estructura binaria, esa estructura debe ser el tema explícito del enlace.

Priorizá pocas relaciones justificadas. Si falta evidencia, omití la conexión; si una nota
no se puede leer, registrá el pendiente sin asumir que está vacía. Evitá destinos repetidos
dentro del bloque. La navegación al índice de materia se resuelve con sus links .base,
sin agregarla como una relación conceptual. Un bloque sin enlaces es válido.

## Archivos `.base`

Formato Obsidian Bases. `Categories/ITBA.base` filtra por `file.hasLink("ITBA.base")`;
cada base de materia filtra por `file.hasLink("<materia>.base")`. Si creás una materia
nueva, creá su `.base` en `Categories/` siguiendo uno existente como molde.

## Al terminar

Después de crear, mover o borrar notas, revisá si hay que actualizar:

- los `.base` afectados,
- los bloques de notas relacionadas que apuntaban a una nota renombrada o borrada
  (un link roto es peor que un link faltante).
