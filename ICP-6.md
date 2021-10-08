*Overview*

Introduction to routers, services, HTTP, and RESTful APIs in Angular. We will be using 2 APIs called Foursquare and EDAMAM in our application.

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

*Initially i have created the accounts in both foursquare API, and EDAMAM API and generated the secret Id and keys for both the API's.

*Foursquare API is used to return a list of venues near the current location matching a search term.

*EDAMAM API let's us to integrate recipes for a user specified dish into our web application.

*I have placed the ID's and keys generated for both the API's in environment.ts file and imported this file into seearch-recipe.ts file a type script file which determines the behavior of the web application.

*I have used the source code provided in the class and written logic in the angular file to get information from Foursquare and EDAMAM API's and i have also changed my HTML code and its corresponding CSS for the application.

*SCREENSHOTS*