![](https://github.com/samuelb01/LTAW-Practicas/blob/7e7de380031548238547d718b5bd569b1f16648f/P0/wiki/logo-eif.jpg)

## Contenido
* [Introducción](#Introducción)
* [Mejoras implementadas](#Mejoras-implementadas)
* [Documentación técnica](#Documentación-técnica)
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
Para la realización de la práctica ha sid necesario incluir las siguientes dependencias de librerías:
```{
  "dependencies": {
    "colors": "^1.4.0",
    "express": "^4.19.2",
    "socket.io": "^4.7.5"
  }
}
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
