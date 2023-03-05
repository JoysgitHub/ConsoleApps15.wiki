# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

7.Childrens BMI in Percentile
| Condition | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | 1st to 4th |
| Normal      | 5th to 84th |
| Overweight  | 85th to 94th  |
| Obese  | 95th to 100th  |


## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
![Imperial BMI Units](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/classDiagramBMI.png)
### UML Class Diagram (10 Marks)
![Imperial BMI Units](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMIClassDiagram.PNG)


## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    


![BMI Calculator](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMIValid.PNG)    
###Child BMI Calculator


### BMI Chart Used<br>
![BMI Calculator](https://github.com/JoysgitHub/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMIChildValid.PNG)    
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box tests for Metric Unit (height:Cm, Weight:Kg)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 193, weight = 45.5 | BMI = 12 |  12.22  | OK |
| 02 | Underweight max | height = 182.8, weight = 61.4 | BMI = 18 |  18.37 | OK |
| 03 | Healthy min | height = 154.9, weight = 45.5  | BMI = 18 | 18  | OK |
| 04 | Healthy max | height = 162, weight = 65 | BMI = 24 | 24.8 | OK |
| 05 | Overweight min | height = 154, weight = 63  | BMI = 25  | 25  | OK |
| 06 | Overweight max | height = 167.6, weight = 81.8| BMI = 29  | 29 | OK |
| 05 | Obese I min | height =152.4, weight = 70.5  | BMI = 30  |  30.35 | OK |
| 06 | Obese I max | height = 152.4, weight = 79.5 | BMI = 34  |  33.92 | OK |
| 09 | Obese II min | height = 152.4, weight = 81.8 | BMI = 35 |  35.22  | OK |
| 10 | Obese II max | height = 182.8, weight = 95.5 | BMI = 39  | 39 | OK |
| 11 | Obese III min | height = 152.8, weight = 95.2 | BMI = 41 | 41 | OK |
| 12 | Obese3 III| height = 182.8, weight = 97.7 | BMI = 42 | 42 | OK | 

### Black Box tests for Imperial Unit (height:feet;inches, Weight:pounds)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 6'4", weight = 100 lbs | BMI = 12 |  12.17  | OK |
| 02 | Underweight max | height = 6'4", weight = 150 lbs | BMI = 18 |  18.26 | OK |
| 03 | Healthy min | height = 6'3", weight = 150 lbs  | BMI = 18 | 18.75  | OK |
| 04 | Healthy max | height = 5'0", weight = 125 lbs | BMI = 24 | 24.41 | OK |
| 05 | Overweight min | height = 5'0", weight =  155 lbs  | BMI = 25  |25  | OK |
| 06 | Overweight max | height = 5'0", weight = 150 | BMI = 29  | 29.29 | OK |
| 05 | Obese I min | height = 5'0", weight =  155  | BMI = 30  | 30.27  | OK |
| 06 | Obese I max | height = 5'0", weight =  175 lb | BMI = 34  |  34.17 | OK |
| 09 | Obese II min | height = 5'1", weight =  180 lb | BMI = 35 |  35.15  | OK |
| 10 | Obese II max | height = 5'1", weight =  200 lb | BMI = 39  | 39.06 | OK |
| 11 | Obese III min | height = 5'0", weight = 205lb | BMI = 40 | 40.03 | OK |
| 12 | Obese III max | height = 5'0", weight = 215 | BMI = 42 | 41.98 | OK |

### Child BMI Testing
### Black Box tests for Metric Unit (height:Cm, Weight:Kg)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight | Age = 12, height = 150, weight = 20 |  Percentile=1-4th |  1-4th  | OK |
| 02 | Healthy | Age = 12 height = 150, weight = 35  | Percentile=5th | 5th  | OK |
| 03 | Overweight  | Age = 12 height =  150, weight =  60  | Percentile=85th|  85th  | OK |
| 04 | Obese |Age = 12 height =150.4, weight = 70.5  | Percentile=95th  |  95th | OK |

### Black Box tests for Metric Unit (height:feet;inches, Weight:pounds)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight | Age = 12, height = 4'11", weight = 97.00 |  Percentile=1-4th |  1-4th  | OK |
| 02 | Healthy | Age = 12 height = 4'11", weight = 169.75 | Percentile=5th | 5th  | OK |
| 03 | Overweight  | Age = 12 height =  4'11", weight =  132.27  | Percentile=85th|  85th  | OK |
| 04 | Obese |Age = 12 height =4'11", weight = 154.32  | Percentile=95th  |  95th | OK |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid Weight | Kg = 75.00kg | Error Message & repeat| Error Message & repeat  | ok|
| 02 | Invalid Height| Cm = -54 | Error Message & repeat | Error Message & repeat |ok |
| 02 | Invalid Weight| Lbs = ??? | Error Message & repeat | Error Message & repeat |ok |
| 03 | Invalid unit choice | choice = 4 | Error Message & & repeat | Error Message & & repeat | ok |
| 04 | Invalid unit choice | choice = ???| Error Message & & repeat | Error Message & & repeat | ok |
| 05 | Invalid unit choice | choice = k| Error Message & & repeat | Error Message & & repeat | ok |


*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
1. Add more BMI variaibles like Ethnicity, age, gender and how active the user is. This will increase the accuracy of the program.
2. Add a graphical user intergace to increase the usability of the application.
3. Give the user option to calculate another BMI using loops.
4. Add more units of measurements for the weight and height. This increase the usefulness of the program for everyone.
5. Allow the user to return to the main menu after exiting the BMI calculator.