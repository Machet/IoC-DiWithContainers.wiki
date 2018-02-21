### Example
#### As static class:
```c#
public Client 
{
    public Client() {    }

    public void DoSomething(int argument)
    {
        var locator = new Locator();
        var service1 = locator.Resolve<IService1>();
        if (service1.DoSomething1(argument))
        {
            var service2 = locator.Resolve<IService2>();
            service2.DoSomething2(argument);
        }
    }
}
```

#### With Interface
```c#
public Client 
{
    private readonly IServiceLocator _locator;

    public Client(IServiceLocator locator)
    {    
        _locator = locator
    }

    public void DoSomething(int argument)
    {
        var service1 = _locator.Resolve<IService1>();
        if (service1.DoSomething1(argument))
        {
            var service2 = _locator.Resolve<IService2>();
            service2.DoSomething2(argument);
        }
    }
}
```