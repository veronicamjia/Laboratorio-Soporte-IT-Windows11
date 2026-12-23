# IT-006 - Restauración de una instantánea

**Estado:** Validado

## Situación
Quería comprobar si podía volver a un estado anterior sin perder el inventario de la práctica.

## Qué hice
Guardé la instantánea 03_Windows11_Practicas_Soporte con Windows apagado. Inicié la sesión y creé un archivo temporal en el escritorio. Comprobé que existía y restauré la tercera instantánea; luego inicié sesión y consulté los dos archivos.

## Comandos
```bat
echo Archivo Temporal de Prueba IT-006 > "%USERPROFILE%\Desktop\Prueba_Recuperacion_IT006.txt"
dir "%USERPROFILE%\Desktop\Prueba_Recuperacion_IT006.txt"
dir "%USERPROFILE%\Desktop\Inventario_IT003.txt"
```

## Resultado
Antes de restaurar, el temporal existía y tenía 36 bytes. Después, no se encontró; el inventario anterior seguía presente con 34.133 bytes y pude iniciar sesión.

## Evidencia
Anexo E05: tres instantáneas, antes y después del rollback. [Ver anexo](../Evidencias/Evidencias_Tecnicas.pdf).

## Qué queda pendiente o debo tener en cuenta
La prueba solo confirma estos controles; las instantáneas no reemplazan una copia de seguridad. No descartaría cambios importantes al restaurar.
