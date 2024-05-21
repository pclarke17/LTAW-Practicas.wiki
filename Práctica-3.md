# Introducción
Este proyecto es una aplicación de chat en tiempo real construida utilizando Node.js, Express y Socket.IO. Permite a múltiples usuarios conectarse, enviar mensajes y ejecutar comandos especiales en un entorno de chat interactivo. A continuación se describen los componentes principales del proyecto y su funcionalidad.

# Estructura
El proyecto consta de los siguientes archivos y carpetas principales:

  - server.js: Archivo principal del servidor.

  - public/: Carpeta que contiene los archivos estáticos servidos al cliente.

  - public.html: Página HTML principal del cliente.
  - style.css: Archivo CSS para estilos (no incluido en el código original, pero puede agregarse).
  - script.js: Archivo JavaScript que maneja la interacción del cliente con el servidor mediante Socket.IO.

# Funcionamiento
## Servidor
El servidor cuyo script se llama server.js se incia en el puerto 3000.

Se utilizan Express para gestionar las rutas web y Socket.IO para manejar las comunicaciones en tiempo real.Se crea un servidor HTTP y se configura para servir archivos estáticos desde una carpeta específica. El servidor envía un archivo HTML al cliente cuando este accede a la raíz del servidor. Cuando un usuario se conecta, se le envía un mensaje de bienvenida. Se notifican a los demás usuarios sobre la nueva conexión. El servidor maneja los mensajes enviados por los usuarios, reenviándolos a todos los clientes conectados. Se manejan comandos especiales que el usuario puede enviar, como obtener ayuda o la lista de usuarios conectados. El servidor registra cuando un usuario se desconecta y puede realizar acciones en consecuencia.

## Cliente

Se establece una conexión con el servidor para permitir la comunicación en tiempo real. El script obtiene referencias a los elementos del formulario de chat y el contenedor de mensajes para poder manipularlos. Se define una función para mostrar los mensajes recibidos en la interfaz del usuario. Cuando el usuario envía un mensaje a través del formulario, este se captura y se envía al servidor. El script escucha los mensajes entrantes del servidor y los muestra en la interfaz del usuario. Al cargar la página, como mejora se pide al usuario que ingrese su nombre para identificarlo en el chat.
