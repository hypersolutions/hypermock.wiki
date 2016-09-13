## Setup of a deferred return value

There are situations where you may not know the value to be returned whilst configuring the _setup_ of a function or property.

In these situations, the _Returns_ method is overloaded to accept a _Func(Of T)_ input, where T is the return type of the function or property:

```
[TestMethod]
public void SetupReturnsDeferredValue()
{
    var canDebit = false;
    var info = new AccountInfo { Number = "12345678", DebitAmount = 100 };
    MockFor<IAccountService>().Setup(s => s.CanDebit(info.Number, info.DebitAmount)).Returns(() => canDebit);

    canDebit = true;
    Subject.Debit(info);

    MockFor<IAccountService>().Verify(s => s.Debit(info.Number, info.DebitAmount), Occurred.Once());
}
```

From the above you can see that the _mock_ of _CanDebit_ is configured to accept an anonymous function and, later the _canDebit_ variable is set to _true_.

The evaluation of the return function occurs at the point of which a matching setup is found and invoked, allowing control of the return value _before_ the call is to be made.