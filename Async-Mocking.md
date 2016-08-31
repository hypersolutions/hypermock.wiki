## Mocking an async function

Given the following async function:

```
Task<string> DownloadStatementsAsync(string account);
```

The following test can be written to setup the async function and handle the _Task<T>_ return:

```
[TestMethod]
public async Task DownloadStatementsAsync()
{
    var info = new AccountInfo { Number = "1234" };

    _mockService.Setup(s => s.DownloadStatementsAsync("1234")).Returns(Task.Run(() => "Statement"));

    var statement = await _controller.DownloadStatementsAsync(info);

    Assert.AreEqual("Statement", statement);
}
```