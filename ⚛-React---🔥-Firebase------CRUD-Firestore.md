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

Luego crear un archivo en la carpeta `src` llamado `fireabase.js`

```js
import firebase from 'firebase/app'
import 'firebase/firestore'

const firebaseConfig = {
    apiKey: "xxx",
    authDomain: "xxx",
    databaseURL: "xxx",
    projectId: "xxx",
    storageBucket: "xxx",
    messagingSenderId: "xxx",
    appId: "xxx"
};
// Initialize Firebase
firebase.initializeApp(firebaseConfig);

export {firebase};

```

