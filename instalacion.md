# Instalación :minidisc: 

Esta sección es para tener un registro de los métodos de instalación de MiniOS Minunux
A continuación se va listar todas los métodos de instalación

* [Clásico](instalacion#clásico)
* [MiniOS Installer](instalacion#minios-installer) 
* EtchDroid 

***


## Clásico
En esta sección se va explicar sobre como realizar la instalación clásica (antigua), se va realizar los ejemplos en 2 sistemas operativos:

- GNU/Linux
- Windows

### GNU/Linux

Pasos para realizar la instalación de MiniOS Minunux

se recomienda verificar que los comandos usados en esta guía los tengan presentes en sus sistemas
Ejecutar los siguientes comandos:

Identificar el dispositivo

    fernando@home:$ lsblk 
    NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
    sda      8:0    0 931,5G  0 disk 
    ├─sda1   8:1    0     1G  0 part /boot/efi
    ├─sda2   8:2    0     1G  0 part /boot
    ├─sda3   8:3    0   702G  0 part /
    └─sda5   8:5    0 227,5G  0 part 
    sdb      8:16   0 111,8G  0 disk            <- dispositivo (pendrive) donde se desea instalar


> Advertencia: Tome en cuenta el nombre del dispositivo y que este no este montado

**Preparando el dispositivo /dev/sdb**

> los comandos se deben ejecutar como "root" o en su defecto "sudo"

    dd if=/dev/zero of=/dev/sdb bs=4096 count=273  # elimina todo el contenido del disco

    echo -e "o\nn\np\n1\n\n\nw" | fdisk /dev/sdb   # crea una nueva tabla de partición MBR (DOS) con una partición primaria

    mkfs.ext4 /dev/sdb1                            # formatea la partición 1 con el sistema de archivos Ext4

    mkdir -p /mnt/{iso,usb}                        # Crea 2 directorios donde se va montar el disco de imagen (ISO) y el dispositivo (usb)

    mount /dev/sdb1 /mnt/usb                       # Monta el dispositivo en el directorio /mnt/usb

    mount minios*minunux*.iso /mnt/iso             # Monta la imagen ISO en el directorio /mnt/iso

    cp -r /mnt/iso/minios /mnt/usb                 # Copia el contenido de la ISO en el directorio usb

    umount /mnt/iso                                # desmonta la imagen ISO

    bash /mnt/usb/minios/boot/bootinst.sh          # Ejecuta el script para cargar el arranque

    umount /mnt/usb                                # Desmonta el dispositivo usb

    rm -rf /mnt/{iso,usb}                          # Elimina los directorios innecesarios


reiniciar el equipo, iniciar desde el pendrive y Listo!


***

## MiniOS installer

En esta sección se va explicar las características que tiene el instalador simple, solo se necesita configurar lo siguiente:

* configurar el dispositivo seleccionado ej: /dev/sdX
* configurar el sistema de arhivos, ej: ext4(recomendado), ext3, ext2, btrfs, NTFS o Fat32 
* marcar la opción EFI si desea obtener este soporte en su instalación
* presionar en "instalar" y confirmar que desea utilizar continuar con la instalación
* listo! 

> Recomendación: Utilice los sistemas de archivos nativos de Linux (ext2, ext3, ext4 o btrfs), el resto de sistemas de archivos requieren una configuración extra si el dispositivo tiene un tamaño superior a 16GB





 

