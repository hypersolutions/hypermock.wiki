## TestBase classes

Before version 2, there was a _TestBase_ class built into the _HyperMock_ library that provided automated creation of the subject class under test and its dependencies.

From version 2, this class is **no longer** provided. It originally only worked for MS test and as the library only targeted Universal apps, this was not a problem.

Now that the _HyperMock_ library targets both Windows and Universal platforms, this no longer makes sense as, depending on the unit testing framework being used, this would require subtle changes.

Instead the _TestBase_ is provided below for both MSTest and NUnit. This can easily be extended to other frameworks.

### MSTest Friendly TestBase


```
/// <summary>
/// Helper base class that provides automatic initialisation of mock dependencies.
/// </summary>
/// <typeparam name="TSubject">Class under test</typeparam>
public abstract class TestBase<TSubject>
{
    private readonly Dictionary<Type, Mock> _mocks = new Dictionary<Type, Mock>();

    protected TestBase()
    {
        var ctor = typeof(TSubject).GetConstructors().First();

        foreach (var ctorParam in ctor.GetParameters())
        {
            var method = typeof(Mock).GetMethod("Create", new Type[] { });
            var generic = method.MakeGenericMethod(ctorParam.ParameterType);
            var mock = (Mock)generic.Invoke(this, null);

            _mocks.Add(ctorParam.ParameterType, mock);
        }

        Subject = (TSubject)ctor.Invoke(_mocks.Values.Select(m => m.Object).ToArray());
    }

    protected TSubject Subject { get; private set; }

    protected Mock<TInterface> MockFor<TInterface>() where TInterface : class
    {
        if (_mocks.ContainsKey(typeof(TInterface)))
            return (Mock<TInterface>)_mocks[typeof(TInterface)];

        throw new InvalidOperationException("Cannot find mock for type: " + typeof(TInterface).FullName);
    }
}
```

### NUnit Friendly TestBase
```
/// <summary>
/// Helper base class that provides automatic initialisation of mock dependencies.
/// </summary>
/// <typeparam name="TSubject">Class under test</typeparam>
public abstract class TestBase<TSubject>
{
    private readonly Dictionary<Type, Mock> _mocks = new Dictionary<Type, Mock>();
        
    protected TSubject Subject { get; private set; }

    [SetUp]
    public virtual void BeforeEachTest()
    {
        _mocks.Clear();

        var ctor = typeof(TSubject).GetConstructors().First();

        foreach (var ctorParam in ctor.GetParameters())
        {
            var method = typeof(Mock).GetMethod("Create", new Type[] { });
            var generic = method.MakeGenericMethod(ctorParam.ParameterType);
            var mock = (Mock)generic.Invoke(this, null);

            _mocks.Add(ctorParam.ParameterType, mock);
        }

        Subject = (TSubject)ctor.Invoke(_mocks.Values.Select(m => m.Object).ToArray());
    }

    protected Mock<TInterface> MockFor<TInterface>() where TInterface : class
    {
        if (_mocks.ContainsKey(typeof(TInterface)))
            return (Mock<TInterface>)_mocks[typeof(TInterface)];

        throw new InvalidOperationException("Cannot find mock for type: " + typeof(TInterface).FullName);
    }
}
```