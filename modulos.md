# Módulos :package: 

En esta sección se va explicar como utilizar los módulos disponibles para integrarlos en MiniOS Minunux

## Repositorio

Este sistema cuenta con un repositorio de módulos disponibles para integrar en Minunux

Enlace de Modulos [Aquí](https://github.com/nucleo-linux-uagrm/modulos/releases/tag/v1.0.0)

* Android Studio
* Codeblocks
* DBeaver
* Dotnet AspNetCore
* Eclipse IDE Minunux
* Lazarus IDE
* NetBeans
* Pseint Minunux
* RustDesk
* Spyder
* SWI Prolog
* Umbrello


## Procedimiento

Realice las siguientes acciones:

* Clic derecho sobre el modulo que desea descargar
* Seleccionar la opción "**Copiar Dirección de enlace**"
* Instalar ejecutando esto en la terminal.  
    
      sudo wget -P /run/initramfs/memory/data/minios/ [URL]

* Reinicie el rodenador para que los modulos nuevos se activen

> Es posible activarlos sin reiniciar, para ello revise el comando `minios-bundle`



