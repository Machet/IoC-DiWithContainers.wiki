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
* Scoped `new ThreadScopedLifestyle()` - its bound to single thread and cannot be passed to different using async.
* Per Request `new WebRequestLifestyle()`
* Per WebApi Request (WebApi can be hosted differently than MVC) `new AsyncScopedLifestyle()`
* Per Wcf Operation `new WcfOperationLifestyle()`
* Per Execution Context Scope (async/await) `new AsyncScopedLifestyle()`
* Hybrid `Lifestyle.CreateHybrid(predicateSelector, lifestyleWhenTrue, lifestyleWhenFalse)`
* Per Graph - can be simulated using one of Scoped lifestyles
* Per Thread deliberately not supported 
* Per Session deliberately not supported 

### Registering Decorator
Registering open decorator is pretty straight forward. Decorators will be applied with given order. First decorator become most inner one, last decorator will be outer.  
`container.RegisterDecorator<IService, ServiceDecoratorInner>`  
`container.RegisterDecorator<IService, ServiceDecoratorMiddle>`  
`container.RegisterDecorator<IService, ServiceDecoratorOuter>`  

### Registering by Convention
Simple Injector doesn't include any sophisticated api to register types. Authors claim that 
> custom LINQ queries is easier to write, more understandable, and can often prove to be more flexible than using a predefined and restrictive API

Types need to be filtered and selected using LINQ and Reflection and then registered using one of standard `Register` methods. If there is need find types implementing specific type/interface/generic type then `GetTypesToRegister` method can be used.

```
foreach (var type in typeof(SomeType).Assembly.GetExportedTypes()
    .Where(t => t.Name.Contains("Service")))
    {
        container.Register(type.GetInterfaces().Single(), type, Lifestyle.Transient);
    }
```

### Using Container in Factory
You may inject `Container` to any class, there is no need for additional configuration.

### Registering Open Generic Types
There is overload of `Register` method that accept list of assemblies to scan in order to find implementations of specified interface/type. If we supply open generic type then all found types will be registered against closed type.  
`container.Register(typeof(IService<>), new[] { typeof(IService<>).Assembly });`

### Registering Open Generic Decorator
Registering open generic decorator is done in the same way as registering regular decorators. Decorators will be applied with given order. 
```
container.RegisterDecorator(
    typeof(IService<>),
    typeof(ServiceDecoratorInner<>));

container.RegisterDecorator(
    typeof(IService<>),
    typeof(ServiceDecoratorOuter<>));
```

### Registering Collection
In Simple Injector multiple registrations are forbidden. Special method (`RegisterCollection`) must be used to register multiple types in order to resolve those as collection. Multiple overloads are supported, services may be registered by search for implemented interface or explicitly.
```
container.RegisterCollection(typeof(IService), new[] { assembly1, assembly2 });
```