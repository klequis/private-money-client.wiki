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
If a criteria without a description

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

Where `loadTmpRule` origDescription 

`loadExistingRule()`

```js
    description = getDescriptionFromTransaction
    
```



