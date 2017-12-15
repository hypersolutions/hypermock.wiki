## Strict Mocking

The default behaviour of the _Mock.Create_ class is to generate a _loose_ mock. This is defined as a mock that will return defaults for calls that do not have a setup. This is fine in most circumstances, however it can lead to false positives in certain scenarios. Typically functions that are not setup to return anything would return there default value such as false for _Booleans_ or null for _objects_. These can cause branches in your code to processed where you might not have intended.

In these situations you may wish to use the overload on the _Mock.Create_ to define the _strict_ behaviour. This means that _any_ call to a mock method, function or property **must** be satisfied by an intended mock setup. For example:

```
[TestMethod]
public void ManageDisablesAccountUsingStrictSetup()
{
    var mockService = Mock.Create<IAccountService>(MockBehavior.Strict);
    mockService.SetupSet(s => s.HasAccounts).SetValue(false);
    var controller = new AccountController(mockService.Object);

    controller.Manage(false);

    mockService.VerifySet(s => s.HasAccounts, false, Occurred.Once());
}
```

If the above did not contain the line to set the mock when the behaviour is set to strict then a _StrictMockViolationException_ would be thrown. In a _loose_ mock scenario this would not be the case and the test would pass.