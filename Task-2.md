#### Task 2 - Ability to login
When you choose seanse then application forces you to login. There is also option to logout in top-right corner. This is handled by `LoginController `and proper `CommandHandler`. Saving changes is performed by `TransactionalCommandHandler` so make sure that it is applied as decorator.

##### What to do?
* Register `LoginController `and its dependencies (check graph below)
* Make sure that you apply `TransactionalCommandHandler` as decorator for `LoginCommandHandler` (check graph below)

##### Is it done?
* You are able to login and logout
* No exception occurs during login and logout (there might be exceptions on other actions). If exception is thrown during login operation then make sure that `TransactionalCommandHandler` is applied properly

##### What I will learn?
* How to register decorator

##### Desired object graph
![Task 1 object graph](https://github.com/Machet/IoC-DiWithContainers/blob/master/IoCCinema/object%20graphs/task2.png)