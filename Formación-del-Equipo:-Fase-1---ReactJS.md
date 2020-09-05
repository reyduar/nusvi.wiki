## Bienvenidos al mundo de ReactJS

https://es.reactjs.org/

* **Nos acercamos a React**
  1. Hola Mundo React en CodeSandbox
  2. Ejercicio Practico probando Sandbox
     - Instrucciones
       1) En App.js modificar los valores del `<h1>` y `<h2>` con los siguientes textos respectivamente:
          - Hola Mundo React!
          - Hice mi primera applicacion web con Sandbox
       2) En el archivo "index.js" agregarle al div el identificador cuadro de esta manera: `<div id="cuadro">`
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

* **Quiero mi entorno de desarrollo local como tiene Sandbox**
  1. Instalamos NodeJS + npm (https://nodejs.org/es/)
  2. Abrimos la consola de windows (Windows + R Escribimos "cmd" en la pantallita ejecutat y presionamos Enter) y escribimos estos comandos;
     - npm -v 
     - node -v
  3. Instalamos Sublime Text o VS code.

* Manos al codigo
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
````js
import React from 'react';
import logo from './logo.svg';
import './App.css';

function App() {
  return (
    <div className="App">
    <img src="data:image/jpeg;base64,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"></img>
    <h1>Buscador de Tragos</h1>
    <input placeholder="Buscar"></input>
    <button>Buscar</button>
    </div>
  );
}

export default App;
```


     ###     Ejemplo de Diseño
     
     ![](https://i.postimg.cc/P5Jb1cmG/ejemplo-disenh.jpg)


***



https://www.thecocktaildb.com/api/json/v1/1/search.php?f=a


List all cocktails by first letter
https://www.thecocktaildb.com/api/json/v1/1/search.php?f=a