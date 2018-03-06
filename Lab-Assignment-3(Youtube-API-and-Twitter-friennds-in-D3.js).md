# Lab Assignment 3

<i> Name : Sadanand Kallakuri<br>
    Class id : 18<br></i>
<hr><br>
<u><b>Objective:</u></b><br>
1. Create an application which will display the desired videos based on the keywords entered by the user in the search tab (Hint: You tube API).<br>
2. Get the twitter friends list using twitter API (https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/overview) and visualize them through D3.JS.<br><br>
<hr>
* <b>Youtube Search:</b><br>
In the home page of this application, the user can search for videos, by entering the keywords related to his desired search. The page returns a list of videos related to the keyword along with their title and their timestamp. The code has been written to return the five most viewed videos. Youtube Data Api has been used here.<br> 
*<b>Youtube Data API</b><br>
<code>https://www.googleapis.com/youtube/v3/search/?q='+keyword1+'&maxResults=25&part=snippet&key=AIzaSyCBJCnrdul_dH_8aY4iIhepDx-buSj8PIg&videoDuration=any</code>
