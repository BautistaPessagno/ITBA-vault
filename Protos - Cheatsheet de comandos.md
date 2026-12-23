---
categories:
  - "[[ITBA.base|ITBA]]"
Tags:
  - cheatsheet
Materia: "[[protos.base|protos]]"
temas:
  - Cheatsheet
  - Comandos de red Linux
  - iptables
  - curl y netcat
  - nginx
  - BIND9 y dig
  - SMTP y POP3
  - DHCP
  - SSH y túneles
  - nmap
  - Wireshark
---
# Protos - Cheatsheet de comandos

[Protos](Categories/protos.base)

Todos los comandos y archivos de configuración de la materia, por herramienta. Para la teoría está [Resumen Protos](Resumen%20Protos.md), y para verlos aplicados, [Práctica de laboratorio resuelta](Protos%20-%20Práctica%20de%20laboratorio%20resuelta.md).

## Qué quiero hacer

| Quiero… | Comando | Sección |
|---|---|---|
| Ver o asignar una IP, agregar una ruta | `ip addr`, `ip route add … via …` | [Configuración de red Linux](#Configuración%20de%20red%20Linux) |
| Saber por dónde sale un paquete | `ip route get 8.8.8.8` | [Configuración de red Linux](#Configuración%20de%20red%20Linux) |
| Hacer de router con NAT | `sysctl net.ipv4.ip_forward=1` + `iptables -t nat … MASQUERADE` | [NAT con iptables](#NAT%20con%20iptables) |
| Exponer un servicio interno | `iptables -t nat -A PREROUTING … DNAT` | [NAT con iptables](#NAT%20con%20iptables) |
| Ver qué MAC tiene una IP | `ip neigh`, `arping` | [ARP](#ARP) |
| Hacer un pedido HTTP con headers | `curl -i -H "…" URL` | [HTTP — curl, netcat y wget](#HTTP%20—%20curl,%20netcat%20y%20wget) |
| Levantar un sitio o un reverse proxy | `nginx -t` + `systemctl reload nginx` | [nginx — Configuración](#nginx%20—%20Configuración) |
| Consultar un registro DNS | `dig @server nombre TIPO` | [DNS / BIND9](#DNS%20/%20BIND9) |
| Mandar un mail a mano | `nc -C servidor 25` | [SMTP / POP3 manual](#SMTP%20/%20POP3%20manual) |
| Dar IP automática o reservar por MAC | `dhcpd.conf` | [DHCP — dhcpd.conf](#DHCP%20—%20dhcpd.conf) |
| Entrar a una máquina o copiar archivos | `ssh`, `scp` | [SSH — Túneles y autenticación](#SSH%20—%20Túneles%20y%20autenticación) |
| Llegar a un servicio que sólo ve el servidor | `ssh -L` | [SSH — Túneles y autenticación](#SSH%20—%20Túneles%20y%20autenticación) |
| Mostrar un servicio mío en el servidor | `ssh -R` | [SSH — Túneles y autenticación](#SSH%20—%20Túneles%20y%20autenticación) |
| Navegar a través del servidor | `ssh -D` + `curl -x socks5h://…` | [SSH — Túneles y autenticación](#SSH%20—%20Túneles%20y%20autenticación) |
| Descubrir hosts, puertos y versiones | `nmap -sS -Pn`, `nmap -sV` | [nmap](#nmap) |
| Ver los saltos hasta un host | `traceroute` | [traceroute](#traceroute) |
| Abrir un socket o transferir un archivo | `nc -l`, `nc host puerto` | [Sockets con netcat](#Sockets%20con%20netcat) |
| Ver quién está escuchando en un puerto | `netstat -nltp` | [Puertos, servicios y procesos](#Puertos,%20servicios%20y%20procesos) |
| Filtrar una captura | `ip.addr == …`, `tcp.port == …` | [Wireshark — Filtros](#Wireshark%20—%20Filtros) |

---

## VirtualBox — Tipos de red

| Tipo | Descripción | Uso |
|---|---|---|
| NAT | VM sola + SNAT automático | Internet sin config |
| NAT Network | Varias VMs en LAN virtual + SNAT | VMs entre sí + Internet |
| Host-Only | LAN VMs ↔ máquina real; sin NAT | SSH desde host a VM |
| Internal Network | Solo VMs; máquina real excluida | Topología aislada |
| Bridge | VM en red física real | Acceso a red real |

> [!warning] WiFi ITBA + Bridge Adapter no funciona. Usar Host-Only o Internal.

**Clonar VM:** "Generate new MAC addresses for all network adapters".

**Modo promiscuo:** adaptador → Advanced → Promiscuous Mode: Allow All.

---

## Wireshark — Filtros

[Analizar Wireshark](Analisis%20Wireshark.md)

```
# Protocolos
ip  icmp  tcp  udp  dns  http  dhcp  smtp  arp  ssh

# Por IP
ip.src == 1.2.3.4
ip.dst == 1.2.3.4
ip.addr == 1.2.3.4

# Por puerto
tcp.port == 80
udp.port == 53
tcp.srcport == 443

# Combinaciones
dns && ip.addr == 8.8.8.8
http && ip.src == 192.168.1.10
tcp.port == 25 || tcp.port == 587
```

---

## Configuración de red Linux

```bash
# Ver interfaces
ifconfig          # activas
ifconfig -a       # incluye apagadas
ip addr           # moderno

# Asignar IP
ifconfig enp0s8 192.168.1.1/24
ip addr add 192.168.1.1/24 dev enp0s8

# IP forwarding
sysctl net.ipv4.ip_forward=1
echo 1 > /proc/sys/net/ipv4/ip_forward

# Tabla de ruteo
route -n
ip route

# Agregar rutas
ip route add 10.0.0.0/24 via 192.168.1.1       # via gateway
ip route add 10.0.0.0/24 dev enp0s8             # enlace directo
ip route add default via 192.168.1.1             # default
ip route replace 10.0.0.0/24 via 192.168.1.2    # reemplazar

# Borrar rutas
ip route delete 10.0.0.0/24

# Qué ruta usaría
ip route get 8.8.8.8
```

---

## NAT con iptables

```bash
# Ver reglas
iptables -L -t nat
iptables -L -t nat --line-numbers

# SNAT con IP fija
iptables -t nat -A POSTROUTING -o enp0s3 -j SNAT --to-source 200.1.2.3

# MASQUERADE (IP dinámica)
iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE

# DNAT / Port forwarding
iptables -t nat -A PREROUTING -d 200.1.2.3 -p tcp --dport 80 -j DNAT --to-destination 192.168.1.10:8080

# Redirigir a proxy transparente
iptables -t nat -A PREROUTING -p tcp --destination-port 80 -j REDIRECT --to-ports 8080

# Borrar regla por número
iptables -t nat -D POSTROUTING 1

# Habilitar forwarding (necesario para router)
sysctl net.ipv4.ip_forward=1
iptables -A FORWARD -i enp0s8 -o enp0s3 -j ACCEPT
```

---

## ARP

```bash
# Ver tabla ARP
arp -n
ip neigh

# Entrada estática
arp -s 192.168.1.5 AA:BB:CC:DD:EE:FF
ip neigh add 192.168.1.5 lladdr AA:BB:CC:DD:EE:FF dev enp0s3

# Borrar
arp -d 192.168.1.5
ip neigh flush all

# arping (detectar IP duplicada: dos replies)
arping 192.168.1.5 -I enp0s3

# ARP Spoofing manual
arping <ip_victima> -I enp0s3 -S <ip_gateway>
arping <ip_gateway> -I enp0s3 -S <ip_victima>

# ARP Spoofing con arpspoof (dsniff)
arpspoof -i enp0s3 -c both -t 192.168.1.10 -r 192.168.1.1

# MITM transparente
mitmproxy --mode transparent -w capture.http
iptables -t nat -A PREROUTING -p tcp --destination-port 80 -j REDIRECT --to-ports 8080
```

---

## HTTP — curl, netcat y wget

```bash
# curl
curl -i http://ejemplo.com                          # con headers de respuesta
curl -H "Accept: text/plain" -H "Accept-Language: es" URL
curl -d "param=valor" URL                           # POST
curl -v URL                                         # verbose
curl --insecure URL                                 # ignorar cert TLS
curl -x socks5://localhost:1080 URL                 # proxy SOCKS5 (DNS local)
curl -x socks5h://localhost:1080 URL                # proxy SOCKS5 (DNS en proxy)
curl --http1.1 URL
curl --http2 URL
curl --compressed URL

# wget (descargar)
wget http://example.com/archivo.zip
wget -O archivo.zip http://example.com/file # con nombre
wget -r http://example.com # recursivo


# GET condicional (cache)
curl -H 'If-Modified-Since: Wed, 01 Jan 2025 00:00:00 GMT' URL
curl -H 'If-None-Match: "etag"' URL

# HTTP manual con netcat (CRLF obligatorio)
nc -C www.google.com 80
GET / HTTP/1.1
Host: www.google.com
                    # <Enter dos veces>
```

---

## nginx — Configuración

```bash
# Directorios clave
/etc/nginx/sites-available/
/etc/nginx/sites-enabled/
/var/www/
/tmp/protos/

# Comandos
nginx -t                   # verificar sintaxis
systemctl reload nginx
ln -s origen destino #symlink de sites-available a enable
```

**Virtual host:**
ver [Direccionamiento y HTTP - Practica > E36 — Virtual Hosts con nginx](Direccionamiento%20y%20HTTP%20-%20Practica.md#E36%20—%20Virtual%20Hosts%20con%20nginx)

en `/etc/nginx/sites-available`:
```nginx
server {
    listen 80;
    server_name foo;
    root /var/www/foo;
    index index.html;
}
```

según la práctica:
```Nginx
server {
        listen 80 ; #se le puede agregar default_server
        listen [::]:80 ;

        root /var/www/bar;

        access_log /var/log/nginx/bar_access.log;            
        error_log  /var/log/nginx/bar_error.log;            

        index index.html index.htm index.nginx-debian.html;

        server_name bar;
        # En caso de ser default usar `_` como nombre
        
        location / {
                try_files $uri $uri/ =404;
        }
}
```

**Reverse proxy:**
en `/etc/nginx/sites-available`:
```nginx
server {
    listen 80;
    server_name foo.example.org;
    location / {
        proxy_pass http://backend:8080/;
        proxy_set_header Host backend; #puede ser $host
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Mi-Header $http_x_mi_header;  # conservar un header del cliente
    }
}
```

> [!important] Conservar un header del cliente
> En nginx la variable es `$http_` más el nombre del header en minúsculas y con `_` en lugar de `-`. Para `X-Mi-Header`: `proxy_set_header X-Mi-Header $http_x_mi_header;`

**HTTPS con mkcert:**
```bash
mkcert -install
mkcert foo             # genera foo.pem y foo-key.pem
```
```nginx
server {
    listen 443 ssl;
    server_name foo;
    ssl_certificate /tmp/foo.pem;
    ssl_certificate_key /tmp/foo-key.pem;
    location / {
        proxy_pass http://localhost:8080/;
    }
}
# Redirect HTTP → HTTPS
server {
    listen 80;
    server_name foo;
    return 301 https://$host$request_uri;
}
```

**Compresión:**
```nginx
gzip on;
gzip_types text/html text/plain application/json text/css application/javascript;
```

---

## DNS / BIND9
[BIND - Configuracion de Zonas DNS](BIND%20-%20Configuracion%20de%20Zonas%20DNS.md)

```bash
# Verificar la configuración antes de reiniciar
named-checkconf
named-checkzone foo.com /etc/bind/db.foo.com
sudo systemctl restart bind9

# Consultas
dig @8.8.8.8 www.itba.edu.ar A         # consultar al server 8.8.8.8
dig +short www.itba.edu.ar              # solo respuesta
dig MX itba.edu.ar                      # registros MX
dig NS itba.edu.ar                      # registros NS
dig -x 157.92.27.21                     # reverse DNS
dig +trace www.itba.edu.ar              # trazado completo desde raíz
dig AXFR itba.edu.ar @ns1               # transferencia de zona
host www.itba.edu.ar
nslookup www.itba.edu.ar
```

**Archivo de zona (`/etc/bind/db.foo.com`):**
```dns
$TTL 86400
$ORIGIN foo.com.

@   IN SOA  ns1.foo.com.  admin.foo.com. (
                2026051401  ; Serial — incrementar en cada cambio
                3600        ; Refresh
                600         ; Retry
                1209600     ; Expire
                300 )       ; Negative TTL

@       IN  NS   ns1.foo.com.
ns1     IN  A    192.168.1.1
@       IN  A    192.168.1.2
www     IN  CNAME foo.com.
@   1w  IN  MX 10  mail.foo.com.
mail    IN  A    192.168.1.3
@       IN  TXT  "v=spf1 mx ~all"
```

**`/etc/bind/named.conf.local`:**
```
zone "foo.com" {
    type master;
    file "/etc/bind/db.foo.com";
};
```

> [!warning] Errores típicos BIND9
> 1. `admin@it.itba.edu.ar.` → `admin.it.itba.edu.ar.`
> 2. `ns1.it.itba.edu.ar` sin `.` final → agregar `.`
> 3. `www IN A pampero` → `www IN CNAME pampero`
> 4. Incrementar serial
> 5. Reducir Refresh para propagación rápida

**Ejemplo completo:**
![](Attachments/Pasted%20image%2020260527155221.png)
```bind9
$TTL 1h
$ORIGIN demiloo.com.ar.

@   IN SOA ns.demiloo.com.ar. demiloo.leak.com.ar. (
        2026033101 ; Serial
        7d         ; Refresh
        1d         ; Retry
        10d        ; Expire
        1m         ; Negative TTL
)

; Servidor autoritativo de la zona
@       IN NS      ns.demiloo.com.ar.
ns      IN A       <IP_DE_TU_SERVIDOR_DNS>

; La raíz de la zona demiloo.com.ar apunta a la IP de foo.leak.com.ar
@       1h IN A    <IP_DE_FOO_LEAK_COM_AR>

; www.demiloo.com.ar es alias de la raíz de la zona
www     2w IN CNAME demiloo.com.ar.

; MX iguales a los de proto.leak.com.ar, manteniendo el orden
@       1w IN MX   1 nsmail.demiloo.com.ar.
@       1w IN MX   3 ns2mail.demiloo.com.ar.
@       1w IN MX   3 n23mail.demiloo.com.ar.

; Hosts de mail
nsmail  IN A       2.2.2.2
ns2mail IN A       2.2.2.3
n23mail IN A       2.2.2.4
```

---

## SMTP / POP3 manual

donde se recibe se define en `/etc/postfix/main.cf`
default se guarda en `/var/mail/`
pero con la linea `home_mailbox= Maildir/` se cambia a `~/Maildir/new`
`systemctl restart postfix`

```bash
# SMTP: usar -C para CRLF obligatorio
nc -C mail.foo.com 25
EHLO mihost
MAIL FROM: <remitente@foo.com>
RCPT TO: <40123@mail.foo.com>
DATA
MIME-Version: 1.0
Subject: =?UTF-8?B?wqFCdWVub3MgZMOtYXMh?=
From: Nombre Apellido <remitente@itba.edu.ar>
To: Destinatario <40123@mail.foo.com>
X-Mi-Header: valor
Content-Type: text/plain; charset="UTF-8"
Content-Transfer-Encoding: base64

wqFIb2xhIG11bmRvIQ==

.
QUIT

# POP3
nc mail.foo.com 110
USER 40123@mail.foo.com
PASS password
STAT
LIST
RETR 1
QUIT

# base64
echo -n "¡Hola mundo!" | base64          # codificar
echo "wqFIb2xhIG11bmRvIQ==" | base64 -d  # decodificar

# Subject con caracteres especiales
Subject: =?UTF-8?B?<base64 del subject>?=
```

>[!important]
>es importante que el itba valida la direccion del mail
#### Vaciar el queue
```
# Ver qué hay en la cola
mailq

# Eliminar TODOS los mails en cola
sudo postsuper -d ALL

# Si solo querés eliminar los diferidos (deferred)
sudo postsuper -d ALL deferred
```

---

## DHCP — dhcpd.conf
[Red Practica](Red%20Practica.md)

```
ddns-update-style none;

subnet 192.168.100.0 netmask 255.255.255.0 {
    range 192.168.100.10 192.168.100.200;
    option domain-name-servers 8.8.8.8, 8.8.4.4;
    option routers 192.168.100.1;
    default-lease-time 3600;
    max-lease-time 86400;
}

host impresora-critica {
    hardware ethernet 08:00:27:AE:C8:6A;
    fixed-address 192.168.100.8;
}
```

**Verificar con nmap:**
```bash
sudo nmap --script broadcast-dhcp-discover \
  --script-args "broadcast-dhcp-discover.mac=AA:BB:CC:DD:EE:FF"
```

Limitar interfaz: editar `/etc/default/isc-dhcp-server` con `INTERFACES="enp0s8"`.

---

## SSH — Túneles y autenticación

```bash
# Generar claves
ssh-keygen                                         # ~/.ssh/id_ed25519
ssh-keygen -l -f /etc/ssh/ssh_host_rsa_key.pub    # fingerprint del servidor
ssh-copy-id user@servidor                          # copiar clave pública

# Transferencia de archivos
scp user@servidor:/etc/passwd .
sftp user@servidor

# conectarse a un puerto especifico
ssh -p 2222 bpessagno@pampero.itba.edu.ar 
# pasar una clave privada
ssh -i miclave bpessagno@pampero.itba.edu.ar 

# Túnel local (llegar a smtp.interno:25 a través de pampero)
ssh -L 9999:smtp.interno:25 user@pampero.itba.edu.ar
# App config: localhost:9999

# Túnel remoto (exponer BD local en pampero)
nc -l 45101                                        # terminal 1: servicio local
ssh -R 9999:localhost:45101 user@pampero.itba.edu.ar  # terminal 2
nc localhost 9999

# Túnel dinámico SOCKS5
ssh -D 1080 user@pampero.itba.edu.ar
curl -x socks5h://localhost:1080 ifconfig.me

# Solo tunneling sin shell
ssh -N -L 8080:google.com:80 user@pampero.itba.edu.ar

# Seguir un archivo remoto
# En pampero:   
tail -f /tmp/pdc | nc -l localhost 12345
# Local túnel:  
ssh -L 12345:localhost:12345 user@pampero
# Local leer:   
nc localhost 12345 > archivo.log && tail -f archivo.log
```

---

## nmap

```bash
nmap -sS -Pn 10.0.0.1          # SYN scan (stealth, requiere root)
nmap -sT 10.0.0.1               # TCP connect scan (visible en logs)
nmap -sU 10.0.0.1               # UDP scan
nmap -sV 10.0.0.1               # detectar versión de servicios
nmap -O 10.0.0.1                # OS fingerprinting

# Diferencia -sS vs -sT:
# -sS: SYN → SYN-ACK → RST (no completa handshake, no aparece en logs app, requiere root)
# -sT: completa 3-way handshake → aparece en logs de la app

# Con ruta previa a red inaccesible
sudo ip route add 10.0.0.0/24 via 192.168.50.250
nmap -sS -Pn 10.0.0.0/24
```

---

## traceroute

```bash
traceroute www.google.com           # default: UDP a puertos altos
traceroute -M icmp www.google.com   # con ICMP Echo Request
traceroute -M tcp www.google.com    # con TCP SYN
traceroute www.google.com 4000      # paquetes de 4000B (fuerza fragmentación)
```

`***`: router no envió ICMP Time Exceeded. No significa que el router no funcione.

---

## Sockets con netcat

```bash
nc -l 9090                           # escuchar TCP
nc servidor 9090                     # conectar TCP
nc -u servidor 9090                  # UDP
nc -C servidor 25                    # forzar CRLF (SMTP)
nc -v -X 5 -x localhost:1080 host 80 # cliente SOCKS5

# Transferir archivo
nc -l 9090 > output.bin
nc servidor 9090 < input.bin

# Medir throughput
nc -l 9090 | pv > /dev/null
nc servidor 9090 < /dev/zero

sha1sum archivo                      # verificar integridad
```

---

## Puertos, servicios y procesos

```bash
netstat -nltp                    # sockets TCP en LISTEN y qué proceso los abrió
netstat -tulpn                   # TCP y UDP
systemctl status postfix         # estado de un servicio
systemctl restart isc-dhcp-server
sudo dhclient -r && sudo dhclient enp0s8   # soltar la IP y pedir otra por DHCP
strace ./programa                # ver las llamadas al sistema de un proceso
```

---

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Protos)**

- [Resumen Protos](Resumen%20Protos.md) — teoría de cada protocolo
- [Protos - Práctica de laboratorio resuelta](Protos%20-%20Práctica%20de%20laboratorio%20resuelta.md) — los comandos aplicados a ejercicios
- [Red Practica](Red%20Practica.md) — NAT, rutas y DHCP paso a paso
- [SSH Practica](SSH%20Practica.md) — túneles y claves
- [BIND - Configuracion de Zonas DNS](BIND%20-%20Configuracion%20de%20Zonas%20DNS.md) — cada registro de la zona explicado
- [Analisis Wireshark](Analisis%20Wireshark.md) — cómo leer una captura
- [Cheatsheet](Cheatsheet.md) — PDF de laboratorio de IP

<!-- notas-relacionadas:fin -->
