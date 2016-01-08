### Container Documentation
[https://github.com/ninject/Ninject/wiki/Getting-Started](https://github.com/ninject/Ninject/wiki/Getting-Started)

### Setup 
Install Ninject & Ninject.MVC5 packages from github. Also Ninject.Extensions.Conventions might be useful.  
Those packages should bootstrap MVC integration automatically. You should find `NinjectWebCommon` file in In `App_Start` folder. In this file locate method `RegisterServices`, in this place you may put your registrations. In real project it might be useful to refactor this a little.

### Basic Registration
To register service with it's type use one of following methods:  
```
kernel.Bind<Service>().ToSelf()
kernel.Bind(typeof(Service)).ToSelf()
```
To register service with it's interface:
```
kernel.Bind<IService>().To<Service>()
kernel.Bind(typeof(IService)).To(typeof(Service))
```
### Setting Lifestyle
After registering component it is possible to set lifestyle for component:
* Transient `.InTransientScope()`
* Single `.InSingletonScope()`
* Scoped probably can be simulated using custom scope: `.InScope()`
* PerRequest `.InRequestScope()`
* PerThread `.InThreadScope()`
* PerGraph `.InNamedScope()`

### Registering Decorator
After registering component there is possibility to specify that it should be used only for specific class by using method `.WhenInjectedInto()`. We can use this behaviour to register decorators.
```
kernel.Bind<IService>().To<Service>().WhenInjectedInto<ServiceDecorator1>();
kernel.Bind<IService>().To<ServiceDecorator1>().WhenInjectedInto<ServiceDecorator2>();
kernel.Bind<IService>().To<ServiceDecorator2>();
```
It's a little counter intuitive. Ninject asked for IService will see three registrations but for now first two have some conditions and those are not satisfied so those will be not selected and Ninject will select third one. Then ServiceDecorator2 will request for IService implementation also and the second registration will kick off as condition is now satisfied. And lastly ServiceDecorator1 will request for IService and regular Service will be provided.

### Registering by Convention
It is required to use Ninject.Extensions.Conventions in order to use conventions.  
See [library documentation](https://github.com/ninject/Ninject.Extensions.Conventions/wiki) for full api documentation.

1. Finding assemblies - See 'Projecting Assemblies' Page
2. Filtering types - See 'Projecting Components' Page
3. Registering types - See 'Projecting Services To Bind' Page  

Examples:
```
kernel.Bind(x => x.FromAssemblyContaining<SpecificType>()
    .SelectAllClasses()
    .EndingWith("SomeName")
    .BindSingleInterface()
    .Configure(r => r.InTransientScope()));

kernel.Bind(x => x.From(assembly)
    .SelectAllClasses()
    .InheritedFrom(typeof(IMayBeGeneric<>))
    .BindSingleInterface()
    .Configure((r, type) => additionalConfiguration)));
```

### Using Container in Factory
You may inject `IKernel` into factory. Additional registration is not required.

### Registering Open Generic Types
Just like regular services
`kernel.Bind(typeof(IGenericService<>)).To(typeof(GenericService<>))`

### Registering Open Generic Decorator
It can be done using the same method as with regular decorator.
`.WhenInjectedInto(typeof(GenericDecorator<>))`