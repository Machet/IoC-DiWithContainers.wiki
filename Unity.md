### Container Documentation
[https://msdn.microsoft.com/en-us/library/dn178463%28v=pandp.30%29.aspx](https://msdn.microsoft.com/en-us/library/dn178463%28v=pandp.30%29.aspx)  
or  
[https://msdn.microsoft.com/en-us/library/dn507499%28v=pandp.30%29.aspx](https://msdn.microsoft.com/en-us/library/dn507499%28v=pandp.30%29.aspx)

### Setup 
Install Unity & Unity.Mvc packages from github. Those packages should bootstrap MVC integration automatically. You should find `UnityConfig` file in In `App_Start` folder. In this file locate method `RegisterTypes` here you might put your registrations. In real project it might be useful to refactor this a little.

### Basic Registration
Unity will resolve concrete types without any registration. However it is possible to register such type if further configuration is needed:
```
container.RegisterType<Service>()
container.RegisterType(typeof(Service))
```
To register service with it's interface:
```
container.RegisterType<IService, Service>()
container.RegisterType(typeof(IService), typeof(Service))
```

### Setting Lifestyle
During registration of component it is possible to set its lifestyle by providing LifestyleManager as another parameter in `Register` method. Managers cannot be shared, every time new manager must be created (library will throw error if you try share)
* Transient `new TransientLifetimeManager()`
* Single `new ContainerControlledLifetimeManager()`
* Scoped can be achieved using scoped child container and `new HierarchicalLifetimeManager()`
* PerRequest `new PerRequestLifetimeManager()`
* PerThread `new PerThreadLifetimeManager()`
* PerGraph `new PerResolveLifetimeManager()`
* NotControlledInstances `new ExternallyControlledLifetimeManager()`

### Registering Decorator
Unfortunately if we want to create decorators we are forced to couple registration to constructor parameters (this might be avoided by using custom [extension](http://www.beefycode.com/post/Decorator-Unity-Container-Extension.aspx) but it is outside of scope of this tutorial. There are two way to create decorators:

* Using InjectionConstructor and registration naming
```
container.RegisterType<IService, Service>("baseService);

container.RegisterType(typeof(IService), typeof(ServiceDecorator1), "decorator1",
    new InjectionConstructor(
    new ResolvedParameter(typeof(IService), "baseService"),
    new ResolvedParameter<DecoratorDependency1>()));

container.RegisterType(typeof(IService), typeof(ServiceDecorator2), 
    new InjectionConstructor(
    new ResolvedParameter(typeof(IService), "decorator1"),
    new ResolvedParameter<Decorator2Dependency1>()));
```
* Using InjectionFactory
```
Func<IUnityContainer,object> createService = container =>
    new ServiceDecorator(
        new Service(
            container.Resolve<ServiceDependency1>(), 
            container.Resolve<ServiceDependency2>()), 
        container.Resolve<DecoratorDependency1>());

container.RegisterType<IProductRepository>(new InjectionFactory(createService));
```

### Registering by Convention
To register types by convention `RegisterTypes` method should be used. It's quite complicated so please look in
[documentation](https://msdn.microsoft.com/en-us/library/dn507479%28v=pandp.30%29.aspx) for details. This method requires 5 parameters (but 2-5 are optional):  

1. Filtered collection of types on which registration should be performed. Its worth to use **All Classes** helper.
2. Registration Type selection function. It should map single type to collection of types against which it should be registered. Its run on each type from point 1. Its worth to use **WithMappings** helper.
3. Name selector function. It receive type and should return name for it's registration. You can use **WithName** helper for common cases.
4. LifetimeManager selector function. It should return LifetimeManager for given type. **WithLifetime** helper can be used.
5. InjectorMember selector function. It can be used to provide InjectionMembers for given type.

```
container.RegisterTypes(
    AllClasses.FromAssemblies(assembly)
        .Where(t => t.Name.EndsWith("Service")),
    WithMappings.FromAllInterfaces,
    (Type t) => "default",
    WithLifetime.Transient);
```

### Using Container in Factory
You can inject container to factory by requiring `IUnityContainer` in constructor. Additional registrations are not required.

### Registering Open Generic Types
Use the same method as in regular registration, just provide open generic type in typeof
`container.RegisterType(typeof(IGenericService<>), typeof(GenericService<>));`

### Registering Open Generic Decorator
It's simmilar to registering regular decorator:
* InjectionConstructor
Its easier to use just provide open generic type in typeof
* Factory
Can be used however we must create closed generic ourselves using reflection.
```
new InjectionFactory((ctr, type, str) =>
{
    var genericType = type.GenericTypeArguments[0];
    var serviceType = typeof(GenericService<>).MakeGenericType(genericType);
    var decoratorType = typeof(GenericDecorator<>).MakeGenericType(genericType);
    var serviceInstance = Activator.CreateInstance(serviceType);
    var decoratorInstance = Activator.CreateInstance(type, serviceInstance );
    return decoratorInstance;
});
```
### Registering Collection
Unity allow to register multiple instances for given component, but only one instance can be unnamed. This instance will be used by default during `Resolve`. All named instances (without unnamed!) will be returned for `ResolveAll` method
