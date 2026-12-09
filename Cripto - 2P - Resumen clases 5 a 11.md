---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Resumen
  - Parcial
Created: 2026-11-19
Updated: 2026-11-19
temas:
  - segundo parcial
  - protocolos
  - PKI
  - TLS
  - Shamir
  - modelos de seguridad
  - control de acceso
  - autenticación
  - principios de diseño
  - vulnerabilidades
  - flujo de información
  - malware
  - seguridad en la empresa
  - protección de datos
---
# Cripto 2P: resumen de las clases 5 a 11 (temario completo)

Parcial: **jueves 19/11/2026**. Cubre **todo el contenido** de cada clase, no solo lo que ya tomaron. Lo que salió en parciales viejos está marcado con ⭐ para que sepas dónde están los puntos seguros, pero el resto también está.

Fuentes: las notas de clase del vault (cada una verificada contra slides, grabación y fuentes primarias), la nota `Clase 5 - Criptografía - Protocolos.md`, la [[Cripto - 2P - Guía de estudio y parciales|Guía 2P]], el [[Cripto - Mega Resumen Segundo Parcial|Mega resumen]] y el [[Cripto - Resumen Primer Parcial|Resumen del 1P]] §2 y §13. Las cuentas se rehicieron en Python el 19/11.

> [!tip] Formato del parcial
> 5 ejercicios mezclando: **cuentas** (Anderson, Shamir, entropía), **casos para redactar** (empresa, elegir modelo), **opción múltiple**, **V/F corrigiendo una palabra**, y este cuatri también **un protocolo del 1P** para analizar.

---

# Clase 5: Protocolos

Un protocolo combina primitivas (cifrado, MAC, hash, firma, intercambio de claves) para dar servicios que ninguna da sola. La clase ve cuatro: **PKI**, **Needham-Schroeder**, **TLS** y **criptografía de umbrales (Shamir)**. Bibliografía: Bishop cap. 11, RFC 8446.

## 5.1 Atacante activo y MITM

- Las pruebas de intercambio de claves (DH, experimento KE) suponen atacante **pasivo**. El **activo** puede **omitir, reescribir, reordenar y repetir** mensajes. A diferencia de un error de red, lo hace a propósito y elige cuándo.
- **MITM**: A pide la pública de B; E intercepta y le da la suya. A cifra con pk_E, E descifra, lee, puede modificar y recifra con pk_B. Ni A ni B se enteran; no se rompió ninguna primitiva. Es el mismo ataque que el MITM sobre DH.
- El problema es de **administración de claves**: proteger la **integridad de la asociación identidad ↔ clave pública** (problema de autenticación). No se puede evitar que E exista; sí **detectar** que la clave no es la de B.
- Por qué no aplica a simétrico: la solución es un documento **público**; una clave simétrica publicada deja de servir.

## 5.2 PKI y certificados

- **Certificado** = identidad + **clave pública** (+ para qué criptosistema) + emisión y validez + **tipo de uso** + n° de serie, todo **firmado por una autoridad** (la CA). Estructura: `Cert = (TBS, Sign_skCA(H(TBS)))`. **Nunca** contiene una clave privada.
- Identidad según dueño: servidor → dominio/IP · email → dirección · empresa → razón social · persona → DNI/CUIT.
- **Todo certificado vence** (las claves se copian, se pierden, la gente se va). Validez decreciente hacia abajo: raíces ~30 años, certificados finales poco (hoy máximo 200 días para TLS, bajando a 47 en 2029).
- **Tipo de uso** importa: en textbook RSA firmar = descifrar, así que una clave para ambas cosas es atacable.
- No hace falta que el certificado dependa del mensaje: certifica una **clave**. Si E reenvía el certificado de B, A cifra con pk_B y E no puede leer. Si E cambia la clave, rompe la firma de la CA.
- **Uso**: (1) pedir el certificado (a B o a un directorio); (2) verificar identidad (hoy el **SAN**, no el CN); (3) obtener la clave; (4) verificar validez y uso; (5) verificar **integridad = firma de la CA** → hace falta la pública de la CA → cadenas.
- **Cadena de confianza**: "confiar" = tener la pública de la CA en la máquina. Cada CA presenta su certificado firmado por otra hasta una **raíz autofirmada** (emisor = sujeto) preinstalada en SO/navegador/JVM. El servidor manda la cadena entera (evita round trips). Intermedias por país/filial; la raíz casi no firma.
- **Validaciones entre CA**: confiar directo en la otra CA, **certificación cruzada** (una firma a la otra), o listas de CAs reconocidas.
- **Protección de raíces**: usarlas lo menos posible, generadas offline, clave partida en pedazos guardados en lugares distintos. **Certificate Transparency** (logs públicos append-only) y registros DNS **CAA**. Una CA que emite mal se saca de los almacenes (DigiNotar 2011 quebró; Symantec; Entrust 2024).
- **Instalar una raíz falsa** en una máquina = poder emitir certificados para cualquier sitio (ataque en sí mismo).
- **X.509 v3**: versión, serie, algoritmo de firma, **issuer**, validez (Not Before/After), **subject**, clave pública del sujeto, extensiones (Basic Constraints CA:TRUE, Key Usage, SAN), firma.
- **Verificar X.509** (todo **offline**): (1) clave del emisor (recursivo hasta raíz); (2) **firma**; (3) **vigencia**; (4) **identidad**; (5) **uso**; (6) **revocación**; (7) algoritmos aceptables (MD5/SHA-1 no).
- **Revocación** = invalidar antes de vencer (clave robada, empleado que se fue). Choca con la validación offline. Revocar no debe ser fácil (la CA pide prueba: firmar con la privada; o canales alternativos con 24 h para anular).
  - **CRL**: lista firmada de revocados, una por CA, solo el emisor revoca, sale de la lista al vencer.
  - **OCSP**: consulta online por certificado (cara, y le dice a la CA qué visitás).
  - **OCSP stapling**: el **dueño** consigue cada tanto una respuesta firmada "está válido ahora" y la abrocha a la cadena → el cliente valida offline.
  - Hoy: OCSP opcional y CRL obligatoria (2023); Let's Encrypt apagó OCSP en 2025; la tendencia es certificados de vida muy corta.
- **PKI** = certificados + protocolos estandarizados (RFC) para pedirlos, recibirlos y revocarlos. Resuelve la **integridad de claves públicas** con **firma digital**; produce "una clave pública con garantías", independiente del uso.
- ⭐ 1C2018: "La validación de un certificado incluye… **verificar la firma de la CA**" (nunca "la clave privada contenida").

## 5.3 Needham-Schroeder simétrico (KDC)

Cada entidad comparte una **clave larga** con el KDC (ka, kb); no hay clave entre A y B. Escala con muchas entidades. Base de **Kerberos** y Active Directory.

**Primera aproximación**: 1. A → KDC: pedido; 2. KDC → A: `{ks}ka ‖ {ks}kb`; 3. A → B: `{ks}kb`.
- Problemas: **replay** (para B todo empieza en 3; se puede repetir la sesión entera) y **key reuse** (reinyectar el mensaje 2 viejo fuerza la misma ks).

**Needham-Schroeder (1978)**:
```
1. A → KDC: A ‖ B ‖ r1
2. KDC → A: { A ‖ B ‖ r1 ‖ ks ‖ {A ‖ ks}kb }ka
3. A → B:   {A ‖ ks}kb                (token)
4. B → A:   {r2}ks
5. A → B:   {r2 − 1}ks
```
- 2 cifrado con ka → viene del KDC; r1 → no es repetición; A y B adentro → no reusan una respuesta para otras entidades (1 va en claro y E podría cambiar B).
- Token con A adentro → B sabe con quién habla.
- 4–5 **challenge-response**: solo quien tiene ks responde; `−1` para que no le reflejen a B su propio mensaje 4.
- **Ataque Denning-Sacco (1981)**: E rompe una ks vieja (años después), reinyecta el token viejo en el paso 3, contesta el desafío y **suplanta a A**. Nada dice **cuándo** se generó el token.
- **Arreglo**: timestamp T en el token: `{A ‖ T ‖ ks}kb`, B acepta si `|Clock − T| < Δt1 + Δt2` (Δt1 desfase de relojes, Δt2 retardo de red). Kerberos rechaza > 5 min. Alternativa sin relojes (1987): nonce de B que viaja al KDC y vuelve en el token.

**Los 4 recursos**
| Recurso | Qué es | Contra qué |
|---|---|---|
| **Token** | dato cifrado que uno recibe para pasárselo a otro (tickets Kerberos, tokens OAuth) | que el intermediario no lea el secreto |
| **Claves cortas / largas** | la larga solo transporta, la corta se usa y descarta (access vs refresh token) | que una clave caída exponga muchas sesiones; más texto cifrado con una clave = más ataque |
| **Nonce + challenge-response** | número de un solo uso que vuelve procesado | replay, key reuse, suplantación. Necesita ida y vuelta |
| **Timestamp** | hora de generación con tolerancia | replay a largo plazo. Un solo mensaje, pero requiere relojes sincronizados |


## 5.4 TLS

- **Canal seguro**: sin problemas de confidencialidad ni integridad contra ningún atacante. TLS da **confidencialidad, integridad y autenticación** (servidor siempre, cliente opcional = **mTLS**, típico servidor a servidor). Depende de **PKI**. ⭐ **No** usa KDC y **no** da no repudio.
- SSL = versión original (Netscape); TLS = su evolución. SSL 2.0/3.0 prohibidos, TLS 1.0/1.1 deprecados, **1.2** fallback, **1.3** el que se usa. TLS 1.2 se codifica `{3,3}`. Sobre transporte confiable (TCP); **DTLS** para datagramas.
- Va entre aplicación y transporte, transparente para la app una vez abierta la conexión. HTTPS, SMTPS, IMAPS, FTPS, LDAPS = protocolo sobre TLS (SSH **no**: tiene su propio protocolo).
- **Record**: fragmenta (máx 2¹⁴ bytes), comprime, MAC, cifra, header. Hoy: sin compresión (**CRIME**) y solo **AEAD** (MAC-then-encrypt con CBC dio POODLE, Lucky 13).
- **Tipos de mensaje**: Handshake (80 % de la spec), Application data, **Alert** (fuera de banda), **Change Cipher Spec**.
- **Cipher suites**: TLS negocia un menú (intercambio, cifrado, integridad, autenticación) porque la cripto se vuelve obsoleta. Suites **EXPORT** (512/40 bits) por la ley de "munición de guerra" → ataques **FREAK** y **Logjam** (2015).
- **Sesión** (puede tener muchas conexiones): Session ID, certificado del par, algoritmos, **master secret 48 bytes**. Reanudar = handshake abreviado. **Conexión**: aleatorios, **claves distintas por dirección** (evita reflexión), claves de MAC, IVs, **números de secuencia** (detectan replay, omisión, reordenamiento).
- **Handshake 1.2** (2 round trips):
  1. **ClientHello**: versión máxima, **r1**, Session ID, lista de cipher suites y compresiones.
  2. **ServerHello**: el **servidor decide** versión (= min) y una suite, **r2**. + **Certificate** (cadena) + **ServerKeyExchange** (parámetros DH y **firma** con su privada sobre r1, r2, p) + CertificateRequest opcional (pide cert al cliente, dice qué CAs acepta) + ServerHelloDone.
  3. Cliente: Certificate (si se lo pidieron) + **ClientKeyExchange**: RSA → **pre-master** (versión + 46 aleatorios) cifrado con la **pública** del servidor (la versión adentro previene downgrade); DH → g^b en claro. + **CertificateVerify** (firma de los mensajes con su privada; un certificado solo no prueba nada).
  4. **master = f(pre-master, r1, r2)** (depende de los nonces → clave nueva aunque se repita el pre-master; de un solo sentido). **ChangeCipherSpec** + **Finished** = MAC con el master de **todos** los mensajes del handshake, ya cifrado. Si no coincide → alert.
- **Por qué el Finished cierra todo**: el handshake viajó por canal inseguro (pudieron bajar la versión o sacar suites); el Finished es el control de integridad de toda la conversación y solo lo calcula quien tiene el master.
- La firma del ServerKeyExchange es una **firma**, no un MAC (todavía no hay clave compartida) y no cubre versión ni suite (Logjam).
- **Forward secrecy**: con RSA, quien robe después la privada del servidor descifra todo lo grabado; con **DH efímero** no.
- **Change Cipher Spec**: mensaje sin contenido que marca el paso a parámetros nuevos; la **renegociación** arranca con un ClientHello nuevo (CVE-2009-3555; TLS 1.3 la reemplazó por KeyUpdate).
- **Alert**: fatal (MAC incorrecto, mensaje inesperado → corta), advertencia (certificado vencido, no válido → el receptor decide; por eso el navegador pregunta), **close_notify** (evita truncamiento).
- La asimétrica se usa **solo en el handshake**: los datos van con simétrica porque es 1 o 2 órdenes de magnitud más rápida.
- **TLS 1.3**: 1 round trip (0 al reanudar), solo (EC)DHE o PSK (siempre forward secrecy), solo AEAD (5 suites), sin compresión, todo cifrado después del ServerHello, HKDF, firma sobre toda la transcripción, centinela anti-downgrade, sin renegociación ni DSA.
- ⭐ V/F: "SSL ofrece integridad y autenticación mediante un **KDC**" → F (PKI). "SSL ofrece **no repudio**" → F. "TLS ofrece C, I y autenticación bajo PKI" → V.

## 5.5 Criptografía de umbrales y Shamir

- Criptosistema de umbral: **n claves (sombras)**, y **t cualesquiera** descifran. Sirve para que una tarea crítica **no la pueda hacer una sola entidad** (dos llaves para el misil), con garantía criptográfica, no un `if`. Usos: **respaldo** (3 sombras, umbral 2, una guardada) y **jerarquías** (al de más rango, más sombras).
- **Shamir (1979)**: un polinomio de grado k queda definido por **k + 1 puntos**; con menos hay infinitos.
- Esquema (t, n): primo p > s y p > n; `P(x) = a_{t−1}x^{t−1} + … + a_1 x + s mod p` con a_i al azar; sombras `(i, P(i))`, i = 1..n (nunca 0). **Grado t − 1**.
- **Secreto perfecto**: con t − 1 sombras, para cada s' hay exactamente un polinomio → no se aprende nada (seguridad incondicional, como el OTP).
- **Reconstrucción (Lagrange en 0)**: `s = Σ y_a · Π_{b≠a} (−x_b)/(x_a − x_b) mod p`. Dividir = multiplicar por el **inverso** mod p (por eso p primo). También se puede con **Gauss** (una ecuación por sombra).
- Ejemplo de clase (corregido): `5x² + 3x + 7 mod 11` → (1,4) (2,0) (3,6) **(4,0)** (5,4). La slide dice P(4) = 2 y eso está mal.
- Ejemplo de práctica verificado: `f = 7 + 2x + 5x² mod 11` → (1,3) (2,9) (3,3) (4,7) (5,10); con (1,3), (5,10), (2,9): L = 8, 2, 2 → `24 + 20 + 18 = 62 ≡ 7` ✓.
- ⭐ G6 ej 14 (k = 2 mod 11, un espía): A(1,4), B(3,7), D(7,2) en `f = 7x + 8` → **C(5,1) es el espía, S = 8** (el PDF dice 3: mal).
- ⭐ G6 ej 15 (general / 2 coroneles / 5 suboficiales / coronel + 3 suboficiales): por pesos, umbral 10, general 10, coronel 5, suboficial 2. O por composición de esquemas.
- ⭐ Secretos de parciales: 2C2025 (3,5) ℤ₇ → 3 · 1C2025 (3,4) ℤ₇ → 1 · 1C2025R (3,3) ℤ₁₁ → 7 · 1C2023R (3,4) ℤ₇ → 3 · 2C2025 en 𝔽₈ → α² + 1. Funciona en cualquier **cuerpo finito**.
- Shamir es **secret sharing**; los umbrales "de verdad" (RSA/ElGamal con umbral) descifran sin reconstruir nunca la clave en un lugar.

## 5.6 ⭐ Analizar un protocolo (Ej 1 de los cuatro 1P)

**Receta**: (1) ¿qué construye (autenticación de uno o mutua, clave de sesión, canal) y con qué (secreto precompartido, tercero, PKI)? (2) Mensaje por mensaje: quién lo genera, qué prueba. (3) **¿Atado a quién manda, a quién va, a qué sesión, a cuándo?** (4) Frescura: ¿nonce propio o timestamp protegido? (5) Probar **replay, key reuse, MITM, masquerading, reflexión**. (6) Propiedades (no repudio solo con firmas, forward secrecy) y arreglo.

**Familias**: autenticación · **transporte** de clave (uno la elige y la manda) · **acuerdo** de clave (DH, sale de los dos) · distribución con tercero (KDC o servidor de claves públicas) · canal seguro.

**Leer la notación**: `{M}K` lo genera y lee quien tenga K · `h_K(M)` lo genera quien tenga K, lo lee cualquiera · `E_B(M)` lo genera **cualquiera**, solo B lo lee · `S_A(M)` solo A lo genera, **todos** lo leen · nonce: frescura solo para quien lo generó.

| Si ves… | Es… | Ataque / problema | Arreglo |
|---|---|---|---|
| g^x, g^y sin firmas ⭐1C2025 | DH anónimo | **MITM**, parámetros sin autenticar | firmar (g^x, g^y) con certificados |
| g^x, g^y firmados sin nombrar al otro | DH autenticado | **misbinding** de identidad | S_B(g^x, g^y, A) |
| r_A, r_B, h_K(B, A, r_A, r_B, K′), W = h′(r_B) ⭐2C2025 | autenticación **mutua** + clave, sin tercero | sin forward secrecy | — |
| N_C, N_S, Cert(S), E(K0), K = H(K0, N_C, N_S), MAC final ⭐1C2023 | handshake tipo TLS | 1.4/1.5 son Finished; derivar da clave fresca | — |
| KDC con K_AT, K_BT, token ⭐1C2018 | Needham-Schroeder | Denning-Sacco | timestamp |
| N1, N2, {N}Ks sin identidades | mutua simétrica | **reflexión** / sesiones paralelas | {N, B}Ks |
| claves públicas sueltas | sin certificados | MITM | certificados |
| `S_A{N, Ks}` sin cifrar | transporte firmado | la clave queda **pública** | E_B(S_A{B, N, Ks}) |
| S_T(X, pk_X) | certificados caseros | **masquerading** (lo firmado no nombra al destinatario) | destinatario dentro de la firma |
| E_B(N_A, A), E_A(N_A, N_B) | NS de clave pública | **Lowe** (1995) | E_A(N_A, N_B, B) |

DH: q primo grande (≥ 2048 bits), mejor safe prime (evita Pohlig-Hellman); seguridad = **DDH** (log discreto difícil es necesario, no suficiente). Ejemplo: p = 23, g = 5, x = 6, y = 15 → g^x = 8, g^y = 19, clave 2.

---

# Clase 6: Políticas y control de acceso

## 6.1 Base conceptual

- No hay una definición universal de seguridad: depende de la política. Modelo de **estados**: si `e ∈ E_seguros` y `e → e'`, entonces `e' ∈ E_seguros`.
- **Tríada CIA**: confidencialidad (quién conoce), integridad (modificaciones no autorizadas), **disponibilidad** (acceso cuando se necesita, frente a un atacante activo).
- **Sujeto** (quien pide: persona, proceso, servicio), **objeto** (recurso), **acceso** (leer, escribir, ejecutar, borrar…). Decisión: `permitir(s, o, a, contexto)`.
- **Modelo formal**: reglas con propiedades demostrables; sus garantías dependen de cumplir las hipótesis. Se combinan modelos por partes del sistema.
- ⭐ **Política vs modelo vs regla**: política = qué es seguro ("nadie ve el sueldo de otro"); modelo = la formaliza (BLP, Biba); regla = implementación concreta (`GRANT`, RLS).
- ⭐ V/F: los modelos mantienen C, I y/o **disponibilidad** (no "autenticidad").

## 6.2 Bell-LaPadula (confidencialidad)

- Niveles: Unclassified < Confidential < Secret < Top Secret.
- **Lee** si L(s) ≥ L(o) (**no read up**). **Escribe** si L(s) ≤ L(o) (**no write down**: evita copiar un secreto a un objeto más bajo). Leer y escribir el mismo objeto → mismo nivel. Escribir arriba no implica poder leer el resultado.
- **Compartimentos** (need-to-know): C = (L, K). **Dominancia**: `C1 ≽ C2 ⟺ L1 ≥ L2 ∧ K1 ⊇ K2`. Orden parcial (reticulado). Leer: Cs ≽ Co; escribir: Co ≽ Cs. Un nivel más alto **no compensa** una categoría faltante.
- Ej: (TS,{nuclear, cripto}) ≽ (S,{cripto}); (TS,{nuclear}) y (TS,{cripto}) **incomparables** → ni lee ni escribe. ⭐ Trampa G6: (TS,{A,C}) vs (S,{B,C}) → incomparables.
- **Censor**: agente confiable que autoriza una divulgación excepcional (desclasificar), fuera de las reglas.
- Además hace falta el **permiso discrecional** (DAC). ⭐ V/F: "lee si y solo si su nivel ≥" es incompleto (faltan categorías y DAC).
- Debilidad: no protege integridad (escribir arriba sin leer).

## 6.3 Biba (integridad)

- Niveles = confianza. **Estricto**: lee si I(s) ≤ I(o) (**no read down**), escribe si I(s) ≥ I(o) (**no write up**). Un sujeto no puede producir algo más confiable que él, ni contaminarse con algo menos confiable.
- **Low-water-mark**: lee todo, pero baja a glb(s, o) (nivel mínimo + intersección de categorías), permanente. ⭐ V/F: "en LWM se escribe abajo y la lectura es irrestricta" → **V**.
- **Curador**: revisa y reclasifica excepcionalmente (ejemplo periodístico: noticia sin verificar).
- BLP + Biba con las mismas etiquetas → solo s = o → **aislamiento**.
- Debilidad: no protege confidencialidad.

## 6.4 Clark-Wilson (integridad por transacciones)

- **UDI** (entrada sin garantías) → **TP** (procedimiento certificado, única forma de modificar) → **CDI** (dato con restricciones). **IVP** verifica que los CDI estén en estado válido.
- Reglas de certificación (C) y de ejecución (E): IVP y TPs certificados, solo usuarios autorizados ejecutan cada TP (tripletas usuario–TP–CDI), **separación de funciones** (C3), autenticación (E3), **log append-only** (C4), los UDI se validan o se descartan (C5), solo quien certifica puede cambiar las tripletas y no puede ejecutarlas (E4).
- Ejemplos de clase: validar la entrada del usuario, system calls (mediar user/kernel, evitar TOCTOU), **maker-checker** (uno carga, otro aprueba).
- ⭐ `WITH GRANT OPTION` (re-delegar permisos) viola separación de funciones (C3, E4).
- ⭐ Aplica a integridad de **datos modificados por transacciones** (comercial, contable), no a procesos del SO.
- CW vs Biba: Biba es por niveles; CW por **cómo** se modifica (transacciones bien formadas + separación de funciones), más cercano al mundo comercial.

## 6.5 MAC, DAC y representación de permisos

- **MAC** (mandatory): política obligatoria, el dueño no puede exceptuarse (etiquetas). **DAC** (discretionary): el dueño o un admin decide (compartir un archivo). (MAC acá ≠ Message Authentication Code.)
- **Por extensión**: **matriz** de accesos (sujetos × objetos, n·m celdas, dispersa, difícil de mantener y entender) → **ACL** = una **columna** (por objeto); **capacidades** = una **fila** (por sujeto). Revocar todo a un usuario: con ACL recorrer todas; con capacidades borrar su fila.
- **Por comprensión**: **RBAC** (roles; jerarquía, los de arriba heredan; un permiso común va al rol **más bajo** que cubre a todos) · **RuBAC** (reglas) · **ABAC** (atributos de sujeto, recurso, entorno).
- MAC/DAC = **quién gobierna**; extensión/comprensión = **cómo se representa**. Son ejes distintos.
- **Unix** `-rwxr-x---` (dueño | grupo | otros): se usa la **primera clase que aplica y no se suma** (si sos del grupo, usás bits de grupo aunque "otros" tenga más). root ignora bits. En directorios: r = listar, w = crear/borrar, x = atravesar. El dueño puede `chgrp` a un grupo al que pertenece. Un `.tar` legible de un directorio privado anula la protección.

## 6.6 Conflictos, contexto e implementaciones

- **Resolución de conflictos**: **first match** (depende del orden), **best match** (la más específica), **deny over allow** (gana la denegación). La clase desaconseja que un permiso genérico anule una prohibición explícita.
- ⭐ V/F 1C2023R: "GRANT-ALL con grupos da permisos a **todos los usuarios**" → F: el usuario recibe la **unión** de los permisos de sus grupos.
- **Contexto**: hora, red, ubicación, dispositivo. Anomalías (Argentina y China en 5 minutos) son **señales**, no pruebas (VPN).
- **OPA / Rego**: separa la decisión de acceso de la app (app manda el pedido → OPA evalúa → decide → app hace cumplir).
- Implementaciones: Unix rwx (DAC) · **SELinux** (capa **mandatoria** sobre DAC) · Windows (permisos explícitos/heredados, permisos efectivos) · **PostgreSQL row level security** (`salesperson_id = current_user`) · Squid (reglas ordenadas) · AWS (políticas de identidad y recurso) · API gateway.
- **OAuth 2.0** = **autorización delegada** sin dar la contraseña. Roles: dueño del recurso, cliente, servidor de autorización, servidor de recursos. Código de autorización → **access token** (con **scope**) → recurso. **Refresh token** pide nuevos access tokens, nunca va al servidor de recursos.

## 6.7 ⭐ Plantilla "sos el CSO"

1. Qué protege: confidencialidad → **BLP**; integridad → **Biba** / **Clark-Wilson** (transacciones); puestos → **RBAC**.
2. Control: **MAC** (lo impone la organización), **DAC** (el dueño), **RBAC** (el puesto).
3. 2–3 reglas concretas (BLP con **categorías** por ejército/proyecto; CW: carga ≠ aprueba; RLS por usuario).
4. Una debilidad o complemento.

Casos ya tomados: Palantir y ejércitos → BLP + MAC + categorías · ONU contra deepfakes → Biba + CW (redactor ≠ quien aprueba) · firma de pagos → Biba/CW + token · startup con DB → RBAC + GRANT + RLS · sueldos en 3 capas → CW + RLS + segmentar + TLS.

---

# Clase 7: Autenticación

## 7.1 Conceptos

- **Identidad** (entidad externa) vs **principal** (cuenta interna). **Identificación** (¿quién decís ser?) → **autenticación** (¿qué evidencia?) → **autorización** (¿qué puede hacer?). Asociación fraudulenta = **spoofing**.
- **Modelo formal A, C, F, L, S**: **A** = información de autenticación (lo que presenta) · **C** = información complementaria guardada (h(a)) · **F** = funciones de complementación (A → C, la h) · **L** = funciones de autenticación (A × C → {0,1}, ¿h(a) = c?) · **S** = funciones de selección (adduser, removeuser, passwd). ⭐ G7 ej 1 lo pide con huella.
- **Factores**: **sé** (contraseña, passphrase, pregunta secreta: no siempre es secreta) · **tengo** (token USB, smartcard, celular, tarjeta de coordenadas; problemas: distribuir, clonar, capturar) · **soy** (huella, rostro, voz; umbral de similitud, irrevocable si se compromete, hay que confiar en el sensor) · **contexto** (red, ubicación, dispositivo, horario; más débil, complementario). ⭐ Avisar un viaje a la tarjeta = contexto.
- ⭐ **MFA** = factores de **tipos distintos** (password + token ✓; password + pregunta ✗; huella + iris ✗). "Contraseña **o** pregunta" es una alternativa, no dos factores. **Multicanal** = canales independientes. V/F "multifactor = varios **canales**" → F.
- **Revocación** (invalidar un mecanismo comprometido) y **recuperación** (restablecer acceso): la recuperación suele ser el **eslabón más débil** (preguntas fáciles). ⭐ SMS como canal de recuperación rompe la independencia (robo de celu, SIM swap).
- ⭐ Llave en pendrive/token: "algo que tengo"; bien hecho, la privada **no sale** (firma adentro: smartcard, HSM, FIDO).

## 7.2 Contraseñas

- Tipos: secuencias de caracteres, frases, mecanismos algorítmicos (challenge-response, OTP).
- **Almacenamiento**: texto claro (no) · cifrado reversible (hay que proteger la clave) · **verificador de una vía** (recomendado) con función **lenta + salt**: PBKDF2, **Argon2**, scrypt, bcrypt.
- **Ataques**: **offline** (tiene los hashes, prueba en su máquina; limitar intentos no sirve) vs **online** (contra el login; se frena con límite de intentos, demoras; cuidado con DoS por bloqueo). Diccionarios, filtradas, sufijos, reemplazos.
- **Selección**: aleatoria (difícil de recordar), pronunciable (menos espacio), elegida por el usuario (patrones). **Revisión proactiva** al crearla. La slide habla de **expiración** periódica; NIST 800-63B hoy dice cambiar solo ante compromiso.
- **Salt**: perturbación distinta por registro, `f(a) = x ‖ f'(a, x)`; se guarda junto al hash, **no es secreto**. Misma contraseña → hashes distintos; rompe tablas precalculadas y obliga a atacar de a una cuenta. No frena la fuerza bruta contra una cuenta.
- **PBKDF2**: `K = PBKDF2(PRF, pass, salt, c, len)`; `U1 = PRF(pass, salt ‖ i)`, `Uj = PRF(pass, Uj−1)`, `Ti = U1 ⊕ … ⊕ Uc`; iteraciones encarecen cada intento. Unix legacy: DES, 8 caracteres, 13 de salida (2 de salt = 4096 variantes).
- ⭐ ¿Guardar con SHA-256? No: rápido (GPU) y sin salt hay tablas. Usar Argon2id / bcrypt / scrypt / PBKDF2.

## 7.3 ⭐ Fórmula de Anderson

`P = T·G / N`, `N = q^d` (× 2^bits de salt), P ≥ 1 → 100 %. `T = P·N / G`. Longitud mínima: `d ≥ log(TG/P) / log q`, redondear para arriba. 1 año = 31.536.000 s. Supone contraseña uniforme y sin repetir intentos (si es previsible, sobreestima la seguridad).

| Ejercicio | Resultado (verificado) |
|---|---|
| Slides: 10 dígitos, G = 10⁴, P = 0,5 | 500.000 s ≈ 5,79 días |
| Slides: 8 letras (26), G = 10⁴, P = 0,5 | 10.441.353 s ≈ 121 días (la slide dice 1.044.135 s: error ×10) |
| Slides: 36 símbolos, G = 10⁵/s, P < 0,5, 1 año | d > 8,22 → **9** |
| 1C2025 3a: q = 62, d = 5, salt 5 bits, G = 10⁴/s, 1 año | P = 10,76 → 100 %. P < 0,5: **6 con salt** (0,17) o 7 sin salt (0,09) |
| 1C2025R 4a: q = 96, G = 10⁵/s, 1 año, P = 1/100 | d ≥ 7,31 → **8** |
| 1C2023R 1: 12 bits, G = 700/s, P = 1/100 | **0,0585 s** |
| G7 ej 2: d = 8, G = 16.000/s, 1 año | dígitos 100 % · 36 símbolos 17,9 % · + 10 bits de salt 0,0175 % |

## 7.4 Protocolos de autenticación

- **Challenge-response**: `B → A: r`, `A → B: f(k, r)`; la clave no viaja, el desafío fresco impide replay (no cualquier f es segura).
- **EKE** (Encrypted Key Exchange): intercambio autenticado por contraseña que impide que una captura de red permita probar contraseñas offline.
- **OTP (One-Time Password)**, no confundir con One-Time Pad:
  - **HOTP** = Truncate(HMAC-SHA1(K, **contador**)): offset = 4 bits bajos del último byte, 4 bytes, `& 0x7fffffff`, `mod 10^d` (≥ 6 dígitos). Ventana hacia adelante.
  - **TOTP** = HOTP con contador `⌊(t − T0)/30 s⌋`. Requiere relojes sincronizados; un código no se debe aceptar dos veces. Si roban K, calculan códigos futuros.
- **Autenticación remota / SSO**: delegar en un sistema externo (ADFS, CAS, Siteminder). OpenID 1/2 obsoletos; ⭐ **OpenID Connect** = capa de **autenticación** sobre OAuth 2.0 (ID token), "complementario a OAuth 2.0". OAuth autoriza; delegar autenticación no elimina la autorización propia.

---

# Clase 8: Principios de diseño y vulnerabilidades

## 8.1 Principios (Saltzer & Schroeder, 1975)

Guías de alto nivel, simples y restrictivas, en todas las capas (personas, física, red, equipos, app). Personas + procesos + tecnología: sin personas → alienación, sin procesos → caos, sin tecnología → frustración.

| # | Principio | Idea | Pista en un enunciado |
|---|---|---|---|
| 1 | **Menor privilegio** | solo los accesos necesarios, el tiempo necesario | todo corre como root; linterna que pide GPS; account manager ve todos los clientes |
| 2 | **Fail-safe defaults** | por defecto denegar (allowlist > denylist); ante falla, estado seguro | si la DB de auth no responde, ¿deniega? cuentas por defecto, puertos abiertos |
| 3 | **Simplicidad** (economy of mechanism) | mecanismos chicos y verificables; menos tuplas (s, a, o) = menos superficie de ataque | arquitectura de seguridad complicada |
| 4 | **Mediación completa** | todo acceso, siempre, pasa por el control (no muestras ni azar; invalidar cachés) | URL directa, IDOR `Reclamo.aspx?ID=12345` |
| 5 | **Diseño abierto** | la seguridad no depende del secreto del diseño (Kerckhoffs) | seguridad por oscuridad, clave hardcodeada |
| 6 | **Separación de privilegios** | más de una parte para lo crítico, con oposición de intereses | vendedor aprueba su propio descuento |
| 7 | **Mecanismo menos común** | minimizar lo compartido entre usuarios (es un camino de información) | /tmp compartido, multi-tenancy |
| 8 | **Aceptación psicológica** (menor asombro) | fácil de usar bien; si choca con el trabajo, el usuario lo esquiva | control molesto que todos saltean |

La slide mezcla el 7 con **defensa en profundidad** (varias capas por si una falla): son ideas distintas, saber las dos.

Caso de clase (web PHP + Postgres + API de auth en el mismo server, un solo schema y usuario de DB, todo como root): viola menor privilegio (root, un usuario de DB), mecanismo menos común (todo compartido), mediación completa (PHP puede ir directo a la tabla de usuarios), fail-safe (¿qué pasa si la API cae?), defensa en profundidad (no hay segunda barrera).

## 8.2 Amenazas y vulnerabilidades

- ⭐ **Amenaza** = lo que puede afectar CIA · **vulnerabilidad** = debilidad de un activo que un atacante aprovecha · **amenaza + vulnerabilidad = riesgo** · **exploit** = programa que la aprovecha · **zero-day** = el fabricante tuvo 0 días (sin parche); con parche sin aplicar = n-day.
- **Tipos de amenaza**: por **origen** (interna/externa), **agente** (humano/ambiental/tecnológico), **intención** (maliciosa o no), **impacto** (destrucción → disponibilidad, corrupción → integridad, revelación → confidencialidad, robo de servicio, DoS, elevación de privilegios, uso ilegal).
- **12 tipos de vulnerabilidad**: código fuente · componentes mal configurados (la más común en nube) · configuraciones de confianza (NFS confía en el UID del cliente) · credenciales débiles · falta de cifrado fuerte · insider · psicológica (ingeniería social) · autenticación inadecuada (reset con preguntas triviales) · inyección · exposición de datos sensibles · monitoreo/logs insuficientes · multi-tenancy compartida.
- **Catálogos**: **CVE** = un bug concreto, `CVE-año-número` (año de **asignación**, no de descubrimiento), lo opera MITRE con fondos de DHS/CISA. Ejemplos: **Log4Shell** CVE-2021-44228 (JNDI en logs → ejecución remota), **Heartbleed** CVE-2014-0160 (OpenSSL no validaba la longitud del heartbeat → 64 KB de memoria). **CWE** = la clase de error (Top 25: out-of-bounds write, XSS, SQLi, **use after free** = usar memoria ya liberada, OS command injection). **OWASP Top 10** (2021: Broken Access Control primero, Injection absorbe XSS, aparecen Insecure Design y SSRF).
- **Responsabilidad compartida**: el proveedor protege **la** nube (hardware, infraestructura); el cliente lo que pone **en** la nube (datos, identidades, configuración, cifrado). Por eso la mala configuración es lo más común.

## 8.3 ⭐ Vulnerabilidades típicas (Guía 9)

| Vulnerabilidad | Causa | Defensa | Trampa |
|---|---|---|---|
| **Inyección SQL** | datos del usuario **mezclados con control** | consultas **parametrizadas** + mínimo privilegio en la DB | la concatenación es *cómo*, no la causa |
| **XSS** | el navegador ejecuta script del atacante (`document.cookie`) | escapar salida, validar entrada, cookie HttpOnly, CSP | |
| **CSRF** | el navegador logueado manda un pedido no querido | token anti-CSRF, SameSite, nada por GET | **banear la IP no sirve** |
| **Buffer overflow** | escribir fuera del buffer pisa la dirección de retorno | stack canary, ASLR, NX, validar largo, Rust | **el garbage collector no sirve** |
| OS command injection | entrada concatenada a un comando | no llamar al shell, lista blanca | |
| Path traversal | `../../etc/passwd` | canonicalizar + lista blanca | |
| Race condition / TOCTOU | chequear y usar separados | transacción atómica, lock | |
| Upload sin restricción | `malicious.php` con `system($_GET['cmd'])` | validar tipo, renombrar, carpeta sin ejecución | |
| Error con información | rutas o cadena de conexión en el mensaje | mensajes genéricos, log interno | |
| IDOR | `?ID=12345` de otro usuario | mediación completa en el backend | |

**Programación defensiva**: toda entrada es hostil, validar todo, chequear retornos y errores, fallar cerrado. ⭐ Software de calidad = condición **necesaria**, no **garantía**.

## 8.4 Threat modeling

- Ciclo de Microsoft: **definir → diagramar → identificar → mitigar → validar**. OWASP: alcance → amenazas → contramedidas → revisar.
- **STRIDE**: Spoofing → autenticación · Tampering → integridad · Repudiation → no repudio · Information disclosure → confidencialidad · DoS → disponibilidad · Elevation of privilege → autorización.
- **DFD**: entidad externa (S, R), proceso (las 6), almacenamiento (T, I, D, y R si son logs), flujo de datos (T, I, D).
- Por cada riesgo: eliminar, mitigar, compensar o aceptar.

---

# Clase 9: Flujo de información y malware

## 9.1 Del control de acceso al flujo

- El control de acceso limita operaciones sobre objetos, pero la información se **copia**: quien puede leer los sueldos puede copiarlos. Las políticas suelen restringir el **flujo** ("que no **sepa**") más que el acceso ("que no **abra**"). BLP ya modela flujo (no write down).
- **Problema del confinamiento** (Lampson, 1973): que un proceso no transmita información a quien no está autorizado. Aislamiento total es imposible: todo usa recursos observables (memoria, CPU, disco, red).

## 9.2 Canales

| | Canal **encubierto** | Canal **lateral** |
|---|---|---|
| Quién transmite | un emisor **cómplice** | nadie: fuga **involuntaria** |
| Qué usa | una vía no pensada para datos | tiempo, consumo, radiación EM, sonido |
| Ejemplo | troyano que codifica bits en el uso de CPU | medir cuánto tarda RSA |

- Encubierto **de almacenamiento**: atributos de archivo, bits de relleno, existencia de un archivo, campos ICMP, **subdominios DNS** (exfiltración, el firewall deja pasar DNS). **De temporización**: latencia, carga de CPU, tiempos de respuesta.
- Lateral: Kocher (tiempo 1996, potencia 1999), EM; Brumley-Boneh 2003 sacaron la privada RSA de OpenSSL por tiempos de red. **Defensa**: código de **tiempo constante** (sin `if` ni índices que dependan del secreto, comparar MACs sin cortar).
- **Spectre / Meltdown** (2018): ejecución especulativa deja rastro en caché. Meltdown: usuario lee kernel (parche KPTI en el SO). Spectre: entrenar el predictor de saltos (microcódigo + retpolines).
- Se relacionan con mediación completa y mecanismo menos común.

## 9.3 ⭐ Entropía y flujo (cuenta en 4 de 6)

`H(X) = −Σ p log₂ p`; **máximo log₂ n** (uniforme), mínimo 0. Flujo de x a y si `H(x_s | y_t) < H(x_s)` (o `< H(x_s | y_s)` si y ya existía). Bits que fluyen = la diferencia. En general siempre hay flujo; interesa verificarlo en casos puntuales (que el cifrado no filtre la clave).

**Procedimiento**: tabla de todos los casos → valor final de y → P(y) y P(x | y) → promedio ponderado. Atajos: H(½,½) = 1; H(⅔,⅓) = 0,918.

| Caso | Resultado (verificado) |
|---|---|
| `y = x + z` (clase): x uniforme 0..7, z ∈ {1,2,3} con (½,¼,¼) | slide H(x\|y) = 1,5 < 3 → flujo **explícito** (exacto 1,27) |
| `if (x == 0) y = 1 else y = 0` | H(x\|y) = 0: fluye todo (**implícito**) |
| `while (x == 0) {}` | fluye todo por terminación |
| G8 ej 4 `if (x > 1) y = 1`, P(x) = (½,¼,¼) | H(x) = 1,5; H(x\|y) = 0,689 → **0,811 bits** |
| G8 ej 3 `if (x==1 && y==1) z = 1` | H(x\|z) = 0,689 → **0,311 bits** |
| OTP ⭐1C2025R: C = M ⊕ K | H(M\|C) = H(M) → **sin flujo** |
| Disipador ⭐1C2023R: 256 → 200 bits | V, hay flujo: **56 bits** |
| Zeo ⭐1C2024 | 48,06 → 32,48: **15,58 bits** |

## 9.4 Control de flujo

- **En compilación**: analizar la propagación de información en el código (entropía). Caro y limitado (no computable en general, interactividad, ciclos) → solo para componentes chicos y críticos (firmware de un HSM).
- **En ejecución** (lo más usado): **virtualización** (hipervisor tipo 1 bare-metal: KVM, ESXi, Hyper-V; tipo 2 hosted: VirtualBox; cada VM con **kernel propio** → aislamiento fuerte, pesada) y **sandboxing** (modificar las interacciones del proceso: site isolation de Chromium; Linux **namespaces** = qué ve, **cgroups** = cuánto usa; Windows Job Objects; `chroot` no es barrera).
- **Contenedores** = namespaces + cgroups, **comparten el kernel** (híbrido sandbox/VM). Una vulnerabilidad del kernel afecta a todos; en la nube corren dentro de VMs.

## 9.5 Malware

Programa diseñado para dañar, atravesar un control o extraer información. Un ataque usa varios tipos.

| Tipo | Qué hace | Ejemplo |
|---|---|---|
| **Virus / gusano** | se propaga (el gusano por red) | Melissa, SQL Slammer (75.000 en 10 min) |
| **Troyano** | oculto en algo benigno; establece al atacante | PC-Write |
| **Rootkit** | oculta el malware (kernel o usuario) | Stuxnet (Natanz) |
| **Spyware** | recolecta información y la saca por canal encubierto | |
| **Ransomware** | cifra (híbrido: simétrica + pública del atacante) y pide rescate; defensa **backups offline** | CryptoLocker, WannaCry (EternalBlue, ya parcheado) |
| **Botnet** | bots esperando órdenes de un C&C | Srizbi (mitad del spam) |

**Ciclo de ataque (8)**: reconocimiento inicial → compromiso inicial (días) → establecerse / C&C (minutos) → **escalar privilegios → reconocimiento interno → movimiento lateral → persistencia** (4 a 7 en ciclo) → completar la misión (exfiltrar o cifrar). Menor privilegio frena 4, segmentación frena 6, monitoreo detecta 8. Equivale a Kill Chain / MITRE ATT&CK.

---

# Clase 10: Seguridad en la empresa (y 10b, pentest)

## 10.1 Gobernanza y riesgo

- **Gobernanza**: procesos, políticas y controles + roles y responsabilidades. Objetivos: alinear con el negocio, reducir riesgo, cumplir regulaciones, cultura de seguridad.
- **Gestión de riesgos**: **identificar** (activos críticos incluidas personas, y riesgos) → **evaluar** (probabilidad × impacto; alto/medio/bajo) → **mitigar** → **monitorear** (auditorías, simulaciones, CIS Controls). Respuestas: **aceptar, evitar, transferir** (seguro), **reducir, compensar** (control alternativo).
- **Pirámide de políticas**: política (general, del management) → estándares (obligatorios) → procedimientos (paso a paso) → guías (recomendaciones) → baselines (implementación uniforme).

## 10.2 Defensa en profundidad vs zero trust

- **Defensa en profundidad**: capas (perímetro, red, endpoint, app, datos) con **diversificación, redundancia, segmentación, monitoreo**. Problemas: **caro**, resuelve mal el **ataque interno** (confía adentro del perímetro), difícil en **nube/híbrido**. ⭐ V/F: protege la **disponibilidad** (la slide dice "accesibilidad").
- **Zero trust** (NIST SP 800-207): **never trust, always verify, assume breach**. Plano de control: **Policy Engine** (decide) + **Policy Administrator** (ejecuta la decisión) = **PDP**. Plano de datos: sujeto (no confiable) → **PEP** → recurso. ⭐ **8 fuentes** del PE: CDM, cumplimiento, threat intel, logs de actividad | políticas de acceso a datos, **PKI**, gestión de identidades, **SIEM**.

| | Defensa en profundidad | Zero trust |
|---|---|---|
| Supuesto | adentro es confiable | nadie es confiable |
| Unidad | la red por capas | cada acceso a cada recurso |
| Ataque interno | mal | contemplado |

## 10.3 PAM, DevSecOps y nube

- **PAM**: inventario de cuentas privilegiadas, mínimo privilegio, **MFA** (y no repudio), registro y monitoreo, **rotación automática**. Ciclo: define → discover → manage → monitor → detect → respond → review.
- **DevSecOps** (**shift left**: un error en diseño cuesta menos que en producción): plan/desarrollo (threat modeling, pre-commit hooks, revisión de PRs) → commit (**SAST** = código sin ejecutar, **SCA** = dependencias y licencias, secretos del pipeline) → build/test (**DAST** = app corriendo desde afuera, validar IaC) → deploy (WAF, IPS, secretos, pentest externo) → operación (monitoreo, threat intel, blind pentest, simulacros). **SBOM** = inventario formal de componentes. ⭐ "Seguridad" no es componente de DevOps (es lo que agrega DevSecOps).
- **Nube**: **CSPM** (configuración y permisos, estático, analiza IaC) · **CWPP** (workloads corriendo: VMs, contenedores, serverless) · **CIEM** (permisos excesivos: rol con 500 permisos que usa 10) · **CNAPP** (paraguas).

## 10.4 Evaluaciones y pentest

- **Tipos de evaluación**: escaneo de vulnerabilidades (automático, conocidas) · **pentest** (manual, las explota) · evaluación de riesgos · auditoría · cumplimiento (GDPR, HIPAA, PCI) · física · de aplicaciones.
- **Pentest**: siempre con **alcance** (tiempo y sistemas). **Black box** (no sabe nada) · **white box** (código, diagramas, credenciales) · **gray box** (como empleado) · **double blind** (el atacado tampoco sabe: mide monitoreo y respuesta). Por sistema: red externa, interna, inalámbrica, web, ingeniería social.
- Pasos de **gestión** (clase 10): preparación (alcance, riesgo aceptado) → plan de ataque → equipo → objetivo → ejecución (hasta lograrlo o vencer el tiempo) → integrar hallazgos y repetir.
- **Red** (ofensivo) · **blue** (defensivo) · **purple** (colaboran) · **BAS** (simula TTPs automáticamente y de forma recurrente: mide si **detectan y responden**).
- **10b, Bishop**: verificación formal prueba **ausencia**; pentest prueba **presencia, nunca ausencia**. ⭐ "El pentest garantiza la seguridad" → **F**.
- ⭐ **Metodología de hipótesis de falla**: (1) **recolección de información** (documentación, partes ambiguas, privilegios, red) → (2) **hipótesis** (inconsistencias entre política y mecanismo, procedimientos no cumplidos, vulnerabilidades conocidas, sistemas parecidos) → (3) **prueba** (priorizar por nivel de acceso; lo menos intrusiva posible; repetible y concluyente; explotar como último recurso) → (4) **generalización** (patrones, combinar fallas; **la más importante**) → (5) **eliminación** (opcional, recomendaciones).
- Punto de partida: externo sin conocimiento → externo con conocimiento → con acceso. **Pivoting**: usar lo comprometido para seguir (= movimiento lateral). Hipótesis modernas: APIs/supply chain, RASP, federadores, software EOL.
- Ejemplos: **MTS** (parámetro de syscall que apunta a la propia lista → TOCTOU → escribir el nivel de privilegio en el segmento 5 → control total) e **ingeniería social** (hacerse pasar por empleado nuevo, auditor, secretaria; los empleados nuevos no conocen los controles).
- Calidad de un pentest = capacidad de formular hipótesis; no es sistemático; útil **después de instalar** (interacción con usuarios y ambiente).

## 10.5 ⭐ Lo que ya tomaron de arquitectura

- **WAF** = firewall de capa 7 (no "modelo"). Un DDoS no se mitiga con WAF sino con rate limiting / CDN / anti-DDoS.
- **RAID** = tolerancia a fallas de almacenamiento; clustering/HA = servicios; balanceo = reparte carga.
- **SIEM** = junta y correlaciona logs.
- **Segmentación**: red plana → cualquiera llega a la DB; separar y filtrar para que solo el backend hable con la DB.
- **MITM** se mitiga con **TLS verificando certificados** (idealmente mutuo) + segmentación.
- Plan de pentest con 3 hipótesis: SQLi (payloads, sqlmap → parametrizar), DB expuesta o credenciales por defecto (nmap → firewall), IDOR (pedir filas ajenas → mediación completa + RLS).

---

# Clase 11: Protección de datos

## 11.1 Por qué y ciclo

- El control de acceso **no alcanza**: el dato viaja (DB de RR.HH. → app → Excel → Drive → mail → nube → backups). Hay que protegerlo en cada lugar y estado.
- **Ciclo**: **gobernar → descubrir → proteger → cumplir → detectar → responder** (y vuelve).

## 11.2 Governance

- Data governance y ciclo de vida del dato (crear, almacenar, usar, compartir, archivar, destruir).
- **Roles**: **trustee** (directivo, responde) · **steward** (aprueba el acceso) · **custodian** (da acceso, opera) · **user** (usa).
- **Regulaciones**: ⭐ **Ley 25.326** (Argentina, 2000): art. 1 protege datos personales en bancos **públicos y privados** (honor, intimidad, habeas data); art. 9: **medidas técnicas y organizativas**; prohíbe bancos sin condiciones de seguridad. Sigue vigente (proyecto de reemplazo en Diputados). Control: AAIP. · **HIPAA** (salud, PHI, retener 6 años) · **GDPR** (UE, aplica desde 25/5/2018) · **PCI DSS** (tarjetas; estándar contractual; retener **lo mínimo**) · **SOX** (financiera de empresas que cotizan, 7 años) · FFIEC, FDA (dispositivos médicos).

## 11.3 Discover

- **Clasificación** (ciclo PDCA: planificar, ejecutar, monitorear, reaccionar).
- Mismo dato, distintos **estados**: en reposo, en movimiento, en uso.
- **Data inventory**: registro de datos críticos (ubicación, uso, clasificación, responsables). Problemas: caro de mantener, se desactualiza, el inventario **es un dato sensible**.
- **Data labeling**: etiquetas dentro del dato (metadata); viajan con el dato, simplifican reglas, no están estandarizadas. AWS Tag Policy = **ABAC**.

## 11.4 Protect

- **Enforcement en compilación**: análisis estático de flujo (Jif). (SecureString es de .NET y actúa en ejecución.)
- **En reposo**: **HSM** (genera y guarda claves, la clave no sale; FIPS 140-3). **KEK–DEK** (envelope): la DEK cifra los datos, la KEK cifra la DEK y vive aparte (HSM/KMS); rotar la KEK = recifrar solo la DEK. Ejemplos: EncFS, loop-AES, EFS, FileVault. Borrado seguro: destruir la clave (crypto-erase).
- **En la nube**, de menos a más control (y más costo): service-managed → customer-managed (gestiona, no extrae) → **BYOK** (la genera y la carga: la nube tiene copia) → **HYOK** (nunca sale) → cifrado propio antes de guardar.
- **En tránsito**: cifrar antes de mover (**GPG**) o protocolo que cifra (**TLS**, IPsec, SSH). Complementarios.
- **Enforcement en ejecución**: la técnica más usada (app o infraestructura/DLP).
- **En uso**: **TME** (una clave para toda la RAM, AES-XTS, en el controlador de memoria; en claro en caché) y **TME-MK** (una clave por página, KeyID en bits altos, la asigna el hipervisor). No protege contra un hipervisor malicioso (eso es TDX / SEV).
- ⭐ **Homomórfico**: `f(Enc(x)) = Enc(f(x))` → delegar cómputo sin mostrar datos (nube, estadísticas médicas, voto). Muy lento. RSA textbook es homomórfico multiplicativo. La fórmula de la slide 38 está mal.
- **SoC / IoT**: tampering físico, puertos de debug, inalámbrico, escala; capas percepción / red / aplicación; secure elements (ATECC608A).

## 11.5 Comply, detect, respond

- **Comply**: auditoría y certificación, dejar **evidencia**. **Retención** por razones legales o forenses (HIPAA 6, SOX 7; PCI limita).
- **DLP**: clasifica, inventaría y detecta en **todos los estados**; según la cátedra **detectivo** (en la práctica también bloquea). Complejo: requiere a toda la empresa. Hoy viene dentro de mail, ofimática, nube.
- **Incidente, primeras 24 h**: registrar fecha y hora, alertar al equipo, asegurar evidencia, frenar la exfiltración, documentar, entrevistar, revisar comunicación, evaluar riesgos, llamar forenses, notificar autoridades. **Después**: forense, obligaciones legales (notificar afectados/regulador), reportar a la gerencia, conflictos legales y de reputación, corregir.
- ⭐ **Interceptar TLS de una app Android** (1C2024): proxy MITM (mitmproxy/Burp) + **tu CA** en el dispositivo (CA de sistema en Android 7+) + saltear **certificate pinning** (Frida). La defensa: pinning.

---

# Banco de V/F (⭐ ya salieron)

| Afirmación | Corrección |
|---|---|
| Un WAF es un **modelo**… | **firewall** |
| Los modelos mantienen C, I y/o **autenticidad** | **disponibilidad** |
| Biba LWM: se escribe abajo y se lee libre | **V** |
| Software de calidad es **garantía** de seguridad | condición **necesaria** |
| Multifactor = comprometer varios **canales** | **F**: eso es multicanal |
| BLP: lee si y solo si su **nivel** ≥ | faltan **categorías** + DAC |
| GRANT-ALL da permisos a **todos los usuarios** | el usuario recibe la **unión** de sus grupos |
| SSL da **no repudio** / usa un **KDC** | **F**: MAC compartido; PKI |
| TLS da C, I y autenticación bajo PKI | **V** |
| El pentest **garantiza** la seguridad | **F**: presencia, nunca ausencia |
| Defensa en profundidad protege la **accesibilidad** | **disponibilidad** |
| La entropía máxima es **1/n** | **log₂ n** |
| Un contenedor tiene **kernel propio** | **F**: eso es una VM |
| DLP es un control **preventivo** | según la cátedra, **detectivo** |
| En BYOK solo el cliente tiene la clave | **F**: eso es HYOK |
| Un certificado contiene la clave **privada** del titular | **pública** |

# Los 10 minutos antes de entrar

1. Anderson: `P = TG/N`, 1 año = 31.536.000 s, redondear d para arriba, P ≥ 1 → 100 %.
2. Shamir: grado k − 1, `S = Σ y_i L_i(0)`, dividir = inverso mod p.
3. Entropía: flujo si `H(x|y) < H(x)`; máximo log₂ n.
4. Modelo: confidencialidad → BLP (con categorías), integridad → Biba / Clark-Wilson; MAC/DAC/RBAC; 2–3 reglas; una debilidad.
5. Protocolo: ¿atado a quién manda, a quién va, a qué sesión, a cuándo? Nonce propio o timestamp → si no, replay. Claves públicas sin certificado → MITM.
6. Principios de Saltzer & Schroeder (8) y STRIDE (6 letras con su propiedad).
7. Pentest de Bishop (5 pasos, generalización la más importante); "presencia, nunca ausencia".
8. Zero trust: PEP + PDP (PE + PA), 8 fuentes con PKI y SIEM.
9. Datos: reposo (KEK–DEK, HSM), tránsito (TLS, GPG), uso (TME, homomórfico); BYOK ≠ HYOK.
