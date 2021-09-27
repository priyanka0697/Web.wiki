In Class Programming (ICP):
To-do application:
Develop a basic to-do listapplication using Angular (not AngularJS)elements which are discussed and used in Use Case

Countdown Timer:
Develop a basic countdown timerapplication using Angular (not AngularJS)elements which are discussed and used in Use Case. The objective of Countdown Timer is to provide a continuously decrementingdisplay of the months, days, hours, minutes, and seconds to a user entered event.

If possible, combine both the To-do and Countdown Timer in a single application.**

Source Code:
I first installed node.js and angular as described above, then I started a new project and used the ng generator component to build a new component called "todos," which I then added to the root using the component's selector. I've integrated the two apps and created a single app, which you can find the source code for below.

We must specify the task to be finished and the time to be completed in the To-do application, as well as save the task. Then, in a list of tasks, all of these saved tasks will display. Using the chosen options, we can add or remove any number of tasks.

The user inputs a certain date in the countdown timer job, and we calculate the difference between that date and today's date using the date function of javascript, splitting the difference into days, hours, minutes, and seconds.

The html for both the application and todos is contained in the todos.html file. The css is contained in css. todos.ts is the typescrpt file that describes the application's behavior. It includes functions such as savetimer, savetodo, removetodo, toogletodocomplete, and getcountdown that are used in the program.