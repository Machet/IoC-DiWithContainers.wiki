## About project ##
This is standard ASP.MVC app that simulate cinema. User is able to book seat for a seance. This project was created to exercise with using Dependency Injection (DI) with Inversion of Control (IoC) Containers. Currently application is composed using manual class wiring, choose preferred container and replace it.
##Setup
Before tearing project apart play with it a little. Check what is happening when you try to book seat for movie. For logging in you can use accounts **user1 - user9** with **password 123**. 

When you are ready delete everything from `IoCCinema.CompositionRoot` except `ContextUserProvider` class, then remove lines containing errors. You are ready to introduce chosen container - download it from nuget along with Mvc supporting library if exist.

## Help for containers
* [Autofac](https://github.com/Machet/IoC-DiWithContainers/wiki/Autofac)
* [Ninject](https://github.com/Machet/IoC-DiWithContainers/wiki/Ninject)
* [Simple Injector](https://github.com/Machet/IoC-DiWithContainers/wiki/Simple-Injector)
* [Unity](https://github.com/Machet/IoC-DiWithContainers/wiki/Unity)
* [Windsor](https://github.com/Machet/IoC-DiWithContainers/wiki/Windsor)

## Composing application
* [Task 1](https://github.com/Machet/IoC-DiWithContainers/wiki/Task-1)
* [Task 2](https://github.com/Machet/IoC-DiWithContainers/wiki/Task-2)
* [Task 3](https://github.com/Machet/IoC-DiWithContainers/wiki/Task-3)
* [Task 4](https://github.com/Machet/IoC-DiWithContainers/wiki/Task-4)
* [Task 5](https://github.com/Machet/IoC-DiWithContainers/wiki/Task-5)
* [Task 6](https://github.com/Machet/IoC-DiWithContainers/wiki/Task-6)
