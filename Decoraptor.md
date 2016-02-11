# Regular

``` C#
public class ServiceDecoraptor : IService
{
    private readonly IFactory<Service> factory;
 
    public ServiceDecoraptor (IFactory<Service> factory)
    {
        this.factory = factory;
    }
 
    public void Operation1()
    {
        this.factory.Create().Operation1();
    }
 
    public void Operation2(XXX xxx)
    {
        this.factory.Create().Operation2(xxx);
    }
}
```

# Disposable

``` C#
public class ServiceDecoraptor : IService
{
    private readonly ServiceDependency dependency;
 
    public ServiceDecoraptor (ServiceDependency dependency)
    {
        this.dependency = dependency;
    }
 
    public void Operation1()
    {
        using(var service = new DisposableService(this.dependency))
        {
            service.Operation1();
        }
    }
}
```