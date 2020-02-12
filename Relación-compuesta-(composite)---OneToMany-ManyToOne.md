## Relación compuesta (composite) - OneToMany/ManyToOne

En este ejemplo se tienen dos clases Ciudadano (Citizen) y Licencia de conducción (DriverLicense). En el modelo conceptual se indica que un ciudadano tiene varias licencias de conducción (una por categoría, por ejemplo), pero que una licencia de conducción solo le pertenece a un ciudadano.

Nótese que la relación de tipo _composite_ implica que no es posible crear una licencia de conducción de forma aislada, sino que que debe estar asociada a un ciudadano. 

![ConceptualModel](https://i.imgur.com/f3tNyMN.png)

En la transformación al modelo de entidades se deben crear dos asociaciones: una asociación entre CitizenEntity y DriverLicenseEntity denominada _driverLicences_, y una asociación entre DriverLicenseEntity y CitizenEntity llamada _citizen_.

En la asociación _driverLicences_, la cardinalidad se establece como _OneToMany_ (un ciudadano tiene varias licencias). En el atributo "Cascade" de la relación se establece el valor "PERSIST". Además, si una licencia de conducción queda "huérfana", es decir si se elimina el ciudadano al que pertenece, esta licencia también debe eliminarse, por eso se marca la opción _Orphan removal_.

![Imgur](https://i.imgur.com/sNgclHL.png)

En la asociación _citizen_, la cardinalidad se establece como _ManyToOne_ (varias licencias pertenecen a un ciudadano). 

Este es el código en Java que representa a cada entidad:

```java
@Entity
public class CitizenEntity extends BaseEntity implements Serializable {
    private String name;
    
    //...

    @PodamExclude
    @OneToMany(
        mappedBy = "citizen",
    	cascade = CascadeType.PERSIST,
    	fetch = FetchType.EAGER,
    	orphanRemoval = true
    )
    private List<DriverLicenseEntity> driverLicenses = 
        new ArrayList<DriverLicenseEntity>();

    //... 
}

```

```java
@Entity
public class DriverLicenseEntity extends BaseEntity implements Serializable {
    private String category;
    
    @Temporal(TemporalType.DATE)
    @PodamStrategyValue(DateStrategy.class)
    private Date dueDate;
    
    @PodamExclude
    @ManyToOne
    private CitizenEntity citizen;

    //...
    
}

```

Un video con el paso a paso de la explicación puede consultarse [en este link](https://youtu.be/BZx2Dt0TXAY)