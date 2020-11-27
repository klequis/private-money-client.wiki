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
const state = {
  transactions: {
    activeTransactionId: string, // mongodb _id
    criteriaResult: array, // of transaction objects
    error: any, // fetch error message
    items: array, // of all transactions
    transactionsFetchStatus: string
  },
  rules: {
    items: array, // of rule objects
    rulesFetchStatus: string,
    ruleCreateStatus: string,
    ruleUpdateStatus: string,
    error: string, // fetch error message
    ruleEdit: {
      _id: string, // mongodb _id
      isDirty: boolean,
      isTmpRule: boolean,
      criteria: [
        {
          _id: string, // mongodb _id,
          field: string,
          operation: string,
          value: string || number,
          action: boolean
        }
      ],
      actions: [
        // called 'renameAction'
        {
          _id: string, // mongodb _id,
          actionsType: 'replaceAll',
          field: "description",
          replaceWithValue: string || number,
        },
        // called 'categorizeAction'
        {
          _id: string, // mongodb _id,
          actionType: 'categorize',
          category1: string,
          category2: string
        }
      ]
    }
  },
  criteriaResults: {
    items: array, // of transaction objects
    criteriaResultsFetchStatus: string,
    error: string // fetch error message
  },
  transactionsUi: {
    options: {
      ruleRadio: {
        value: 'all' || 'hasRule' || 'doesNotHaveRule'
      },
      categorizeRadio: {
        value: 'both' || 'categorized' || 'uncategorized',
        disabled: boolean
      }
    },
    filters: {
      acctId: string,
      amount: number,
      category1: string,
      category2: string,
      date: string, // a string date,
      description: string,
      type: string
    }
  }
}
```