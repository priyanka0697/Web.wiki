*Overview*

In Angular, we will learn about routers, services, HTTP, and RESTful APIs. In our application, we will use the Foursquare and EDAMAM APIs.

*Foursquare API

*Sign-up an account to use API (https://foursquare.com/developers/apps)

*EDAMAM API

*Sign-up an account to use API (https://developer.edamam.com/edamam-docs-recipe-api)

*Use Recipe Search API

*To run application, navigate through source folder in command prompt and run ng-serve

*Application will open browser to http://localhost:4200/ where you can view page

*Task 1*

Create another application in Angular using EDAMAM API to search and display recipes
UI displays recipes name, serving size, calories, diet type, and list of ingredients

*Task 2*

Create an application in Angular using Foursquare API to display nearby restaurants
UI displays restaurant name, location and link to map

*Foursquare API*

*Create an application in Angular which displays nearby restaurants (Hint: Use Foursquare API)

*EDAMAM API*

*Create an application in Angular which displays recipes (Hint: Use EDAMAM API)If possible, combine both the APIs in a single application. (Given starter code has both together. Change the UI if you are going to use thiscode)

*Source Code:*

*I first created accounts in both the foursquare API and the EDAMAM API, as well as the secret Ids and keys for both APIs.

*The Foursquare API is utilized to retrieve a list of nearby establishments that match a search phrase.

*We can integrate recipes for a user-specified food into our web application using the EDAMAM API.

*I saved the IDs and keys created for both APIs in the environment.ts file and imported it into search-recipe.ts, a type script file that controls the web application's behavior.

*To collect information from the Foursquare and EDAMAM APIs, I used the source code given in the class and wrote logic in the angular file, as well as changing my HTML code and its related CSS for the application.

*GIT REPOSITORY* 

https://github.com/priyanka0697/Web/tree/main/ICP-6

* CODE SCREENSHOTS:* 

![](https://github.com/priyanka0697/Web/blob/main/ICP-6/images/1.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP-6/images/2.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP-6/images/5.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP-6/images/3.PNG)

![](https://github.com/priyanka0697/Web/blob/main/ICP-6/images/4.PNG)

*OUTPUT SCREENSHOTS:*

The frond-end interface for the two applications that were combined into one is shown below. The user must enter the "Recipe or Food name" and the location, and he will be presented with a list of "Restaurants" and "Recipes" for that specific search item.

![](https://github.com/priyanka0697/Web/blob/main/ICP-6/images/o1.PNG)

The below is the search receipe page.

![](https://github.com/priyanka0697/Web/blob/main/ICP-6/images/o2.PNG)

Search without giving any specific place gives result of recipes only

![](https://github.com/priyanka0697/Web/blob/main/ICP-6/images/o7.PNG)

Recipes include name, serving, calories, diet type, and list of ingredients

![](https://github.com/priyanka0697/Web/blob/main/ICP-6/images/o4.PNG)

Search for recipe along with location gives you results of recipes and restaurants where you can dine-in.

![](https://github.com/priyanka0697/Web/blob/main/ICP-6/images/o5.PNG)

If you click on map icon, you will be given direction to that location

![](https://github.com/priyanka0697/Web/blob/main/ICP-6/images/o6.PNG)

