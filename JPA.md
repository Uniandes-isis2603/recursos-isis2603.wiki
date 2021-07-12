ISIS2603 Desarrollo de Software en Equipos. Uniandes. 2019

# ![](https://i.imgur.com/TxMjTBf.png) <a id="1modelo"></a> Modelo de entidades en la Persistencia con JPA.


Los desarrolladores de aplicaciones en lenguajes de programación orientados por objetos, como Java, cuyos datos son persistidos en bases de datos relacionales, enfrentan un problema conocido como "impedance mismatch". Este problema se crea por la no concordancia entre la forma de modelar los datos en OO y en relacional. El desarrollador debe hacer un esfuerzo para "traducir" de un lado para otro. La siguiente figura, tomada de [link](https://www.service-architecture.com/articles/object-oriented-databases/impedance_mismatch.html), ilustra el problema. En la figura hay un elemento llamado "Mapping" cuya responsabilidad es realizar la correspondencia entre los modelos.

|![Figura 1](https://i.imgur.com/2RArRMp.png)|
|  :--:  |
|Figura 1|

Para ayudar a los desarrolladores a resolver el problema, existen los ORM Object-relational mapping. En el mundo de java, el más popular es JPA (Java Persistence API). JPA ofrece servicios para realizar las correspondencias o _Mappings_ entre los objetos y las tablas relacionales y servicios para acceder a la base de datos. Es un conjunto de interfaces independientes de un proveedor específico y existen varias implementaciones como por ejemplo _EclipseLink_, Hibernate o TopLink.

En las siguientes secciones vamos a ir desarrollando los distintos servicios del API.

## ![](https://i.imgur.com/SGWYM1c.png) <a id="11mapeo"></a>El mapeo de los objetos a las tablas


En JPA se utilizan anotaciones sobre las clases, atributos y métodos para definir la correspondencia entre los objetos y las tablas. Una clase anotada con <span style="font-family:courier new,courier,monospace">`@Entity` </span>corresponderá con una tabla. Por defecto, el nombre de la clase será el nombre de la tabla y cada uno de los atributos de tipo básico de la clase corresponderá con una columna de la tabla. La siguiente figura muestra un ejemplo simple donde la clase llamada `EmployeeEntity`(anotada con `@Entity`) tiene tres atributos simples (`id`, `name`, `salary`) es _mapeada_ a una tabla del mismo nombre que tiene tres columnas. También hay una correspondencia entre los tipos de datos: `Long` se convierte en `BIGINT`, `String` se convierte en `VARCHAR` y `Double` en `Double`.

|![Figura 2](https://i.imgur.com/Vr85KOO.png)|
|  :--:  ||  :--:  |
|Figura 2|

Cada instancia de la clase `EmployeeEntity` puede convertirse en una fila en la tabla `EMPLOYEEENTITY`. Luego, al cambiar los valores de los atributos de los objetos, estos valores se cambiarán también en la fila donde están guardados.

|![Figura 3](https://i.imgur.com/QQLl7PN.png)|
|  :--:  |
|Figura 3|



>   En nuestra convención de nombramiento, a cada clase del modelo conceptual que se convierte en una entidad, al nombre de la clase se le agrega la palabra "<span style="font-family:courier new,courier,monospace">Entity</span>". Si la clase en el modelo conceptual era <span style="font-family:courier new,courier,monospace">Employee</span>, en el modelo de entidades será <span style="font-family:courier new,courier,monospace">EmployeeEntity</span>.

## ![](https://i.imgur.com/SGWYM1c.png) <a id="12anotaciones"></a>Anotaciones básicas para definir las Entidades

En la [Guía de las anotaciones en JPA](http://www.objectdb.com/api/java/jpa/annotations) y en el wikibook [Java Persistence](https://en.wikibooks.org/wiki/Java_Persistence) podemos encontrar el detalle y ejemplos de cada una de las anotaciones utilizadas para definir la metadata que le permitirá al proveedor de JPA generar las correspondencias entre el modelo objetos y el modelo relacional. La siguiente tabla presenta un pequeño resumen de algunas de las anotaciones utilizadas en los ejemplos de este libro.


| Anotación | Descripción | Atributos |
|:---:|:---:|:---:|
|@Entity|Sobre una clase. La clase corresponderá con una tabla en la BD relacional.|`name` el nombre de la entidad en los queries. Por defecto es el nombre (sin los paquetes) de la clase.|
|@Column|Sobre un atributo (o método get). Especifica la relación entre un atributo de la clase y una columna de la tabla. Por defecto cada atributo será una columna.|`name` nombre la columna. Por defecto es el mismo nombre del atributo|
|||`nullable` indica si el campo de la columna puede ser nulo. Por defecto es `true`|
|||`length` para los atributos de tipo String indica la longitud máxima. Por defecto el valor es 255.|
|@Id|Sobre un atributo (o método get). Especifica la llave primaria de la entidad.||
|@GeneratedValue|utilizado para generar el valor de las llaves primarias.|`strategy` define la estrategia de generación del valor de la llave primaria. Esta estrategia puede ser:|
|||GenerationType.IDENTITY|
|||GenerationType.TABLE|
|||GenerationType.SEQUENCE|


Veamos el ejemplo en java de la entidad <span style="font-family:courier new,courier,monospace">EmployeeEntity</span>:



```java
@javax.persistence.Entity
public class EmployeeEntity implements java.io.Serializable
{
    private static final long serialVersionUID = 1L;

    @javax.persistence.Id
    private Long id;

    private Double salary;

    private String name;

    public void setId(Long id){
        this.id = id;
    }

    public Long getId() {
        return this.id;
    }

    public void setSalary(Double salary) {
        this.salary = salary;
    }

    public Double getSalary() {
        return this.salary;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getName() {
        return this.name;
    }

}
```


Tenemos que la clase debe ser serializable y que está anotada por <span style="font-family:courier new,courier,monospace">@Entity</span> (<span style="font-family:courier new,courier,monospace">@iavax.persistence.Entity</span>). Adicionalmente, el atributo id, que fue definido como la llave primaria está anotado por <span style="font-family:courier new,courier,monospace">@Id</span>  (<span style="font-family:courier new,courier,monospace">@iavax.persistence.Id</span>).





# ![](https://i.imgur.com/TxMjTBf.png)  <a id="2acceso"></a> Acceso a la base de datos utilizando JPA.

Como vimos en la sección anterior el concepto de <span style="font-family:courier new,courier,monospace">`Entity`</span> en JPA permite representar objetos persistentes que se guardan en registros de la base de datos.

El interface <span style="font-family:courier new,courier,monospace">`EntityManager` </span>es el elemento principal de JPA para acceder a la base de datos. Tiene servicios para crear queries, crear objetos persistentes, borrarlos, etc. Las siguientes líneas de código ilustran lo anterior.

```java
...
    @PersistenceContext(unitName = "CompanyPU")
    EntityManager em;
    CompanyEntity company = em.find(CompanyEntity.class, id);
   ...
```

En la línea 3 se está declarando un  <span style="font-family:courier new,courier,monospace">EntityManager</span> llamado <span style="font-family:courier new,courier,monospace">em</span>. Luego se utiliza para buscar un objeto <span style="font-family:courier new,courier,monospace">CompanyEntity</span> dado un <span style="font-family:courier new,courier,monospace">id</span> (llave primaria) utilizando el método <span style="font-family:courier new,courier,monospace">find (línea 4)</span>. Este método, predefinido en el API de JPA, busca el registro en la base de datos en la tabla <span style="font-family:courier new,courier,monospace">COMPANYENTITY</span> utilizando el <span style="font-family:courier new,courier,monospace">id</span> dado y retorna un objeto de la clase java <span style="font-family:courier new,courier,monospace">CompanyEntity</span> que queda referenciado por la variable company<span style="font-family:courier new,courier,monospace">.</span>

<span style="font-family:courier new,courier,monospace"></span>La anotación <span style="font-family:courier new,courier,monospace">@PersistenceContext</span> es muy importante porque permite asociar el entity manager con la unidad de persistencia llamada "CompanyPU". La configuración de esta unidad de persistencia se hace por fuera del código en un archivo de configuración llamado <span style="font-family:courier new,courier,monospace">persistence.xml</span>. Allí se define la información necesaria para conectarse con la base de datos que se esté utilizando.

## ![](https://i.imgur.com/SGWYM1c.png)  <a id="21em"></a> Clases de Persistencia y el "Entity Manager"

La decisión de diseño para la capa de persistencia consiste en tener una clase de persistencia por cada entidad. Cada clase de persistencia es EJB sin estado (<span style="font-family:courier new,courier,monospace">@Stateless</span>). La lógica de la aplicación se comunica con estas clases que manipulan las entidades persistentes utilizando un Entity Manager. En el ejemplo company hay tres clases de persistencia, una por cada entidad: <span style="font-family:courier new,courier,monospace">CompanyPersistence</span>, <span style="font-family:courier new,courier,monospace">DeparmentPersistence</span> y <span style="font-family:courier new,courier,monospace">EmployeePersistence</span>. Cada clase de persistencia tiene una dependencia hacia la entidad que maneja.

Para responder a los servicios básicos CRUD, cada clase de persistencia tiene los métodos:

||Método|Parámetros|Retorno|
|:---:|:---:|:---:|:---:|
|C|create|el objeto de la entidad que se quiere persistir.|retorna el objeto que se persistió incluido el `id`(llave primaria) que la base de datos generó.|
|R|find|`id`: llave primaria de la entidad que se va a buscar.|objeto de la entidad correspondiente si la encuentra `null` si no.|
|R|finAll||retorna la colección de todos los objetos que existen en la base de datos de la entidad correspondiente.|
|U|update|el objeto de la entidad que se quiere actualizar.|el objeto actualizado.|
|D|delete|`id`: llave primaria de la entidad que se va a borrar.|void|


Una clase de persistencia puede tener muchos otros métodos adicionales al CRUD, la mayoría de estos pueden estar relacionados con consultas y cálculos sobre la base de datos. del ejemplo anterior, en la clase CompanyPersistence tenemos un método que se ocupa de devolver la entidad compañía que coincide con un nombre dado.

||Método|Parámetros|Retorno|
|:---:|:---:|:---:|:---:|
|R|findByName|`name`: nombre de la compañía que se quiere buscar.|objeto de la entidad correspondiente si la encuentra `null` si no.|



La clase <span style="font-family:courier new,courier,monospace">`EmployeePersistence` </span>puede tener métodos que devuelvan el empleado que tiene el salario más alto o el promedio de salarios de todos los empleados o el promedio de salarios por departamento o el departamento que tiene el mayor número de empleados.

Los métodos de las clases de persistencia reciben y devuelven entidades y/o valores simples. La capa de persistencia no maneja DTOs. Esto quiere decir que, en este diseño, no hay ninguna relación entre la capa de persistencia y la capa de recursos. En la mitad de los dos está la lógica de la aplicación.

Los métodos se las clases de persistencia se pueden probar de manera aislada sin los recursos o la lógica. Sólo se necesitan las clases de persistencia las clases de las entidades para realizar las pruebas.

## ![](https://i.imgur.com/SGWYM1c.png)  <a id="22transacciones"></a>Transacciones


Una transacción define una unidad lógica de trabajo que tiene éxito o no producirá ningún resultado en absoluto. Una transacción distribuida es una transacción donde, por ejemplo, clientes distintos y distribuidos en la red, acceden y actualizan la misma base de datos.

Java Transaction API (JTA) permite a las aplicaciones [JEE](https://rcasalla.gitbooks.io/libro-desarrollo-de-software/content/GLOSSARY.html#jee "Java Enterprise Edition") realizar transacciones distribuidas. Estas transacciones pueden ser:

*   Manejadas por el contenedor (Container-Managed Transactions): en este caso el desarrollador no tiene necesidad de escribir código para iniciar o terminar una transacción (commit/rollback). Cuando inicia la ejecución de un método dentro del contenedor, este se ejecuta en la transacción que esté abierta (si no hay ninguna entonces inicia una), la ejecución del método hará parte de la transacción. Se realizará un `commit` de la transacción cuando el método que la inició termine.
*   Manejadas por el Bean (Bean-Managed Transactions): en este caso el desarrollador define cuando inicia y termina una transacción. Para esto debe usar la interface`javax.transaction.UserTransaction` que tiene los servicios de creación, commit y rollback de las transacciones.



>  En nuestros ejemplos [JEE](https://rcasalla.gitbooks.io/libro-desarrollo-de-software/content/GLOSSARY.html#jee "Java Enterprise Edition") siempre hemos utilizado transacciones manejadas por el contenedor. Quiere decir que los métodos siempre se ejecutan dentro de una transacción (todo o nada). Esto incluye los métodos que utilizan `EntiyManager` para acceder y/o modificar la base de datos.


## ![](https://i.imgur.com/SGWYM1c.png) <a id="23contexto"></a>Contexto de Persistencia y ciclo de vida de las entidades


Cuando un objeto de una clase anotada con `Entity` es creado, este está en un estado que no tiene, todavía, ninguna relación con la base de datos. Cuando el objeto es persistido o cuando un objeto es obtenido de la base de datos, queda en un estado manejado por JPA. Cuando estos objetos son removidos o separados de su manejador (detach) salen del estado `Managed` por JTA.

|![Figura 4](https://i.imgur.com/EGdmMKZ.png)|
|  :--:  |
|Figura 4|

(Imagen tomada de: [ObjectDB](http://www.objectdb.com/java/jpa/persistence/managed))

El Contexto de Persistencia es el conjunto de todos los objetos (entidades) que se encuentran en el estado manejado por JTA (`Managed` en la figura). Cada `Entity Manager` tiene su propio contexto de persistencia.

A estos objetos en el contexto de persistencia les ocurre:

1.  Acceso Base de datos: Solo hay una representación en memoria para un objeto (entity) dado y si se pregunta por ese objeto y ya está en el contexto no se accede de nuevo a la base de datos.
2.  Actualizaciones automáticas: Si se cambia el valor de un atributo en uno de estos objetos, ese valor se cambiará automáticamente en la base de datos (sin necesidad de hacer una actualización explícita. Si los objetos tienen atributos que representan relaciones con otros objetos y estos atributos están anotados con el atributo `Cascade.Persist` o `Cascade.ALL`, también se actualizarán esos objetos relacionados.

## ![](https://i.imgur.com/TeVYj8m.png) <a id="24referencias"></a>Referencias y material complementario 


*   [Arquitectura JPA](http://openjpa.apache.org/builds/1.2.3/apache-openjpa/docs/jpa_overview_arch.html)

# ![](https://i.imgur.com/TxMjTBf.png) <a id="3relaciones"></a>Relaciones entre las clases


Vamos a utilizar el diagrama conceptual de la  Figura 5, para explicar cómo con JPA se define, desde las clases Java utilizando anotaciones, la correspondencia con las tablas.  

|![Figura 5](https://i.imgur.com/BtYvEPB.png)|
|  :--:  |
|Figura 5|


Cada Relación entre las clases debe anotarse de acuerdo con la semántica de la relación. Si tomamos el modelo de clases en la figura anterior, podemos ver que hay dos relaciones:

1.  La entidad `Company` tiene una relación  con la entidad `Department`:
    1.  una compañía puede tener muchos departamentos (one to many)
    2.  un departamento le pertenece a una única compañía (many to one)
2.  La entidad `Departement` tiene una relación  con la entidad `Employee`:

    1.  Un departamento tiene muchos empleados (one to many)
    2.  Un empleado trabaja para un departamento (many to one)

Podemos utilizar un diagrama de entidades para reflejar nuestras decisiones de diseño. En el siguiente diagrama mostramos la relación entre Company y Departments. En términos de las entidades, esta relación es bidireccional, es decir, hay dos relaciones que se deben definir: - una compañía puede tener muchos departamentos (one to many) y - un departamento le pertenece a una única compañía (many to one). Note que lo más importante es definir las propiedades del extremo de la relación. En el caso del extremo "<span style="font-family:courier new,courier,monospace">departments</span>" , la propiedad de cardinalidad dice <span style="font-family:courier new,courier,monospace">OneToMany</span> y que está <span style="font-family:courier new,courier,monospace">mappedBy</span>, es decir, el atributo correspondiente al otro lado se llama <span style="font-family:courier new,courier,monospace">company</span>.  El extremo "<span style="font-family:courier new,courier,monospace">departments</span>" también tiene seleccionada la opción <span style="font-family:courier new,courier,monospace">Fetch= Lazy</span> que significa que cuando cargue una compañía, no cargue al mismo tiempo los departamentos sino que lo haga "perezosamente" hasta cuando los necesite. Esto puede tener un impacto importante en el desempeño de la aplicación.  

En el caso del extremo "company", la cardinalidad es ManyToOne.

|![Figura 6](https://i.imgur.com/G8wtDWV.png)|
|  :--:  |
|Figura 6|


La relación entre <span style="font-family:courier new,courier,monospace">Department</span> y <span style="font-family:courier new,courier,monospace">Employee</span> se modela de la misma forma que la anterior. Cuando este modelo de entidades, lo llevamos  a java, los extremos se convierten en atributos de las clases. En el caso del extremo "departments" este será un atributo de la clase <span style="font-family:courier new,courier,monospace">CompanyEntity</span> que tendrá las anotaciones correspondientes de la cardinalidad y de las demás propiedades. Como este atributo es de cardinalidad OneTomany, su tipo de dato debe ser una colección: <span style="font-family:courier new,courier,monospace">Collection<span style="color:#333333"><</span>DepartmentEntity<span style="color:#333333">></span></span> . Veamos el código: 

```java
@javax.persistence.Entity
public class CompanyEntity implements java.io.Serializable
{
    private static final long serialVersionUID = 1L;

    @javax.persistence.Id
    private Long id;

    private String name;

    @javax.persistence.OneToMany(
        mappedBy = "company",
        fetch = javax.persistence.FetchType.LAZY
    )
    Collection<DepartmentEntity> departments;

    public void setName(String name) {
        this.name = name;
    }

    public String getName() {
        return this.name;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public Long getId() {
        return this.id;
    }

    public void setDepartments(Collection<DepartmentEntity> departments) {
        this.departments = departments;
    }

    public Collection<DepartmentEntity> getDepartments() {
        return this.departments;
    }

}
```


En la clase <span style="font-family:courier new,courier,monospace">DepartmenEntity</span> debe obligatoriamente definirse el atributo "company" al que se hace referencia en la anotación <span style="font-family:courier new,courier,monospace">OneToMany (ver línea 13 en el código anterior). </span>Podemos ver el código de la clase <span style="font-family:courier new,courier,monospace">DepartmentEntity</span> para ver cómo se definió el atributo <span style="font-family:courier new,courier,monospace">company</span> y también para ver cómo se define el extremo que relaciona <span style="font-family:courier new,courier,monospace">Department</span> con <span style="font-family:courier new,courier,monospace">Employee</span>, en este caso llamado <span style="font-family:courier new,courier,monospace">employees</span>: 

```java
@javax.persistence.Entity
public class DepartmentEntity implements java.io.Serializable
{
    private static final long serialVersionUID = 1L;

    @javax.persistence.Id
    private Long id;

    private String name;

    @javax.persistence.ManyToOne(
    )
    Company company;
    @javax.persistence.OneToMany(
        mappedBy = "department", 
        fetch = javax.persistence.FetchType.LAZY
    )
    Collection<EmployeeEntity> employees;

    public void setId(Long id) {
        this.id = id;
    }

    public Long getId() {
        return this.id;
    }

    public void setName(String name) {
        this.name = name;
    }  

    public String getName() {
        return this.name;
    }

    public void setCompany(Company company) {
        this.company = company;
    }

    public Company getCompany() {
        return this.company;
    }

    public void setEmployees(Collection<EmployeeEntity> employees) { 
        this.employees = employees;
    }

    public Collection<EmployeeEntity> getEmployees() {
        return this.employees;
    }
}

```


La línea 14 tienen la definición del atributo <span style="font-family:courier new,courier,monospace">company</span> que tiene una anotacion <span style="font-family:courier new,courier,monospace">@ManyToOne</span>. La línea 19 tiene la definición del atributo <span style="font-family:courier new,courier,monospace">employees</span>, que es una coleción de <span style="font-family:courier new,courier,monospace">EmployeeEntity</span> y que tiene una anotación <span style="font-family:courier new,courier,monospace">OneToMany.</span>

## ![](https://i.imgur.com/SGWYM1c.png) <a id="21tomany"></a>Relaciones OneToMany, ManyToMany

Sirven para anotar atributos cuyo tipo es una colección de objetos de alguna clase anotada con @Entity.

|Anotación|Descripción|Atributos|
|:---:|:---:|:---:|
|OneToMany|Se aplica sobre un atributo que representa una relación que indica que el objeto fuente, es decir el objeto de la clase que tiene el atributo, tiene una colección (many) de objetos de la clase del destino.|`mappedBy`: Indica el nombre del atributo en el destino que representa la relación inversa.|
|||`cascade`: Permite definir si las operaciones sobre la fuente se propagarán al destino. Por ejemplo si se borra la fuente que se borren los destinos.|
|||`fetch`: puede tener dos valores `Lazy`para indicar que los destinos no se cargan sino hasta cuando se necesitan o `Eagear` para indicar que los destinos se cargan al mismo tiempo con la fuente.|
|||`orphanRemoval`: no puede haber ningún objeto destino de esta relación que no tenga fuente.|


## ![](https://i.imgur.com/SGWYM1c.png) <a id="22toone"></a> Relaciones OneToOne y ManyToOne


Sirven para anotar atributos cuyo tipo es una clase anotada con `@Entity`.

Una relación `OneToOne` en Java es cuando el objeto origen tiene un atributo que hace referencia a otro objeto destino. Las relaciones en Java y JPA son unidireccionales, es decir, si un objeto origen hace referencia a un objeto destino no existe ninguna garantía de que el objeto destino también tenga una relación hacia el objeto origen, a menos que la relación inversa sea definida explícitamente. Esto es diferente en una base de datos relacional, en el que las relaciones se definen a través de llaves foráneas y las consultas, en ambos sentidos, se pueden realizar utilizando estas llaves.

### Las tablas del ejemplo Company

JPA construye el siguiente esquema de base de datos a partir de las anotaciones definidas en los atributos de las clases que representan las relaciones. 

|![Figura 7](https://i.imgur.com/2Gv3ZEz.png)|
|  :--:  |
|Figura 7|


Dentro de `Netbeans` en la base de datos `Derby` tenemos la estructura relacional:

|![Figura 8](https://i.imgur.com/bNLhm3h.png)|
|  :--:  |
|Figura 8|


# ![](https://i.imgur.com/TxMjTBf.png)  <a id="3pruebas"></a> Pruebas de la Persistencia


El propósito de las pruebas de persistencia es probar, de manera aislada sin pasar por las otras capas de la aplicación, una clase de persistencia. De acuerdo con nuestras convenciones de nombre una clase `XYZPersistence`, donde XYZ corresponde al nombre del recurso.

En este ejemplo se trata de probar `EditorialPersistence`.

Las pruebas de persistencia propiamente dichas son programadas utilizando Junit. Es decir habrá un método de prueba por cada método en la clase `EditorialPersistence`.

En la siguiente figura se muestra los métodos que se deben probar de `EditorialPersistence`(`createEditorial`, `deleteEditorial`, `findByName`) y los métodos que están definidos en `EditorialPersistenceTest` (`createEditorialTest`, `deleteEditorialTest`, `findByNameTest`).

|![Pruebas EditorialPersistencia Figura 1](https://i.imgur.com/9tH0Jrv.png)|
|  :--:  |
|Figura 1|



La estrategia general para cada método de la clase de persistencia consiste en:

1.  crear datos aleatorios para guardar en la base de datos,
2.  invocar los métodos que se van a probar y
3.  verificar, con el `assert` de junit, si en la base de datos efectivamente se hicieron los cambios utilizando un `entity manager` independiente de los métodos que se están probando.
4.  al iniciar cada método de prueba, se borra lo que hay en la base de datos, en este caso en la tabla `EDITORIALENTITY`.

## <a id="31escenario"></a> Escenarios de las pruebas

Para construir los escenarios de las pruebas de persistencia utilizamos la siguiente estrategia:

> Antes de cada prueba, se borra lo que haya en las tablas de la base de datos relacionados con la prueba y se recrean nuevos datos con valores aleatorios utilizando Podam.

Para borrar la base de datos, crear directamente registros o hacer un query directo, es decir sin utilizar nuestros métodos, debemos manejar las transacciones y utilizar un Entity Manager de la clase de pruebas. Para esto, declaramos en la clase, la transacción y el Entity Manager:

        @Inject
        UserTransaction utx;

        @PersistenceContext
        private EntityManager em;

## <a id="32configurar"></a>Configurar las pruebas

Para poder probar el código que estamos haciendo, debemos desplegarlo dentro de un servidor de aplicaciones y hacer que las pruebas junit se ejecuten desde allí. Para lograr esto, utilizamos un framework llamado `Arquillian`que nos facilita:

*   Crear un empaquetado (en este caso un jar) con las clases que vamos a probar.
*   Desplegar ese empaquetado en un contenedor embebido (payara embebido). Embebido significa que al lanzar la prueba, Arquillian se ocupa de ejecutar un "pequeño" payara donde se va a desplegar el empaquetado que queremos.
*   Una vez que se termine la ejecución de todas las pruebas, Arquillian se ocupa de apagar el payara que había iniciado.

Para usar esos servicios nosotros debemos en nuestra clase de pruebas:

*   Anotar la clase con Arquillian
```java
	@RunWith(Arquillian.class)
    public class EditorialPersistenceTest {
    ...
    }
```  

*   Definir un método para que construya lo que se va a desplegar:
```java
	@Deployment
        public static JavaArchive createDeployment() {
            return ShrinkWrap.create(JavaArchive.class)
                    .addPackage(EditorialEntity.class.getPackage())
                    .addPackage(EditorialPersistence.class.getPackage())
                    .addAsManifestResource("META-INF/persistence.xml", "persistence.xml")
                    .addAsManifestResource("META-INF/beans.xml", "beans.xml");
       }
```
   

El método devuelve un jar, `JavaArchive`, y utiliza el método `ShrinkWrap.create` que provee la librería de Arquilian para hacerlo.


# ![](https://i.imgur.com/TxMjTBf.png)  <a id="taller"></a> Taller de creación de pruebas básicas de persistencia


Se espera que ud. haya leído y entendido [Persistencia con JPA](https://rcasalla.gitbooks.io/libro-desarrollo-de-software/content/libro/temas/t_logicaypersistencia/lyp_persistencia.html) y los detalles sobre la estrategia de las pruebas de persistencia que se encuentran en [Pruebas de Persistencia](https://rcasalla.gitbooks.io/libro-desarrollo-de-software/content/libro/temas/t_pruebas/prue_pruebasdepersistencia.html) antes de realizar el taller..


En este taller implementaremos las pruebas unitarias de la capa de persistencia. Vamos a realizar paso a paso la configuración de las pruebas, el código, la ejecución y la interpretación de los resultados.

Se espera que ud. realice este taller sobre el código de su proyecto. Cada integrante de grupo deberá crear las pruebas de persistencia de las entidades que han estado en sus casos de uso. Por favor utilice una de sus clases de persistencia para realizar el taller. Vamos a suponer que en su proyecto Ud. cuenta con la clase `XYZEntity` y la clase correspondiente de la persistencia `XYZPersistence`.


Estas pruebas utilizan varios frameworks y librerías: `JUnit`, `Arquillian`, `Podam`. Las explicaciones de estas herramientas pueden ser encontradas en el enlace siguiente: [herramientas para automatización de pruebas](https://csw-uniandes.gitbooks.io/isis2603-desarrollo-de-software-en-equipos/content/temas/pruebas/herramientasparaautomatizaciondepruebas.html).

Es importante tener claro la configuración que debe tener el proyecto antes de poder construir las pruebas.

## ![](https://i.imgur.com/SGWYM1c.png)  I. Configuración de la Base de datos para pruebas

Dado que las pruebas van a utilizar una base de datos, se recomienda crear un archivo `persistence.xml` que defina una base de datos distinta a la de la ejecución normal de la aplicación. En este ejemplo vamos a crear una base de datos utilizando el manejador de base de datos `Derby` que trae por defecto el contenedor sobre el que vamos a desplegar las pruebas (`Glassfish Embedded`).

Dado que este archivo sólo será usado para pruebas, debemos ubicarlo en el proyecto dentro de la carpeta de los recursos de las pruebas: `src/test/resources/META-INF`.

En este archivo estamos definiendo que:

1.  Asociado con la unidad de persistencia llamada `"NombreProyectoPU"` se creará una base de datos:
2.  Nombre: `jdbcTest`
3.  host y puerto: se ejecutará en: `localhost:1527`
4.  el login y password del usuario para la base de datos es en ambos casos `"APP"`
5.  La base de datos es`derby`.
6.  `eclipselink` es la implementación de `JPA`.
7.  Las transacciones van a ser manejadas por el contenedor `transaction-type="JTA"`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence version="2.0" xmlns="http://java.sun.com/xml/ns/persistence" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd">
	<persistence-unit name="XYZPU" transaction-type="JTA">
	<provider>org.eclipse.persistence.jpa.PersistenceProvider</provider>
	<exclude-unlisted-classes>false</exclude-unlisted-classes>
	<shared-cache-mode>NONE</shared-cache-mode>
	<properties>
		<property name="eclipselink.ddl-generation" value="drop-and-create-tables"/>
		<property name="eclipselink.target-database" value="Derby"/>
		<property name="javax.persistence.jdbc.driver" value="org.apache.derby.jdbc.ClientDriver"/>
		<property name="javax.persistence.jdbc.url" value="jdbc:derby://localhost:1527/jdbTest"/>
		<property name="javax.persistence.jdbc.user" value="APP"/>
		<property name="javax.persistence.jdbc.password" value="APP"/>
		<property name="eclipselink.logging.level" value="FINE"/>
		<property name="eclipselink.logging.parameters" value="true"/>
	</properties>
	</persistence-unit>
</persistence>
```

## ![](https://i.imgur.com/SGWYM1c.png) II. Pasos del taller

### Elementos en común de las pruebas


Cada una de las pruebas unitarias para la capa de persistencia, es decir las que están asociadas con un archivo de manejo de persistencia, tienen los siguientes elementos en común:

*   Se crea un despliegue independiente en en el contenedor en el que se ejecutarán las pruebas. De esta manera se asegura que las pruebas utilizan únicamente aquellas clases o paquetes que se añaden explícitamente y que participan en lo que se está probando.
*   Los métodos de prueba se ejecutan dentro de dicho contenedor y tienen acceso al mismo contexto del contenedor. Con esto se puede preparar el ambiente antes de la ejecución de las pruebas, por ejemplo, para definir los datos iniciales en la base de datos de pruebas.

### Pasos

1.  Primero vamos a crear el archivo inicial de pruebas donde:
2.  Se ha incluido la lógica para el despliegue de las pruebas
3.  Hay un método de prueba por cada método de la clase que se va a probar. En la primera versión todos estos métodos sólo tienen una instrucción de falla de la prueba.
4.  Se definió la lógica de creación de los datos de prueba
5.  Al ejecutar el archivo de pruebas debe salir la ventana de _junit_ roja indicando que todas las pruebas fallaron.
6.  En la segunda iteración completamos:
7.  La lógica de cada uno de los métodos de prueba
8.  Al implementar la clase que se está probando se ejecutará paso a paso las pruebas para ir verificando el correcto comportamiento de la persistencia.

#### ![](https://i.imgur.com/wV3NTaH.png?2) 1\. Completar código
---

**Crear una entidad XYZEntity en la base de datos**

```java
@Test
public void createXYZEntityTest() {
    PodamFactory factory = new PodamFactoryImpl();
    XYZEntity newEntity = factory.manufacturePojo(XYZEntity.class);
    XYZEntity result = persistence.create(newEntity);

    Assert.assertNotNull(result);
    XYZEntity entity = em.find(XYZEntity.class, result.getId());
    Assert.assertNotNull(entity);
    Assert.assertEquals(newEntity.getName(), entity.getName());
}
 
```
| Línea | Detalle |
|:---:|:---|
|3|Crea una fábrica para construir objetos aleatorios|
|4|Utiliza la fábrica para construir un objeto aleatorio de la clase `XYZEntity`|
|6|Invoca el método que se está probando: crear la entidad en la base de datos utilizando el método `create` de la clase `persistence`.|
||El método recibe de argumento la entidad que va a crear y retorna la entidad que creó.|
||Esta entidad que retorna trae el valor del `id` que la base de datos le asignó.|
|8|Verifica que el resultado no sea `null`|
|9|Utiliza el manejador de persistencia para hacer un `find` en la base de datos con el `id`que retornó el método de creación.|
|10|Verifica que el objeto exista en la base de datos|
|11|Compara si el nombre del objeto que se persiste es el mismo del que se trajo con el manejador de persistencia|


#### ![](https://i.imgur.com/SGWYM1c.png) Obtener la lista de entities de la base de datos


```java
@Test
public void getXYZsTest() {
    List<XYZEntity> list = persistence.findAll();
    Assert.assertEquals(data.size(), list.size());
    for (XYZEntity ent : list) {
        boolean found = false;
        for (XYZEntity entity : data) {
            if (ent.getId().equals(entity.getId())) {
                found = true;
            }
        }
        Assert.assertTrue(found);
    }
}
```

| Línea | Detalle |
|:---:|:---|
||Antes de esta método se ejecutó el método anotado con `@Before insertData()` que creó 3 entities en la base de datos. Estas entities están en una lista llamada `data`.|
|3|Invoca el método que se está probando: obtener todas las entidades de la base de datos utilizando el método `findAll()` de la clase `persistence`.|
|4|Verifica que el tamaño de la colección resultado sea el mismo que el tamaño de la colección inicial `data`.|
|5|Por cada elemento en la lista compara el `id` con el `id` del correspondiente en la colección `data`|



#### ![](https://i.imgur.com/SGWYM1c.png) Obtener una entidad xyxEntity de la base de datos


```java
@Test
public void getXYZTest() {
    XYZEntity entity = data.get(0);
    XYZEntity newEntity = persistence.find(entity.getId());
    Assert.assertNotNull(newEntity);
    Assert.assertEquals(entity.getName(), newEntity.getName());
}
```

| Línea | Detalle |
|:---:|:---|
||Antes de esta método se ejecutó el método anotado con `@Before insertData()` que creó 3 entities en la base de datos. Estas entities están en una lista llamada `data`.|
|3|La variable `entity` apunta a la primera entitie de la lista `data`.|
|4|Invoca el método que se está probando: obtener una entidad de la base de datos utilizando el método `find(id)` de la clase `persistence`.|
||El método recibe de argumento el id de la entity que se va a buscar. En este caso es el del primer elemento de la lista creada en `data`, esto es, `entity.getId()`.|
|5|Verifica que la entidad que retornó no sea `null`.|
|6|Verifica que el nombre de la entidad que trajo es el mismo de `entity`.|


#### ![](https://i.imgur.com/SGWYM1c.png) Obtener una entity de la base de datos dado su nombre


```java
@Test
public void getXYZByNameTest() {
    XYZEntity entity = data.get(0);
    XYZEntity newEntity = persistence.findByName(entity.getName());
    Assert.assertNotNull(newEntity);
    Assert.assertEquals(entity.getName(), newEntity.getName());
}
```

| Línea | Detalle |
|:---:|:---|
||Antes de esta método se ejecutó el método anotado con `@Before insertData()` que creó 3 entities en la base de datos. Estas entities están en una lista llamada `data`.|
|3|La variable `entity` apunta a la primera entitie de la lista `data`.|
|4|Invoca el método que se está probando: obtener una entidad de la base de datos utilizando el método `findByName(name)` de la clase `persistence`.|
||El método recibe de argumento el id de la entity que se va a buscar. En este caso es el del primer elemento de la lista creada en `data`, esto es, `entity.getName()`.|
|5|Verifica que la entidad que retornó no sea null.|
|6|Verifica que el nombre de la entidad que trajo es el mismo de `entity`.|


#### ![](https://i.imgur.com/SGWYM1c.png) Actualizar una entity de la base de datos

```java
@Test
public void updateXYZTest() {
    XYZEntity entity = data.get(0);
    PodamFactory factory = new PodamFactoryImpl();
    XYZEntity newEntity = factory.manufacturePojo(XYZEntity.class);

    newEntity.setId(entity.getId());

    persistence.update(newEntity);

    XYZEntity resp = em.find(XYZEntity.class, entity.getId());

    Assert.assertEquals(newEntity.getName(), resp.getName());
}
```

| Línea | Detalle |
|:---:|:---|
||Antes de esta método se ejecutó el método anotado con `@Before insertData()` que creó 3 entities en la base de datos. Estas entities están en una lista llamada `data`.|
|3|La variable `entity` apunta a la primera entitie de la lista `data`.|
|4|Utiliza la fábrica para construir un objeto aleatorio de la clase `XYZEntity` llamado `newEntity`|
|5|Al nuevo objeto le asigna el `id` del objeto que se va a actualizar|
|7|Invoca el método que se está probando: actualizar una entidad de la base de datos utilizando el método `update` de la clase `persistence`.|
||El método recibe de argumento la nueva entidad.|
|9|Obtiene el objeto actualizado.|
|11|Verifica con el nombre que el objeto se actualizó.|


#### ![](https://i.imgur.com/SGWYM1c.png)  Borrar una entity de la base de datos


```java
@Test
public void deleteXYZTest() {
    XYZEntity entity = data.get(0);
    persistence.delete(entity.getId());
    XYZEntity deleted = em.find(XYZEntity.class, entity.getId());
    Assert.assertNull(deleted);
}
```

| Línea | Detalle |
|:---:|:---|
||Antes de esta método se ejecutó el método anotado con `@Before insertData()` que creó 3 entities en la base de datos. Estas entities están en una lista llamada `data`.|
|3|La variable `entity` apunta a la primera entitie de la lista `data`.|
|5|Invoca el método que se está probando: borrar una entidad de la base de datos utilizando el método `delete` de la clase `persistence`.|
|6|Trata de obtener la entidad borrada|
|7|Verifique que el resultado sea null|






## ![](https://i.imgur.com/SGWYM1c.png)  Taller de creación de pruebas básicas de persistencia


![Figura 2](https://i.imgur.com/OpurTM6.png)

Figura 2

Sobre el proyecto del backend crear un archivo seleccionado la categoría “Unit Test” y el tipo de archivo “Test for Existing Class”

![Figura 3](https://i.imgur.com/uk6Iqac.png)

Figura 3

1.  Seleccionar la clase de la persistencia para la que se va a crear las pruebas. En este caso es CompanyPersistence.java
2.  Verifique el lugar y el nombre de la clase que se va a crear.
3.  No seleccione “Default methods Body”

![Figura 4](https://i.imgur.com/1LomgRZ.png)

Figura 4

En cada uno de los métodos anotados con @TEST agregue la instrucción:

> fail("nombre del método");

![Figura 5](https://i.imgur.com/jOce7f8.png)

Figura 5

Sobre el archivo de pruebas creado seleccione la opción Test File

![Figura 6](https://i.imgur.com/AQBflgc.png)

Figura 6

El resultado es Rojo e indica que todos los tests fallaron.



## ![](https://i.imgur.com/SGWYM1c.png)  Anotar la clase de pruebas con
---

> @RunWith(Arquillian.class)

Importar:

> import org.jboss.arquillian.junit.Arquillian;
> 
> import org.junit.runner.RunWith;

Definir el método de la construcción del jar que contiene las clases que se van a probar. Este debe:

*   Estar anotado por @Deployment
*   Retornar un JavaArchive
*   Incluir todos los archivos que se necesitan para las prueba.

Se debe importar:

> import org.jboss.arquillian.container.test.api.Deployment;
> 
> import org.jboss.shrinkwrap.api.ShrinkWrap;
> 
> import org.jboss.shrinkwrap.api.spec.JavaArchive;


```java
import co.edu.uniandes.csw.company.entities.XYZEntity;
import org.jboss.arquillian.container.test.api.Deployment;
import org.jboss.arquillian.junit.Arquillian;
import org.jboss.shrinkwrap.api.ShrinkWrap;
import org.jboss.shrinkwrap.api.spec.JavaArchive;
import org.junit.After;
import org.junit.AfterClass;
import org.junit.Before;
import org.junit.BeforeClass;
import org.junit.Test;
import static org.junit.Assert.*;
import org.junit.runner.RunWith;


@RunWith(Arquillian.class)
public class XYZPersistenceTest {
 /**
     *
     * @return Devuelve el jar que Arquillian va a desplegar en el Glassfish
     * embebido. El jar contiene las clases de XYZ, el descriptor de la
     * base de datos y el archivo beans.xml para resolver la inyección de
     * dependencias.
     */
    @Deployment
    public static JavaArchive createDeployment() {
        return ShrinkWrap.create(JavaArchive.class)
                .addPackage(XYZEntity.class.getPackage())
                .addPackage(XYZPersistence.class.getPackage())
                .addAsManifestResource("META-INF/persistence.xml", "persistence.xml")
                .addAsManifestResource("META-INF/beans.xml", "beans.xml");
    }

    public XYZPersistenceTest() {
    }

    @BeforeClass
    public static void setUpClass() {
    }

    @AfterClass
    public static void tearDownClass() {
    }

    @Before
    public void setUp() {
    }

    @After
    public void tearDown() {
    }

    /**
     * Test of find method, of class XYZPersistence.
     */
    @Test
    public void testFind() throws Exception {
        fail("testFind");
    }

    /**
     * Test of findByName method, of class XYZPersistence.
     */
    @Test
    public void testFindByName() throws Exception {
        fail("testFindByName");
    }

    /**
     * Test of findAll method, of class XYZPersistence.
     */
    @Test
    public void testFindAll() throws Exception {
        fail("testFindAll");
    }

    /**
     * Test of create method, of class XYZPersistence.
     */
    @Test
    public void testCreate() throws Exception {
         fail("testCreate");
    }

    /**
     * Test of update method, of class XYZPersistence.
     */
    @Test
    public void testUpdate() throws Exception {
        fail("testUpdate");
    }

    /**
     * Test of delete method, of class XYZPersistence.
     */
    @Test
    public void testDelete() throws Exception {
         fail("testDelete");
    }

}
```

Declarar las variables que se requieren para las pruebas e importar los paquetes necesarios:

1.  `persistence`: es el objeto de la clase que se va a probar. El contenedor inyectará una instancia de esta clase.
2.  `em`: un EntityManager para verificar los datos directamente sobre la base de datos
3.  `utx`: un UserTransactions para manipular los datos directamente sobre la base de datos
4.  `data`: este arreglo contendrá el conjunto de datos de prueba

```java
/**
     * Inyección de la dependencia a la clase XYZPersistence cuyos métodos
     * se van a probar.
     */
    @Inject
    private XYZPersistence persistence;

    /**
     * Contexto de Persistencia que se va a utilizar para acceder a la Base de
     * datos por fuera de los métodos que se están probando.
     */
    @PersistenceContext
    private EntityManager em;

    /**
     * Variable para martcar las transacciones del em anterior cuando se
     * crean/borran datos para las pruebas.
     */
    @Inject
    UserTransaction utx;

     /**
     *
     */
    private List<XYZEntity> data = new ArrayList<XYZEntity>();
```

Este método `setUp` anotado con `@Before` se ejecutará antes de cada prueba.

1.  Llama `clearData()` que Borra los datos en la base de datos directamente utilizando el `EntityManager`y la `UserTransaction`
2.  Llama `insertData()` que Crea nuevos datos

```java
@Before
    public void setUp() {
        try {
            utx.begin();
            em.joinTransaction();
            clearData();
            insertData();
            utx.commit();
        } catch (Exception e) {
            e.printStackTrace();
            try {
                utx.rollback();
            } catch (Exception e1) {
                e1.printStackTrace();
            }
        }
    }
```

1.  Llama `clearData()` que Borra los datos en la base de datos directamente utilizando el EntityManager y la UserTransaction
2.  Llama `insertData()` que Crea nuevos datos .
    1.  Los nuevos datos son creados utilizando Podam quien crea datos aleatorios.
    2.  Los datos que se crean son de la clase `XYZEntity`.

```java
private void clearData() {
        em.createQuery("delete from XYZEntity").executeUpdate();
    }


 private void insertData() {
        PodamFactory factory = new PodamFactoryImpl();
        for (int i = 0; i < 3; i++) {
            XYZEntity entity = factory.manufacturePojo(XYZEntity.class);

            em.persist(entity);
            data.add(entity);
        }
    }
```

---
Este libro fue creado para el curso ISIS2603 Desarrollo de Sw en Equipos en la Universidad de los Andes. © Desarrollado por Rubby Casallas con la colaboración de César Forero, Kelly Garcés y Jaime Chavarriaga. Universidad de los Andes, Bogotá, Colombia. 2019

``