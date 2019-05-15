## Asociación compartida - OneToOne

En este ejemplo se tienen dos entidades Ciudad (City) y Ciudadano (Citizen). En el modelo conceptual se indica que una ciudad solo puede tener un ciudadano que cumple el rol de alcalde (mayor), y que un ciudadano solo puede administrar (manage) una ciudad.

![ConceptualModel](https://i.imgur.com/62VOlsG.png)

En la transformación al modelo de entidades se debe dos asociaciones para representar la bidireccionalidad. Una asociación entre City y Citizen denominada major, y una asociación entre Citizen y City llamada manage.

Como cada extremo tiene una cardinalidad 0..1, eso significa la anotación del extremo, en las dos asociaciones, debe ser OneToOne.

En este se ha decidido que City sea la entidad dueña de la relación. Por eso, en la asociación que aputa a ella (manage), se ha definido en propiedad mappedBy el atributo major. Es muy importante que en este caso el método FETCH sea lazy. Si no se establece esa propiedad, cuando se cargan los datos de la ciudad, también se cargarían los datos del ciudadano, con los datos del ciudadano también se cargarían los datos de la ciudad, quedando así en un loop infinito.

