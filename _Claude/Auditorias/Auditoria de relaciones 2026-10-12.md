# Auditoría de relaciones entre notas

Fecha: 12 de octubre de 2026.

Se revisaron 1018 enlaces de los bloques de notas relacionadas de 223 notas. Se modificaron 112 notas.

| Decisión | Cantidad |
|---|---:|
| Retirados | 155 |
| Corregidos | 56 |
| Conservados sin cambios | 799 |
| Pendientes de lectura | 8 |

## Criterio aplicado

Se mantienen clase pasada, próxima clase, continuación de un tema y menciones concretas a un tema desarrollado en otra nota. La coincidencia de palabras, una analogía posible, compartir herramientas o pertenecer a la misma materia no bastan. Teoría, práctica, resumen y TP se conectan cuando trabajan el mismo contenido.

Se retiraron los enlaces cuyo único propósito en el bloque era volver al índice de materia. La organización por propiedades y archivos .base se conserva. Tampoco se infiere una clase consecutiva cuando hay un salto de numeración sin evidencia de la secuencia.

## Hallazgos representativos

- Regresión logística con bipartición de grafos: analogía entre problemas distintos.
- Hash criptográfico, tablas hash y LSH: contrastes entre objetivos usados como justificación automática.
- SQL/PSM con funciones de C y esquema relacional con TAD: semejanzas generales sin una continuación desarrollada.
- HTTP con usabilidad web y propiedad intelectual con firma digital: conexiones añadidas por contexto amplio.
- Tests de SO con Java/JUnit: el apunte realmente desarrolla C/CuTest.
- Cifrado con AFD por un supuesto LFSR: el LFSR no aparece en la nota.
- Índices hash/B-tree con programación embebida: el destino no desarrolla esos índices.
- Conteo de claves con grafos completos: conexión válida, pero apuntaba a la nota equivocada. Se corrigió a Grafos Fundamentos.
- Autómata LR(0) con autómata de pila: se corrigió la razón para referirse a la pila del analizador, sin confundirla con el autómata de ítems.

## Alcance y límites

La auditoría cubre los 1018 enlaces de los bloques existentes en notas de la raíz. Se contrastaron sus razones con encabezados, pasajes pertinentes y algunas diapositivas incrustadas. Es una revisión de pertinencia de enlaces, no una validación completa de toda la teoría ni de todas las imágenes del vault. No se generaron relaciones para notas sin bloque.

Fuera de los bloques se corrigió el enlace al grafo completo en la clase 4 de Criptografía y se dejó sin hipervínculo la aclaración de los dos significados de MAC en la clase 6. Se conserva el texto de esa aclaración. Los demás enlaces del cuerpo no se regeneraron.

Terminologia ML.md declara 989 bytes, pero las lecturas devolvieron cero. Sus enlaces entrantes se conservaron como pendientes; el archivo no fue sobrescrito ni tratado como una nota vacía. Su propio contenido y posibles enlaces salientes quedan fuera de la revisión hasta que sea legible.

Los nombres de archivo en este informe son texto sin enlaces para evitar añadir al grafo las relaciones que se retiraron. El registro JSON adjunto conserva las 1018 decisiones y el texto original de cada relación. Durante la revisión se incorporaron cinco notas de Economía y cambios concurrentes en notas existentes; se conservaron esas ediciones y se revisaron también sus nuevos enlaces.

## Verificación final

- 863 enlaces restantes en los bloques revisados, incluidos los ocho pendientes de lectura.
- Ningún archivo destino inexistente ni destino duplicado dentro de esos bloques.
- Frontmatter y contenido previo preservados en las 112 notas modificadas, salvo las dos correcciones de enlaces contextuales documentadas.
- AGENTS.md y CLAUDE.md contienen los mismos criterios; sólo difieren en el título del archivo.

## Relaciones pendientes

- `ML Clase 2 - Datos, variables, overfitting y métricas.md` → `Terminologia ML.md`.
- `ML Clase 3 - EDA, Feature selection, Regularización y Métricas.md` → `Terminologia ML.md`.
- `ML Clase 4 - Regresión Logística y Métricas de Evaluación.md` → `Terminologia ML.md`.
- `ML Clase 6 - GDA y Naive Bayes.md` → `Terminologia ML.md`.
- `ML Clase 7 - Arboles de decision.md` → `Terminologia ML.md`.
- `ML Clase 9 - Aprendizaje Basado en Instancias.md` → `Terminologia ML.md`.
- `ML TP1 - Insurance.md` → `Terminologia ML.md`.
- `ML TP1 - Preguntas de defensa.md` → `Terminologia ML.md`.

## Detalle de cambios

### 1. Protos - introducción.md

- Retirado: `Clase 4 Intro transmisión Digital.md`. La introducción excluye la capa física; la codificación de línea no se retoma en este apunte.

### 2. Protos - HTTP.md

- Retirado: `HCI - Lineamientos Web.md`. HTTP y usabilidad web estudian problemas distintos; ninguna de estas notas desarrolla la conexión propuesta.

### 3. Protos - DNS.md

- Retirado: `EDA - Árboles.md`. La jerarquía de nombres DNS no retoma los BST, AVL o árboles B desarrollados en EDA.

### 5. Protos - Transporte.md

- Retirado: `EDA - Queue (Cola).md`. El buffer de retransmisión y la ventana de TCP no se presentan como la cola FIFO de EDA.
- Retirado: `TLA -Autómatas Finitos Determinísticos.md`. No se desarrolla una especificación de TCP como AFD reconocedor de lenguajes en estas notas.

### 7. Protos - Routing.md

- Corregido: `EDA - Grafos.md`. Las diapositivas muestran distancias y enlaces; se retira la afirmación de que desarrollan Dijkstra.

### 8. Protos - Enlace.md

- Retirado: `Clase 4 Intro transmisión Digital.md`. El apunte de enlace no desarrolla la codificación unipolar ni la transmisión serie/paralela que promete la justificación.

### Analisis Wireshark.md

- Corregido: `Red Practica.md`. La nota de Wireshark explica ICMP, no un análisis textual de ARP.
- Retirado: `Transporte Practica.md`. Las capturas anotadas corresponden a DHCP e ICMP; usar Wireshark también en transporte no establece continuidad temática.

### Assembler de Intel.md

- Corregido: `Seguimiento de Pila en C.md`. El destino explica SSP y canarios.

### BD clase 11 normalizacion parte 1.md

- Retirado: `BD clase 9 SQL avanzado consultas.md`. El salto de clase 9 a 11 no prueba que sean clases consecutivas; la numeración disponible no acredita clase pasada.

### BD clase 13 SQL PSM.md

- Retirado: `PI - Funciones en C.md`. Las funciones SQL/PSM y las funciones C tienen contratos y ejecución distintos; no hay una comparación o reutilización concreta en las notas.

### BD clase 14 triggers.md

- Retirado: `BD clase 16 programacion embebida.md`. El salto de clase 14 a 16 no acredita que sean clases consecutivas.

### BD clase 16 programacion embebida.md

- Retirado: `BD clase 14 triggers.md`. El salto de clase 14 a 16 no acredita que sean clases consecutivas.
- Retirado: `EDA - Hashing.md`. La clase de programación embebida menciona índices, pero no desarrolla índices hash ni B-tree.
- Retirado: `EDA - Árboles.md`. La clase de programación embebida menciona índices, pero no desarrolla índices hash ni B-tree.
- Corregido: `PI - Struct y Union en C.md`. El ejemplo concreto es SQLCA; las variables host no se declaran como structs.
- Retirado: `Threads.md`. Aislamiento de transacciones y modelos de threads no son el mismo tema; la relación no se desarrolla en estas notas.

### BD clase 3 modelo relacional.md

- Retirado: `PI - TAD en C.md`. Un esquema relacional y un TAD en C son conceptos distintos; se los vinculaba por una analogía de estructura e interfaz.

### BD clase 8 SQL consultas.md

- Retirado: `POO - Streams y Lambdas.md`. La correspondencia filter/map y WHERE/SELECT es una analogía añadida, no una continuación desarrollada por estas notas.
- Retirado: `TLA -Expresiones Regulares.md`. LIKE usa patrones SQL; el apunte no retoma las expresiones regulares formales ni su construcción de autómatas.

### BD clase 9 SQL avanzado consultas.md

- Retirado: `BD clase 11 normalizacion parte 1.md`. El salto de clase 9 a 11 no prueba que sean clases consecutivas; no se conserva una próxima clase inferida de los archivos disponibles.
- Corregido: `EDA - Grafos.md`. Se conserva la referencia concreta a caminos, sin presentar SQL recursivo como Dijkstra.
- Retirado: `PI - Recursividad en C.md`. La recursión de consultas por punto fijo no retoma el mecanismo de llamadas recursivas y stack frames de C.

### BIND - Configuracion de Zonas DNS.md

- Retirado: `File System.md`. Que BIND guarde archivos de zona no retoma asignación de bloques, inodos ni consistencia del sistema de archivos.

### Clase 3 - Criptografia - MACs y modo autenticado.md

- Retirado: `Materia - Criptografía y Seguridad.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Corregido: `Practica 1 - criptografia y seguridad.md`. La práctica 1 define tipos de ataque; no es una práctica de MACs.
- Retirado: `Guia 1 - criptografia y seguridad.md`. La guía enlazada resuelve cifrados clásicos; no practica MAC, CCA o cifrado autenticado.
- Retirado: `EDA - Hashing.md`. Hash de tablas y hash criptográfico tienen requisitos distintos; la razón era únicamente un contraste entre usos de la palabra.
- Corregido: `9. Protos - SSH.md`. Se elimina la atribución de una negociación HMAC-SHA-2 no desarrollada en el texto de destino.
- Corregido: `2. Protos - HTTP.md`. La clase de HTTP no desarrolla todos los algoritmos y restricciones de TLS 1.3 citados en la razón anterior.

### Clase 3 ASM y C.md

- Corregido: `Seguimiento de Pila en C.md`. El contenido real del destino es protección del stack.
- Corregido: `PI - Funciones en C.md`. PI explica el pasaje por valor; las convenciones de máquina se desarrollan en Arqui.

### Clase 4 - Criptografía - Cifrado asimétrico y Firma digital.md

- Retirado: `Materia - Criptografía y Seguridad.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Retirado: `Practica 1 - criptografia y seguridad.md`. La práctica 1 es sobre cifrados clásicos y modelos de ataque; no practica RSA, Diffie-Hellman ni firmas.
- Corregido: `Discrete Math - Grafos Fundamentos.md`. El grafo completo y la suma de grados están en Fundamentos, no en Caminos y Conexidad.
- Corregido: `9. Protos - SSH.md`. Se conserva el tema común sin atribuir al destino una explicación detallada del DH autenticado.
- Corregido: `2. Protos - HTTP.md`. Se acota el enlace al tema efectivamente mencionado en HTTP.
- Corregido: `4. Protos - MAIL.md`. Se conserva la aplicación concreta de firma digital sin añadir detalles de implementación no comprobados en el destino.
- Retirado: `Derecho - U5 Propiedad Intelectual, Marcas y Patentes.md`. La propiedad intelectual y el régimen de firma digital son materias jurídicas diferentes; la referencia se apoyaba en una analogía de registros y confianza.

### Clase 4 Intro transmisión Digital.md

- Retirado: `8. Protos - Enlace.md`. La nota desarrolla codificación y E/S de la computadora; los enlaces añaden una aplicación a frames y hubs que los destinos no explican.
- Retirado: `Hub.md`. La nota desarrolla codificación y E/S de la computadora; los enlaces añaden una aplicación a frames y hubs que los destinos no explican.

### Clase 6 - Criptografía - Políticas y control de acceso.md

- Retirado: `Clase 3 - Criptografia - MACs y modo autenticado.md`. MAC significa control mandatorio en esta clase y código de autenticación en la clase 3. La aclaración de vocabulario queda en el cuerpo, pero no justifica una relación temática adicional.

### Cripto - Bibliografía.md

- Retirado: `Materia - Criptografía y Seguridad.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### Cripto - Resumen Primer Parcial.md

- Retirado: `Materia - Criptografía y Seguridad.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Retirado: `EDA - Hashing.md`. La comparación entre hash criptográfico y hash de tabla no es una continuación del mismo tema.
- Corregido: `2. Protos - HTTP.md`. Se elimina la atribución de pre-master y Finished al apunte de HTTP.
- Corregido: `9. Protos - SSH.md`. La relación se acota al contenido comprobable en el apunte de SSH.

### Cripto - Resumen Teórico Primer Parcial.md

- Retirado: `Materia - Criptografía y Seguridad.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Corregido: `ML Clase 6 - GDA y Naive Bayes.md`. Bayes está mencionado en el cuerpo y explicado en la clase de ML; no se equiparan secreto perfecto y clasificación.
- Retirado: `EDA - Hashing.md`. La justificación compara dos funciones hash de objetivos distintos, sin una continuación temática.
- Corregido: `2. Protos - HTTP.md`. Se limita al tema presente en el apunte HTTP.
- Corregido: `9. Protos - SSH.md`. Se retira la explicación detallada de DH efímero no desarrollada en el texto de destino.
- Corregido: `Discrete Math - Grafos Fundamentos.md`. El destino correcto define Kₙ y el conteo de aristas.

### Criptografia y seguridad Clase 2 - Cifrado.md

- Retirado: `Materia - Criptografía y Seguridad.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Retirado: `Guia 1 - criptografia y seguridad.md`. La guía de cifrados clásicos no continúa el desarrollo de OTP, seguridad computacional y modos de bloque de esta clase.
- Corregido: `Practica 1 - criptografia y seguridad.md`. Se reemplaza la etiqueta imprecisa de práctica asociada por el concepto compartido.
- Retirado: `9. Protos - SSH.md`. El enlace atribuye al apunte SSH una negociación concreta de AES-CTR/AES-CBC que no desarrolla su texto.
- Corregido: `2. Protos - HTTP.md`. El cuerpo menciona TLS y RC4; no se atribuye ese desarrollo al destino.
- Retirado: `TLA -Autómatas Finitos Determinísticos.md`. No hay LFSR ni sección 6.1 con ese contenido en la nota; el vínculo con AFD fue inventado.

### Criptografia y seguridad intro.md

- Retirado: `Materia - Criptografía y Seguridad.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### Curva de Titulacion.md

- Retirado: `Equilibrio de precipitacion.md`. La curva estudiada es una titulación ácido-base; ninguna de las dos notas desarrolla titulación por precipitación.

### DNS.md

- Retirado: `EDA - Árboles.md`. Una jerarquía de dominios no retoma los árboles de búsqueda que desarrolla el destino.

### Derecho - Casos de Marcas y Patentes.md

- Retirado: `Materia - Derecho.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Corregido: `Derecho - U4 Fondo de Comercio, Seguros, Bolsa y Concursos.md`. Se elimina la identificación entre protección marcaria en los fallos y valor llave.
- Corregido: `Economia - Resumen Microeconomía.md`. La nota de oferta y demanda no desarrolla monopolio; el resumen de microeconomía sí.

### Derecho - Resumen Primer Parcial.md

- Retirado: `Materia - Derecho.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Retirado: `Economia Intro.md`. La introducción de Economía no desarrolla laissez-faire ni Estado Benefactor; se estaba agregando una analogía histórica.
- Retirado: `Intro - PAW.md`. Intro PAW no desarrolla licencias, autoría o titularidad del software; que allí se programe no justifica el enlace.

### Derecho - U3 Persona, Obligaciones y Responsabilidad Civil.md

- Retirado: `Materia - Derecho.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### Derecho - U4 Fondo de Comercio, Seguros, Bolsa y Concursos.md

- Retirado: `Materia - Derecho.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Retirado: `Economia - Oferta, Demanda y Mercado.md`. Las razones añaden valuación del valor llave e intermediación comercial que los apuntes económicos enlazados no desarrollan.
- Retirado: `Economia Intro.md`. Las razones añaden valuación del valor llave e intermediación comercial que los apuntes económicos enlazados no desarrollan.

### Derecho - U5 Propiedad Intelectual, Marcas y Patentes.md

- Retirado: `Intro - PAW.md`. La nota PAW trata arquitectura web, no propiedad intelectual ni titularidad de código.
- Corregido: `Economia - Resumen Microeconomía.md`. El concepto está desarrollado en el resumen de microeconomía, no en el apunte de oferta y demanda.

### Derecho - U8 Defensa del Consumidor.md

- Retirado: `Materia - Derecho.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### Discrete Math - Coloreo.md

- Retirado: `EDA - Grafos.md`. Los destinos no desarrollan coloreo; tener grafos o estrategias algorítmicas generales no demuestra esa continuación.
- Retirado: `EDA - Tipos de Algoritmos y Heurísticas.md`. Los destinos no desarrollan coloreo; tener grafos o estrategias algorítmicas generales no demuestra esa continuación.

### Discrete Math - Planaridad.md

- Retirado: `EDA - Grafos.md`. El apunte de EDA desarrolla representaciones y Dijkstra, sin un tratamiento de planaridad.

### Discrete Math - Árboles y Recorridos.md

- Corregido: `EDA - Grafos.md`. Ambas notas desarrollan matrices; EDA Grafos no desarrolla árboles generadores.
- Corregido: `EDA - Árboles.md`. Se acota la continuidad a la estructura, sin equiparar todos los árboles con BST.
- Retirado: `File System.md`. La nota de File System no continúa las propiedades de árboles o recorridos desarrolladas en Discrete Math.

### EDA - Algoritmos y Complejidad.md

- Corregido: `TLA -Máquina de Turing (Parte 2).md`. EDA explica complejidad asintótica; la clasificación de problemas está desarrollada en TLA.

### EDA - Grafos.md

- Corregido: `7. Protos - Routing.md`. Se conserva el problema compartido sin atribuir el algoritmo de Dijkstra a las diapositivas de Protos.
- Corregido: `TLA -Análisis Semántico.md`. El orden topológico está en TLA; no se atribuye ese algoritmo al apunte de EDA.

### EDA - Hashing.md

- Retirado: `BD clase 16 programacion embebida.md`. El destino no desarrolla índices hash.

### EDA - Queue (Cola).md

- Retirado: `5. Protos - Transporte.md`. La ventana de TCP y sus buffers no están desarrollados como una cola FIFO en los apuntes enlazados.
- Corregido: `Scheduling.md`. Una cola de prioridad no es una cola FIFO; se conserva únicamente el caso FCFS.

### EDA - Stack.md

- Corregido: `Seguimiento de Pila en C.md`. Se indica el contenido real del destino, que no es una explicación general de stack frames.

### EDA - Tipos de Algoritmos y Heurísticas.md

- Retirado: `Discrete Math - Coloreo.md`. La nota de coloreo no presenta algoritmos greedy ni backtracking de coloreo.

### EDA - Árboles.md

- Retirado: `BD clase 16 programacion embebida.md`. La clase de BD no desarrolla índices B-tree.
- Retirado: `3. Protos - DNS.md`. Una jerarquía DNS, un directorio y un árbol de derivación no retoman los invariantes de búsqueda o balanceo de BST, AVL y B-tree del apunte.
- Retirado: `File System.md`. Una jerarquía DNS, un directorio y un árbol de derivación no retoman los invariantes de búsqueda o balanceo de BST, AVL y B-tree del apunte.
- Retirado: `TLA -Análisis Sintáctico.md`. Una jerarquía DNS, un directorio y un árbol de derivación no retoman los invariantes de búsqueda o balanceo de BST, AVL y B-tree del apunte.

### Economia - Guía de resolución de Microeconomía.md

- Retirado: `Materia - Economia.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### Economia - La cadena de distribución dejó de funcionar.md

- Corregido: `Economia - Macro Clase 3 - Política Monetaria.md`. El desarrollo está en Política Monetaria; la introducción sólo enumera el bloque.
- Retirado: `Economia - Oferta, Demanda y Mercado.md`. El artículo sobre crédito no plantea un modelo de vaciado del mercado de fondos prestables; esa interpretación fue añadida por la relación.
- Retirado: `Materia - Economia.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### Economia - La empresa y la información contable.md

- Retirado: `Derecho - U3 Persona, Obligaciones y Responsabilidad Civil.md`. La separación contable del ente y la personalidad jurídica no son equivalentes; la nota contable no plantea esa comparación.

### Economia - Macro Clase 3 - Política Monetaria.md

- Corregido: `Economia - Oferta, Demanda y Mercado.md`. Se conserva la herramienta concreta compartida, sin equiparar el mercado de dinero con cualquier mercado de bienes.
- Corregido: `Economia - Resumen Microeconomía.md`. Se elimina la analogía general entre trade-off financiero y microeconomía.
- Retirado: `Materia - Economia.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### Economia - Macro Clase 4 - Oferta y Demanda Agregada y Sector Externo.md

- Corregido: `Economia - Oferta, Demanda y Mercado.md`. El nexo corresponde al análisis de comercio de §8, no a equiparar curvas micro con OA–DA.
- Retirado: `Economia - La cadena de distribución dejó de funcionar.md`. El artículo sobre crédito no desarrolla el modelo de restricción externa de esta clase; el vínculo era contexto general.
- Retirado: `Materia - Economia.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### Economia - Oferta, Demanda y Mercado.md

- Retirado: `Materia - Economia.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### Economia - Resumen Microeconomía.md

- Retirado: `Materia - Economia.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### Economia - Resumen Primer Parcial.md

- Retirado: `Materia - Economia.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### Economia Intro.md

- Retirado: `Materia - Economia.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### El Derecho constitucional.md

- Corregido: `Intro Derecho.md`. Se fusionan los dos enlaces a Intro Derecho.
- Retirado: `Intro Derecho.md`. Destino duplicado dentro del mismo bloque; se integra su justificación en el primer enlace.
- Retirado: `Materia - Derecho.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Retirado: `Economia Intro.md`. Los destinos no desarrollan constitucionalismo social ni publicidad de actos de gobierno; las relaciones agregaban analogías.
- Retirado: `HCI - Lineamientos Web.md`. Los destinos no desarrollan constitucionalismo social ni publicidad de actos de gobierno; las relaciones agregaban analogías.

### Entorno de desarrollo.md

- Retirado: `Test Unitario-GitHub Workflow.md`. Compartir herramientas de trabajo o configuración de entorno no acredita continuación de los trucos de Bash del apunte.
- Retirado: `Introduccion Practica.md`. Compartir herramientas de trabajo o configuración de entorno no acredita continuación de los trucos de Bash del apunte.

### Equilibrio de precipitacion.md

- Retirado: `Curva de Titulacion.md`. Ninguna de las dos notas desarrolla titulación por precipitación.

### File System.md

- Retirado: `Clase 4 Intro transmisión Digital.md`. El apunte de FS estudia bloques, inodos y consistencia; las relaciones añadían conexiones generales con buses y árboles de búsqueda.
- Retirado: `EDA - Árboles.md`. El apunte de FS estudia bloques, inodos y consistencia; las relaciones añadían conexiones generales con buses y árboles de búsqueda.

### HCI - Lineamientos Web.md

- Retirado: `2. Protos - HTTP.md`. La usabilidad web no retoma el protocolo HTTP.

### Hub.md

- Retirado: `Router.md`. La nota de hub no retoma ruteo ni codificación unipolar; los enlaces sólo yuxtaponían dispositivos y señales.
- Retirado: `Clase 4 Intro transmisión Digital.md`. La nota de hub no retoma ruteo ni codificación unipolar; los enlaces sólo yuxtaponían dispositivos y señales.

### ISP (Internet Service Provider).md

- Retirado: `7. Protos - Routing.md`. La definición de ISP no desarrolla ruteo entre proveedores ni asignación de direcciones.
- Retirado: `6. Protos - Red.md`. La definición de ISP no desarrolla ruteo entre proveedores ni asignación de direcciones.

### Integrados Compuertas y decodificadores.md

- Retirado: `TLA -Autómatas Finitos Determinísticos.md`. El apunte trata compuertas y decodificación combinacional, no un circuito secuencial que implemente un AFD.

### Intro Derecho.md

- Retirado: `Materia - Derecho.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Retirado: `Economia Intro.md`. La frontera derecho público/privado no equivale a una teoría de intervención estatal; Economía Intro no desarrolla esa comparación.

### Intro Sistemas Operativos(Paginación).md

- Retirado: `Memory Management.md`. Memory Management desarrolla asignadores de memoria física, no los algoritmos de reemplazo de páginas prometidos. El enlace a Memoria ya cubre estos últimos.

### Introduccion Practica.md

- Retirado: `Entorno de desarrollo.md`. VM y snapshots no continúan los trucos de Bash de la nota destino.

### ML Clase 1 - Machine Learning Intro.md

- Retirado: `Materia - Machine Learning.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Retirado: `Resumen MNA.md`. La introducción clasifica tipos de aprendizaje; no desarrolla SVD ni cuadrados mínimos. El enlace anticipaba un fundamento remoto.

### ML Clase 2 - Datos, variables, overfitting y métricas.md

- Retirado: `Materia - Machine Learning.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Corregido: `Resumen MNA.md`. Se evita afirmar que la clase de ML deriva unas ecuaciones normales que no presenta.

### ML Clase 3 - EDA, Feature selection, Regularización y Métricas.md

- Retirado: `Materia - Machine Learning.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Retirado: `Resumen MNA.md`. El apunte no deriva Ridge mediante ecuaciones normales ni desarrolla SVD/PCA; la relación añadía esas derivaciones.

### ML Clase 4 - Regresión Logística y Métricas de Evaluación.md

- Retirado: `ML TP1 - Insurance.md`. Un TP de regresión Insurance no continúa el clasificador logístico por el hecho de tener otro tipo de target.
- Retirado: `Materia - Machine Learning.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Retirado: `Resumen MNA.md`. Resumen MNA no desarrolla gradiente ni Newton; tampoco se deriva ese entrenamiento en la clase enlazante.
- Retirado: `Discrete Math - Grafos Fundamentos.md`. La separación por un hiperplano y la bipartición o coloreo de grafos son problemas distintos.

### ML Clase 6 - GDA y Naive Bayes.md

- Retirado: `Materia - Machine Learning.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Retirado: `Criptografia y seguridad Clase 2 - Cifrado.md`. El vínculo con secreto perfecto introduce una comparación de objetivos; no es una continuación de los modelos generativos estudiados.
- Corregido: `Resumen MNA.md`. Se conserva el requisito algebraico presente en ambas notas; se retiran afirmaciones añadidas sobre el solver de sklearn.

### ML Clase 7 - Arboles de decision.md

- Retirado: `Materia - Machine Learning.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Corregido: `EDA - Árboles.md`. Un árbol de decisión no es un BST; el enlace sólo remite a la estructura binaria definida en el destino.
- Retirado: `Discrete Math - Árboles y Recorridos.md`. Discrete Math Árboles no desarrolla árboles binarios ni la cota de 2^d hojas prometida.

### ML Clase 8 - SVM.md

- Corregido: `ML Clase 9 - Aprendizaje Basado en Instancias.md`. Se conserva la secuencia y se retira la analogía entre vecinos y vectores de soporte.
- Retirado: `ML Clase 6 - GDA y Naive Bayes.md`. Ser otro clasificador no acredita una continuación; esta nota no desarrolla GDA ni una comparación con él.
- Retirado: `Materia - Machine Learning.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### ML Clase 9 - Aprendizaje Basado en Instancias.md

- Corregido: `ML Clase 8 - SVM.md`. Se conserva la secuencia sin presentar el kernel RBF como equivalente a weighted k-NN.
- Retirado: `Materia - Machine Learning.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Corregido: `EDA - Árboles.md`. La clase menciona explícitamente BST; se elimina la equiparación del balanceo de KD-Trees con las rotaciones de AVL.
- Retirado: `EDA - Hashing.md`. Las razones contrastaban los objetivos de LSH, hashing de tablas y hash criptográfico. Compartir el nombre hash no acredita la continuidad propuesta.
- Retirado: `Cripto - Resumen Teórico Primer Parcial.md`. Las razones contrastaban los objetivos de LSH, hashing de tablas y hash criptográfico. Compartir el nombre hash no acredita la continuidad propuesta.
- Corregido: `Resumen MNA.md`. Se conserva el fundamento explícito y se elimina la anticipación de SVD para PCA.

### ML TP1 - Insurance.md

- Retirado: `Materia - Machine Learning.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Corregido: `Resumen MNA.md`. Se elimina la derivación añadida de Ridge y se conserva el problema algebraico presente en el TP.

### Mail Practica.md

- Retirado: `Direccionamiento y HTTP - Practica.md`. Usar nc en dos prácticas no demuestra que una continúe el protocolo estudiado por la otra.

### Memoria Cache.md

- Corregido: `Intro Sistemas Operativos(Paginación).md`. El destino desarrolla TLB; se especifica qué se almacena para distinguirlo de la caché de datos.
- Corregido: `Memoria.md`. Se conserva el algoritmo compartido, no la coincidencia de la palabra memoria.

### Memoria.md

- Corregido: `Memoria Cache.md`. Ambas notas desarrollan los mismos algoritmos de reemplazo para recursos diferentes.

### Memory Management.md

- Retirado: `PI - Punteros en C.md`. PI Punteros no desarrolla malloc/free ni el heap que promete esta relación.

### PI - Funciones en C.md

- Retirado: `Seguimiento de Pila en C.md`. La nota de pila trata canarios, no desarrolla las convenciones prometidas; SQL/PSM no continúa el mecanismo de funciones C.
- Retirado: `BD clase 13 SQL PSM.md`. La nota de pila trata canarios, no desarrolla las convenciones prometidas; SQL/PSM no continúa el mecanismo de funciones C.

### PI - Punteros en C.md

- Retirado: `Seguimiento de Pila en C.md`. Los destinos no desarrollan punteros a variables locales como promete la relación; PI Punteros tampoco desarrolla malloc/free.
- Retirado: `Memory Management.md`. Los destinos no desarrollan punteros a variables locales como promete la relación; PI Punteros tampoco desarrolla malloc/free.

### PI - Recursividad en C.md

- Retirado: `Seguimiento de Pila en C.md`. Seguimiento de Pila en C trata stack smashing y canarios, no llamadas recursivas.

### PI - Struct y Union en C.md

- Corregido: `BD clase 16 programacion embebida.md`. La conexión verificable es SQLCA; se retira la atribución genérica a todas las variables host.
- Retirado: `POO - Enums.md`. La nota de Struct y Union no contiene enum en C.

### POO - Enums.md

- Retirado: `PI - Struct y Union en C.md`. El destino Struct y Union no desarrolla enum en C, aunque la nota Java lo mencione.

### POO - Introduccion a Java.md

- Retirado: `Test Unitario-GitHub Workflow.md`. El destino es sobre tests en C y CuTest, no JUnit.

### POO - Streams y Lambdas.md

- Retirado: `BD clase 8 SQL consultas.md`. La analogía filter/map con SELECT/WHERE no está desarrollada en las notas.

### Parcialito Derecho - Tercer Parcialito.md

- Retirado: `Parcialito Derecho - Unidad 2 Constitucional.md`. Compartir formato de parcialito no es continuidad de clase; Economía Intro no desarrolla la intermediación comercial prometida.
- Retirado: `Economia Intro.md`. Compartir formato de parcialito no es continuidad de clase; Economía Intro no desarrolla la intermediación comercial prometida.

### Parcialito Derecho - Unidad 2 Constitucional.md

- Retirado: `Derecho - U3 Persona, Obligaciones y Responsabilidad Civil.md`. La razón sólo remite a otro repaso con el mismo formato; no acredita clase consecutiva ni tema retomado.
- Retirado: `Materia - Derecho.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.

### Parcialito Derecho - Unidad 7 Contratos.md

- Retirado: `Parcialito Derecho - Tercer Parcialito.md`. La justificación se apoya en el formato del repaso y un ejemplo de fondo de comercio que no se desarrolla en el apunte de contratos.
- Corregido: `Derecho - Resumen Primer Parcial.md`. Se sustituye el enlace genérico a unidades anteriores por los temas que se reutilizan.

### Procesos.md

- Retirado: `Seguimiento de Pila en C.md`. La nota destino se limita a canarios y stack smashing; no desarrolla el stack como parte del espacio de direcciones de un proceso.

### Protocolos.md

- Retirado: `Materia - Criptografía y Seguridad.md`. Es navegación al índice de materia, no clase pasada/próxima ni tema retomado. La organización por .base se conserva.
- Corregido: `Resumen Protos.md`. La nota ya discute la discrepancia; se retira la analogía añadida entre idempotencia y replay.

### Protos TP.md

- Retirado: `Threads.md`. El TP describe un servidor con selector y multiplexación; eso no equivale a un modelo de un thread por conexión.

### Router.md

- Retirado: `Swicth.md`. La nota de Router no tiene desarrollo; contrastarla con hubs y switches no aporta una continuación comprobable.
- Retirado: `Hub.md`. La nota de Router no tiene desarrollo; contrastarla con hubs y switches no aporta una continuación comprobable.

### Routing Practica.md

- Retirado: `EDA - Grafos.md`. La práctica desarrolla ARP y tablas de rutas, no algoritmos de camino mínimo.

### SSH Practica.md

- Retirado: `Entorno de desarrollo.md`. Usar una consola remota no continúa por sí mismo los trucos de Bash de Entorno de desarrollo.

### Scheduling.md

- Corregido: `EDA - Queue (Cola).md`. Se elimina la equivalencia incorrecta entre FIFO y colas de prioridad.

### Seguimiento de Pila en C.md

- Retirado: `PI - Funciones en C.md`. La nota desarrolla canarios y protección del stack; los enlaces prometían convenciones de llamada, punteros, recursión o espacios de procesos que allí no se desarrollan.
- Retirado: `PI - Punteros en C.md`. La nota desarrolla canarios y protección del stack; los enlaces prometían convenciones de llamada, punteros, recursión o espacios de procesos que allí no se desarrollan.
- Retirado: `PI - Recursividad en C.md`. La nota desarrolla canarios y protección del stack; los enlaces prometían convenciones de llamada, punteros, recursión o espacios de procesos que allí no se desarrollan.
- Retirado: `Procesos.md`. La nota desarrolla canarios y protección del stack; los enlaces prometían convenciones de llamada, punteros, recursión o espacios de procesos que allí no se desarrollan.

### Swicth.md

- Corregido: `Hub.md`. Se reemplaza la analogía de dispositivo tonto por el concepto compartido.
- Retirado: `Router.md`. El contraste con un router de capa 3 no está desarrollado en la nota y el destino no tiene contenido explicativo.

### TCP.md

- Retirado: `TLA -Autómatas Finitos Determinísticos.md`. La nota TCP remite a HTTP y no presenta una máquina de estados reconocedora de lenguajes.

### TLA -Análisis Ascendente.md

- Corregido: `TLA -Autómatas de Pila.md`. El autómata de ítems LR(0) no debe confundirse con el analizador completo que utiliza una pila.

### TLA -Análisis Semántico.md

- Corregido: `EDA - Grafos.md`. EDA Grafos no desarrolla orden topológico; se conserva sólo lo que explica.
- Retirado: `EDA - Árboles.md`. El árbol decorado de atributos no retoma los invariantes de búsqueda y balanceo de los árboles de EDA.

### TLA -Análisis Sintáctico.md

- Retirado: `EDA - Árboles.md`. Un árbol de derivación no equivale a los árboles de búsqueda y balanceo desarrollados en el destino.

### TLA -Autómatas Finitos Determinísticos.md

- Retirado: `Integrados Compuertas y decodificadores.md`. Las notas destino no desarrollan AFD: una es de lógica combinacional y la otra no formaliza TCP como reconocedor de lenguajes.
- Retirado: `5. Protos - Transporte.md`. Las notas destino no desarrollan AFD: una es de lógica combinacional y la otra no formaliza TCP como reconocedor de lenguajes.

### TLA -Autómatas de Pila.md

- Retirado: `PI - Recursividad en C.md`. El vínculo con recursión de C añade una aplicación que esta nota de autómatas no desarrolla.

### TLA -Expresiones Regulares.md

- Retirado: `BD clase 8 SQL consultas.md`. LIKE y las expresiones regulares formales no se relacionan explícitamente en el apunte SQL enlazado.

### TLA -Máquina de Turing (Parte 2).md

- Corregido: `EDA - Algoritmos y Complejidad.md`. El apunte EDA desarrolla Big-O, pero no indecidibilidad.

### TLA -Máquina de Turing.md

- Retirado: `EDA - Algoritmos y Complejidad.md`. Esta parte introduce computabilidad; el enlace atribuye al destino una discusión conjunta de computabilidad y costo que no contiene.

### TODO.md

- Retirado: `BD clase 16 programacion embebida.md`. El checklist del TP usa DDL, triggers y PSM, sin desarrollar programación embebida ni niveles de aislamiento.

### Test Unitario-GitHub Workflow.md

- Retirado: `Entorno de desarrollo.md`. Compartir herramientas no establece continuidad, y esta nota desarrolla C/CuTest en lugar de Java/JUnit.
- Retirado: `POO - Introduccion a Java.md`. Compartir herramientas no establece continuidad, y esta nota desarrolla C/CuTest en lugar de Java/JUnit.

### Threads.md

- Retirado: `BD clase 16 programacion embebida.md`. La nota de threads no desarrolla aislamiento transaccional; concurrencia por sí sola no justifica equiparar los temas.

### frontend.md

- Retirado: `spec.md`. El frontend de un compilador y la breve especificación MAP no desarrollan el mismo parser ni una gramática compartida.

### sendfile().md

- Retirado: `Protos TP.md`. El TP no menciona sendfile; proponerlo como optimización es una sugerencia añadida, no un tema retomado.

### spec.md

- Retirado: `TLA -Análisis Sintáctico.md`. La especificación no desarrolla una gramática ni análisis sintáctico; se estaba añadiendo una analogía con compiladores.

### Economia - Macro Clase 1 - Introducción y cuentas nacionales.md

- Retirado: `Economia - La empresa y la información contable.md`. La comparación entre cuentas de una empresa e identidades macroeconómicas no está desarrollada; la nota de cuentas nacionales tampoco define stocks y flujos como promete la razón.

