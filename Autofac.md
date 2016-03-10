### Autofac Documentation
[http://autofac.readthedocs.org/en/latest/index.html](http://autofac.readthedocs.org/en/latest/index.html)

### Setup 
Install Autofac & Autofac.MVC5 packages from github.

To configure your container use `ContainerBuilder`. Invoke `Build` method to build container. 

To integrate with ASP.NET set dependency resolver like this:  
`DependencyResolver.SetResolver(new AutofacDependencyResolver(container));`

### Basic Registration
To register service with it's type use one of following methods:  
`builder.RegisterType<Service>()`   
`builder.RegisterType(typeof(Service))`

To register service with it's interface:  
`builder.RegisterType<Service>().As<IService>()`  
`builder.RegisterType<Service>().As(typeof(IService))`

### Setting Lifestyle
After registering component it is possible to set lifestyle for component:
* Transient `.InstancePerDependency()`
* Single `.SingleInstance()`
* Scoped `.InstancePerLifetimeScope()`
* NamedScope `.InstancePerMatchingLifetimeScope("myscope")`
* PerRequest `.InstancePerRequest()`
* Instance per owned service (Autofac specific) `.InstancePerOwned<MessageHandler>()`
* PerThread can be achieved by using child lifetime `.BeginLifetimeScope()`

### Registering Decorator
To register decorator you need to name inner service and then use this name as `fromKey` argument in `.RegisterDecorator()` you can also use `toKey` argument to specify name for decorated service. Example:  
```
builder.RegisterType<Service>()  
    .Named<IService>("service");

builder.RegisterDecorator<IService>(
    (container, inner) => new ServiceDecorator1(inner),
    fromKey: "service", toKey: "serviceDecorator1");

builder.RegisterDecorator<IService>(
    (container, inner) => new ServiceDecorator2(inner),
    fromKey: "serviceDecorator1");
```
### Registering by Convention
Autofac provide few utility methods to ease convention configuration  

1. Finding assemblies 
  * `.RegisterAssemblyTypes(assembly)`
2. Filtering types
  * `.Where((Type t) => `
    * `t.IsClosedTypeOf(typeof(IGenericType<>))`
    * `t.IsAssignableTo<IService>()`
    * `t.IsInNamespace("string")`
    * `t.IsInNamespaceOf<AnotherService>()`
    * `t.Name.EndsWith("someString")`
  * `.Except<TypeToExclude>()`
3. Registering types
  * `.As(lambdaToSelectInterface)`
  * `.AsImplementedInterfaces()`
  * `.AsClosedTypesOf(typeof(GenericType<>))`
  * `.AsSelf()`

See examples in [documentation](http://autofac.readthedocs.org/en/latest/register/scanning.html)

##### Notice
To assign name during registering by convention you need to use `As` method and `KeyedService`. It's very hard to discover.
```
    .As(t => new KeyedService("name", interfaceSelection(t));
```

### Using Container in Factory
If you need resolve an instance during runtime its fine to inject `ILifetimeScope `or `IComponentContext `to factory (within composition root!). Do not inject `IContainer `as it might cause memory leaks. Those types should be already registered for you by autofac.  

If you need to find components by key then you can use Autofac [keyed service lookup](http://autofac.readthedocs.org/en/latest/resolve/relationships.html#keyed-service-lookup-iindex-x-b). Check also other relationships.

### Registering Open Generic Types
To register open generic type use `RegisterGeneric` method
```
builder.RegisterGeneric(typeof(GenericService<>))
       .As(typeof(IGenericService<>))
```
### Registering Open Generic Decorator
It' simmilar to registering regular decorator - use `RegisterGenericDecorator' method - we also need to name inner registration.
```
builder.RegisterGeneric(typeof(GenericService<>))
    .Named("innerService", typeof(IGenericService<>));

builder.RegisterGenericDecorator(
    typeof(GenericServiceDecorator<>),
    typeof(IGenericService<>),
    fromKey: "innerService");
```