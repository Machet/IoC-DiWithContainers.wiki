#### Task 4 - Ability to perform all commands
Last thing to have working application is to handle seat reservation. This task is performed by `ReservationController` and `ReserveSeatCommandHandler`. There is possibility to win free ticket during seat reservation. There are three user types Gold, Silver and Regular and each of them have different chance to win free ticket. This feature is realized by `FreeTicketLotery` and WinChanceCalculators. To provide proper calculator for application you need to write custom implementation of `IWinChanceCalculatorFactory`

Simmilary to repositories there should be convention for registering all command handlers at once. Create convention for that.

##### What to do?
* Register `ReservationController` and its dependencies (check graph below)
* Write custom implementation of `IWinChanceCalculatorFactory`. It should use container (just for training purposes). So it should be placed in compositon root.
* Factory should select proper (Gold, Silver, Regular) WinChanceCalculator for given UserType.
* Convention that find and register all types that inherit from ICommandHandler<T> in Business assembly should be created

##### Is it done?
* You can reserve seat for choosen seanse. 
* Data is saved -> seat is reserved and grayed out. If not then make sure that `TransactionalCommandHandler` is applied for `ReserveSeatCommandHandler`.
* There is no exceptions in application. 
* Proper convention has been created.

##### What I will learn?
* How to register open generic types
* How to write container based factory

##### Desired object graph
![Task 4 object graph](https://github.com/Machet/IoC-DiWithContainers/blob/master/IoCCinema/object%20graphs/task4.png)