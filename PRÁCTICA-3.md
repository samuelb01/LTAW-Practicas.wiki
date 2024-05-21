![](https://github.com/samuelb01/LTAW-Practicas/blob/7e7de380031548238547d718b5bd569b1f16648f/P0/wiki/logo-eif.jpg)

## Contenido
* [Introducción](#Introducción)
* [Mejoras implementadas](#Mejoras-implementadas)
* [Documentación técnica](#Documentación-técnica)
  * [server-chat.js](#server-chat.js)
  * [chat.js](#chat.js)
* [Manual de usuario](#Manual-de-usuario)
  * [Puesta en marcha del servidor web](#Puesta-en-marcha-del-servidor-web)
  * [Muestra tienda](#Muestra-tienda)
* [Licencia](#Licencia)


# Introducción
Se pide realizar un chat en el que el servidor se encargará de manejar toda la información relacionada con la comunicación de los usuarios.

# Mejoras implementadas
* Si al introducir un comando este no existe, el servidor contestará con un mensaje de comando no encontrado que solo verá el usuario a través del chat.
* Se pide la introducción deun nickname para poder acceder al chat.
* Si el nickname ya está en uso por otro usuario se mostrará un mensaje indicándolo.
* Cada vez que se recibe un mensaje escrito por otro usuario se notificará con un sonido.
* Para distiguir los mensajes de comandos del resto, estos aparecen en color rojo.

# Documentación técnica

## server-chat.js
Para la realización de la práctica ha sid necesario incluir las siguientes dependencias de librerías:
```json
{
  "dependencies": {
    "colors": "^1.4.0",
    "express": "^4.19.2",
    "socket.io": "^4.7.5"
  }
}
```

En cuanto a la estructura del servidor _"server-chat.js"_, al principio se importan los módulos a usar, y se declaran las constantes y variables necesarias.
```js
//-- Cargar las dependencias
const socket = require('socket.io');
const http = require('http');
const express = require('express');
const colors = require('colors');
const { Socket } = require('dgram');

const PUERTO = 9090;

//-- Crear una nueva aplciacion web
const app = express();

//-- Crear un servidor, asosiaco a la App de express
const server = http.Server(app);

//-- Crear el servidor de websockets, asociado al servidor http
const io = socket(server);

//---------- Variables ----------
all_users = [];
comandos_disponibes = ['help', 'hello', 'date', 'list'];
```

Después se manejan los puntos de etrada de la aplicación web, que dependiendo de la url que se solicite, harán una cosa u otra.
```js
//-------- PUNTOS DE ENTRADA DE LA APLICACION WEB
//-- Definir el punto de entrada principal de mi aplicación web
app.get('/', (req, res) => {
    //-- Envío el archivo login.html de la carpeta public
    res.sendFile(__dirname + '/public/login.html');
});

//-- Habilitar el análisis de datos de formularios codificados
app.use(express.urlencoded({ extended: true }));

//-- Esto es necesario para que el servidor le envíe al cliente la
//-- biblioteca socket.io para el cliente
app.use('/', express.static(__dirname +'/'));

//-- El directorio publico contiene ficheros estáticos
app.use(express.static('public'));

// Manejo la solicitud de inicio de sesión
app.post('/login', (req, res) => {
    const { username } = req.body;
    if (username.trim() !== '') {
        
        if (!all_users.includes(username)) {
            all_users.push(username);
            res.redirect(`/chat?username=${username}`);
        } else {
            res.redirect('/public/login_error.html');
        }

    } else {
        res.redirect('/');
    }
});

// Manejar la solicitud de la página de chat
app.get('/chat', (req, res) => {
    res.sendFile(__dirname + '/public/chat.html');
});
```

Con el siguiente bloque de código se manejan todas las solicitudes que realiza el usuario desde el cliente:
```js
//------------------- GESTION SOCKETS IO
//-- Evento: Nueva conexion recibida
io.on('connect', (socket) => {

    console.log('** NUEVA CONEXIÓN **'.yellow);

    //-- Mensaje recibido: Reenviarlo a todos los clientes conectados
    socket.on('message', ( [username, message] ) => {
        
        console.log(`Mensaje recibido de ${username}: ${message}`);

        //----- Gestionar tipo de mensajes y dónde mostrarlos -----
        if (message.includes("BIENVENIDO")) {  //-- MENSAJE BIENVENIDA

            //-- Solo se envía al cliente
            socket.send(message);

            socket.broadcast.emit("rest-of-users", `${username} SE HA UNIDO AL CHAT`);

        } else if (message.startsWith('/')) {  //-- COMANDOS

            comando = message.split('/')[1];

            //-- Gestionar comandos
            switch (comando) {
                case 'help':
                    socket.emit("comando", `Los comandos disponibles son: /${comandos_disponibes.join(", /")}`);
                    break;

                case 'list':
                    socket.emit("comando", `Los usuarios conectados son: ${all_users.join(", ")}`);
                    break;

                case 'hello':
                    socket.emit("comando", 'Bienvenido al chat, espero que disfrute de la experiencia :)');
                    break;

                case 'date':
                    socket.emit("comando", `La fecha actual es: ${getDate()}`);
                    break;

                default:
                    socket.emit("comando", 'Comando no encontrado, use "/help" para obtener una lista con todos los comandos disponibles.');
                    break;
            }
            
            
        } else {  //-- MENSAJE NORMAL

            //-- Reenviarlo a todos los clientes conectados
            io.send(`${username}: ${message}`);

        }
    });

    //-- Evento de desconexión
    socket.on('disconnect', () => {
        if (socket.username) {
            io.send('message', { username: 'Servidor', message: `${socket.username} se ha desconectado` });
        }
    });

});
```

Al final del código se lanza el servidor HTTP.
```js
//-- Lanzar el servidor HTTP
//-- ¡Que empiecen los juegos de los WebSockets!
server.listen(PUERTO);
console.log("Escuchando en puerto: " + PUERTO);
```

Para obtener la fecha cuando el usuario hace uso del comando "/date" se usa la siguiente función:
```js
function getDate() {
    //-- padStart asegura que tenga dos dígitos, añadiendo 0 delante si fuese necesario
    const date = new Date();
    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, '0');  //-- Se le suma 1 porque da los meses del 0 al 11
    const day = String(date.getDate()).padStart(2, '0');
    const hours = String(date.getHours()).padStart(2, '0');
    const minutes = String(date.getMinutes()).padStart(2, '0');
    const seconds = String(date.getSeconds()).padStart(2, '0');

    //-- Formato para sacar la fecha YYYY-MM-DD hh:mm:ss
    return `${year}-${month}-${day} ${hours}:${minutes}:${seconds}`;
}
```
## chat.js
Al incio del código también se importan los módulos necesarios y se declaran varias constantes que se van a utilizar.
```js
//-- Elementos del interfaz
const display = document.getElementById("display");
const msg_entry = document.getElementById("msg_entry");
const disconnect_btn = document.getElementById("boton_desconectar");

//-- Archivo de audio para cunado se envíen mensajes
const audioMensaje = document.getElementById("miAudio")

//-- Crear un websocket. Se establece la conexión con el servidor
const socket = io();

const urlParams = new URLSearchParams(window.location.search);
const username = urlParams.get('username');
```

Para saber qué tiene que hacer cada vez que reciba un evento del servidor, se declaran los siguientes evenos de escucha, que agregan al chat diferentes mensajes en función de lo que se requiera.
```js
socket.on("connect", () => {
    //-- Enviar mensaje inicial
    socket.send([username, "BIENVENIDO AL CHAT"]);
});         

socket.on("disconnect", ()=> {
    display.innerHTML="¡¡DESCONECTADO!!"
})

socket.on("message", (msg)=>{
    display.innerHTML += '<p style="color:blue">' + msg + '</p>';
    audioMensaje.play();
});

socket.on("comando", (msg)=>{
    display.innerHTML += '<p style="color:red">' + msg + '</p>';
});

socket.on("rest-of-users", (msg)=>{
    display.innerHTML += '<p style="color:blue">' + msg + '</p>';
});
```

Cada vez que se pulse el botón de enviar se mandará al servidor el mensaje y lo procesará, por si por ejemplo fuse un comando.
```js
//-- Al apretar el botón se envía un mensaje al servidor
msg_entry.onchange = () => {

    if (msg_entry.value) {
        socket.send([username, msg_entry.value]);

        //-- Borrar el mensaje actual
        msg_entry.value = "";
    }
    
}
```

# Manual de usuario
## Puesta en marcha del chat
1. Debe descargar la carpeta P3 de mi directorio de prácticas. Puede hacerlo [aquí](https://github.com/samuelb01/LTAW-Practicas/tree/main/P3).
2. Debe descargar [Visual Studio Code](https://code.visualstudio.com/) y [Node.js](https://nodejs.org/en).
3. Una vez instalado Visual Studio Code debe ejecutar con node.js el archivo server-chat.js.
![comando](https://github.com/samuelb01/LTAW-Practicas/blob/bb848901f69058708b82b16e356999f98e3356c0/P3/wiki/comandoP3.png)
4. Dirígase a su navegador de confianza e introduzca en la barra de búsqueda la dirección: [http://localhost:9090/](http://localhost:9090/)
5. Primero tendrá que hacer login, introduciendo un nombre de usuario que no exista ya.
![login-normal](https://github.com/samuelb01/LTAW-Practicas/blob/104d106c43669f13b89c105a3301edcc51346e0f/P3/wiki/login.png)
![usuario-existe](https://github.com/samuelb01/LTAW-Practicas/blob/104d106c43669f13b89c105a3301edcc51346e0f/P3/wiki/usuario-existe.png)
6. ¡Una vez acceda al chat ya será libre de chatear con sus amigos!
![chat](https://github.com/samuelb01/LTAW-Practicas/blob/104d106c43669f13b89c105a3301edcc51346e0f/P3/wiki/mensajes.png)
7. Por último, hay una serie de comandos disponibles, si introducce el comando "/help" podrá verlos.
![comandos](https://github.com/samuelb01/LTAW-Practicas/blob/104d106c43669f13b89c105a3301edcc51346e0f/P3/wiki/comandos.png)

# Licencia
![Licencia](https://github.com/samuelb01/LTAW-Practicas/blob/259a7060da11a324dcbf14109d294891369e5fb4/P1/wiki/licencia_CC-By-SA.png)
