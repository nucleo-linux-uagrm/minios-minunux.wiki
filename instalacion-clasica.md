# instalación clásica 

En esta sección se va explicar sobre como realizar la instalación clásica (antigua), se va realizar los ejemplos en 2 sistemas operativos:

- GNU/Linux
- Windows

## GNU/Linux

Pasos para realizar la instalación de MiniOS Minunux

se recomienda verificar que los comandos usados en esta guía los tengan presentes en sus sistemas
Ejecutar los siguientes comandos:

1. ```lsblk``` (identificar el dispositivo, ejemplo: /dev/sdb 8GB)
2. ```fdisk /dev/sdb``` (manipula la tabla de particiones del dispositivo /dev/sdb)
3. presione ```o``` para crear la nueva tabla de partición como MBR (Master Boot Record)
4. presione ```n``` para crear la nueva partición
5. presione ```p``` para crear el tipo de partición primaria
6. presione ``` ``` para nose