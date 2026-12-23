---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[protos.base|protos]]"
Cuatrimestre: "1C"
Año: 2026
temas:
  - Modelo de capas
  - HTTP
  - DNS
  - Mail
  - Transporte (TCP, UDP, QUIC)
  - Red, NAT y ruteo
  - Enlace y ARP
  - SSH y túneles
  - Sockets y multiplexación
  - Diseño de protocolos
---
# Materia - Protos

[Materias.base](Categories/Materias.base) · [Todas las notas de la materia](Categories/protos.base)

Protocolos de Comunicación: cómo viaja un mensaje de una aplicación a otra. Recorre las capas de arriba hacia abajo (aplicación, transporte, red, enlace), con mucho laboratorio en Linux, y termina con un TP que implementa un servidor sobre sockets.

**Ir a:** [Resumen](#Resumen%20por%20tema) · [Índice](#Índice%20de%20clases%20y%20prácticas) · [Cheatsheet de comandos](Protos%20-%20Cheatsheet%20de%20comandos.md) · [Preguntas de repaso](Resumen%20Protos.md#Preguntas%20de%20repaso) · [Qué usar según el problema](#Qué%20usar%20según%20el%20problema) · [TP](#Trabajo%20práctico)

## Resumen por tema

La versión larga, protocolo por protocolo, está en [Resumen Protos](Resumen%20Protos.md).

### 1. Modelo de capas ([Introducción](1.%20Protos%20-%20introducción.md))

- Cada capa le da un servicio a la de arriba y encapsula sus datos con un header propio.
- Las capas son independientes: HTTP no tiene estado aunque corra sobre TCP, que es orientado a conexión.

### 2. HTTP ([Clase](2.%20Protos%20-%20HTTP.md), [Práctica](Direccionamiento%20y%20HTTP%20-%20Practica.md))

- Pedido y respuesta en texto. Métodos **seguros** (GET, HEAD) e **idempotentes** (también PUT y DELETE).
- Cache con `Cache-Control`, `ETag` y `Last-Modified`. La sesión se simula con cookies.
- HTTP/2 es binario y multiplexado; HTTP/3 corre sobre [QUIC](QUIC.md).

### 3. DNS ([Clase](3.%20Protos%20-%20DNS.md), [Práctica](DNS%20practica.md))

- Base de datos jerárquica y distribuida: raíz, TLD, autoritativos y recursivos con cache.
- Registros A, AAAA, NS, CNAME, MX, PTR, SOA y TXT.

### 4. Mail ([Clase](4.%20Protos%20-%20MAIL.md), [Práctica](Mail%20Practica.md))

- **SMTP** envía; **POP3** e **IMAP** leen. El servidor de destino se busca con un registro **MX**.
- MIME permite contenido que no es ASCII, codificado en base64 o quoted-printable.

### 5. Transporte ([Clase](5.%20Protos%20-%20Transporte.md), [Práctica](Transporte%20Practica.md))

- **TCP**: conexión, orden, ACK y retransmisión. **UDP**: nada de eso, 8 bytes de header.
- Control de **flujo** cuida al receptor; control de **congestión**, a la red.
- NAT traduce IP y puerto, y guarda una entrada por **conexión**.

### 6. Red ([Clase](6.%20Protos%20-%20Red.md), [Práctica](Red%20Practica.md))

- IP no es confiable ni orientada a conexión. TTL evita que un paquete circule para siempre.
- Se rutea por el **prefijo más largo**. DHCP reparte IPs con el intercambio DORA.

### 7. Ruteo ([Clase](7.%20Protos%20-%20Routing.md), [Práctica](Routing%20Practica.md))

- Estático o dinámico. Vector de distancia (RIP) o estado de enlace.
- El protocolo de ruteo arma la tabla; el router reenvía usando esa tabla.

### 8. Enlace ([Clase](8.%20Protos%20-%20Enlace.md))

- Mueve tramas entre nodos **adyacentes**. Acceso al medio: ALOHA, CSMA, CSMA/CD.
- **ARP** traduce IP a MAC. Para otro segmento se pide la MAC del **gateway**.

### 9. SSH ([Clase](9.%20Protos%20-%20SSH.md), [Práctica](SSH%20Practica.md))

- Túnel **local** (`-L`), **remoto** (`-R`) y **dinámico** (`-D`, un proxy SOCKS).

### 10. Sockets ([Sockets](10.%20Protos%20-%20Sockets.md), [Aplicaciones de red](10.%20Protos%20-%20Aplicaciones%20de%20Red.md))

- El socket **pasivo** acepta conexiones; por cada una, `accept` devuelve uno **activo**.
- Un solo hilo atiende muchos clientes con `select`, `poll` o `epoll` y sockets no bloqueantes.

## Índice de clases y prácticas

| Unidad | Clase | Práctica |
|---|---|---|
| 1 | [Introducción](1.%20Protos%20-%20introducción.md) | [Introducción](Introduccion%20Practica.md) |
| 2 | [HTTP](2.%20Protos%20-%20HTTP.md) | [Direccionamiento y HTTP](Direccionamiento%20y%20HTTP%20-%20Practica.md), [Laboratorio de HTTP](HTTP%20Practica.md) |
| 3 | [DNS](3.%20Protos%20-%20DNS.md) | [DNS](DNS%20practica.md), [Zonas con BIND](BIND%20-%20Configuracion%20de%20Zonas%20DNS.md) |
| 4 | [Mail](4.%20Protos%20-%20MAIL.md) | [Mail](Mail%20Practica.md) |
| 5 | [Transporte](5.%20Protos%20-%20Transporte.md) | [Transporte](Transporte%20Practica.md) |
| 6 | [Red](6.%20Protos%20-%20Red.md) | [Red](Red%20Practica.md), [IP](IP%20practica.md), [DHCP](DHCP%20Practica.md) |
| 7 | [Routing](7.%20Protos%20-%20Routing.md) | [Routing](Routing%20Practica.md) |
| 8 | [Enlace](8.%20Protos%20-%20Enlace.md) | [Wireshark](Analisis%20Wireshark.md) |
| 9 | [SSH](9.%20Protos%20-%20SSH.md) | [SSH](SSH%20Practica.md) |
| 10 | [Sockets](10.%20Protos%20-%20Sockets.md), [Aplicaciones de red](10.%20Protos%20-%20Aplicaciones%20de%20Red.md) | [TP](Protos%20TP.md) |

**Para practicar:** [Ejercicios de las guías claves](Ejercicios%20de%20las%20guías%20claves%20para%20el%20parcial.md), [Práctica de laboratorio resuelta](Protos%20-%20Práctica%20de%20laboratorio%20resuelta.md) y la [guía completa en PDF](Guias%20Practicas%20Protos.md).

**Conceptos sueltos:** [TCP](TCP.md), [IP](IP.md), [DNS](DNS.md), [URL](URL.md), [URN](URN.md), [QUIC](QUIC.md), [Hub](Hub.md), [Switch](Swicth.md), [Router](Router.md), [Interfaz](Interfaz.md), [ISP](ISP%20%28Internet%20Service%20Provider%29.md), [sendfile()](sendfile%28%29.md).

## Qué usar según el problema

| Si te piden… | Está en |
|---|---|
| Un comando | [Cheatsheet, qué quiero hacer](Protos%20-%20Cheatsheet%20de%20comandos.md#Qué%20quiero%20hacer) |
| Dividir una red en subredes | [Subnetting](Resumen%20Protos.md#Subnetting%20/%20VLSM) |
| Armar o revisar una tabla de ruteo | [Tabla de ruteo](Resumen%20Protos.md#Tabla%20de%20Ruteo) |
| Configurar o reparar una zona DNS | [Zonas con BIND](BIND%20-%20Configuracion%20de%20Zonas%20DNS.md), [ejemplos resueltos](Protos%20-%20Práctica%20de%20laboratorio%20resuelta.md#DNS%20con%20BIND9) |
| Un reverse proxy con nginx | [Ejemplos resueltos](Protos%20-%20Práctica%20de%20laboratorio%20resuelta.md#nginx) |
| Mandar un mail a mano | [Ejemplo resuelto](Protos%20-%20Práctica%20de%20laboratorio%20resuelta.md#Mail) |
| Elegir entre `-L`, `-R` y `-D` | [Túneles SSH](Protos%20-%20Cheatsheet%20de%20comandos.md#SSH%20—%20Túneles%20y%20autenticación), [clase](9.%20Protos%20-%20SSH.md#Port%20Forwarding) |
| Dar internet a una red con NAT | [NAT con iptables](Protos%20-%20Cheatsheet%20de%20comandos.md#NAT%20con%20iptables), [caso resuelto](Red%20Practica.md) |
| Leer una captura | [Wireshark](Analisis%20Wireshark.md) |
| Un verdadero o falso | [Errores comunes](Resumen%20Protos.md#Errores%20comunes) |

## Trabajo práctico

Proxy **SOCKS5** concurrente en C, con un protocolo propio de administración: [Protos TP](Protos%20TP.md) (con la teoría aplicada), [Diseño de protocolos](Diseño%20de%20protocolos.md) y [spec](spec.md).

## Material archivado

En el Kingston, carpeta `ITBA/Pasados/A3C2/protos/`. Las notas de defensa del TP y el resumen original están en `notas-parciales/`. La guía de ejercicios y el PDF de laboratorio de IP siguen en `_Material/protos/`.
