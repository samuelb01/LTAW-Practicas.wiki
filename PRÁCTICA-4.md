![](https://github.com/samuelb01/LTAW-Practicas/blob/7e7de380031548238547d718b5bd569b1f16648f/P0/wiki/logo-eif.jpg)

## Contenido
* [Introducción](#Introducción)
* [Mejoras implementadas](#Mejoras-implementadas)
* [Documentación técnica](#Documentación-técnica)
  * [server-chat.js](#server-chat.js)
  * [chat.js](#chat.js)
  * [index.js](#index.js)
* [Manual de usuario](#Manual-de-usuario)
  * [Puesta en marcha del chat](#Puesta-en-marcha-del-chat)
* [Licencia](#Licencia)


# Introducción
Se pide continuar con el chat de la práctica 3 creando una aplicación para el servidor con ayuda de Electron.

# Documentación técnica

## server-chat.js
Las dependencias necesarias para este proyecto son las siguientes:
```json
{
    "name": "home-chat",
    "description": "Aplicación de chat para la P4 de LTAW",
    "version": "0.1.0",
    "main": "server-chat.js",
    "scripts": {
        "start": "electron ."
    },
    "dependencies": {
        "colors": "^1.4.0",
        "electron": "^30.0.6",
        "express": "^4.19.2",
        "ip": "^2.0.1",
        "socket.io": "^4.7.5"
    }
}
```

Lo único nuevo que se ha agregado en comparación con la práctica 3 es el bloque de código que va a permitir la creación de la aplicación del servidor con usando Electron, y un par de lineas más de código para enviar o gestionar información entre las interfaz gráfica y el proceso principal.

El bloque que se encarga de crear la ventana emergente con la aplicación es el siguiente:
```js
//////////////---- ELECTRON ----//////////////
//-- Punto de entrada
//-- Cuando electron está listo ejecuta esta función
electron.app.on('ready', () => {
    console.log("Evento ready!");

    //-- Crear la ventana principal de la aplicación
    win = new electron.BrowserWindow({
        width: 1000,     //-- Anchura
        height: 700,     //-- Altura

        //-- Permitir acceso al sistema
        webPreferences: {
            nodeIntegration: true,
            contextIsolation: false
        }

    })

    //-- Si se quiere eliminar el menú por defecto hay que añadir:
    //win.setMenuBarVisibility(false);

    //-- Cargar interfaz gráfica
    win.loadFile("public/index.html")

    //-- Se espera a que cargue y se muestre la página
    //-- Se envían varios datos iniciales para mostrar en el proceso de renderizado
    win.on('ready-to-show', () => {
        win.webContents.send('numero-usuarios', all_users.length);
        win.webContents.send('direccion-ip', direccion_conexion);
    })

});
```

Para poder mandar el número de usuarios que hay conectados al chat, en la sección de código donde se gestiona el login de nuevos usuarios se ha añadido lo siguiente:
```js
//-- Cada vez que se registre un nuevo usuario, ctualizamos la interfaz gráfica
            win.webContents.send('numero-usuarios', all_users.length);
```

Para gestionar el envío ed mensaje de test al pulsar el botón en la app, se añade el suigueinte fragmento de escuucha de evento, que envía a todos los clientes el mensaje recibido:
```js
electron.ipcMain.handle('test', (event, message) => {
    console.log(message);
    io.send(message);
})
```
## chat.js
El archivo _"chat.js"_ no se ha modificado con respecto a la práctica 3.

## index.js
Para esta práctica se ha creado un archivo html que da la estructura a la aplicación, por lo que se ha creado otro archivo js (_"index.js"_) para procesar información en dicha página.

Se importa el módulo electron y se declaran las constantes que alojan las partes del html donde modificar el texto.
```js
//-- Importar módulo Electron y qrcode-terminal
const electron = require('electron');

//-- Elementos de la interfaz
const node_version = document.getElementById("node_version");
const electron_version = document.getElementById("electron_version");
const chrome_version = document.getElementById("chrome_version");
const numero_usuarios = document.getElementById("numero_usuarios");
const direccion_IP = document.getElementById("direccion_IP");
const btn_pruebas = document.getElementById("btn_pruebas")
const display = document.getElementById("display");
```

Se accede a la API de node mediante _process_ para obtener la información referente a las versiones de Node, Chrome y Electron.
```js
//-- Acceder a la API de node para obtener la info
node_version.textContent = process.versions.node;
electron_version.textContent = process.versions.electron;
chrome_version.textContent = process.versions.chrome;
```

Cuando se pulse el botón de pruebas, se manda un evento al proceso principal, para que mande un mensaje a todos los clientes conectados.
```js
//-- Si se pulsa el botón de prueba se envía el mensaje al proceso principal
btn_pruebas.onclick = () => {
    electron.ipcRenderer.invoke('test', "Este es un mensaje de prueba del servidor")
    display.innerHTML += '<p> Este es un mensaje de prueba del servidor </p>';
}
```

También se declaran distinos eventos a poder recibir, y según el evento que corresponda, se modifican ciertos campos de la interfaz gráfica.
```js
//-- Evento recibido del proceso principal con los mensajes de los clientes
electron.ipcRenderer.on('mensaje', (event, message) => {
    display.innerHTML += '<p>' + message + '</p>';
});
```

# Manual de usuario
## Puesta en marcha del chat
1. Debe descargar la carpeta P4 de mi directorio de prácticas. Puede hacerlo [aquí](https://github.com/samuelb01/LTAW-Practicas/tree/main/P4).
2. Debe descargar [Visual Studio Code](https://code.visualstudio.com/) y [Node.js](https://nodejs.org/en).
3. Una vez instalado Visual Studio Code debe instalar todas las dependencias necearias con _npm i_
4. Una vez instaladas las dependencias del proyecto ejecute el comando _npm start_
![comando](https://github.com/samuelb01/LTAW-Practicas/blob/51bc4d60c9b23d19a59a6e533fe32863939da18e/P4/wiki/comando.png)
5. Se abrirá la app del servidor.
![app-inicio](https://github.com/samuelb01/LTAW-Practicas/blob/264be51441249219dc00f07d9e90d5cdfa4aa39a/P4/wiki/app-inicio.png)
6. La aplicación le mostrará las versiones de Node, Chrome y Electron instaladas en el servidor, junto al númemro de usuarios conectados al chat y la ip a la que debe conectarse si quiere acceder. También hay un botón que manda un mensaje a todos los clientes, y un display donde se muestran todos los mensajes mandados por los usuarios.
![app-mensajes](https://github.com/samuelb01/LTAW-Practicas/blob/264be51441249219dc00f07d9e90d5cdfa4aa39a/P4/wiki/app-mensajes.png)
![boton-pruebas](https://github.com/samuelb01/LTAW-Practicas/blob/264be51441249219dc00f07d9e90d5cdfa4aa39a/P4/wiki/chat-mensajes.png)
7. Dirígase a su navegador de confianza e introduzca en la barra de búsqueda la dirección: [http://localhost:9090/](http://localhost:9090/)
8. También podría copiar y pegar la dirección que aparece en al aplicación del servidor.
9. Una vez acceda al chat solo le queda disfrutar!

# Licencia
![Licencia](https://github.com/samuelb01/LTAW-Practicas/blob/259a7060da11a324dcbf14109d294891369e5fb4/P1/wiki/licencia_CC-By-SA.png)
