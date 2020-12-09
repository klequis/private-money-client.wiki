## Words & Paths
The file `src/appWords.js` contains words that correspond to property names in state & paths that descript the path to values in state. Words are prefixed with `wd` and paths are prefixed with `path`.

## Words
A word can represent a property name in state or a value frequently used with the application.
- `const wdAcctId =	'acctId'` is used anywhere the string `acctId` is needed. It can be a property name in state or used for the name of a checkBox.

## Paths
- Paths are in `src/appWords.js` and are named with the pattern `path[DescriptiveName]` where *DescriptiveName* is descriptive of the path. For example: `pathRulesCreateStatus` is the path for state.rules.create.status.
- Paths are arrays of words from `src/appWords.js`. For example: `const pathRulesCreateStatus = [wdRules, wdCreate, wdStatus]`
- State values are retrieved using `getStateValue()` from `src/features/selectors/helpers.js`. `getStateValue()`'s signiture is `getStateValue(root, path, state)` where
  - `root` is a word such as `wdRules`
  - `path` is a path such as `pathRulesCreateStatus`
  - `state` is the current state as passed from an action or selector

```js
const rulesCreateStatus = getStateValue(txRules, pathRulesCreateStatus, state)
```


> Actions must pass `current(state)`

## Selectors
- Selectors use `getStateValue()` to retrieve parts of state

## Actions
- Actions use selectors to get state values
- TBD: Actions use `setStateValue()` to set values in state

## React Components & Everything Else
Use selectors to get state values and actions to set state values


## Shape of Redux State


```js

state = {
  criteriaResults: {
    fetch: {
      error: '?',
      status: string,
    },
    items: array,
  },
  rules: {
    create: {
      error: '?',
      status: string,
    },
    fetch: {
      error: '?',
      status: string,
    },
    items: array,
    ruleEdit: {
      _id: string,
      actions: array,
      criteria: array,
      hasActionTypeOmit: boolean,
      isDirty: boolean,
      isTmpRule: boolean,
    },
    update: {
      error: '?',
      status: string,
    }
  },
  tx: {
    activeId: string,
    fetch: {
      error: '?',
      status: string,
    },
    items: array
  },
  txTbl: {
    filters: {
      acctId: string,
      category1: string,
      category2: string,
      date: string,
      description: string,
      type: string
    },
    radioCategorized: {
      disabled: boolean,
      value: any,
    },
    radioHasRule: {
      value: any
    },
  }
}

```