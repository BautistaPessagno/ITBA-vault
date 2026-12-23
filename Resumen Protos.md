---
temas:
  - HTTP
  - DNS
  - Mail
  - DHCP
  - TCP y UDP
  - IPv4 e IPv6
  - ICMP
  - NAT
  - Subnetting y ruteo
  - ARP
  - Túneles SSH
  - Preguntas de repaso
categories:
  - "[[ITBA.base|ITBA]]"
Tags:
  - protos
Created: 2026-05-14
Materia: "[[protos.base|protos]]"
---
# Resumen Protos

Teoría por protocolo, errores comunes y preguntas. Los comandos están en [Cheatsheet de comandos](Protos%20-%20Cheatsheet%20de%20comandos.md) y los ejercicios resueltos en [Práctica de laboratorio](Protos%20-%20Práctica%20de%20laboratorio%20resuelta.md).

[Protos](Categories/protos.base)

## Conceptos

### HTTP [2. Protos HTTP -resumen claude](_Claude/Output/2.%20Protos%20HTTP%20-resumen%20claude.md)

**Versiones:**

| Versión | Características |
|---|---|
| 1.0 | Una conexión TCP por recurso |
| 1.1 | Conexiones persistentes, pipelining, cache, negociación de contenido |
| 2 | Binario, compresión de headers, multiplexación, server push |

**Métodos + idempotencia:**

| Método | Idempotente | Safe | Cacheable | Uso |
|---|---|---|---|---|
| GET | Sí | Sí | Sí | Obtener recurso |
| HEAD | Sí | Sí | Sí | Solo headers |
| PUT | Sí | No | No | Crear/reemplazar recurso |
| DELETE | Sí | No | No | Borrar recurso |
| POST | No | No | No | Enviar datos al servidor |
| OPTIONS | Sí | Sí | No | Consultar métodos disponibles |
| TRACE | Sí | Sí | No | Diagnóstico (detectar proxy) |

> [!warning] Error común
> `GET /items/123/delete` viola safe + idempotencia. Los **pre-fetchers** (extensiones, bots) ejecutan GETs arbitrarios y pueden borrar datos. Solución: usar `DELETE /items/123`. Si DELETE falla, `rm` fue, igual que si se llama dos veces — sigue siendo idempotente porque el estado final es "recurso borrado".

> [!warning] POST no es cacheable
> Ni en browser ni en proxy. "Si la respuesta llegó OK se cachea" es **falso** si fue POST.

**Status codes importantes:**

| Código | Significado |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 304 | Not Modified (cache válido) |
| 400 | Bad Request |
| 401 | Unauthorized (no autenticado) |
| 403 | Forbidden (sin permiso) |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 410 | Gone (borrado permanentemente; a diferencia de 404 se sabe que existió) |
| 415 | Unsupported Media Type |
| 422 | Unprocessable Entity |
| 503 | Service Unavailable |

**Cache HTTP:**

| Directiva | Significado |
|---|---|
| `Cache-Control: max-age=3600` | Cachear 1h; luego revalidar |
| `Cache-Control: must-revalidate` | No servir stale: revalidar obligatoriamente al expirar |
| `Cache-Control: no-store` | No cachear nunca |
| `Last-Modified` + `If-Modified-Since` | Revalidación por fecha |
| `ETag` + `If-None-Match` | Revalidación por tag (más precisa) |

Flujo: cliente pide → si fresh en cache → responde sin ir al servidor. Si stale → revalida → servidor responde 304 (sin body) o 200 (cuerpo nuevo).

> [!tip] Cache en browser y proxy
> La "única forma de no acceder al servidor" NO es solo el proxy — el **browser** también puede tener la copia cacheada.

**Headers clave:**

| Header | Dirección | Uso |
|---|---|---|
| `Host` | request | Obligatorio en HTTP/1.1. Al usar IP directa en URL, se envía la IP como Host → puede romper multihoming/HTTPS |
| `Set-Cookie` | response | Servidor envía cookie al cliente |
| `Cookie` | request | Cliente envía cookie al servidor |
| `X-Forwarded-For` | request | IP real del cliente detrás de reverse proxy |
| `Authorization: Basic <b64>` | request | Base64 reversible → NO seguro sin TLS |
| `Transfer-Encoding: chunked` | response | Cuerpo en trozos; útil cuando no se conoce el tamaño antes de enviar |

**Cookies:** mecanismo para simular **sesión** sobre HTTP stateless. El servidor las emite con `Set-Cookie`; el cliente las adjunta en cada request con `Cookie`.

**Proxy reverso (nginx):** el cliente habla con nginx; el backend ve como origen a nginx (127.0.0.1). Solución: `proxy_set_header X-Forwarded-For $remote_addr;`

**TLS vs SSL:**
- **TLS**: mismo puerto estándar; negociación TLS sobre la misma conexión → **STARTTLS**.
- **SSL (legacy)**: puerto especial dedicado a TLS desde el inicio.

> [!important]
> "TLS se diferencia de SSL en que la conexión se inicia sin seguridad por el puerto estándar y luego se negocia TLS sobre la misma conexión (vs SSL que requería puerto especial)" → **Verdadero**.

---

### DNS [3. Protos DNS -resumen claude](_Claude/Output/3.%20Protos%20DNS%20-resumen%20claude.md)

**Jerarquía:** árbol invertido. Raíz (`.`) → TLDs (`.com`, `.ar`) → SLDs → subdomains.

**Tipos de servidores:**

| Tipo | Función |
|---|---|
| Raíz | 13 root servers; redirigen a TLDs |
| TLD | Responsables de `.com`, `.ar`, etc. |
| Autoritativo | Fuente definitiva para una zona |
| Recursivo/Caché | Realiza la consulta completa; cachea TTL |
| Local | Cada ISP; proxy de consultas |

**Registros DNS (RR):**

| Tipo | Uso |
|---|---|
| A | nombre → IPv4 |
| AAAA | nombre → IPv6 |
| NS | zona → nameserver |
| CNAME | alias → canónico |
| MX | zona → mail server (con prioridad; menor número = mayor prioridad) |
| PTR | IP inversa → nombre |
| SOA | Start of Authority (serial, refresh, retry, expire, min-TTL) |
| TXT | texto libre (SPF, DKIM, verificaciones) |

**Cómo sabe el cliente SMTP a qué servidor conectarse:** lee el dominio luego del `@`, hace consulta **MX** al DNS, obtiene el servidor de correo del dominio destino.

**Proceso de resolución de `pampero.it.itba.edu.ar`:**
1. DNS local → root: ¿NS de `.ar`?
2. → NS de `.ar`: ¿NS de `edu.ar`?
3. → NS de `edu.ar`: ¿NS de `itba.edu.ar`?
4. → NS de `itba.edu.ar`: ¿NS de `it.itba.edu.ar`?
5. → NS de `it.itba.edu.ar`: IP de `pampero`

> [!warning] Errores típicos de BIND9 en una zona
> 1. **RNAME en SOA usa `.` no `@`**: `admin@foo.com` se escribe `admin.foo.com.`
> 2. **FQDN sin punto final**: `ns1.foo.com` (sin `.`) se concatena con `$ORIGIN` → incorrecto. Siempre terminar FQDNs con `.`.
> 3. **`www IN A pampero` inválido**: tipo A requiere IP. Para alias: `www IN CNAME pampero`.
> 4. **Serial no incrementado** → secundarios no propagan el cambio.
> 5. **Refresh alto** → propagación lenta; reducirlo para propagación rápida.

---

### SMTP / POP3 / IMAP [4. Protos Mail -resumen claude](_Claude/Output/4.%20Protos%20Mail%20-resumen%20claude.md)

**Puertos:**

| Protocolo | Puerto | Notas |
|---|---|---|
| SMTP | 25 | Servidor a servidor |
| SMTP AUTH / Submission | 587 | Cliente a servidor (STARTTLS) |
| POP3 | 110 | |
| POP3S | 995 | |
| IMAP | 143 | |
| IMAPS | 993 | |

**Transacción SMTP manual:**
```
HELO cliente.foo.com
MAIL FROM: <remitente@foo.com>
RCPT TO: <destinatario@bar.com>
DATA
Subject: Asunto
From: Nombre <remitente@foo.com>
To: Destinatario <destinatario@bar.com>
MIME-Version: 1.0
Content-Type: text/plain; charset="UTF-8"

Cuerpo del mensaje
.
QUIT
```
Fin del body: línea con solo `.` → `\r\n.\r\n`.

> [!warning] Error común
> "SMTP usa TCP → garantiza que el mail será recibido por el destinatario final" → **Falso**. Solo garantiza entrega al **servidor SMTP saliente** (MTA propio). El servidor del destinatario puede rechazarlo o estar caído.

**POP3 vs IMAP:**

| | POP3 | IMAP |
|---|---|---|
| Almacenamiento | Local (descarga y puede borrar del servidor) | Servidor (centralizado) |
| Múltiples dispositivos | No | Sí |
| Puerto | 110 | 143 |

**MIME:** extensión de mail para contenido no-ASCII.
- `MIME-Version: 1.0`
- `Content-Type: multipart/alternative; boundary="---B"`
- `Content-Transfer-Encoding: base64` | `quoted-printable` | `7bit`

**Tipos multipart:** `mixed` (adjuntos), `alternative` (mismo contenido en distintos formatos), `related` (HTML + imágenes inline), `digest`, `report`.

**Base64:** 3 bytes → 4 chars (+33%). Para evitar quoted-printable (legible por todos los MUAs), usar base64.

**SPF:** registro TXT/SPF en DNS que lista IPs autorizadas a enviar mail del dominio. El receptor consulta DNS del remitente para verificar.

---

### DHCP [6. Protos Red -resumen claude](_Claude/Output/6.%20Protos%20Red%20-resumen%20claude.md)

**DORA (4 mensajes):**
```
Cliente                             Servidor DHCP
  |-- DISCOVER (broadcast) -------->|  src: 0.0.0.0:68, dst: 255.255.255.255:67
  |<-- OFFER (broadcast/unicast) ---|  yiaddr = IP ofrecida
  |-- REQUEST (broadcast) -------->|  "acepto esa IP"
  |<-- ACK (broadcast/unicast) ----|  lease_time = X
```

> [!tip] Detalles para preguntas Wireshark
> - Los 4 mensajes tienen el **mismo XID** (Transaction ID).
> - El cliente usa broadcast porque aún no tiene IP (RFC 2131 §2).

**Reserva por MAC:** `host { hardware ethernet 08:00:27:AE:C8:6A; fixed-address 192.168.100.8; }`

---

### TCP [5. Protos Transporte -resumen claude](_Claude/Output/5.%20Protos%20Transporte%20-resumen%20claude.md)

**3-way handshake:**
```
Cliente                      Servidor
  |-- SYN seq=x ----------->|  LISTEN → SYN_RCVD
  |<-- SYN-ACK seq=y,ack=x+1|
  |-- ACK ack=y+1 ---------->|  → ESTABLISHED
```

**Máquina de estados (estados clave):**
```
CLOSED → LISTEN → SYN_RCVD → ESTABLISHED (passive open)
CLOSED → SYN_SENT → ESTABLISHED (active open)
ESTABLISHED → FIN_WAIT_1 → FIN_WAIT_2 → TIMED_WAIT → CLOSED (quien cierra primero)
ESTABLISHED → CLOSE_WAIT → LAST_ACK → CLOSED (quien recibe FIN)
```

**Control de flujo vs congestión:**

| | Control de flujo | Control de congestión |
|---|---|---|
| Propósito | Receptor no saturado | Red no saturada |
| Mecanismo | Campo `Window` en ACK | AIMD, slow start, cwnd |

> [!warning]
> "El control de congestión TCP evita enviar info que el otro extremo no puede procesar" → eso es **control de flujo**. **Falso** para congestión.

**Window scaling:** campo Window de TCP = 16 bits (máx 64 KB). Para redes modernas, se usa la **opción TCP** `WSopt` (RFC 7323) que agrega factor de escala → ventanas de hasta ~1 GB. No se agregó campo nuevo al header; se usó el mecanismo de opciones.

> [!warning] send() bloqueante
> `send()` SÍ es bloqueante, pero NO espera ACKs. Bloquea cuando el **buffer de salida del kernel** no tiene espacio libre.

**Sockets:**
- **Pasivo (listen):** acepta conexiones. Puerto fijo. Solo acepta — **no recibe datos**.
- **Activo:** uno por conexión. Identificado por 4-tupla (IP src, port src, IP dst, port dst).

---

### UDP

- Sin conexión, sin confiabilidad, sin orden, header 8 bytes.
- Si la respuesta no entra en un datagrama → **la aplicación** debe gestionarlo.
- Analogía: "carta recibida sin validación" → **UDP**.

---

### IPv4 [6. Protos Red -resumen claude](_Claude/Output/6.%20Protos%20Red%20-resumen%20claude.md)

**Header (20 bytes mínimo):** Vers, HLen, ToS, Total Length, Identification, **Flags (DF/MF)**, **Fragment Offset**, **TTL**, Protocol, Checksum, Src IP, Dst IP.

- **MF=1** → hay más fragmentos; **MF=0** → último fragmento.
- **Fragment Offset** en unidades de 8 bytes.
- **TTL** decrementado en cada router. Al llegar a 0 → descarte + ICMP Type 11.
- IP es **no confiable**, **sin ACKs**.

**Fragmentación (paquete 1700B, MTU 1500):**
- Frag 1: 1500B (1480 payload), MF=1, Offset=0
- Frag 2: 220B (200 payload), MF=0, Offset=185 (1480÷8)

---

### IPv6

**3 ventajas sobre IPv4:**
1. **Mayor cantidad de direcciones** (128 bits).
2. **Header de tamaño fijo** (40 bytes).
3. **MAC embebida en la dirección** (EUI-64) → no necesita ARP.

**Tunneling:** IPv6 puede encapsularse en IPv4 → no requiere infraestructura 100% IPv6.

> [!warning]
> "IPv6 requiere routers intermedios IPv6" → **Falso**.

**Notación:** `::` solo una vez (reemplaza la secuencia más larga de grupos de ceros).

---

### ICMP

| Type | Mensaje |
|---|---|
| 0 | Echo Reply |
| 3 | Destination Unreachable |
| 5 | Redirect (ignorado por defecto — spoofing) |
| 8 | Echo Request |
| 11 | Time Exceeded (traceroute) |

**ICMP Redirect ignorado:** atacante podría redirigir tráfico por gateway malicioso → MITM.

**`***` en traceroute:** el router no notificó TTL exceeded. No significa que no funcione.

> [!warning]
> "`***` aparece porque el router no responde al ICMP Echo Request" → **Falso**. Los routers no responden Echo Request. El `***` es por TTL exceeded no notificado.

---

### NAT / SNAT / DNAT

- **SNAT:** modifica IP origen + puerto origen (+ checksum).
- **MASQUERADE:** SNAT con IP pública dinámica.
- **DNAT:** modifica IP/puerto destino → port forwarding hacia servidor interno.
- **Tabla NAT:** almacena **conexiones activas**, no hosts. 4 hosts ≠ "a lo sumo 4 entradas" → **Falso**.

---

### Subnetting / VLSM

**Validez de IP en tabla de ruteo:** `IP AND Máscara == IP` (bits de host = 0).
- `10.0.0.128/24` → `10.0.0.128 AND 255.255.255.0 = 10.0.0.0 ≠ 10.0.0.128` → **inválida**.
- `192.168.0.1/24` → **inválida**.

**Dirección de red** (host ID todo 0) y **broadcast** (host ID todo 1) → no asignables.

**Proceso VLSM:** ordenar mayor→menor hosts; `2^n ≥ hosts+2`; máscara = `/32-n`; asignar rangos contiguos.

**Tabla CIDR rápida:**

| CIDR | Hosts útiles |
|---|---|
| /30 | 2 |
| /29 | 6 |
| /28 | 14 |
| /27 | 30 |
| /26 | 62 |
| /25 | 126 |
| /24 | 254 |

> [!warning] Gotcha /28
> Bloques de 16: 0-15, 16-31, 32-47… `192.168.0.13` (bloque 0-15) y `192.168.0.18` (bloque 16-31) → **no comparten /28**.

---

### Tabla de Ruteo

**Entradas mínimas** (host 192.168.3.2, GW 192.168.3.1):

| Red | Máscara | Interface | Gateway |
|---|---|---|---|
| 127.0.0.0 | 255.0.0.0 | lo | — |
| 0.0.0.0 | 0.0.0.0 | eth0 | 192.168.3.1 |
| 192.168.3.2 | 255.255.255.255 | lo | — |
| 192.168.3.0 | 255.255.255.0 | eth0 | — |

Con VPN (red 10.3.0.0/24 por vpn0): agregar `10.3.0.0 / 255.255.255.0 / vpn0 / —`.

> [!tip] VPN con túnel dinámico
> No se agregan modificaciones en la tabla de ruteo.

**Longest prefix match:** si múltiples entradas coinciden, usar la de máscara más larga.

---

### ARP

**Cuándo se hace ARP request:**
1. Destino en **mismo segmento** → ARP al host destino (sin su MAC).
2. Destino en **otro segmento** → ARP al **gateway** (sin su MAC).

> [!warning]
> Para otro segmento se necesita la MAC del **gateway**, no la del host destino.

**Entradas dinámicas:** también se puede aprender la MAC del solicitante al recibir un ARP request (no solo al recibir respuesta propia).

**ARP Spoofing:** ARP replies no solicitados con IPs legítimas → MACs maliciosas → MITM.

**Modo promiscuo:** captura todo solo con **HUB**. Con switch: solo ves tu propio tráfico.

---

### Capa de Enlace

**Función principal:** transportar paquetes entre **hosts adyacentes**.

**Control de flujo:** regular velocidad entre nodos adyacentes (no end-to-end).

> [!warning]
> "Cadena de enlaces confiables → red confiable" → **Falso**. Enlace confiable ≠ confiabilidad end-to-end.
> "TTL existe por switches en ciclo" → **Falso**. Switches no procesan IP. TTL evita loops entre **routers**.

---

### Túneles SSH [9. Protos SSH -resumen claude](_Claude/Output/9.%20Protos%20SSH%20-resumen%20claude.md) [SSH Practica](SSH%20Practica.md)

| Tipo | Flag | Socket pasivo en | Redirige a | Uso típico |
|---|---|---|---|---|
| Local | `-L localport:host:remoteport` | Cliente | Host remoto vía SSH server | Acceder servicio remoto/interno |
| Remoto | `-R remoteport:host:localport` | Servidor SSH | Host local vía cliente | Exponer servicio local; sortea NAT |
| Dinámico | `-D localport` | Cliente (SOCKS5) | Cualquier destino vía SSH | Proxy general, bypass firewall |

```bash
# Local: acceder a web server en red privada del server
ssh -L 8080:10.1.0.10:80 user@sshserver
curl localhost:8080

# Remoto: exponer BD local en pampero
ssh -R 9999:localhost:5432 bpessagno@pampero.itba.edu.ar
# Desde pampero: psql -h localhost -p 9999

# Dinámico: proxy SOCKS5
ssh -D 1080 bpessagno@pampero.itba.edu.ar
curl -x socks5h://localhost:1080 ifconfig.me
```

> [!warning] Local vs remoto NO son simétricos
> "Si puedo con túnel remoto, también con local" → **Falso**.
> Remoto: cliente inicia conexión SSH (sortea NAT). Local: requiere alcanzar el servicio directamente (puede estar bloqueado).

> [!tip] Sortear proxy corporativo
> Crear **túnel dinámico** SSH (`-D`) hacia servidor externo. El tráfico sale del servidor externo, invisible para el proxy corporativo.

**Fingerprint:** `ssh-keygen -l -f /etc/ssh/ssh_host_rsa_key.pub`. Primera conexión: verificar manualmente y guardar en `~/.ssh/known_hosts`.

**socks5 vs socks5h:** `socks5://` → DNS resuelto localmente. `socks5h://` → DNS resuelto en el servidor proxy (más privado).

---

### Modelo de capas

> [!warning]
> "Si capa OSI es con conexión, la superior también" → **Falso**. Capas independientes. HTTP (stateless) sobre TCP (orientado a conexión).

### RIP

**RIPv2:** protocolo de ruteo, vector de distancia, **UDP puerto 520**.

> [!warning]
> "Red de un solo segmento + RIPv2 está bien" → **Falso**. Sin múltiples redes/subredes no tiene sentido usar protocolo de ruteo.

---

## Errores comunes

1. **Control de flujo ≠ congestión.** Flujo = receptor saturado (Window). Congestión = red saturada (cwnd/AIMD).
2. **SMTP/TCP solo garantiza entrega al MTA saliente**, no al destinatario final.
3. **`***` en traceroute** = router no notificó TTL exceeded (no que no funcione).
4. **Tabla NAT** = conexiones activas, no hosts. 4 hosts ≠ "a lo sumo 4 entradas".
5. **`send()` bloquea** por buffer de salida sin espacio, **no** por esperar ACKs.
6. **ICMP Redirect ignorado por defecto** → seguridad contra MITM.
7. **IPv6 puede tunelizarse sobre IPv4** → no requiere toda la infraestructura en IPv6.
8. **Túnel remoto sortea NAT; túnel local no.** No son simétricos ni intercambiables.
9. **Modo promiscuo útil solo con hub.** Con switch: solo ves tu tráfico.
10. **BIND9:** RNAME usa `.` no `@`; FQDN necesita punto final; `IN A nombre` inválido (usar CNAME); serial debe incrementarse.
11. **`GET /items/X/delete`** viola safe + idempotencia → prefetchers borran datos.
12. **POST no es cacheable** en ningún lado.
13. **Cache también en browser**, no solo en proxy.
14. **`Host` con IP directa** puede romper virtual hosting y TLS.
15. **WiFi ITBA bloquea Bridge Adapter** en VirtualBox.
16. **`/28`:** bloques de 16. `.13` (bloque 0-15) y `.18` (bloque 16-31) → no comparten /28.
17. **ARP request para otro segmento** → se necesita MAC del **gateway**, no del host destino.
18. **Socket pasivo** solo acepta conexiones (accept). Los datos van al socket activo.
19. **IPv4 no elige camino** (eso es el protocolo de ruteo). No envía ACKs.
20. **RIPv2 en red de un solo segmento** no tiene sentido.

---

## Preguntas de repaso

> [!tip] Cómo usar
> Leer la pregunta, intentar responder y expandir el bloque para ver la respuesta.

### Preguntas: Modelo de capas

**V/F — "Si una capa OSI es orientada a conexión, la superior también lo será."**

> [!success]- Respuesta
> **Falso.** Capas independientes. Ejemplo: HTTP (stateless) sobre TCP (orientado a conexión).

**V/F — "Si todos los enlaces A→M, M→N, N→Z son confiables, entonces la red A-Z también lo será."**

> [!success]- Respuesta
> **Falso.** Enlace confiable = sin errores en ese tramo. La confiabilidad end-to-end la provee la **capa de transporte** (TCP).

**¿Qué protocolo garantiza mínimo delay? (UDP / TCP / Ninguno / SCTP / IP)**

> [!success]- Respuesta
> **Ninguno.** Ningún protocolo de la pila TCP/IP garantiza latencia mínima.

**¿A qué se parece recibir una carta sin validar si llegó bien? (UDP / TCP / Ninguno)**

> [!success]- Respuesta
> **UDP.** Sin ACK, sin garantías.

### Preguntas: HTTP y cache

**¿Cómo se mantiene sesión sin estado en HTTP?**

> [!success]- Respuesta
> Mediante **cookies**. El servidor emite cookie al autenticar; el cliente la adjunta en cada request.

**V/F: "200 OK → se cachea en cliente y proxy."**

> [!success]- Respuesta
> **Falso.** Si fue **POST**, no es cacheable. También depende de headers Cache-Control.

**V/F: "Única forma de no acceder al servidor es que el proxy tenga la copia."**

> [!success]- Respuesta
> **Falso.** El **browser** también puede tener el recurso cacheado.

**IP directa en URL: ¿Siempre/A veces/Nunca funciona?**

> [!success]- Respuesta
> **A veces.** El header `Host` se envía con la IP → puede romper virtual hosting (el servidor no sabe qué sitio servir) y HTTPS (certificado es para el nombre, no la IP).

**nginx y X-Forwarded-For:**

> [!success]- Respuesta
> nginx agrega `proxy_set_header X-Forwarded-For $remote_addr;` para pasar la IP real del cliente al backend.

### Preguntas: DNS y mail

**El cliente de mail solo pide cuenta y contraseña. ¿Cómo sabe el servidor SMTP?**

> [!success]- Respuesta
> Por el dominio luego del **`@`** en la dirección de correo. El MUA hace consulta DNS de tipo **MX** al dominio del destinatario → obtiene el hostname del servidor de correo.

**V/F — "SMTP usa TCP → garantiza que el mail será recibido por el destinatario final."**

> [!success]- Respuesta
> **Falso.** TCP solo garantiza entrega al **MTA saliente** (servidor SMTP propio). No garantiza que el servidor del destinatario lo acepte ni que el destinatario exista.

**¿Por qué usar HTTPS en lugar de DNS sobre UDP para resolver nombres?**

> [!success]- Respuesta
> Por **seguridad**. DNS sobre UDP es vulnerable a spoofing y MITM. HTTPS (DoH) cifra y autentica → protege confidencialidad e integridad.

### Preguntas: Transporte

**V/F — "En TCP el socket pasivo escucha en un puerto, pero luego cada socket activo escuchará en un puerto distinto."**

> [!success]- Respuesta
> **Falso.** Los sockets activos no escuchan, y del lado del servidor **comparten el puerto** del pasivo. Se distinguen por la 4-tupla (IP y puerto de origen, IP y puerto de destino). El puerto que cambia es el efímero del cliente.

**V/F: "Socket pasivo TCP solo acepta conexiones, no recibe datos."**

> [!success]- Respuesta
> **Verdadero.** Solo acepta (accept()). Los datos van al socket activo generado.

**Si TCP no recibe ACK en tiempo determinado:**

> [!success]- Respuesta
> **Retransmite el paquete.**

**V/F: "send() en socket TCP bloquea porque espera los ACKs."**

> [!success]- Respuesta
> **Falso.** `send()` SÍ puede bloquear, pero NO por los ACKs. Bloquea cuando el **buffer de salida del kernel** no tiene espacio libre. Los ACKs se procesan de forma asíncrona.

**UDP: si la respuesta no entra en un datagrama, ¿qué hace UDP?**

> [!success]- Respuesta
> **UDP no ofrece ningún servicio.** Es responsabilidad de la **aplicación** dividir y gestionar múltiples datagramas.

**V/F: "Control de congestión evita que el otro extremo se sature."**

> [!success]- Respuesta
> **Falso.** Eso es **control de flujo**. Congestión evita que la **red** (routers) se sature.

**Ventana TCP de 16 bits (64 KB). ¿Aceptable hoy? ¿Qué se hizo?**

> [!success]- Respuesta
> **No es aceptable** para redes modernas. Se agregó la **opción TCP** `Window Scale` (RFC 7323) en el campo OPTIONS del header: valor real = Window × 2^scale. Permite hasta ~1 GB. No se agregó campo nuevo al header; se usó el mecanismo de opciones existente.

### Preguntas: IP, ICMP y ruteo

**IPs no asignables en 10.15.0.0/16:**

> [!success]- Respuesta
> **No asignables: 10.17.5.5** (no pertenece), **10.15.0.0** (dirección de red), **10.15.255.255** (broadcast). Las demás (10.15.0.255 y 10.15.255.0) sí son asignables porque la red es /16 y sus bits de host no son todos 0 ni todos 1.

**¿Cuáles son subredes válidas de 10.15.0.0/16?**

> [!success]- Respuesta
> **Válidas: 10.15.255.0/24, 10.15.0.0/24, 10.15.15.0/24.**
> Inválidas: `10.17.1.0/24` (no pertenece a 10.15.x.x), `10.15.1.0/16` (máscara = madre, no es subred).

**Entradas incorrectas en tabla de ruteo:**

> [!success]- Respuesta
> **10.0.0.128/24** (`10.0.0.128 AND 255.255.255.0 = 10.0.0.0 ≠ 10.0.0.128`) y **192.168.0.1/24** (`... = 192.168.0.0 ≠ 192.168.0.1`).

**Subnetting /24 para 3 empresas de 80 hosts:**

> [!success]- Respuesta
> **No es posible.** Para 80 hosts se necesitan 2^7=128 → /25. Pero /25 solo da 2 subredes en un /24. Con /26 (62 útiles) tampoco alcanza.

**Tabla de ruteo completa del host D:**

> [!success]- Respuesta
> (IP 192.168.3.2, GW 192.168.3.1, VPN 10.3.0.0/24 por vpn0)
>
> | Red | Máscara | Interface | Gateway |
> |---|---|---|---|
> | 127.0.0.0 | 255.0.0.0 | lo | — |
> | 0.0.0.0 | 0.0.0.0 | eth0 | 192.168.3.1 |
> | 192.168.3.2 | 255.255.255.255 | lo | — |
> | 192.168.3.0 | 255.255.255.0 | eth0 | — |
> | 10.3.0.0 | 255.255.255.0 | vpn0 | — |

**Objetivo de un protocolo de routing:**

> [!success]- Respuesta
> **Juntar información para que los routers puedan construir sus tablas de forwarding.** (No es forwardear paquetes — eso hace el router con la tabla ya construida.)

**V/F: "Empresa con única red de 50 hosts + RIPv2 está bien."**

> [!success]- Respuesta
> **Falso.** RIPv2 es para intercambiar información de ruteo entre múltiples redes/subredes. Con una sola red no hay nada que rutear entre redes.

**Características verdaderas de IPv4:**

> [!success]- Respuesta
> **No confiable** y **Sin reconocimiento (sin ACKs)**.
> IPv4 NO elige el mejor camino (eso es el protocolo de ruteo). Sus datos NO corresponden a la capa de transporte.

**Tres ventajas de IPv6 sobre IPv4:**

> [!success]- Respuesta
> 1. **Mayor cantidad de direcciones** (128 bits → 3.4×10³⁸).
> 2. **Header de tamaño fijo** (40 bytes) → routers más rápidos.
> 3. **MAC embebida en la dirección** (EUI-64) → autoconfiguración, sin necesidad de ARP.

**V/F — "IPv6 extremo-a-extremo requiere que todos los routers intermedios soporten IPv6."**

> [!success]- Respuesta
> **Falso.** Se puede usar **tunneling 6in4**: IPv6 encapsulado en IPv4 en los tramos sin soporte.

**¿Por qué los hosts ignoran ICMP Redirect por defecto?**

> [!success]- Respuesta
> **Por seguridad, para evitar spoofing.** Un atacante podría enviar ICMP Redirects falsos para redirigir tráfico por un gateway malicioso (MITM). También puede indicar un gateway inexistente.

**Traceroute ICMP, *** en algunas líneas. ¿El router no responde ICMP Echo Request?**

> [!success]- Respuesta
> **Falso.** Los routers no responden ICMP Echo Request (eso solo lo hace el host destino). Traceroute envía paquetes con TTL incremental; cuando TTL=0, el router **puede** enviar ICMP Time Exceeded. El `***` indica que ese router **no envió** la notificación de TTL exceeded.

**V/F: "Router puede mandar ICMP al droppear."**

> [!success]- Respuesta
> **Verdadero.** Puede enviar ICMP Destination Unreachable u otros mensajes al remitente.

### Preguntas: NAT

**SNAT puede cambiar (en paquete originado en mi host):**

> [!success]- Respuesta
> **El puerto de origen y la IP de origen.** SNAT = Source NAT.

**V/F — "Red privada con 4 hosts y router NAT → a lo sumo 4 entradas en tabla NAT."**

> [!success]- Respuesta
> **Falso.** La tabla NAT almacena **conexiones activas**, no hosts. Un solo host puede tener muchas conexiones simultáneas.

**ISP con 256 IPs y 500 casas:**

> [!success]- Respuesta
> **Sí puede dar servicio usando NAT.** Múltiples casas comparten IPs públicas.

### Preguntas: Enlace y ARP

**Función principal de la capa de enlace:**

> [!success]- Respuesta
> **Transportar paquetes entre hosts adyacentes.** (No "hosts finales", no "routers adyacentes".)

**Propósito del control de flujo en capa de enlace:**

> [!success]- Respuesta
> **Regular la velocidad de transmisión entre nodos adyacentes** para que no se pierdan tramas.

**¿Para qué sirven las MACs?**

> [!success]- Respuesta
> **Identificar dispositivos en una red local.** Operan en capa de enlace, solo dentro del mismo segmento.

**Casos en que un host hace petición ARP (marcar correctos):**
- b) Envía paquete a host en su segmento, no conoce su MAC
- c) Envía paquete a otro segmento, no conoce MAC del host destino
- e) Envía paquete a otro segmento, no conoce MAC del gateway

> [!success]- Respuesta
> **Correctas: b y e.**
> - b: destino en mismo segmento → ARP al host.
> - e: destino en otro segmento → ARP al **gateway** (no al host destino).
> - c es trampa: para otro segmento se necesita la MAC del gateway, no la del destino.

**V/F: "La única forma dinámica de actualizar la tabla ARP es recibir respuesta a un ARP request propio."**

> [!success]- Respuesta
> **Falso.** Los hosts también pueden aprender la MAC del **solicitante** cuando reciben un ARP request. Es una optimización configurable.

**Manipulación ARP para asociar IPs legítimas con MACs maliciosas:**

> [!success]- Respuesta
> **Ataque de suplantación de identidad (ARP Spoofing)**. Permite MITM en la red local.

**V/F: "Modo promiscuo captura TODO el tráfico en red cableada."**

> [!success]- Respuesta
> **Falso.** Solo con **hub**. Con switch, el unicast va solo al puerto destino.

**V/F: "TTL existe por switches en ciclo."**

> [!success]- Respuesta
> **Falso.** Switches no procesan IP. TTL evita loops entre **routers**.

**V/F: "Switch es 100% seguro para unicast."**

> [!success]- Respuesta
> **Falso.** ARP Spoofing sigue siendo posible. Se requieren medidas adicionales.

**V/F — "Si el cable Ethernet supera la longitud máxima, ese host no podrá comunicarse."**

> [!success]- Respuesta
> **Falso.** Superar el máximo no garantiza funcionamiento correcto pero tampoco garantiza fallo total.

### Preguntas: SSH, túneles y TLS

**V/F — "TLS se diferencia de SSL en que la conexión se inicia por el puerto estándar sin seguridad y luego se negocia TLS sobre la misma conexión."**

> [!success]- Respuesta
> **Verdadero.** TLS usa STARTTLS. SSL legacy usaba puerto dedicado desde el inicio.

**Ejemplo de uso de túnel SSH remoto:**

> [!success]- Respuesta
> BD PostgreSQL en mi PC (detrás de NAT). Un colega en pampero necesita acceder:
> ```bash
> ssh -R 1234:localhost:5432 usuario@pampero.itba.edu.ar
> ```
> Crea socket pasivo en pampero:1234. El colega se conecta a `localhost:1234` en pampero y llega a mi BD. Mi PC inicia la conexión SSH (sortea NAT, no necesita IP pública).

**V/F: "Con acceso SSH a pampero, ¿puedo acceder al SMTP interno?"**

> [!success]- Respuesta
> **Verdadero.** Con `ssh -L localport:smtp.interno:25 user@pampero`.

**V/F: "Si puedo con túnel remoto, también con local."**

> [!success]- Respuesta
> **Falso.** Propósitos opuestos. Remoto sortea NAT. Local requiere acceso directo al servicio.

**Alumno con proxy HTTP corporativo que filtra sitios. ¿Puede saltarlo?**

> [!success]- Respuesta
> **Sí**, con **túnel dinámico SSH** (`ssh -D`). El tráfico se encapsula en el túnel hacia un servidor externo. El proxy ve solo una conexión SSH cifrada y no puede inspeccionar ni filtrar el contenido.

**VPN con túnel dinámico: ¿cambia tabla de ruteo?**

> [!success]- Respuesta
> **No.** Túnel dinámico no modifica la tabla de ruteo.

**Tomcat en Docker dejó de funcionar el túnel SSH para enviar mails. ¿Por qué? ¿Cómo solucionarlo?**

> [!success]- Respuesta
> **Por qué:** cada contenedor Docker tiene su propia red. El socket del túnel SSH quedó en `localhost` del **host**, no accesible desde dentro del contenedor.
>
> **Solución:** hacer que el túnel escuche en `0.0.0.0` (no en `127.0.0.1`):
> ```bash
> ssh -L 0.0.0.0:9999:smtp.server.com:25 user@pampero
> ```
> Luego en la config de la app apuntar a la IP del host en la red Docker (ej: `172.17.0.1:9999`).

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Protos)**

- [1. Protos - introducción](1.%20Protos%20-%20introducción.md) — unidad 1
- [2. Protos - HTTP](2.%20Protos%20-%20HTTP.md) — unidad 2
- [3. Protos - DNS](3.%20Protos%20-%20DNS.md) — unidad 3
- [4. Protos - MAIL](4.%20Protos%20-%20MAIL.md) — unidad 4
- [5. Protos - Transporte](5.%20Protos%20-%20Transporte.md) — unidad 5
- [6. Protos - Red](6.%20Protos%20-%20Red.md) — unidad 6
- [7. Protos - Routing](7.%20Protos%20-%20Routing.md) — unidad 7
- [8. Protos - Enlace](8.%20Protos%20-%20Enlace.md) — unidad 8
- [9. Protos - SSH](9.%20Protos%20-%20SSH.md) — unidad 9
- [10. Protos - Sockets](10.%20Protos%20-%20Sockets.md) — unidad 10
- [Ejercicios de las guías claves para el parcial](Ejercicios%20de%20las%20guías%20claves%20para%20el%20parcial.md) — ejercicios clave de cada guía
- [Protos - Cheatsheet de comandos](Protos%20-%20Cheatsheet%20de%20comandos.md) — los comandos de cada tema
- [Protos - Práctica de laboratorio resuelta](Protos%20-%20Práctica%20de%20laboratorio%20resuelta.md) — ejercicios de configuración resueltos

<!-- notas-relacionadas:fin -->
