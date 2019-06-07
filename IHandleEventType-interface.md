# IHandleEventType interface

This interface tells a projection (derived from the [[ProjectionBase class]]) that the particular event type passed in should be handled (processed) by that projection when it encounters it while reading from the [[event stream]].

You can implement this interface multiple times in a projection class - once for each type of event to handle.  

```csharp
    public class Balance
        : ProjectionBase,
        IHandleEventType<MoneyDeposited>,
        IHandleEventType<MoneyWithdrawn >
```

and for each of these a `HandleEventInstance` method will be required.

```csharp
public void HandleEventInstance(MoneyDeposited eventInstance)
 {
     if (null != eventInstance )
     {
         currentBalance += eventInstance.AmountDeposited;
     }
 }
```