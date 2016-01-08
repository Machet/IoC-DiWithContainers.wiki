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

### Registering by Convention

### Using Container in Factory

### Registering Open Generic Types

### Registering Open Generic Decorator