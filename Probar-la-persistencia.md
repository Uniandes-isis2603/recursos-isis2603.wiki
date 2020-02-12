### Prueba de persistencia

Para realizar la prueba de persistencia, se debe crear una nueva clase, en este caso la clase _CityPersistenceTest_, la cual se agrega al paquete _Test/Persistence_.

Se inicia anotando la clase con `@RunWith(Arquillian.class)`

```java
@RunWith(Arquillian.class)
public class CityPersistenceTest 
```

A continuación se debe hacer uso de una inyección de dependencia de la clase _CityPersistence_. Eso se realiza para dejar que el contenedor de EJB sea quien se encargue del ciclo de vida del objeto.

```java
@Inject
private CityPersistence cityPersistence;
```

Luego se define el entity manager:

```java
@PersistenceContext
private EntityManager em;
```

El siguiente paso es definir un manejador para la transacción:

```java
@Inject
UserTransaction utx;
```

Para la carga inicial de los datos, se define una lista auxiliar de entidades:

```java
private List<CityEntity> data = new ArrayList<>();
```

Luego, se incluye un método _createDeployment_ que se encargará de hacer el despliegue de la aplicación. Este método se debe anotar con _@Deployment_.

```java
@Deployment
public static JavaArchive createDeployment() {
    return ShrinkWrap.create(JavaArchive.class)
            .addPackage(CityEntity.class.getPackage())
            .addPackage(CityPersistence.class.getPackage())
            .addAsManifestResource("META-INF/persistence.xml", "persistence.xml")
            .addAsManifestResource("META-INF/beans.xml", "beans.xml");
}
```
Antes de ejecutar la prueba se requiere iniciar una transacción, limpiar los datos que puedan existir en la tabla _CityEntity_, insertar datos de prueba y hacer _commit_ a la transacción. Para ello se incluye un método _configTest_, anotado con _@Before_.

```java
@Before
public void configTest() {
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

/**
    * Limpia las tablas que están implicadas en la prueba.
*/
private void clearData() {
    em.createQuery("delete from CityEntity").executeUpdate();
}

/**
    * Inserta los datos iniciales para el correcto funcionamiento de las
    * pruebas.
*/
private void insertData() {
    PodamFactory factory = new PodamFactoryImpl();
    for (int i = 0; i < 3; i++) {
        CityEntity entity = factory.manufacturePojo(CityEntity.class);

        em.persist(entity);
        data.add(entity);
    }
}
```
A continuación se definen las pruebas para crear una ciudad, obtener la lista de ciudades, consultar los datos de una ciudad en particular, actualizar una ciudad y eliminar una ciudad.

En la creación de una nueva ciudad se debe garantizar (i) que el resultado de la persistencia de la entidad no sea null, (ii) que cuando se consulte esa nueva entidad creada exista un resultado en la base de datos, y (iii) que el atributo _name_ de la entidad creada con la entidad persistida sea el mismo.

```java
@Test
public void createCityTest() {
    PodamFactory factory = new PodamFactoryImpl();
    CityEntity newEntity = factory.manufacturePojo(CityEntity.class);
    CityEntity result = cityPersistence.create(newEntity);

    Assert.assertNotNull(result);

    CityEntity entity = em.find(CityEntity.class, result.getId());

    Assert.assertEquals(newEntity.getName(), entity.getName());
}
```

Para la consulta de todos los autores, se llama al método _findAll_ de la persistencia. Lo primero que debe comprobarse es que el tamaño de la lista auxiliar sea igual al tamaño de la lista devuelto por la persistencia. Luego se comprueba que cada item de la lista auxiliar tenga su equivalente en la persistencia. 

```java
/**
    * Prueba para consultar la lista de ciudades.
    */
@Test
public void getCitiesTest() {
    List<CityEntity> list = cityPersistence.findAll();
    Assert.assertEquals(data.size(), list.size());
    for (CityEntity ent : list) {
        boolean found = false;
        for (CityEntity entity : data) {
            if (ent.getId().equals(entity.getId())) {
                found = true;
            }
        }
        Assert.assertTrue(found);
    }
}
```

En la siguiente prueba se determina si es posible consultar la información de una ciudad en particular. Para ello, se obtiene la primera ciudad de la lista auxiliar, luego se busca esa ciudad en la base de datos y el resultado no debe ser nulo. También se comprueba que el atributo _name_ sea igual tanto en el objeto de la lista auxiliar como en el objeto encontrado en la base de datos.

```java
/**
    * Prueba para consultar una ciudad.
    */
@Test
public void getCityTest() {
    CityEntity entity = data.get(0);
    CityEntity newEntity = cityPersistence.find(entity.getId());
    Assert.assertNotNull(newEntity);
    Assert.assertEquals(entity.getName(), newEntity.getName());
}
```

En la actualización de una ciudad se obtiene la primera entidad de la lista auxiliar, luego se crea una nueva entidad a la cual se le asigna el id de la ciudad en la lista auxiliar. Esta nueva entidad se persiste en la base de datos. Finalmente se comprueba si la entidad creada es la misma que está actualizada en la base de datos.

```java
/**
    * Prueba para actualizar una ciudad.
    */
@Test
public void updateCityTest() {
    CityEntity entity = data.get(0);
    PodamFactory factory = new PodamFactoryImpl();
    CityEntity newEntity = factory.manufacturePojo(CityEntity.class);

    newEntity.setId(entity.getId());

    cityPersistence.update(newEntity);

    CityEntity resp = em.find(CityEntity.class, entity.getId());

    Assert.assertEquals(newEntity.getName(), resp.getName());
}
```

En la eliminación de una ciudad, se obtiene una ciudad de la lista auxiliar. Con ese id, se llama a la persistencia para hacer la eliminación, y luego debe comprobarse que esa ciudad ya no exista en la base de datos.

```java
/**
    * Prueba para eliminar una ciudad.
    */
@Test
public void deleteAuthorTest() {
    AuthorEntity entity = data.get(0);
    authorPersistence.delete(entity.getId());
    AuthorEntity deleted = em.find(AuthorEntity.class, entity.getId());
    Assert.assertNull(deleted);
}
```
