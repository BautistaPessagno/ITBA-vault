---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Resumen
  - Final
Created: 2026-12-08
Cuatri: "2C"
temas:
  - final
  - finales resueltos
  - protocolos
  - replay y frescura
  - MAC vs firma
  - cifrado autenticado
  - AEAD
  - modos de cifrado
  - commitments
  - Diffie-Hellman autenticado
  - pentest
  - metodología de hipótesis de falla
  - Bell-LaPadula
  - erratas
---
# Cripto - Final 21/12 - Resumen y finales resueltos

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] Origen
> Copia del Claude Doc [Cripto - Final 21/12 - Resumen y finales resueltos](https://claude.ai/artifact/BSux5Cb8mwNFzWV4kRpLpq) del 4/12/2026, pasada al vault el 8/12/2026 sin resumir: tablas, erratas y verificaciones tal cual. Si cambia una, cambiá también la otra.

## Formato del final

El final escrito de los 7 finales recientes (1C-2021 a 2C-2025) tiene siempre la misma forma: 3 ejercicios, 10 puntos. Fecha: lun 21/12/2026, 19 h (SGA).

| Ejercicio | Qué es | Puntos | Contenido de la materia |
| --- | --- | --- | --- |
| 1 | Escenario real con un protocolo criptográfico roto (a, b, c) | 3 (1 c/u) | 1er parcial: MAC, hash, cifrado, firmas, replay |
| 2 | Otro escenario o protocolo (a, b, c) | 3 (1 c/u) | 1er parcial: protocolos, commitments, autenticación |
| 3 | Pentest: 4 hipótesis de falla + la prueba de cada una | 4 (1 c/u) | 2do parcial: seguridad en aplicaciones (Bishop) |

- El Ej 3 apareció en los 7 finales. En 6 piden 4 hipótesis con prueba; en 1C-2023 (1er llamado) dieron 4 vulnerabilidades y preguntaron cómo explotarlas.
- Regla de corrección escrita en el enunciado: hipótesis genéricas no valen, y dos variantes del mismo tipo de falla cuentan como una. Cada hipótesis tiene que nombrar el lugar concreto del sistema (pantalla, endpoint, campo).
- Casi todo ítem a/b/c se resuelve con la misma receta: qué propiedad falta (confidencialidad, integridad, autenticidad, frescura, no repudio), qué ataque la explota y qué primitiva la agrega sin violar la restricción del enunciado ("sin nuevas claves", "sin más ancho de banda", "solo simétricas").
- Modelos de control de acceso, flujo de información y seguridad en la empresa no aparecieron en los finales 2021–2025. Sí aparecen en la recopilación vieja (Bell-LaPadula, ACL vs capacidades, STRIDE), así que van como repaso corto.

Fuentes: "Cripto - Finales Viejos" (GDoc compilado jul 2026, enunciados en fotos, resolución de un alumno) y "Recopilación de preguntas Cripto Final" (CEITBA, preguntas sueltas de finales anteriores a 2020). No encontré finales de 1C-2026. Si conseguís alguno, lo sumo.

## Temas recurrentes

El ataque que más se repite es el replay: aparece en 7 de los 14 ejercicios de protocolos (Ej 1 y Ej 2 de los 7 finales). Le siguen "qué cubre el MAC o la firma" y los modos de cifrado sin integridad.

| Tema | Ejercicios (de 14) | Dónde apareció | Respuesta tipo |
| --- | --- | --- | --- |
| Replay y frescura | 7 | SSO, pulseras BLE, challenge-response, cables, oleoducto, sensores CBC, elección de supervisor | Nonce del verificador, contador que el receptor recuerda o timestamp dentro de lo autenticado |
| Qué campos cubre el MAC o la firma; MAC vs firma | 6 | Tickets QR, SSO, cables, oleoducto, licitación, MAC por bloques | Autenticar todos los campos con semántica. Firma si quien verifica no debe poder generar |
| Cifrado maleable sin integridad (CTR, CBC, ECB, flujo) | 5 | Pulseras BLE, oleoducto, agua (ECB), sensores CBC, licitación | AEAD (AES-GCM, ChaCha20-Poly1305) o Encrypt-then-MAC con claves derivadas |
| Propiedades del hash y tamaño del dominio | 5 | k-anonymity, sombras, bingo, challenge-response, MAC por bloques (Merkle) | Preimagen solo protege si el dominio es grande (≥ 128 bits de entropía) |
| Commitments con hash | 3 | Bingo, elección de supervisor, licitación | Publicar H(x ‖ salt ‖ id) antes y revelar después: hiding + binding |
| Restricción "sin nuevas claves" o "sin más ancho de banda" | 4 | Pulseras BLE, challenge-response mutuo, cables, sensores CBC | Derivar claves de la existente (KDF), usar estado implícito (época, contador) |
| Intercambio de claves y MitM | 2 | Agua (HTTPS y DH), SSO (robo de token) | DH autenticado (firmas o certificados); DH solo frena al atacante pasivo |
| Pentest con 4 hipótesis | 7 de 7 finales | Todos los Ej 3 | Ver la receta en el resumen |

Los conteos salen de mi lectura de los 14 enunciados; un ejercicio puede sumar en más de un tema.

## Finales resueltos 2025

Cada ítem tiene la respuesta modelo. **Errata del drive** marca dónde la resolución del alumno en "Cripto - Finales Viejos" está mal o incompleta.

### 2C-2025, segundo llamado

**Ej 1. Tickets QR (Patova).** QR = (event\_id, tipo, #ticket, mac) con mac = MAC\_k(event\_id ‖ #ticket); lectores offline.

- a) El MAC no cubre tipo\_de\_entrada. Con una entrada de campo se edita el QR a "vip" y el MAC sigue válido. Arreglo: mac = MAC\_k(event\_id ‖ tipo ‖ #ticket), con campos de largo fijo para que la concatenación no sea ambigua.
- b) Reemplazar el MAC por una firma: el servidor firma con sk y los lectores solo guardan pk. Robar un lector da pk, que no sirve para firmar. Costo: el QR crece (una firma ECDSA P-256 son 64 bytes).
- c) Con el arreglo de a), cada puerta solo acepta su tipo. Una misma entrada solo sirve en su puerta, y ahí la memoria local del lector ya rechaza el segundo uso. Además: sincronizar los 4 lectores entre sí cuando haya conexión local y avisar al servidor al reconectar. **Errata del drive:** propone solo montar una red entre lectores; no usa que el tipo ata la entrada a una puerta.

**Ej 2. SSO con IdP.** T = (id\_usuario, servicio), S = Sign\_sk(H(T)).

- a) El servicio delega la autenticación: verifica S con pk y sabe que el IdP autenticó al usuario. La contraseña solo la ve el IdP, así que un servicio comprometido no filtra contraseñas y hay un único lugar que endurecer (2FA, rate limiting).
- b) T no tiene frescura: un par (T, S) robado sirve para siempre. Agregar a T un nonce generado por el servicio para esa sesión del navegador (parámetro state) y una expiración corta. El servicio acepta T una sola vez y solo si el nonce es el que emitió.
- c) Sin "servicio", un token emitido para w vale en w'. Ataque: el atacante controla una aplicación interna débil w (o tiene XSS o acceso a sus logs). Un usuario se loguea en w, w recibe (T, S) y el atacante lo presenta en w'. TLS no ayuda porque el token llega legítimamente a w. Los tokens en la URL además quedan en logs, historial y Referer. **Errata del drive:** la c) es vaga ("robar credenciales"); el punto es la confusión de audiencia.

**Ej 3. Pentest CriptoTotal.** Hipótesis concretas, una por tipo de falla:

1. XSS almacenado en el alias de una cuenta de exchange vinculada, que la SPA muestra sin escapar. Como el JWT está en localStorage, el script lo roba. Prueba: guardar un alias con un script que lea localStorage y verificar si se ejecuta al abrir el dashboard.
2. Escalada a premium sin pagar: el backend acepta premium=true en el PATCH del perfil (mass assignment) o no verifica la firma del callback del proveedor de pagos. Prueba: mandar el campo en el PATCH y falsificar el callback; ver si se habilitan los reportes.
3. IDOR en la API: /accounts/{id}/balances no verifica que el id sea del dueño del JWT. Prueba: con el token del usuario A pedir el id del usuario B.
4. Fuerza bruta del código SMS: el endpoint de verificación no limita intentos (10^6 códigos). Prueba: enviar códigos en serie y ver si hay bloqueo.

Alternativas válidas: API keys "cifradas" con la clave en la misma base o en el código (probar si un backup filtrado alcanza para descifrarlas); JWT con alg none o sin expiración. **Errata del drive:** sus 4 hipótesis sirven, pero las pruebas son genéricas ("hacer un dump de la base" no es una acción concreta desde afuera).

### 2C-2025, primer llamado

**Ej 1. Pulseras BLE (Helios).** Aire: (ID, ctr, C) con C = AES-CTR\_K(wearing ‖ ctr).

- a) Viaje imposible: si la misma pulsera abre dos puertas en un intervalo menor al tiempo mínimo de traslado, alerta. Horario: comparar con el horario de cada empleado y con su historial; considerar si ya entró antes (horas extra).
- b) Tres ataques. Replay: el servidor solo compara el ctr de adentro con el de afuera y nunca exige que crezca, así que un (ID, ctr, C) grabado abre la puerta cuando sea. Maleabilidad: CTR es XOR, invertir el primer bit de C invierte wearing (una pulsera dejada en un cajón pasa a "puesta"). Reuso de keystream: si el contador interno de CTR arranca siempre igual, como ctr viaja en claro y wearing casi siempre es 1, el atacante obtiene el keystream = C ⊕ (1 ‖ ctr) y fabrica C' para cualquier ctr' mayor. Arreglo: AES-GCM con nonce único (ctr) e ID como dato asociado, y el servidor guarda el último ctr por ID y rechaza los ≤.
- c) En modo degradado el controlador no conoce K, así que no puede verificar C. Mejora sin dispositivos ni enlaces nuevos: mientras hay red, el servidor (que conoce K y sabe que ctr sube cada 2 s) precalcula los próximos (ctr, C) esperados de cada ID autorizado y se los manda al controlador por el canal seguro existente. En modo degradado el controlador solo acepta mensajes que estén en esa tabla, cada uno una vez, y loguea todo para el servidor. **Errata del drive:** guardar "el último ctr" en el controlador no alcanza, porque el ctr en claro se puede cambiar y el controlador no puede chequearlo contra C.

**Ej 2. Challenge-response con H(Kc ‖ r).**

- a) H(Kc) solo es un valor fijo: quien lo captura lo reenvía para siempre (funciona como contraseña). Con r aleatorio de 128 bits cada respuesta sirve una sola vez.
- b) Sí, es menos segura: el ctr es predecible. Un atacante que se hace pasar por S le manda al cliente valores futuros (ctr + 1000) y junta las respuestas, que después presenta al servidor real (pre-play). Además, si el servidor se reinicia y el ctr vuelve a 0, las respuestas viejas valen otra vez. **Errata del drive:** dice que el atacante "calcula un nuevo t", y no puede sin Kc; el ataque es pedirle al cliente respuestas para contadores futuros.
- c) Mutua sin claves nuevas: 1) C→S: id, rc. 2) S→C: rs, H(Kc ‖ "S" ‖ rc ‖ rs). 3) C→S: H(Kc ‖ "C" ‖ rs ‖ rc). Cada uno verifica con el nonce que eligió. Las etiquetas "S" y "C" evitan reflejar una respuesta como la otra.

**Ej 3. Pentest CasaIA.** Las 4 del drive están bien (contraseñas débiles sin bloqueo, enlace de invitado reutilizable por otro email, comandos sin cifrar en el protocolo TCP propietario, claves de emparejamiento predecibles). Otras más concretas: IDOR en /devices/{id}/commands (abrir la cerradura de otro usuario); enlace de invitado que sigue sirviendo después de la ventana; geolocalización que manda el celular y el servidor confía (falsear coordenadas para disparar "modo vacaciones").

## Finales resueltos 2023

### 2C-2023, segundo llamado

**Ej 1. Bingo virtual, solo primitivas simétricas.**

- a) El servidor elige una semilla s de 128 bits y publica c = H(s) antes de empezar. Los números salen de un PRNG criptográfico con semilla s (por ejemplo AES-CTR con clave s y Fisher-Yates sobre 1..90). Al final revela s; cada app verifica H(s) = c y reproduce la secuencia.
- b) Cada app publica h = H(cartón ‖ salt) con salt aleatorio de 128 bits, y al cantar bingo revela cartón y salt. Sin salt el servidor prueba los C(90,15) = 4,58 × 10^16 ≈ 2^55,3 cartones y descubre cada cartón (verificado en Python). **Errata del drive:** escribe "255 cartones"; son 2^55.
- c) El servidor reenvía a todos los compromisos de todos antes de sacar el primer número. Ante un bingo reenvía cartón y salt del ganador; cada app recalcula el hash, lo compara con el compromiso que recibió al inicio y chequea los 15 números contra la secuencia de s.

**Ej 2. Robo de cables, firmas de 320 bits.**

- a) Para cada dispositivo x, en orden sobre el cable: extraer los 320 bits σ\_x de su frecuencia y verificar Vrfy(pk\_x, serie\_x, σ\_x). Todos válidos: todo ok. Falta o falla solo x: problema con x. Faltan x y todos los anteriores: corte cerca de x. (320 bits es el tamaño de una firma DSA/ECDSA con parámetros de 160 bits: r y s de 160 cada uno.)
- b) El colector calcula MAC\_k(serie\_x) y compara. Desventaja: la clave es una sola y los dispositivos están en la calle; extraerla de uno permite fabricar las etiquetas de todos. Tampoco resuelve el replay.
- c) La firma es siempre la misma, así que un aparato que la grabó la repite. Como el ancho de banda está fijo en 320 bits, no se puede agregar un campo: se firma serie ‖ época, con época = piso(t / Δ) implícita (no viaja). El colector verifica con su época actual (± 1). **Errata del drive:** propone "un timestamp encriptado", que necesita bits que no hay y un cifrado que el esquema no tiene.

**Ej 3. Pentest Organizame.** El drive pone SQLi, XSS, race condition y control de acceso; sirven. El enunciado regala dos más concretas: DoS por los procesos O(n³), porque cualquiera puede agendar en la página pública (prueba: crear miles de reuniones en un mes de un usuario de prueba y medir el tiempo del análisis), y página pública accesible aunque esté deshabilitada o con user\_id secuenciales enumerables (prueba: deshabilitarla y pedir la URL; probar ids vecinos). También: tokens de Google o Apple guardados en claro o con scopes de más.

### 2C-2023, primer llamado

**Ej 1. k-anonymity con prefijos de SHA-256.**

- a) No mejora: la amenaza es el dueño del servicio, y el salt solo frena tablas precalculadas sobre una base robada. Un salt global público no cambia nada; uno por registro rompe el mecanismo, porque el cliente ya no puede calcular el hash ni el prefijo.
- b) El servidor solo ve x bits, compatibles con al menos k emails de su base y con muchos más de afuera. Devuelve la misma lista exista o no el email, y la comparación es local, así que tampoco sabe si hubo éxito.
- c) Hace falta que cada balde de prefijo tenga al menos 256 hashes, no solo el promedio. Con N = 2^30 emails, x = 22 da promedio 256 y casi la mitad de los baldes queda por debajo; con x = 21 (promedio 512) la probabilidad de un balde con menos de 256 es del orden de 10^-36 (Poisson, calculado en Python). Criterio: x ≈ log2(N) − 9 y recalcularlo si la base cambia. **Errata del drive:** usa N / 2^x ≥ 256, que garantiza el promedio y no el mínimo.

**Ej 2. Oleoducto, ChaCha20 + HMAC.**

- a) La central busca la clave privada del concentrador, recalcula HMAC-SHA3 sobre msg1|…|msgn y compara. Después descifra cada msg con la clave del sensor y compara con lo que reportó el otro concentrador del mismo segmento.
- b) Solo, no sin ser detectado. Puede fabricar el HMAC (tiene su clave) y adulterar lecturas: reenviar cifrados viejos "normales" o invertir bits, porque ChaCha20 es maleable. Pero cada tramo lo reportan los dos concentradores de sus extremos y la central ve la diferencia. **Errata del drive:** dice que "no puede enviar datos que no sean los originales" y después describe el XOR; sí puede, lo que lo delata es la redundancia.
- c) Sí: con los dos concentradores de los extremos del mismo tramo de 10 km, ambos repiten lecturas viejas y nada discrepa. Arreglo: contador o tiempo dentro del texto del sensor y AEAD por sensor (ChaCha20-Poly1305).

**Ej 3. Pentest exchange.** Las 4 del drive (autenticación débil, control de acceso sin login, race condition en pagos, SQLi) sirven. Más concretas: datos de tarjeta guardados por la plataforma (AlphaPay no los guarda), race condition en el retiro (dos retiros simultáneos con saldo para uno), inyección en el resumen del email de la orden.

### 1C-2023, segundo llamado

**Ej 1. Dispositivos de agua: clave por HTTP, datos con AES-ECB.**

- a) No. HTTPS protege la entrega de la clave y autentica al servidor, pero la central sigue sin autenticar al dispositivo (cualquiera anuncia un ID y recibe una clave) y los datos siguen en ECB, que filtra patrones y no da integridad. **Errata del drive:** dice que ninguno autentica al otro; con HTTPS el servidor sí queda autenticado.
- b) Diffie-Hellman, pero autenticado (firma con una clave instalada de fábrica o certificado), porque DH solo es vulnerable a MitM activo. **Errata del drive:** propone DH sin mencionar el MitM.
- c) AEAD (AES-GCM) con nonce único y un contador dentro de lo autenticado contra replay.

**Ej 2. Sombras: p1 = x1 ⊕ m ⊕ x2, p2 = x2 ⊕ x1.** Notar que p1 ⊕ p2 = m.

- a) p1 solo es m con un one-time pad (x1 ⊕ x2), así que no dice nada; H(p2) no revela p2 si p2 tiene entropía suficiente. **Errata del drive:** falta la condición: si m es corto (por ejemplo 32 bits), p2 también, y se saca por fuerza bruta de H(p2), y con eso m = p1 ⊕ p2.
- b) Si se cambia p1 en el canal 1, no coincide con H(p1) que viaja por el canal 2, y lo mismo al revés.
- c) Con los dos canales el atacante lee m y recalcula los hashes. Solo queda integridad con una clave compartida: canal 1 = p1 ‖ MAC\_k(p2), canal 2 = p2 ‖ MAC\_k(p1).

**Ej 3. Noticias, 4 hipótesis.** Ojo: el punto 4 del enunciado dice que el HTML ingresado se muestra como texto, así que XSS no es buena hipótesis. Las del drive (autenticación, DoS con limit enorme, race condition en votos, SQLi) sirven. Más concretas: CSRF, porque votar es un GET que cambia estado (una imagen en otra página que apunte a esa URL vota por el que la abre), y votos de un mismo usuario sin límite sobre el mismo news\_id.

### 1C-2023, primer llamado

**Ej 1. Sensores con DH y AES-CBC.**

1. CBC es maleable: invertir un bit de C\_(i−1) invierte el mismo bit de P\_i (y arruina P\_(i−1)). Arreglo sin claves nuevas: AES-GCM con k, o Encrypt-then-MAC con k1 = KDF(k, "enc") y k2 = KDF(k, "mac").
2. Replay: contador o timestamp dentro de lo cifrado y autenticado, y el maestro guarda el último por sensor. **Errata del drive:** propone el timestamp sin integridad, y en CBC sin MAC el timestamp se puede adulterar con el mismo bit-flipping de 1).

**Ej 2. MAC sobre bloques.**

1. MAC'\_i = m\_(i−1) ‖ MAC(m\_i): m\_(i−1) va en claro sin autenticar, así que cada bloque queda autenticado por separado. Se pueden truncar, reordenar o mezclar bloques de otros mensajes: no hay integridad del mensaje. El drive lo demuestra bien con un truncamiento.
2. T = MAC(MAC(m\_0) ‖ … ‖ MAC(m\_n)) sí da integridad. Para no reenviar todo, se mandan también las etiquetas por bloque: el receptor encuentra el bloque malo, pide solo ese y rehace T. **Errata del drive:** dice que hay que reenviar todo.
3. Merkle: hojas = H(bloque), nodos = H(hijos) y un MAC sobre la raíz. Integridad sí. Si falla un bloque se reenvía ese bloque y su camino de autenticación (log2 n hashes hermanos). **Errata del drive:** no lo responde.

**Ej 3. Noticias con 4 vulnerabilidades dadas.**

- a) Contenido sin validar (XSS almacenado) + cookies sin HttpOnly: un script en la noticia del atacante roba sesiones o hace que cada visitante abra sus noticias, inflando visitas pagas.
- b) SSRF: con un news\_id armado, el servidor hace pedidos a servicios internos (paneles de admin, metadata de la nube en 169.254.169.254) y el atacante obtiene secretos o acciones internas.
- c) La API key en la URL queda en logs de servidor y proxies, historial y Referer. Mandarla en el header Authorization sobre HTTPS y rotarla. Matiz: los headers no se loguean por defecto, pero se pueden loguear.

## Final resuelto 2021 (1C-2021, segundo llamado)

**Ej 1. Licitación con AES-GCM.**

- a) El cifrado ya está entregado antes del cierre y el tag de GCM falla si se cambia el cifrado. Matiz fuera de programa: GCM no compromete la clave, y un oferente podría armar un cifrado que descifre válido con dos claves distintas y elegir cuál revelar (ataque "invisible salamanders"). Arreglo: publicar también H(clave) al entregar.
- b) Recibos firmados con timestamp por el sistema cuando el oferente entrega la clave (no repudio), o publicar las claves en un tablón público al recibirlas.
- c) Cada oferente firma el documento con la clave privada asociada a su CUIT (certificado) y se verifica la firma al descifrar.

**Ej 2. Elección de supervisor con H(r\_i).**

- a) Sin el compromiso, el último en publicar elige su r para fijar rx y gana siempre.
- b) Si el nodo 2 copia H(r1) y después publica r1, se cancelan: rx = r3. El nodo 2 no aporta azar y, si se pone de acuerdo con el 3, controlan el resultado. Arreglo: comprometer H(r\_i ‖ id\_i). Además r de 64 bits es poco para un compromiso; mejor 128.
- c) Desempate sin otra ronda: entre los empatados, gana el de menor H(rx ‖ id). **Errata del drive:** desempata por ID, que favorece siempre al mismo nodo.

**Ej 3. Pentest Agrolin.** El drive incluye buffer overflow en un backend web REST, poco probable. Mejores: IDOR en /lotes/{id} (ver o borrar lotes de otro cliente), fuga de datos individuales de rinde de otros clientes en la sugerencia por zona, XSS almacenado en el nombre del lote, SQLi.

## Resumen para el final

Con dos recetas (protocolos y pentest) y la tabla de primitivas se cubren los 10 puntos del formato actual. El detalle de cada clase está en tus notas: "Cripto - Resumen Primer Parcial" (vault), "Cripto - 2P - Resumen clases 5 a 11" y "Cripto - 2P - Guía de estudio y parciales" (cripto/ en los archivos del proyecto).

### Receta para los Ej 1 y 2 (protocolos)

1. Quién es el atacante: pasivo (escucha), activo (modifica, reenvía, se hace pasar), físico (roba un lector, un concentrador) o interno (DBA, admin de red).
2. Para cada mensaje, qué propiedad falta: confidencialidad, integridad, autenticidad del origen, frescura, no repudio.
3. Nombrar el ataque concreto con los nombres del enunciado ("graba (ID, ctr, C) y lo reenvía en la puerta").
4. Arreglo mínimo que respete la restricción: sin claves nuevas, derivarlas con una KDF; sin ancho de banda, usar estado implícito (época, contador); solo simétricas, hash y MAC.

| Falta | Ataque típico | Arreglo |
| --- | --- | --- |
| Frescura | Replay de un mensaje válido | Nonce del verificador, contador que el receptor recuerda (rechaza ≤) o timestamp con ventana, siempre dentro de lo autenticado |
| Integridad | Bit-flipping en CTR, CBC o flujo; editar un campo no cubierto | AEAD (GCM, ChaCha20-Poly1305) o Encrypt-then-MAC; el MAC cubre todos los campos |
| Autenticidad con verificadores no confiables | Robar la clave de un lector y fabricar mensajes | Firma: quien verifica solo tiene pk |
| Autenticación del canal | MitM en DH o en la entrega de claves | DH autenticado con firmas o certificados |
| No repudio | "Nunca lo recibí" o "no lo mandé" | Firma del emisor; recibo firmado con timestamp |
| Audiencia | Token de w usado en w' | Incluir destinatario, nonce y expiración en lo firmado |
| Dominio chico | Fuerza bruta de H(x) cuando x tiene pocos valores | Salt o nonce de 128 bits en el compromiso |

### Primitivas: qué dan y la trampa de cada una

| Primitiva | Da | No da / trampa |
| --- | --- | --- |
| ECB | Nada útil | Mismo bloque, mismo cifrado: filtra patrones, no es CPA-seguro |
| CBC | Confidencialidad CPA con IV aleatorio e impredecible | Maleable; IV predecible (hora del día) rompe CPA; descifrado paralelo y acceso aleatorio para leer |
| CTR / OFB / flujo (ChaCha20) | Confidencialidad; CTR permite acceso aleatorio | Reusar nonce = two-time pad (C ⊕ C' = P ⊕ P'); XOR maleable |
| GCM (AEAD) | Confidencialidad + integridad + datos asociados | Nonce único obligatorio; no compromete la clave |
| Hash | Preimagen, segunda preimagen, colisiones | Con pocos valores posibles se invierte por fuerza bruta; H(k ‖ m) con SHA-2 sufre length extension: usar HMAC |
| MAC / HMAC | Integridad y autenticidad entre quienes comparten k | Quien verifica también puede generar; sin no repudio; sin frescura |
| Firma digital | Autenticidad verificable con pk y no repudio | Verificar la cadena de certificados; sin frescura |
| Diffie-Hellman | Clave compartida frente a un atacante pasivo; efímero da forward secrecy | MitM activo si no se autentica |
| Compromiso H(x ‖ salt ‖ id) | Hiding (preimagen) y binding (colisiones) | Sin salt e id: fuerza bruta y copia del compromiso ajeno |
| Contraseñas | Salt + hash lento (bcrypt, scrypt, Argon2) | Un PIN de 8 dígitos son 10^8 valores: hace falta pepper o un HSM |

### Receta para el Ej 3 (pentest)

Metodología de hipótesis de falla (Bishop), 5 pasos: recolección de información, generación de hipótesis, prueba de hipótesis, generalización, eliminación (opcional). En el parcial van estos 5, no los 6 de la clase 10.

Plantilla de cada hipótesis: "Es probable que haya [falla] en [lugar concreto] porque [dato del enunciado]. Prueba: [acción concreta]; si [resultado], se confirma."

| Pista en el enunciado | Hipótesis |
| --- | --- |
| /recurso/{id} en la URL o API REST | IDOR / control de acceso roto: pedir el id de otro usuario |
| Panel de admin o roles | Escalada de privilegios: llamar endpoints de admin con usuario común |
| Texto que otros ven (comentarios, alias, mensajes) | XSS almacenado (salvo que el enunciado diga que se escapa) |
| JWT en localStorage o cookies sin HttpOnly | Robo de sesión vía XSS |
| Búsquedas o filtros contra una base | SQLi en ese parámetro |
| Saldo, votos, reservas, cupos | Race condition: pedidos simultáneos |
| Login, OTP por SMS, PIN | Fuerza bruta sin rate limiting |
| Flag premium, pagos externos, callbacks | Mass assignment o callback sin verificar |
| Procesos pesados o parámetro limit | Agotamiento de recursos (DoS) |
| Claves o tokens "cifrados" o en la URL | Almacenamiento inseguro; secretos en logs |
| GET que cambia estado | CSRF |
| El servidor pide una URL o id que da el usuario | SSRF |

Regla: 4 tipos de falla distintos, cada uno en un lugar del enunciado.

### Repaso corto del 2do parcial

No apareció en los finales 2021–2025, pero sí en la recopilación vieja.

- Bell-LaPadula (confidencialidad): no read up, no write down. s domina a o si nivel(s) ≥ nivel(o) y categorías(s) ⊇ categorías(o). Biba es el dual para integridad.
- ACL (por objeto: quién puede qué) vs capacidades (por sujeto: tokens infalsificables). Las capacidades responden "a qué accede s" y delegan fácil; el riesgo es que se copien o falsifiquen, y revocar es difícil.
- Las ACL no evitan el flujo indirecto: s1 lee o1 y escribe en o2, que s2 puede leer.
- Factores de autenticación: algo que sé, algo que tengo, algo que soy (+ contexto).
- STRIDE: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.
- Empresa: zero trust, defensa en profundidad, DevSecOps, PAM, ciclo de vida del dato y KEK/DEK (notas de las clases 10 y 11).

### Preguntas teóricas de la recopilación, corregidas

| Pregunta | Respuesta correcta | Errata del documento |
| --- | --- | --- |
| Cadena de hashes h^4096 (Lamport): por qué no se puede impersonar | Ver h^n(x) y necesitar h^(n−1)(x) es invertir el hash: resistencia a preimagen | Cita "libre de colisiones"; la propiedad es preimagen |
| ¿Se puede extender la cadena? | Sí: en una autenticación se manda el ancla nueva a' junto con H(h^(i−2)(x) ‖ a'); en la siguiente se revela h^(i−2)(x) y el servidor valida a' | Dice que no |
| ¿Cifrado de flujo con un cifrador de bloque? | Sí: modos CTR, OFB o CFB | Respuesta circular |
| ¿Hash con un cifrador simétrico? | Sí: Davies-Meyer, h\_i = E\_(m\_i)(h\_(i−1)) ⊕ h\_(i−1), con Merkle-Damgård | Dice que no |
| 2^67 descifrados AES-128 en un mes | No pone en riesgo AES-128: la fuerza bruta necesita del orden de 2^127, y es hardware, no criptoanálisis; sigue segura. Para acceso aleatorio, CTR | Dice "quebrada" |
| DH frente a un atacante pasivo | Da confidencialidad (problema DH); con atacante activo hace falta autenticar; un secreto viejo solo abre esa sesión | Dice que el pasivo la rompe |
| Heartbleed | Error de implementación en OpenSSL: lectura fuera de límites (buffer over-read, CVE-2014-0160) por no validar payload\_length. Arreglo: descartar si payload\_length excede el registro | Lo clasifica como "sensitive data exposure", que es la consecuencia |
| Disco con DES-CBC y claves en archivo de root | Las claves están en el mismo disco que se quiere proteger del robo; DES de 56 bits es quebrable; CBC con un IV por archivo complica escrituras aleatorias (usar AES-XTS) | No ve que las claves viajan con el disco |
| Cajeros sin HTTPS (DBA y admin de red) | Base: hash lento con salt y pepper fuera de la base (PIN de 10^8 valores). Red: credentials = Enc\_pk\_servidor(PIN ‖ nonce ‖ ts), clave privada en HSM | Propone DH sin autenticar (el admin de red hace MitM) |
| Merkle tree y segundas preimágenes | Si hojas y nodos internos se hashean igual, H0-0 ‖ H0-1 ‖ H1-0 ‖ H1-1 como mensaje da el mismo top hash con un árbol más bajo. Arreglo: prefijo 0x00 en hojas y 0x01 en nodos (RFC 6962) | Sin respuesta |
| Bell-LaPadula (L1 > L2 > L3; c1, c2) | Nadie domina o1(L1, {c1}), así que ningún flujo llega a u2. Solo u4: (L3, {c1, c2}). Solo u2 y u3: imposible, (L2, {}) también lo lee u1 | Correcta |

Verificaciones: Heartbleed en [NVD CVE-2014-0160](https://nvd.nist.gov/vuln/detail/CVE-2014-0160); prefijos de Merkle en [RFC 6962](https://datatracker.ietf.org/doc/html/rfc6962/); GCM sin compromiso de clave en [Grubbs et al., Black Hat 2020](https://i.blackhat.com/USA-20/Thursday/us-20-Grubbs-Hunting-Invisible-Salamanders-Cryptographic-Insecurity-With-Attacker-Controlled-Keys.pdf). C(90,15) y la cuenta de k-anonymity, recalculados en Python.

## Plan de estudio hasta el 21/12

El plan hace los 7 finales sin mirar la solución y corrige contra este doc. Respeta los otros finales (Derecho vie 11/12, Economía lun 14/12, PAW mié 23/12): del 8 al 14 Cripto queda en 15 minutos diarios.

| Día | Cripto | Tiempo |
| --- | --- | --- |
| Sáb 5/12 | Leer las dos recetas y la tabla de primitivas. Hacer 2C-2025 segundo llamado (QR, SSO, CriptoTotal) | 2 h |
| Dom 6/12 | 2C-2025 primer llamado (pulseras, challenge-response, CasaIA) | 2 h |
| Lun 7/12 | 2C-2023 segundo llamado (bingo, cables, Organizame) | 1,5 h |
| Mar 8/12 a lun 14/12 | Una hipótesis de pentest por día sobre un enunciado ya visto, con la plantilla | 15 min |
| Mar 15/12 | 2C-2023 primer llamado (k-anonymity, oleoducto, exchange) | 2 h |
| Mié 16/12 | 1C-2023, los dos llamados | 2,5 h |
| Jue 17/12 | 1C-2021 y las preguntas teóricas de la recopilación | 2 h |
| Vie 18/12 | Simulacro cronometrado: Ej 1 del 1C-2023 segundo llamado, Ej 2 del 2C-2023 primer llamado, Ej 3 de CriptoTotal | 2,5 h |
| Sáb 19/12 | Repaso corto del 2do parcial y rehacer los ítems que fallaron | 2 h |
| Dom 20/12 | Segundo simulacro con los ejercicios peor resueltos; releer las tablas | 2 h |
| Lun 21/12 | Releer las recetas y las erratas. Nada nuevo. Final a las 19 h | 1 h |

Pendientes a confirmar: la duración del final (no figura en los enunciados) y si en 2026 hubo cambios de formato.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Cripto - Resumen Primer Parcial](Cripto%20-%20Resumen%20Primer%20Parcial.md) — protocolos, MAC, hash y replay, contenido de los Ej 1 y 2
- [Clase 5 - Criptografía - Protocolos](Clase%205%20-%20Criptograf%C3%ADa%20-%20Protocolos.md) — clase de protocolos: nonces y frescura que usa la receta de los Ej 1 y 2
- [Clase 10 - Criptografía - Seguridad en la empresa y pentesting](Clase%2010%20-%20Criptograf%C3%ADa%20-%20Seguridad%20en%20la%20empresa%20y%20pentesting.md) — metodología de hipótesis de falla de Bishop, base del Ej 3
- [Clase 6 - Criptografía - Políticas y control de acceso](Clase%206%20-%20Criptograf%C3%ADa%20-%20Pol%C3%ADticas%20y%20control%20de%20acceso.md) — Bell-LaPadula y control de acceso del repaso corto del 2do parcial
- [Cripto - 2P - Guía de estudio y parciales](Cripto%20-%202P%20-%20Gu%C3%ADa%20de%20estudio%20y%20parciales.md) — guía del 2P con parciales resueltos, citada en el resumen para el final

<!-- notas-relacionadas:fin -->
