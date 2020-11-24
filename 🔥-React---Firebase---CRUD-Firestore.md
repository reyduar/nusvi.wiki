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

    1. Pinchamos en añadir proyecto
    2. Nos vamos a database
    3. Comenzamos en modo de prueba
    4. Listo ✔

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

