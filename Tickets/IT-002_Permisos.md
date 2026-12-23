# IT-002 - Permisos de una carpeta

**Estado:** Lectura/apertura y bloqueo de creación validados

## Situación
Quería que Usuario_Pruebas pudiera consultar documentos sin escribir en la carpeta de prueba.

## Qué hice
Revisé los permisos de Documentos_consulta. Usuarios autenticados tenía permiso de modificar. Deshabilité la herencia, conservé el control total de SYSTEM y Administradores y dejé a Usuario_Pruebas con lectura y ejecución. Retiré las entradas de acceso amplio y apliqué los cambios solo a la carpeta de laboratorio y sus archivos.

## Comandos
```bat
dir "C:\LaboratorioIT\Documentos_consulta"
type "C:\LaboratorioIT\Documentos_consulta\Manual_prueba.txt.txt"
echo Prueba > "C:\LaboratorioIT\Documentos_consulta\Prueba_Escritura.txt"
```

## Resultado
El listado funcionó. Al principio no encontré el archivo porque tenía la extensión .txt dos veces. Lo abrí con su nombre real, aunque estaba vacío. Al intentar crear otro archivo, recibí Acceso denegado.

## Evidencia
Anexo E02: configuración de ACL y rechazo de escritura. [Ver anexo](../Evidencias/Evidencias_Tecnicas.pdf).

## Qué queda pendiente o debo tener en cuenta
No guardé capturas específicas de edición ni eliminación. Para repetir la prueba, usaría un archivo con contenido.
