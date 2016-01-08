### Container Documentation
[http://simpleinjector.readthedocs.org/en/latest/](http://simpleinjector.readthedocs.org/en/latest/)

### Setup 
Install SimpleInjector & SimpleInjector.Integration.Web.Mvc packages from github.  

To start using your container just new it up: `new Container();`  

To integrate with ASP.NET set dependency resolver like this:  
`DependencyResolver.SetResolver(new SimpleInjectorDependencyResolver(container));`

### Basic Registration
You don't need to register specific types. They will be resolved automatically.  
To register type by its interface use one of following methods:  
`container.Register<IService, Service>();`  
`container.Register(typeof(IService), typeof(Service));`

### Setting Lifestyle
To set lifestyle for registered service just pass it as another argument to `Register` method.  
`container.Register<IService, Service>(new WebRequestLifestyle());`  
`container.Register(typeof(IService), typeof(Service), new WebRequestLifestyle());` 
 
There are three default lifestyles that might be set using static utility property:
* `Lifestyle.Transient`
* `Lifestyle.Singleton`
* `Lifestyle.Scoped`
  * It need to be configured. For example `container.Options.DefaultScopedLifestyle = new WebRequestLifestyle();`

All suported lifestyles:
* Transient `Lifestyle.Transient`
* Single `Lifestyle.Singleton`
* Scoped `new LifetimeScopeLifestyle()`
* NamedScope `.InstancePerMatchingLifetimeScope("myscope")`
* Per Request `new WebRequestLifestyle()`
* Per WebApi Request (WebApi can be hosted differently than MVC) `new WebApiRequestLifestyle()`
* Per Wcf Operation `new WcfOperationLifestyle()`
* Per Execution Context Scope (async/await) `new ExecutionContextScopeLifestyle()`
* Hybrid `Lifestyle.CreateHybrid(predicateSelector, lifestyleWhenTrue, lifestyleWhenFalse)`
* Per Graph - can be simulated using one of Scoped lifestyles
* Per Thread deliberately not supported 
* Per Session deliberately not supported 

### Registering Decorator
Registering open generic decorator is pretty straight forward. Decorators will be applied with given order. First decorator become most inner one, last decorator will be outer

### Registering by Convention

### Using Container in Factory

### Registering Open Generic Types
There is overload of `Register` method that accept list of assemblies to scan in order to find implementations of specified interface/type. If we supply open generic type then all found types will be registered against closed type.  
`container.Register(typeof(IService<>), new[] { typeof(IService<>).Assembly });`

### Registering Open Generic Decorator
Registering open generic decorator is pretty straight forward. Decorators will be applied with given order. First decorator become most inner one, last decorator will be outer
```
container.RegisterDecorator(
    typeof(IService<>),
    typeof(ServiceDecorator1<>));

container.RegisterDecorator(
    typeof(IService<>),
    typeof(ServiceDecorator2<>));
```

### Registering Collection