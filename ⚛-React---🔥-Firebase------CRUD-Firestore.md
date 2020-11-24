### Creamos una react app para conectar con el firestore

```
npx create-react-app crud-firestore
cd crud-firestore
code .
npm start
``` 

### CRUD Firestore

Si no conoces Firestore no te preocupes, aquí viene un ejemplo para practicar. Firestore es un servicio de Firebase (creado por Google) para almacenar collection (base de datos no relacionales) y utilizarlas de forma gratuita.

### Crear Proyecto en Firebase

Dirigete a https://firebase.google.com/

accede con alguna cuenta de Gmail y listo!

    1. Pinchamos en añadir proyecto le di el nombre de `crud-react-firebase`
    2. Nos vamos a Cloud Firestore, le crear base de datos
    3. Seleccionamos iniciar en modo de prueba y la ubicacion por defecto le damos HABILITAR
    4. Listo ✔
    5. Creamos una coleccion llamada `tareas`
    6. ID del documento: Seleccionamos ID Automatico
    7. Creamos 3 campos `name`, `status` todos de tipo String y le agregamos valores aleatorios, le damos GUARDAR
    
[![firebase-collection.jpg](https://i.postimg.cc/jdrRkfM4/firebase-collection.jpg)](https://postimg.cc/XXQMrrSr)


### Configurar Firebase en React

En este ejemplo utilizaremos un proyecto limpio de React, pero es importante instalar Firebase con:

```
npm i firebase
```

### Registar la aplicación en Firebase

1. Dentro de Firebase vamos a configuración del proyecto, es el icono de una tuerca ⚙ que se encuentra a la derecha de 🏚 Información General
2. Vamos a la sección de `Tus aplicaciones` y seleccionamos el boton de enlace **</>**
3. En la seccion **Añadir Firebase a tu aplicación web**, le damos un apodo a nuestra aplicación por ejemplo `my-crud-react-app`
4. Le damos el botón de Registrar Aplicación y no envia a la seccion de **Añadir SDK de Firebase**
5. de aca necesitamos el apiKey, pero antes vamos a crear un archivo en la carpeta `src` llamado `fireabase.js`
6. Copiamos los datos de configuración de firebase para nuestra app y el contentido del archivo `fireabase.js` tiene que quedar algo asi;

```js
import firebase from 'firebase/app'
import 'firebase/firestore'

const firebaseConfig = {
    apiKey: "AIzaSyA3X1diBFZPzZZpEs8zaJLAFIQwmBHRsfM",
    authDomain: "crud-react-firebase-8f4ee.firebaseapp.com",
    databaseURL: "https://crud-react-firebase-8f4ee.firebaseio.com",
    projectId: "crud-react-firebase-8f4ee",
    storageBucket: "crud-react-firebase-8f4ee.appspot.com",
    messagingSenderId: "232074208526",
    appId: "1:232074208526:web:5987846963050ccd03235f"
};
// Initialize Firebase
firebase.initializeApp(firebaseConfig);

export {firebase};

```
###  Bootstrap

En la carpeta public vamos a ir al index.html y cargamos este enlace a bootstrap para usar sus clases en el proyecto dentro del <head>

```html
<head>
<title>React App</title>
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/css/bootstrap.min.css" integrity="sha384-Vkoo8x4CGsO3+Hhxv8T/Q5PaXtkKtu6ug5TOeNV6gBiFeWPGFN9MuhOf23Q9Ifjh" crossorigin="anonymous">
</head>
```

### LEER documentos

https://firebase.google.com/docs/firestore/quickstart?authuser=0#read_data 

```js
import {firebase} from './firebase'

React.useEffect(() => {

    const obtenerDatos = async () => {
        const db = firebase.firestore()
        try {
            const data = await db.collection('tareas').get()
            const arrayData = data.docs.map(doc => ({id: doc.id, ...doc.data()}))
            console.log(arrayData)      
        } catch (error) {
            console.log(error)
        }
    }
    obtenerDatos()

}, [])
```

#### Si queremos mostrarlo en el html usamos el useState

```js
import React, { useState, useEffect } from "react";
import { firebase } from "./fireabase";
```

```js
const [tareas, setTareas] = useState([]);

   useEffect(() => {

    const obtenerDatos = async () => {
        const db = firebase.firestore()
        try {
            const data = await db.collection('tareas').get()
            const arrayData = data.docs.map(doc => ({id: doc.id, ...doc.data()}))
            console.log(arrayData) 
            setTareas(arrayData)     
        } catch (error) {
            console.log(error)
        }
    }
    obtenerDatos()

}, [])

```

```html
<div className="container mb-2">
    <div className="row">
        <div className="col-md-6">
            <h3>Lista de Tareas</h3>
            <ul className="list-group">
            {
                tareas.map(item => (
                <li className="list-group-item" key={item.id}>
                  <span>{item.name}</span>
                    <button 
                        className="btn btn-danger btn-sm float-right"
                    >
                        Eliminar
                    </button>
                    <button 
                        className="btn btn-warning btn-sm float-right mr-2"
                    >
                        Editar
                    </button>
                </li>
                ))
            }
            </ul>
        </div>
        <div className="col-md-6">
            formulario
        </div>
    </div>
</div>
```

### AGREGAR documentos

https://firebase.google.com/docs/firestore/manage-data/add-data?authuser=0

```js
import React, { useState, useEffect } from "react";
import { firebase } from "./fireabase";
```

```js
const agregar = async (e) => {
    e.preventDefault();
    if (!tarea.trim()) {
      console.log("sin texto");
      return;
    }
    console.log(tarea);

    // Llamada a la api para agregar con .add()
    try {
      const db = firebase.firestore();
      const nuevaTarea = {
        name: tarea,
        status: "TODO",
      };
      const data = await db.collection("tareas").add(nuevaTarea);
      setTareas([...tareas, { id: data.id, ...nuevaTarea }]);
      setTarea("");
    } catch (error) {
      console.log(error);
    }
  };
```

```html
<h3>Formulario</h3>
<form onSubmit={agregar}>
    <input 
        type="text" 
        className="form-control mb-2"
        placeholder='Ingrese Tarea'
        value={tarea}
        onChange={e => setTarea(e.target.value)}
    />
    <button 
        type='submit'
        className="btn btn-dark btn-block btn-sm"
    >
        Agregar
    </button>
</form>

```

### ELIMINAR documentos

```html
<button 
    className="btn btn-danger btn-sm float-right"
    onClick={() => eliminar(item.id)}
>
    Eliminar
</button>

```


```js
const eliminar = async (id) => {
    try {
      const db = firebase.firestore()
      await db.collection('tareas').doc(id).delete()
      const arrayFiltrado = tareas.filter(item => item.id !== id)
      setTareas(arrayFiltrado)
    } catch (error) {
      console.log(error)
    }
}

```

### EDITAR documentos

https://firebase.google.com/docs/firestore/manage-data/add-data?authuser=0#update-data

```js
const [modoEdicion, setModoEdicion] = useState(false)
const [id, setId] = useState('')
```

```html
<div className="col-md-6">
    <h3>
    {
        modoEdicion ? 'Editar Tarea' : 'Agregar Tarea'
    }
    </h3>
    <form onSubmit={agregar}>
    <input 
        type="text" 
        className="form-control mb-2"
        placeholder='Ingrese Tarea'
        value={tarea}
        onChange={e => setTarea(e.target.value)}
    />
    <button 
        type='submit'
        className={
        modoEdicion ? 'btn btn-warning btn-block btn-sm' : 
        'btn btn-dark btn-block btn-sm'
        }
    >
        {
        modoEdicion ? 'Editar' : 'Agregar'
        }
    </button>
    </form>
</div>
```

```html
<button 
    className="btn btn-warning btn-sm float-right mr-2"
    onClick={() => activarEdicion(item)}
>
    Editar
</button>
```

```js
const activarEdicion = (item) => {
    setModoEdicion(true)
    setTarea(item.name)
    setId(item.id)
}
```

```html
<form onSubmit={modoEdicion ? editar : agregar}>
```


```js
const editar = async (e) => {
    e.preventDefault()
    if(!tarea.trim()){
      console.log('vacio')
      return
    }
    try {
      const db = firebase.firestore()
      await db.collection('tareas').doc(id).update({
        name: tarea
      })
      const arrayEditado = tareas.map(item => (
        item.id === id ? {id: item.id, status: item.status, name: tarea} : item
      ))
      setTareas(arrayEditado)
      setModoEdicion(false)
      setId('')
      setTarea('')
    } catch (error) {
      console.log(error)
    }
}
```

#### Código completo del App.js

```js
import React, { useState, useEffect } from "react";
import { firebase } from "./fireabase";

function App() {
  const [tareas, setTareas] = useState([]);
  const [tarea, setTarea] = useState("");
  const [modoEdicion, setModoEdicion] = useState(false);
  const [id, setId] = React.useState("");

  const agregar = async (e) => {
    e.preventDefault();
    if (!tarea.trim()) {
      console.log("sin texto");
      return;
    }
    console.log(tarea);

    // Llamada a la api para agregar con .add()
    try {
      const db = firebase.firestore();
      const nuevaTarea = {
        name: tarea,
        status: "TODO",
      };
      const data = await db.collection("tareas").add(nuevaTarea);
      setTareas([...tareas, { id: data.id, ...nuevaTarea }]);
      setTarea("");
    } catch (error) {
      console.log(error);
    }
  };

  const eliminar = async (id) => {
    try {
      const db = firebase.firestore();
      await db.collection("tareas").doc(id).delete();
      const arrayFiltrado = tareas.filter((item) => item.id !== id);
      setTareas(arrayFiltrado);
    } catch (error) {
      console.log(error);
    }
  };

  const activarEdicion = (item) => {
    setModoEdicion(true);
    setTarea(item.name);
    setId(item.id);
  };

  const editar = async (e) => {
    e.preventDefault();
    if (!tarea.trim()) {
      console.log("vacio");
      return;
    }
    try {
      const db = firebase.firestore();
      await db.collection("tareas").doc(id).update({
        name: tarea,
      });
      const arrayEditado = tareas.map((item) =>
        item.id === id
          ? { id: item.id, status: item.status, name: tarea }
          : item
      );
      setTareas(arrayEditado);
      setModoEdicion(false);
      setId("");
      setTarea("");
    } catch (error) {
      console.log(error);
    }
  };

  useEffect(() => {
    const obtenerDatos = async () => {
      const db = firebase.firestore();
      try {
        const data = await db.collection("tareas").get();
        const arrayData = data.docs.map((doc) => ({
          id: doc.id,
          ...doc.data(),
        }));
        console.log(arrayData);
        setTareas(arrayData);
      } catch (error) {
        console.log(error);
      }
    };
    obtenerDatos();
  }, []);

  return (
    <div className="container mb-2">
      <div className="row">
        <div className="col-md-6">
          <h3>Lista de Tareas</h3>
          <ul className="list-group">
            {tareas.map((item) => (
              <li className="list-group-item" key={item.id}>
                <span>{item.name}</span>
                <button
                  className="btn btn-danger btn-sm float-right"
                  onClick={() => eliminar(item.id)}
                >
                  Eliminar
                </button>
                <button
                  className="btn btn-warning btn-sm float-right mr-2"
                  onClick={() => activarEdicion(item)}
                >
                  Editar
                </button>
              </li>
            ))}
          </ul>
        </div>
        <div className="col-md-6">
          <h3>{modoEdicion ? "Editar Tarea" : "Agregar Tarea"}</h3>
          <form onSubmit={modoEdicion ? editar : agregar}>
            <input
              type="text"
              className="form-control mb-2"
              placeholder="Ingrese Tarea"
              value={tarea}
              onChange={(e) => setTarea(e.target.value)}
            />
            <button
              type="submit"
              className={
                modoEdicion
                  ? "btn btn-warning btn-block btn-sm"
                  : "btn btn-dark btn-block btn-sm"
              }
            >
              {modoEdicion ? "Editar" : "Agregar"}
            </button>
          </form>
        </div>
      </div>
    </div>
  );
}

export default App;

```

### Deployamos nuestro CRUD al Hosting Firebase
