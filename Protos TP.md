---
temas:
  - TP
  - SOCKS5
  - Sockets no bloqueantes
  - select, poll y epoll
  - Half-close
  - Concurrencia sin fork
Created: 2026-06-0419:09
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Materia: "[[protos.base|protos]]"
---
# Protos TP

esta el echo y el echo iterativo
el echo iterativo no tiene una cola sino un array de clientes y acepta muchos clientes a la vez

se puede migrar el repo a EPOLL:
select -> epoll

cerrr files descriptors tambien cierra buffers

## strace
imprime todas las llamadas del sistema

>[!tip]
>recomendado para el debuggear, ayuda mucho y se va a usar para corregir

implementar el codigo entre que se despierta un pselect y se vuelve a dormir

lo podemos cambiar a epoll

ver parches en el campus

cada parche es un commit

correr secuencialmente


```shell
git am ../parche00n.patch
```

el parche 2 lo vamos a tenes que aplicar nosotros

el resto se pueden apliclar sin problemas

## Auth
selection kit
una estructure en el `selector.h`
qie guarda un 
fd_selector
fd
data -> aca podemos guardar el estado del socket (autenticado, desconocido, etc)


# Recomendación sobre como hacer el TP

1.  aplicar parches
2. primera implementación nada sobre sock5
3. echo server usando el codigo dado nada mas con las abstracciones dadas
4. ***echo servidor funcionando bien 👍***
5. agregar en el handle de lectura el parceo de protocolo socks
6. aplicar auth
7. conectarse con el origen
8. protocolo/servidor de monitoreo (otro servidor sobre el mismo selector)

>[!tip]
>despues de implementar el echo bien ya luego se puede paralelizar las tareas

se puede implementar socks sin implementacion y despues si
resolucion de DNS bloqueante y despues bloqueante

---

# Teoría aplicada: proxy SOCKS5 concurrente

Lo que hay que entender para explicar un proxy SOCKS5 con un único hilo y `select`.

## Fundamentos

### Sockets y Socket API

**¿Qué diferencia hay entre un socket pasivo y uno activo?**
El pasivo es el del servidor tras `listen`: no transfiere datos, sólo espera
conexiones y por eso puede compartir puerto. `accept` devuelve un socket **activo**
nuevo por cada conexión establecida, que es el que hace `send`/`recv`.

**Repasá la secuencia de llamadas de un servidor TCP y qué hace cada una.**
`socket` (reservar recurso) → `bind` (publicar IP:puerto, "modo avión") →
`listen` (activar, definir backlog) → `accept` (aceptar, obtener el peer, tipo
caller ID) → `recv`/`send` → `close`. En el cliente: `socket` → `connect` → I/O.

**¿Qué es `INADDR_ANY` / `AF_INET` vs `AF_INET6`?**
`INADDR_ANY` (`0.0.0.0`) en un socket pasivo acepta conexiones por **cualquier
interfaz**. `AF_INET`/`AF_INET6` seleccionan la familia (IPv4/IPv6); `AF_UNSPEC`
deja que la resolución decida. Cuidado con confundir `type` (SOCK_STREAM/DGRAM)
con `protocol`.

**¿Por qué un socket es como un file descriptor?**
El SO guarda los fd como vector de punteros a estructuras; el socket agrega una
abstracción de red sobre esa misma tabla. Por eso `read`/`write`/`close` y el
agotamiento de fds (EMFILE) aplican igual a sockets.

### Multiplexación: select / poll / epoll

**¿Por qué un servidor concurrente sin fork? ¿Qué gana la multiplexación?**
`fork` por cliente es demasiado pesado. Un solo hilo con `select` multiplexa
listeners, clientes y orígenes, y evita que un peer lento hambree a los demás
(combinado con I/O no bloqueante).

**¿Qué diferencia hay entre select, poll y epoll?**
`select` usa `fd_set` acotado por **FD_SETSIZE** (típico 1024) y reescanea todo en
cada vuelta. `poll` usa un array de `pollfd` sin ese tope fijo. `epoll` (Linux)
escala mejor: registrás fds una vez y el kernel te devuelve sólo los listos;
`epoll_data` es una unión donde guardás el fd o un puntero a tu estructura.

**¿Qué significan POLLIN / POLLOUT / POLLHUP?**
`POLLIN`: hay datos para leer. `POLLOUT`: se puede escribir sin bloquear.
`POLLHUP`: el otro extremo colgó (fin de conexión). `POLLERR`/`POLLNVAL`: error o
fd inválido.

**Límite:** `select` no escala sin techo. El techo lo pone
FD_SETSIZE; por eso el proyecto **presupuesta** conexiones y contempla migrar a
epoll.

### I/O no bloqueante

**¿Qué hace `O_NONBLOCK` y por qué es imprescindible acá?**
Cambia el comportamiento de `read`/`write`/`accept`/`connect`: en vez de bloquear,
retornan de inmediato. Es lo que permite que el event loop nunca se detenga por un
solo peer. No avisa por sí mismo que un fd está listo: para eso está `select`.

**Si `recv` devuelve -1, ¿la conexión se cerró?**
No necesariamente. `EAGAIN`/`EWOULDBLOCK` = no había datos ahora (normal en no
bloqueante); `EINTR` = interrumpido por señal, se reintenta. Sólo `recv` == 0 es
EOF ordenado del peer.

**¿Qué es `SO_LINGER`?**
Si está activo, `close`/`shutdown` no retorna hasta enviar toda la data encolada o
agotar el timeout; si no, cierra en background. Relacionado con la decisión de
drenar buffers antes de cerrar.

### Transporte y TCP

**¿Qué garantiza "confiable" en TCP? ¿Significa que siempre llega?**
No. Confiable = **sabés el estado**: llegó / no llegó / falló, con ACKs y
retransmisión, e informa al nivel superior si no pudo. Orientado a conexión =
handshake antes de datos.

**¿Por qué el relay es full-duplex y qué es half-close?**
TCP permite cerrar una sola dirección: un cliente puede terminar su request
(`shutdown(SHUT_WR)`) y seguir esperando la respuesta. Por eso el proxy **no**
cierra todo al primer EOF; drena lo pendiente de esa dirección y hace shutdown del
peer. El túnel termina cuando **ambas** direcciones cerraron y los buffers están
vacíos.

**¿`shutdown` o `close`? ¿Cuál y por qué?**
`shutdown(SHUT_WR)` cierra sólo la escritura tras drenar, dejando leer todavía;
`close` liberaría ambas direcciones y truncaría datos válidos de request/response.

**¿Qué es Nagle y cuándo conviene TCP_NODELAY?**
Nagle agrupa escrituras chicas para reducir segmentos. `TCP_NODELAY` lo desactiva
para bajar latencia en mensajes pequeños (handshake/relay), a costa de más
paquetes. Es una **hipótesis según el patrón**, no una mejora universal, y hay que
medirla.

### DNS y resolución de nombres

**¿Cómo se resuelve un FQDN a IP y por qué no en el selector?**
`getaddrinfo` (más completo que gethostbyname) consulta `/etc/hosts` y/o el
servidor DNS y devuelve una **lista** `addrinfo`. Es **bloqueante**, así que corre
en un hilo aparte: el worker sólo resuelve y despierta al selector; todo el I/O de
sockets queda en el hilo principal. La consigna sólo permite threads para
`getaddrinfo`.

**¿Por qué se recorre toda la lista addrinfo?**
Un FQDN puede resolver a varios destinos (IPv4/IPv6). Se prueba `connect` con cada
candidato hasta conectar o agotar la lista (retry), como pide la consigna.

**¿Existe alternativa a un pool de threads para DNS?**
`getaddrinfo_a` es la versión asincrónica. Se optó por un pool acotado propio
porque da control explícito sobre concurrencia y memoria.

### SOCKS5 (RFC 1928 / RFC 1929)

**Describí el handshake SOCKS5 completo.**
1) Greeting: cliente manda versión + métodos de auth; servidor elige uno.
2) Auth user/pass (RFC 1929) si se negoció. 3) Request: `VER CMD RSV ATYP DST.ADDR
DST.PORT` (acá CMD = CONNECT). 4) Reply: `VER REP RSV ATYP BND.ADDR BND.PORT`.

**¿Qué es `ATYP` y qué valores maneja el proxy?**
Tipo de dirección del destino: IPv4 literal, IPv6 literal o FQDN. Literales evitan
`getaddrinfo`; FQDN usa el pool DNS.

**¿Qué representa `BND.ADDR`/`BND.PORT` en un CONNECT?**
La dirección **local** que el proxy usó hacia el destino (la que eligió el kernel),
**no** la pedida por el cliente. Se obtiene con `getsockname` sobre el socket
origen ya conectado.

**¿Cómo se traducen los errores a códigos REP?**
`ECONNREFUSED`→connection refused; `ENETUNREACH`→network unreachable;
`EHOSTUNREACH`→host unreachable; `ETIMEDOUT`/timeout de connect→TTL expired (según
la política implementada); no mapeables→general failure.

### Diseño de protocolos y servidor de administración

**¿Qué hay que definir a nivel de aplicación en un protocolo?**
Tipos de mensaje, sintaxis, semántica y **reacción frente a errores**. En un
protocolo de texto se suma el framing (cómo se delimita cada mensaje/respuesta).

**¿Por qué el protocolo de administración va en otro socket?**
La consigna pide un protocolo **separado**. El cliente de administración puede ser
bloqueante, pero el servidor sigue siendo multiplexado en el mismo selector (otro
listener sobre el mismo event loop).

## Decisiones de implementación

**¿Cómo manejás el connect al origen sin bloquear?**
`connect` no bloqueante: se parquea el fd, se espera writable en el selector y se
consulta el resultado; si falla, se prueba el siguiente `addrinfo` (retry) antes de
devolver error.

**¿Por qué guardás intereses de I/O por lado (cliente/origen)?**
El backpressure es **direccional**: sólo leo del cliente si hay espacio en el
buffer cliente→origen, y sólo escribo al cliente si hay bytes origen→cliente.
Discriminar el fd evita interpretar un write-ready del cliente como fin del connect
del origen.

**Explicá el reaper: ¿qué hace y por qué O(n)?**
Lista intrusiva doble de conexiones + `last_activity`; el loop principal barre una
vez por segundo (throttle) y cierra handshakes ociosos (timeout inicial 60 s). Para
cientos de conexiones, un barrido O(n) es más simple y predecible que un timer por
fd.

**¿Por qué refcount y ownership del resultado DNS?**
Cliente, origen y job DNS sobreviven tiempos distintos compartiendo el mismo
estado. Sólo se libera cuando **no quedan referencias**. Cancelar lógicamente **no**
autoriza a liberar memoria que el worker todavía usa.

**¿Por qué `CLOCK_MONOTONIC` y no `time(NULL)`?**
El timeout es una **duración**, no una fecha. `CLOCK_REALTIME` puede saltar por NTP
o ajuste manual: adelantar cosecharía conexiones sanas; atrasar prolongaría
vencidas. Monotónico no retrocede.

**¿Por qué validás dominios con NUL embebido?**
Un NUL haría que `getaddrinfo` resuelva un prefijo distinto del nombre validado. Se
chequea por longitud binaria antes de convertir a string C.

**¿Por qué drenás `accept` en loop hasta EAGAIN?**
`select` es level-triggered y una ráfaga puede traer más de una conexión. Aceptar
una por wakeup deja llenar el backlog. Drenar procesa toda la cola disponible por
evento.

**¿Qué hacés ante EMFILE/ENFILE en `accept`?**
Desuscribo el listener (lo pauso) para no hacer busy-spin al 100 % de CPU, y lo
reactivo cuando el cierre de cualquier conexión libera un fd. Convierte una falla
transitoria en backpressure.

**¿Cuál es el peligro de un fd "stale" en el listener pausado?**
Los enteros de fd se reutilizan. Guardar `17` tras cerrar el listener no garantiza
que `17` siga siendo ese listener; por eso se limpia `accept_paused_fd` por
identidad antes de desregistrar (`socks5_forget_paused_listener`).

**Backlog / SOMAXCONN / RLIMIT_NOFILE / FD_SETSIZE: ¿son lo mismo?**
No. `backlog` (→SOMAXCONN, sugerencia acotada por el kernel) regula **conexiones
pendientes**, no activas. `RLIMIT_NOFILE` es el límite de fds del proceso (subible),
distinto de `FD_SETSIZE`, que acota `fd_set` en `select`.

**¿Por qué `max_connections` "bajó" de 1024 a 500?**
No bajó la capacidad: se **sinceró**. Cada túnel CONNECT usa **dos** fds (cliente +
origen), más listeners y reservas. Con `FD_SETSIZE` 1024: `(1024 − 24)/2 ≈ 500` es
el techo real. Antes se anunciaba el doble de lo alcanzable.

## Invariantes del servidor

- Ningún I/O de sockets debe bloquear el selector.
- Cada byte pendiente se conserva hasta enviarse o fallar (partial I/O).
- Ninguna conexión se libera mientras un fd o job DNS la referencia.
- Los timeouts miden duraciones **monotónicas**.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Protos)**

- [Diseño de protocolos](Diseño%20de%20protocolos.md) — requisitos de diseño del TP
- [spec](spec.md) — especificación del protocolo
- [10. Protos - Sockets](10.%20Protos%20-%20Sockets.md) — implementación con sockets

**Otras materias**

- **PI**  [PI - Punteros en C](PI%20-%20Punteros%20en%20C.md) — manejo de buffers en C
- **SO**  [SysCall](SysCall.md) — select/poll y llamadas al sistema del servidor

<!-- notas-relacionadas:fin -->
