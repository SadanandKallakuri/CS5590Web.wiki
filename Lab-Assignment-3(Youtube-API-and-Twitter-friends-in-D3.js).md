# Lab Assignment 3

<i> Name : Sadanand Kallakuri<br>
    Class id : 18<br></i>
<hr><br>
<u><b>Objective:</u></b><br>
1. Create an application which will display the desired videos based on the keywords entered by the user in the search tab (Hint: You tube API).<br>
2. Get the twitter friends list using twitter API (https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/overview) and visualize them through D3.JS.<br><br>
<hr>
* <b>Youtube Search:</b><br>
In the home page of this application, the user can search for videos, by entering the keywords related to his desired search. The page returns a list of videos related to the keyword along with their title and their timestamp. The code has been written to return the five most viewed videos. Youtube Data Api has been used here.<br> <br>
*<b>Youtube Data API</b><br>
<code>https://www.googleapis.com/youtube/v3/search/?q='+keyword1+'&maxResults=25&part=snippet&key=AIzaSyCBJCnrdul_dH_8aY4iIhepDx-buSj8PIg&videoDuration=any</code><br>
*The home page of the application is shown below.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab3-%20Youtube%20and%20Twitter/Task%201-%20Youtube/Documentation/home1.JPG">
</p><br><br>
* The user can enter the keywords related to his search in the search box. The below screenshots shows the retrieved results when the user searches by the topic <b>"Cricket"</b>.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab3-%20Youtube%20and%20Twitter/Task%201-%20Youtube/Documentation/cric1.JPG">
</p>.<br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab3-%20Youtube%20and%20Twitter/Task%201-%20Youtube/Documentation/cric2.JPG">
</p>.<br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab3-%20Youtube%20and%20Twitter/Task%201-%20Youtube/Documentation/cric3.JPG">
</p>.<br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab3-%20Youtube%20and%20Twitter/Task%201-%20Youtube/Documentation/cric4.JPG">
</p>.<br><br>
<b>2. Visualize twitter friends' list using D3.js.<br><br></b>
*In this application, a user's Twitter friends list is visualized using D3.js. A Drag-able and Drop-able, Zoom-able, Panning, Collapsible Tree with auto-sizing is implemented here.
The user can type in the screen name of his choice in the search box to get a tree populated with the friends associated with that account. Twitter API has been used to get the friends list, given a screen name. The json data obtained is visualized using D3.js<br>
When the user types in the screen name in the search box, the page returns a tree populated with the friends' names associated with that screen name.The below screenshots shows the retrieved results when the user selects the screen name <b>""</b><br><br>  
* The user can enter the keywords related to his search in the search box. The below screenshots shows the retrieved results when the user searches by the topic <b>"ABdeVillliers17"</b>.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab3-%20Youtube%20and%20Twitter/Task%202-%20Twitter/Documentation/abd1.JPG">
</p>.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab3-%20Youtube%20and%20Twitter/Task%202-%20Twitter/Documentation/abd2.JPG">
</p>.<br><br>
*As mentioned earlier the tree produced is an Drag-able and Drop-able, Zoom-able, Panning, Collapsible one with auto-sizing as shown below.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab3-%20Youtube%20and%20Twitter/Task%202-%20Twitter/Documentation/Screenshot%20(13).png">
</p>.<br><br>
*Another example is shown below.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab3-%20Youtube%20and%20Twitter/Task%202-%20Twitter/Documentation/sadanand1.JPG">
</p>.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab3-%20Youtube%20and%20Twitter/Task%202-%20Twitter/Documentation/sadanand2.JPG">
</p>.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab3-%20Youtube%20and%20Twitter/Task%202-%20Twitter/Documentation/sadanand3.JPG">
</p>.<br><br>


