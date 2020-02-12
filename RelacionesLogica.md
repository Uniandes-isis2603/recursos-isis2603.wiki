### Relaciones en la lógica

Tomando como referencia el ejemplo usado en la persistencia, se tienen dos entidades: Ciudad (City) y Ciudadano (Citizen). Ambas entidades están relacionadas por una asociación OneToOne.

Ahora, requerimos persistir la asociación entre esas dos entidades. Para esto debemos tener en cuenta en cuál entidad está indicado el atributo `mappedBy` en la anotación `@OneToOne`.

```java
@Entity
public class CitizenEntity extends BaseEntity implements Serializable
{
    private String name;
    
    private String address;

    @PodamExclude  
    @OneToOne(
        mappedBy = "mayor",
    	fetch = FetchType.LAZY
    )
    private CityEntity manage;

    //...
}
```

Para el ejemplo anterior, quien tiene el atributo `mappedBy` es la clase `CitizenEntity`. Por tanto, será siempre la entidad `City` la que se encargue de agregar el `Citizen`.

En ese orden de ideas, podemos usar varias estrategias:

#### Estrategia 1

Modificar la clase _CityLogic_ y agregar un método _addCitizen_

```java
public CityEntity addCitizen(Long citizenId, Long cityId ) {
    LOGGER.log(Level.INFO, "Inicia proceso de asociarle una ciudad al ciudadano con  id = {0}", citizenId);
    CityEntity cityEntity = cityPersistence.find(cityId);
    CitizenEntity citizenEntity = citizenPersistence.find(citizenId);
    cityEntity.setMayor(citizenEntity);
    LOGGER.log(Level.INFO, "Termina proceso de asociarle una ciudad al ciudadano con id = {0}", citizenId);
    return cityPersistence.find(cityId);
}
```

El método anterior recibe como parámetros los IDs del ciudadano y de la ciudad y los busca en la base de datos. 

Como dijimos que, debido al atributo `mappedBy` de la anotación `OneToOne`, será siempre la entidad `City` la que se encargue de agregar el `Citizen`, usamos el médodo `cityEntity.setMayor()`, pasándole como parámetro `citizenEntity`. 

Finalmente, el método retorna la ciudad que tendrá asociado el ciudadano que hace las veces de alcalde. 

#### Estrategia 2

Modificar la clase _CitizenLogic_ y agregar un método _addCity_

```java
public CitizenEntity addCity(Long citizenId, Long cityId ) {
    LOGGER.log(Level.INFO, "Inicia proceso de asociarle una ciudad al ciudadano con  id = {0}", citizenId);
    CityEntity cityEntity = cityPersistence.find(cityId);
    CitizenEntity citizenEntity = citizenPersistence.find(citizenId);
    cityEntity.setMayor(citizenEntity);
    LOGGER.log(Level.INFO, "Termina proceso de asociarle una ciudad al ciudadano con id = {0}", citizenId);
    return citizenPersistence.find(citizenId);
}
```
En este método se está indicando que a un ciudadano se le va a asignar una ciudad. No obstante, tenga en cuenta que es la entidad `City` la que se encarga de agregar el `Citizen`. Por esa razón usamos el médodo `cityEntity.setMayor()`, pasándole como parámetro `citizenEntity`.


#### Estrategia 3

Crear una nueva clase que se encarge de validar la lógica de las asociaciones. Por tanto se podria crear una clase denominada `CityCitizenLogic` que contenga el método `addCitizen`, o una clase `CitizenCityLogic` que contenga el método `addCity`. Recuerde que en cualquiera de las estrategias usadas, es la entidad `City` la que se encarga de agregar el `Citizen`.








