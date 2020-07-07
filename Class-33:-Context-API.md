# Context API

- `Context` provides a means of passing state down the component tree through a Provider/Consumer relationship

- At as high a level as makes sense, a “provider” can make it’s state available, along with means of altering it (methods)

- Context API is a clean and easy way to share state between components without having to pass props

- Context is used to share data that can be considered “global” for a tree of React components
  i.e.: current authenticated user, theme, or preferred language

- It is often necessary to update the context from a component that is nested somewhere deeply in the component tree

- To keep context re-rendering fast, React needs to make each context consumer a separate node in the tree

## Attaching to Context

- Wrap your component with, and use a function to “get” the context object itself
- Statically declare a connection to the context provider and then use