#### Task 1 - Displaying list of movies
First task is just to display list of all movies. This is handled by HomeController

##### What to do?
* Register HomeController and its dependencies (check graph below)
* Make sure that CinemaContext is disposed (use lifestyle to achieve this)

##### Is it done?
* Movie list is displayed correctly
* There is no exception during displaying movie list (there might be exceptions on other actions)
* Breakpoint placed in CinemaContext Dispose method is reached by application

##### What I will learn?
* How to do basic registrations
* How to manage resources by using container

##### Desired object graph
![Task 1 object graph](https://github.com/Machet/IoC-DiWithContainers/blob/master/IoCCinema/object%20graphs/task1.png)