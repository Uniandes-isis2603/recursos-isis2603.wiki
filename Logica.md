### Lógica

La lógica es la capa encargada de realizar la conexión entre la API y la persistencia; es la encargada de procesar las reglas de negocio, y además tiene como responsbilidad crear las asociaciones entre las clases.

Todas las clases en la lógica serán EJB sin estado, por tanto se anotan con _@Stateless_.

```java
@Stateless
public class CityLogic
```

Se incluye un Logger para registar los eventos.

```java
private static final Logger LOGGER = Logger.getLogger(CityLogic.class.getName());
```

También debe crease una inyección de dependencias de la persistencia.

```java
@Inject
private CityPersistence cityPersistence;
```

Para cada una de las operaciones en persistencia se debe crear un método en la lógica.

En este caso, se ejemplificará el método _createCity_.

El método para crear ciudad recibe una entidad, y retorna una nueva entidad la cual contiene el id generado por la base de datos. En este método también se comprueba una regla de negocio en la que se garantiza que no se puedan crear dos ciudades con el mismo nombre. Si esto llega a suceder, se lanza una excepción.

```java
/**
* Se encarga de crear una ciudad en la base de datos.
*
* @param cityEntity Objeto de CityEntity con los datos nuevos
* @return Objeto de CityEntity con los datos nuevos y su ID.
*/

public CityEntity createCity(CityEntity cityEntity) throws BusinessLogicException{
    LOGGER.log(Level.INFO, "Inicia proceso de creación de la ciudad");
    if(cityPersistence.findByName(cityEntity.getName()) != null){
        throw new BusinessLogicException ("Ya existe una ciudad con el nombre " + city.getName());
    }
    CityEntity newCityEntity = cityPersistence.create(cityEntity);
    LOGGER.log(Level.INFO, "Termina proceso de creación de la ciudad");
    return newCityEntity;
}
```