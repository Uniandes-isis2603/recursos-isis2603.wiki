# Ejecutar las pruebas del API desde Jenkins

Para esto solo necesita descomentar las líneas 135-149 del archivo pom.xml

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