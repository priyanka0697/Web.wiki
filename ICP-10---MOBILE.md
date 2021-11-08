# # # Mobile-ICP3 : Developing earthquake information application.

## Lesson Overview:
This lesson helps in understanding some important aspects of android such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class and some Java elements along with usage of List View.

## Programming Elements:
RESTful Services, List View, Adapter, Recycling, Multi-Threading and Async Task.

## In Class Programming (ICP):
Earthquake Info App:
Create a mobile application with the following requirements.

The main activity should be a list of earthquakes.

On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser.

Follow all the three TODO instructions in the QueryUtils.java file and two more TODO instructions in the EarthquakeActivity.java file and AndroidManifest.xml to complete the functionality.

## SUMMARY:
In this ICP, we make an app that has a scrollable list of earthquakes in the Main Acitivy with information for each earthquake taken from an API. If an earthquake list item is clicked, there is a redirect to a browser window that contains more information about the earthquake.

## Source Code:
*  In this ICP we were asked to create an android application which should display a list of information regarding earthquakes and if we click on any of the item in the list it should redirect to USGS website where we can find more information about that particular earthquake in the list.

*  The Earthquake.java file contains the information related to a single earthquake like: magnitude, location, time in milliseconds and url.

*  Then, in QueryUtils.java file i have performed three Todo operations: First i have created a URL from requestURL string and made a GET request to it. url = new URL(requestUrl);

* Then i have performed read operation from the Url connection and stored the JSON response as a string and then i have parsed this JSON response string into JSON object to obtain values earthquake parameters like: magnitude, Place, time and Url.

*  In Earthquake_Activity.java file i have performed the Fourth Todo operation by creating an intent to view the earthquake Uri. Then i have sent the created intent to launch a new activity. Intent eqIntent = new Intent(Intent.ACTION_VIEW, earthquakeUri); startActivity(eqIntent);

* Then in the AndroidManifest.xml file i have added the internet permission which is the fifth Todo operation in the application.

* EarthquakeAdapter.jave file is used to create an list item layout for each earthquake and created list item layouts will be provided to an adapter to display to the user.

*  Then i have set the colors for the magnitude based on the severity of the earthquake in Colors.xml file.

*  When we create a Android application the text in the header field will be on the left side by default. In order to align the text in center i have created action_bar.xml file and change the background color of header in styles.xml file.

Below is the Earthquake class file describing an Earthquake object (used for each item in the list).



![](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697/blob/main/EarthquakeApp/screenshots/Capture12.PNG)


The Main Activity, EarthquakeActivity uses an AsyncTask to make a network call to the API to get the earthquake info/Earthquake objects (by calling queryUtils) for a given URL and to update the user interface with that data and an Adapter.




An Adapter takes content from the Earthquakes list and converts each item into a view that is placed in the group view ListView, which displays it as a scrollable list.






## TODO1: Create a URL from the requestUrl string and make a GET request to it.
Done in QueryUtils.java

I make a new URL object and use HttpURLConnection object to make a GET request to it. I send a message to log if the response for the request was not successful AKA 200.


![](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697/blob/main/EarthquakeApp/screenshots/Capture6.PNG)



## TODO2: Read from the Url Connection and store it as a string(jsonResponse).
Done in QueryUtils.java

I take information from the open URL Connection as a stream and add each line of information to a StringBuilder object. I store the StringBuilder as a string.


![](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697/blob/main/EarthquakeApp/screenshots/Capture5.PNG)

## TODO3: Parse the jsonResponse string obtained in step 2 above into JSONObject to extract the values of "mag","place","time","url"for every earth quake and create corresponding Earthquake objects with them. Add each earthquake object to the list(earthquakes) and return it.
Done in QueryUtils.java

I turn the string into a JSON object and for each earthquake, I parse the Earthquake object/list item values by using the API documentation. All the earthquakes are in "features" and each earthquake has the needed values in "properties". I use the values to make the Earthquake objects and add them to a List that is returned.


![](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697/blob/main/EarthquakeApp/screenshots/Capture7.PNG)

## TODO4: Create a new intent to view the earthquake URI. Send the intent to launch a new activity.
Done in EarthquakeActivity.java

Added an implicit intent to launch a browser page looking up the URL associated with the Earthquake object/list item. If the intent does not work, I use Toast and the log to send a message.


![](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697/blob/main/EarthquakeApp/screenshots/Capture8.PNG)


## TODO5: Add internet permission.
Done in AndroidManifest.xml

Just added one line to be able to make network calls and use API.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697/blob/main/EarthquakeApp/screenshots/Capture9.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697/blob/main/EarthquakeApp/screenshots/Capture10.PNG)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697/blob/main/EarthquakeApp/screenshots/Capture11.PNG)


## Outputs:
The below are the output screenshots of the application showing the list of all the earthquakes that are reported recently.
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697/blob/main/EarthquakeApp/screenshots/Capture1.PNG)
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697/blob/main/EarthquakeApp/screenshots/Capture2.PNG)

We can click on any of the item in above screenshot then it will be redirected to the below screenshot page providing more information about that particular earthquake item.
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697/blob/main/EarthquakeApp/screenshots/Capture3.PNG)

The USGS contains interactive maps when we click on them it will provide us with the co-ordinates of earthquake location.
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697/blob/main/EarthquakeApp/screenshots/Capture4.PNG)

------------------------------------------------------------------------------------------------------------------------------------------

ICP 10 report: https://github.com/priyanka0697/Web/wiki/ICP-10---MOBILE

ICP 10 Video: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=f14fcd8b-2c4f-4640-832b-adda0058bc8d

ICP 10 Source: https://github.com/UMKC-APL-WebMobileProgramming/ICP10-priyanka0697



