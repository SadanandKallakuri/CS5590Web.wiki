# Lab Assignment 2

<i> Name : Sadanand Kallakuri<br>
    Class id : 18<br></i>
<hr><br>
<u><b>Objective:</u></b><br><br>
<b>1. Create an app which makes asynchronous calls to the <b>BBC News API </b>and displays the required content. The page should have provision to display news by<b> topic </b>and <b>source</b>.Each result should at least contain headlines and image of their corresponding articles along with  timestamp  of  published  article.  On  clicking  the image,the  related  article  must  be displayed in a new tab.<br><br></b>
<b> Create home page, login, registration and Home pages.</b><br> 
<b>Welcome Page:</b> This is the home page used in our web application. It has options for user to log into the application or to register, if they are new users.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/landingpage.JPG">
</p><br>
* <b>Login Page:</b> This is the login page of the web application where the user can login using his credentials.If he is new, he can click on the link below the form to get registered.<br><br> 
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/loginpage.JPG">
</p><br>
* <b>Registration Page:</b>This is the registration page of the web application where the first time users can register themselves by filling up all the required fields.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/registrationpager.JPG">
</p><br>
*Once registered the user can login to the website using his credentials and he will be redirected to the home page, which is shown below.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/news.JPG">
</p><br><br>
*<b>BBC News API</b>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/api.JPG">
</p><br>
*In this page, the user can filter the news he wants to read by either choosing the topic which he wants to read or just providing the source or by choosing both the topic and the source of news. The website shows all the relevant headlines filtered in accordance to the user's search and the time it was published along with its associated image. The whole article related to the headlines are displayed on a new tab whenever the user clicks on the respective images. <br><br>
*<b>Filter by Topic:</b><br> If the users provides only the topic he wishes to search, the website returns all the news related to the topic from all the sources available. The below screenshots shows the retrieved results when the user searches by the topic <b>"Apple"</b>.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/apple1.JPG">
</p>.<br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/apple2.JPG">
</p>.<br>
*As mentioned above, a slew of articles related to <b>"Apple"</b> are shown along with its time stamp and respective image. The user can get the whole news related to a topic by clicking on the respective image. An example is shown below, depicting the action of a user clicking on the image.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/applere.JPG">
</p><br> <br> 
*<b>Filter by Topic and Source:</b><br> If the users provides the topic along with the source, he wishes to search, the website returns all the news related to the topic from that particular source. The below screenshots shows the retrieved results when the user searches by the topic <b>"Apple"</b> and the source <b>"TechRadar"</b>.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/appletr1.JPG">
</p><br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/appletr2.JPG">
</p><br><br>
*Again a slew of articles related to <b>"Apple"</b> by <b>"TechRadar"</b> are shown along with its time stamp and respective image. The user can get the whole news related to a topic by clicking on the respective image. An example is shown below, depicting the action of a user clicking on the image.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/appletrre.JPG">
</p><br><br>
Some more examples are shown below.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/ex1.JPG">
</p><br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task1-%20News/Documentation/ex2.JPG">
</p><br><br>
<b>2. Develop a Tic-Tac-Toe game with Angular JS.<br></b>
A tic tac toe game board is created, there is also a provision to change the size of the board as shown below.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task2-%20Tic%20Tac%20Toe/Documentation/ttthome.JPG">
</p><br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task2-%20Tic%20Tac%20Toe/Documentation/ttt2.png">
</p><br><br>
<b>Code</b>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task2-%20Tic%20Tac%20Toe/Documentation/gridcode.JPG">
</p><br><br>
*Game.mark function marks the players’ symbol on the board. It constantly checks whether any player has won by examining the elements of rows,columns and diagonal, every time  a player makes a mark.It keeps track of each move to determine which player should make the next move.<br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task2-%20Tic%20Tac%20Toe/Documentation/movestrackcode.JPG">
</p><br><br>
Some of the screenshots of the game being played, won or drawn are shown below.<br><br>
<b>Code</b>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task2-%20Tic%20Tac%20Toe/Documentation/wincode1.JPG">
</p><br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task2-%20Tic%20Tac%20Toe/Documentation/ttt3.JPG">
</p><br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task2-%20Tic%20Tac%20Toe/Documentation/tttwon.JPG">
</p><br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task2-%20Tic%20Tac%20Toe/Documentation/tttwon1.JPG">
</p><br><br>
<p align="center">
  <img width="650" src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab2-%20News%20and%20Tic%20Tac%20Toe/Task2-%20Tic%20Tac%20Toe/Documentation/tttdraw.JPG">
</p><br><br>
