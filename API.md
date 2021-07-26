ISIS2603 Desarrollo de Sw en Equipos. Uniandes. 2019

# ![](https://i.imgur.com/TxMjTBf.png) <a id="1Conceptos"></a> Conceptos básicos REST


REST es un estilo arquitectónico para sistemas distribuidos hipermedia. Permite describir la arquitectura de la Web como un gran sistema distribuido hipermedia. Su característica principal es que define una interfaz uniforme entre los componentes del sistema. En la Figura 1, si imaginamos que cada círculo es un componente de la Web (pensemos en cualquier elemento que se puede acceder por internet) y que cada línea representa que dos componentes se pueden comunicar, lo que estamos diciendo con `interfaz uniforme` es que la forma como están hechas las líneas es la misma. En otras palabras, el protocolo de comunicación es el mismo no importa cuáles sean los servicios que cada componente ofrece ni quién lo haya desarrollado.

El protocolo más utilizado para implementar esta arquitectura es el `Hypertext Transfer Protocol (HTTP)`.  

|![Figura 1](https://i.imgur.com/ZMQ322a.png)|
|  :---:  |
|  Figura 1: Los nodos en la Web  |

<br>

Sin embargo, la arquitectura REST no es solo el protocolo, también incluye la forma como entendemos los componentes de la Web. 

>  Cada componente se define en términos de los **recursos** que maneja y **no de los servicios** que ofrece.  

Por ejemplo, si pensamos en algo como *Spotify*, como componente de la Web, identificamos que los recursos que manipula son canciones, discos, artistas. Si nuestro ejemplo fuera *banner*, los recursos serían estudiante, profesor, curso, etc.

## ![](https://i.imgur.com/SGWYM1c.png) <a id="11Identificacion-de-los-recursos">Identificación de los Recursos


Los componentes que conforman el sistema (la Web) manejan recursos. Cada recurso tiene una manera única de identificarlo (su URI), tiene una o más representaciones y le pertenece a alguien. Los recursos pueden ser una página Web, un video, un sonido, una animación, un objeto JSON, un xml, etc.

URI:  "Uniform Resource Identifiers" (URIs) sirve para identificar de manera única un recurso de la red. Una URI contiene una URL (Uniform Resource Locator) para localizar el recurso y un nombre URN (Uniform Resource Name).

La sintaxis genérica de un URI sigue la siguiente forma:

`scheme:[//[user:password@]host[:port]][/]path[?query][#fragment]`

Ejemplos de esto son:

### ![](https://i.imgur.com/2yYAM78.png) Ejemplos

**[http://www.yourserver.com/logo.gif](http://www.yourserver.com/logo.gif)**

En este caso:
*   **http** es el `schema`
*   **www.yourserver.com** es el `host`
*   **logo.gif** es el `path` (el nombre del recurso)

**[http://www.google.com/search?q=low](https://www.google.com/search?q=low)**

En este caso:

*   **http** es el `schema`
*   **www.google.com** es el `host`
*   **search** es el `path`
*   **q=low** es el `query`

Una descripción más detallada sobre el formato de las URIs puede ser encontrada aquí: [Formato de las URIs](https://es.wikipedia.org/wiki/URI_scheme)

## ![](https://i.imgur.com/SGWYM1c.png) <a id="12Representacion-de-los-recursos">Representación de los Recursos


Un recurso puede tener distintas formas de representarlo. Los recursos son más que páginas, imágenes o videos, también representan información que maneja la aplicación, por ejemplo: los empleados de una compañía, los estudiantes de una universidad. 
Para representar estos recursos existen varios formatos como por ejemplo: XML o [JSON](https://www.w3schools.com/js/js_JSON_intro.asp), siendo JSON el más popular. 



### ![](https://i.imgur.com/2yYAM78.png) Ejemplos

Si quisiéramos representar un recurso empleado, en alguna aplicación por ejemplo de una nómina de una compañía, utilizando JSON podemos definir:

Un recurso **_empleado_**:

``` javascript  
{"empleados":[
	{"nombre":"Juan", "apellido":"Perez"},
	{"nombre":"Ana", "apellido":"Gutierrez"},
	{"nombre":"Pedro", "apellido":"Ruiz"}
]}
```

Este mismo ejemplo en formato XML:

``` xml
<empleados>
	<empleado>
		<nombre>Juan</nombre> <apellido>Perez</apellido>		
	</empleado>
	<empleado>
		<nombre>Ana</nombre> <apellido>Gutierrez</apellido>
	</empleado>
	<empleado>
		<nombre>Pedro</nombre> <apellido>Ruiz</apellido>
	</empleado>
</empleados>
```

##  ![](https://i.imgur.com/SGWYM1c.png) <a id="13Operaciones-sobre-los-recursos">Operaciones sobre los recursos


En esta arquitectura, sin importar cuál sea el recurso, las operaciones que se pueden hacer sobre ellos son siempre las mismas. Básicamente estas son: Obtenerlo (GET), crearlo (POST), borrarlo (DELETE), actualizarlo (PUT).

El protocolo HTTP es una forma de implementar la arquitectura REST; este protocolo define los verbos que indican la acción que se efectúa sobre el recurso. Los más importantes son GET, POST, PUT, DELETE que leen, crean, modifican o borran un recurso. Por ejemplo, si en un navegador escribimos la siguiente URL:

<span style="font-family:courier new,courier,monospace">www.mislibros.com/elmasvendido.pdf</span>

El navegador localiza el recurso en la dirección <span style="font-family:courier new,courier,monospace">www.mislibros.com</span> y su <span style="font-family:courier new,courier,monospace">petición</span> es un GET. El componente que se está ejecutando en la dirección <span style="font-family:courier new,courier,monospace">www.mislibros.com</span> entiende la petición GET y devuelve el recurso llamado <span style="font-family:courier new,courier,monospace">elmasvendido.pdf</span> (en representación pdf) o, si no lo encuentra, un error <span style="font-family:courier new,courier,monospace">HTTP 404 not found.</span>Cuando el navegador  recibe la respuesta, ya sea el recurso o el error, se lo muestra al cliente quien lo solicitó.

La sigla REST significa:  *REST: Representational State Transfer*. Expliquemos con un ejemplo: cuando una aplicación, <span style="font-family:courier new,courier,monospace">app1</span>, hace una petición REST a otra aplicación, <span style="font-family:courier new,courier,monospace">app2</span>, con esa petición viaja toda la información que se requiere para que <span style="font-family:courier new,courier,monospace">app2</span> la responda. Decimos que viaja o que se transfiere el estado. Si por ejemplo, <span style="font-family:courier new,courier,monospace">app2</span> necesita las credenciales de autenticación de quien está haciendo la petición, estas deben viajar con la petición. La aplicación <span style="font-family:courier new,courier,monospace">app2</span> no guarda el estado de quien está interactuando con ella, en nuestro ejemplo, no guarda las credenciales de <span style="font-family:courier new,courier,monospace">app1</span>. Si la misma app1 hace otra petición, debe  enviar  de nuevo dichas credenciales.  Esta característica permite que las aplicaciones escalen fácilmente porque las aplicaciones no necesitan mantener conexiones por largo tiempo y se pueden reutilizar.

Aunque [Roy Fielding](https://en.wikipedia.org/wiki/Roy_Fielding) acuñó el término REST en su tesis doctoral en el año 2000 es hasta ahora que esta arquitectura se ha popularizado. Una de las razones, a parte de su simplicidad, está en el significado de la sigla "Representational State Transfer". Decimos que una aplicación es <span style="font-family:courier new,courier,monospace">Restful</span> sí ofrece un API siguiendo las convenciones de la arquitectura REST: utiliza HTTP de acuerdo con la semántica definida de los verbos, tiene una definición clara de sus recursos , tanto de su identificación como de sus representaciones, y no mantiene un estado con los clientes.


## ![](https://i.imgur.com/TeVYj8m.png) <a id="14Refrencias">Referencias y material complementario

*   [InfoQ Explores: REST](https://www.infoq.com/minibooks/emag-03-2010-rest)
*   [Fielding Dissertation](https://www.ics.uci.edu/~fielding/pubs/dissertation/fielding_dissertation.pdf)
*   [Building Web Services the REST Way](http://www.xfront.com/REST-Web-Services.html)
*   [Best Practices for Designing a Pragmatic RESTful API](http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api#requirements)
*   [A RESTful Tutorial](http://www.restapitutorial.com/)
*   [Richardson Maturity Model](https://martinfowler.com/articles/richardsonMaturityModel.html)


# ![](https://i.imgur.com/TxMjTBf.png) <a id="2Diseno"></a> Diseño de un API REST

Diseñar un API REST significa:

1. Decidir cuáles serán los recursos a los que el usuario o cliente del API tendrá acceso.
2. Por cada recurso decidir cuál será la URL para identificarlo.
3. Por cada recurso decidir cuál o cuáles serán sus representaciones.
4. Decidir cuáles serán los servicios (GET, POST, PUT, DELETE) y el significado preciso (semántica) en cada caso.

Vale la pena aclarar que estos pasos son para diseñar un API REST **simple** que no tiene requerimientos de seguridad.

## ![](https://i.imgur.com/09SjJ2T.png) <a id="21los-recursos">Los Recursos del API

El primer paso para diseñar un API REST es identificar los recursos que la aplicación maneja o va a manejar. Por ejemplo, en el [API REST de twit](https://developer.twitter.com/en/docs/api-reference-index)[ter ](https://developer.twitter.com/en/docs/api-reference-index)encontramos recursos como <span style="font-family:courier new,courier,monospace">members</span>, <span style="font-family:courier new,courier,monospace">users</span>, <span style="font-family:courier new,courier,monospace">accounts</span>, <span style="font-family:courier new,courier,monospace">tweets</span>, <span style="font-family:courier new,courier,monospace">lists</span>, <span style="font-family:courier new,courier,monospace">friendships</span>, etc. Es fácil darse cuenta que esas palabras definen los conceptos que maneja la aplicación. Si tomamos de ejemplo el API REST de teamwork encontramos recursos como <span style="font-family:courier new,courier,monospace">projects</span>, <span style="font-family:courier new,courier,monospace">tasks</span>, <span style="font-family:courier new,courier,monospace">milestones</span>, <span style="font-family:courier new,courier,monospace">people</span>, etc.

Para la identificación de los recursos podemos utilizar el listado inicial de requerimientos funcionales de la aplicación y el diagrama de clases que representa los conceptos principales que la aplicación debe manejar y las relaciones entre ellos.

El  diagrama de clases de la Figura 2 presenta un modelo conceptual inicial, parcial, de una aplicación para vender libros. Modela que un libro puede tener varios autores, que un autor puede tener varios libros, que un libro tiene una única editorial y que un libro tiene un conjunto propio de revisiones realizadas por revistas o periódicos (sources) asociadas.


| ![Figura 2](https://i.imgur.com/sC8LNp1.jpg)|
| :---: |
|Figura 2: Modelo Conceptual|



Del modelo conceptual del _Ejemplo Book_ podemos identificar cuatro recursos correspondientes a las clases: *Book*, *Author*, *Editorial* y *Review*.

Para identificar el conjunto de recursos de un mismo tipo, utilizamos el nombre de la clase en minúscula y en plural. Por ejemplo, para la clase *Book* vamos a utilizar, para el recurso,  el nombre en plural `books`. El servicio que retorna todos los libros de la tienda será:

> Get /books

La url completa debe tener la información necesaria para hacer la identificación exacta del servidor y de la aplicación que contiene el recurso,. Por ejemplo:

> uniandes-disc:8080/frontbooks/api/

Para simplificar nuestros ejemplos, sólo indicaremos el nombre del recurso raíz, en este caso `books`:

Los servicios básicos asociados con el recurso `books`, utilizando los verbos del protocolo HTTP, se presentan en la Tabla 1:

| Servicio sobre el recurso <span style="font-family:courier new,courier,monospace">books</span> | Descripción |
| :---- | :----|
|Get / books|Retorna la colección de libros de la tienda.|
|Post / books|Crea un nuevo libro y lo agrega a la colección de libros.|
|Put / books|No se implementa.|
|**Tabla 1**: Servicios para el recurso *books*||

En la Figura 3, intentamos representar el concepto del recurso <span style="font-family:courier new,courier,monospace">books</span>, es decir la colección, y el concepto del recurso _el libro identificado con el número 23_. Si queremos obtener ese libro, el servicio es:

> <span style="font-family:courier new,courier,monospace">_Get /books/23_</span>

|![Figura 3](https://i.imgur.com/dAX707G.png)|
| :---: |
|Figura 3: Un recurso colección y un recurso individual|


En la Tabla 2 definimos los servicios para un recurso individual `book` de la colección  `books`. En este ejemplo estamos utilizando un identificador único que permite acceder el libro. Podemos diseñar un servicio que tenga el isbn en vez del identificador o el nombre del libro. También podemos darle un nombre a un recurso especial por ejemplo:

> Get /books/elmasvendido

Decidir que el recurso se llama *elmasvendido* es una decisión del diseño del API, la implementación deberá ocuparse de que ante el pedido `Get /books/elmasvendido` efectivamente retorne el libro más vendido de la tienda.


| Servicio sobre el recurso <span style="font-family:courier new,courier,monospace">books</span> |Descripción|
| :---- | :----|
|Get / books/id|Retorna un libro con identificador id.|
|Post / books/id|No se implementa.|
|Put / books/id|Actualiza el libro con identificador id.|
|Delete / books/id|Borra el libro con identificador id.|
|**Tabla 2**: Servicios para un libro identificado con *id*||


Antes de continuar con la identificación de recursos, hablemos sobre qué es lo que se retorna. Se retorna una representación del recurso de acuerdo con nuestra decisión de diseño. Decidimos en qué formato y qué información contiene.

En nuestros APIs REST, siempre vamos a utilizar el formato [JSON](https://www.JSON.org/) [(JavaScript Object Notation)](https://www.JSON.org/) para representar los recursos. Esta notación es bastante simple. Suponemos que la información de un recurso se puede representar como una estructura de pares llave-valor o como una lista de estas estructuras. Por ejemplo, si tenemos un recurso *estudiante* identificado con un <span style="font-family:courier new,courier,monospace">id=123</span>.  Ante la petición:

> <span style="font-family:courier new,courier,monospace">_Get /students/123_</span>

La respuesta en formato JSON será:

> <span style="font-family:courier new,courier,monospace">_{id: 123, name: "Juan", age: 23, city: "Bogotá"}_</span>

Si hiciéramos un servicio:

> _Post /students_

Con la petición, en el cuerpo de la petición, debemos enviar en formato JSON la información del nuevo estudiante que queremos crear. Por ejemplo:

> <span style="font-family:courier new,courier,monospace">_{name: "María", age: 21, city: "Cali"}_</span>

Del diagrama de clases del _Ejemplo Book _ (Figura 2) podemos ver que es fácil representar en JSON un objeto de cada una de las clases.  Por ejemplo, en formato JSON, un objeto de la clase *Book*:

``` JSON
{
    "id" : 1,
    "name" : "Cien años de soledad",
    "description": "El libro se compone de 20 capítulos no titulados, en los cuales se narra una historia con una estructura cíclica temporal, puesto que los acontecimientos del pueblo y de la familia Buendía, así como los nombres de los personajes, se repiten una y otra vez, fusionando la fantasía con la realidad.",
    "isbn" : "0307474720",
    "image" : "http://goo.gl/IWNdCX",
    "publishDate" : "01071967"
}
```

La decisión de diseño puede ser que cada recurso se representa siguiendo el modelo de las clases. Si bien es una decisión simple de diseño, esta deja por fuera las asociaciones. Debemos preguntarnos: ¿Cómo representamos las asociaciones entre las clases? Del ejemplo JSON anterior que representa el libro que se llama "Cien años de soledad", esta representación no tiene información acerca de cuál es la editorial del libro.

Vamos a explicar una solución para este problema de diseño en la próxima sección.


## ![](https://i.imgur.com/09SjJ2T.png) <a id="22representacion-de-los-recursos"> Representaciones de los Recursos


Para las aplicaciones de nuestros ejemplos, hemos tomado la decisión de diseño de tener para cada recurso dos representaciones JSON diferentes:

*   **Básica**: contiene los atributos propios de la clase y los de la clase destino de las asociaciones de cardinalidad 1.
*   **Detallada**; contiene los atributos de la representación básica y las representaciones básicas de las relaciones (distintas a las de carnidalidad 1).

Para facilitar la expresión de esta solución, vamos a transformar el modelo conceptual en un diagrama de DTO (Data Transfer Objects) que son las clases cuyas instancias serán transformadas en objetos JSON.

La Figura 4 muestra un modelo conceptual y una transformación del modelo conceptual hacia un diagrama de DTOs siguiendo la decisión de diseño anterior.  El recurso <span style="font-family:courier new,courier,monospace">Ciudad</span> solo tiene una representación básica llamada <span style="font-family:courier new,courier,monospace">CiudadDTO</span> que contiene los atributos del recurso. No tiene una representación detallada porque, en este ejemplo, de la clase <span style="font-family:courier new,courier,monospace">Ciudad</span> no sale ninguna asociación hacia otras clases. Lo mismo sucede con el recurso <span style="font-family:courier new,courier,monospace">Viaje</span> que solo tiene la representación básica <span style="font-family:courier new,courier,monospace">ViajeDTO</span>. El recurso <span style="font-family:courier new,courier,monospace">Viajero</span> si tiene las dos representaciones:

*   La básica, *ViajeroDTO*, que contiene los atributos de la clase *Viajero* y la relación a la representación básica de *Ciudad* (*CiudadDTO*) porque esta asociación va de *Viajero* a *Ciudad* y es de cardinalidad 1.
*   La detallada, *ViajeroDetailDTO*,que contiene la colección de representaciones básicas de la clase *Viaje*, *ViajeDTO*.

|![Figura 4](https://i.imgur.com/nhddW1I.png)|
| :---:|
| Figura 4: Representaciones de los recursos|

Veamos más ejemplos utilizando el modelo conceptual del ejemplo Book.





### ![](https://i.imgur.com/09SjJ2T.png) Representaciones del recurso - book

Tomando como partida el diagrama de clases de UML presentado más arriba, tenemos la siguiente transformación a un diagrama de DTOs conforme con nuestra decisión de diseño.

![Figura 5](https://i.imgur.com/EiQeknf.jpg)
| :---:|
| Figura 5: Representaciones del recurso book|


Los recursos <span style="font-family:courier new,courier,monospace">editorials</span> y <span style="font-family:courier new,courier,monospace">reviews</span> solo tienen una representación básica porque no tienen relaciones con las demás clases: <span style="font-family:courier new,courier,monospace">EditorialDTO</span> y <span style="font-family:courier new,courier,monospace">ReviewDTO</span> respectivamente.

Los recursos <span style="font-family:courier new,courier,monospace">books</span> y <span style="font-family:courier new,courier,monospace">authors</span> tienen tanto representaciones básicas como detalladas <span style="font-family:courier new,courier,monospace">BookDetailDTO</span> y <span style="font-family:courier new,courier,monospace">AuthorDetailDTO</span> respectivamente.


#### ![](https://i.imgur.com/09SjJ2T.png) Representación básica recurso - book


La representación _básica_ para cada recurso contiene los atributos de la clase y la representación básica de las clases con las que se tienen relaciones _uno-a-uno_ y _muchos-a-uno_.

Para el recurso `book`, la representación básica incluye los atributos de la clase _Book_ y la representación básica del objeto _Editorial_ con el que se relaciona.

##### ![](https://i.imgur.com/bX3M06T.png) Estructura JSON

``` json
{
    id: '' /*Tipo Long*/,
    name: '' /*Tipo String*/,
    isbn: '' /*Tipo String*/,
    description: '' /*Tipo String*/,
    image: '' /*Tipo String*/,
    publishingdate: '' /*Tipo Date*/
    editorial: {
      id: '' /*Tipo Long*/,
      name: '' /*Tipo String*/
    }
}
```

Este es un ejemplo de una representación básica de Book.

``` json
{
    "id" : 1,
    "name" : "Cien años de soledad",
    "description": "El libro se compone de 20 capítulos no titulados, en los cuales se narra una historia con una estructura cíclica temporal, puesto que los acontecimientos del pueblo y de la familia Buendía, así como los nombres de los personajes, se repiten una y otra vez, fusionando la fantasía con la realidad.",
    "isbn" : "0307474720",
    "image" : "http://goo.gl/IWNdCX",
    "publishDate" : "01071967",
    "editorial": {"id" : 1, "name" : "Plaza y Janes"}
}
```

Es importante notar en el ejemplo anterior, que la representación básica de book contiene la representación básica del recurso editorial.


#### ![](https://i.imgur.com/09SjJ2T.png)  Representación Detallada recurso - book


En los proyectos de ejemplo del curso, la representación detallada incluye los atributos de la clase y las colecciones de las representaciones detalladas de todas las otras clases con las que se relaciona (de cardinalidad múltiple).

Esta es la representación detallada para la clase **Book**. Note que incluye las colecciones de las representaciones detalladas de **Review** y de **Author**.

``` 
{
    id: '' /*Tipo Long*/,
    name: '' /*Tipo String*/,
    source: '' /*Tipo String*/,
    description: '' /*Tipo String*/ ,
    editorial: {
        id: '' /*Tipo Long*/,
        name: '' /*Tipo String*/
    }
    reviews: [
        {id: '' /*Tipo Long*/,
        name: '' /*Tipo String*/,
        source: '' /*Tipo String*/,
        description: '' /*Tipo String*/}
    ],
    authors:[
        {id: '' /*Tipo Long*/,
        name: '' /*Tipo String*/,
        birthdate: '' /*Tipo String con formato fecha*/}
    ]
}
```

Este es un ejemplo de una representación detallada de Book.

```
{
"id" : 1,
"name" : "Cien años de soledad",
"description": "El libro se compone de 20 capítulos no titulados, en los cuales se narra una historia con una estructura cíclica temporal, puesto que los acontecimientos del pueblo y de la familia Buendía, así como los nombres de los personajes, se repiten una y otra vez, fusionando la fantasía con la realidad.",
"isbn" : "0307474720",
"image" : "http://goo.gl/IWNdCX",
"publishDate" : "01071967",
"editorial": {"id" : 1, "name" : "Plaza y Janes"},
"authors":[
     {
     "id": 200,
    "name": "Gabriel José de la Concordia García Márquez"
            "birthDate": "1927-03-03T00:00:00-05:00",
    "description": "fue un escritor, guionista, editor y periodista colombiano. En 1982 recibió el Premio Nobel de Literatura.",
    "image": "https://commons.wikimedia.org/wiki/File:Gabriel_Garcia_Marquez.jpg",
    }
 ],
 "reviews":[
    {
     "id": 123,
     "name": "Primera edición",
     "source":"El Tiempo",
     "description":"Magnifico inigualable"
    },
    {
     "id": 456,
     "name": "Realismo",
     "source":"Arcadia",
     "description":"Realismo mágico al extremo. No puede dejar de leerlo."
    }
  ]
}
```

## ![](https://i.imgur.com/TxMjTBf.png) <a id="22los-asociaciones">Las asociaciones y los subrecursos


Estamos llamando a un recurso **<span style="background-color:#FF8C00">Recurso raíz</span>** cuando queremos ofrecer los servicios de crear y acceder al recurso de manera directa. En nuestro ejemplo es el caso del recurso <span style="font-family:courier new,courier,monospace">books</span>, <span style="font-family:courier new,courier,monospace">authors</span> y <span style="font-family:courier new,courier,monospace">editorials</span>.


### ![](https://i.imgur.com/09SjJ2T.png)    Asociación Book-Review


Los **<span style="font-family:courier new,courier,monospace">reviews</span>** no son recursos raíz porque son dependientes del libro al que pertenecen; esto lo decidimos cuando definimos un rombo negro (composite) en la asociación entre <span style="font-family:courier new,courier,monospace">Book</span> y <span style="font-family:courier new,courier,monospace">Review</span> en el modelo de clases conceptual.

Esto implica que para crear un <span style="font-family:courier new,courier,monospace">review</span> tengo primero que identificar el libro al que le va a pertenecer. En términos del diseño del API significa que:

- La url del recurso reviews es:

<span style="font-family:courier new,courier,monospace">/books/23/reviews</span>

Esta url identifica el recurso <span style="font-family:courier new,courier,monospace">reviews</span> del libro cuyo identificador es <span style="font-family:courier new,courier,monospace">23</span>.

> _Decimos entonces, que <span style="font-family:courier new,courier,monospace">reviews</span> es un subrecurso de <span style="font-family:courier new,courier,monospace">books_</span>.

Los servicios que vamos a ofrecer para este subrecurso son:

| Servicio sobre el subrecurso <span style="font-family:courier new,courier,monospace">books/id/reviews</span> | Descripción |
| :---- | :----|
|Get / books/id/reviews|Retorna los reviews del libro con identificador id.|
|Post / books/id/reviews|Crea un nuevo review para el libro con identificador id.|
|Put / books/id/reviews|No se implementa.|
|Put / books/id/reviews/id2|Actualiza el review identificado con id2 del libro con identificador id.|
|Delete /books/id/reviews/id2|Borra del libro con identificador id el review con identificador id2.|

### ![](https://i.imgur.com/09SjJ2T.png) Asociación Book-Author


En el diagrama de clases concetual Book y Author son identificados como recursos raíz. Estos recursos tienen sus propios servicios para crear un book y para crear un author:

> _Post /books_
>
> _Post /authors_

Tenemos que tener entonces un servicio que permita asociar un _author_ a un book. Esta asociación también la definimos como un subrecurso teniendo como url:

<span style="font-family:courier new,courier,monospace">/books/23/authors</span>

Esta url identifica el recurso <span style="font-family:courier new,courier,monospace">authors</span> del libro cuyo identificador es <span style="font-family:courier new,courier,monospace">23</span>.

Los servicios que vamos a ofrecer para este subrecurso son:

| Servicio sobre el subrecurso <span style="font-family:courier new,courier,monospace">books/id/reviews</span> |Descripción|
| :---- | :----|
|Get / books/id/authors|Retorna los authors del libro con identificador id.|
|Post / books/id/authors/id2|Crea una nueva asociación entre el libro con identificador id y el author con identificador id2.|
|Delete / books/id/authors/id2|Elimina la asociación entre del libro con identificador id el author con identificador id2.|
 
Note que en POST del caso de reviews crea el c¡review porque este no existe, mientras que, el caso de authors, crea la asociación entre el libro que ya existe y el autor que también existe.


# ![](https://i.imgur.com/TxMjTBf.png) <a id="3Implementacion"></a> Implementación de los servicios REST


<span style="font-family:courier new,courier,monospace">JAX-RS</span> es una API de Java que facilita la creación de servicios Web de acuerdo con la arquitectura REST. JAX-RS utiliza anotaciones, introducidas desde Java SE 5, para simplificar el desarrollo y el despliegue de clientes de servicios Web y de los servicios en sí mismos (endpoints). La Figura 1 ilustra de manera general los elementos que intervienen:

|![Figura 5](https://i.imgur.com/yd1O8fQ.png)|
| :--:|
|Figura 5: JAX-RS|

Las clases _Recurso_ contienen las implementaciones correspondientes a cada verbo http (GET|POST|PUT|DELETE) asociadas con cada URI (path). Por ejemplo, podemos suponer que tenemos una clase recurso para definir todos los servicios que se ofrecen para el recurso **Book**.

Si un cliente HTTP invoca un servicio, por ejemplo <span style="font-family:courier new,courier,monospace">`POST /books`</span> , funciona de la siguiente manera:

1.  La petición  <span style="font-family:courier new,courier,monospace">`POST /books`</span>  es procesada del lado del servidor por el core de JAX-RS.
2.  El core de JAX-RS identifica el "endpoint": el método asociado con la ruta  <span style="font-family:courier new,courier,monospace">`/books`</span>  y el método correspondiente al `POST`
3.  El método es ejecutado.
4.  Cuando finaliza la ejecución, la respuesta es transformada por JAX-RS para que sea devuelta siguiendo el formato definido en el protocolo HTTP y enviada de regreso al cliente en la representación seleccionada por el desarrollador, por ejemplo JSON. La Figura 2 ilustra de una forma simplificada lo que sucede: en la petición viaja un objeto en formato JSON. Cuando la petición es procesada por JAX-RS, el método correspondiente con la petición recibe un objeto java, en la figura este objeto es una instancia de la clase  `BookDTO` .

|![](https://i.imgur.com/n7xI94q.png)|
| :--:|
|Figura 5: Ejemplo petición Post|

## ![](https://i.imgur.com/SGWYM1c.png)  <a id="31Implementacion-representacion">Implementación de las representaciones de los recursos


Mientras que el cliente de los servicios REST utiliza representaciones JSON de los recursos, la implementación de los recursos utiliza objetos de alguna clase serializable java. Debe ser serializable porque estos objetos se van a transferir por la red.  Las instancias de esta clase son objetos que solo tienen los valores de los atributos y se suelen llamar POJOs (Plain Old Java Object). Por convención cada clase java que representa un recurso se llama: _RecursoDTO_   donde _Recurso_ es el nombre de recurso y la sigla DTO significa (Data Transfer Object. Por ejemplo, para el recurso _Book_ tenemos la clase  _BookDTO_ .


## ![](https://i.imgur.com/SGWYM1c.png)  <a id="32Implementacion-una-clase">Implementación de una clase recurso


Supongamos que queremos diseñar servicios REST para una aplicación que maneja información básica de ciudades: crear una ciudad, obtener todas las ciudades, obtener una ciudad dado su identificador, cambiar la información de una ciudad dado su identificador y borrar una ciudad dado su identificador.

| Método | Path | Acción | Parámetros | Cuerpo | Retorno |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | /cities |Lista los registros de City (READ)|||Colección de registros de City|
| **GET** | /cities/:id |Obtiene los atributos de una instancia de City (READ) que tiene identificado id|**@PathParam id**: Identificador del registro||Atributos de la instancia de City|
| **POST** | /cities |Crear una nueva instancia de la entidad City (CREATE)||Atributos de la instancia de City a crear|Instancia de City creada, incluyendo su nuevo ID|
| **PUT** | /cities/:id |Actualiza una instancia de la entidad City (UPDATE)|**@PathParam id**: Identificador del registro|Objeto JSON de City|Instancia de City actualizada|
| **DELETE** | /cities/:id |Borra instancia de City en el servidor (DELETE)|**@PathParam id**: Identificador del registro|||

La clase <span style="font-family:courier new,courier,monospace">CityResource</span> tendrá entonces los siguientes métodos.

| Método | Descripción |
| :--- | :--- |
|List<CityDTO> getCities()|Retorna la lista de ciudades|
|CityDTO createCity(CityDTO city)|Crea una ciudad con la información enviada como parámetro.|
|CityDTO getCity( Long id)|Retorna la ciudad identificada con id.|
|CityDTO updateCity(Long id, CityDTO city)|Actualiza la información de la ciudad identificada con id.|
|void deleteCity(Long id)|Borra la ciudad identificada con id.|

Para que JAX-RS procese una clase como recurso, esta debe estar anotada con las anotaciones definidas en el API JAX-RS. Las anotaciones sirven para indicar: el path recurso, la correspondencia del método con el verbo de http, el tipo de representación que se transporta, la correspondencia entre la representación y la clase java que contiene los valores del recurso. Siguiendo con el ejemplo, los métodos anteriores deben tener las siguientes anotaciones para realizar la correspondencia con los verbos HTTP:

### ![](https://i.imgur.com/SGWYM1c.png) Anotaciones para indicar el verbo HTTP


|Anotación| Método | Descripción |
| :--- | :--- |:---|
|**@GET**|List<CityDTO> getCities()|Retorna la lista de ciudades.|
|**@POST**|CityDTO createCity(CityDTO city)|Crea una ciudad con la información enviada como parámetro.|
|**@GET**|CityDTO getCity( Long id)|Retorna la ciudad identificada con id.|
|**@PUT**|CityDTO updateCity(Long id, CityDTO city)|Actualiza la información de la ciudad identificada con id con la información pasada por parámetro en `city.`|
|**@DELETE**|void deleteCity(Long id)|Borra la ciudad identificada con id.|


### ![](https://i.imgur.com/SGWYM1c.png) Anotación para indicar el PATH

Cuando definimos en el API REST el servicio:

> _<span style="font-family:courier new,courier,monospace">*GET /cities*</span>_

En este caso <span style="font-family:courier new,courier,monospace">`cities` </span>es el path. Cuando en una clase recurso todos los métodos tienen el mismo path inicial este path se puede anotar al comienzo de la clase:

``` javascript
@Path("cities")
public class CityResource {
....
}
```

Cuando el path tiene más información que el del comienzo de la clase, por ejemplo:


> *GET /cities/id*
>
> *Donde id, en este ejemplo, es el identificador de la ciudad y es un valor numérico.*

En este caso se debe definir:

```javascript
@GET
  @Path("{id: \\d+}")
  public CityDTO getCity(@PathParam("id") Long id) throws CityLogicException {
      ...
  }
```

Note que la expresión<span style="font-family:courier new,courier,monospace"> `\\d+` </span>es una expresión regular que significa que el path es un número (decimal). Note que el método debe recibir ese id como parámetro. El tipo del parámetro ha sido definido como Long y está anotado con <span style="font-family:courier new,courier,monospace">@PathParam("id").</span>

Si quisíeramos un servicio <span style="font-family:courier new,courier,monospace">`GET cities/bogota`</span> tendríamos que definir:

``` javascript
@GET
  @Path("{name: [a-zA-Z][a-zA-Z]*}}")
  public CityDTO getCitybyName(@PathParam("name") String name) throws CityLogicException {
      ...
  }
```

En este caso la expresión regular indica que son letras (mayúsculas y minúsculas) y el tipo del parámetro es `String`.



### ![](https://i.imgur.com/SGWYM1c.png)  Anotaciones para indicar el tipo de representación que se transmite


Para indicar la representación que produce o consume el servicio se utilizan las anotaciones `@Produces` y `@Consumes`. Por ejemplo, en el siguiente código se indica que la representación que se utiliza es JSON.

``` javascript
@Path("cities")
  @Produces("application/JSON")
          @Consumes("application/JSON")
            public class CityResource {
              ....
 }
```

# ![](https://i.imgur.com/SGWYM1c.png)  <a id="32exceptions">Manejo de Excepciones


Cuando en las clases que implementan los servicios (o en los métodos de otras clases que que estos llaman) se lanza una Excepción la implementación de los servicios REST debe transformarla en un código de error HTTP para que sea enviado como respuesta al cliente que invocó el servicio.

Por ejemplo, si al intentar crear una ciudad (`POST /cities`) la aplicación identifica que el código proporcionado ya existe, se debe disparar una excepción. El mensaje de la excepción debe indicar claramente la causa del error. En el código, que implementa el mock de la lógica, podemos ver que si tratamos de crear una ciudad que ya existe, el método dispara una excepción


![](https://i.imgur.com/HVYC3OI.png) Importante

---
``` javascript
throw new CityLogicException("Ya existe una ciudad con ese id");
```

JAX-RS ofrece servicios para que la excepción que ocurrió en java pueda ser `mapeada` a una respuesta HTTP que contenga un código de error válido. Una forma fácil de lograr esto es:

Definir una clase anotada con `@Provider` y que implemente la interface: `ExceptionMapper<E>`Donde es el tipo de la excepción que se quiere procesar. La interface es la siguiente:

## ![](https://i.imgur.com/bX3M06T.png) Código



``` javascript
public interface ExceptionMapper<E extends Throwable> {
Response toResponse(E exception);
}
```

La clase debe entonces implementar el método que devuelve la respuesta HTTP. Siguiendo con el ejemplo tenemos:

```javascript
@Provider
public class CityLogicExceptionMapper implements ExceptionMapper<CityLogicException> {

  /**
   * Generador de una respuesta a partir de una excepción
   * @param ex excepción a convertir a una respuesta REST
   */
  @Override
  public Response toResponse(CityLogicException ex) {
      // retorna una respuesta
      return Response
              .status(Response.Status.NOT_FOUND)    // estado HTTP 404
              .entity(ex.getMessage())            // mensaje adicional
              .type("text/plain")
              .build();
  }

}
```

---
Este libro fue creado para el curso ISIS2603 Desarrollo de Sw en Equipos en la Universidad de los Andes. © Desarrollado por Rubby Casallas con la colaboración de César Forero, Kelly Garcés y Jaime Chavarriaga. Universidad de los Andes, Bogotá, Colombia. 2019

