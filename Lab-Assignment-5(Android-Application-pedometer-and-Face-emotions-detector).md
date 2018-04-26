# Lab Assignment 5

<i> Name : Sadanand Kallakuri<br>
    Class id : 18<br></i>
<hr><br>
<h2><u><b>Part-1:</u></b> Step Counter App<br></h2>
<h3><b>Pedometer:</b><br><br></h3>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/pedo.jpg"  height="500"/></div><br><br>
*A pedometer is a device, usually portable and electronic or electromechanical, that counts each step a person takes by detecting the motion of the person's hands or hips. Because the distance of each person's step varies, an informal calibration, performed by the user, is required if presentation of the distance covered in a unit of length (such as in kilometers or miles) is desired, though there are now pedometers that use electronics and software to automatically determine how a person's step varies. Distance traveled (by walking or any other means) can be measured directly by a GPS receiver.<br>
<h3><b>Objective:</b></h3>
1.The main activity should display a simple UI.<br>
2.When a user clicks on start pedometer, moves around the app should count the steps. When the stop pedometer button is clicked the count should stop irrespective of motion.<br>
3.Create the activity_main.xml file.<br>
4.Follow the TODO instructions given in the MainActivity.java file.<br><br>
<b>Description:</b><br>
For this application, we have already been provided with source code,to which some lines of code has been added to make the app functional.
* Below image shows the home page of the pedometer appplication.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/stepsint.jpeg"  height="500"/></div><br><br>
*As we can see two buttons have been provided, one each for starting the count and stopping the count. The user can start his step count by hitting on the <b>START COUNT</b> button,then the application will start counting our steps, till the user hits on <b>STOP COUNT</b>.<br>
* The working screenshots of the application are shown below.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/steps1.jpeg"  height="500"/></div><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/steps2.jpeg"  height="500"/></div><br><br>



<h2><u><b>Part-2:</u></b> Facial Features<br></h2>
<h3><b>Objective:</b></h3>
Create  a  mobile  application  with  the  following  requirements. The  application  should  have  good UI/UX.<br>
1.Create an app that recognizes the facial features in a given picture and gives details about the  status  of  their  eyes  and  smile  etc.<br>
2.Represent the results obtained in interesting views and layouts.<br>
<b>Description:</b><br><br>
For this application, I have used the Microsoft Cognitive Face Api, to recognize the facial features in a given picture along with many other interesting details.<br>
*<b>Microsoft Face API</b><br>
<code>https://westcentralus.api.cognitive.microsoft.com/face/v1.0</code><br>
*This API can also be used for detecting one or more faces in an image and get back face rectangles where the faces are, along with some machine learning-based predictions for facial features such as Age,Emotion,Gender,Pose, Smile, and Facial Hair. Also it can be used for face identification, similar face search and face grouping. For this application only the face detection feature has been used.<br>
*Below image shows the welcome page of the application.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/apphome.jpeg"  height="500"/></div><br><br>
*As shown above, there are three buttons, a image view and a text view. The image view will be populated by the image user selects and the text view will be populated by the details that have been extracted by the api from the user provided image. The user can choose his image by cliking on select image button and after selecting it he can fetch details by clicking on detect button.<br>
*Here the user has two options to select an image i.e. by either choosing a pic from the gallery or clicking a live picture using the camera, as shown below.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/appopt.jpeg"  height="500"/></div><br><br>
*Below image shows the behavior of the application when we provide it with a smiling kid pic.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/smile.jpeg"  height="500"/></div><br><br>
*As we can see from the above pic, our application has detected that the kid is happy in this picture(Happiness: 1.00000). This application also gives us interesting details about the kid, such as age, gender,makeup,accessories etc.<br>
*Below image shows the behaviour of the application when we provide it with a angry man's pic.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/anger2.jpeg"  height="500"/></div><br><br>
*As we can see from the above pic, our application has detected that the guy is angry in this picture(Anger: 1.00000). This application also gives us interesting details about the man, such as age, gender,makeup,accessories etc.<br>
*Below image shows the behaviour of the application when we provide it with a surprised kid's pic.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/surprise1.jpeg"  height="500"/></div><br><br>
*As we can see from the above pic, our application has detected that the kid is surprised in this picture(Surprise: 1.00000). This application also gives us interesting details about the kid, such as age, gender,makeup,accessories etc.<br>
*Below image shows the behaviour of the application when we provide it with a sad man's pic.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/roncry.jpeg"  height="500"/></div><br><br>
*As we can see from the above pic, our application has detected that the man is sad in this picture(Sadness: 0.737000). This application also gives us interesting details about the kid, such as age, gender,makeup,accessories etc.<br>
* Some other working screenshots of the application are shown below.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/ronsmile.jpeg"  height="500"/></div><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/anger2.jpeg"  height="500"/></div><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/sad1.jpeg"  height="500"/></div><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/CS5590Web/blob/master/Lab5-%20Pedometer%20and%20Emotion%20Detection/Documentation/avengers.jpeg"  height="500"/></div><br><br>


    





