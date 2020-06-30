# Forms and Inputs

- form elements maintain internal state
- each input has an `onChange` event that we can handle and use to update our form containers state each time the user interacts with an input

# State

- state object => stores property values for the component
- each time the state object changes, the component re-renders

# Props

- prop is a JS expression wrapped with `{ }`
- `prop` is a keyword in React
- React props are arguments or parameters that are passed to a child component from a parent component
- props can be data or functions

# One Way Data flow

- props data is read-only => data coming from the parent should not be changed by child components
- states can only be passed down the component tree (one way)


![One-Way-Data-flow](https://image.slidesharecdn.com/2015-150409045423-conversion-gate01/95/react-tech-salon-11-638.jpg?cb=1428560032)