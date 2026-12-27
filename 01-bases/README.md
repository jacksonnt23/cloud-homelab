# 01 - Bases de redes

- Tarea de la guía: `1-0` (diagnóstico de red con `ping`, `tracert`, `nslookup` y `Test-NetConnection`)
- Objetivo: comprobar resolución DNS, conectividad ICMP, ruta y puerto TCP 443 contra 3 sitios desde Windows PowerShell.
- Progreso en vivo: https://jacksongarcia.vercel.app/#path

## Diagnóstico de 3 sitios

| Sitio | DNS (`nslookup`) | Ping (ICMP) | Puerto 443 (`Test-NetConnection`) | Ruta (`tracert`) |
|---|---|---|---|---|
| `google.com` | `142.251.128.238` | `2800:3f0:4002:816::200e` — 4 paquetes recibidos | `TcpTestSucceeded : True` | Llegó en 7 saltos; el salto 2 no respondió (`* * *`), pero siguió hasta el 7 |
| `mercadolibre.com` | 4 IPs: `108.158.39.55`, `.76`, `.83`, `.88` | `108.158.39.76` — 4 paquetes recibidos | `TcpTestSucceeded : True` | Llegó en 11 saltos; del 3 al 10 no respondieron (`* * *`) |
| `amazon.com` | 3 IPs: `98.82.161.71`, `.74`, `.185` | `98.87.170.71` — 0 paquetes recibidos | `TcpTestSucceeded : True` | Llegó a 30 saltos; los saltos 5, 6 y del 8 en adelante no respondieron (`* * *`) |

## ¿Por qué `ping` puede fallar aunque la web funcione?

`ping` usa ICMP (mensajes "echo"). Muchos servidores o firewalls bloquean ICMP por seguridad (como se vio con `amazon.com`), pero una web funciona por TCP en los puertos 80/443 (HTTP/HTTPS). Por eso un sitio puede no responder al `ping` y aun así estar funcionando si el puerto 443 está abierto.
