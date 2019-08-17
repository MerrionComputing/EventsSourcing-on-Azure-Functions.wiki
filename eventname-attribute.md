# EventName attribute

This attribute is used to mark a .NET class with the business name of the event which it represents.  This allows the event stream to hold the _business meaningful_ name of the events in it rather than the _implementation detail_ of the serialisation class.

```csharp
    /// <summary>
    /// The person who owns the account has been set 
    /// </summary>
    /// <remarks>
    /// This is used for the anti-money laundering functions and also to link 
    /// a contact with the bank account
    /// </remarks>
    [EventName("Designated Benificiary Set")]
    public class BeneficiarySet
    {
```