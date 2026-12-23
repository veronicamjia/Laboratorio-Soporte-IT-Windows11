# IT-003 - Inventario del equipo

**Estado:** Validado

## Situación
Necesitaba guardar la información técnica de la máquina virtual en un archivo.

## Qué hice
Consulté el nombre del equipo, información del sistema, red y controladores. Uní las consultas en un TXT en el escritorio. Al revisar systeminfo, noté que el reloj estaba configurado para China; cambié la zona horaria a Colombia.

## Comandos
```bat
hostname
systeminfo
ipconfig
driverquery
(hostname & systeminfo & ipconfig & driverquery) > "%USERPROFILE%\Desktop\Inventario_IT003.txt"
tzutil /g
tzutil /s "SA Pacific Standard Time"
tzutil /g
```

## Resultado
Se creó Inventario_IT003.txt y la consulta tzutil /g confirmó SA Pacific Standard Time. Después de restaurar la instantánea, el inventario conservaba 34.133 bytes.

## Evidencia
Anexo E03: generación del inventario y consulta de zona horaria. Anexo E05: existencia posterior al rollback. [Ver anexo](../Evidencias/Evidencias_Tecnicas.pdf).

## Qué queda pendiente o debo tener en cuenta
El inventario se generó antes del ajuste de hora. Lo mantengo fuera del repositorio por contener identificadores.
