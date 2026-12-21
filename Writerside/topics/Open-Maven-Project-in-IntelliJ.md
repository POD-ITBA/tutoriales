# Abrir un proyecto

Para seguir estos pasos se necesita un **proyecto Maven existente** con un archivo <code>pom.xml</code> en la raíz.

1. En IntelliJ IDEA, elegir la opción <shortcut>Open</shortcut>.

![intellij-archetype-1.png](intellij-archetype-1.png)

2. Desde el explorador de archivos emergente elegir el **pom.xml del directorio raíz del proyecto**.

En este ejemplo es <code>sample-project/pom.xml</code>

3. Elegir <shortcut>Open as Project</shortcut>

![intellij-archetype-2.png](intellij-archetype-2.png)

4. Desde el menú de <shortcut>Maven</shortcut> puede ejecutar los comandos <code>mvn clean</code> y
<code>mvn package</code> sin recurrir a la terminal

![intellij-archetype-3.png](intellij-archetype-3.png)

<tip>

Si el proyecto tiene varios módulos, seleccionar el módulo padre
(en este ejemplo, <code>sample-project-parent</code>) para ejecutar los comandos sobre todo el proyecto.

</tip>

## Archivos generados por gRPC {id="soluci-n-de-problemas-grpc"}

Si IntelliJ IDEA no reconoce los archivos generados, consultar <a href="Troubleshoot-gRPC.md"/>.

## Solicitudes gRPC desde el cliente HTTP {id="soluci-n-de-problemas-cliente-http"}

Si se obtiene el error <code>RejectedRPCException</code>, consultar <a href="Troubleshoot-HTTP-Client.md"/>.