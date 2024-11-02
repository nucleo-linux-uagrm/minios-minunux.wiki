# Contribución :handshake: 

Esta sección es para describir las opciones de contribución:

* [testing](contribucion#testing)
* [empaquetador](contribucion#empaquetador)


## Testing

## Empaquetador
La siguiente guía es para explicar como empaquetar un programa

### nombre del directorio de trabajo, ejemplo: 

    nombre_version_arch

Ejemplo el paquete Hola Mundo que cuenta con estas caracteristicas:
- nombre: hola-mundo
- version: 1.0.2
- arquitectura: amd64

el directorio que debe de crearse es el siguiente:  

    hola-mundo_1.0.2_amd64

El contenido de este directorio debe tener la siguiente estructura

    hola-mundo.1.0.2_amd64/          # directorio del paquete
    ├── bin                          # directorio /bin
    │   └── holamundo                # binario, comando o script "holamundo"
    └── DEBIAN                       
        └── control

    2 directories, 2 files

> el directorio DEBIAN y archivo control es muy importante para la creación de un paquete y que este tenga un control cuando se instala

