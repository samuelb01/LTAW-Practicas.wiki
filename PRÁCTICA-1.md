![](https://github.com/samuelb01/LTAW-Practicas/blob/7e7de380031548238547d718b5bd569b1f16648f/P0/wiki/logo-eif.jpg)

## Contenido
* [Documentación técnica](#Documentación-técnica)
  * [Introducción](#Introducción)
  * [Mejoras implementadas](#Mejoras-implementadas)
  * [Front-end](#Front-end)
  * [Back-end](#Back-end)
* [Manual de usuario](#Manual-de-usuario)
  * [Puesta en marcha del servidor web](#Puesta-en-marcha-del-servidor-web)
  * [Muestra tienda](#Muestra-tienda)
* [Licencia](#Licencia)


# Documentación técnica
## Introducción
Se pedía crear una aplicación web que simule una tienda con mínimo 3 productos, haciendo uso de un servidor web que implemente node.js. El puerto a usar debe ser el 9090.

Se ha decidio crear una tienda de figuras Funko llamada _FunkoVerse_.

## Mejoras implementadas
* Se han añadido un total de 12 productos.
* La página de error mostrada permite volver a la página principal de la tienda.
* En la página de cada producto, a pasar por encima de la imagen del producto, se produce una pequeña animación que muestra la figura fuera de la caja.
* Según la serie o película a la que pertenezcan las figuras, tendrán un logo de fondo independiente.
* La tienda tiene su propio logo creado, que se ha puesto de fondo en la página principal.
* En la página principal, cuando se pasa el cursor por encima de algún producto se porduce una pequeña animación de resalto de las sombras.
* Cuando el cusor se sitúa encima del botón "Más información" este cambia de color.
* En la página de cada producto, se ha redactado una descripción personalizada para cada uno.
* Para una mejor organización de los archivos a gestionar, se han creado varias carpetas
  * _Pages_ para las páginas html.
  * _Style_ para las páginas de estilo css.
  * _Images_ para las imágenes


## Front-end
La página principal de la tienda es el archivo _tienda.html_.
El resto de páginas se muestran cuando se pulsa el botón de cada producto _Más información_.


## Back-end
* Importar módulos a usar 
```js
// Importar módulos
const http = require('http');   //-- Acceso a los elementos del módulo http 
const fs = require('fs');   //-- Módulo fs para acceder con Node.js a los fichero del ordenador
const { url } = require('inspector');
```

* Se declara el puerto a usar en una constante
```js
// Puerto que se va a utilizar (9090)
const PORT = 9090;
```

* Función que lee los ficheros y devuleve un callback cuando se termina
```js
// Función para leer archivos
function leerFichero(fichero, callback) {
    fs.readFile(fichero, (err, data) => {
        if (err) {
            console.error("ERROR al leer el archivo:", fichero, err);
            callback(err, null);
        } else {
            console.log(`Lectura completada de ${fichero}`);
            callback(null, data);
        }
    });
}
```

* Se crea la constante servidor que gestionará las peticiones, y dependiendo del recurso pedido se declará el Content-Type y el recurso, gracias al uso de condicionales.
```js
const server = http.createServer((req, res) => {
    console.log("Petición recibida:", req.url);
    
    // Declarar el Content-Type y recurso
    if (req.url.endsWith('.png')) {  //--PNG
        content_type = 'image/png';
        recurso = '.' + req.url;

    } else if (req.url.endsWith('.html')) {  //-- HTML
        content_type = 'text/html'
        recurso = '.' + req.url;

    } else if (req.url.endsWith('.css')) {  //--CSS
        content_type = 'text/css';
        recurso = '.' + req.url;

    } else if (req.url.endsWith('.js')) {  //--JS
        content_type = 'application/javascript';
        recurso = '.' + req.url;
        console.log('Ha llegado un js')
        console.log(content_type)
        console.log(recurso)

    } else if (req.url.endsWith('.jpeg')) {  //--JPEG
        content_type = 'image/jpeg';
        recurso = '.' + req.url;

    } else if (req.url == '/') {
        content_type = 'text/html'
        recurso = './Pages/tienda.html'

    } else {  // Valor por defecto -> HTML - error.html
        content_type = 'text/html'
        recurso = './Pages/pagina-error.html'
    }

    leerFichero(recurso, (err, data) => {

        if (err) {
            res.statusCode = 404;             // Código de respuesta
            res.statusMessage = "Not Found"; // Mensaje asociado al código
            res.setHeader('Content-Type', 'text/html');
            res.write(pagina_error);
            res.end();
        } else {
            res.statusCode = 200;         // Código de respuesta
            res.statusMessage = "OK";    // Mensaje asociado al código
            res.setHeader('Content-Type', content_type);
            res.write(data);
            res.end();
        }

    });
});
```

* El puerto se inicia de la siguiente manera
```js
server.listen(PORT, () => {
    console.log("Escuchando en puerto: " + PORT);
})
```

# Manual de usuario
## Puesta en marcha del servidor web
1. Debe descargar la carpeta P1 de mi directorio de prácticas. Puede hacerlo [aquí](https://github.com/samuelb01/LTAW-Practicas/tree/main/P1).
2. Debe descargar [Visual Studio Code](https://code.visualstudio.com/) y [Node.js](https://nodejs.org/en).
3. Una vez instalado Visual Studio Code debe ejecutar con node.js el archivo tienda.js.
![comando](https://github.com/samuelb01/LTAW-Practicas/blob/51d9f93e72e2f9457c820e9861dd116d66b6bd91/P1/wiki/comando.png)
4. Dirígase a su navegador de confianza e introduzca en la barra de búsqueda la dirección: [http://localhost:9090/](http://localhost:9090/)
5. Ahora puede utilizar la tienda a su antojo.

## Muestra tienda
En el siguiente vídeo se puede apreciar un vistazo general de la tienda.
![video de muestra de la tienda](https://github.com/samuelb01/LTAW-Practicas/blob/495c2f42e16429f5ef75beb5922e5ecd162f60c6/P1/wiki/muestra-tienda.gif)

También se puede ver en el siguiente vídeo un ejemplo de qué ocurriría si se introduce mal un directorio.
![video de la página de error](https://github.com/samuelb01/LTAW-Practicas/blob/2d4f17fb69b773b50c8f27bfd4f5f39b4920da0f/P1/wiki/muestra-pagina-error.gif)


# Licencia
![Licencia](https://github.com/samuelb01/LTAW-Practicas/blob/259a7060da11a324dcbf14109d294891369e5fb4/P1/wiki/licencia_CC-By-SA.png)
