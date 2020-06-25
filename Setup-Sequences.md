# Setup Sequences

There are situations where you might want to call a _mock_ several times with the same parameters and get different returns or responses. This is where sequences come in.

When you define your setup for a mock, you can chain returns and/or throws to the response, and each time the mocked action is called with the matching parameters, the next response in the chain is returned, For example:

```
[Fact]
public void SetupReturnsTrueThenFalseOnlySubsequentCalls()
{
    MockFor<IAccountService>().SetupGet(s => s.HasAccounts).Returns(true).Returns(false);

    Assert.True(Subject.HasAccounts());
    Assert.False(Subject.HasAccounts());
}

[Fact]
public void SetupThrowsExceptionOnSecondCall()
{
    MockFor<IAccountService>().SetupGet(s => s.HasAccounts).Returns(true).Throws(new Exception());

    Assert.True(Subject.HasAccounts());
    Assert.Throws<Exception>(() => Subject.HasAccounts());
}
```

The above shows a couple of examples. The first one shows that if the _HasAccounts_ property is called twice, the first time it will return _true_ and the second time it will return _false_. 

In the second example, you can see that it will throw an exception a second time.

**Note** that these responses are cyclic meaning that if you were to call the _HasAccounts_ above a third time, you would get the first response.