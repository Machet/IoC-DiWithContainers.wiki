### Constructor Injection
```C#
interface IService { ... }
class Service : IService { ... }

class Client
{
    private readonly IService _service;
    
    public Client(IService service)
    {
        if(service == null)
        {
            throw new ArgumentNullExceptoin("service");  // or nameof(service)
        }

        _service = service;
     }

    ...
}
```

### Property injection
```c#
class Client
{
    private IService _service;

    public IService Service
    {
        get
        {
            if (_service == null)
            {
                // set default implementation of dependency
                service  = new Service();
            }

            return service;
        }

        set
        {
            if (value == null)
            {
                throw new ArgumentNullException("service");
            }

            _service = value;
        }
    }
    
...
}
```
### Method Injection
```c#
class Client
{
	public void Do(int xxx, IService service)
	{
		if (service == null)
		{
			throw new ArgumentNullException("service");
		}
		
        ...
	}
   ...
}
```
### Ambient Context
```c#
abstract class Service
{
	private static Service current;
	
	public static Service Current
	{
		get
		{
			if (current == null)
			{				
				current = new DefaultService();
			}

			return current;
		}

		set
		{			
			current = (value == null) ? new DefaultService() : value;
		}
	}
	
	public abstract int GetSomething { get; }   
	public abstract void DoSomething();
}

class DefaultService: Service
{
	public override int GetSomething
	{
		get { return 5; }
	}

	public override void DoSomething()
	{
		...
	}
}
```