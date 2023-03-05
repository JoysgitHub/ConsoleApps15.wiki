# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
![Activity Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/classDiagramDistanceConverter.png)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*
![Activity Diagram](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/DistanceCOnverterClassDiagram.PNG)


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data.<br>
![Screen Shot](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/distanceConverterValid.PNG)
### Screen Shot 2 
Entering an invalid distance. 
This shows a user entering an invalid number (a negative number and a number containing letters and symbols)
and the system displays an error message and prompts the user to enter again.<br>
![Screen Shot](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/distanceConverterInValid.PNG)
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 6 then entering 7 leads to an error message and a repeated request for a choice.<br>
![Screen Shot](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/distanceConverterInValidUnit.PNG)
### Screen Shot 4
Screen shots showing that the outstanding features are working.<br>
![Screen Shot](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/distanceConverterOutstanding.PNG)

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*


### Valid Black Box For Feet
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Feet to Kilometers | Feet = 1000 | 0.30|0.30  | ok|
| 02 | Feet to Miles | Feet = 1000  | 0.19 | 0.19 |ok |
| 03 | Feet to Metres | Feet = 1000 |304.80 | 304.80 | ok|
| 04 | Feet to Centimeters| Feet = 1000 | 30480.00 | 30480.00 | ok|
| 05 | Feet to Milimeters| Feet = 1000 | 304800.00 | 304800.00 |ok |
| 06| Kilometers to Feet | Kilometers = 100 | 328083.99 | 328083.99 | ok|
| 07 |Miles to Feet | Miles = 1 | 5280.00 | 5280.00 | ok|
| 08 |Metres to Feet | Metres = 1000 | 3280.84 | 3280.84 |ok |
| 09 |Centimeters to Feet | Centimeters = 1000 | 32.80 |32.80  | ok|
| 10 |Milimeters to Feet | Milimeters = 1000 | 3.28 |3.28  |ok |

### Valid Black Box For Meters
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Metres to Kilometers | Metres = 1000 | 1.00|1.00  | ok|
| 02 | Metres to Miles | Metres = 1000  | 1000 | 1000 |ok |
| 03 | Metres to Feet | Metres = 1000 |3280.84 | 3280.84 | ok|
| 04 | Metres to Centimeters| Metres = 1000 | 100000.00 | 100000.00 | ok|
| 05 | Metres to Milimeters| Metres = 1000 | 1000000.00 | 1000000.00 |ok |
| 06| Kilometers to Metres | Kilometers = 100 | 100000.00 | 100000.00 | ok|
| 07 |Miles to Metres | Miles = 1 | 1609.35 | 1609.35 | ok|
| 08 |Feet to Metres | Feet = 1 | 0.30 | 0.30 |ok |
| 09 |Centimeters to Metres | Centimeters = 1000 | 10.00 | 10.00  | ok|
| 10 |Milimeters to Metres | Milimeters = 1000 | 1.00 |  1.00  |ok |

### Valid Black Box For Miles
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Kilometers | Metres = 1000 | 1609.35 |1609.35  | ok|
| 02 | Miles to Metres | Metres = 1000  | 1609344.00 | 1609344.00 |ok |
| 03 | Miles to Feet | Miles = 1000 |5280000.00 | 5280000.00 | ok|
| 04 | Miles to Centimeters| Metres = 1 | 160935.00 | 160935.00 | ok|
| 05 | Miles to Milimeters| Metres = 1 | 1609350.00 |1609350.00 |ok |
| 06| Kilometers to Miles | Kilometers = 1 | 0.62 | 0.62 | ok|
| 07 |Metres to Miles | Metres = 1000 |0.62 | 0.62 | ok|
| 08 |Feet to Miles | Feet = 100 | 0.02 | 0.02 |ok |
| 09 |Centimeters to Miles | Centimeters = 10000 | 0.06 | 0.06  | ok|
| 10 |Milimeters to Miles | Milimeters = 100000 |  0.06 |   0.06  |ok |


### Valid Black Box For Kilometers
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Kilometers to Feet | Kilometers = 1 | 3280.83|3280.83  | ok|
| 02 | Kilometers to Miles | Kilometers = 1  | 0.62 | 0.62 |ok |
| 03 | Kilometers to Metres | Kilometers = 1 |1000 | 1000 | ok|
| 04 | Kilometers to Centimeters| Kilometers = 1 | 100000 | 100000 | ok|
| 05 | Kilometers to Milimeters| Kilometers = 1 | 1000000 | 1000000 |ok |
| 06| Feet to Kilometers | feet = 100 | 0.03 | 0.03 | ok|
| 07 |Miles to Kilometers  | Miles = 100 | 160.93 | 160.94 | ok|
| 08 |Metres to Kilometers  | Metres = 100 | 0.10 | 0.10 |ok |
| 09 |Centimeters to Kilometers | Centimeters = 1000 | 0.01 |0.01  | ok|
| 10 |Milimeters to Kilometers | Milimeters = 10000 | 0.01 | 0.01 |ok |

### Valid Black Box For Centimeters
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Centimeters to Feet | Centimeters  = 100000 | 3280.84|3280.84  | ok|
| 02 | Centimeters to Miles | Centimeters  = 100000  | 0.62 | 0.62 |ok |
| 03 | Centimeters to Metres | Centimeters  = 100000 |1000 | 1000 | ok|
| 04 |  Centimeters to Kilometers | Centimeters = 100000 | 1.00 | 1.00 | ok|
| 05 | Centimeters to Milimeters| Centimeters = 100000 | 1000000 | 1000000 |ok |
| 06| Feet to Centimeters| feet = 1 | 30.48 | 30.48 | ok|
| 07 |Miles to Centimeters| Miles = 1 | 160935.00 | 160935.00 | ok|
| 08 |Metres to Centimeters| Metres = 1 | 100 | 100 |ok |
| 09 |Kilometers to Centimeters| Centimeters = 1 | 100000 | 100000 | ok|
| 10 |Milimeters to Centimeters| Milimeters = 100 | 10.00 | 10.00 |ok |

### Valid Black Box For Milimeters
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Milimeters to Feet | Milimeters  = 10000 | 32.80| 32.80  | ok|
| 02 | Milimeters to Miles | Milimeters  = 100000  | 0.06 | 0.06 |ok |
| 03 | Milimeters to Metres | Milimeters  = 10000 | 10.00 | 10.00 | ok|
| 04 |  Milimeters to Kilometers | Milimeters  = 10000 | 0.01 | 0.01 | ok|
| 05 | Milimeters to Centimeters| Milimeters  = 10000 | 10000.00 | 10000.00 |ok |
| 06| Feet to Centimeters| feet = 1 | 30.48 | 30.48 | ok|
| 07 |Miles to Centimeters| Miles = 1 | 160935.00 | 160935.00 | ok|
| 08 |Metres to Centimeters| Metres = 2 | 1200.00 | 1200.00 |ok |
| 09 |Kilometers to Centimeters| Kilometers = 0.002 | 200.00 | 200.00 | ok|
| 10 |Milimeters to Centimeters| Milimeters = 100 | 10.00 | 10.00 |ok |




### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | Kilometers = 32.00m | Error Message & repeat| Error Message & repeat  | ok|
| 02 | Invalid distance | Kilometers = -432 | Error Message & repeat | Error Message & repeat |ok |
| 02 | Invalid distance | Kilometers = ???32 | Error Message & repeat | Error Message & repeat |ok |
| 03 | Invalid unit choice | choice = 543 | Error Message & & repeat | Error Message & & repeat | ok |
| 04 | Invalid unit choice | choice = ???| Error Message & & repeat | Error Message & & repeat | ok |
| 05 | Invalid unit choice | choice = a| Error Message & & repeat | Error Message & & repeat | ok |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Add more distance units to make it more useful.
2. Add a graphical user interface to make it more user friendly.
3. Allow the user to decide if they want to how many digits they want after the decimal point, to improve accuracy.
4. Allow the user to return to the main menu after the user exits the app.
5. Allow users to enter powers of number to calculate large numbers, to improve usability 

