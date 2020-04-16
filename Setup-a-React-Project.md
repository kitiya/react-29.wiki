# Create a React App
```
npx create-react-app react-29
```

or using `dot` if inside a project folder
```
npx create-react-app .
```

### File setup
* Delete all files but `index.js` in the `src` folder

#### Update `index.js` file
``` jsx
import React from "react";
import ReactDOM from "react-dom";

const App = () => <div>Hello World</div>;

ReactDOM.render(<App />, document.getElementById("root"));
```

#### Update `index.html` file
``` html
<header

  <!-- Normalize.css makes browsers render all elements more consistently and in line with modern standards. 
       It precisely targets only the styles that need normalizing. -->
  <link rel="stylesheet"
   href'="https://cdnjs.cloudflare.com/ajax/libs/normalize/8.0.1/normalize.min.css"
  />

  <!-- CSS Bootstrap -->
  
  <!-- Google fonts -->
  <link
    href="https://fonts.googleapis.com/css?family=Lato:300,400|Montserrat:400,500&display=swap"
    rel="stylesheet"
  />

  <!-- BootstrapCDN: Font Awesome -->
  <link
    rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.13.0/css/all.min.css"
  />

  <!-- css file -->
  <link rel="stylesheet" type="text/css" href="/css/styles.css" />
</head>

<body>
  <!-- JS Bootstrap -->
  
</body>
```

# Installing Core Dependencies
## React Router
```
npm install --save react-router-dom
```


### React Router Hash Link
[`react-router-hash-link`](https://www.npmjs.com/package/react-router-hash-link) is a solution to React Router's issue of not scrolling to `#hash-fragments` when using the `<Link>` component to navigate. See [StackOverflow](https://stackoverflow.com/questions/48223566/using-anchor-tags-in-react-router-4).
```
npm install --save react-router-hash-link
```

## axios
```
npm install --save axios
```

## node-sass
Node-sass is a library that provides binding for `Node.js` to `LibSass`, the `C` version of the popular stylesheet preprocessor, `Sass`.

It allows you to natively compile `.scss` files to `.css` at incredible speed and automatically via a connect middleware.
```
npm install --save node-sass
```

### Responsive Font Sizes
[Responsive Font Size (RFS)](https://css-tricks.com/using-a-mixin-to-take-the-math-out-of-responsive-font-sizes/) is an engine that automatically calculates and updates the `font-size` property on elements based on the dimensions of the browser viewport.
```
npm install rfs
```


# Installing Redux and Related Dependencies
## Redux
A Predictable State Container for JS Apps

```
npm install --save redux
```

## React-Redux
Official React bindings for Redux

```
npm install --save react-redux
```

## Redux-Logger
**LogRocket** is a production _Redux logging tool_ that lets you replay problems as if they happened in your own browser. Instead of guessing why errors happen, or asking users for screenshots and log dumps, LogRocket lets you replay Redux actions + state, network requests, console logs, and see a video of what the user saw.

```
npm i redux-logger
```

## Redux Reselect 
[Reselect](https://redux.js.org/recipes/computing-derived-data/) is a simple library for creating memoized, composable selector functions. Reselect selectors can be used to efficiently compute derived data from the Redux store.

* Selectors can compute derived data, allowing Redux to store the minimal possible state.
* Selectors are efficient. A selector is not recomputed unless one of its arguments changes.
* Selectors are composable. They can be used as input to other selectors.

```
npm install reselect --save
```

## Redux-Persist

[Redux Persist](https://github.com/rt2zz/redux-persist) takes your Redux state object and saves it to persisted storage. Then on app launch it retrieves this persisted state and saves it back to redux.

``` 
npm install --save redux-persist
```

## Redux-Promise
FSA-compliant promise middleware for Redux.
```
npm install --save redux-promise
```

## Redux Promise Middleware
[Redux Promise Middleware](https://www.npmjs.com/package/redux-promise-middleware) enables simple, yet robust handling of async action creators in Redux.
```
npm i redux-promise-middleware
```

# Installing CSS-Related Dependencies
## Material-UI
Install [Material-UI](https://material-ui.com/getting-started/installation/), the world's most popular React UI framework.
```
npm install @material-ui/core @material-ui/icons
```

## styled-components
Utilizing tagged template literals (a recent addition to JavaScript) and the power of CSS, [styled-components](https://styled-components.com/docs) allows you to write actual CSS code to style your components. It also removes the mapping between components and styles – using components as a low-level styling construct could not be easier!

```
npm i --save styled-components
```

Note
* [Getting Sassy with styled-components](https://medium.com/styled-components/getting-sassy-with-sass-styled-theme-9a375cfb78e8)

**Sass + Styled**

There’s no doubt that migrating an app to use `styled-components` is a big undertaking. But with its support for `themes` and great tools like [`sass-extract`](https://github.com/jgranstrom/sass-extract) and [`sass-extract-js`](https://github.com/adamgruber/sass-extract-js) we don’t need to transition all at once. We can start small and add new Styled components as we go that will live alongside our CSS components. All without fear of visual inconsistencies creeping in.

# Installing Animation-Related Dependencies
## React Reveal
[React Reveal](https://www.react-reveal.com/docs/) is an animation framework for React. It's MIT licensed, has a tiny footprint and written specifically for React in ES6. It can be used to create various cool reveal on scroll animations in your application. If you liked this package, don't forget to star the [Github repository](https://github.com/rnosov/react-reveal).

```
npm i react-reveal --save
```

#### Code Example
``` jsx
import Zoom from 'react-reveal/Zoom';

<Zoom>
  <p>Markup that will be revealed on scroll</p>
</Zoom>
```
You should see zooming animation that reveals text inside the tag. If you place this code further down the page you'll see that it'd appear as you scroll down.


## React Slick
[React slick](https://react-slick.neostack.com/docs/get-started) is a carousel component built with React. It is a react port of **slick carousel**.

```
npm install react-slick --save
```

#### Install slick-carousel for css and font
```
npm install slick-carousel --save
```

#### Include CSS in your project
``` jsx
import "~slick-carousel/slick/slick.css"; 
import "~slick-carousel/slick/slick-theme.css";
```

Note: Be aware slick-carousel has a peer-dependancy on jQuery which you, or your colleagues may not like to see in your console output, so you can always grab the CSS from there and convert it into any CSS in JS solution that you might be using.

## React Transition Group
[React Transition Group](https://reactcommunity.org/react-transition-group/) exposes simple components useful for defining entering and exiting transitions. React Transition Group is not an animation library like React-Motion, it does not animate styles by itself. Instead, it exposes transition stages, manages classes and group elements and manipulates the DOM in useful ways, making the implementation of actual visual transitions much easier.

```
npm install react-transition-group --save
```

## React-tilt
```
npm i --save react-tilt
```


# Installing Other Dependencies
## React Stripe Checkout
[Stripe's Checkout](https://www.npmjs.com/package/react-stripe-checkout) makes it almost too easy to take people's money. This should make it even easier if you're building a react application.
```
npm install --save react-stripe-checkout
```

# To run a client in an alternate port
Update the `package.json` file
```
  "scripts": {
    "start": "PORT=3003 react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
```

## JSON Server
#### Installing the JSON server
```
npm install -g json-server
```

#### To start the JSON server on an alternate port
```
$ json-server --watch db.json --port 3004
```

# Firebase
* [Firebase Console](https://console.firebase.google.com/u/0/)
* [Add Firebase to your JavaScript project](https://firebase.google.com/docs/web/setup)

# Hiding API Key
* [How to Hide Your API Keys](https://www.youtube.com/watch?v=NpWWOS-tC5s)