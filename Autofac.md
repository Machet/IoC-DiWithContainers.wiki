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

### Registering by Convention

### Using Container in Factory

### Registering Open Generic Types

### Registering Open Generic Decorator