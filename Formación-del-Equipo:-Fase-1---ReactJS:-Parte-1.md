## Introducción al mundo de ReactJS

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
import React from "react";
import "./App.css";
import miLogo from "./imagenes/llamas.jpg";
import user from "./imagenes/user.svg";

function App() {
  const buscar = () => {
    alert("Estoy buscando");
  };

  return (
    <>
      <div className="barra">
        <ul className="avatar">
          <li>
            <img className="userImagen" src={user}></img>
          </li>
          <li className="userName">Usuario</li>
        </ul>
      </div>
      <div className="App">
        <div className="cabecera">
          <img className="imagenLogo" src={miLogo}></img>
          <h1>Recetas de Tragos</h1>
          <input className="cajaTexto" placeholder="Buscar"></input>
          <br />
          <button onClick={buscar} className="button botonBuscar">
            Buscar
          </button>
        </div>
      </div>
      <div>
        <ul className="lista">
          <li className="listaFila">
            <img src="https://www.thecocktaildb.com/images/media/drink/v0at4i1582478473.jpg" />
            <h3>Abilene</h3>
            <p>
              In a shaker half-filled with ice cubes, combine all of the
              ingredients. Shake well. Strain into a cocktail glass. In a shaker
              half-filled with ice cubes, combine all of the ingredients. Shake
              well. Strain into a cocktail glass. In a shaker half-filled with
              ice cubes, combine all of the ingredients. Shake well. Strain into
              a cocktail glass. In a shaker half-filled with ice cubes, combine
              all of the ingredients. Shake well. Strain into a cocktail glass.
            </p>
          </li>

          <li className="listaFila">
            <img src="https://www.thecocktaildb.com/images/media/drink/xuxpxt1479209317.jpg" />
            <h3>Apello</h3>
            <p>
              Gering den 151 gefolgt von der 101, die mit einer Cola oder Dr.
              Pepper Chaser serviert wird. Gering den 151 gefolgt von der 101,
              die mit einer Cola oder Dr. Pepper Chaser serviert wird. Gering
              den 151 gefolgt von der 101, die mit einer Cola oder Dr. Pepper
              Chaser serviert wird. Gering den 151 gefolgt von der 101, die mit
              einer Cola oder Dr. Pepper Chaser serviert wird. Gering den 151
              gefolgt von der 101, die mit einer Cola oder Dr. Pepper Chaser
              serviert wird.
            </p>
          </li>

          <li className="listaFila">
            <img src="https://www.thecocktaildb.com/images/media/drink/3k9qic1493068931.jpg" />
            <h3>Avalon</h3>
            <p>
              Fill a tall glass with ice. Layer the Finlandia Vodka, lemon and
              apple juices, Pisang Ambon, and top up with lemonade. Stir
              slightly and garnish with a spiralled cucumber skin and a red
              cherry. The cucumber provides zest and looks attractive. This
              drink, created by Timo Haimi, took first prize in the 1991
              Finlandia Vodka Long Drink Competition.
            </p>
          </li>

          <li className="listaFila">
            <img src="https://www.thecocktaildb.com/images/media/drink/yzva7x1504820300.jpg" />
            <h3>Addison</h3>
            <p>
              Combine and shake all ingredients (except mint) with ice and
              strain into an old-fashioned glass over ice cubes. Add the sprig
              of mint and serve.
            </p>
          </li>
        </ul>
      </div>
    </>
  );
}

export default App;


```

```css
.App {
  text-align: center;
}

.barra {
  width: 100%;
  height: 100px;
  background-color: #cc1a00;
}

.avatar {
  float: right;
  margin-right: 20px;
  list-style-type: none;
}

.userImagen {
  margin: 2px;
  width: 70px;
  border-radius: 50%;
}

.userName {
  font-weight: bold;
  color: antiquewhite;
  text-align: center;
}

.cabecera {
  text-align: center;
  background: black;
  color: red;
  font-size: 25px;
}

.imagenLogo {
  height: 200px;
  margin-left: 5px;
  margin-top: 12px;
}

.cajaTexto {
  width: 50%;
  padding: 12px 20px;
  margin: 8px 0;
  box-sizing: border-box;
}

.button {
  background-color: red;
  border: none;
  color: white;
  padding: 15px 32px;
  text-align: center;
  text-decoration: none;
  display: inline-block;
  font-size: 16px;
  margin: 50px 2px;
  cursor: pointer;
}

.botonBuscar {
  border-radius: 4px;
  border: none;
}

* {
  margin: 0;
  padding: 0;
}

.lista {
  list-style-type: none;
  width: 100%;
}

h3 {
  font: bold 20px/1.5 Helvetica, Verdana, sans-serif;
}

.listaFila > img {
  float: left;
  margin: 0 15px 0 0;
  width: 100px;
  border-radius: 50%;
}

.listaFila {
  padding: 10px;
  overflow: auto;
}

.listaFila:hover {
  background: #eee;
  cursor: pointer;
}


```

###     Ejemplo de Diseño
   
![](https://i.postimg.cc/8CTnjqZV/ejemplo-disenh.jpg)




https://www.thecocktaildb.com/api/json/v1/1/search.php?f=a


List all cocktails by first letter
https://www.thecocktaildb.com/api/json/v1/1/search.php?f=a