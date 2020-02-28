# Overview
**Redux** is a predictable state container for JavaScript apps.

## Basic Example
The whole state of your app is stored in an object tree inside a single `store`. The only way to change the state tree is to emit an `action`, an object describing what happened. To specify how the actions transform the state tree, you write pure `reducers`.

That's it!

``` jsx
import { createStore } from 'redux'

/**
 * This is a reducer, a pure function with (state, action) => state signature.
 * It describes how an action transforms the state into the next state.
 *
 * The shape of the state is up to you: it can be a primitive, an array, an object,
 * or even an Immutable.js data structure. The only important part is that you should
 * not mutate the state object, but return a new object if the state changes.
 *
 * In this example, we use a `switch` statement and strings, but you can use a helper that
 * follows a different convention (such as function maps) if it makes sense for your
 * project.
 */

function counter(state = 0, action) {
  switch (action.type) {
    case 'INCREMENT':
      return state + 1
    case 'DECREMENT':
      return state - 1
    default:
      return state
  }
}

// Create a Redux store holding the state of your app.
// Its API is { subscribe, dispatch, getState }.
let store = createStore(counter)

// You can use subscribe() to update the UI in response to state changes.
// Normally you'd use a view binding library (e.g. React Redux) rather than subscribe() directly.
// However it can also be handy to persist the current state in the localStorage.
store.subscribe(() => console.log(store.getState()))

// The only way to mutate the internal state is to dispatch an action.
// The actions can be serialized, logged or stored and later replayed.
store.dispatch({ type: 'INCREMENT' }) // 1
store.dispatch({ type: 'INCREMENT' }) // 2
store.dispatch({ type: 'DECREMENT' }) // 1
```

Instead of mutating the state directly, you specify the mutations you want to happen with plain objects called `actions`. Then you write a special function called a `reducer` to decide how every action transforms the entire application's state.


## [Core Concepts](https://redux.js.org/introduction/core-concepts)

## Three Principles
Redux can be described in three fundamental principles:

### 1. Single source of truth
The `state` of your whole application is stored in an object tree within a single `store`.

### 2. State is read-only
The only way to change the state is to emit an `action`, an object describing what happened.

### 3. Changes are made with pure functions
To specify how the state tree is transformed by `actions`, you write `pure reducers`.

# [API Reference](https://redux.js.org/api/api-reference)
## `createStore(reducer, [preloadedState], [enhancer])`
Creates a Redux store that holds the complete state tree of your app. There should only be a single store in your app.

### Arguments
**`reducer` (Function)**: _A reducing function that returns the next state tree_, given the current state tree and an action to handle.

**`[preloadedState]` (any)**: _The initial state._ You may optionally specify it to hydrate the state from the server in universal apps, or to restore a previously serialized user session. If you produced reducer with combineReducers, this must be a plain object with the same shape as the keys passed to it. Otherwise, you are free to pass anything that your reducer can understand.

**`[enhancer]` (Function)**: _The store enhancer._ You may optionally specify it to enhance the store with third-party capabilities such as `middleware`, `time travel`, `persistence`, etc. The only store enhancer that ships with Redux is `applyMiddleware()`.

### Returns
`(Store)`: An object that holds the complete state of your app. The only way to change its state is by _dispatching actions_. You may also `subscribe` to the changes to its state to update the UI.


# [React Redux](https://react-redux.js.org/)

**React Redux** is the official React binding for Redux. It lets your React components read data from a Redux store, and dispatch actions to the store to update data.

## Provider
React Redux provides `<Provider />`, which makes the Redux store available to the rest of your app:

## `connect()`
React Redux provides a `connect` function for you to connect your component to the Redux store. 

`Connect` is a **higher-order component** that lets us modify our component to have access to things related to redux.

Normally, you’ll call connect in this way:

``` jsx
import { connect } from 'react-redux'
import { increment, decrement, reset } from './actionCreators'

// const Counter = ...

const mapStateToProps = (state /*, ownProps*/) => {
  return {
    counter: state.counter
  }
}

const mapDispatchToProps = { increment, decrement, reset }

export default connect(
  mapStateToProps,
  mapDispatchToProps
)(Counter)
```

### Connect: Extracting Data with `mapStateToProps`
As the first argument passed in to connect, `mapStateToProps` is used for selecting the part of the data from the store that the connected component needs. It’s frequently referred to as just `mapState` for short.

* It is called every time the store state changes.
* It receives the entire store state, and should return an object of data this component needs.

### Connect: Dispatching Actions with `mapDispatchToProps`
As the second argument passed in to `connect`, `mapDispatchToProps` is used for dispatching actions to the store.

`dispatch` is a function of the Redux store. You call `store.dispatch` to dispatch an action. This is the only way to trigger a state change.

With React Redux, your components never access the store directly - `connect` does it for you. React Redux gives you two ways to let components dispatch actions:

* By default, a connected component receives `props.dispatch` and can dispatch actions itself.
* `connect` can accept an argument called `mapDispatchToProps`, which lets you create functions that dispatch when called, and pass those functions as props to your component.