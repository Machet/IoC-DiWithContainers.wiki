### Container Documentation
[https://github.com/castleproject/Windsor/blob/master/docs/README.md](https://github.com/castleproject/Windsor/blob/master/docs/README.md)

### Setup 
Install Castle.Windsor package from github. 
You can instantiate 'WindsorContainer' on application start and then configure it. Don't forget to dispose it on application end.

To integrate with ASP.MVC you need to provide custom ControllerFactory and provide it to the framework.
```
    public class WindsorControllerFactory : DefaultControllerFactory
    {
        private readonly IWindsorContainer _container;

        public WindsorControllerFactory(IWindsorContainer container)
        {
            _container = container;
        }

        public override IController CreateController(RequestContext requestContext, string controllerName)
        {
            Type controllerType = GetControllerType(requestContext, controllerName);
            return (IController)_container.Resolve(controllerType);
        }

        public override void ReleaseController(IController controller)
        {
            _container.Release(controller);
        }
    }

// setup
ControllerBuilder.Current.SetControllerFactory(new WindsorControllerFactory(container));
```

### Basic Registration
To register service with it's type use one of following methods:
```
container.Register(Component.For<Service>())
container.Register(Component.For(typeof(Service)))
```
To register service for it's interface:
```
container.Register(Component.For<IService>().ImplementedBy<Service>())
container.Register(Component.For(typeof(IService)).ImplementedBy(typeof(Service)))
```

### Setting Lifestyle
To set lifestyle for registered service just configure it on Component.  
`container.Register(Component.For<IService>().ImplementedBy<Service>()).LifestyleSingleton()`  

Common lifestyles:
* Transient `.LifestyleTransient()`
* Single `.LifestyleSingleton()`
* Scoped `.LifestyleScoped()`
* Per Request `.LifestylePerWebRequest()`
* Per Graph `.LifestyleBoundTo<GraphRoot>()` & `.LifestyleBoundToNearest<GraphSubComponent>()`
* Per Thread `.LifestylePerThread()`
* Pooled `.LifestylePooled()`

### Registering Decorator

### Registering by Convention
Check out [documentation](https://github.com/castleproject/Windsor/blob/master/docs/registering-components-by-conventions.md) for more details.

1. Finding assemblies 
  * `Classes.` - selects all non-abstract classes. Use this by default.
  * `Types.` - selects all classes, interfaces, structs, delegates, and enums
  * Then use one of `.FromXXX` methods 
2. Filtering types (do not chain those methods see documentation first!)
  * `.BasedOn<IService>()` - implementing base type or interface
  * `.InNamespace("namespace")` - all types from given namespace
  * `.Where(predicate)` - filter by custom predicate
  * `.Pick()` - all types from assembly
3. Registering types
  * `.WithService.Self()` - it's default if you not specify any - binds types to itself. So Resolve Service instead IService
  * `.WithService.Base()` - selects base type: can be used register closed version of open generic type
  * `.WithService.DefaultInterfaces()` - registers type against simmilarry named interface IProductRepo/ProductRepo
  * `.WithService.AllInterfaces()` - registers all interfaces for given type
  * `.WithService.FromInterface()` - registers against last interface in inheritance chain
  * `.WithService.Select(ServiceSelector)` - allows to manually select types to register

### Using Container in Factory
You may inject `IKernel` to any class, there is no need for additional configuration.

### Registering Open Generic Types
Use the same method as with regular types but supply open generic parameter.
```
container.Register(
    Component.For(typeof(IGenericService<>))
        .ImplementedBy(typeof(GenericService<>)))
```
### Registering Open Generic Decorator

### Registering Collection