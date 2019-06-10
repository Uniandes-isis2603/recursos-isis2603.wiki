### Lógica

La lógica es la capa encargada de realizar la conexión entre la API y la persistencia; además es la encargada de procesar las reglas de negocio.

Todas las clases en la lógica serán EJB sin estado, por tanto se anotan con _@Stateless_.

```java
@Stateless
public class CityLogic
```

También debe crease una inyección de dependencias de la persistencia.

```java
@Inject
private CityPersistence persistence;
```

Para cada una de las operaciones en persistencia se debe crear un método en la lógica.

En este caso, se ejemplificará el método _createCity_.

El método para crear ciudad recibe una entidad, y retorna una nueva entidad la cual contiene el id generado por la base de datos. En este método también se comprueba una regla de negocio en la que se garantiza que no se puedan crear dos ciudades con el mismo nombre. Si esto llega a suceder, se lanza una excepción.

```java
public CityEntity createCity(CityEntity cityEntity) throws BusinessLogicException{
    
    if(persistence.findByName(cityEntity.getName()) != null){
        throw new BusinessLogicException ("Ya existe una ciudad con el nombre " + city.getName());
    }
    CityEntity newCityEntity = persistence.create(cityEntity);
    return newCityEntity;
}
```

Nótese que en el método anterior se está llamando al método de la persistencia denominado _findByName_, el cual recibe el nombre de la ciudad a consultar, y retorna la ciudad con ese nombre, o null, en el caso de que no exista una coincidencia. Un ejemplo del contenido de ese método puede consultarse en [este enlace](FindByName).