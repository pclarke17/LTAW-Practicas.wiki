# *Introducción*
Esta práctica consta de una página principal en la que aparecen 3 productos con su precio, haciendo click sobre la imagen de cada producto se accede a otra página en la que se detalla información del producto así como el precio y dos botones, uno para volver a la página principal y otro para agregar el producto al carrito. 
Por otro lado en la parte superior derecha tenemos un menú desplegable haciendo click sobre las tres rallas nos dará la opción de iniciar sesión o de ver nuestro carrito.

# Servidor web
El servidor web se implementa utilizando el módulo HTTP de Node.js y se encarga de manejar las solicitudes de los clientes, autenticar a los usuarios, gestionar las sesiones, y servir los archivos HTML y otros recursos estáticos. La lógica del negocio, como la gestión de usuarios y carritos de compras, se implementa mediante la lectura y escritura en un archivo JSON que actúa como una base de datos simple.
Para arrancar el servidor utilice en el terminal node tienda2.js

# Arquitectura de la página web
## 1. Servidor HTTP
 El servidor HTTP es el núcleo de la aplicación. Está implementado utilizando el módulo http de Node.js y se encarga de:

Escuchar las solicitudes entrantes en un puerto específico (en este caso, el puerto 9090).
Analizar las solicitudes para determinar el tipo de recurso solicitado (por ejemplo, una página HTML, una imagen, o una llamada a una API).
 Enviar las respuestas apropiadas al cliente, que pueden ser archivos estáticos, datos en formato JSON, o mensajes de error.

## 2. Manejo de Rutas
El servidor maneja varias rutas que definen cómo debe responder a diferentes tipos de solicitudes:
Rutas de archivos estáticos: Las solicitudes de archivos como index.html, style.css, y script.js se manejan sirviendo directamente estos archivos desde el sistema de archivos del servidor.
Rutas de API: Las solicitudes a rutas como /login, /agregar-al-carrito, y /ver-carrito invocan funciones específicas que procesan la lógica del negocio, como la autenticación de usuarios y la manipulación del carrito de compras.

## 3. Gestión de Usuarios y Sesiones
La aplicación permite a los usuarios iniciar sesión realizando una autenticación de usuarios mediante el nombre de usuario, que si existe en el archivo JSON de datos(tienda.json), se crea una nueva sesión. Para cada sesión se genera un identificador de sesión únicos (UUID) que se almacena tanto en el servidor como en una cookie del cliente

## 4. Gestión de Datos
Los datos se almacenan en un archivo JSON (tienda.json), que contiene información sobre los usuarios, productos, sesiones y carritos de compras:
Usuarios: Una lista de usuarios registrados.
Productos: Una lista de productos disponibles para la compra.
Sesiones: Un mapeo de identificadores de sesión a nombres de usuario, utilizado para la autenticación continua.
Carritos de Compras: Un mapeo de nombres de usuario a carritos de compras, cada uno de los cuales contiene los productos que el usuario ha agregado a su carrito.

## 5. Interfaz de Usuario (UI)
La interfaz de usuario está construida con HTML, CSS y JavaScript, y se sirve a los clientes (navegadores web) para permitir la interacción con la tienda:
HTML: Define la estructura de las páginas, incluyendo la página principal (index.html), la página de inicio de sesión (login.html), y la página del carrito de compras (carrito.html).
CSS: Proporciona el estilo visual a las páginas.
JavaScript: Maneja la lógica del cliente, como las solicitudes AJAX al servidor, la manipulación del DOM, y la gestión de las cookies de sesión.