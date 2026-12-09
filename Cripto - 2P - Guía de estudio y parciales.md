---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Resumen
  - Parcial
Created: 2026-10-29
Updated: 2026-10-30
Cuatri: "2C"
temas:
  - segundo parcial
  - parciales viejos
  - Pareto 80/20
  - fórmula de Anderson
  - secreto compartido de Shamir
  - modelos de seguridad
  - entropía y flujo de información
  - seguridad en la empresa
  - vulnerabilidades
  - autenticación
---
# Segundo parcial de Cripto: guía de estudio y parciales

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base) · Teoría y ejercicios de las guías en [Cripto - Mega Resumen Segundo Parcial](Cripto%20-%20Mega%20Resumen%20Segundo%20Parcial.md). Esta nota **no repite** el mega resumen: le agrega lo que salió en los parciales viejos y reordena las prioridades.

> [!info] Fechas y alcance (verificado en el [cronograma](%5FMaterial/criptografia_%26_seguridad/Cronograma.pdf))
> - **Segundo parcial: jueves 19/11/2026.** Consultas: 12/11. Entrega del TP: 16/11. Recuperatorio: 26/11.
> - Entran las clases 6 a 11 y las guías 5 a 10. **Actualizado el 30/10:** ya están las slides de las clases 9 y 10 (más la 10b de pentesting) y la §4.1 quedó verificada contra ellas. Faltan la guía 9 (*vulnerabilidades*, 2/11), la clase 11 (*protección de datos*, 5/11) y la guía 10 (9/11): las §4.2 y §4.4 siguen armadas con lo que preguntaron los parciales.
> - Nota armada el **29/10/2026** con `_Material/criptografia_&_seguridad/examenes/segundos parciales/Cripto - Segundos Parciales.pdf` (apareció el 26/10, después del mega resumen). Son **6 parciales**: 1C2026 (reconstruido de memoria por quien lo rindió), 2C2025, 1C2025, 1C2025 recuperatorio, 1C2024 y 1C2023 recuperatorio. Las respuestas a mano del PDF son de un alumno: **todas las cuentas se rehicieron en Python** y las respuestas teóricas se chequearon contra las notas de clase y fuentes primarias. Donde el alumno se equivocó, está marcado con ⚠.

## Resumen

- El parcial mezcla tres formatos: **casos para redactar** ("sos el CSO de…, ¿qué modelo usarías?"), **preguntas de opción múltiple o V/F de una palabra**, y **cuentas** (Anderson, Shamir, entropía).
- Las cuentas son siempre las mismas tres y salen en casi todos: **Anderson** en 4 de 6 parciales, **Shamir** en 4 de 6, **entropía** en 4 de 6. Son puntos casi regalados si practicaste la receta.
- Lo que más ítems suma es teoría para redactar: **seguridad en la empresa** (zero trust, pentest, DevSecOps, WAF, RAID) con 11 de 48 ítems, y **elegir un modelo de seguridad** (BLP, Biba, Clark-Wilson, RBAC) con 10 de 48.
- Cambia la prioridad del mega resumen: **canales encubiertos, permisos Unix, principios de diseño y OpenSSL no salieron en ninguno de los 6 parciales**. Siguen entrando, pero bajan al final de la cola.
- **Shamir sí entraría este cuatrimestre**: el "no entra Shamir" del PDF es del 1C2026. Este 2C está en la guía 6 y hay una práctica nueva (`practicas/Clase Shamir simple.pdf`, del 18/10/2026). Confirmalo en consultas el 12/11.
- La §3 tiene un **núcleo 80/20 de 8 bloques** que cubre **45 de los 48 ítems** (94 %). La §5 tiene los 6 parciales resueltos y corregidos para autocorregirte.
- **La §0 es la lista de ejercicios en orden**: guías 5 → 10 ejercicio por ejercicio, marcados ⭐ (sí o sí), ◐ (si llegás) u ○ (salteable), y después los 6 parciales en orden.

---

## 0. Lista de ejercicios en orden (80/20)

Primero las **guías en orden** (5 → 10) y después los **parciales en orden**. Cada ejercicio tiene una marca según cuánto pesa en el parcial (sale de contar los 6 parciales viejos, §2):

- ⭐ **Hacelo sí o sí.** El tema sale en casi todos los parciales.
- ◐ **Hacelo si llegás.** Sale a veces, o es corto y suma.
- ○ **Salteable.** No salió en ninguno de los 6 parciales: leé la resolución y seguí.

Haciendo solo los ⭐ cubrís cerca del 70 % de lo que se tomó; con ⭐ y ◐, más del 90 %.

### Guía 5: OpenSSL y JCE

| Ej | Tema | | Solución |
|---|---|---|---|
| 1 | Laboratorio OpenSSL | ○ | — |
| 2 | ECB vs CBC (patrones) | ◐ | Mega §11 |
| 3 | Descifrar con password (`-pbkdf2`) | ◐ | Mega §11 |
| 4 | Clave e IV en hexa (`-K`, `-iv`) | ◐ | Mega §11 |
| 5–13 | Resto del laboratorio (RSA, firmas, JCE) | ○ | Mega §11 (tabla de conceptos) |

OpenSSL no salió en ningún parcial. Los ej 2–4 valen la pena porque repasan conceptos (salt, ECB, tamaño de clave) en 20 minutos.

### Guía 6: Modelos y control de acceso (antes: [Clase 6](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md))

| Ej | Tema | | Solución |
|---|---|---|---|
| 1 | BLP, niveles sin categorías | ⭐ | Mega §1 |
| 2 | BLP con categorías | ⭐ | Mega §1 |
| 3 | BLP: quién lee y escribe qué | ⭐ | Mega §1 |
| 4 | Biba (estricto y *low-water-mark*) | ⭐ | Mega §1 |
| 5 | BLP + Biba con las mismas etiquetas | ⭐ | Mega §1 |
| 6 | Clark-Wilson: CDI, UDI, TP, IVP | ⭐ | Mega §5 |
| 7 | Clark-Wilson vs Biba | ⭐ | Mega §5 |
| 8 | Clark-Wilson en una base de datos (`WITH GRANT OPTION`) | ⭐ | Mega §5 |
| 9 | Matriz de accesos y ACL | ○ | Mega §2 |
| 10 | Permisos Unix (`ls -l`, `chmod`) | ○ | Mega §2 |
| 11 | Matriz desde un listado Unix | ○ | Mega §2 |
| 12 | Usuario en varios grupos | ○ | Mega §2 |
| 13 | RBAC con jerarquía de roles | ◐ | Mega §10 |
| 14 | Shamir (k=2, recta mod 11). Antes hacé `practicas/Clase Shamir simple.pdf` | ⭐ | Mega §9 |
| 15 | Shamir con pesos (general, coroneles, suboficiales) | ⭐ | Mega §9 |

### Guía 7: Autenticación (antes: [Clase 7](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md))

| Ej | Tema | | Solución |
|---|---|---|---|
| 1 | Componentes A, C, F, L, S con huella dactilar | ◐ | Mega §8 |
| 2 | **Anderson** (probabilidad de adivinar, salt) | ⭐ | Mega §7 |
| 3 | Multifactor vs multicanal | ⭐ | Mega §8 |
| 4 | Investigar qué login usan sitios | ○ | — |
| 5 | Password manager (LastPass) | ◐ | Mega §8 |

### Guía 8: Flujo de información y principios de diseño (antes: [Clase 9](Clase%209%20-%20Criptograf%C3%ADa%20-%20Flujo%20de%20informaci%C3%B3n%20y%20malware.md) y [Clase 8](Clase%208%20-%20Criptograf%C3%ADa%20-%20Principios%20de%20dise%C3%B1o%20y%20vulnerabilidades.md))

| Ej | Tema | | Solución |
|---|---|---|---|
| Flujo 1 | Canal encubierto con archivos (k = "10") | ○ | Mega §3 |
| Flujo 2 | **Entropía**: `flowinfo` (flujo implícito) | ⭐ | Mega §4 |
| Flujo 3 | **Entropía**: `if (x==1 && y==1) z=1` | ⭐ | Mega §4 |
| Flujo 4 | **Entropía**: `if (x>1) y=1` | ⭐ | Mega §4 |
| Flujo 5–7 | Canales encubiertos (investigar) | ○ | Mega §3 |
| Principios 1 | Qué principio se viola (5 ítems) | ◐ | Mega §6 |
| Principios 2 | `Reclamo.aspx?ID=12345` sin login | ◐ | Mega §6 |

### Guía 9: Vulnerabilidades (sale el 2/11)

⭐ toda la guía: vulnerabilidades salió en 4 de 6 parciales. Teoría en la [Clase 8](Clase%208%20-%20Criptograf%C3%ADa%20-%20Principios%20de%20dise%C3%B1o%20y%20vulnerabilidades.md) y §4.2 de esta nota. **Pendiente de agregar ejercicio por ejercicio cuando salga.**

### Guía 10: Seguridad en la empresa (sale el 9/11)

⭐ toda la guía: es el tema con más ítems (11 de 48). Teoría en la [Clase 10](Clase%2010%20-%20Criptograf%C3%ADa%20-%20Seguridad%20en%20la%20empresa%20y%20pentesting.md) y §4.1. **Pendiente de agregar cuando salga.**

### Parciales, en orden

Hacelos cronometrados (≈ 2 h cada uno) y corregí con la §5. Todos tienen resolución verificada.

| # | Parcial | Ejercicios | Dónde corregir |
|---|---|---|---|
| 1 | **1C2026** (de memoria) | 1 tarjeta y viajes, amenaza/vulnerabilidad · 2 Anderson · 3 opción múltiple (zero trust, Clark-Wilson) · 4 firma de pagos · 5 startup y pentest | §5.1, §5.4, §5.5, §5.8 |
| 2 | **2C2025** | 1 Palantir · 2 opción múltiple · 3 homomórfico · 4 Shamir ℤ₇ y 𝔽₈ · 5 Tesla y pentest | §5.2, §5.4, §5.5, §4.4 |
| 3 | **1C2025** | 1 sueldos en 3 capas · 2 opción múltiple · 3 Anderson con salt y SMS · 4 Shamir + entropía · 5 ONU deepfakes | §5.1, §5.2, §5.4, §5.5 |
| 4 | **1C2025 recuperatorio** | 1 Shamir ℤ₁₁ · 2 V/F de una palabra · 3 entropía del OTP · 4 Anderson y SHA-256 | §5.1, §5.2, §5.3, §5.6 |
| 5 | **1C2024** | 1 Zeo (entropía) · 2 interceptar TLS en Android · 3 OpenID Connect · 4 programación defensiva · 5 inyección SQL | §5.3, §5.5, §4.2–4.4 |
| 6 | **1C2023 recuperatorio** | 1 Anderson · 2 Shamir ℤ₇ · 3 V/F justificado | §5.1, §5.2, §5.7 |
| 7 | **2C2026** (19/11, de memoria) | 1 protocolo con salida firmada · 2 Shamir (4,5) ℤ₇ · 3 pentest web en AWS · 4 opción múltiple ley de EE.UU. · 5 caso real Linux (root con "*") | §5.9 |

> [!tip] Cómo hacer cada ejercicio para que rinda
> 1. Intentalo **sin mirar** la solución (los de cuenta: 10–15 min cada uno).
> 2. Corregí con la sección indicada. Si te equivocaste, anotá **en una línea** qué te faltó (ej. "me olvidé el salt").
> 3. Antes del parcial releé solo esas líneas.

---

## 1. Cómo es el parcial

| Formato | Cómo aparece | Cómo se responde |
|---|---|---|
| **Caso para redactar** | "Palantir/la ONU/una startup necesita… Como CSO, ¿qué modelo, política y reglas?" | Elegí el objetivo de la tríada CIA que manda (confidencialidad → BLP, integridad → Biba o Clark-Wilson), nombrá el modelo, el tipo de control (MAC/DAC/RBAC) y **dos o tres reglas concretas** del caso. Plantilla en la §3 |
| **Opción múltiple** | "Responder la opción más correcta" (3 ítems) o preguntas del Campus | Elegí y justificá en una línea |
| **V/F corrigiendo una palabra** | 4 afirmaciones | Si es F, decí **qué palabra cambiar** y por qué |
| **Cuenta** | Anderson, Shamir, entropía | Datos → fórmula → resultado → **conclusión en palabras** |

Suelen ser **5 ejercicios**.

### Los seis parciales

| Parcial | Ejercicios |
|---|---|
| **1C2026** (de memoria) | 1) Por qué avisar viajes a la tarjeta; amenaza, vulnerabilidad, riesgo y exploit · 2) Anderson "fácil" · 3) Opción múltiple: elementos de zero trust, qué no es una vulnerabilidad, a qué aplica Clark-Wilson · 4) Firma de pagos de gerentes: modelo y por qué sirve una llave en pendrive · 5) Startup con una DB: políticas y reglas, plan de pentest con 3 hipótesis de falla |
| **2C2025** | 1) Palantir y ejércitos: modelo, políticas y reglas; diferencia entre modelo, política y regla · 2) Opción múltiple: pasos de un pentest, Ley 25.326, qué no sirve contra buffer overflow · 3) Cifrado homomórfico: en qué escenario sirve · 4) Shamir (3,5) en ℤ₇, y (3,4) sobre 𝔽₂³ · 5) Tesla: "el pentesting garantiza la seguridad" |
| **1C2025** | 1) App de sueldos en 3 capas con Clark-Wilson y *row level security*: desventaja sin firewall, dos mejoras, ¿reduce MITM? · 2) Opción múltiple: qué no es parte de DevOps, tolerancia a fallas en almacenamiento, qué no sirve contra CSRF · 3) Anderson con salt; SMS como canal de recuperación · 4) Shamir (3,4) en ℤ₇ + análisis con entropía · 5) ONU contra deepfakes: modelo y roles |
| **1C2025 recu** | 1) Shamir (3,3) en ℤ₁₁ · 2) V/F de una palabra: WAF, modelos y CIA, Biba *low-water-mark*, calidad de software · 3) Entropía del *one-time pad* · 4) Anderson: longitud mínima; ¿guardar con SHA-256? |
| **1C2024** | 1) Exchange Zeo: usuarios U/T/P con claves restringidas, mostrar el flujo con entropía · 2) Laboratorio para interceptar el tráfico SSL de una app Android · 3) Opción múltiple: OpenID Connect · 4) Programación defensiva · 5) Opción múltiple: causa real de la inyección SQL |
| **1C2023 recu** | 1) Anderson: tiempo para P=1/100 con 12 bits · 2) Shamir (3,4) en ℤ₇ · 3) V/F: GRANT-ALL, multifactor, condición simple de BLP, entropía de una clave con un canal lateral |
| **2C2026** (de memoria, 25/11) | 1) Protocolo: qué pasa si la salida no va firmada y cómo verificar la firma · 2) Shamir (4,5) en ℤ₇ con fracciones e inversos · 3) Pentest de web en AWS (componente deprecado, TypeScript, ORM, acusación de espionaje) · 4) Opción múltiple sobre una ley de EE.UU. · 5) Caso real: root bloqueado con "*" y `crypt()` que devuelve "*" (CVE-2026-123158) |

---

## 2. Temas por frecuencia

Contando cada inciso como un ítem, hay **48 ítems** en los 6 parciales.

| # | Tema | Ítems | Parciales | Dónde está la teoría |
|---|---|---|---|---|
| 1 | **Seguridad en la empresa y arquitectura**: zero trust, defensa en profundidad, pentest, DevSecOps, SIEM, WAF, RAID, segmentación, MITM | **11** | 5/6 | [Clase 10](Clase%2010%20-%20Criptograf%C3%ADa%20-%20Seguridad%20en%20la%20empresa%20y%20pentesting.md) + §4.1 de esta nota (falta la guía 10, 9/11) |
| 2 | **Modelos y control de acceso**: BLP, Biba (estricto y LWM), Clark-Wilson, RBAC, MAC/DAC, GRANT-ALL, modelo vs política vs regla | **10** | 6/6 | Mega §1, §5, §10 + [Clase 6](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md) |
| 3 | **Vulnerabilidades y ataques**: amenaza/vulnerabilidad/riesgo/exploit, buffer overflow, CSRF, inyección SQL, programación defensiva | **6** | 4/6 | [Clase 8](Clase%208%20-%20Criptograf%C3%ADa%20-%20Principios%20de%20dise%C3%B1o%20y%20vulnerabilidades.md) §4–7 + §4 de esta nota |
| 4 | **Contraseñas**: Anderson, salt, longitud mínima, cómo guardarlas | **5** | 4/6 | Mega §7 |
| 5 | **Autenticación conceptual**: factores (incluido contexto), multifactor vs multicanal, token físico, OpenID Connect | **5** | 4/6 | Mega §8 + [Clase 7](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md) |
| 6 | **Shamir** | **4** | 4/6 | Mega §9 + `practicas/Clase Shamir simple.pdf` |
| 7 | **Entropía y flujo de información** | **4** | 4/6 | Mega §4 + [Clase 9](Clase%209%20-%20Criptograf%C3%ADa%20-%20Flujo%20de%20informaci%C3%B3n%20y%20malware.md) §3 |
| 8 | **Protección de datos**: cifrado homomórfico, Ley 25.326, interceptar TLS | **3** | 2/6 | §4.4 de esta nota + [Clase 11](Clase%2011%20-%20Criptograf%C3%ADa%20-%20Protecci%C3%B3n%20de%20datos.md) |
| — | Canales encubiertos, permisos Unix/ACL, principios de diseño explícitos, OpenSSL | **0** | 0/6 | Mega §2, §3, §6, §11 |

> [!tip] Cómo leer la tabla
> Por cantidad de ítems mandan los temas para redactar (1 y 2). Pero las cuentas (4, 6 y 7) valen ejercicios enteros y aparecen en 4 de 6 parciales cada una: son los puntos más seguros, porque la receta no cambia.

---

## 3. Núcleo 80/20, en orden

Con estos 8 bloques cubrís los temas 1 a 7: **45 de 48 ítems (94 %)**. Las respuestas para autocorregirte están en la §5.

| # | Bloque | Qué hacer | Ítems que cubre |
|---|---|---|---|
| 1 | **Anderson y salt** | Releé mega §7 y hacé los 4 de la §5: 1C2025 ej 3, 1C2025R ej 4, 1C2023R ej 1, G7 ej 2 | 5 |
| 2 | **Shamir** | Hacé a mano uno con Gauss y uno con Lagrange (práctica). Después los 4 de la §5.2 | 4 |
| 3 | **Entropía** | Mega §4 + OTP (1C2025R ej 3) + Zeo (1C2024) | 4 |
| 4 | **Elegir un modelo para un caso** | Aprendé la plantilla de abajo. Practicá Palantir, ONU deepfake, firma de pagos y app de sueldos | 10 |
| 5 | **Seguridad en la empresa** | [Clase 10](Clase%2010%20-%20Criptograf%C3%ADa%20-%20Seguridad%20en%20la%20empresa%20y%20pentesting.md) §2, §7 y §9 + §4.1 de esta nota | 11 |
| 6 | **Vulnerabilidades** | Clase 8 §4–7 + §4.2 de esta nota | 6 |
| 7 | **Autenticación conceptual** | Mega §8 + §4.3 de esta nota | 5 |
| 8 | **V/F de una palabra** | El banco de la §5.7, tapando la respuesta | (repaso de 2, 4 y 7) |

Fuera del núcleo: **protección de datos** (3 ítems, §4.4) y, si sobra tiempo, lo que nunca salió: canales encubiertos, permisos Unix y OpenSSL (mega §2, §3 y §11).

### Plantilla para "sos el CSO, ¿qué modelo usás?"

1. **Qué protege el caso.** Ejércitos y secretos → **confidencialidad**. Contenido, pagos o sueldos → **integridad**. Disponibilidad casi nunca la resuelve un modelo de acceso.
2. **Modelo.** Confidencialidad → **Bell-LaPadula**. Integridad con niveles → **Biba**. Integridad de **transacciones** con separación de funciones → **Clark-Wilson**. Organización con puestos → **RBAC**. Se pueden combinar: decilo.
3. **Tipo de control.** **MAC** si la política la impone la organización y el usuario no la puede cambiar (militar). **DAC** si el dueño decide. **RBAC** si los permisos dependen del puesto.
4. **Reglas concretas del caso.** BLP: *no read up, no write down*, con **categorías** por compartimento (un ejército no ve lo de otro). Biba: *no read down, no write up*. CW: solo TPs certificados tocan CDIs, quien carga no aprueba.
5. **Una debilidad o complemento.** BLP no protege integridad; Biba no protege confidencialidad; los dos juntos con las mismas etiquetas aíslan todo (mega §1, ej 5).

**Modelo vs política vs regla** (2C2025 ej 1b): la **política** dice qué estados o usos son seguros ("ningún empleado ve el sueldo de otro"). El **modelo** es la formalización que permite razonar y probar que una política se cumple (BLP, Biba). La **regla** es la implementación operativa concreta que permite o deniega una acción (`GRANT SELECT …`, una política de RLS).

---

## 4. Lo que el mega resumen no tiene

La §4.1 ya está **verificada contra las slides de la clase 10 y 10b** (30/10); la teoría completa está en la [Clase 10](Clase%2010%20-%20Criptograf%C3%ADa%20-%20Seguridad%20en%20la%20empresa%20y%20pentesting.md). Las §4.2 y §4.4 siguen armadas con lo que preguntaron los parciales y fuentes primarias, porque la guía 9 y la clase 11 todavía no salieron: **cuando salgan, quedate con la versión de la cátedra**.

### 4.1 Seguridad en la empresa (11 ítems) ✓ verificada con slides

| Concepto | Qué saber |
|---|---|
| **Zero trust** (NIST SP 800-207) | Principios de la slide: **never trust, always verify, assume breach**. Cada acceso se decide en el **Policy Engine** + **Policy Administrator** (juntos, el PDP) y se ejecuta en el **PEP**. El PE usa **8 fuentes**: **CDM**, **cumplimiento de la industria**, **threat intel**, **logs de actividad** (izquierda del diagrama) y **políticas de acceso a datos**, **PKI**, **gestión de identidades**, **SIEM** (derecha) ✓ coincide con la slide |
| **Defensa en profundidad** | Capas que se superponen. Principios: **diversificación, redundancia, segmentación, monitoreo**. Problemas: **alto costo**, no resuelve bien el **ataque interno**, difícil con sistemas **distribuidos** (híbrido, multicloud). Esos problemas motivan zero trust. No confundir con "mecanismo menos común" (bug de la clase 8) |
| **Pentest** (metodología de hipótesis de falla, Bishop, clase 10b) | 1. Recolección de información · 2. Hipótesis · 3. Prueba · 4. **Generalización (la más importante)** · 5. Eliminación (opcional). Prueba la **presencia** de vulnerabilidades, **nunca su ausencia** (a diferencia de la verificación formal) ✓ slide |
| **Pasos de gestión del pentest** (clase 10) | Preparación (alcance y riesgo aceptado) → plan de ataque → equipo → objetivo → ejecución (hasta lograrlo o vencer el tiempo) → integrar hallazgos y repetir. **Ojo: son dos listas distintas**; en 2C2025 la respuesta esperada fue la de Bishop |
| **Tipos de pentest** | **Black box** (no sabe nada, *blind*), **white box** (código, diagramas, credenciales), **gray box** (algo, como un empleado), **double blind** (black box y el atacado no sabe: evalúa monitoreo y respuesta). Por sistema: red externa, interna, inalámbrica, web, ingeniería social |
| **Red / Blue / Purple team, BAS** | Red ataca, blue defiende, purple los hace colaborar. **BAS** simula TTP de forma automática y recurrente para medir si las defensas **detectan y responden** |
| **DevSecOps** | DevOps + seguridad en todas las etapas (**shift left**): plan/desarrollo (threat modeling, pre-commit hooks, revisión de PRs) → commit (**SAST**, dependencias/**SCA**, secretos del pipeline) → build/test (**DAST**, validar IaC) → deploy (WAF, pentest externo) → operación (monitoreo, threat intel). La seguridad **no** es componente de DevOps: es lo que agrega DevSecOps |
| **PAM** | Cuentas privilegiadas: **inventario, mínimo privilegio, MFA (y no repudio), registro y monitoreo, rotación automática de contraseñas** |
| **Nube** | **CSPM** = configuración y permisos (estático, analiza IaC) · **CWPP** = proteger *workloads* en ejecución (VMs, contenedores, serverless) · **CIEM** = permisos excesivos de identidades · **CNAPP** = el paraguas que integra todo |
| **Gestión de riesgos** | Identificar → evaluar (probabilidad × impacto; alto/medio/bajo) → mitigar (aceptar, evitar, transferir, reducir, compensar) → monitorear |
| **SIEM** | Junta y correlaciona logs de toda la organización para detectar incidentes. Es una de las 8 fuentes de zero trust |
| **WAF** | *Firewall* de aplicación (capa 7): mira HTTP y bloquea inyecciones o XSS. Es un **componente**, no un modelo. En las slides aparece en la etapa *deployment* de DevSecOps. WAF, RAID y MITM no tienen slide propia: salen de los parciales |
| **Disponibilidad** | **RAID** = tolerancia a fallas de **almacenamiento** (varios discos como una unidad). Clustering y pares HA = disponibilidad de **servicios**. Balanceo de carga = reparte carga, no tolera fallas de disco |
| **Segmentación** | Una red plana deja que cualquier equipo llegue a la base. Separar redes y filtrar con firewall hace que solo el backend hable con la DB |
| **MITM** | Se mitiga con TLS **verificando el certificado** (idealmente TLS mutuo entre capas). Segmentar ayuda a que nadie se meta en el medio de la red interna |

### 4.2 Vulnerabilidades (6 ítems)

| Concepto | Qué saber |
|---|---|
| Amenaza / vulnerabilidad / riesgo / exploit | Amenaza = lo que puede atacar la CIA. Vulnerabilidad = debilidad explotable. Riesgo = amenaza + vulnerabilidad, con probabilidad e impacto. Exploit = el programa que aprovecha la vulnerabilidad |
| Buffer overflow | Sirven: lenguaje con chequeo de límites (Rust), validar la entrada, *stack canary*, ASLR, NX. **Garbage collector no** es una defensa contra overflow (respuesta de 2C2025) |
| CSRF | El atacante hace que el navegador de un usuario logueado mande un pedido. Sirven: token anti-CSRF, no aceptar acciones por GET, cookies `SameSite`, concientizar. **Banear la IP no sirve**: el pedido sale de la IP de la víctima |
| Inyección SQL | Causa de fondo: se **mezclan datos del usuario con código o control** de la consulta. La concatenación es cómo se manifiesta. Se arregla con **consultas parametrizadas** (y mínimo privilegio en el usuario de la DB) |
| Programación defensiva | Tratar toda entrada como hostil, validar todo, chequear retornos y errores, fallar cerrado. Ventaja: el código sigue siendo seguro aunque otra capa falle |

### 4.3 Autenticación: lo que agregan los parciales (5 ítems)

- **Avisar viajes a la tarjeta** (1C2026): el banco usa el **factor contexto** (lugar, hora, patrón de compra). Una compra en otro país sin aviso parece fraude y se rechaza.
- **Llave en pendrive o token** (1C2026): suma "**algo que tengo**". Bien hecho, la clave privada **no sale** del dispositivo: firma adentro y no se puede copiar (smartcard, HSM, FIDO).
- **SMS como canal de recuperación** (1C2025): rompe la independencia de los canales. Con robar el teléfono (o un SIM swap) se resetea la contraseña y se tienen los dos "factores". Multicanal exige que comprometer un canal no comprometa el otro.
- **OpenID Connect** (1C2024): es una **capa de autenticación sobre OAuth 2.0**. OAuth autoriza; OIDC agrega quién es el usuario (ID token). La opción correcta es "un mecanismo de autenticación **complementario** a OAuth 2.0".

### 4.4 Protección de datos (3 ítems)

> [!note] Actualizado el 06/11
> Ya está la nota de la [Clase 11](Clase%2011%20-%20Criptograf%C3%ADa%20-%20Protecci%C3%B3n%20de%20datos.md) (slides del 05/11, sin grabación). Lo de abajo coincide con la cátedra, salvo la fórmula de homomórfico de la slide 38, que está mal: usá la de acá.

- **Cifrado homomórfico**: $f(Enc_k(x)) = Enc_k(f(x))$. Sirve para **delegar el cómputo** sobre datos sensibles sin mostrarlos: analítica en la nube de montos de una fintech, estadísticas médicas, voto electrónico.
- **Ley 25.326** (Protección de Datos Personales), art. 1: protege los datos personales en "archivos, registros, **bancos de datos** u otros medios técnicos de tratamiento de datos, sean éstos **públicos, o privados** destinados a dar informes" ([texto oficial](https://www.argentina.gob.ar/normativa/nacional/64790/texto)). La respuesta es "las bases de datos públicas y privadas".
- **Interceptar el TLS de una app Android** (1C2024, laboratorio): un proxy MITM (mitmproxy o Burp) en un equipo que controlás; tu DNS resuelve el dominio de la app hacia el proxy; instalás **tu propia CA** en el dispositivo para que el certificado X.509 falso valide. En Android 7 o más nuevo las apps ignoran las CA del usuario, así que hace falta ponerla como CA de sistema (dispositivo rooteado) o reempaquetar la app. Si la app hace *certificate pinning*, hay que saltearlo (Frida). Se verifica viendo el tráfico en claro y modificando una respuesta. Lo mismo muestra la defensa: **pinning**.

---

## 5. Parciales resueltos para autocorregirte

### 5.1 Anderson

$P = \dfrac{T \cdot G}{N}$, con $N = q^d$ (o $\times 2^{\text{bits de salt}}$). Si da $P \ge 1$, es 100 %. Un año son $T = 31.536.000$ s.

| Parcial | Datos | Resultado verificado |
|---|---|---|
| **1C2025 ej 3a** | [a-zA-Z0-9] → 62 símbolos, 5 de largo, 5 bits de salt, $G=10^4$/s, 1 año, ¿$P<0{,}5$? | $T G = 3{,}15 \cdot 10^{11}$. $N = 62^5 \cdot 2^5 = 2{,}93 \cdot 10^{10}$. $P = 10{,}76$ → **100 %. La afirmación es falsa.** Para $P<0{,}5$ hacen falta **6 símbolos con salt** ($n \ge 5{,}74$) o **7 sin salt** ($n \ge 6{,}58$) |
| **1C2025R ej 4a** | 96 símbolos, $G=10^5$/s, 1 año, $P = 1/100$ | $96^n \ge 100 \cdot T \cdot G = 3{,}15 \cdot 10^{14}$ → $n \ge 7{,}31$ → **8 caracteres** ✓ |
| **1C2023R ej 1** | 12 bits, $G=700$/s, $P=1/100$ | $T = \dfrac{P \cdot N}{G} = \dfrac{2^{12}}{100 \cdot 700} =$ **0,0585 s** ✓ |
| **G7 ej 2** | | Ver mega §7 |

> [!warning] ⚠ 1C2025 ej 3a: la resolución del PDF se olvida del salt
> Calcula $N = 62^5$ y da $P = 344{,}23$, que es el caso **sin** salt. Con los 5 bits, $N$ se multiplica por 32 y $P = 10{,}76$. La conclusión (falsa) es la misma, pero en el parcial se pierde puntaje si no usás el dato.

**1C2025R ej 4b (¿guardar con SHA-256?).** No. SHA-256 es **rápido**: una GPU prueba miles de millones por segundo, así que el supuesto de $10^5$/s del enunciado no se sostiene. Sin salt, además, sirven tablas precalculadas y dos usuarios con la misma contraseña tienen el mismo hash. Lo correcto: una función **lenta y con salt** (Argon2id, bcrypt, scrypt o PBKDF2 con muchas iteraciones). La resolución del PDF no la contesta.

### 5.2 Shamir

Esquema $(k,n)$: polinomio de grado $k-1$ mod $p$, secreto $S = f(0)$. Con $k$ sombras se interpola (Gauss o Lagrange); con menos, $S$ puede ser cualquier valor.

Todas las cuentas verificadas con un script, interpolando **cada** subconjunto de $k$ sombras y chequeando que el polinomio pase por todas.

| Parcial | Datos | Polinomio | Secreto |
|---|---|---|---|
| **2C2025 ej 4a-b** | (3,5) en ℤ₇: (1,2) (2,2) (3,3) (4,5) (5,1) | $f(x) = 3 + 2x + 4x^2$ | **3** |
| **1C2025 ej 4a-b** | (3,4) en ℤ₇: (1,6) (2,1) (3,0) (4,3) | $f(x) = 1 + 3x + 2x^2$ | **1** |
| **1C2025R ej 1** | (3,3) en ℤ₁₁: (1,2) (2,5) (3,5) | $f(x) = 7 + 2x + 4x^2$ | **7** |
| **1C2023R ej 2** | (3,4) en ℤ₇: (1,4) (2,1) (3,1) (5,3) | $f(x) = 3 + 3x + 5x^2$ | **3** |
| **2C2025 ej 4c** | (3,4) sobre $\mathbb{F}_{2^3}$, $p(x)=x^3+x+1$ | $f(t) = (\alpha^2+1) + \alpha\, t + \alpha^2 t^2$ | $\boldsymbol{\alpha^2+1}$ |

**Ejemplo a mano con Gauss (1C2025R).** $a_0+a_1+a_2=2$, $a_0+2a_1+4a_2=5$, $a_0+3a_1+9a_2=5$. Restando: $a_1+3a_2=3$ y $a_1+5a_2=0$, así que $2a_2 \equiv -3 \equiv 8$ y $a_2=4$. Después $a_1 = 3-12 \equiv 2$ y $a_0 = 2-2-4 \equiv 7$. Verificación: $f(3)=7+6+36=49 \equiv 5$ ✓.

**2C2025 ej 4c (por qué Shamir funciona sobre $\mathbb{F}_{2^3}$).** Lagrange solo necesita sumar, multiplicar y **dividir** (inversos de $x_i - x_j$). Eso existe en **cualquier cuerpo finito**, no solo en $\mathbb{Z}_p$. $\mathbb{F}_2[x]/(x^3+x+1)$ es cuerpo porque $x^3+x+1$ es irreducible en $\mathbb{F}_2$. Ventaja práctica: con $\mathbb{F}_{2^8}$ cada byte es un elemento y la suma es XOR.

**1C2025 ej 4c (entropía).** Si $S$ es uniforme en ℤ₇, $H(S) = \log_2 7 = 2{,}81$ bits. Con 2 sombras, para cada valor posible de $S$ hay exactamente un polinomio de grado 2 que pasa por esos 2 puntos y ese $f(0)$: $H(S \mid 2 \text{ sombras}) = H(S)$, no hay flujo. Con 3, $H(S \mid 3 \text{ sombras}) = 0$: se conoce todo.

### 5.3 Entropía

**1C2025R ej 3 (OTP, mensaje y clave de 10 bits).** La resolución del PDF está bien: $H(M) = 10$ bits; como $C = M \oplus K$ con $K$ uniforme e independiente, $P(C=c \mid M=m) = 2^{-10}$ para todo par, entonces $P(M=m \mid C=c) = P(M=m)$ y $H(M \mid C) = H(M) = 10$ bits. **No hay flujo** de $m$ a $c$: secreto perfecto.

**1C2024 (exchange Zeo).** Claves de hasta 10 caracteres. U: solo minúsculas, T: solo mayúsculas, P: unario ("1", "11", …).

- Sin conocer al usuario: $N = 2\sum_{k=1}^{10} 26^k + 10 = 2{,}94 \cdot 10^{14}$, así que $H(K) = \log_2 N = $ **48,06 bits**.
- Si el nombre empieza con U o T: quedan $\sum 26^k = 1{,}47 \cdot 10^{14}$ claves → **47,06 bits**. Con P: quedan 10 claves → $\log_2 10 =$ **3,32 bits**.
- Con los tres grupos igual de probables: $H(K \mid \text{usuario}) = \tfrac{1}{3}(47{,}06 + 47{,}06 + 3{,}32) =$ **32,48 bits** $< 48{,}06$. Hay flujo de **15,58 bits** del nombre a la clave.
- b) Para un usuario P alcanza con **10 intentos**. Por Anderson, $N=10$ da $P=1$ en una fracción de segundo con cualquier $G$.

> [!warning] ⚠ 1C2024: la resolución del PDF no lo "plantea formalmente"
> Dice que la entropía "baja" pero no la calcula. Escribí los números de arriba: el enunciado pide plantearlo formalmente.

**1C2023R ej 3d.** Si la entropía de la clave baja de 256 a 200 bits cuando se conoce el sonido del disipador, $H(K \mid \text{sonido}) < H(K)$: **sí hay flujo**, de 56 bits. Es un canal lateral.

### 5.4 Casos para redactar

**2C2025 ej 1a (Palantir).** Confidencialidad → **BLP** con **MAC**. Reglas: *no read up, no write down*, más **categorías por ejército y por proyecto** (necesidad de saber): un ejército no ve lo de otro aunque tenga el mismo nivel. La resolución del PDF olvida las categorías, que es lo que más pide el caso.

**1C2025 ej 5 (ONU contra deepfakes).** Integridad → **Biba**: quien produce contenido de menor confianza no puede escribir en lo verificado (*no write up*). Roles: redactor, verificador, editor que aprueba y publica, auditor. Conviene sumar **Clark-Wilson**: publicar es un TP, y quien redacta **no** puede aprobar (separación de funciones). Leer todo está bien, porque no se busca confidencialidad.

**1C2026 ej 4 (firma de pagos de gerentes).** Integridad y no repudio: **Biba** o **Clark-Wilson** (quien carga el pago ≠ quien firma). El pendrive con la clave es "algo que tengo" y, si es un token que firma adentro, la clave privada no se puede copiar.

**1C2026 ej 5 (startup con una DB).**
- a) Política: mínimo privilegio y **RBAC** (roles por puesto). Reglas: `GRANT` por rol y **row level security** para que cada usuario vea solo sus filas, como en PostgreSQL ([Clase 6](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md)).
- b) Pentest con los 5 pasos de la §4.1 y 3 hipótesis:

| Hipótesis | Cómo verificar | Cómo mitigar |
|---|---|---|
| Inyección SQL | Payloads en los campos de entrada (o sqlmap) | Consultas parametrizadas; usuario de DB con mínimo privilegio |
| DB expuesta o con credenciales por defecto | Escanear desde afuera el puerto 5432 (nmap) y probar usuarios por defecto | Firewall, segmentación, cambiar credenciales |
| Acceso a filas ajenas (IDOR) | Loguearse como A y pedir datos de B cambiando el ID | Mediación completa en el backend + RLS |

> [!warning] ⚠ 1C2026 ej 5b: lo que dice la resolución del PDF
> Mitiga DDoS con un WAF: un WAF filtra capa 7, pero un DDoS se mitiga con *rate limiting*, CDN o un servicio anti-DDoS. Y mitiga la inyección con "una capa de validación": la respuesta esperada es **consultas parametrizadas**.

**1C2025 ej 1 (sueldos en 3 capas, RLS, el backend usa las credenciales del usuario).**
- a) Con una red única sin firewall, **cualquier equipo llega directo a la DB**. Cualquier empleado puede conectarse con sus credenciales salteándose el backend y las reglas de Clark-Wilson (la RLS sigue filtrando filas, pero no hay TPs). Y el tráfico entre capas se puede espiar o interceptar.
- b) Dos mejoras: (1) **segmentar**: la DB en una red aparte a la que solo llega el backend; (2) **TLS** entre capas, verificando certificados. Las dos mantienen la política, porque la RLS no cambia.
- c) **Sí reduce** MITM si incluiste TLS con certificados verificados (y la segmentación achica dónde puede pararse el atacante). La resolución del PDF dice "no", pero eso solo vale para su propia propuesta, que no tenía cifrado.

**2C2025 ej 5 (Tesla: "el pentesting garantiza la seguridad").** Falso: un pentest muestra la **presencia** de fallas, nunca su ausencia. Hace falta defensa en profundidad, zero trust, logs con SIEM, DevSecOps, gestión de identidades, y el pentest como una medida más. La resolución del PDF está bien.

### 5.5 Opción múltiple

| Parcial | Pregunta | Respuesta |
|---|---|---|
| 1C2026 3a | Elementos de zero trust | Las 8 fuentes de la §4.1. La resolución nombra 6: le faltan **PKI** y **SIEM** |
| 1C2026 3c | ¿A qué aplica Clark-Wilson? | Quien lo rindió anotó "procesos del SO". Según la teoría, CW protege la integridad de **datos modificados por transacciones** (TPs). Si hay una opción de transacciones o integridad comercial, es esa. No se tienen las opciones: dudoso |
| 2C2025 2.1 | Pasos de un pentest | Recolección de información, **planteo de hipótesis de falla**, prueba de la vulnerabilidad, generalización, eliminación |
| 2C2025 2.2 | Ley 25.326 regula… | Las bases de datos públicas y privadas (art. 1, verificado) |
| 2C2025 2.3 | Qué no sirve contra buffer overflow | Implementar un garbage collector |
| 1C2025 2.1 | Qué no es componente de DevOps | Seguridad de la información (eso es DevSecOps) |
| 1C2025 2.2 | Tolerancia a fallas en almacenamiento | Sistema RAID |
| 1C2025 2.3 | Qué no sirve contra CSRF | Banear la IP |
| 1C2024 | OpenID Connect es… | **B**: un mecanismo de autenticación **complementario** a OAuth 2.0 |
| 1C2024 | Causa real de la inyección SQL | **C**: se mezclan datos del usuario con datos de control. B (concatenación) es cómo pasa, no la causa |

### 5.6 V/F corrigiendo una palabra (1C2025R ej 2)

| Afirmación | | Corrección |
|---|---|---|
| a) Un WAF es un **modelo** que analiza tráfico y protocolos a nivel aplicación | F | "modelo" → **firewall** (o componente) |
| b) Los modelos de seguridad mantienen confidencialidad, integridad y/o **autenticidad** | F | "autenticidad" → **disponibilidad** (tríada CIA) |
| c) En Biba *low-water-mark* se puede escribir a niveles inferiores y la lectura es irrestricta | V | Leer baja el nivel del sujeto (mega §1) |
| d) Construir software de calidad es **garantía** de seguridad | F | "garantía" → **condición necesaria** (o "no es garantía") |

### 5.7 V/F justificado (1C2023R ej 3)

| Afirmación | | Justificación |
|---|---|---|
| a) Con agrupamientos de usuarios, resolver conflictos con GRANT-ALL implica darle a **todos los usuarios** posibles los permisos | F | GRANT-ALL resuelve el conflicto a favor de permitir: el **usuario** recibe la unión de los permisos de sus grupos. No se les da a todos los usuarios. Lo contrario es *deny over allow* |
| b) Multifactor es más seguro porque hay que comprometer **varios canales** a la vez | **F** ⚠ | Multifactor = factores de **tipos distintos** (sé, tengo, soy). Varios canales es **multicanal**. La resolución del PDF dice V: confunde los dos conceptos, que es justo lo que prueba la G7 ej 3 |
| c) La condición simple de BLP: un usuario lee un objeto **si y solo si** su nivel ≥ el del objeto | F (matiz) | Además del nivel, hacen falta las **categorías** ($K_s \supseteq K_o$) y el permiso **discrecional**. Con "solo el nivel" es incompleta. Y es sujeto, no usuario |
| d) Entropía de la clave 256 → 200 bits si se registra el sonido del disipador: ¿hay flujo? | V | $H(K \mid \text{sonido}) < H(K)$: fluyen 56 bits |

### 5.8 Teoría corta de 1C2026

- **1a (avisar viajes):** factor contexto (§4.3).
- **1b (amenaza, vulnerabilidad, riesgo, exploit):** §4.2. La resolución del PDF está bien.

### 5.9 2C2026 (19/11, de memoria) ⚠ reconstruido

> [!info] Qué es verificado y qué es reconstruido
> Bautista dictó estos ejercicios de memoria el 25/11 (desaprobado; recu el 26/11). **Los enunciados son reconstrucciones**: los números del Shamir, las opciones del multiple choice y el protocolo exacto **no se recuerdan**, así que donde hizo falta inventé datos y lo marco con 🔧. Las cuentas están **verificadas con un script** (todos los subconjuntos de 4 sombras dan el mismo polinomio). El caso Linux es **real y está verificado con fuentes** (CVE-2026-123158, "sshole"). Los audios del amigo que aprobó todavía no llegaron: cuando estén, se suma cómo respondió.

| Ej | Tema | Qué recordaba Bautista | Dónde estudiarlo |
|---|---|---|---|
| 1 | Protocolo con salida firmada | ¿Qué pasa si la salida no va firmada? Si va firmada, ¿cómo se verifica? | §5.9.1 · Resumen clases 5 a 11, Clase 5 |
| 2 | Shamir (4,5) en ℤ₇ | Grado 3, 4 sombras, resolver el sistema y dividir con inversos | §5.9.2 · §5.2 |
| 3 | Pentest de una web en AWS | Componente deprecado, app TypeScript, backend con ORM, empresa acusada de espionaje | §5.9.3 · §4.1 y §5.4 (1C2026 ej 5) |
| 4 | Opción múltiple: una ley de EE.UU. | No recuerda la ley ni la respuesta | §5.9.4 · Clase 11 §3 |
| 5 | Caso real Linux: root con "*" | Hash de root = "*", función de hash que devuelve "*" como error | §5.9.5 |

#### 5.9.1 Protocolo: ¿y si la salida no va firmada? 🔧

No se recuerda el protocolo. El patrón que encaja con lo dictado es un **acuerdo de clave tipo Diffie-Hellman** (o un servidor que devuelve un resultado) **cuya salida viaja firmada**. La respuesta modelo sirve para cualquier variante.

**a) ¿Qué pasa si no se firma?** Nadie puede comprobar **quién** generó la salida ni que **no se modificó** en el camino. Un atacante activo (MITM) la reemplaza por la suya:
- En DH: E intercepta $g^x$ y $g^y$, le manda $g^e$ a cada uno y queda con una clave con A y otra con B. Lee y modifica todo (fila "DH anónimo" de la tabla de la Clase 5, ⭐1C2025).
- Se pierden **integridad** y **autenticación de origen**; y sin firma tampoco hay **no repudio** (un MAC no lo da: los dos conocen la clave).

**b) Si va firmada, ¿cómo se verifica?** En orden:
1. **Conseguir la clave pública del firmante** desde su **certificado** (no de un mensaje sin autenticar, si no el MITM manda la suya).
2. **Validar el certificado** (todo offline): firma de la CA subiendo la **cadena** hasta una raíz confiable, **vigencia**, **identidad** (SAN = con quién creo hablar), **uso** de la clave (firma digital), **revocación** (CRL / OCSP stapling), algoritmos aceptables.
3. **Verificar la firma**: calcular $H(m)$ del mensaje recibido y comprobar con la pública que $\text{Ver}_{pk}(H(m), \sigma)$ da válida (en RSA: $\sigma^e \bmod n = H(m)$ con *padding*).
4. **Chequear qué cubre la firma**: tiene que incluir los **nonces o el timestamp** de esta sesión (si no, **replay** de una salida vieja firmada) y **las identidades** (si no, **misbinding**: firmar $g^x, g^y$ sin nombrar al otro). Arreglo típico: $S_B(g^x, g^y, A)$.
5. Si algo falla: abortar (no "seguir con advertencia").

#### 5.9.2 Shamir (4,5) en ℤ₇ 🔧 números inventados

Lo que recordaba: **5 sombras en total, umbral 4**, te daban 4 puntos, polinomio de **grado 3**, módulo 7. Se puede resolver el sistema con la calculadora; da **fracciones**, y cada fracción $a/b$ se pasa a ℤ₇ como $a \cdot b^{-1} \bmod 7$.

**Enunciado de práctica.** Esquema (4,5) en ℤ₇. Se juntan las sombras $(1,2)\ (2,2)\ (3,3)\ (5,0)$. Hallar el secreto.

**Inversos en ℤ₇** (tenelos a mano): $1^{-1}=1,\ 2^{-1}=4,\ 3^{-1}=5,\ 4^{-1}=2,\ 5^{-1}=3,\ 6^{-1}=6$.

**Sistema** con $f(x)=a_0+a_1x+a_2x^2+a_3x^3$:

$$\begin{cases} a_0+a_1+a_2+a_3=2\\ a_0+2a_1+4a_2+8a_3=2\\ a_0+3a_1+9a_2+27a_3=3\\ a_0+5a_1+25a_2+125a_3=0\end{cases}$$

**Con la calculadora (en ℚ):** $a_0=5,\ a_1=-\tfrac{31}{6},\ a_2=\tfrac{5}{2},\ a_3=-\tfrac{1}{3}$. Pasar a ℤ₇:

| Coef. | En ℚ | Cuenta en ℤ₇ | Resultado |
|---|---|---|---|
| $a_0$ | 5 | — | **5** |
| $a_1$ | $-31/6$ | $-31 \cdot 6^{-1} = -31 \cdot 6 = -186 \equiv 3$ | **3** |
| $a_2$ | $5/2$ | $5 \cdot 2^{-1} = 5 \cdot 4 = 20 \equiv 6$ | **6** |
| $a_3$ | $-1/3$ | $-1 \cdot 3^{-1} = -5 \equiv 2$ | **2** |

$f(x) = 5 + 3x + 6x^2 + 2x^3$, **secreto $S = f(0) = 5$**. Verificación con la sombra que no se usó: $f(4) = 5+12+96+128 = 241 \equiv 3$, y la quinta sombra era $(4,3)$ ✓. Verificado con script: los 5 subconjuntos de 4 sombras dan el mismo polinomio.

> [!tip] Por qué el truco de la calculadora es válido
> La solución en ℚ cumple las 4 ecuaciones con enteros; reducir mod 7 respeta sumas y productos, así que sirve **siempre que ningún denominador sea múltiplo de 7**. Los denominadores salen de las diferencias $x_i - x_j$, que con $x \in \{1,\dots,5\}$ nunca son múltiplo de 7. Si aparece un denominador divisible por 7, el truco no aplica: resolvé con Gauss directamente en ℤ₇.

**Preguntas que suelen acompañar** (ver §5.2): con **3** sombras, $S$ puede ser cualquiera de los 7 valores (verificado: para cada $S$ candidato hay un polinomio de grado 3 que pasa por las 3 sombras y por $(0,S)$), así que $H(S \mid 3 \text{ sombras}) = H(S) = \log_2 7 = 2{,}81$ bits: **no hay flujo**. Con 4, $H = 0$.

#### 5.9.3 Pentest: web en AWS con componente deprecado 🔧

**Lo que recordaba:** arquitectura con un **front web que usa un componente deprecado y sin mantenimiento** (en el dictado sale como "Reaper"/"rapero"; no se pudo identificar), app en **TypeScript** desplegada en **AWS**, **backend que accede con un ORM a una base de datos**, y una empresa **acusada de espionaje**. Pedían **hipótesis de falla** (posiblemente con 2 días de plazo: "era dos días"). Bautista respondió: credenciales filtradas del componente deprecado, algo que no se entiende en el dictado ("a comer una hueva"), e ingeniería social.

**Respuesta modelo.** Primero los **5 pasos de Bishop** (recolección de información → **hipótesis de falla** → prueba → generalización → eliminación) y el **tipo de pentest** (caja negra/gris/blanca, alcance y permiso firmado). Después las hipótesis, cada una con cómo se prueba y cómo se mitiga:

| # | Hipótesis | Cómo se prueba | Mitigación |
|---|---|---|---|
| 1 | **Componente deprecado con CVEs conocidas** (CWE-1104, componente sin mantenimiento) | Identificar versión (headers, `package.json` expuesto, *source maps*), buscar en NVD/GitHub advisories, `npm audit` | Reemplazarlo o aislarlo; SCA en el pipeline (DevSecOps); WAF como parche virtual mientras tanto |
| 2 | **Secretos en el front o en el repo** (claves de AWS, tokens de API en el bundle JS o en `.env` filtrado) | Revisar el JS servido y los *source maps*; buscar las claves en GitHub o en *dumps* de credenciales filtradas | Nada de secretos en el cliente; Secrets Manager; rotar claves; IAM con mínimo privilegio |
| 3 | **Mala configuración de AWS**: bucket S3 público, *security groups* abiertos, **SSRF** hacia el servicio de metadatos (169.254.169.254) para robar credenciales del rol | Enumerar buckets, escanear puertos, probar parámetros que reciben URLs | Bloqueo de acceso público en S3, IMDSv2, segmentación, CSPM |
| 4 | **Inyección a pesar del ORM**: consultas crudas (`query(\`... ${input}\`)`), filtros armados con strings, *mass assignment*, o **IDOR** (pedir el recurso de otro cambiando el ID) | Payloads en los parámetros que llegan a consultas crudas; cambiar IDs logueado como otro usuario | Consultas parametrizadas también en el ORM; validar con esquemas; **mediación completa** en el backend |
| 5 | **Ingeniería social / amenaza interna** (el caso de espionaje lo sugiere: alguien de adentro o *phishing* dirigido) | Campaña de *phishing* simulada (dentro del alcance), revisar quién tiene acceso a qué | Capacitación, MFA resistente a *phishing*, mínimo privilegio, logs a un SIEM, DLP |

> [!note] La respuesta de Bautista
> La hipótesis de credenciales filtradas es buena (entra en la 2). La de ingeniería social también, pero conviene escribirla como hipótesis **verificable** (qué se prueba y cómo) y no como opinión. Lo que más suma en este tipo de caso es **atar cada hipótesis a un componente del diagrama** (front deprecado → 1 y 2, AWS → 3, ORM → 4) y dar **prueba + mitigación** para cada una, como en la tabla de 1C2026 ej 5 (§5.4).

#### 5.9.4 Opción múltiple sobre una ley de EE.UU. 🔧

No se recuerda la pregunta ni lo que respondió. Las leyes de EE.UU. que da la Clase 11 (verificadas en la nota) son estas; casi seguro la pregunta era "qué regula X" o "cuál aplica a tal caso":

| Norma | Qué es | Dato clave |
|---|---|---|
| **HIPAA** (1996) | Ley de EE.UU. | Datos de **salud** (PHI). Retención **6 años** |
| **SOX** (Sarbanes-Oxley, 2002) | Ley de EE.UU. | Información **financiera** de empresas que **cotizan en bolsa**. Retención de auditoría **7 años** |
| PCI DSS | **No es una ley**: estándar contractual de las marcas de tarjetas | Datos de **tarjetas**; obliga a guardar **lo mínimo** |
| GDPR | Reglamento de la **UE**, no de EE.UU. | Datos personales; aplica desde 25/5/2018 |
| Ley 25.326 | **Argentina** | Bancos de datos públicos y privados (art. 1); art. 9 medidas de seguridad |

Trampas típicas: ofrecer PCI DSS o GDPR como "ley de EE.UU." (no lo son), o cruzar salud ↔ finanzas entre HIPAA y SOX.

#### 5.9.5 Caso real: root con "*" y una función de hash que devuelve "*" ✓ verificado

**El caso.** Es **"sshole"**, **CVE-2026-123158**, publicado el **5/11/2026**. Afecta a **OpenSSH anterior a 10.6p2** compilado **sin PAM** sobre **musl libc** (Alpine Linux y otros sistemas con musl). CVSS 3.1: **8,1** (según IONIX, que cita NVD).

**Las dos decisiones, cada una razonable por separado:**
1. **Bloquear una cuenta poniendo "*" en el campo de hash** de `/etc/shadow` (root u otras cuentas sin contraseña). Un hash real (`$6$salt$...`) nunca es "*", así que "ninguna contraseña coincide".
2. **musl `crypt()` devuelve "*" cuando falla** (cambio de 2012 para no devolver NULL y evitar *crashes*). Una forma de fallar: SHA-256/512-crypt **rechazan contraseñas de más de 256 bytes**.

**La combinación.** sshd (sin PAM) hace `crypt(intento, salt)` y compara el resultado con el campo guardado. Con una contraseña de **257 bytes o más**, `crypt()` devuelve "*", que **es igual** al "*" de la cuenta bloqueada → login aceptado. IONIX agrega un detalle: como "*" no tiene salt, sshd toma el salt de otra cuenta con hash `$5$`/`$6$`, así que alcanza con que haya una cuenta con contraseña real en la máquina. Requisitos: `PasswordAuthentication yes` y una cuenta con "*". Root solo queda expuesto directo con `PermitRootLogin yes` (con el valor por defecto `prohibit-password` no se puede entrar a root con contraseña; las fuentes no coinciden en este punto).

**Preguntas que probablemente tomaron y qué responder:**

| Pregunta | Respuesta |
|---|---|
| ¿Qué principio de diseño se violó? | **Valores por defecto seguros (*fail-safe defaults*)**: ante un error hay que **denegar**, no devolver un valor que puede coincidir. También el problema de **señalar el error dentro del mismo dominio de los datos válidos** ("*" vale como error y como hash guardado). Y **mediación completa** mal hecha: la comparación no distingue "falló el hash" de "coincidió" |
| ¿Qué tipo de vulnerabilidad es? | Autenticación incorrecta (CWE-287) por **no chequear bien el valor de retorno** de una función (CWE-252/253). Es un error de **composición**: cada pieza "anda" sola |
| Amenaza / vulnerabilidad / exploit | Vulnerabilidad: la comparación acepta el "*" de error. Amenaza: atacante remoto con acceso al puerto 22. Exploit: mandar una contraseña de ≥ 257 bytes |
| ¿Cómo debería haberse escrito? | `crypt()` debería devolver NULL o un valor que **nunca** coincida con un campo válido, y quien llama debería **chequear el error antes de comparar** y rechazar campos guardados que no son hashes (el fix de OpenSSH 10.6p2 rechaza hashes guardados de menos de 4 caracteres, según IONIX) |
| **¿Qué hacés antes de que llegue el fix?** | 1) **`PasswordAuthentication no`** (y `KbdInteractiveAuthentication no`): solo clave pública. Probar primero que tu clave funciona, con una sesión abierta. 2) **`PermitRootLogin no`** (o `prohibit-password`). 3) **Restringir el acceso al puerto SSH**: firewall, allowlist de IP, VPN o bastión. 4) Si la build lo permite, **`UsePAM yes`** (con PAM no es vulnerable). 5) **Revisar logs** buscando `Accepted password for` en cuentas sin contraseña, y tratar cualquier login raro como compromiso. 6) Cuando sale el parche: actualizar **y reiniciar sshd** (actualizar el paquete no reemplaza el proceso que ya corre) |

> [!warning] Lo que las fuentes **no** recomiendan
> Cambiar "*" por "!" en `/etc/shadow` aparece como "cuentas con ! no afectadas" (IONIX), pero ninguna fuente lo da como mitigación oficial. Si lo ponés en el parcial, decilo como medida complementaria, no como la principal.

**Fuentes del caso:** [Orca Security, 5/11/2026](https://orca.security/resources/research/sshole-openssh-authentication-bypass-gives-attackers-root-on-alpine-linux/) · [IONIX, CVE-2026-123158](https://www.ionix.io/threat-center/cve-2026-123158/) · [viruchith, explotación](https://viruchith.com/articles/the-longest-password-in-the-world-exploiting-sshhole-on-alpine-musl/).

---

## 6. Plan hasta el 19/11

| Cuándo | Qué |
|---|---|
| Hasta el 2/11 | Bloques 1 a 3 del núcleo (las cuentas). Son los más rápidos y no dependen de clases que falten |
| 2/11 – 8/11 | Bloque 4 (casos) y 6 (vulnerabilidades), con la guía 9 cuando salga |
| 9/11 – 12/11 | Bloque 5 (empresa) con la clase 10 y la guía 10; §4.4 con la clase 11. Llevá a consultas: **¿entra Shamir? ¿y Shamir sobre $\mathbb{F}_{2^n}$?** |
| 13/11 – 18/11 | Hacé 2C2025 y 1C2025 cronometrados sin mirar, corregí con la §5. Repasá los V/F |

> [!note] Plan actualizado al 30/10
> **30/10 – 2/11:** los ⭐ de las guías 6, 7 y 8 (§0). **3/11 – 8/11:** los ◐ de las guías 5–8 y la guía 9. **9/11 – 12/11:** guía 10 y clase 11; llevá a consultas la duda de Shamir. **13/11 – 18/11:** los 6 parciales en orden, cronometrados.

---

## Fuentes

- `_Material/criptografia_&_seguridad/examenes/segundos parciales/Cripto - Segundos Parciales.pdf` (6 parciales con resolución de un alumno), `Cronograma.pdf`, `practicas/Clase 8.pdf`, `practicas/Clase 9.pdf`, `practicas/Clase Shamir simple.pdf`.
- Slides `teoricas/Clase 09 - Flujo de informacion y malware.pdf`, `Clase 10 - Seguridad en la empresa.pdf` y `Clase 10b - Pentesing.pdf` (agregadas el 30/10).
- Pentest: metodología de hipótesis de falla de Bishop ([notas de M. Bishop, UC Davis](https://nob.cs.ucdavis.edu/classes/ecs153-2006-01/outlines/2006-01-25.html); en el libro se agrega el paso de eliminación).
- Zero trust: NIST SP 800-207, fuentes del *policy engine* (verificadas en [arXiv 2511.18568](https://arxiv.org/pdf/2511.18568), que las cita).
- Ley 25.326, art. 1: [texto oficial](https://www.argentina.gob.ar/normativa/nacional/64790/texto).

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

- [Cripto - Mega Resumen Segundo Parcial](Cripto%20-%20Mega%20Resumen%20Segundo%20Parcial.md) — teoría y ejercicios de las guías 5–8; esta nota le suma los parciales
- [Clase 6 - Políticas y control de acceso](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md) — modelos, RBAC, RLS en PostgreSQL, resolución de conflictos
- [Clase 7 - Autenticación](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md) — factores y Anderson
- [Clase 8 - Principios de diseño y vulnerabilidades](Clase%208%20-%20Criptograf%C3%ADa%20-%20Principios%20de%20dise%C3%B1o%20y%20vulnerabilidades.md) — amenaza, vulnerabilidad, riesgo, CWE
- [Clase 9 - Flujo de información y malware](Clase%209%20-%20Criptograf%C3%ADa%20-%20Flujo%20de%20informaci%C3%B3n%20y%20malware.md) — entropía y canales laterales
- [Clase 10 - Seguridad en la empresa y pentesting](Clase%2010%20-%20Criptograf%C3%ADa%20-%20Seguridad%20en%20la%20empresa%20y%20pentesting.md) — zero trust, DevSecOps, PAM, nube, tipos de pentest y hipótesis de falla

<!-- notas-relacionadas:fin -->
