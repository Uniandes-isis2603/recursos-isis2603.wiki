![Banner Curso](https://raw.githubusercontent.com/Uniandes-isis2603/recursos-isis2603/master/imagesWiki/banner.png)

[Newman](https://learning.postman.com/docs/collections/using-newman-cli/command-line-integration-with-newman/) es un programa que permite ejecutar colecciones de Postman desde la línea de comandos (o desde la terminal de VSCode). 

Verifique que tenga instalado _newman_ ejecutando desde una consola el comando `newman -v`. Esto debería mostrar la versión actual del programa. En caso de no tenerlo instalado ejecute el comando `npm install -g newman`.

Ahora deberá ejecutar el back y luego abrir una consola en la raiz del proyecto y ejecutar este comando:

```
newman run collections/AuthorTests.postman_collection.json -e collections/EntornoColeccionesBook.postman_environment.json
```
Para este caso se ejecutará la colección denominada _AuthorTests.postman_collection.json_ la cual se encuentra en el directorio _collections_. El parámetro `-e` indica que se usará el entorno denominado `collections/EntornoColeccionesBook.postman_environment.json`. 

Para el caso de su proyecto debe asegurarse de que el nombre y ubicación tanto de las colecciones como del entorno sean los correctos. 

Si todo está bien, los tests de la colección deberán ejecutarse correctamente y aparecer en la consola una salida semejante a esta en la cual podemos observar que ningun _request_ ni ninguna prueba falló: 

![Salida newman](https://raw.githubusercontent.com/Uniandes-isis2603/recursos-isis2603/master/imagesWiki/newman.png)

Este comando debe repetirlo con todas las colecciones que estén en la carpeta _collections_.

Una vez que todas las colecciones se hayan ejecutado correctamente desde newman podrá subir los cambios al repositorio y hacer los ajustes necesarios para que ejecuten también desde Jenkins. Para esto revise la instrucción de [este enlace](PostmanJenkins).


