### Relaciones shared en la lógica

Tomando como referencia el ejemplo usado en la [persistencia](OneToOne), se tienen dos entidades: Ciudad (`City`) y Ciudadano (`Citizen`). Ambas entidades están relacionadas por una asociación compartida OneToOne. Las entidades son independientes y los objetos se crean individualmente, entonces, necesitamos un método en la lógica que nos permita asociar una ciudad y un ciudadano o también, podría ser un método que nos permita asociar un ciudadano con una ciudad. Esta decisión dependerá del diseño de la aplicación. 

#### Agregar un ciudadano a una ciudad

Vamos a super que nuestro decisión de diseño es asociar un ciudadano con una ciudad. En la clase de la lógica de la ciudad (`CityLogic`) se agrega un método `addCitizen` que recibe los dos ids (ciudadano y ciudad) como parámetros. Lo primero que hace el método es buscar el ciudadano y la ciudad correspondientes, para que estos objetos queden en el `contexto de persistencia`.  

```java
public CityEntity addCitizen(Long citizenId, Long cityId ) {
    CityEntity cityEntity = cityPersistence.find(cityId);
    CitizenEntity citizenEntity = citizenPersistence.find(citizenId);...
    //...
}
```
Sabemos que cualquier modificación de estos objetos se persistirá automáticamente en la base de datos. Sin embargo, debemos saber en cuál de los dos objetos se crea la asociación. Para esto debemos tener en cuenta en cuál entidad está indicado el atributo `mappedBy` de la anotación `@OneToOne`.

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

Para el ejemplo anterior, quien tiene el atributo `mappedBy` es la clase `CitizenEntity`. Por tanto, será siempre la entidad `City`, la que no tiene el `mappedBy`, la que se encargue de agregar el `Citizen`.


```java
public CityEntity addCitizen(Long citizenId, Long cityId ) {
    LOGGER.log(Level.INFO, "Inicia proceso de asociarle una ciudad al ciudadano con  id = {0}", citizenId);
    CityEntity cityEntity = cityPersistence.find(cityId);
    CitizenEntity citizenEntity = citizenPersistence.find(citizenId);
 
   // Asignamos el objeto ciudadano al objeto ciudad

    cityEntity.setMayor(citizenEntity);
    LOGGER.log(Level.INFO, "Termina proceso de asociarle una ciudad al ciudadano con id = {0}", citizenId);
    return cityPersistence.find(cityId);
}
```

Como dijimos que, debido al atributo `mappedBy` de la anotación `OneToOne`, será siempre la entidad `City` la que se encargue de agregar el `Citizen`. Por eso  usamos el médodo `cityEntity.setMayor()`, pasándole como parámetro `citizenEntity`. 

Finalmente, el método retorna la ciudad que tendrá asociado el ciudadano que hace las veces de alcalde. Note que no hay necesidad de hacer una actualización explícita en la base de datos, gracias a que los objetos están en el contexto de persistencia. 

#### Agregar una ciudad a un ciudadano

Con esta decisión de diseño se debe modificar la clase `CitizenLogic` y agregar un método `addCity`.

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
En este método se está indicando que a un ciudadano se le va a asignar una ciudad. No obstante, note que es el mismo código del caso anterior. Es decir, es la entidad `City` la que se encarga de agregar el `Citizen` porque no tiene el `mappedBy`. Por esa razón usamos el médodo `cityEntity.setMayor()`, pasándole como parámetro `citizenEntity`.


#### Separación de responsabilidades

Si en nuestra aplicación nos damos cuenta que la manipulación de la asociación requiere de distintos servicios, es más conveniente crear una clase de lógica solo para estos métodos. 
Es decir, crear una nueva clase que se encargue de validar la lógica de las asociaciones. Por tanto se podría crear una clase denominada `CityCitizenLogic` que contenga el método `addCitizen`, o una clase `CitizenCityLogic` que contenga el método `addCity`. Recuerde que en cualquiera de las estrategias usadas, es la entidad `City` la que se encarga de agregar el `Citizen`.








