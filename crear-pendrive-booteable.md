# Crear pendrive booteable

Esta sección es para explicar como tener un dispositivo (pendrive) booteable para poder iniciar MiniOS en vivo (No instalado)

> Advertencia.- Esto no hara que los datos sean persistentes en MiniOS Minunux

## Con Ventoy
Para este ejemplo, se va a tomar como referencia un sistema Linux como host
1. Descargar Ventoy (tar.gz) desde su sitio web: [https://www.ventoy.net/en/download.html](https://www.ventoy.net/en/download.html)
2. Descomprimir: ```tar -xzvf ventoy*linux*.tar.gz```
3. Ejecutar: ```sudo ./VentoyGUI.x86_64```
4. Seleccionar el dispositivo (pendrive) deseado
5. Presionar en "Install"
6. Una vez que termine de instalar, copie y pegue las imágenes ISO en el pendrive disponible

## Con Balena Etcher

## Con EtchDroid
EtchDroid es una aplicación de código abierto que te ayuda a escribir imágenes en unidades USB, las siguientes son indexadas de la pagina de F-Droid para mostrar la guía de uso intuitivo:  

Enlace: [EtchDroid](https://f-droid.org/es/packages/eu.depau.etchdroid/)

### Iniciar la aplicación y seleccionar "Write on image"

<img src="https://f-droid.org/repo/eu.depau.etchdroid/en-US/phoneScreenshots/0.png" width="300" height="500" alt="Image description">

***

### Seleccionar el pendrive conectado y la imagen deseada

<img src="https://f-droid.org/repo/eu.depau.etchdroid/en-US/phoneScreenshots/1.png" width="300" height="580" alt="Image description">

***

### Confirmar presionanndo en "write image"

<img src="https://f-droid.org/repo/eu.depau.etchdroid/en-US/phoneScreenshots/2.png" width="300" height="580" alt="Image description">

***

### Proceso de escritura

<img src="https://f-droid.org/repo/eu.depau.etchdroid/en-US/phoneScreenshots/3.png" width="300" height="580" alt="Image description">

***

### Verificación de integridad

<img src="https://f-droid.org/repo/eu.depau.etchdroid/en-US/phoneScreenshots/4.png" width="300" height="580" alt="Image description">

***

### Expulsar el pendrive si el mensaje es igual o similar a la captura de imagen

<img src="https://f-droid.org/repo/eu.depau.etchdroid/en-US/phoneScreenshots/5.png" width="300" height="580" alt="Image description">

***


