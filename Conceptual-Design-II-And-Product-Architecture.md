 # Conceptual Design II And Product Architecture
**2.1 Establishing functions** <br>

Table 6: List of all identified functions<br>

|Sl.No|Functions|
|-|-|
|1.|direction guiding|
|2.|hitting the striker|
|3.|move along the ends of board|
|4.|controlled by player|
|5.|turning on and turning off|
|6.|fitting the bot to the carrom board|
|7.|return to striking position after striking|
|8.|striking with sufficient force|
|9.|rotation for desired position|

***
  ### 2.2 Function Tree 
![Screenshot (29)](https://user-images.githubusercontent.com/59957923/73816581-fa0b2d80-480e-11ea-9e9d-a43299fe651b.png)
Fig 1: Function tree of Carrom Bot


***

 ### 2.3 Function Clustering

![Screenshot (27)](https://user-images.githubusercontent.com/59957923/73816570-f4154c80-480e-11ea-9cab-a762304f4c0d.png)
Fig 2: Function clustering

**2.3.1 Sub systems identified :**
1. Interface unit
2. Positioning unit
3. Striking unit
4. Casing
***

 ### 2.4 Establishing Means - Morphological Chart

![Screenshot (35)](https://user-images.githubusercontent.com/59957923/73913621-81bf6d80-48dd-11ea-845c-ffc933ec192f.png)


Fig 3: Morphological Chart


***

### 2.5 Concept Generation
**2.5.1 Concept 1**

![20200206_143817](https://user-images.githubusercontent.com/59957923/73922260-d91a0980-48ee-11ea-980e-bbf872cf1e62.jpg)

Fig 4: Conceptual Design 1

**2.5.2 Concept 2**

![20200206_131918](https://user-images.githubusercontent.com/59957923/73917230-006bd900-48e5-11ea-9bf7-dfceac2e07a3.jpg)


![20200206_131935](https://user-images.githubusercontent.com/59957923/73917243-0661ba00-48e5-11ea-8982-61d4197bca11.jpg)


Fig 5: Conceptual Design 2

**2.5.3 Concept 3**

![20200206_150059](https://user-images.githubusercontent.com/59957923/73923986-bccb9c00-48f1-11ea-9d06-9cbd58b35c4e.jpg)

Fig 6: Conceptual Design 3

**2.5.4 Concept 4**


![20200206_142349](https://user-images.githubusercontent.com/59957923/73921084-b8e94b00-48ec-11ea-8049-683ddb987e52.jpg)

Fig 7: Conceptual Design 4


***


### 2.6 Concept Selection <br>
**2.6.1 Weightage to objective** <br>

Table 7: Assigned weights to objectives <br>

|Sl No|Objectives|Weightages|
|-|-|-|
|1.|User friendly|6|
|2.|Safety|4|
|3.|Cost|7|
|4.|Portability|5|
|5.|Enough force to strike|8|
|6.|Complexity level|4|

**2.6.2 Pugh Chart** <br>

Table 8: Pugh Chart<br>

|Objectives|Concept 1|Concept 2|Concept 3|Concept 4|
|-|-|-|-|-|
|User friendly|+|+|Datum|-|
|Safety|+|+|Datum|+|
|Cost|++|+|Datum|-|
|Portability|0|0|Datum|+|
|Enough force to strike|+|+|Datum|+|
|Complexity level|-|0|Datum|--|
|+ score|32|25|0|17|
|- score|4|0|0|21|
|Total|28|25|0|-4|

**2.6.3 Justification**

|Concepts|Objectives|Score Given|Justification|
|-|-|-|-|
|Concept 1||||
||User friendly|0|remote is easy to use than mobile app|
||Safety|+|Screw mechanism is safer than Rack and pinion.|
||Cost|++|The parts used are easily available at lower cost.|
||Portability|0|It is equally portable as the datum.|
||Enough force to strike|+|DC motor creates more controlled force than the Stepper motor.|
||Complexity level|-|It is more complex than datum.|
|Concept 2||||
||User friendly|+|Joystick is more user friendly than others.|
||Safety|+|It is safer than datum since wheels are used here|
||Cost|+|It costs lower than datum.|
||Portability|0|It is same as that of datum.|
||Enough force to strike|+|here servo motor is used which develops less force than datum.|
||Complexity level|0|It is same as that of datum.|
|Concept 3||||
|[ _**Datum**_ ]|User friendly|||
||Safety|||
||Cost|||
||Portability|||
||Enough force to strike|||
||Complexity level|||
|Concept 4||||
||User friendly|-|It is equally user friendly as the datum.|
||Safety|+|It is much safer than the datum.|
||Cost|-|The parts are costlier than the datum|
||Portability|+|It is stable and easily portable than the datum.|
||Enough force to strike|+|Spring mechanism creates more force than DC motor used in the datum.|
||Complexity level|--|Working and building is more complex than the datum.|

**2.6.4 Selected Design**

![20200206_143817](https://user-images.githubusercontent.com/59957923/73922260-d91a0980-48ee-11ea-980e-bbf872cf1e62.jpg)

Fig 8: Selected design