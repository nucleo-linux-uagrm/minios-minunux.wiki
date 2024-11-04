# Contribución :handshake: 

Esta sección es para describir las opciones de contribución:

* [Testing](contribucion#testing)
* [Código](contribucion#código)
* [Empaquetador](contribucion#empaquetador)


## Testing

Si desea contribuir con testing, es recomendable que tome importancia a la información que se tiene registrado, esta información tiene las funciones esenciales de este proyecto y al mismo tiempo de MiniOS

### Archivo de configuración
En MiniOS y Minunux, existe un archivo llamado `minios.conf` en el directorio `/etc/minios/`

Es necesario cambiar sus valores de dichos parametros para verificar que estos funcionen correctamente

    USER_NAME="estudiante"
    USER_PASSWORD="nucleolinux"
    ROOT_PASSWORD="toor"
    HOST_NAME="minios"
    DEFAULT_TARGET="graphical"
    ENABLE_SERVICES="docker"
    DISABLE_SERVICES=""
    SSH_KEY="authorized_keys"
    CLOUD="false"
    SCRIPTS="true"
    HIDE_CREDENTIALS="true"
    AUTOLOGIN="false"
    SYSTEM_TYPE="puzzle"
    EXPORT_LOGS="false"
    CORE_BUNDLE_PREFIX="00-core"
    BEXT="sb"

Hay algunos parámetros que solo se pueden cambiar antes del primer arranque, los siguientes parámetros pueden cambiar sin presentar fallas:

    USER_PASSWORD
    ROOT_PASSWORD
    ENABLE_SERVICES
    DISABLE_SERVICES
    SSH_KEY
    HIDE_CREDENTIALS
    AUTOLOGIN



### Parámetros de arranqe

Sea modo LEGACY o UEFI



## Código

Si deseas contribuir con el proyecto a nivel de código, por favor sigue esta guía oficial de GitHub [Contribuyendo a un proyecto](https://docs.github.com/es/get-started/exploring-projects-on-github/contributing-to-a-project)

Los pasos son simples:
1. Ir al proyecto que desea contribuir
2. Forkear el proyecto
3. Crea una rama en donde vas a trabajar (en el Fork)
4. Hacer y subir cambios
4. Hacer una solicitud de cambios (Create pull request)


## Empaquetador
La siguiente guía es para explicar como empaquetar un programa de manera simple.
> Nota.- esta guía no tiene incluido la descripción y/o explicación de la construcción o compilación de un programa.

### Directorio de trabajo, ejemplo: 

    nombre_version_arch

Ejemplo el paquete Hola Mundo que cuenta con estas características:
- nombre: hola-mundo
- versión: 1.0.2
- arquitectura: amd64

el directorio que debe de crearse es el siguiente:  

    mkdir hola-mundo_1.0.2_amd64

### DEBIAN

Se debe crear un subdirectorio llamado DEBIAN, este subdirectorio aloja ficheros importantes del paquete, para ser especifico el fichero `control`  
Contenido de ejemplo del fichero control:

    Package: hola-mundo
    Version: 1.0.2
    Section: devel
    Priority: extra
    Architecture: amd64
    Replaces: hola-mundo
    Installed-Size: 
    Maintainer: User Name <username0@example.com>
    Homepage: https://example.com/
    Description: Breve descripción del paquete


### Agregar el tamaño 
En el fichero `control` existe una parametro llamado `Installed-Size:` , en este parametro se debe agregar el tamaño en `kilobytes (KB)`  

    du -ks hola-mundo_1.0.2_amd64/
    1563 hola-mundo_1.0.2_amd64

Este valor `1563` se debe agregar al parámetro donde se especifica el tamaño del paquete.

## IMPORTANTE

Si el paquete que esta creando requiere dependencias, es necesario agregar este parámetro junto con las dependencias y en lo posible las versiones especificas

    Depends: iptables, ufw, etc


## Resumen

El contenido de este directorio debe tener la siguiente estructura

    hola-mundo_1.0.2_amd64/          # directorio del paquete
    ├── bin                          # directorio /bin
    │   └── holamundo                # binario, comando o script "holamundo"
    └── DEBIAN                       
        └── control

    2 directories, 2 files

> el directorio DEBIAN y archivo control es muy importante para la creación de un paquete y que este tenga un control cuando se instala


## Creación de paquete DEB

Una vez se tenga listo todo el directorio de trabajo, solo se necesita crear el paquete desde el directorio de trabajo

    dpkg-deb -b hola-mundo_1.0.2_amd64/

Este comando podrá generar un paquete .deb listo para instalarse mendiante el comando dpkg o apt (recomendable)

### RECURSOS EXTRAS :books: 

* Construyendo mi primer paquete: [Aquí](https://www.debian.org/doc/manuals/debian-handbook/sect.building-first-package.es.html)  
* Archivo de configuración de MiniOS: [Aquí](https://github.com/minios-linux/minios-live/wiki/Configuration-file)
