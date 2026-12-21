# Proyectos gRPC

En el caso de que **el IDE no reconozca archivos autogenerados por el proyecto gRPC** recomendamos intentar
las siguientes opciones desde el menú contextual (click derecho) sobre el archivo **pom.xml del módulo padre**:

1. **Generate Sources and Update Folders**

2. **Sync Project**

![intellij-archetype-4.png](intellij-archetype-4.png)

**Si los problemas continúan:**

3. Dirigirse al directorio **api/target/generated-sources**
   Debería ver un archivo terminado en Grpc correspondiente al servicio
   (En este caso <code>TrainTicketServiceGrpc.java</code>) y archivos correspondientes
   a los mensajes (como <code>Train.java</code> y <code>TrainOrBuilder.java</code>)

![intellij-archetype-5.png](intellij-archetype-5.png)

4. Para que todos estos archivos sean considerados como código fuente debemos
   marcar manualmente el directorio.
- Sobre **api/target/generated-sources/protobuf/grpc-java** elegir
<shortcut>Mark Directory as</shortcut> -> <shortcut>Generated Sources Root</shortcut>
- Repetir el mismo proceso para **api/target/generated-sources/protobuf/java**

![intellij-archetype-6.png](intellij-archetype-6.png)

Ahora el IDE debería mostrarle los archivos así:

![intellij-archetype-7.png](intellij-archetype-7.png)

Por último **repetir pasos 1 y 2** para que el IDE reconozca esos archivos.

<warning>

<p>
En el caso de que se obtenga un error con el plugin protoc en macOS asegurarse de tener instalado Rosetta 2:
</p>

<p>
Para instalar Rosetta 2 correr el siguiente comando en la terminal
<code>softwareupdate --install-rosetta</code>
</p>

</warning>