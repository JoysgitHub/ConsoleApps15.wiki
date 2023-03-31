# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram <br>
![Class Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/SocialNetworkUMLDiagram.PNG)

### UML: Class Diagram <br>

![Class Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/SocialNetworkClassDiagram.PNG)

# Testing 
## App Features
Main Menu <br>

![Class Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/SNmainMenu.PNG)


1. Post Message <br>

![Class Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/SNPostMessage.PNG)

2. Post Image <br>

![Class Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/SNImageMessage.PNG)

3. Remove Post <br>

![Class Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/SNRemovePost.PNG)

4. Display All <br>

![Class Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/SNDisplayAllPost.PNG)

5. Display By Author <br>

![Class Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/SNDisplayByAuthor.PNG)

6. Add Comment <br>

![Class Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/SNCommentPost.PNG)

7. Like Or DislikePosts <br>

![Class Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/SNPostLike.PNG) 
![Class Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/SNPostDislike.PNG)

8. Quit <br>

![Class Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/SNQuit.PNG)




### Black Box Testing

|   | Test              | Data          | Expected                                | Actual                                 | Comments |
|---|-------------------|---------------|-----------------------------------------|----------------------------------------|----------|
| 1 | Remove Post       | PostID=435    | ERROR: Number must be between 1 and MAX | ERROR: Number must be between 1 and 3  | ok       |
| 2 | Display By Author | Author=RANDOM | RETURN TO MAIN MENU                     | RETURNED TO MAIN MENU                  | ok       |
| 3 | Add Comment       | PostID=65342  | ERROR: Number must be between 1 and MAX | ERROR: Number must be between 1 and 3  | ok       |
| 4 | Like              | ToLike=5      | ERROR: Number must be between 1 and 2   | ERROR: Number must be between 1 and 2  | ok       |
| 5 | Dislike           | ToDislike=?   | ERROR: Invalid Number                   | ERROR:INVALID NUMBER!                  | ok       |
| 6 | Main Menu         | Choice=9      | ERROR: Number must be between 1 and 8   | ERROR: Number must be between 1 and 8  | ok       |


## Evaluation 

1. One way to improve this app is to add a Graphical User Interface or Web Version, this will increase the usabilty of the application.
2. Add a permanent SQL database, this will allow the users to come back to their posts.
3. Add Features like messaging that will allow users to communicate, this will increase it functionality.
4. Allow users to create accounts and login, this will seperate user access and increase security.
5. Allow users to attach real Image files with .jpg, .JPEG, .PNG, .PNG extensions instead of just text.


