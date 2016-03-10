#### Task 5 - Auditing
There is request to create audit logs in order to check which operations are the most used within application and to have trial of all operations made by users. `AuditingCommandHandler` decorator for CommandHandlers has been created to support that feature.

##### What to do?
* Register `AuditingCommandHandler` as decorator for all commands. Please notice that it should be wrapped by `TransactionalCommandHandler` to function properly. Check graph below for reference.

##### Is it done?
* You are able to see audit logs when you perform Login and Reserve operations.

##### Desired object graph
![Task 5 object graph](https://github.com/Machet/IoC-DiWithContainers/blob/master/IoCCinema/object%20graphs/task5.png)


***


#### Bonus task - Auditing like a pro
There is problem during login command. User password is stored within audit log and it is huge security risk to have it there, we should not store that information. In order to achieve that new and specialized `AuditingLoginCommandHandler` has been created. It is responsible to properly audit login command.

##### What to do?
* Register 'AuditingLoginCommandHandler' as decorator for login command. `AuditingCommandHandler` should be used for all other commands

##### Is it done?
* You are able to see new audit logs when you perform Login and Reserve operations.
* There is no password stored in audit for Login operation.

##### Desired object graph
![Task 5* object graph](https://github.com/Machet/IoC-DiWithContainers/blob/master/IoCCinema/object%20graphs/task5x.png)