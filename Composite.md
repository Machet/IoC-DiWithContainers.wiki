# Problem
In this case service don't care how many notifications there is it just want to send notification somewhere
```C#
    public class Service : IService
    {        
        private List<INotifier> _notifiers;
        ...

        public Service(List<INotifier> notifiers, ...)
        {
            _notifiers = notifiers;
        }

        public void BusinessMethod()
        {
            DoSomething();
            foreach(var notifier in _notifiers)
            {
                _notifier.SendNotification("It's done");
            }
        }
    }
```
# Solution
Composite notifier
```C#
    public class CompositeNotifier : INotifier
    {        
        private List<INotifier> _notifiers;
        ...

        public Service(List<INotifier> notifiers, ...)
        {
            _notifiers = notifiers;
        }

        public void SendNotification(string text)
        {            
            foreach(var notifier in _notifiers)
            {
                _notifier.SendNotification(text);
            }
        }
    }
```

Corrected service
```C#
    public class Service : IService
    {        
        private INotifier _notifier;
        ...

        public Service(INotifier notifier, ...)
        {
            _notifier = notifier;
        }

        public void BusinessMethod()
        {
            DoSomething();
            _notifier.SendNotification("It's done");            
        }
    }
```
