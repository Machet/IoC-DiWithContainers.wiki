#### Task 3 - Displaying all screens
There is two more screens that display data to user: Notification and Audit. Its tedious to register repositories every time when screen is added to application. We can create convention to register all repositories at once

##### What to do?
* Create convention to find and register all types ending with Repository from DataAccess assembly

##### Is it done?
* Notification and Audit screens are displayed correctly
* There is no exception on those screens (there might be exceptions on other actions)

##### What I will learn?
* How to do convention based registrations

##### Desired object graph
![Task 3 object graph](https://github.com/Machet/IoC-DiWithContainers/blob/master/IoCCinema/object%20graphs/task3.png)