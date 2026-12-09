---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Parcial
  - Repaso
Created: 2026-11-22
Updated: 2026-11-22
Cuatri: "2C"
temas:
  - recuperatorio segundo parcial
  - plan de repaso
---
# Cripto: guía de repaso para el recuperatorio del 2P

Esta nota **no tiene teoría nueva**. Es un índice ordenado de lo que ya tenés: para cada clase dice **qué nota leer**, **cómo chequear la teoría** y **qué ejercicios rehacer** (guía + práctica), y dónde corregir.

> [!info] Fecha y alcance (verificado el 22/11 en `_Material/criptografia_&_seguridad/Cronograma.pdf`)
> - **Recuperatorio: jueves 26/11/2026.** El cronograma dice "tentativo" y el lunes 23/11 es feriado. Confirmalo en el Campus.
> - Entran las **clases 6 a 11** y las **guías 5 a 10**, igual que el 2P del 19/11.
> - **También entran protocolos del 1er parcial** (lo avisaste el 17/11 para el 2P; asumo que sigue igual en el recu). Eso suma la clase 5 y los ejercicios de protocolos de la guía 4.

> [!important] Agregado el 25/11: el 2P del 19/11 reconstruido
> Los 5 ejercicios que tomaron el 19/11 están resueltos en la [[Cripto - 2P - Guía de estudio y parciales|Guía 2P]] **§5.9**: protocolo con firma, Shamir (4,5) en ℤ₇ con fracciones, pentest de una web en AWS, ley de EE.UU. (HIPAA/SOX) y el caso real de root con "*" (CVE-2026-123158). **Hacelos primero**: es lo más parecido a lo que te puede tocar mañana.

## Cómo usar esta nota

Para cada clase, en este orden:

1. **Leé** la nota de clase (o la sección indicada). Si tenés poco tiempo, leé solo la sección de esa clase en [[Cripto - 2P - Resumen clases 5 a 11]].
2. **Teoría sin mirar:** contestá en voz alta o en papel las **Preguntas de repaso** que están al final de cada nota de clase. Si no te sale una, volvé a la sección y marcala.
3. **Rehacé** los ejercicios ⭐ de la guía sin mirar la solución. Después los ◐ si llegás.
4. **Corregí** con la nota indicada (no con la resolución del alumno del PDF de parciales: tiene errores, marcados con ⚠ en la [[Cripto - 2P - Guía de estudio y parciales|Guía 2P]] §5).

Marcas: ⭐ sí o sí (sale en casi todos los parciales) · ◐ si llegás · ○ salteable (no salió en ninguno de los 6 segundos parciales).

Tildá `- [ ]` a medida que avanzás.

---

## Clase 5: Protocolos (lo que entra del 1P)

**Leer:** [[Cripto - 2P - Resumen clases 5 a 11]] "Clase 5" (sobre todo 5.6, la receta y la tabla "Si ves… / Es… / Ataque"). Si necesitás más detalle: [[Clase 5 - Criptografía - Protocolos]] (nota de la clase) y [[Práctica 5 - Criptografía - Clave pública, Diffie-Hellman y RSA]].

**Teoría sin mirar:**
- [ ] Diferencia entre transporte y acuerdo de clave. ¿Por qué DH solo no autentica?
- [ ] Needham-Schroeder simétrico: ¿qué falla (Denning-Sacco) y cómo se arregla?
- [ ] TLS: para qué sirven los nonces de cliente y servidor y el *Finished*.
- [ ] Qué ataques probar siempre: replay, MITM, reflexión, *misbinding*, masquerading.
- [ ] Preguntas de repaso de [[Práctica 5 - Criptografía - Clave pública, Diffie-Hellman y RSA]].

**Rehacer:**
- [ ] ⭐ Guía 4, ejercicios de protocolos: **2, 3, 4, 6, 7 y 9**. Solución oficial en `_Material/.../guias/soluciones/Guia 4 - ... - Soluciones.pdf` y fichas en [[Cripto - Resumen Primer Parcial]] §13.3.
- [ ] ⭐ El **Ej 1** de los primeros parciales 2C2025, 1C2025, 1C2023 y 1C2018 (`examenes/Cripto - Primeros Parciales.pdf`). Corregí con [[Cripto - Resumen Primer Parcial]] §2.
- [ ] ◐ Viejos, si sobra tiempo: 2015 E5 y 2016 E2 (están en `examenes/primeros parciales/`).

---

## Clase 6: Políticas, modelos y control de acceso (+ Shamir)

**Leer:** [[Clase 6 - Criptografía - Políticas y control de acceso]] §4 (BLP, Biba, Clark-Wilson), §5 (MAC/DAC), §8 (conflictos). Práctica: [[Práctica 6 - Criptografía - Políticas, modelos y control de acceso]]. Shamir: [[Práctica - Criptografía - Secreto compartido de Shamir]].

**Teoría sin mirar:**
- [ ] Reglas de lectura y escritura de BLP, Biba estricto, *ring* y *low-water-mark* (con dominancia y categorías).
- [ ] Clark-Wilson: CDI, UDI, TP, IVP y las reglas de certificación y ejecución. ¿En qué se diferencia de Biba?
- [ ] Modelo vs política vs regla (lo tomaron en 2C2025).
- [ ] Conflictos de ACL: unión, *grant all*, *first match*, *override*, *augment*.
- [ ] Preguntas de repaso de la nota de clase y de la Práctica 6.

**Rehacer (Guía 6):**
- [ ] ⭐ Ej 1 a 5 (BLP y Biba). Corregí con [[Cripto - Mega Resumen Segundo Parcial|Mega]] §1.
- [ ] ⭐ Ej 6, 7 y 8 (Clark-Wilson). Mega §5.
- [ ] ⭐ Ej 14 y 15 (Shamir). Antes hacé `practicas/Clase Shamir simple.pdf`. Mega §9 y Guía 2P §5.2 (secretos verificados).
- [ ] ◐ Ej 13 (RBAC con jerarquía). Mega §10.
- [ ] ○ Ej 9 a 12 (matriz, ACL, Unix). Mega §2.
- [ ] ⭐ La plantilla "sos el CSO" de la [[Cripto - 2P - Guía de estudio y parciales|Guía 2P]] §3, aplicada a Palantir (2C2025 ej 1) y ONU deepfakes (1C2025 ej 5).

---

## Clase 7: Autenticación

**Leer:** [[Clase 7 - Criptografía - Autenticación]] §3 y §4 (factores), §8 (Anderson), §10 (salt), §12 y §13 (challenge-response, OTP). Práctica: [[Práctica 7 - Criptografía - Autenticación]].

**Teoría sin mirar:**
- [ ] Fórmula de Anderson y cómo entra el salt. Tamaños de alfabeto (26, 36, 52, 62, 95).
- [ ] Multifactor vs multicanal, y por qué la recuperación por SMS rompe la independencia de canales.
- [ ] HOTP vs TOTP. Para qué sirve PBKDF2.
- [ ] Preguntas de repaso de la nota de clase y de la Práctica 7.

**Rehacer (Guía 7):**
- [ ] ⭐ Ej 2 (Anderson). Mega §7. ⚠ La solución oficial del 2c usa 26^8 y es 36^8.
- [ ] ⭐ Ej 3 (multifactor vs multicanal). Mega §8. ⚠ La solución del 3c responde "tarjeta + iris"; el enunciado dice password + iris.
- [ ] ◐ Ej 1 (componentes A, C, F, L, S) y ej 5 (password manager). Mega §8.
- [ ] ⭐ Anderson de parciales: 1C2025 ej 3, 1C2025R ej 4, 1C2023R ej 1. Guía 2P §5.1.

---

## Clase 8: Principios de diseño y vulnerabilidades

**Leer:** [[Clase 8 - Criptografía - Principios de diseño y vulnerabilidades]] §2 (Saltzer & Schroeder), §4 a §7 (amenaza, vulnerabilidad, CVE/CWE/OWASP), §8 (STRIDE). Para Guía 9: [[Cripto - 2P - Resumen clases 5 a 11]] 8.3 (tabla de vulnerabilidades). Práctica: `practicas/Clase 8.pdf` (principios) y `practicas/Clase 9.pdf` (seguridad en aplicaciones); no tienen nota propia.

**Teoría sin mirar:**
- [ ] Los 8 principios con un ejemplo de violación cada uno (⚠ "mecanismos exclusivos" es *least common mechanism*, no defensa en profundidad).
- [ ] Amenaza vs vulnerabilidad vs riesgo vs exploit (1C2026 ej 1).
- [ ] Para cada vulnerabilidad de la tabla 8.3: causa, defensa y la trampa (banear IP no sirve contra CSRF; el *garbage collector* no sirve contra buffer overflow; la causa de la inyección SQL es mezclar datos con control).
- [ ] Preguntas de repaso de la nota de clase.

**Rehacer:**
- [ ] ◐ Guía 8, "Principios" ej 1 y 2. Mega §6.
- [ ] ⭐ Guía 9, las 12 actividades. Enunciados en `_Material/criptografia_&_seguridad/guias/Guia 9 - Seguridad en aplicaciones.pdf`. **No hay solución oficial**: corregí con la tabla 8.3 del Resumen clases 5 a 11 y la Guía 2P §4.2. Prioridad: act 1 (SQLi), 2 (XSS), 3 (CSRF), 8 y 9 (buffer overflow), 7 (race condition).
- [ ] ⭐ Parciales: 1C2024 ej 4 (programación defensiva) y ej 5 (inyección SQL), 1C2025 ej 2.3 (CSRF). Guía 2P §4.2 y §5.5.

---

## Clase 9: Flujo de información y malware

**Leer:** [[Clase 9 - Criptografía - Flujo de información y malware]] §1 a §3 (confinamiento, canales, control de flujo), §5 y §6 (malware y ciclo de ataque). Entropía: Mega §4.

**Teoría sin mirar:**
- [ ] Fórmulas de entropía condicional y cuándo hay flujo (explícito e implícito). ⚠ La entropía máxima es log2 n, no 1/n (errata de la slide de práctica).
- [ ] Canal encubierto vs canal lateral (Spectre/Meltdown).
- [ ] Virtualización vs sandbox vs contenedores.
- [ ] Tipos de malware y las etapas del ciclo de ataque.
- [ ] Preguntas de repaso de la nota de clase.

**Rehacer (Guía 8, parte flujo):**
- [ ] ⭐ Ej 2, 3 y 4 (entropía). Mega §4 (verificados con script).
- [ ] ⭐ Parciales: 1C2025R ej 3 (entropía del OTP), 1C2024 ej 1 (Zeo), 1C2025 ej 4 (Shamir + entropía). Guía 2P §5.3.
- [ ] ○ Ej 1 y 5 a 7 (canales encubiertos). Mega §3.

---

## Clase 10: Seguridad en la empresa y pentesting

El tema que más ítems sumó en los parciales (11 de 48).

**Leer:** [[Clase 10 - Criptografía - Seguridad en la empresa y pentesting]] completa, con foco en §2 (defensa en profundidad vs zero trust), §4 (DevSecOps), §7 y §9 (pentest y método de Bishop). Después la [[Cripto - 2P - Guía de estudio y parciales|Guía 2P]] §4.1. Si querés algo cortito: [[Privileged Access Managemet]] (tu nota de PAM).

**Teoría sin mirar:**
- [ ] Componentes de zero trust (*policy engine*, *policy administrator*, PEP) y en qué se diferencia de defensa en profundidad.
- [ ] Los **5 pasos de Bishop** del pentest (hipótesis de falla). En el parcial van esos, no los 6 de la slide.
- [ ] Por qué "el pentest garantiza la seguridad" es falso (2C2025 ej 5).
- [ ] DevSecOps por etapa, WAF (firewall de capa 7, no "modelo"), RAID vs cluster vs par HA vs balanceo.
- [ ] Red, blue y purple team; BAS.
- [ ] Preguntas de repaso de la nota de clase.

**Rehacer:**
- [ ] ⚠ **Guía 10 no está en tu vault** (`guias/` llega hasta la 9). Si la tenés, pasámela y la sumo acá.
- [ ] ⭐ Parciales: 1C2026 ej 5 (startup y pentest con 3 hipótesis), 2C2025 ej 5 (Tesla), 1C2025 ej 1 (sueldos en 3 capas), 1C2025 ej 2 (DevOps, RAID). Guía 2P §5.4 y §5.5.

---

## Clase 11: Protección de datos

**Leer:** [[Clase 11 - Criptografía - Protección de datos]] §2 (ciclo), §3 (governance y Ley 25.326), §5 (cifrado en reposo, tránsito, en uso y homomórfico), §7 y §8 (DLP y respuesta a incidentes). Las erratas de las slides están en la sección "Erratas de las slides (resumen)".

**Teoría sin mirar:**
- [ ] Estados del dato (reposo, tránsito, uso) y qué protege a cada uno.
- [ ] KEK/DEK y BYOK vs HYOK (en BYOK la nube tiene copia de la clave).
- [ ] Qué es el cifrado homomórfico y en qué escenario sirve: f(Enc(x)) = Enc(f(x)).
- [ ] Qué hacer en las primeras 24 h de un incidente.
- [ ] Preguntas de repaso de la nota de clase.

**Rehacer:**
- [ ] ⭐ 2C2025 ej 3 (homomórfico) y ej 2 (Ley 25.326). Guía 2P §4.4.
- [ ] ◐ 1C2024 ej 2 (interceptar TLS en Android).

---

## Guía 5: OpenSSL y JCE (salteable)

No salió en ninguno de los 6 parciales. Si sobra tiempo: ◐ ej 2, 3 y 4 (ECB vs CBC, `-pbkdf2`, `-K`/`-iv`). Corregí con Mega §11. No tiene solución oficial.

---

## Plan hasta el jueves 26/11

| Día | Qué |
|---|---|
| **Dom 22 (noche)** | Leé el [[Cripto - 2P - Resumen acotado (video-clase)|Resumen acotado]] de punta a punta para ubicarte. Anotá qué ejercicios del 2P te fueron mal |
| **Lun 23 (feriado)** | Clases 6 y 7: teoría + Guía 6 ⭐ + Guía 7 ⭐ + Shamir y Anderson de parciales |
| **Mar 24** | Clases 8 y 9: teoría + Guía 8 (entropía) + Guía 9. A la tarde, protocolos (clase 5 + Guía 4) |
| **Mié 25** | Clases 10 y 11 (los temas que más suman). Después un parcial entero cronometrado (2 h): **1C2025 recuperatorio** o **1C2026**, y corregí con la Guía 2P §5 |
| **Jue 26** | Banco de V/F del [[Cripto - 2P - Resumen clases 5 a 11]] tapando las respuestas, y "Los 10 minutos antes de entrar" |

> [!tip] Si sabés en qué te fue mal
> Empezá por esas clases y corré el resto. Las cuentas (Anderson, Shamir, entropía) son los puntos más seguros: si alguna falló, va primero.

## Lo que falta en el material

- **Guía 10** (seguridad en la empresa): no está en el vault.
- **Sin solución oficial:** guías 5, 8 y 9. Las soluciones de la 8 están en el Mega (verificadas con script); la 9 se corrige con la tabla 8.3.
- **Prácticas de las clases 8 y 9** (`practicas/Clase 8.pdf`, `Clase 9.pdf`): no tienen nota propia, pero el contenido está cubierto por las notas de clase 8 y 9.

## Notas relacionadas

- [[Materia - Criptografía y Seguridad]]
- [[Cripto - 2P - Guía de estudio y parciales]]: lista de ejercicios, parciales resueltos y verificados
- [[Cripto - 2P - Resumen clases 5 a 11]]: una sección por clase
- [[Cripto - Mega Resumen Segundo Parcial]]: recetas y ejercicios de las guías 5 a 8
- [[Cripto - Resumen Primer Parcial]]: protocolos (§2 y §13)
