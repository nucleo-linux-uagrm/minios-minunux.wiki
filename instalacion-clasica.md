# instalación clásica 

En esta sección se va explicar sobre como realizar la instalación clásica (antigua), se va realizar los ejemplos en 2 sistemas operativos:

- GNU/Linux
- Windows

## GNU/Linux

Pasos para realizar la instalación de MiniOS Minunux

se recomienda verificar que los comandos usados en esta guía los tengan presentes en sus sistemas
Ejecutar los siguientes comandos:

> Advertencia: tome en cuenta que el dispositivo sera formateado completamente

1. ```lsblk``` (identificar el dispositivo, ejemplo: /dev/sdb 8GB)
2. ```fdisk /dev/sdb``` (manipula la tabla de particiones del dispositivo /dev/sdb)
3. presione ```o``` para crear la nueva tabla de partición como MBR (Master Boot Record)
4. presione ```n``` para añadir una nueva partición
5. presione ```p``` para seleccionar el tipo de partición; **primaria**
6. presione ```Enter``` (numero de partición default)
7. presione ```Enter``` (primer sector: default)
8. presione ```Enter``` (ultimo sector: default)
9. presione ```w``` (escribe la tabla del disco con todos los cambios realizados y sale de fdisk)




