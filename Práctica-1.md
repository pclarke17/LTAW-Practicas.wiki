# 1.Descripción del proyecto
Este proyecto consiste en un servidor tienda.js que se inicia en el puerto 9090 que sirve como backend para una tienda en línea de bolsos hechos a mano. Utilizando el módulo http para crear un servidor HTTP y el módulo fs para leer archivos del sistema utilizando el módulo path para manipular rutas de archivo y servir contenido estático.



# 2.Estructura del servidor 
El servidor de crea utilizando 'http.createServer', que maneja las solicitudes entrantes y las rutas hacia los archivos estáticos y dinámicos

## 2.1.Manejo de archivos estáticos
El servidor sirve archivos estáticos como HTML, CSS, imágenes., determinados mediante la extensión de archivo para servir las respuestas correctamente.

## 2.2.Rutas y redireccionamiento.
El servidor maneja diferentes rutas y redirige las solicitudes de los archivos correspondiente como por ejemplo, la solicitud '/productos/producto1.hrml' se redirigen al archivo HTML correspondiente.

## 2.3.Errores y manejo de errores
El servidor maneja errores como el 404 cuando no se encuentra un archivo solicitado, devolviendo una página de error personalizada.

# 3.Página de inicio y productos
La página de inicio muestra una lista de productos disponibles en la tienda, cada uno con su imagen, nombre y precio. Los detalles de cada producto están vinculados a páginas HTML individuales, que para acceder a ella el usuario deberá hacer click sobre la imagen de cada producto.
## Estilo CSS
Se aplican estilos CSS para dar formato y estilo a la página. Esto incluye estilos generales para el cuerpo y encabezados, así como estilos específicos para los productos y página de inicio.
