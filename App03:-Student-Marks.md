# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
## Basic Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
## Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)     
## Outstanding Features
6. A Mobile phone version of the App which can save, open and edit the student and their marks
7. Add code to display the student grades as a pie chart.

[Adding Student Marks in a Web Page](https://www.youtube.com/watch?v=c5IdbdZGIbg&ab_channel=DerekPeacock)     

[Adding a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram
![App03](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/UMLApp3.png)
### UML: Class Diagram 
![App03](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/ClassDiagramApp3.PNG)
## Testing

### Console Screen Shot
## Add New Student<br>
![App03](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/AddStudentApp3.PNG)

## Add Student Mark<br>
![App03](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/AddStudentMark.PNG)

## Output Student Mark<br>
![App03](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/OutputStudentGrade.PNG)


## Output Stats<br>
![App03](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/OutputStats.PNG)



## Output Grade Profile<br>
![App03](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/OutputGradeProfile.PNG)



### Results of Unit Testing
![App03](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/testsUnit.PNG)

## Evaluation

1. One way to improve this app is to add a graphical user interface, this will make the app more user friendly.
2. Adding a SQL database on the backend will increase scalability and make the database of students non-volatile.
3. Allow the user to remove a student permanently from the database. This can aid in data correction and make the database more flexible.
4. Add features that allow the user to visualise the data e.g. pie charts, flow charts. This will increase the efficiency of data consumption.
5. Add more variables like unique student ID, surnames, Middle names and ages. This will stop duplication errors and help with scalability.

