### Factory implementation examples
#### Manual
```c#
public Factory : IFactory
{
    private readonly IDependency1 _dependency1
    private readonly IDependency2 _dependency2

    public Factory(IDependency1 dependency1, IDependency2 dependency2) 
    {
        _dependency1 = dependency1
        _dependency2 = dependency2
    }

    public IService CreateService(ServiceType type)
    {        
        if (type == ServiceType.Type1)
        {
            return new Service1(_dependency1);
        }

        if (type == ServiceType.Type2)
        {
            return new Service2(_dependency1, _dependency2);
        }
    }
}
```
#### Using Container with Service Naming
```c#
container.Register<IService, Service1>().Named("Service1");
container.Register<IService, Service2>().Named("Service2");

public Factory : IFactory
{
    private readonly IContainer _container

    public Factory(IContainer container) 
    {
        _container = container
    }

    public IService CreateService(ServiceType type)
    {        
        _container.ResolveByName(type.ToSring());
    }
}
```
#### Using Container with Concrete Service
```c#
public Factory : IFactory
{
    private readonly IContainer _container

    public Factory(IContainer container) 
    {
        _container = container
    }

    public IService CreateService(ServiceType type)
    {        
        if (type == ServiceType.Type1)
        {
            return _container.Resolve<Service1>();
        }

        if (type == ServiceType.Type2)
        {
            return _container.Resolve<Service2>();
        }
    }
}
```
#### Using Container with Dictionary
```c#
public Factory : IFactory
{
    private readonly IContainer _container
    private readonly Dictionary<ServiceType, Type> _typeToCreate;

    public Factory(IContainer container) 
    {
        _container = container
        _typeToCreate = new Dictionary<ServiceType, Type>()
            {
                { ServiceType.Type1, typeof(Service1) },
                { ServiceType.Type2, typeof(Service2) }
            };
    
    }

    public IService CreateService(ServiceType type)
    {        
        if (!_typeToCreate.ContainsKey(type))
        {
            throw new ArgumentException("Unknown type: " + type);
        }

        return _container.Resolve(_typeToCreate[type]);
    }
}
```
#### Using Container with Convention
```c#
public Factory : IFactory
{
    private readonly List<IService> _services
   
    public Factory(List<IService> services) 
    {
        _services = services
    }

    public IService CreateService(ServiceType type)
    {        
        foreach(service in _services)
        {
            if(service.GetType().Name.Contains(type.ToString())
            {
                return service;
            }
        }

        throw new ArgumentException("Could not find service for type: " + type);
    }
}
```
