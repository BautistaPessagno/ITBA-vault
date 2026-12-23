---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Criptografía y Seguridad.base|Criptografía y Seguridad]]"
Tags:
  - Cheatsheet
Created: 2026-12-23
temas:
  - OpenSSL
  - comandos
  - AES
  - RSA
  - firma digital
  - CSR
  - certificados X.509
  - HMAC
---
# Cheatsheet OpenSSL

[Criptografía y Seguridad](Categories/Criptograf%C3%ADa%20y%20Seguridad.base)

> [!info] De dónde sale
> Comandos de la **Guía 5** (cifrado y firma con OpenSSL) y del bloque de certificados de la **Guía 4**. Los ejemplos de la Guía 5 se corrieron en OpenSSL 3.

## Cifrado simétrico

| Qué | Comando |
|---|---|
| Cifrar con password | `openssl enc -aes-128-cbc -pbkdf2 -k CLAVE -in claro.txt -out cifrado.bin` |
| Descifrar | `openssl enc -d -aes-128-cbc -pbkdf2 -k CLAVE -in cifrado.bin -out claro.txt` |
| Salida en Base64 | agregar `-a` (al cifrar y al descifrar) |
| Clave e IV explícitos (hexa) | `openssl enc -aes-128-cbc -K 00112233445566778899aabbccddeeff -iv 0102030405060708090a0b0c0d0e0f10 -in claro.txt -out cifrado.bin` |
| Sin salt (determinístico) | agregar `-nosalt` |
| Ver los bytes | `xxd cifrado.bin` |
| Bytes al azar (clave o IV) | `openssl rand -hex 16` |

## Hash y HMAC

| Qué | Comando |
|---|---|
| Hash | `openssl dgst -sha256 archivo` |
| HMAC | `openssl dgst -sha256 -hmac CLAVE archivo` |

## RSA: claves, cifrado y firma

| Qué | Comando |
|---|---|
| Generar la privada | `openssl genrsa -out priv.pem 2048` |
| Extraer la pública | `openssl rsa -in priv.pem -pubout -out pub.pem` |
| Ver los números ($n$, $e$, $d$, $p$, $q$) | `openssl rsa -in priv.pem -text -noout` |
| Cifrar con la pública | `openssl pkeyutl -encrypt -pubin -inkey pub.pem -in claro.txt -out cifrado.bin` |
| Descifrar con la privada | `openssl pkeyutl -decrypt -inkey priv.pem -in cifrado.bin -out claro.txt` |
| Firmar (hash + firma) | `openssl dgst -sha256 -sign priv.pem -out firma.bin archivo` |
| Verificar | `openssl dgst -sha256 -verify pub.pem -signature firma.bin archivo` |

## Certificados y CA

| Qué | Comando |
|---|---|
| Crear un CSR | `openssl req -new -key priv.pem -out solicitud.csr` |
| Autocertificarse | `openssl req -x509 -key priv.pem -in solicitud.csr -out autocertif.pem` |
| Certificado de CA (10 años) | `openssl req -new -key CApriv.key -out ca.cer -config CAconf2.cfg -x509 -days 3650` |
| Firmar un CSR como CA | `openssl x509 -req -in req.pem -CA ca.cer -CAkey CApriv.key -CAcreateserial -days 365 -sha256 -out USRcert.cer` |
| Inspeccionar un certificado | `openssl x509 -in cert.cer -text -noout` |
| Verificar contra la CA | `openssl verify -CAfile ca.cer USRcert.cer` |
| Ver el certificado de un sitio | `openssl s_client -connect ejemplo.com:443 -servername ejemplo.com` |

La Guía 4 firma con `-sha1`; SHA-1 tiene colisiones prácticas, así que acá va `-sha256`. En un CSR viaja la clave **pública**: la privada solo se usa localmente para firmarlo.

## Qué hace cada opción

| Concepto | Qué saber |
|---|---|
| `-k` vs `-K` | `-k` = password, de la que se **derivan** clave e IV (con `-pbkdf2`). `-K`/`-iv` = clave e IV en **hexa** |
| Salt | Con salt (lo default), la misma password cifra distinto cada vez. La salida empieza con `Salted__` + 8 bytes de salt. `-nosalt` la vuelve determinística |
| Tamaño de clave | AES-128 = **16 bytes** = 32 dígitos hexa |
| ECB vs CBC | ECB: bloques de texto iguales dan bloques cifrados iguales (se ven patrones). CBC: no, gracias al encadenamiento y al IV |
| Clave privada vs pública | El PEM privado es más grande porque guarda n, e, d, p, q, dP, dQ, qInv. El público solo tiene n y e |
| Cifrar con pública | Cualquiera con tu pública te puede escribir, y **cualquiera** puede hacerse pasar por otro: cifrar no autentica |
| "Cifrar" con privada (`-sign`) | Se verifica con tu pública: da autenticidad, integridad y no repudio, **sin** confidencialidad |
| Firma | `dgst -sha256 -sign priv.pem` = hash + firma en un paso. Cambiar 1 byte hace fallar la verificación |

## Ejercicios de la Guía 5

- **Ej 3:** `openssl enc -d -aes-128-cbc -a -nosalt -pbkdf2 -k margarita` → **"ya tenemos la tercera"**. Sin `-pbkdf2` (derivación vieja con MD5) da *bad decrypt*: hay que usarlo, como dice la nota al pie.
- **Ej 4:** con `-K 1234A -iv AAFF` en CBC → **"por ahora es fácil Criptografia"**.
  - a) La clave de AES-128 tiene 16 bytes.
  - b) OpenSSL completa con ceros a la derecha: la clave real es **`1234A000000000000000000000000000`** y el IV, **`AAFF0000000000000000000000000000`**.
- **Ej 2 d:** "buen dia" mide 8 bytes, así que cada bloque de 16 es "buen diabuen dia". En ECB salen **dos bloques cifrados idénticos** (más uno de padding). En CBC salen distintos.

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Criptografía y Seguridad)**

- [Clase 4 - Criptografía - Cifrado asimétrico y Firma digital](Clase%204%20-%20Criptografía%20-%20Cifrado%20asimétrico%20y%20Firma%20digital.md) — mini-resumen de la Guía 4, de donde salen los comandos de certificados
- [Práctica 5 - Criptografía - Clave pública, Diffie-Hellman y RSA](Práctica%205%20-%20Criptografía%20-%20Clave%20pública,%20Diffie-Hellman%20y%20RSA.md) — teoría de RSA y los números que muestra `openssl rsa -text`
- [Práctica 3 - Criptografía - Seudoaleatoriedad, CPA y DES](Práctica%203%20-%20Criptografía%20-%20Seudoaleatoriedad,%20CPA%20y%20DES.md) — por qué ECB deja ver patrones y CBC no

<!-- notas-relacionadas:fin -->
