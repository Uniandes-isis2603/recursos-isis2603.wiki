# Primera aplicación Angular

* [Instalar Angular](#instalar-angular)
* [Crear la aplicación](#crear-la-aplicación)
* [Instalar bootstrap en la aplicación](#instalar-bootstrap)
* [Ejecutar la Aplicación](#ejecutar-la-aplicación)
* [Instalar Extensiones](#instalar-extensiones)
* [Entender la aplicación](#entender-la-aplicación)

## Instalar Angular

Primero que todo, debe instalar `Angular`. Suponiendo que ya tiene instalado `Node.js`, vaya a una ventana de comando (CMD) y teclee el comando:

`npm install -g @angular/cli`


## Crear la aplicación

Defina primero dónde va a alojar su aplicación. En la siguiente figura el folder es: 

`D:\wsAngular`>

Desde una ventana de comandos o desde una Terminal de VSCode, abriendo primero el folder que acaba de crear, teclee:

`ng new primeraApp`

|![new app](https://github.com/Uniandes-isis2603/recursos-isis2603/blob/master/imagesWiki/angularVS1.PNG)|
|---|

La aplicación angular-cli le pregunta:
- Would you like to add Angular routing? No  // POr ahora digamos No

- Luego el formato de `stylesheet`, podemos seleccionar  CSS.

El proceso toma un momento por favor espere! (Instala casi 300M en más de 30 mil archivos)

## Instalar Bootstrap

Paso 1: Vaya a la raíz de su proyecto y ejecute:

`npm install --save bootstrap`

Después de que este proceso termine, se habrá:
*  instalado Bootstrap dentro de la carpeta node_modules de su proyecto.
*  modificado el archivo `package.json`  para incluir la nueva dependencia `"bootstrap": "^4.4.1",`

Paso 2: Agregue los estilos Bootstrap en el archivo `angular.json`. En el atributo styles, debe quedar:`

```json
         "styles": [
              "node_modules/bootstrap/dist/css/bootstrap.min.css",
              "src/styles.css"
            ],
```

## Ejecutar la Aplicación

* En la ventana Terminal vaya a la carpeta raíz de su nuevo proyecto y teclee:

`ng serve`

Al final verá un mensaje:

`** Angular Live Development Server is listening on localhost:4200, open your`

`browser on http://localhost:4200/ **`

`i ｢wdm｣: Compiled successfully.`

* Vaya la navegador y teclee `http://localhost:4200/ `

Debe ver, entre otras cosas:

|![new app](https://github.com/Uniandes-isis2603/recursos-isis2603/blob/master/imagesWiki/angularVS2.PNG)|
|---|

Voila ! 

## Instalar Extensiones 

Hay varias extensiones de Angular para VSCode. Al menos debemos tener [Angular Essentials](https://marketplace.visualstudio.com/items?itemName=johnpapa.angular-essentials)(que incluye varias de las otras. 

Vaya al Marketplace  e instale:

|![new app](https://github.com/Uniandes-isis2603/recursos-isis2603/blob/master/imagesWiki/angularVS3.PNG)|
|---|

Instale también `Angular Files`

|![new app](https://github.com/Uniandes-isis2603/recursos-isis2603/blob/master/imagesWiki/angularVS4.PNG)|
|---|

## Entender la aplicación

En el siguiente video revisamos la estructura de la aplicación tal como la creó Angular-cli:

|Video|[NG-Estructura aplicación inicial](https://youtu.be/cB0ZQ2OtaBQ)|
|---|---|
