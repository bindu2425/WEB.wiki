# Mobile_Lesson 3: Developing earthquake information application for Android
##Lesson Overview: This tutorial will teach you how to fetch JSON data from APIs, parse the JSON data, handle errors, use the Async Task Class and some Java components, and use the List View.
## Programming elements: RESTful Services, ListView, Adapter,Recycling, Multi-Threading,and Async Task
## Source Code: https://umkc.box.com/s/mwn5spzzbplne7kab6b3vxf8juk9te20
## In Class Programming(ICP):
Earthquake Info App: Create a mobile application with the following requirements.
*  The main activity should be a list of earthquakes.
* On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser.
* Follow all the three TODO instructions in the QueryUtils.java file and two more TODO instructions in the EarthquakeActivity.java file and AndroidManifest.xml to complete the functionality.
# Code : 
* Using a Buffered Reader to get the feedback from the Url Connection and then storing it as a string called json Response. Parsing the json Response string into JSONObject to extract the values of "mag" (magnitude), "place" (location), "time", and "url" for each earthquake. Creating the Earthquake objects and adding each earthquake object to the list (i.e., earthquakes) and eventually returning them.
![](https://user-images.githubusercontent.com/66789332/113975958-e50c9e80-9805-11eb-9de6-b108a08032d7.png)
* To see the earthquake URI, create a new purpose (Action View) and then submit it to start a new operation.
![](https://user-images.githubusercontent.com/66789332/113975954-e4740800-9805-11eb-92cc-ebc33d45c722.png)
![](https://user-images.githubusercontent.com/66789332/113975956-e4740800-9805-11eb-9f2c-32e133fcf798.png)
* Finally, in the AndroidManifest.xml format, add the internet permissions.
![](https://user-images.githubusercontent.com/66789332/113975953-e4740800-9805-11eb-994d-9d685e9a3524.png)
# Output :
* The output screens for the Earthquake Info Application are shown below, with all recent recorded incidents identified and each item in the list redirecting to the USGS website (for that incident) in a browser when clicked.
![](https://user-images.githubusercontent.com/66789332/113975948-e342db00-9805-11eb-99c7-be2d97ba016e.png)
![](https://user-images.githubusercontent.com/66789332/113975951-e3db7180-9805-11eb-9f50-a4a9ac949af9.png)
![](https://user-images.githubusercontent.com/66789332/113975952-e4740800-9805-11eb-8f51-82ee0905f66e.png)


