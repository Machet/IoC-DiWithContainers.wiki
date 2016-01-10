### Different types of container registrations
#### XML
```xml
<module name="myXmlConfigurationModule">
    <bind service="MyNamespace.IService1, MyAssembly"
          to="MyNamespace.Service1, MyAssembly" />
    <bind service="MyNamespace.IService2, MyAssembly"
          to="MyNamespace.Service2, MyAssembly" />
</module>
```
#### Application Code
```c#
kernel.Bind<IService1>().To<Service1>();
kernel.Bind<IService2>().To<Service2>();
```
#### Attributes
```c#
public class Client
{
    [Inject]
    public Client(IService service)
    {
        ...
    }
}
```