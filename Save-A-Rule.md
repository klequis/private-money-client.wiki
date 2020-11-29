**Rule**
1. User clicks *Save*
   1. dispatch(ruleCreate || ruleEdit)
   1. dispatch(activeTransactionClear)

**App**
1. selectActiveTransactionId
1. useEffect [dispatch, status]
   1. if status === idle
      1. dispatch(transactionsFetch())
      1. dispatch(rulesFetch())
