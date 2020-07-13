# Combined Reducers

- the idea of combined reducres is pulling in more than one reducer from source and creating a keyed object from them
- the point of combining reducers is to obey the Single Responsibility Principle => each reducer has 1 part of state to manage

## Actions in Combined Reducers

- each reducer has its own actions and _creators_
- reducers actions can cross over and more than one action can respond at the same time

## Benefits of Combined Reducers

- use it at all levels of your reducer structure, not just to create the root reducer
- enforces several rules to help users avoid common errors

## Shape

- createStore function can take preloadedState as its second argument
- combineReducers takes an object full of slice reducer functions
- combineReducers creates a function that outputs a corresponding state object with the same keys
- if no preloaded state is provided to createStore, the naming of the keys in the input slice reducer object will define the naming of the keys in the output state object