# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
*The student should add a full class diagram here*

![Class Diagram](https://github.com/EY22014511/ConsoleApps/blob/master/ConsoleAppProject/App02/ClassDiagram.png)
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace these examples*    
![BMI Calculator](https://github.com/EY22014511/ConsoleApps/blob/master/ConsoleAppProject/App02/Console%20screenshot.png)
![BMI Calculator](https://github.com/EY22014511/ConsoleApps/blob/master/ConsoleAppProject/App02/Console%20screenshot%20imperial.png)    
### Web Screen Shots (12 Marks)
*Please replace these examples*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight (Metric) | 45kg 1.57m | 18 | 18 | ok |
| 02 | Underweight (Metric) | 68kg 1.93m | 18 | 18 | ok |
| 03 | Normal weight (Metric) | 45kg 1.52m | 19 | 19 | ok |
| 04 | Normal weight (Metric) | 90kg 1.93m | 24 | 24 | ok |
| 05 | Overweight (Metric) | 59kg 1.52m | 25 | 25 | ok |
| 06 | Overweight (Metric) | 97kg 1.83m | 29 | 29 | ok |
| 07 | Obese (Metric) | 70kg 1.52m | 30 | 30 | ok |
| 08 | Obese (Metric) | 97kg 1.68m | 34 | 34 | ok |
| 09 | Obese Class 2 (Metric) | 82kg 1.52m | 35 | 35 | ok |
| 10 | Obese Class 2 (Metric) | 97kg 1.57m | 39 | 39 | ok |
| 11 | Obese Class 3 (Metric) | 93kg 1.52m | 40 | 40 | ok |
| 12 | Obese Class 3 (Metric) | 97kg 1.55m | 40 | 40 | ok |
| 13 | Underweight (Imperial) | 7st2lbs 5ft2 | 18 | 18 | ok |
| 14 | Underweight (Imperial) | 10st10lbs 6ft4 | 18 | 18 | ok |
| 15 | Normal weight (Imperial) | 7st2lbs 5ft0 | 19 | 19 | ok |
| 16 | Normal weight (Imperial) | 14st4lbs 6ft4 | 24 | 24 | ok |
| 17 | Overweight (Imperial) | 9st4lbs 5ft0 | 25 | 25 | ok |
| 18 | Overweight (Imperial) | 15st5lbs 6ft0 | 29 | 29 | ok |
| 19 | Obese (Imperial) | 11st1lb 5ft | 30 | 30 | ok |
| 20 | Obese (Imperial) | 15st5lbs 5ft6 | 34 | 34 | ok |
| 21 | Obese Class 2 (Imperial) | 12st2lbs 5ft0 | 35 | 35 | ok |
| 22 | Obese Class 2 (Imperial) | 15st5lbs 5ft2 | 39 | 39 | ok |
| 23 | Obese Class 3 (Imperial) | 14st7lbs 5ft0 | 40 | 40 | ok |
| 24 | Obese Class 3 (Imperial) | 15st5lbs 5ft1 | 40 | 40 | ok |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Add a web app
2. An error message should appear when an invalid input is entered