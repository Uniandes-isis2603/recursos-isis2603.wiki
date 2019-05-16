## Asociación compartida - OneToMany/ManyToOne

En este ejemplo se tienen dos entidades Ciudad (City) y Carro (Car). En el modelo conceptual se indica que en una ciudad se registran varios carros, pero que un carro solo se puede registrar en una ciudad.

Nótese que la asociación de tipo shared implica que tanto ciudad como carro pueden existir independientemente. Es decir, que se puede agregar un carro sin asociarlo obligatoriamente a una ciudad; o que se puede agregar una ciudad sin carros asociados.

![ConceptualModel](https://i.imgur.com/klErtkc.png)

En la transformación al modelo de entidades se deben crear dos asociaciones: una asociación entre City y Car denominada _cars_, y una asociación entre Car y City llamada _city_.

En la asociación _cars_, la cardinalidad se establece como _OneToMany_ (una ciudad tiene registrado muchos carros). Nótese que no se define ningún tipo de propiedadad para el atributo "Cascade" de la relación, dado que cada entidad se persiste por su lado.

![Imgur](https://i.imgur.com/bPuRIyE.png)


En la asociación _city_, la cardinalidad se establece como _ManyToOne_ (muchos carros se registran en una ciudad). 

Este es el código en Java que representa a cada entidad:

```java
@Entity
public class City extends BaseEntity implements Serializable
{
    private String name;
    
    //...

    @PodamExlude
    @OneToMany(mappedBy = "city")
    private List<CarEntity> cars = new ArrayList<CarEntity>();

    //... 
}

```

```java
@Entity
public class Car extends BaseEntity implements Serializable
{
    
    private String plate;
    
    private Integer model;
    
    @ManyToOne
    City city;

    //...
    
}
```