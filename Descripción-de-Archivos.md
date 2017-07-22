# Descripción de Archivos
## Archivo GulpFile

En este archivo es para automatizar tareas. Como por ejemplo, copiar las assets hacia public, o generar el css a partir del Scss.

![GulpFile](https://s3-us-west-2.amazonaws.com/webquintum/assets/pageGulpfile.png)

## Archivo Package

En este archivo se encuentran los paquetes que necesita el proyecto. Estos paquetes se descargan en mpm_modules

![Package](https://s3-us-west-2.amazonaws.com/webquintum/assets/pagePackage.png)

## Archivo Views

En este archivo se encuentra la vista del proyecto, conocida como índex html. Es un archivo con extensión pug, el cuál es convertido a html mediante una rutina en Gulpfile. Este archivo contiene los contenedores que son sobre-escritos por nodejs, dando así la impresión que no se cambia de pagina como en un href normal.

![views](https://s3-us-west-2.amazonaws.com/webquintum/assets/pageViews.png)

## Archivo Sccs o Sass

En este archivo se encuentra el estilo es preprocesador de texto, es decir escribes el estilo usando sass y sus ventajas en luego mediante  mediante una rutina en Gulpfile se convierte en css que es lo que entiende el navegador web.

![sass](https://s3-us-west-2.amazonaws.com/webquintum/assets/pageScss.png)

## Directorio Assets

En este directorio se encuentran los recursos gráficos, fuentes, multimedia del proyecto. Este directorio no es accesible por el Cliente.

![assets](https://s3-us-west-2.amazonaws.com/webquintum/assets/pageAssets.png)

## Directorio Public

En este directorio se encuentran los recursos gráficos, fuentes, multimedia del proyecto. Este directorio accesible por el Cliente. Es auto-generado por una rutina en en Gulpfile. Esta rutina copia los elementos del directorio Assets y los coloca en public.

![public](https://s3-us-west-2.amazonaws.com/webquintum/assets/pagePublic.png)

## Directorio Src

En este directorio se encuentran los fuentes de las páginas o layouts del proyecto. En este directorio posee un indice Index.js, el cuál administra las vistas.


![src](https://s3-us-west-2.amazonaws.com/webquintum/assets/pageSrc.png)

## Directorio Login

En este directorio se encuentran los fuentes para el login del proyecto.

![login](https://s3-us-west-2.amazonaws.com/webquintum/assets/pageLogin.png)

Al igual que los otros directorios de src, estos poseen dos archivos un índex.js que es donde se controlan lo elementos del dom y mediante el package npm "page" se manejan las vistas del proyecto.

El archivo templare como su nombre lo indica es un templare donde se define el html que se injerta al contenedor defino en View/index.pug.

![templateLogin](https://s3-us-west-2.amazonaws.com/webquintum/assets/pageLoginTemplate.png)

## Directorio Menu

Se define como modulos en menu y el footer, en ambos hay diferentes versiones dependiendo del perfil que se este implementando.

![menu](https://s3-us-west-2.amazonaws.com/webquintum/assets/pageMenu.png)

## Directorio Módulo

Cuando una sección posee mas de una pantalla es conveniente crear sub-carpetas y mediante un el archivo índex.js se administran cuando son requeridas por page.

![modulo](https://s3-us-west-2.amazonaws.com/webquintum/assets/pageModulo.png)
