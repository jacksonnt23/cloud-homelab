# HTTP vs HTTPS (tarea 1-3)

## `http://github.com`
`curl.exe -I`: dio timeout después de 21 segundos (no respondió en el puerto 80).

## `https://github.com`
`curl.exe -vI`: se conectó por el puerto 443 con TLS y devolvió `HTTP/1.1 200 OK`. Trajo headers de seguridad que en HTTP no aparecieron (`Strict-Transport-Security`, `X-Frame-Options: deny`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy`).

## Certificado de `github.com`
Leído en PowerShell con `SslStream` porque `curl.exe` en Windows usa Schannel y no lo muestra:
- Emisor: Sectigo Public Server Authentication CA DV E36 (Sectigo Limited)
- Válido desde: 29/10/2026
- Vence: 27/01/2027 20:59:59

## ¿Qué cambió entre HTTP y HTTPS?
En HTTP (puerto 80) la conexión no va cifrada y normalmente el servidor devuelve un `301` con el header `Location` para redirigir (o directamente no responde, como pasó con `github.com`). En HTTPS (puerto 443) primero se negocia TLS con un certificado emitido por una CA, responde `200 OK` directo y suma headers de seguridad como HSTS y CSP.
