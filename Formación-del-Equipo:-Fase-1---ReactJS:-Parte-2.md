## Temas a tratar

1. Visual Studio Code y extensiones recomendadas.
2. Fundamentos de programación.
3. Introducción a JavaScript ¿Cuanto JavaScript debo saber?
4. Que son los componentes en React, diferencia entre Class Component y Functional Component.
5. Creamos nuestro primer componente.
6. Comunicación entre componentes

+ [Video de la Fase 2 - Parte 1: VS Code y Fundamentos de Programación](https://gitlab.com/reya/videos-formacion/-/raw/master/Fase%202%20Parte%201.rar?inline=false)
+ [Video de la Fase 2 - Parte 2: Introducción a JavaScript](https://gitlab.com/reya/videos-formacion/-/raw/master/Fase%202%20Parte%202%20-%20JavaScript%20Intro.rar?inline=false)
+ [Video de la Fase 2 - Parte 3: JavaScript Funciones y Objetos](https://gitlab.com/reya/videos-formacion/-/raw/master/Fase%202%20Parte%203%20-%20JavaScript%20Funciones%20y%20Objetos.rar?inline=false)
+ [Video de la Fase 2 - Parte 4: JavaScript Operaciones sobre Arreglos](https://gitlab.com/reya/videos-formacion/-/raw/master/Fase%202%20Parte%204%20-%20JavaScript%20Operaciones%20sobre%20Arreglos.rar?inline=false)
+ [Fase 2 Parte 5: JavaScript - Mas Funciones sobre Arreglos - kickoff Tech talks](https://gitlab.com/reya/videos-formacion/-/raw/master/Fase%202%20Parte%205%20-%20Mas%20Funciones%20sobre%20Arreglos%20-%20kickoff%20Tech%20talks.rar?inline=false)
+ [Fase 2 Parte 6: JavaScript - Programación Funcional](https://gitlab.com/reya/videos-formacion/-/raw/master/Fase%202%20Parte%206%20-%20Programacion%20funcional.rar?inline=false)
+ [Fase 2 Parte 7: JavaScript - POO](https://gitlab.com/reya/videos-formacion/-/raw/master/Fase%202%20Parte%207%20-%20POO.rar?inline=false)
+ [Fase 2 Parte 8: JavaScript - Promesas](https://gitlab.com/reya/videos-formacion/-/raw/master/Fase%202%20Parte%208%20-%20Promesas.rar?inline=false)
+ [Fase 2 Parte 9: JavaScript - Fetch](https://gitlab.com/reya/videos-formacion/-/raw/master/Fase%202%20Parte%209%20-%20Fetch.rar?inline=false)
+ [Fase 2 Parte 10: React - Functional Component - Hooks](https://gitlab.com/reya/videos-formacion/-/raw/master/Fase%202%20Parte%2010%20-%20Functional%20Component%20-%20React%20Hooks.zip?inline=false)

## Contenido

* **Visual Studio Code y extensiones recomendadas.**
  1. Pasos para abrir nuestro proyecto con VS Code con comandos:

     > Primero debemos tener instalado VS Code en nuestros equipos.

     a) Con el comando `cd` nos movemos hasta la carpeta del proyecto.

     b) Ahí ejecutamos el comando: `code .`, se abre VS Code con nuestro código fuente.

  2. Extensiones recomendadas para el desarrollo con React
     
     * Vscode-icons
     * JavaScript (ES6) code snippets
     * Bracket Pair Colorizer 2
     * Reactjs code Snippets
     * Generate-react-component
     * Prettier - Code formatter
     * EditorConfig for VS Code



* **Fundamentos de programación**
  1. Operadores, Lógicos -> NOT `!`, AND `&&`, OR `||` Relacionales ->`==`, `===`, `!=`, `>=`, `<=`, `>`, `<`, Matemáticos -> `*`, `/`, `+`, `-`, `**`

  2. Tipos de datos de una variable -> `booleanos`, `numericos`, `strings` y `arrays`

  3. Estructuras o flujos de control, Decisiones -> `if`, `else if`, `switch...break`, Cíclicas -> `for`, `for...in`, `while` la sentencia `break`. 

* **Introducción a JavaScript ¿Cuanto JavaScript debo saber?**

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Document</title>
  </head>
  <body>
    <h1>Introducción a JavaScript</h1>
  </body>
  <script src="app.js"></script>
</html>
```
  
  1. Variables, declaración con -> `var`, `let` y `const`, nombrarlas como camelCase -> `miVariable`, `soyUnaVariable`, `initialState` 
     
     > Convención: Nosotros en React vamos a usar siempre `let` Y `const`

  2. Entorno o Scope de una variable (Diferencia entre var, let y const)

```js
// Scope VAR

var musica = "Rock";

if (musica) {
  var musica = "Electro";
  console.log("Dentro del IF ", musica);
}
console.log("Fuera del IF ", musica);

// Scope LET

let comida = "Empanada";

if (comida) {
  let comida = "Sopa";
  console.log("Dentro del IF ", comida);
  comida = "Pizza";
  console.log("Dentro del IF ", comida);
}
console.log("Fuera del IF ", comida);

// Scope CONST

const color = "Rojo";

if (color) {
  const color = "Verde";
  console.log("Dentro del IF ", color);
}
console.log("Fuera del IF ", color);

```

  3. Operaciones de concatenación de Strings

```js
// Concatenacion de cadenas
const nombre = "Ariel";
const apellido = "Duarte";

// Ejemplo con operador +
let nombreCompleto = nombre + " " + apellido;
console.log(nombreCompleto);

// Ejemplo Template String
nombreCompleto = `${nombre} ${apellido}`;
console.log(nombreCompleto);

```

  4. Funciones, tipos de funciones -> como nombrar funciones camelCase -> `miFuncionBuscar()`:
     
     a) Function declaration `function fDec()=>{...}` y function expresion `const fExp = function() => {...}`

     b) Las arrow functions `const fArr = () => ()`

     c) Funciones con parámetros `const fArr = (param1, param2) => {console.log(param1, param2)}`

     d) Funciones que retornan valores `function fSuma(a,b)=>{return a+b;}` `const fSuma = (a, b) => (a+b)`

     > Convención: Nosotros en React vamos usar siempre arrow function para definir comportamientos en el componente y function declaration para definir componentes

```js
// Ejemplo de una funcion

const resta = (numero1, numero2) => (numero1 - numero2);

let total = 180;

total = suma(total, 300);

total = resta(total, 50);

console.log("El total final es: " + total);

function suma(numero1, numero2) {
  return numero1 + numero2;
}

 function multiplicar(numero1, numero2) {
   return numero1 * numero2;
}
```

 5. Objetos en JavaScript: Literal Object

    > Nota: Literal Object; Es el mecanismo principal de manejo de datos en JavaScript, y tiene la misma estructura de un documento JSON.
    
    + Siempre se definen con `const`  y se puede acceder a sus valores con el nombre del atributo o campo(clave -> valor);
    
```js
   const persona = {
    nombre: "Ariel" ,
    apellido: "Duarte",
    profesion: "Arquitecto de Software",
    cargos: ["Diseño", "Analisis", "Desarrollador"],
    equipo: {
      alias: "ZPuppies",
      integrantes: ["Ivan", "Javier", "Jair"]
    }
   }
    
let empleado = persona.nombre +" "+ persona.apellido;
console.log('Nombre del empleado: ', empleado);
```

 6. Destructoración de objetos: Object Destructuring
    + Es un mecanismo muy usado a partir de ES6 para acceder a los datos de un objeto
    
```js
    let { nombre, apellido } = persona;
    let empleado = `Nombre del empleado: ${nombre} ${apellido}`
    console.log(empleado);

    let { alias } = persona.equipo;
    console.log("El nombre del equipo es :", alias);
``` 

 7. Spread Operator

```js
    // Ejemplos Spread Operator
    let lenguajes = ["js", "css", "html"];
    let frameworks = ["react", "laravel", "django"];

    let combinationConcat = lenguajes.concat(frameworks);
    console.log(combinationConcat);

    let combinationSpread = [...lenguajes, ...frameworks];
    console.log(combinationSpread);

    // Otro ejemplo
    const banda = {
     nombre: "Black Sabbath",
     genero: "doom",
     canciones: ["Paranoid", "Planet Caravan", "Warning"],
    };

    // Queremos agregar un nuevo item a la lista de canciones
    const nuevaCancion = "Die Young";
    const { canciones } = banda;
    const nuevaListaCanciones = [...canciones, nuevaCancion];
    const banda2 = { ...banda, canciones: nuevaListaCanciones };
    console.log(banda2);
     
``` 
 
 8. Unir objetos: Object Literal Enhancement
 
```js
    // Nuestro modelo maneja asi los datos
    // const banda = {
    //   nombre: "...",
    //   genero: "...",
    //   canciones: [],
    // };

    // Datos de bandas que viene de algun formulario
     const nombre = "Black Sabbath";
     const genero = "doom";
     const canciones = ["Paranoid", "Planet Caravan", "Warning"];

    // La operacion normal seria asignacionar por campo
    const banda1 = {
     nombre: nombre,
     genero: genero,
     canciones: canciones,
    };

    // Operaciones Enhacement
    const banda2 = { nombre, genero, canciones };
    console.log(banda2);
```

 9. Funciones sobre arreglos en ES5 y ES6 

    9.1 Funciones de iteración `forEach()`, `map()`.

    9.2 Funciones de filtro/búsqueda `find()`, `filter()`, `includes()`, `indexOf()`, `some()`.

    9.3 Funciones de Ordenamiento `sort()`.

    9.5 Función `reduce()`: acumulador.

    9.6 Funciones para agregar/eliminar items `push()`, `splice()`.

    9.7 Función `Object.keys`: Devuelve las keys (campos) de un array de objetos.

> Mas funciones sobre arreglos -> https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Objetos_globales/Array

```js
    const personas = [
      { nombre: "David", edad: 36, aprendiendo: "Reactjs" },
      { nombre: "Ace", edad: 18, aprendiendo: "HTML" },
      { nombre: "Jake", edad: 15, aprendiendo: "PHP" },
      { nombre: "Kate", edad: 41, aprendiendo: "Java" },
      { nombre: "Claudette", edad: 32, aprendiendo: "Angular" },
       { nombre: "Jeff", edad: 21, aprendiendo: "Vuejs" },
     ];

     // Ejemplo de forEach
     console.log("====================================");
     console.log("Lista de Personas:");
     console.log("====================================");
     personas.forEach((persona) => {
       console.log(`* ${persona.nombre} Edad: ${persona.edad}`);
     });

     // Ejemplo de map operator
     console.log("====================================");
     console.log("Lista de Personas:");
     console.log("====================================");
     personas.map((persona) => {
       console.log(`* ${persona.nombre}`);
     });

     const nuevaLista = personas.map((persona) => {
     let mayorDeEdad = true;
     if (persona.edad > 18) {
       mayorDeEdad = true;
     }
     return {
       ...persona,
       esAdulto: mayorDeEdad,
      };
    });

    console.log("====================================");
    console.log("Nueva Lista de Personas con un campo si es mayor:");
    console.log("====================================");
    personas.forEach((persona) => {
      console.log(`* ${persona.nombre} ${persona.esAdulto ? "Es un adulto" : "Es menor de edad"}`);
    });

    // Ejemplo de filter operator
    const mayores = personas.filter((personas) => {
      return personas.edad > 40;
    });

    console.log("====================================");
    console.log("Personas Mayores a 40:");
    console.log("====================================");
    mayores.map((persona) => {
     console.log(`* ${persona.nombre}`);
    });

    // Ejemplo de find operator
    const resultadoDeLaBusqueda = personas.find((persona) => {
      return persona.nombre === "Ace";
    });

    console.log(resultadoDeLaBusqueda);

    // Ejemplo de Object.keys
    // El Object.keys, podria ser util para verificar si exise una clave en json
    const persona = { nombre: "Carlos", edad: 55, profesion: "Desarrollador Web" };
    console.log(Object.keys(persona));
```

 10. Paradigmas de Programación

 **¿Qué es un paradigma de programación?** Es un estilo de programación, una forma de pensar sobre la construcción de software. Un paradigma de  programación no se refiere a un lenguaje específico sino a una forma de programar, una metodología. Algunos idiomas facilitan la escritura en algunos paradigmas pero no en otros.

**La programación funcional (FP)** es un paradigma de programación, un estilo de construcción de la estructura y los elementos de los programas de computadora, que trata la computación como la evaluación de funciones matemáticas y evita el estado cambiante y los datos mutables.

**La programación orientada a objetos (OOP)** es un paradigma de programación basado en el concepto de" objetos ", que puede contener datos, en forma de campos, a menudo conocidos como atributos; y código, en forma de procedimientos, a menudo conocidos como métodos

## Programación Funcional

Como hemos resaltado antes, se trata de un paradigma de programación; un estilo de construir la estructura y elementos de una aplicación, viendo la computación como la evaluación de funciones matemáticas, huyendo de aquellas prácticas que provocan cambios de estado y mutación de los datos.

- ¿Que rayos es eso? ... 😵 (con voz de Breakman)

Si no te has enterado es normal, acostumbrado a una única manera de programar, es complicado comprenderlo de forma teórica, pero vamos con un ejemplo práctico:

Así es como a la mayoría nos enseñaron a programar por defecto (de manera imperativa):

```js
const numbers = [1, 2, 3, 4];
let doubled = [];

for(let i=0; i<numbers.length; i++){
  doubled.push(numbers[i]*2);
}

console.log(doubled) //==> [2, 4, 6, 8]
```

Así es como se haría de forma declarativa (usando programación funcional):

```js
const numbers = [1, 2, 3, 4];
const doubled = numbers.map(n => n*2);

console.log(doubled) //==> [2, 4, 6, 8];
```

En ambos ejemplos nuestro objetivo era obtener el doble de cada valor de un array. En la primera versión imperativa, usamos un contador que es nuestro estado de recorrido del primer array `for(let i=0; i<numbers.length; i++)` para saber dónde insertar el doble de cada valor en el segundo array `doubled.push(numbers[i]*2)`. 

Con la manera declarativa nos olvidamos del contador y nos centramos en especificar la función que queremos aplicar `numbers.map(n => n*2)`. Es decir, cuando usamos programación declarativa, las sentencias declaran QUÉ hacer, delegando en otra función, pero no CÓMO hacerlo, a diferencia de la programación imperativa. 

**Principios de la Programación Funcional:**

    * Asegurar inmutabilidad de los datos con los que trabaja tu aplicación.
    * Usar funciones puras.
    * Uso de funciones de orden superior.  
    * Uso del currying.
    * Composición de funciones.

### Inmutabilidad 
Algo es inmutable cuando no se puede modificar.

En el contexto de la programación, una variable es inmutable cuando su valor no se puede modificar. Y un objeto lo es cuando su estado no puede ser actualizado tras la creación del objeto.

Es por tanto una forma de asegurarnos que nuestro objeto no se modifica en lugares inesperados, afectando con ello la ejecución de nuestro programa.

```js
// Ejemplo de un dato mutado
let foo = [1, 2, 3];
let bar = foo;
bar.push(10000);

console.log(foo) // el Objeto Original esta mutado
console.log(bar); // Nuevo Objeto

// Un solucion de ES6 para evitar la mutación del datos
let foo = [1, 2, 3];
let bar = [...foo, 10000];
console.log(foo); // Objeto original
console.log(bar); // Nuevo Objeto
```

### Funciones puras

Una función pura es aquella cuyo resultado será siempre el mismo para un mismo valor de entrada, es decir, es determinista y sólo depende del argumento recibido; tiene transparencia referencial. Además no tiene efectos colaterales (no modifica ninguna variable global ni local).

```js
function double(n) {
  return n * 2;
}
```

Esta función recibe un parámetro de entrada 'n' que no se modifica (no muta), y devuelve siempre el mismo resultado para ese valor de entrada.

Algunos indicadores de que una función es impura son:

    No tiene argumentos de entrada.
    No devuelve ningún valor.
    Usa 'this'.
    Usa variables globales.

Ejemplos de funciones impuras son:

```js
// Impura: Devuelve void y modifica el entorno.
console.log("Hola");

// Impura: No tiene argumento de entrada y su resultado es no determinista.
Math.random();

// Impura: Modifica el array como efecto colateral.
array.splice(2, 3);
```

El uso de funciones puras en lugar de funciones o métodos impuros nos asegura que nuestros datos no se vean alterados accidentalmente, además, como podrás apreciar mejor posteriormente, hace que nuestro código se descomponga en funciones más reutilizables y fáciles de testear, y tendrá una mayor legibilidad.

### Funciones de orden superior

![](https://images.squarespace-cdn.com/content/v1/56cdb491a3360cdd18de5e16/1504964297295-LZW1O0Y74EFVNZ00NPRK/ke17ZwdGBToddI8pDm48kKFcR3l26f9cN3F_7nRWb6JZw-zPPgdn4jUwVcJE1ZvWEtT5uBSRWt4vQZAgTJucoTqqXjS3CfNDSuuf31e0tVEHYIGXmdyWqjByq32HCsJTS0f7u11j_ayOIrnAeaZpdFtO8nJtk629tZGIWiyY3XQ/PF_JS.png?format=1000w)

Las funciones de orden superior son aquellas que reciben una o más funciones como argumento o bien devuelven funciones como resultado. Nos interesan porque nos permiten reutilizar la forma de ejecutar otras funciones. En especial nos serán muy útiles map, filter y reduce, los pilares de la programación funcional en JavaScript, su interés principal está en usarlo sobre arrays.

    * **map**: El resultado conserva la forma del argumento de entrada, probablemente con diferente tipo.
    * **filter**: El resultado tendrá la misma forma que el argumento de entrada, probablemente de menor longitud.
    * **reduce**: El resultado puede quedar totalmente transformado.

```js
[1, 2, 3].map(n => n+1); // => [2, 3, 4]

[1, 2, 3].filter(n => n>1); // => [2, 3]

[1, 2, 3].reduce((acc, n) => acc + n, 0);
// 0 + 1 => 1
// 1 + 2 => 3
// 3 + 3 => 6
// => 6
```

## Programación Orientada a Objetos: Clases, Constructor, Atributos(Campos), Metodos(funciones), Instancia(new), Herencia (extends)
```js
class Tarea {
  constructor(nombre, prioridad, estado) {
    this.nombre = nombre;
    this.prioridad = prioridad;
    this.estado = estado;
  }

  cambiarEstadoTarea(nuevoEstado) {
    this.estado = nuevoEstado;
  }

  imprimirTarea() {
    console.log("====================================");
    console.log("Tarea: ", this.nombre);
    console.log("Prioridad: ", this.prioridad);
    console.log("Estado: ", this.estado);
    console.log("====================================");
  }
}

// Creamos el objeto
let tarea1 = new Tarea("Preparar Mate", "Alta", "Pendiente");

// Imprimimos el objeto
tarea1.imprimirTarea();

// Modificamos el estado
tarea1.cambiarEstadoTarea("En progreso");

// Imprimimos el objeto y vemos si cambio el estado
tarea1.imprimirTarea();
```

+ Ejemplo de Herencia
```js
class Tarea {
  constructor(nombre, estado) {
    this.nombre = nombre;
    this.estado = estado;
  }

  cambiarEstadoTarea(nuevoEstado) {
    this.estado = nuevoEstado;
  }

  imprimirTarea() {
    console.log("====================================");
    console.log("**************Tarea******************");
    console.log("====================================");
    console.log("Tarea: ", this.nombre);
    console.log("Estado: ", this.estado);
  }
}

// Ejemplo de Herencia
class AsignacionTarea extends Tarea {
  constructor(responsable, nombre, estado) {
    super(nombre, estado);
    this.responsable = responsable;
  }

  // Reutizamos el metodo imprimirTarea() tarea que esta en el padre
  imprimirTareaResponsable() {
    this.imprimirTarea();
    console.log("Responsable: ", this.responsable);
  }
}

// Creamos una instancia de la clase
let asignacionTarea = new AsignacionTarea(
  "Ariel Duarte",
  "Limpieza de codigo",
  "En Progreso"
);

asignacionTarea.imprimirTareaResponsable();
```

 11. Funciones Asincronas: Promises -> `new Promise`, `resolve`, `reject`, `.then` y `.catch` Ejemplo con `setTimeOut`

+  https://lemoncode.net/lemoncode-blog/2018/1/29/javascript-asincrono

```js
     const aplicarDescuentos = new Promise((resolve, reject) => {
     setTimeout(() => {
       let descuento = true;

       if (descuento) {
         resolve("Descuento aplicado!");
       } else {
         reject("No se puede aplicar el desuento.");
       }
      }, 5000);
     });

     aplicarDescuentos.then((resultado) => {
       console.log(resultado);
     })
     .catch((error) => {
      console.error(error);
     });
``` 

 12. Promesas con Ajax: Ejemplo de una petición Ajax con `new XMLHttpRequest()`
     
```js
     const obtenerListaPersonas = (cantidad) =>
     new Promise((resolve, reject) => {
      const api = `https://randomuser.me/api/?results=${cantidad}&nat=us`;

      // llamado a ajax
      const xhr = new XMLHttpRequest();

      // abrir la conexion
      xhr.open("GET", api, true);

     // send
     xhr.send();

     // load
     xhr.onload = () => {
      if (xhr.status === 200) {
        resolve(JSON.parse(xhr.responseText));
      } else {
        reject(Error(xhr.statusText));
      }

      // opcional (on error)
      xhr.onerror = (error) => reject(error);
      };
    });
    
    // Llamamos a la funcion promesa
    let cantidad = 50;
    obtenerListaPersonas(cantidad).then(
    ({ results }) => {
     console.log("====================================");
     console.log("Resultado de la busqueda con");
     console.log("====================================");
       results.map((item) => {
          console.log(`* ${item.name.first} ${item.name.last}`);
       });
     },
       (error) => console.error(new Error("Hubo un error" + error))
     );
```

  13. Ejemplo de una petición Ajax con `fetch()` 
> La API Fetch proporciona una interfaz JavaScript para acceder y manipular partes del canal HTTP, tales como peticiones y respuestas. También provee un método global fetch() que proporciona una forma fácil y lógica de obtener recursos de forma asíncrona por la red.
> Este tipo de funcionalidad se conseguía previamente haciendo uso de XMLHttpRequest. Fetch proporciona una alternativa mejor que puede ser empleada fácilmente por otras tecnologías como Service Workers. Fetch también aporta un único lugar lógico en el que definir otros conceptos relacionados con HTTP como CORS y extensiones para HTTP.

```js
      const obtenerListaPersonas = (cantidad) => {
          const url = `https://randomuser.me/api/?results=${cantidad}&nat=us`;
          return fetch(url).then((response) => response.json());
      };

     // Llamamos a la funcion fetch, que tambien es una promesa
     let cantidad = 50;
     obtenerListaPersonas(cantidad).then(
        ({ results }) => {
            console.log("====================================");
            console.log("Resultado de la busqueda con Fetch");
            console.log("====================================");
            results.map((item) => {
              console.log(`* ${item.name.first} ${item.name.last}`);
            });
         },
       (error) => console.error(new Error("Hubo un error" + error))
      );

```

14. Imprimir la lista en el HTML

```js
const obtenerListaPersonas = (cantidad) => {
  const url = `https://randomuser.me/api/?results=${cantidad}&nat=us`;
  return fetch(url).then((response) => response.json());
};

const imprimirHTML = (personas) => {
  let listaHtml = "";
  personas.forEach((persona) => {
    listaHtml += `
    <li>
      <img src="${persona.picture.thumbnail}"></img> ${persona.name.first} ${persona.name.last}
    </li>
    `;
  });
  html = `
     <h1>Lista de Personas</h1>
     <ul>${listaHtml}</ul>
     
     `;
  const contenerApp = document.querySelector("#app");
  contenerApp.innerHTML = html;
};

// Llamamos a la funcion fetch y imprimimos los resultado en el HTML
let cantidad = 10;
obtenerListaPersonas(cantidad).then(
  ({ results }) => imprimirHTML(results),
  (error) => console.error(new Error("Hubo un error" + error))
);
```
 
### Volvemos al mundo React 

* **Que son los componentes en React, diferencia entre Class Component y Functional Component**

* **Creamos nuestro primer componente en React**
  
  + **Nota**: nosotros vamos a usar `Functional Component` con `React Hooks`; con esto vamos a evitar usar la metologia de POO con la que trabajaba React Antiguamente.

* **Comunicación entre componentes**
  1. Props: ¿Que son?