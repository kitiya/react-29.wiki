### Create a React App
```
$ npx create-react-app react-artist
```

### Installing React Router
```
$ npm install --save react-router-dom
```

### To run a client in an alternate port
Update the `package.json` file
```
  "scripts": {
    "start": "PORT=3001 react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
```
### Installing axios
```
$ npm install --save axios
```
---
### JSON Server
---
#### Installing the JSON server
```
$ npm install -g json-server
```

#### To start the JSON server on an alternate port
```
$ json-server -watch db.json --port 3004
```