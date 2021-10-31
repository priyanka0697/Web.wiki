# MobileICP2: Creating an Application for Pizza Order

## TEAM :  42

## PARTNER NAME: VANDANA MADDI

## Lesson Overview:
In this ICP, We use everything we learned about views, layouts, and intentions to create a pizza ordering app. The main page containing the pizza order form is included in the app. It accepts the user's inputs (there are alerts for some high and low quantity values) and transmits that data to the summary activity using an explicit intent when the summary button is clicked. We go to the summary activity page, where the intent is used to display the shared data, and the go-to order button returns you to the main page's new order form. Fill it out again, then click the submit button on the main activity to send the summary information to any email client using implicit intent.

## Programming Elements:
Basics of Android (Activity)

## In Class Programming (ICP):
My Pizza: Pizza ordering app
1. Understand the starter code given for ordering coffee and make a simple mobile application to order a pizza with the following requirements.

a.The main activity should look as below (make suitable changes for the pizza ordering app!).

b.Add two more options for the toppings.

c.Create the 'ORDER' and 'SUMMARY' buttons beside each other.

d.When clicked on the 'SUMMARY' button, the summary should display in a new activity in a List View. When clicked on the 'GO TO ORDER' button, the screen should navigate back to the order screen

e.When clicked on the 'ORDER' button, an option to send an email with the summary of the order should be displayed as follows

## Source Code:
* In this ICP, we were given the task of creating a pizza ordering application with two buttons: "order" and "summary." When we click the order button, an email with all of the customer's preferences should be sent to the customer, and when we click the summary button, we should be redirected to another screen with the customer's preferences in List view and a 'GO to order' button. When we click the Go to Order button, we should be taken back to the application's main page.

* First, I generated three empty activities, each of which contains files with the extensions.java and.xml.

* One empty activity is used for the Welcome page (Mainactivity.java, activity_main.xml), order page (pizzaActivity.java, activity_pizza.xml), and summary page (SummaryActivity.java, activity_summary.xml).

* I dragged and dropped the required fields (example: customer name, buttons, checkboxes, radio buttons) into the layout that will be displayed on the Mobile Application into the layout and constrained them so that all of the fields are properly aligned on the application in all of the XML files.

* The code for the application's welcome page, which includes a 'order' button, is shown below. When we click on that button, we'll be sent to a new page with the pizza menu.

* The pizza menu code found in mainactivity.java is shown below. First, I defined certain variables that will be utilized in the program, and then I tested to see if the customer name field is empty. If it is blank, a text message will appear asking the customer to fill up the customer name field when they click the 'order' or summary buttons.

* Then, based on the toppings chosen by the client, I computed the pricing of the pizza and displayed all of the details in an email that can be sent to the consumer when the order button on the Pizza menu page is clicked. When the order button was pressed, I used an implicit intent for the Email feature.

* I've also added the quantity option, which allows you to choose the number of pizzas and their sizes (4 inch and 6 inch).

* When the user selects the summary button, the application will open to a new screen with all of the customer preferences for preparing the pizza.

## PART1: MAIN (Ordering Page)-(Mainactivity.java, activity_main.xml, pizzaActivity.java, activity_pizza.xml,  )
The activity_main.xml has the UI for the main activity and the MainActivity.java has the logic. The most important additions to the xml were order button if you click it takes you to order page.

The pizzaActivity and main activities are both included in the manifest, allowing intentions to move between them and transmit data between them. submitOrder is a function called by the button summary. To move to the summary activity and send data from the input form and the getOrderSummaryMessage function to the summary page, you use an explicit intent in the function.

The functions SummaryActivity and calculatePrice are crucial for processing user inputs and calculating the price of the pizza based on which topping options have their checkboxes ticked. Changes were made to these routines and other portions of the program to convert the original code (for coffee ordering) to a pizza ordering app and add more topping possibilities.

![](https://github.com/priyanka0697/Web/blob/main/Mobile-ICP2/MyOrder/Screenshots/S1.PNG) 

![](https://github.com/priyanka0697/Web/blob/main/Mobile-ICP2/MyOrder/Screenshots/S2.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile-ICP2/MyOrder/Screenshots/S3.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile-ICP2/MyOrder/Screenshots/S4.PNG)









## PART2: SUMMARY (SummaryActivity.java, activity_summary.xml)
The main activity's UI is in activity pizzaActivity.xml, and the logic is in pizzaActivity.java. When you click the summary button on the main activity, you are taken to the summary activity, where the onCreate function is invoked. Intent is used to collect the data from the main page order form. Setting a text view with the data displays the information. The goToOrder function in the java code is called when you click the go to order button on the summary page. To return to the primary action, it utilizes an express intent. Because we are not saving state in this ICP, the main activity will be cleared.

![](https://github.com/priyanka0697/Web/blob/main/Mobile-ICP2/MyOrder/Screenshots/S7.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile-ICP2/MyOrder/Screenshots/S3.PNG)




## PART3: EMAIL (Email Client Page-Order.java, activity_final.xml)
When you click the submit button on the main activity, sendEmail is invoked. Send email creates a string from some input values like name, email, and the summary given earlier, which can be processed into the email's address, topic, and body. This string is used with the implied goal of switching from the main activity, opening any email client, and sending an email with the shared data filled in for the address, subject, and body.

![](https://github.com/priyanka0697/Web/blob/main/Mobile-ICP2/MyOrder/Screenshots/S5.PNG)




## Output:
### Below are the outputs:
![](https://github.com/priyanka0697/Web/blob/main/Mobile-ICP2/MyOrder/Screenshots/1.PNG)  ![](https://github.com/priyanka0697/Web/blob/main/Mobile-ICP2/MyOrder/Screenshots/1.PNG)


![](https://github.com/priyanka0697/Web/blob/main/Mobile-ICP2/MyOrder/Screenshots/2.PNG)  ![](https://github.com/priyanka0697/Web/blob/main/Mobile-ICP2/MyOrder/Screenshots/O4.PNG)


![](https://github.com/priyanka0697/Web/blob/main/Mobile-ICP2/MyOrder/Screenshots/3.PNG)


# Mobile_ICP10

```
ICP Report: https://github.com/priyanka0697/Web/wiki/ICP-9-MOBILE
ICP Video: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=cb3bff4f-2e2a-42ff-a574-add2007583eb
GitHub (Sourcecode): https://github.com/priyanka0697/Web/tree/main/Mobile-ICP2/MyOrder










