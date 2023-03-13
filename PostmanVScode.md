![Banner Curso](https://raw.githubusercontent.com/Uniandes-isis2603/recursos-isis2603/master/imagesWiki/banner.png)

Para ejecutar las pruebas de Postman desde VScode se debe tener instalado `newman`. Verifique la instalación ejecutando desde una consola el comando `newman -v`. Esto debería mostrar la versión actual del programa. En caso de no tenerlo instalado ejecute el comando `npm install -g newman`.

Ahora deberá ejecutar el back y luego abrir una consola en la raiz del proyecto y ejecutar este comando:

```
newman run collections/AuthorTests.postman_collection.json -e collections/EntornoColeccionesBook.postman_environment.json
```
Para este caso se ejecutará la colección denominada _AuthorTests.postman_collection_ la cual se encuentra en el directorio _collections_. El parámetro `-e` indica que se usará el entorno denominado `collections/EntornoColeccionesBook.postman_environment`. 

Para el caso de su proyecto debe asegurarse de que el nombre y ubicación tanto de las colecciones como del entorno sean los correctos. 

Si todo está bien, las pruebas deberán ejecutarse correctamente y aparecer en la consola una salida semejante a esta en la cual podemos observar que ningun _request_ ni ninguna prueba falló: 

![Salida newman](https://raw.githubusercontent.com/Uniandes-isis2603/recursos-isis2603/master/imagesWiki/newman.png)




