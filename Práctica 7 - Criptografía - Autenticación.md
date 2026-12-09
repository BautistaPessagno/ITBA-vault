---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Práctica
Created: 2026-11-05
temas:
  - autenticación
  - principal e identidad
  - factores de autenticación
  - componentes de un sistema de autenticación
  - autenticación multifactor
  - contraseñas de un solo uso
  - HOTP
  - TOTP
  - autenticación federada
  - SSO
  - SAML
  - OpenID Connect
  - LDAP
  - Active Directory
  - fuerza bruta
  - ataque de diccionario
  - credential stuffing
  - tablas arco iris
---
# Práctica 7 - Autenticación

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Fuente
> Práctica del **19/10/2026** ([PDF, 9 diapositivas](%5FMaterial/criptografia_%26_seguridad/practicas/Clase%207.pdf)). Nota armada el 5/11/2026 solo con las diapositivas. La teoría completa (Anderson, salt, HOTP/TOTP en detalle) está en la [Clase 7 - Autenticación](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md).

## Resumen

**Autenticar** es asociar una **identidad** a un **principal**. La entidad aporta información de uno o más **factores** (algo que tiene, sabe o es) y el sistema la compara con lo que guarda. La práctica formaliza los componentes del sistema (A, C, F, L, S), y repasa MFA, contraseñas de un solo uso, autenticación federada y ataques a contraseñas.

## Principal e identidad

| | |
|---|---|
| **Principal** | Entidad única (usuario, sujeto). Puede tener varias identidades (roles) |
| **Identidad** | Representación computacional de una entidad. Ej.: tu usuario en *pampero* |

Usos: **control de accesos** y **asignación de recursos**.

**Factores:**

| Factor | Ejemplo |
|---|---|
| Algo que **tiene** | Tarjeta, token |
| Algo que **sabe** | Contraseña |
| Algo que **es** | Biometría |

**Pasos:** (1) la entidad aporta información que acredita su identidad; (2) se analiza; (3) se determina si está asociada a esa entidad.

## Componentes de un sistema de autenticación

| Conjunto | Qué es | Ejemplo con contraseñas |
|---|---|---|
| $A$ — información de autenticación | Con la que la entidad prueba quién es | Las contraseñas |
| $C$ — información complementaria | Lo que guarda el sistema | Los hashes |
| $F$ — funciones de complementación $A \to C$ | Transforman $A$ en $C$ | $H(p) = hash(p)$ |
| $L$ — funciones de autenticación $A \times C \to \{true, false\}$ | Verifican la identidad | $eq(p, h) = true$ si $hash(p) = h$ |
| $S$ — funciones de selección | Crean o cambian $A$ o $C$ | Cambiar la contraseña |

## Autenticación multifactor

Dos o más factores **distintos**: contraseña + biométrico (sabe + es), contraseña + token (sabe + tiene). Dos contraseñas no son MFA (mismo factor).

## Contraseñas de un solo uso (OTP)

Válidas para una sola sesión o transacción. Hay que resolver la **generación seudoaleatoria** y la **sincronización** entre usuario y sistema.

| | Contador | Cómo |
|---|---|---|
| **HOTP** (RFC 4226) | Un contador $c$ sincronizado | HMAC-SHA1 de la clave $k$ y $c$, truncado |
| **TOTP** (RFC 6238) | El tiempo: $c = \lfloor t / 30\text{ s} \rfloor$ | Igual que HOTP con contador temporal |

## Autenticación federada

Un único conjunto de credenciales da acceso a varias aplicaciones. Colaboran **proveedores de identidad (IdP)** y **proveedores de servicios (SP)**.

- **SSO** (*Single Sign On*): un solo inicio de sesión, acceso a varias aplicaciones.
- **SAML** (*Security Assertion Markup Language*): estándar (XML) para que el IdP le comunique al SP que el usuario está autenticado.
- **OIDC** (*OpenID Connect*): capa de **autenticación** sobre **OAuth 2.0** (que por sí solo es de *autorización*).

**En sistemas operativos:** un conjunto de credenciales para varios servidores.
- **LDAP** (*Lightweight Directory Access Protocol*): directorio que permite búsquedas y guarda información de autenticación.
- **Active Directory**: el directorio de Microsoft, usa LDAP (y Kerberos).

## Ataques a contraseñas

| Ataque | Qué hace |
|---|---|
| **Fuerza bruta** | Prueba exhaustiva |
| **Diccionario** | Lista de palabras comunes |
| **Credential stuffing** | Prueba contraseñas filtradas de otros sitios (la diapositiva dice "password stuffing") |
| **Tablas arco iris** | Tablas precalculadas de hashes; el **salt** las inutiliza |
| **Robo** | Phishing, MITM, ingeniería social |

## Preguntas de repaso

1. ¿Contraseña + PIN es autenticación multifactor? ¿Por qué?
2. En el ejemplo de contraseñas, ¿qué es $C$ y por qué no se guarda $A$?
3. ¿Qué problema de sincronización tiene HOTP que TOTP no tiene, y al revés?
4. ¿Por qué OAuth 2.0 solo no alcanza para autenticar y hace falta OIDC?

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 7 - Autenticación](Clase%207%20-%20Criptograf%C3%ADa%20-%20Autenticaci%C3%B3n.md) — teórica: HOTP/TOTP con la fórmula de truncado, salt y Anderson.
- [Práctica 4 - MACs, hash y cifrado autenticado](Pr%C3%A1ctica%204%20-%20Criptograf%C3%ADa%20-%20MACs%2C%20hash%20y%20cifrado%20autenticado.md) — define el HMAC que usa HOTP.
- [Práctica 6 - Políticas, modelos y control de acceso](Pr%C3%A1ctica%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%2C%20modelos%20y%20control%20de%20acceso.md) — práctica anterior (5/10).
- [Mega resumen del 2P](Cripto%20-%20Mega%20Resumen%20Segundo%20Parcial.md) — contraseñas, Anderson y salt (§7) y autenticación conceptual (§8) para el parcial.

<!-- notas-relacionadas:fin -->
