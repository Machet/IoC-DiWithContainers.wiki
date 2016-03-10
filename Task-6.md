#### Task 6 - Notifications
There should be notifications send to user when seat has been reserved. Also we want to notify user when free ticket has been granted for them. To support this proper EventHandlers have been created. Make sure that you create custom 
`DomainEventBus` that will use those handlers.

##### What to do?
* Provide custom implementation of `DomainEventBus`. It should use container to find all IDomainEventHandler implementations for given `DomainEvent` 
* Register all IDomainEventHandler implementations from Bussiness assembly as collection.
* Register all INotificationSender implementations from Business assembly as collection.
* Register AuditOccurrenceEventHandler from DataAccess Assembly

##### Is it done?
* There is notification visible on notifications screen after reservation
* There is audit log that event has been raised.
* There is notification that free ticket is granted (use user2 it has highest chance to win)
* Ideally there should be only one notification (single row) for those two events. (it might be hard to achieve, focus on this as last task)

##### Desired object graph
![Task 6 object graph](https://github.com/Machet/IoC-DiWithContainers/blob/master/IoCCinema/object%20graphs/task6.png)

#### Bonus - Composing applications like pro
Sometimes our users don't receive emails and we are not sure if our handlers has been invoked properly or if emails has been lost somewhere else. We would like to add auditing to all EventHandlers to have trial that those have been invoked. As usual proper decorator has been created, please use `AuditingEventHandler`

##### What to do?
* Apply `AuditingEventHandler` decorator to all EventHandlers except `AuditOccurrenceEventHandler`. There is no point in auditing audit. 

##### Is it done?
* There is audit entry that says 'Event SeatAssignedToUser handled by SendNotificationWhenSeatTaken'
* There is audit entry that says 'Event FreeTicketGranted handled by SendNotificationWhenSeatTaken'
* There is no audit entry that says 'Event ... handled by AuditOccurrenceEventHandler'

##### Desired object graph
![Task 6 object graph](https://github.com/Machet/IoC-DiWithContainers/blob/master/IoCCinema/object%20graphs/task6xx.png)