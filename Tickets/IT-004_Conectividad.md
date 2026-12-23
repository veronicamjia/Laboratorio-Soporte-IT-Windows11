# IT-004 - Prueba de conectividad

**Estado:** Validado enlace y DNS; HTTP sin evidencia

## Situación
Simulé una pérdida de conexión desconectando el cable de red virtual, sin tocar la red del equipo físico.

## Qué hice
Primero consulté la IP y DNS con el adaptador conectado. Desconecté el cable desde Dispositivos > Red de VirtualBox y repetí las consultas. Después lo reconecté y repetí ipconfig y nslookup.

## Comandos
```bat
ipconfig
ping 127.0.0.1
nslookup google.com
curl.exe -I --max-time 20 https://www.google.com
```

## Resultado
Con el cable desconectado, ipconfig mostró medios desconectados y nslookup no devolvió respuesta. El ping a 127.0.0.1 siguió funcionando (4 respuestas). Al reconectar, volvió la IPv4 y DNS resolvió el dominio, aunque hubo tiempos de espera.

## Evidencia
Anexo E04: línea base, pérdida de enlace y resolución DNS posterior. [Ver anexo](../Evidencias/Evidencias_Tecnicas.pdf).

## Qué queda pendiente o debo tener en cuenta
El ping de loopback no demuestra acceso a Internet. Realicé una prueba HTTP posterior, pero no guardé su salida. No puedo asegurar estabilidad total.
