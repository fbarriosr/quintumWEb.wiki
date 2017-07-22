Proyecto Oxyplus

Acá se explica como funciona el proyecto.

El Indice es el siguiente:
* WireFrame y Mockups
* Estructura del Proyecto

# WireFrame y Mockups

Estos archivos se realizaron usando Sketch, es un programa de diseño para MacOS, lo puedes descargar desde https://www.sketchapp.com. El archivo se encuentra en el siguiente link: 

https://s3-us-west-2.amazonaws.com/webquintum/assets/documentacion.sketch

# Estructura del Proyecto

El proyecto se estructura de la siguiente manera:

* assets
* extra
* node_modules
* public
* scss
* src
* views
* aux
* aux2
* gulpfile.js
* package.json
* server.js

Tal como se aprecia abriendo el directorio en sublime:

![Estructura](https://s3-us-west-2.amazonaws.com/webquintum/assets/pageEstructura.png)

## Archivo GulpFile

Este archivo es para automatizar tareas. Como por ejemplo, copiar las assets hacia public, o generar el css a partir del Scss.

![GulpFile](https://s3-us-west-2.amazonaws.com/webquintum/assets/pageGulpfile.png)

## Archivo Package

Este archivo se encuentran los paquetes que necesita el proyecto. Estos paquetes se descargan en mpm_modules

![Package](https://s3-us-west-2.amazonaws.com/webquintum/assets/pagePackage.png)