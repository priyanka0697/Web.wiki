# Mobile ICP5 : Working with SQLite and Firebase

## Lesson Overview:
In this lesson, we are going to discuss SQLite and Firebase databases.

## Programming Elements:
SQLite, Firebase and CRUD operations in both databases

## In Class Programming (ICP):
SQLite:

Open the use case SQLite provided in the source code and understand how the control flows from source code to UI

Add ANY ONE OF THE following functionalities to the app:

Log out

Delete feature

## Source Code:
SQlite:
This ICP involves the usage of SQLite database which is an open source embedded database. We were provided with the source code for an application that contains Employee and Employer activity.

The Employer activity consists of the fields like: Company Name, Description and Established date and the Employee activity consists of the fields like:Employee first name, Last name, DOB, Job Role, Joining Date and Company Name.

We were asked to add the delete functionality to delete Employee and Employer details from the application and also update functionality to update the Employee details.

The below is the source code for EmployerActivity.java class. I have added the deleteFromDB() function in order to delete the records from the database.

I have created a instance for the database and used the Where clause to select the record to be deleted and after deleting the record an appropriate message is displayed on the screen.

The below is the source code for EmployeeActivity.java class. I have added UpdatetoDB() and deletefromDB() functions for deleting and updating the employee records.

Then I have created instances for the database and used the Where clause to select the record to be deleted or updated and after performing the operation on the record an appropriate message is displayed on the screen.

The below are the XML files for the EmployeeActicvity.java and EmployerActivity.java classes.

In the activity_Employer I have added the delete button and in the activity_employee xml file I have added update and delete buttons.

The home page of the application consists of Employee Activity and Employer Activity buttons. When we click on the Employer Activity button then it will get redirected to the Employer portal.

Here we need to fill in the details if we miss any of the fields then the data cannot be saved to the database. After filling all the fields then we need to click on the save button to save the record to the database.

Then we can click on the search button to view the data saved to the database in the list view. When we click on the delete button the data will be deleted from the database and nothing will be displayed in the List view.

After filling all the fields we need to click on the save button to save the record to the database and then we need to click on the search button to see the record.

We can change the fields with correct information and click on the update button. I have changed the job description from 'developer' to 'tester' using the update button.

Then I have performed the delete operation by clicking on the delete button.

## Firebase:
Open the use case 'Firebase' provided in source code and understand how the control flows from source code to UI

Add ANY ONE OF THE following functionalities to the app:

Log out Delete feature Source Code: Firebase is a service designed for real time collaborative applications. In this ICP we were asked to add either 'logout' or 'delete' feature to the application.

I have added Logout Feature to the application.

In the HomeActivity.java file i have added the functionality for Logout button. When we click on the logout button we will get redirected from home page to sign in page.

The below are the output screenshots of the application. The home page of the application consists of two buttion 'signin' and 'signup'. Already registered users can directly login into the application using their credentials and new users need to click on the signup button here.

Once we click on the signup button then it will get redirected to the below page where we need to fill the fields like Firstname, Lastname, Email, and password. There is an option to add the profile picture and the user can select the pictures present in the Gallery or he can capture the one by by using the camera option.

Once we signup for the application we will be redirected to sign in page where we need to enter our Email and password used during the signup and then we need to click on the sign in button

Once we sign in into the application we can save our name and phone number.

If we forgot our password 'forgot password' option can be used to send necessary details for changing the password to the user.

## Code Screenshot:

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP12-priyanka0697/blob/main/Snips/Snips/Capture1.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP12-priyanka0697/blob/main/Snips/Snips/Capture2.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP12-priyanka0697/blob/main/Snips/Snips/Capture3.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP12-priyanka0697/blob/main/Snips/Snips/Capture4.PNG)

## Output: 

![](https://github.com/priyanka0697/Web/blob/main/Mobile%20ICP-12/Snips/Snips/Snip1.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile%20ICP-12/Snips/Snips/Snip2.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile%20ICP-12/Snips/Snips/Snip3.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile%20ICP-12/Snips/Snips/Creating.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile%20ICP-12/Snips/Snips/Created.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile%20ICP-12/Snips/Snips/Updated.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile%20ICP-12/Snips/Snips/Deleted.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile%20ICP-12/Snips/Snips/Firebaseweb.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile%20ICP-12/Snips/Snips/FirebaseSignin.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile%20ICP-12/Snips/Snips/Forgotpwd.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile%20ICP-12/Snips/Snips/Firebasecreation.PNG)

![](https://github.com/priyanka0697/Web/blob/main/Mobile%20ICP-12/Snips/Snips/mail.PNG)






