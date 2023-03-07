![Banner Curso](https://raw.githubusercontent.com/Uniandes-isis2603/recursos-isis2603/master/imagesWiki/banner.png)

En este ejemplo se tienen dos entidades Ciudad (City) y Ciudadano (Citizen). En el modelo conceptual se indica que una ciudad solo puede tener un ciudadano que cumple el rol de alcalde (mayor), y que un ciudadano solo puede administrar (manage) una ciudad.

![ConceptualModel](https://i.imgur.com/800dZ6a.png)

En la transformación al modelo de entidades se deben crear dos asociaciones para representar la bidireccionalidad: una asociación entre CityEntity y CitizenEntity denominada _mayor_, y una asociación entre CitizenEntity y CityEntity llamada _manage_.

Como cada extremo tiene una cardinalidad 0..1, eso significa que la anotación del extremo en las dos asociaciones, debe ser OneToOne.

En este ejemplo se ha decidido que CityEntity sea la entidad dueña de la relación. Por eso, en la asociación que apunta a CityEntity (manage), se ha definido en la propiedad _mappedBy_ el valor _mayor_. 

![Imgur](https://i.imgur.com/yx7xgBi.png)

Este es el código en Java que representa a cada entidad:

```java
@Entity
public class CityEntity extends BaseEntity
{
    private String name;
    
    @PodamExclude
    @OneToOne
    private CitizenEntity mayor;

    //...
}

```

```java
@Entity
public class CitizenEntity extends BaseEntity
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