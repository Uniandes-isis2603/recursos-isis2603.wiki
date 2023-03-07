![Banner Curso](https://raw.githubusercontent.com/Uniandes-isis2603/recursos-isis2603/master/imagesWiki/banner.png)

# Ejecutar las pruebas del API desde Jenkins

Para ejecutar las pruebas del API desde Jenkins solo necesita descomentar estas líneas del archivo pom.xml de su proyecto:

```xml
<!-- Remover esta línea
<execution>
 <id>integration-tests-composed-collection</id>
 <phase>integration-test</phase>
 <goals>
  <goal>exec</goal>
 </goals>
 <configuration>
  <executable>newman</executable>
  <commandlineArgs>
   run it/composed.collection.json -e collections/EntornoIT.postman_environment.json
  </commandlineArgs>
 </configuration>
</execution> 
remover esta linea-->
```

El código anterior ejecuta, en la fase de testing de Maven, el comando `newman run` sobre una colección denominada _it/composed.collection_. Esta colección combina de forma automática todas las colecciones de la carpeta _collections_ del proyecto. 

[Newman](https://learning.postman.com/docs/collections/using-newman-cli/command-line-integration-with-newman/) es un programa que permite ejecutar colecciones de Postman desde la línea de comandos. 


