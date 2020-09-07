## Bienvenidos al mundo de ReactJS

[Video de la Fase 1 - Parte 1 Introducción a React](https://gitlab.com/reya/videos-formacion/-/raw/master/Fase%201%20Parte%201.rar?inline=false)

https://es.reactjs.org/

* **Nos acercamos a React**
  1. Hola Mundo React en CodeSandbox https://codesandbox.io
  2. Ejercicio Práctico probando Sandbox 
     - Instrucciones
       1) En App.js modificar los valores del `<h1>` y `<h2>` con los siguientes textos respectivamente:
          - Hola Mundo React!
          - Hice mi primera applicacion web con Sandbox
       2) En el archivo "index.js" agregar un content de tipo `<div>` con el id cuadro y que contenga el componente `<App />` asi  `<div id="cuadro"><App /></div>`
       3) Luego, en el archivo de estilos CSS, agregar el siguiente contenido (copiar y pegar):
         ```css
          #cuadro {
           position: relative;
           width: 200px;
           height: 200px;
           background-color: black;
           animation: peque 5s infinite;
           cursor: pointer;
           padding: 20px;
           text-align: center;
          }
         
         @keyframes peque {
          0% {
           top: 30px;
           left: 30px;
           width: 180px;
           height: 180px;
           border-radius: 30px;
           background-color: rgb(0, 255, 55);
          }
         100% {
          top: 0px;
          left: 0px;
          width: 250px;
          height: 250px;
          border-radius: 50px;
          background-color: rgb(255, 208, 0);
         }
        }
       ```
      4) Comparte con el profesor la url de tu primera web app

* **Quiero un entorno de desarrollo local como tiene Sandbox**
  1. Instalamos NodeJS + npm (https://nodejs.org/es/)
  2. Abrimos la terminal de windows (Windows + R Escribimos "cmd" en la pantallita ejecutar y presionamos Enter) y escribimos estos comandos;
     - npm -v 
     - node -v
  3. Instalamos Sublime Text o VS code.

* Manos al código
  1. Creación de una aplicaciones, pasos iniciales:
     - Crear una carpeta en la unidad C: llamada "react-webapps" o "react-workspace"
     - Abrimos Sublime Text, agregamos la carpeta react-webapps como proyecto
     - Abrimos un CMD (Mejor si es modo Administrador)
     - Corremos el comando: `npx create-react-app mi-primera-app`
     - Cuando termina de ejecutarse el comando, vamos a Sublime Text y ya vamos a ver todo el contenido y la estructura del proyecto

  2. Ejecutamos el proyecto en el browser
     - Abrimos un CMD y nos ubicamos en la carpeta del proyecto `mi-primera-app` (esto se hace con el comando `cd`)
     - Corremos el comando: `npm start` y automaticamente se abre el browser con nuestra app corriendo en un servidor web local.
     - Porque? como es que mi app responde a los comando NPM?

  3. Analizamos la estructura y los archivos de la aplicacion
     - El package.json
     - La carpeta `src` y sus archivos
     - Que es el `hot reload`

   
> Llegamos hasta aca y no metimos una sola linea de codigo en JavaScript :(  Muy Pronto!!


  4. Tarea de Diseño: convertir nuesta app en un buscador parecido al de google
     - Especificaciones: La tematica es que tiene que ser un buscador de receta de tragos
       1) Tiene que tenes una cabecera con un titulo o nombre de usuario en el margen superior derecho
       2) Tiene que tener una imagen como la de google en el centro pero de alguna bebida junto con un un nombre "Buscador de Recetas de Tragos"
       3) Tiene que tener una caja de texto donde ingresar el trago a buscar
       4) Tiene que tener un boton de Buscar

     Nota: Todos los elementos tienen que estar centrados en el medio de la pantalla como se muestra en el mockup:

     ![](https://i.postimg.cc/htmW4Cfn/Desarrollo-Google-Mockup.jpg)

```js
import React from 'react';
import logo from './logo.svg';
import './App.css';

function App() {
  return (
    <div className="App">
    <img src=""></img>
    <h1>Buscador de Tragos</h1>
    <input placeholder="Buscar"></input>
    <button>Buscar</button>
    </div>
  );
}

export default App;

```

###     Ejemplo de Diseño
   
![](https://i.postimg.cc/tgw08Pn7/ejemplo-disenh.jpg)




https://www.thecocktaildb.com/api/json/v1/1/search.php?f=a


List all cocktails by first letter
https://www.thecocktaildb.com/api/json/v1/1/search.php?f=a