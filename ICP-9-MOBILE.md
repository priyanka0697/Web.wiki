# MobileICP2: Creating an Application for Pizza Order

## Lesson Overview:
In this ICP, we implement what we learned about views, layouts, and intents to make a pizza ordering app. In the app, you have a main page with the pizza order form. It takes the user inputs (there are alerts for some high and low quantity values) and, when the summary button is clicked, sends that data to the summary activity using an explicit intent. We switch over to the summary activity page, display the shared data using an intent, and its go to order button takes you back using an explicit intent to the fresh order form on the main page. Fill it out again then click the submit button on the main activity to use an implicit intent to pass the summary information to any email client.

## Programming Elements:
Basics of Android (Activity)

## In Class Programming (ICP):
My Pizza: Pizza ordering app

1.Understand the starter code given for ordering coffee and make a simple mobile application to order a pizza with the following requirements.

a.The main activity should look as below (make suitable changes for pizza ordering app!).

b.Add two more options for the toppings.

c.Create the 'ORDER' and 'SUMMARY' buttons beside to each other.

d.When clicked on 'SUMMARY' button, the summary should display in a new activity in a List Viewe.When clicked on 'GO TO ORDER' button, the screen should navigate back to order screen

e.When clicked on 'ORDER' button, an option to send an email with the summary of the order should be displayed as follows

## Source Code:
* In this ICP we were asked to create an application to order pizza where the application should contain two buttons 'order' and 'summary'. When we click on order button an Email should be sent to the customer will all the customer preferences and when we click on summary button it should redirect to another screen that contains customer's preferences in List view and a 'GO to order' button'.when we click on go to order button it should again redirect to main page of the application.

* First i have created 3 Empty Activities and each activity consist of files with extensions .java and .xml

* One of the empty activity created is used for Welcome page(Mainactivity.java,activity_main.xml), order page(buildpizza.java.activity_buildpizza.xml) and the other one is used for Summary page(Order.java, activity_final.xml).

* In all the xml files : i have performed drag and drop of the required fields(example: customer name,buttons,checkbox,radiobuttons) into the layout that are to be displayed on the Mobile Application into the layout and constrained them so that all the fields are properly aligned on the application.

* The below is the welcome page code for the application which consist of a button called 'order now'. when we click on that button it will redirect to another page that contains the pizza menu.

* The below is the pizza menu code which is present in orderpage.java. First i have created some variables to be used in the application and then i have checked whether the customer name field is empty or not. If it is empty and when the customer clicks on 'order' or 'summary' buttons then a text message will be displayed asking to fill the customer name field.

* Then i have calculated the price for the pizza based on the toppings selected by the customer and displayed all the details in an email which can be sent to the customer when the order button is clicked on the Pizza menu page. I have used an implicit intent for the Email functionality when clicked on order button.

* I have also added the quantity option to increase or decrease the number of pizza's and the size of the pizza(small,medium and large).

* When the user clicks on summary button it will provide all the customer preferences for making the pizza in a fresh page of the application.

## PART1: MAIN (Ordering Page)-(Mainactivity.java,activity_main.xml, buildpizza.java.activity_buildpizza.xml)
The activity_main.xml has the UI for the main activity and the MainActivity.java has the logic. The most important additions to the xml were order button if you click it takes you to order page.

Both the buildpizza and main activity are added to the manifest so that intents can be used to switch between the activities and pass data between them. The button summary calls submitOrder. In the function, you use an explicit intent to switch to the summary activity and to send data from the input form and the getOrderSummaryMessage function to the summary page.

getOrderSummaryMessage and calculatePrice functions are important for processing the user inputs to calculate the price of the pizza based on which toppings options have their checkboxes checked. For this app, here changes were made to these functions and some other parts to change the source code (for coffee ordering) to pizza ordering app and add additional options for toppings.









## PART2: SUMMARY (buildpizza.java.activity_buildpizza.xml)
The activity_buildpizza.xml has the UI for the main activity and the buildpizza.java has the logic. When you click the summary button on main activity you come to summary activity and the onCreate is called. In onCreate, an intent is used to get the data shared from the main page order form. This data is displayed by setting a text view with the data. Clicking the go to order button on the summary page calls the goToOrder function in the java file. It uses an explicit intent to switch back to the main activity. The main activity will be cleared because we are not saving state in this ICP.






## PART3: EMAIL (Email Client Page-Order.java, activity_final.xml)
Back on the main activity, when you click the submit button, sendEmail is called. Send email takes some input values like name, email, and the summary mentioned before to create a string that can be parsed into the address, subject, and body portions of the email. This string is used with an implicit intent to switch from the main activity, open any email client, and start an email with address, subject, and body filled out with the shared data.



## Output:
### Below are the outputs:



