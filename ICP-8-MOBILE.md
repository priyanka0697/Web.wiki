*MobileICP1:Developing simple login applications for Android*

Name: Sai Durga Devi Priyanka Kunala

Email: pspdm6@umssytem.edu

ICP Report: https://github.com/priyanka0697/Web/wiki/ICP-8-MOBILE

ICP Video: https://umsystem.hosted.panopto.com/Panopto/Pages/Auth/Access.aspx?delivery=1d91fcb7-4bd7-4e3f-80b6-adcc005e7456
GitHub (Sourcecode): https://github.com/priyanka0697/Web/tree/main/ICP%208%20MOBILE

*Lesson Overview:*
Android is a mobile platform/OS that uses a modified version of the Linux kernel. It was initially developed by Android Inc., a firm later purchased by Google. It allows developers to write managed code in the Java language, controlling the device via Google-developed Java libraries. Today, we will learn how to create, build, run and debug a program in AndroidStudio

*Use Case Description:*
Hello World program for AndroidOS

*Programming Elements:*
Basics of Android (Activity)

*In Class Programming (ICP):*
Simple Login:
Create a basic login application

Understand the starter code given for text view, button view and make a simple login applicationwith the following requirements.

a. The main activity should look as below (make suitable changes tothe login app!).

b. Create the 'LOGIN' buttonin login screen

c. When clicked on 'LOGIN' button, the screen should navigate to welcome screen if the login credentials are valid otherwise app should display an appropriate message to the user

d. Create the 'LOGOUT' buttonin welcome screen

e. When clicked on 'LOGOUT' button, the screen should navigate to login screen

*Source Code:*

*In this ICP we were asked to create an Android application for Login page using Android Studio where the user need to enter the username and password and, when he clicks on the login button the application should redirect to a welcome screen.

*First i have installed the JDK(Java development Kit) and AndroidStudio, then i have turned on the developer options on my Android device and enabled the USB debugging.

*Then i have downloaded the USB drivers for Android device and updated the drivers in the PC.

*Then i have created 2 Empty Activities and each activity consist of files with extensions .java and .xml

*One of the empty activity created is used for Login page(MainActivity.java,activity_main.xml) and the other one is used for welcome screen(HomePage.java, activity_home_page.xml).

*In both the xml files : activity_main.xml, activity_home_page.xml i have performed drag and drop of the required fields(example: username,password,login,logout) into the layout that are to be displayed on the Mobile Application into the layout and constrained them so that all the fields are properly aligned on the application.

*Then in the MainActivity.java file i have initialized some variables and declared them as private and these variables are assigned with the values from id's in the activity_main.xml file

*I have defined username and password variables with static values and if the credentials entered using the mobile application didn't match with this static values then a text "Invalid Credentials" is displayed on the screen. To limit the number of attempts to login i have initialized a counter which will be decremented each time when the user enters invalid credentials.

*I have initialized a flag which toggles when valid credentials are entered through the login screen and when the flag toggles the welcome page can be seen.

PART1: MAIN (Login Page)

To start with, I set up the username and password inputs as well as the login button for the GUI, shown in the .xml file below. I used the designing interface in Android Studio. I also added some code to the .xml file directly to style the font and the background.





In the java source code below that handles the logic behind the main login page UI, I listen for a click on the login button. Once the button is clicked, I assess whether I should give an alert or change views to the home page based on the username and password input. I used alert builder to do my cancel-able alerts.




PART2: HOME (Page Besides Login)
When I set up the main UI, I also actually set up the home UI. I put a button yet again but for logging out this time. In the java file for home, there is only a few lines saying to change the view back to main if the logout button is clicked.





## Output:
I executed all the files above including the GUI and the logic, and I got to see my app work in the emulator (screenshots below). The screenshots below show all the functions of the app.

![](https://github.com/priyanka0697/Web/blob/main/ICP%208%20MOBILE/Snips/Snip1.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%208%20MOBILE/Snips/Snip2.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%208%20MOBILE/Snips/Snip3.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%208%20MOBILE/Snips/Snip4.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%208%20MOBILE/Snips/Snip5.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%208%20MOBILE/Snips/Snip6.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%208%20MOBILE/Snips/Snip7.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP%208%20MOBILE/Snips/Snip8.PNG)


