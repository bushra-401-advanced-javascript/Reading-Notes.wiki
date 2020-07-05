# React Hooks

- Hooks were added to React in version 16.8
- Hooks are special JS functions that _hook into_ React features
- Hooks are used to easily create and manage state in _functional_ components
- rules on using Hooks:
  - Hooks must be named with a `use` prefix
  - Hooks must be called only at the top-level (not inside loops, conditions, or nested functions)
  - Hooks are only called from React function components or a custom Hook (not from regular JavaScript functions)

## Some Built In Hooks

### `useState()`

- returns a `stateVariable` and `setterFunction` to manage state in a functional component

### `useEffect()`

- adds the ability to perform side effects from a function component

### Hooks API for more built in Hooks: [Hooks API](https://reactjs.org/docs/hooks-overview.html)

## Custom Hooks

- to reuse some stateful logic between components, there were traditionally two popular solutions: 
  - `higher-order components`
  - `render props`
- Custom Hooks is a new solution that doesn't add more components to your tree