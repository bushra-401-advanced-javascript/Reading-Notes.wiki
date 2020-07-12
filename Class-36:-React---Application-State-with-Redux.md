# Redux
**A Predictable State Container for JS Apps**  

![redux-logo](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcRYmBJ6P3tn6EGQPaEUiVNdkrNyKahwi4oDHQ&usqp=CAU)

- **Redux is an open-source JavaScript library for managing application state**
- **Redux is most commonly used with libraries such as React or Angular for building user interfaces**

# Application State with Redux

Redux manages application state based on 3 fundamental principles:

- **State: The global state of the application is stored in an object tree within a single store**
- **Action: State is read-only**
- **Reducers: Changes are made with pure functions**

### Redux Store - The Global State Store

Redux _store_ is where the application state is being stored  

- the store identifies the reducers (strategies to alter state) and middleware that need to be made available and used globally
- it makes it easy to create universal apps
- it makes it easier to debug or inspect an application

### Read-only State

- this ensures that neither the views nor the network callbacks will ever write directly to the state
- the only way to change the state is to emit an _action_
- an action is an object that describes the transformation intended on the state

### Changing The State

- to specify how the state tree is transformed by actions, you write pure _reducers_
- reducers are just pure functions that take the previous state and an action, and return the next state
- since state is read-only, reducers return new state objects, instead of mutating the previous state
- a reducer can be splitter into smaller reducers that manage specific parts of the state tree
- since reducers are just functions, you can control the order in which they are called, pass additional data, or even make reusable reducers for common tasks (i.e. pagination)

