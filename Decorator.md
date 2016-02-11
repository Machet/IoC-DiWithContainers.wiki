# For Transactions
```C#
    public class TransactionalCommandHandler<T> : ICommandHandler<T> where T : ICommand
    {
        private ICommandHandler<T> _innerHandler;
        private CinemaContext _context;

        public TransactionalCommandHandler(ICommandHandler<T> handler, Context context)
        {
            _context = context;
            _innerHandler = handler;
        }

        public void Handle(T command)
        {
            _innerHandler.Handle(command);
            _context.SaveChanges();
        }
    }
```
# For audit
```C#
    public class AuditingCommandHandler<T> : ICommandHandler<T> where T : ICommand
    {
        private readonly AuditLogger _logger;
        private readonly ICommandHandler<T> _innerHandler;

        public AuditingCommandHandler(ICommandHandler<T> innerHandler, AuditLogger logger)
        {
            _innerHandler = innerHandler;
            _logger = logger;
        }

        public void Handle(T command)
        {
            string serializedEvent = JsonConvert.SerializeObject(command);
            _logger.LogAction("User performing " + typeof(T).Name + Environment.NewLine + serializedEvent);
            _innerHandler.Handle(command);
            _logger.LogAction("User performed " + typeof(T).Name + Environment.NewLine + serializedEvent);
        }
    }
```

# Other
* Permissions
* Creating logs
* Retrying till 3 times