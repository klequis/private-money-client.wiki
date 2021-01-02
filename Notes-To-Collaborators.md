## Redux Toolkit

Redux Toolkit offers two ways of changing state in an action

1. Mutate state: `state.someValue = 'something'`
2. Return a new state would is (we are doing this)

```js
// 1. get the current state
const currState = current(state);

// 2. make changes using immutiable methods (we are using Ramda for this)
const newState = R.mergeRight(state, { someProp: "newValue" });

// 3. return the new state
return newState;
```

Another thing about about Redux Toolkit is state past to a selector is an object as expected. state passed to an action is something called a draft. For this app, when modifying state in an action, you always need to convert the draft to an object using `current(state)`.

### Creating new state

I wrote a method to simplify creation of a new state call `createNewState(path, newValue, state)`.

- paths are defined in appWords.js. Pick the one you want to update
- newValue can be any type (number, string, object, array ...)
- state is what is passed in to an action and returned from `current(state)`

The important thing here is that `createNewState` does not change Redux state. It creates a state object that you return from an action.

### Selectors

Are used when a React component or action needs to get something from state. Not sure at the moment if you will need any new ones but let me know if you think you do.
