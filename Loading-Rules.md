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

## Related
A related event for loading rules is that for tmp rules, `Actions.RenameDescription` must use `criterion.origDescription` but for existing rules it must use `description`
