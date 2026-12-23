# IT-001 - Usuarios locales

**Estado:** Validado

## Situación
Necesitaba una cuenta de pruebas que no tuviera permisos de administración.

## Qué hice
Creé la cuenta local Usuario_Pruebas desde Configuración y conservé el tipo de cuenta estándar. Inicié sesión con esa cuenta y revisé quién era el usuario y a qué grupo pertenecía desde CMD.

## Comandos
```bat
whoami
net user Usuario_Pruebas
```

## Resultado
Pude entrar con la nueva cuenta. La consulta mostró que estaba activa y pertenecía al grupo Usuarios.

## Evidencia
Anexo E01. Capturas de Configuración e inicio de sesión; la salida net user también fue compartida durante la práctica. [Ver anexo](../Evidencias/Evidencias_Tecnicas.pdf).

## Qué queda pendiente o debo tener en cuenta
Me quedó pendiente revisar la configuración de contraseña requerida; no registré contraseñas.
