# Instalación :minidisc: 


Esta sección es para tener un registro de los métodos de instalación de MiniOS y Minunux.  
A continuación se va listar todas los métodos de instalación para diferentes sistemas operativos:

- GNU/Linux
- Windows

> Todas las instalaciones permiten la persistencia, esto quiere decir que sus datos no se borraran después de hacer reinicio

* [Clásico](instalacion#clásico)
* [MiniOS Installer (Integrado)](instalacion#minios-installer-integrado) 
* [MiniOS USB Creator (GNU/Linux)](instalacion#minios-usb-creator-gnulinux)
* [Rufus (Windows)](instalacion#rufus-windows)

***
***

## Clásico

* Soporte de instalación  
    * Legacy BIOS

En esta sección se va explicar sobre como realizar la instalación clásica (antigua), se va realizar los ejemplos en 2 sistemas operativos:

### GNU/Linux

Pasos para realizar la instalación de MiniOS Minunux

se recomienda verificar que los comandos usados en esta guía los tengan presentes en sus sistemas
Ejecutar los siguientes comandos:

**Identificar el dispositivo**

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

    dd if=/dev/zero of=/dev/sdb bs=4096 count=273  
    echo -e "o\nn\np\n1\n\n\nw" | fdisk /dev/sdb   
    mkfs.ext4 /dev/sdb1                            
    mkdir -p /mnt/{iso,usb}                        
    mount /dev/sdb1 /mnt/usb                       
    mount minios*minunux*.iso /mnt/iso             
    cp -r /mnt/iso/minios /mnt/usb                 
    umount /mnt/iso                                
    bash /mnt/usb/minios/boot/bootinst.sh          
    umount /mnt/usb                                
    rm -rf /mnt/{iso,usb}                          


reiniciar el equipo, iniciar desde el pendrive y Listo!


***
***

## MiniOS Installer (integrado)

* Soporte de instalación  
    * Legacy BIOS
    * EFI


En esta sección se va explicar las características que tiene el instalador simple, solo se necesita configurar lo siguiente:



### Ejecutar el instalador

* seleccione "Menu"
* seleccione "sistema"
* seleccione "Instalar MiniOS"


<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/minios-installer/minios-installer-1.png" width="451" height="532" alt="Image description">


***

#### Opciones de instalación

* configurar el dispositivo seleccionado ej: /dev/sdX
* configurar el sistema de arhivos, ej: ext4(recomendado), ext3, ext2, btrfs, NTFS o Fat32 
* marcar la opción EFI si desea obtener este soporte en su instalación
* presionar "instalar" 

> Nota.- Identifique el tamaño de su dispositivo deseado

<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/minios-installer/minios-installer-2.png" width="333" height="239" alt="Image description">

***

### Mensaje de advertencia

Este mensaje de advertencia es para advertir que los datos del dispositivo seleccionado serán eliminados, así que se recomienda tomar en cuenta este mensaje

<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/minios-installer/minios-installer-3.png" width="402" height="171" alt="Image description">


***

### Proceso de instalación

<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/minios-installer/minios-installer-4.png" width="252" height="137" alt="Image description">

***

### Finalización de instalación

Si en la instalación le aparece este mensaje, tenga por seguro que la instalación fue un éxito 

<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/minios-installer/minios-installer-5.png" width="224" height="123" alt="Image description">

***
***

## MiniOS USB Creator (GNU/Linux)

* Soporte de instalación  
    * Legacy BIOS
    * EFI

Este programa es un subproyecto desarrollado para MiniOS (No Oficial), la instalación es simple:

### Descargar el paquete DEB

- Descargar [aquí](https://github.com/FershoUno/minios-usb-creator/releases/download/v0.1/minios-usb-creator-0.1.deb)

### Instalación

Es recomendable que el paquete sea instalado mediante el comando `apt`

    sudo apt install ./minioos-usb-creator-0.1.deb 

### 


***
***

## Rufus (Windows)

En esta sección se va resumir la instalación de MiniOS en rufus

> Es posible que algunos mensajes no muestre por un uso anterior (similar) de Rufus

### Descargar  

<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/rufus/rufus-1.png" width="539" height="300" alt="Image description">  

***

### Ejecutar Rufus  

<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/rufus/rufus-2.png" width="400" height="275" alt="Image description">

***

### Cargar únicamente la ISO (no configurar anda mas)

<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/rufus/rufus-3.png" width="400" height="435" alt="Image description">

*** 
### Escribir en modo de imagen ISO

<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/rufus/rufus-4.png" width="436" height="225" alt="Image description">

***
### Confirmación de esta advertencia

<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/rufus/rufus-5.png" width="325" height="226" alt="Image description">

***

### Aceptar la descargar complementos de syslinux

<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/rufus/rufus-6.png" width="330" height="216" alt="Image description">

***

### Continuar con la operación

<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/rufus/rufus-7.png" width="315" height="134" alt="Image description">

***

### Terminado

<img src="https://raw.githubusercontent.com/nucleo-linux-uagrm/recursos/refs/heads/main/wiki/img/rufus/rufus-8.png" width="400" height="432" alt="Image description">

