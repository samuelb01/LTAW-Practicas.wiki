![](https://github.com/samuelb01/LTAW-Practicas/blob/7e7de380031548238547d718b5bd569b1f16648f/P0/wiki/logo-eif.jpg)

## Contenido
* [Documentación técnica](#Documentación-técnica)
  * [Introducción](#Introducción)
  * [Mejoras implementadas](#Mejoras-implementadas)
  * [tienda.js](#tienda.js)
  * [Páginas-dinámicas](#Páginas-dinámicas)
* [Manual de usuario](#Manual-de-usuario)
  * [Puesta en marcha del servidor web](#Puesta-en-marcha-del-servidor-web)
  * [Muestra tienda](#Muestra-tienda)
* [Licencia](#Licencia)


# Documentación técnica
## Introducción
Se pedía continuar con la tienda de la práctica 1 e introducir nuevas funcionalidades como un carrito, una base de datos, registro de usuarios...

## Mejoras implementadas
* Las mejoras de la práctica 1 se han mantenido.
* Se ha crreado una cabecera con el logo de la tienda en el centro y con una barra debajo con enlaces a la página principal, el buscador de productos, al apartado login y al carrito. 
* Se ha modificado el sombreado de los productos, ahora se sommbrean con los colores característicos de la tienda.
* Todas las páginas de la tinenda tiene la cabecera
* En la función de _login_:
  * Si el usuario existe y la contraseña coincide se inicia sesión y se muestra usuario en la parte superior derecha de la cabecera.
  * Si el nombre de usuario coincide pero la contraseña no, se muestra un mensaje de contraseña incorrecta.
  * Si el usuario no existe se le ofrece seguir navegando por la tienda o registrarse en la tienda, por lo que se redirige a la página de registro.
* Se ha creado una página de registro para nuevos usuarios y modoifcar la base de datos.
* Una vez se registra un nuevo usuario se inica sesión directamente.
* Se ha añadido el favicon para que no de error al inspeccionar la página.
* Una vez un usuario hace login, en la cebecera se cambia en apartado delogin a logout, lo que permite cerrar sesión.
* Al procesar el pedido si no se rellenan los datos de contacto salatará ventana avisando de que alguno de los comapos está vacío.
* Se pueden añadir varios productos al carrito, ya que en la cookie del crrito se concatenan los valores de los productos.
* Se hace control del stock, cunado se añade un producto al carrito se resta 1 al valor en stock.
* El autocompletado se ha mejorado para que busque con la primera letra de la categoría y del nombre del producto, ofreciendo más resultados.
* Si no se encuentran productos se indica con un mensaje.

# tienda.js
Para poder gestionar todas las solicitudes, cuando se declara el servidor, primero se crea la estructura de la tienda a partir del json creao como base de datos.
Después se cargan las cookies para poder procesarlas.
```js
const server = http.createServer((req, res) => {
    const myURL = new URL(req.url, 'http://' + req.headers['host']);

    console.log("Petición recibida:", myURL.pathname);

    //-- Cargo el archivo .json y creo la estructura de la tienda
    const tienda_json = fs.readFileSync('./tienda.json', 'utf-8');
    const tienda = JSON.parse(tienda_json);

    //-- Info de la tienda
    let productos = tienda.productos;
    let usuarios = tienda.usuarios;
    let pedidos = tienda.pedidos;

    //-- Obtener las cookies
    let user = getUsuario(req);  //-- USUARIO
    let carrito = getCarrito(req);  //-- CARRITO
    
    //-- Si la cookie carrito existe se crea un array con los productos
    if (carrito) {
        productos_carrito = carrito.split(':')
    }

    //--- RESTO DE CONDICIONES SEGÑUN LA RUTA

}
```

Para obtener la cookie de usuario se usa la siguiente función:
```js
//-- Analizar la cookie y devolver el nombre de usuario si existe, si no, será null
function getUsuario(req) {

    //-- Leer cookie recibida
    const cookie = req.headers.cookie;

    // Si hay cookie se busca si existe el usuario
    if (cookie) {

        //-- Array con todos los pares nombre-valor
        let pares = cookie.split(';')

        //-- Guardar usuario
        let user;

        //-- Recorremos el array pares para ver si existe la cookie user y obtener su valor
        pares.forEach(element => {
            
            //-- Nombres y valores
            let [nombre, valor] = element.split('=');

            //-- Leer el usuario si el nombre de la cookie es 'user'
            if (nombre == 'user') {
                user = valor;
            }

        });

        //-- Se devuelve user si está asignada, si no se devuelve null
        return user || null;

    }
}
```

Para obtener la cookie del carrito se usa la siguiente función:
```js
function getCarrito(req) {

    //-- Leer cookie recibida
    const cookie = req.headers.cookie;

    // Si hay cookie se busca si existe el carrito
    if (cookie) {

        //-- Array con todos los pares nombre-valor
        let pares = cookie.split(';')

        //-- Guardar usuario
        let carrito;

        //-- Recorremos el array pares para ver si existe la cookie carrito y obtener su valor
        pares.forEach(element => {
            
            //-- Nombres y valores
            let [nombre, valor] = element.split('=');

            //-- Leer el carrito si el nombre de la cookie es 'carrito'
            if (nombre.trim() == 'carrito') {
                carrito = valor;
            }

        });

        //-- Se devuelve user si está asignada, si no se devuelve null
        return carrito || null;

    }
}
```

En el código se pueden ver todos los casos para gestionar todas las peticiones que se le haga al servidor desde la página de la tienda.


## Páginas dinámicas
Se pedía también que las páginas de los productos se generasen dinámicamente, por lo que dentro de la carpeta _Pages_ se encuentra el archivo html _pagina-producto.html_ que es la estructura para la página de cada producto:
```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TITULO_PAGINA_PRODUCTO</title>
    <!-- HOJA DE ESTILO -->
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Luckiest+Guy&display=swap">
    <script src="./js/busqueda.js" defer></script>
    <script>
        function cambiarImagen(elemento, nuevaImagen) {  
            // Cambiar imagen al pasar ratón por encima
            elemento.querySelector('.nombre-imagen-producto img').src = nuevaImagen;
        }
        
        function restaurarImagen(elemento, originalImagen) {  
            // Cuando se quita el ratón vuelve a la imagen original
            elemento.querySelector('.nombre-imagen-producto img').src = originalImagen; 
        }
    </script>
</head>

<body>
    <header>
        <div class="cabecera-bienvenida">
            <div id="primera-columna"></div>
            <div id="columna-central">
                <img id="icono-cabecera" src="../Images/icono-FunkoVerse_recortado.png" alt="">
            </div>
            
            <div id="tercera-columna">
                <!-- <p>USUARIO</p> -->
            </div>

        </div>
        <div class="naveg">
            <nav>
                <a href="../Pages/tienda.html">Home</a>
                <div id="barra-busqueda">
                    <span>🔎</span>
                    <input type="text" id="caja-busqueda">
                    <p id="resultado-busqueda"></p>
                </div>
                <a href="../Pages/login.html">Login</a>
                <a href="../Pages/carrito.html">Carrito</a>
            </nav>
        </div>
    </header>
    
    <div class="contenedor">
        <div class="nombre-imagen-producto">
            <div class="nombre">
                <h1>NOMBRE_PRODUCTO</h1>
            </div>

            <!-- IMAGEN CODIGO -->
                <!-- IMAGEN -->
            </div>
        </div>

        <div class="info-producto">
            <div class="descripcion-producto">
                <p>
                    DESCRIPCION_PRODUCTO
                </p>
            </div>
    
            <div class="precio">
                <p>PRECIO: PRECIO_PRODUCTO€</p>
                <form action="/addCarrito" method="get">
                    <input type="hidden" name="nombre_producto" value=NOMBRE_PRODUCTO>
                    <input type="submit" value="Añadir al carrito">
                </form>
                <!-- <p>ADVERTENCIA</p> -->
            </div>

            <div class="boton-retorno">
                <a href="../Pages/tienda.html">Volver a la tienda</a>
            </div>
        </div>
    </div>
    
</body>

</html>
```

Y el fragmento de código del servidor que se encarga de rellenar la página es la siguiente:
```js
else if (myURL.pathname == '/producto') { //-- CREAR PÁGINA DE LOS PRODUCTOS
        // Crear la página de los productos
        content_type = "text/html"

        // Nombre del producto para buscarlo en la base de datos
        nombre_producto = myURL.searchParams.get('nombre_producto');

        productos.forEach(element => {
            if (element.nombre == nombre_producto) {
                console.log('VAS A CONSEGUYIR LA DESCRIPCION');
                descripcion_producto = element.descripcion;
                precio_producto = element.precio;
            }
        });

        //-- Decidir el css a utilizar de la carpeta "Style"
        estilo_producto = "../Style/style-" + nombre_producto.split(' - ')[0].replace(/ /g, "") + ".css";

        //-- Decidir las imágenes a utilizar de la carpeta "Images"
        producto_caja = "../Images/" + nombre_producto.split(' - ')[1].replace(/ /g, "") + "-box.png";
        producto_sin_caja = "../Images/" + nombre_producto.split(' - ')[1].replace(/ /g, "") + ".png";

        // Se crea la página de lo productos
        leerFichero(PAGINA_PRODUCTOS, (err, data) => {
            if (err) {
                code_404(res);
            } else {
                data = data.toString();
                data = data.replace("TITULO_PAGINA_PRODUCTO", nombre_producto.split(' - ')[1]);
                data = data.replace("NOMBRE_PRODUCTO", nombre_producto);
                data = data.replace("value=NOMBRE_PRODUCTO", 'value="' + nombre_producto + '"');
                data = data.replace("DESCRIPCION_PRODUCTO", descripcion_producto);
                data = data.replace("PRECIO_PRODUCTO", precio_producto);

                data = data.replace('<!-- HOJA DE ESTILO -->', '<link rel="stylesheet" href="'+estilo_producto+'">');
                data = data.replace('<!-- IMAGEN CODIGO -->', '<div class="imagen" onmouseover="cambiarImagen(this, \'' + producto_sin_caja + '\')" onmouseout="restaurarImagen(this, \'' + producto_caja + '\')">');
                data = data.replace('<!-- IMAGEN -->', '<img src="' + producto_caja + '" alt="' + nombre_producto.split(' - ')[1].replace(/ /g, "") + '-box">');

                //-- Envío del rescurso procesado
                content_type = 'text/html';
                code_200(res, data, content_type, user);
            }
        });

    }
```

# Manual de usuario
## Puesta en marcha del servidor web
1. Debe descargar la carpeta P2 de mi directorio de prácticas. Puede hacerlo [aquí](https://github.com/samuelb01/LTAW-Practicas/tree/main/P2).
2. Debe descargar [Visual Studio Code](https://code.visualstudio.com/) y [Node.js](https://nodejs.org/en).
3. Una vez instalado Visual Studio Code debe ejecutar con node.js el archivo tienda.js.
![comando](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/comando.png)
4. Dirígase a su navegador de confianza e introduzca en la barra de búsqueda la dirección: [http://localhost:9090/](http://localhost:9090/)
5. Ahora puede utilizar la tienda a su antojo.

## Muestra tienda
### Cabecera añadida
![cabecera](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/cabecera.png)

### Búesqueda sin resultados
![búsqueda sin resultados](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/busqueda-no-resultados.png)

### Búsqueda con resultados
![búsqueda con resultados](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/busqueda-resultados.png)

### Se debe iniciar sesión para acceder al carrito
![iniciar sesión para el carrito](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/inicia-sesion-para-carrito.png)

### Se debe iniciar sesión para comprar
![inicia sesión para comprar](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/inicia-sesion-para-comprar.png)

### Página de login
![página login](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/login.png)

### Contraseña incorrecta
![login incorrecto](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/login-incorrecto.png)

### Login correcto
![login correcto](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/login-correcto.png)

### Usuario en la cabecera
![cabecera con usuario](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/usuario-cabecera.png)

### Cerrar sesión
![página logout](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/logout.png)

### Usuario introducido no existe
![usuario no existe](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/usuario-no-existe.png)

### Página de registro
![pagina registro](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/registro.png)

### Resgitro correcto e incio de sesión directamente (usuario en la cabecera)
![registro correcto](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/registro-login.png)

### Carrito vacío
![carrito vacío](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/carrito-vacio.png)

### Añadir al carrito
![añadir a carrito](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/addCarrito.png)

### Producto agotado
![producto agotado](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/producto%20agotado.png)

### Producto añadido
![producto añadido](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/producto-a%C3%B1adido.png)

### Algún campo de realizar pedidos vacío
![direccion vacía pedidos](https://github.com/samuelb01/LTAW-Practicas/blob/ec1e4aa74ed4064b5d81f39e77daefd765d7f7e5/P2/wiki/pedidos-direccion-vacia.png)


# Licencia
![Licencia](https://github.com/samuelb01/LTAW-Practicas/blob/259a7060da11a324dcbf14109d294891369e5fb4/P1/wiki/licencia_CC-By-SA.png)

