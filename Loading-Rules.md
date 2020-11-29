`Transaction/TableBody._rowClick` will set `state.transactions.activeTransactionId`

`Rule` uses selector `selectActiveTransaction` to get the clicked-on transaction.

`Rule`

```js
const activeTransaction = useSelector(selectActiveTransaction)

// `ruleIds` can be undefined || length === 0 || length = 1 or more
const { ruleIds } = activeTransaction

useEffect(() => {
  if isNilOrEmpty(ruleIds) // covers undefined && []
    dispatch(ruleTmpNew)
  if ruleIds.length === 1
    ruleEditSet(ruleIds[0])
  if ruleIds.length > 1
    // showRuleIds for manual cleanup below
})

if ruleIds > 1 {
  return <ShowRuleIds ruleIds={ruleIds} />
}
```

Get `ruleIds[]` from


It may be safe (TBD) to assumed that a rules criteria always has a criterion for `field: transactionFields.description`.
```js
{
    _id: 'id'
    field: transactionFields.description.name,
    operation: operatorFields.equals.name,
    value: origDescription,
}
```

A tmp rule will have `value:` set to `origDescription`
An existing rule will have `value:` set to `description`
If a criteria without a description does exist, it must (and will with the current code base) load without issue.

Loading takes place in `Rule.js`.

`Rule.js`
```js
if (isTmpRule)
    loadTmpRule
else
    loadExistingRule
```

`loadTmpRule()`
```js
    origDescription = getOrigDescriptionFromTransaction
    tmpRule = ruleTmpMake(ruleTmpMakeId(), origDescription)
    dispatch(ruleEditSet(tmpRule))
```

`loadExistingRule()`
```js
    // description = getDescriptionFromTransaction
    dispatch(ruleEditSet(tmpRule))

    { $or: [ {_id: ObjectId('5e7bdf2d626fca2c6764fb18')}, {_id: ObjectId('5e92692ffe9c6b3c71ff3685')} ] }
```
