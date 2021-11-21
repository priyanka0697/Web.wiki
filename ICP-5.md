# In Class Programming (ICP):
## To-do application:
Develop a basic to-do list application using Angular (not AngularJS)elements which are discussed and used in Use Case

## Countdown Timer:
Develop a basic countdown timer application using Angular (not AngularJS)elements which are discussed and used in Use Case. The objective of Countdown Timer is to provide a continuously decrementing display of the months, days, hours, minutes, and seconds to a user-entered event.

If possible, combine both the To-do and Countdown Timer in a single application.**

## Source Code:
1. I first installed node.js and angular as described above, then I started a new project and used the ng generator component to build a new component called "todos," which I then added to the root using the component's selector. I've integrated the two apps and created a single app, which you can find the source code for below.

2. We must specify the task to be finished and the time to be completed in the To-do application, as well as save the task. Then, in a list of tasks, all of these saved tasks will display. Using the chosen options, we can add or remove any number of tasks.

3. The user inputs a certain date in the countdown timer job, and we calculate the difference between that date and today's date using the date function of javascript, splitting the difference into days, hours, minutes, and seconds.

4. The HTML for both the application and todos is contained in the todos.html file. The CSS is contained in CSS. todos.ts is the typescript file that describes the application's behavior. It includes functions such as savetimer, savetodo, removetodo, toogletodocomplete, and getcountdown that are used in the program.

SOURCE CODE LINK : https://github.com/priyanka0697/Web/tree/main/ICP%205 

## TASK 1 :

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/app1.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/app2.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/appcss1.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/appcss2.PNG)

Write functions to add, delete and complete tasks in to-do application

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/appts1.PNG)

## OUTPUT:

Overall application of todo list and countdown timer.

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/output1.PNG)

Adding of task in todo list(new tasks gets added at the end of the list)

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/outputaddtask.PNG)

Completed task in todo list(represent as strike if task is completed)

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/deletetaskoutput.png)

Deleting task in todo list(task completely removed from list)

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/deletetaskopt.PNG)

## TASK 2:

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/timercss.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/timerspects.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/timerts.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/timerts2.PNG)

## OUTPUT:

Countdown timer starts running by default

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/countdownoutput.PNG)

We can also custom select date using date picker.

![](https://github.com/priyanka0697/Web/blob/main/ICP%205/SCREENSHOTS/countdowncoustmize.png)