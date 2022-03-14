# Combinar colecciones Postman



1. En su máquina virtual (una sola vez) instalar el paquete postman-combine-collections con el comando:

***

 `npm i -g postman-combine-collections`
2. Cada vez que cambie algo en alguna colección, debe ir al directorio raíz del proyecto y ejecutar el comando: 
`postman-combine-collections --name Composed -f collections/*.postman_collection.json -o it/composed.collection.json`

# Ejecutar las colecciones combinadas en la máquina virtual

1. Ejecute, desde SpringTool, el back de su proyecto en su máquina virtual  
2. En una ventana de comandos (cmd) vaya a la raíz de su proyecto
3. Ejecute el siguiente comando `newman run it/composed.collection.json -e  collections/EntornoColecciones.postman_environment.json`
4. Revise la consola y verifique que no hay errores en la ejecución. Si hay errores:
   * ubique la colección que no funcione
   * diagnostique el problema, 
   * vaya a Postman y revise si puede reproducir el error
   * corrija el problema. 
5. Si cambia las colecciones, asegúrese de volver a exportarla al proyecto, combine nuevamente las colecciones
6. Cuando todo funcione correctamente suba al repositorio los cambios. 

# Ejecutar colecciones en Jenkins

(Esto se hace solo una vez) 
Para que Jenkins pueda ejecutar automáticamente la colección combinada, se debe modificar el archivo pom.xml así:

```
<build>
    <plugins>
    ...
        <plugin>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>exec-maven-plugin</artifactId>
            <version>1.6.0</version>
            <executions>
                <execution>
                    <id>integration-tests-composed-collection</id>
                    <phase>integration-test</phase>
                    <goals>
                        <goal>exec</goal>
                    </goals>
                    <configuration>
                        <executable>
                            newman
                        </executable>
                        <commandlineArgs>
                            run it/composed.collection.json -e collections/EntornoIT.postman_environment.json
                        </commandlineArgs>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```