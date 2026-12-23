# Laboratorio de soporte IT con Windows 11

**Veronica Del Pilar Mejia Alvarez**  
Proyecto de práctica personal | Diciembre de 2026

Creé este laboratorio en VirtualBox para practicar tareas de soporte técnico sin afectar mi computador principal. Durante la instalación tuve una dificultad con la pantalla negra mientras Windows se actualizaba. Después de recuperar el acceso al escritorio, configuré el entorno y fui realizando ejercicios que me permitieron conocer mejor el manejo de usuarios, permisos, diagnóstico de red y recuperación del sistema.

## Mi entorno de trabajo

- Equipo principal: Windows 11 Home, Intel Core i5 y 8 GB de RAM.
- Máquina virtual: Windows 11 Enterprise Evaluation de 64 bits.
- VirtualBox: 4 GB de RAM, 4 CPU virtuales, 128 MB de memoria de vídeo y red NAT.
- Guest Additions 7.2.24.
- Usuario local de pruebas: Usuario_Pruebas.

## Prácticas realizadas

Documenté cada caso como un ticket de soporte, incluyendo cómo lo abordé, los comandos utilizados y el resultado.

| Ticket | Práctica | Resultado documentado |
|---|---|---|
| [IT-001](Tickets/IT-001_Usuarios.md) | Usuarios locales | Validado |
| [IT-002](Tickets/IT-002_Permisos.md) | Permisos de una carpeta | Lectura/apertura y bloqueo de creación validados |
| [IT-003](Tickets/IT-003_Inventario.md) | Inventario del equipo | Validado |
| [IT-004](Tickets/IT-004_Conectividad.md) | Prueba de conectividad | Validado enlace y DNS; HTTP sin evidencia |
| [IT-005](Tickets/IT-005_Impresion.md) | Prueba de impresión | Realizado; evidencia pendiente |
| [IT-006](Tickets/IT-006_Recuperacion.md) | Restauración de una instantánea | Validado |

## Prueba de recuperación

Guardé tres instantáneas del laboratorio. Para comprobar la restauración de la última, creé un archivo temporal después de tomarla y luego volví al estado guardado. El archivo temporal de 36 bytes dejó de aparecer y el inventario de 34.133 bytes permaneció en el escritorio.

## Documentos y evidencias

- [Informe de práctica](Documentacion/Informe_Tecnico.pdf)
- [Manual de procedimientos](Documentacion/Manual_Procedimientos.pdf)
- [Capturas de las pruebas](Evidencias/Evidencias_Tecnicas.pdf)
- [Tickets de soporte](Tickets/)

## Aprendizajes y pendientes

Aprendí a comprobar el resultado de cada cambio, no solamente a seguir instrucciones. Por ejemplo, revisé los permisos desde la cuenta de pruebas, identifiqué una extensión de archivo duplicada y distinguí entre una respuesta de loopback y una consulta DNS.

Cinco de las seis prácticas tienen capturas de sus resultados principales. Me falta reunir la evidencia de impresión y de la respuesta HTTP, y reforzar la prueba de modificación y eliminación de archivos de consulta.

Este es un laboratorio de formación, no un ambiente de producción. No comparto contraseñas, imágenes de disco, instaladores ni el inventario original. Las capturas están recortadas para ocultar identificadores.
