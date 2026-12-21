# Cliente HTTP

Si al utilizar el cliente HTTP integrado en el IntelliJ obtiene el siguiente error

<code>com.intellij.grpc.requests.RejectedRPCException: An error occurred during protocol buffers file binary assembly. Details are logged</code>

![intellij-http-1.png](intellij-http-1.png)

Dirigirse a <shortcut>Settings</shortcut> -> <shortcut>Languages \& Frameworks</shortcut> -> <shortcut>Protocol Buffers</shortcut>

![intellij-http-2.png](intellij-http-2.png)

En la sección Auto-Configuration Options tildar la opción
**Search for imported files in indexes**

![intellij-http-3.png](intellij-http-3.png)

Debería ver que se agrega nueva Location denominada **.proto files found in IDE indexes**
en la sección Import Paths.
Ahora puede reintentar la ejecución del método.

![intellij-http-4.png](intellij-http-4.png)