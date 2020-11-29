## Paths to Redux State
- Paths for a slice and parts of slices are defined in the related selector
- React components must get state values via selectors and set values via slice actions
- Slice actions use paths imported from selectors to set state values for both mutative and non-mutative state changes


## Paths are in Selectors
The paths to values in state are stored in the selector of each state slice as an array of appWords from `appWords.js`.

For example: the path to `rules.ruleEdit.actions` is in `ruleSelectors.js` as
```js
export const rulePaths = {
  ...
  ruleEditActions: [wdRules, wdRuleEdit, wdActions],
  ...
}

```



## Shape of Redux State


```js
state = {
  tx: {
    activeId: string,
    items: array,
    fetch: {
      status: string,
      error: '?'
    }
  },
  rules: {
    items: array,
    create: {
      status: string,
      error: '?'
    },
    fetch: {
      status: string,
      error: '?'
    },
    update: {
      status: string,
      error: '?'
    },
    ruleEdit: {
      _id: string,
      isDirty: boolean,
      isTmpRule: boolean,
      criteria: array,
      actions: array,
      renameActions ? 
      categorizeAction ?
    }
  },
  criteriaResults: {
    items: array,
    fetch: {
      status: string,
      error: '?'
    },
  },
  txTbl: {
    radioHasRule: {
      value
    },
    radioCategorized: {
      value,
      disabled,
    }
    filters: {
      acctId: string
      category1: string,
      category2: string,
      date: string,
      description: string,
      type: string
    }
  }
}
```