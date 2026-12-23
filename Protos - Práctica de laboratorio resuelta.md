---
categories:
  - "[[ITBA.base|ITBA]]"
Tags:
  - practica
Materia: "[[protos.base|protos]]"
temas:
  - Práctica resuelta
  - DHCP
  - BIND9
  - nginx
  - SOCKS5
  - SMTP y MIME
  - nmap
  - Túneles SSH
---
# Protos - Práctica de laboratorio resuelta

[Protos](Categories/protos.base)

Ejercicios de configuración resueltos, agrupados por tema. Los comandos sueltos están en [Cheatsheet de comandos](Protos%20-%20Cheatsheet%20de%20comandos.md), y los ejercicios elegidos de cada guía en [Ejercicios de las guías claves para el parcial](Ejercicios%20de%20las%20guías%20claves%20para%20el%20parcial.md).

## DHCP

### Reserva por MAC

Configurar DHCP en `192.168.100.0/24`: impresora `08:00:27:AE:C8:6A` → siempre `192.168.100.8`; DNS Google; rango `.10`–`.200`.

> [!success]- Solución
> ```
> ddns-update-style none;
>
> subnet 192.168.100.0 netmask 255.255.255.0 {
>     range 192.168.100.10 192.168.100.200;
>     option domain-name-servers 8.8.8.8, 8.8.4.4;
>     option routers 192.168.100.1;
> }
>
> host impresora-critica {
>     hardware ethernet 08:00:27:AE:C8:6A;
>     fixed-address 192.168.100.8;
> }
> ```
> Verificar: `sudo nmap --script broadcast-dhcp-discover --script-args "broadcast-dhcp-discover.mac=AA:BB:CC:DD:EE:FF"`

## DNS con BIND9

### Reparar una zona

Zona `it.itba.edu.ar` con errores en `/etc/bind/db.it.itba.edu.ar`.

Errores en el archivo original:
```dns
@   IN SOA ns1.it.itba.edu.ar. admin@it.itba.edu.ar. (...)
ns1.it.itba.edu.ar      IN A 192.168.70.1    ← sin punto final
www     IN A pampero                           ← A no acepta nombre
```

> [!success]- Correcciones
> ```dns
> $TTL 604800
> @   IN SOA ns1.it.itba.edu.ar. admin.it.itba.edu.ar. (
>     2025060501  ; Serial INCREMENTADO
>     60          ; Refresh reducido para propagación rápida
>     30          ; Retry
>     2419200     ; Expire
>     604800 )
>
> @           IN NS  ns1.it.itba.edu.ar.
> @           IN MX 10 mail.it.itba.edu.ar.
>
> ns1.it.itba.edu.ar.  IN A 192.168.70.1   ; punto final agregado
> pampero              IN A 192.168.70.10
> mail                 IN A 192.168.70.10
>
> www    IN CNAME pampero                  ; era "A pampero" → CNAME
> correo IN CNAME pampero
> ```
> **Errores corregidos:** RNAME `.` en lugar de `@`; FQDN con punto final; `A pampero` → `CNAME pampero`; serial incrementado; Refresh reducido.

### Crear una zona

A → IP de `foo.leak.com.ar` (TTL 1h); `www` CNAME raíz (TTL 2 semanas); mismos MX que `proto.leak.com.ar` (TTL 1 semana); responsable `demiloo@leak.com.ar`.

> [!success]- Solución
> ```dns
> $TTL 7d
> $ORIGIN demiloo.com.ar.
>
> @   IN SOA ns.demiloo.com.ar. demiloo.leak.com.ar. (
>     1   7d  1d  14d  1m )
>
> @       IN NS   ns.demiloo.com.ar.
> ns      IN A    1.2.3.4
>
> @   3600    IN A     <IP de foo.leak.com.ar>
> www 14d     IN CNAME demiloo.com.ar.
>
> @   7d      IN MX 20 smtp20.proto.leak.com.ar.
> @   7d      IN MX 30 smtp30.proto.leak.com.ar.
> ```

## nginx

### Reverse proxy que conserva un header

`http://foo.example.org/` → sirve contenido de `http://protos.sebikul.com/`, conservando `X-Mi-Header`.

> [!success]- Solución
> ```nginx
> server {
>     listen 80;
>     server_name foo.example.org;
>     location / {
>         proxy_pass http://protos.sebikul.com/;
>         proxy_set_header Host protos.sebikul.com;
>         proxy_set_header X-Mi-Header $http_x_mi_header;
>     }
> }
> ```
> Verificar: `curl -i -H "X-Mi-Header: test" http://foo.example.org`

### Reverse proxy HTTPS

`parcial.protos.foo` corre HTTP. Exponer en `https://seguro.protos.foo` sin modificar la URL.

> [!success]- Solución
> ```bash
> mkcert -install
> mkcert seguro.protos.foo
> ```
> ```nginx
> server {
>     listen 443 ssl;
>     server_name seguro.protos.foo;
>     ssl_certificate /tmp/seguro.protos.foo.pem;
>     ssl_certificate_key /tmp/seguro.protos.foo-key.pem;
>     location / {
>         proxy_pass http://parcial.protos.foo/;
>         proxy_set_header Host parcial.protos.foo;
>     }
> }
> ```
> Verificar: `curl https://seguro.protos.foo`

## HTTP a través de un proxy

### curl por SOCKS5

Obtener `text/plain` en español de `http://ejercicio2.sebikul.com:8080/foo/` vía `socks5h://proxy.sebikul.com:1080`.

> [!success]- Solución
> ver si hay un Authorization. de ser asi es necesario hacer -u con la Password
> puede ser necesario descifrar con base64
> ```bash
> curl -x socks5h://proxy.sebikul.com:1080 \
>      -H "Accept: text/plain" \
>      -H "Accept-Language: es" \
>      http://ejercicio2.sebikul.com:8080/foo/
> ```

## Mail

### Enviar un mail MIME en base64

Enviar mail con subject `¡Buenos días!`, body `¡Hola mundo!`, header `X-Mi-Header: valor`, legible por cualquier MUA.

> [!success]- Solución
> ```bash
> nc -C mail.sebikul.com 25
> HELO mihost
> MAIL FROM: <legajo@itba.edu.ar>
> RCPT TO: <40123@mail.sebikul.com>
> DATA
> MIME-Version: 1.0
> Subject: =?UTF-8?B?wqFCdWVub3MgZMOtYXMh?=
> From: Nombre Apellido <legajo@itba.edu.ar>
> To: 40123 <40123@mail.sebikul.com>
> X-Mi-Header: valor
> Content-Type: text/plain; charset="UTF-8"
> Content-Transfer-Encoding: base64
>
> wqFIb2xhIG11bmRvIQ==
>
> .
> QUIT
> ```
> Codificar: `echo -n "¡Hola mundo!" | base64` → `wqFIb2xhIG11bmRvIQ==`

## Descubrir hosts

### Host en una red remota

Gateway `192.168.50.250` para `10.0.0.0/24`. Descubrir servidor, ver servicios, acceder por HTTP, mostrar routers.

> [!success]- Solución
> ```bash
> sudo ip route add 10.0.0.0/24 via 192.168.50.250
> nmap -sS -Pn 10.0.0.0/24          # descubrir hosts/puertos
> nmap -sV -Pn 10.0.0.1              # ver servicios del host encontrado
> curl http://10.0.0.1/
> traceroute 10.0.0.1
> ```

### Servicio detrás de un gateway

Gateway `192.168.1.3` para `10.0.0.0/24`. Descubrir host y acceder por HTTP.

> [!success]- Solución
> ```bash
> sudo ip route add 10.0.0.0/24 via 192.168.1.3
> nmap -sS -Pn -sV 10.0.0.1
> curl http://10.0.0.1/
> traceroute 10.0.0.1
> ```

## SSH y túneles

### Seguir un archivo remoto

Seguir `/tmp/pdc` de pampero con `tail -f archivo.log` local.

> [!success]- Solución
> ```bash
> # En pampero (terminal 1):
> tail -f /tmp/pdc | nc -l localhost 12345
>
> # Local (terminal 2): crear túnel
> ssh -L 12345:localhost:12345 bpessagno@pampero.itba.edu.ar
>
> # Local (terminal 3): leer
> nc localhost 12345 > archivo.log &
> tail -f archivo.log
> ```

### Entrar con una llave privada protegida

Obtener shell del usuario `pdc` en `parcial.leak.com.ar:2222`. La llave privada está en `http://parcial.leak.com.ar/llave.pem` y su passphrase es la MAC de `en3` de `pampero.itba.edu.ar` (formato `XX:XX:XX:XX:XX:XX`, 17 caracteres).

> [!success]- Solución
> ```bash
> # Paso 1: obtener la passphrase (MAC de en3 de pampero)
> ssh tu_usuario@pampero.itba.edu.ar
> ifconfig
> # Buscar la línea: ether XX:XX:XX:XX:XX:XX
> # Esa MAC es la passphrase
>
> # Paso 2: descargar la llave privada
> wget http://parcial.leak.com.ar/llave.pem
> chmod 600 llave.pem    # obligatorio — SSH rechaza llaves con permisos abiertos
>
> # Paso 3: conectarse
> ssh -i llave.pem -p 2222 pdc@parcial.leak.com.ar
> # Enter passphrase for key 'llave.pem': XX:XX:XX:XX:XX:XX
>
> # Paso 4: ejecutar comando en el shell remoto
> date
> ```
> **Nota:** Si no tenés acceso SSH a pampero, podés obtener la MAC desde la misma red L2 con `ping pampero.itba.edu.ar && arp -n pampero.itba.edu.ar`. **No** hacer ARP al gateway — eso daría la MAC del router, no la de pampero.

### Dar internet a un host sin NAT

`parcial.leak.com.ar` tiene IP privada y su gateway no hace NAT. Desde el shell del ejercicio anterior, hacer que `curl` pueda acceder a cualquier sitio de internet.

> [!success]- Solución
> Usar **`-R <puerto>` sin destino** al conectarse: crea un SOCKS5 dinámico en el lado remoto que sale por nuestra máquina.
>
> ```bash
> # Desde nuestra máquina: conectarse con túnel dinámico remoto
> ssh -i llave.pem -p 2222 -R 1080 pdc@parcial.leak.com.ar
>
> # Dentro del shell de parcial.leak.com.ar:
> # Opción A: pasar el proxy en cada curl 
> curl -x socks5h://localhost:1080 http://api.ipify.org 
> curl -x socks5h://localhost:1080 https://campus.itba.edu.ar/ 
> # Opción B: exportar la variable y usar curl normalmente 
> export http_proxy=socks5h://localhost:1080 
> export https_proxy=socks5h://localhost:1080
>
> # 2. Ya se puede usar curl normalmente
> curl http://api.ipify.org
> curl https://campus.itba.edu.ar/
> ```
>
> | Flag | SOCKS5 escucha en | Útil para |
> |---|---|---|
> | `-D 1080` | nuestra máquina | nosotros navegamos por el remoto |
> | `-R 1080` (sin destino) | **servidor remoto** | el remoto sale a internet por nosotros ← este |
>
> **`socks5h://` y no `socks5://`** — la `h` hace que la resolución DNS ocurra en nuestra máquina. Sin ella, parcial intentaría resolver los nombres localmente y fallaría.

---

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Protos)**

- [Protos - Cheatsheet de comandos](Protos%20-%20Cheatsheet%20de%20comandos.md) — los comandos por herramienta
- [Ejercicios de las guías claves para el parcial](Ejercicios%20de%20las%20guías%20claves%20para%20el%20parcial.md) — ejercicios clave de las guías
- [BIND - Configuracion de Zonas DNS](BIND%20-%20Configuracion%20de%20Zonas%20DNS.md) — cómo se arma una zona
- [SSH Practica](SSH%20Practica.md) — túneles paso a paso
- [Mail Practica](Mail%20Practica.md) — SMTP a mano
- [HTTP Practica](HTTP%20Practica.md) — laboratorio de nginx

<!-- notas-relacionadas:fin -->
