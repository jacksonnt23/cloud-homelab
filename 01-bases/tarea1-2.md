# Tabla de rutas y gateway (tarea 1-2)

Al listar las rutas IPv4 con el comando:

```powershell
Get-NetRoute -AddressFamily IPv4 | Sort-Object DestinationPrefix | Select-Object DestinationPrefix, NextHop, InterfaceAlias, RouteMetric
```

Se me mostraron varias rutas. Entre ellas está `0.0.0.0/0`, que es la ruta por defecto para mandar todo lo que no sea de mi red local por Wi-Fi a mi router. Al lado aparece `192.168.1.1`, que es mi gateway (el router).

Después ejecuté:

```powershell
Find-NetRoute -RemoteIPAddress 8.8.8.8 | Select-Object -Last 1 DestinationPrefix, NextHop
```

Esto es para ver qué ruta eligió Windows para llegar a `8.8.8.8` (el DNS de Google). Devolvió `0.0.0.0/0` y `NextHop 192.168.1.1`, porque `8.8.8.8` no está en mi red local ni tiene una ruta específica, así que el tráfico sale por la ruta por defecto hacia el router.
