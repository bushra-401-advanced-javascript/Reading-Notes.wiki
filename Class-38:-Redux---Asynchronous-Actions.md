 # Asynchronous Actions

## Connecting to a remote API

- Redux actions can be used to connect to a remote API via a middleware called _**Thunk Middleware**_

- when dealing with remote APIs, we need our actions to do some asynchronous action before we dispatch it to the reducer, and that's where we use the thunk middleware

## Redux Thunk middleware

- **Thunk:** in general, a thunk is a type of function that wraps an expression to delay its evaluation

- **Thunk Middleware:**
  - allows writing action creators that return a function instead of an action
  - used to delay the dispatch of an action, or to dispatch only if a certain condition is met
  - the inner function receives the store methods dispatch and getState as parameters
  - any return value from the inner function will be available as the return value of dispatch itself

## Using Redux Thunk in Asynchronous Redux Actions 

- Redux Thunk is most commonly used for communicating asynchronously with an external API to retrieve or save data
 => makes it easy to dispatch actions that follow the lifecycle of a request to an external API

## React Suspense

- a recent React feature
- aims to help with handling async operations respectively in regard to CPU power and data fetching
- allows you to defer rendering part of your application tree until some condition is met (for example, data from an endpoint or a resource is loaded)