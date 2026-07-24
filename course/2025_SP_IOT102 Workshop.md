![](data:image/png;base64...)![](data:image/png;base64...)

https://aita-lab.github.io

**INTERNET OF THINGS**

**(IOT102)**

1

![](data:image/png;base64...)**SYLLABUS**

•Edx learning (online learning at home): •https://learning.edx.org/course/course v1:CurtinX+IOT1x+2T2018/home •https://learning.edx.org/course/course v1:CurtinX+IOT2x+2T2018/home •Lab:

•Tinkercad (individually at home)

•Practice with IOT KIT (group in class) •Final Project

![](data:image/png;base64...)https://aita-lab.github.io

2

![](data:image/png;base64...)**ASSESSMENT**

•Active learning 10% •Presentation 10% •2x Progress Tests 10% •2x On-going Project Assessments 30% •Final Project Presentation 20% •Final Exam 20%

![](data:image/png;base64...)https://aita-lab.github.io

3

![](data:image/png;base64...)**IOT KIT + SOFTWARE**

•Arduino board + USB cable

•Arduino IDE: https://www.arduino.cc/en/software •IoT KIT

•Advanced components

![](data:image/png;base64...)https://aita-lab.github.io

4

![](data:image/png;base64...)**LABS**

•Fundamental Labs downloaded from Syllabus •Student simulates each Lab in Tinkercad at home

![](data:image/png;base64...)https://aita-lab.github.io

•Student draws the Block diagram and Flowchart for each lab •Students work in group to wire components, compile code and upload to Arduino Uno

→ Active Learning

•Advanced Labs: How to use advanced components, in order to implement the Final project

•Students work in group to prepare Presentation + Demo at least one main advanced component which is going to use in Final Project

5

![](data:image/png;base64...)**DESCRIPTION**

Using Arduino Uno to blink the external LED

![](data:image/png;base64...)https://aita-lab.github.io

6

![](data:image/png;base64...)**BLOCK DIAGRAM ![](data:image/png;base64...)**

**![](data:image/png;base64...)**https://aita-lab.github.io

7

![](data:image/png;base64...)**SCHEMATIC**

**![](data:image/png;base64...)**https://aita-lab.github.io

![](data:image/png;base64...)![](data:image/png;base64...)8

![](data:image/png;base64...)**FLOWCHART ![](data:image/png;base64...)**

**![](data:image/png;base64...)**https://aita-lab.github.io

9

![](data:image/png;base64...)**SKETCH**

**![](data:image/png;base64...)**https://aita-lab.github.io

*// the setup function runs once when you press reset or power the board* ![](data:image/png;base64...)

void **setup**() {

*// initialize digital pin LED\_BUILTIN as an output.*

pinMode(LED\_BUILTIN, OUTPUT);

}

*// the loop function runs over and over again forever*

void **loop**() {

digitalWrite(LED\_BUILTIN, HIGH); *// turn the LED on (HIGH is the voltage level)* delay(1000); *// wait for a second*

digitalWrite(LED\_BUILTIN, LOW); *// turn the LED off by making the voltage LOW* delay(1000); *// wait for a second*

}

10

![](data:image/png;base64...)![](data:image/png;base64...)

https://aita-lab.github.io

![](data:image/png;base64...)11

![](data:image/png;base64...)https://aita-lab.github.io ![](data:image/png;base64...)

![](data:image/png;base64...)12

![](data:image/png;base64...)![](data:image/png;base64...)

https://aita-lab.github.io

![](data:image/png;base64...)13

**PROGRESS TEST 1 ![](data:image/png;base64...)**https://aita-lab.github.io ![](data:image/png;base64...)

•The students are required to design a system that implements at least three different input devices, three different output devices mentioned above, and at least one wireless communication (Wifi, Bluetooth, LoRa), with UI (Web app or Mobile app)

•The system has the following requirements:

•Read data from sensors

•Process the collected data

•Display/Visualize data in a display device or web/mobile app

•Control the actuators manually or automatically according to the processed data

14

![](data:image/png;base64...)**PROGRESS TEST 2** •Multiple Choice Questions in LMS

![](data:image/png;base64...)https://aita-lab.github.io

•PT2 preparation: Using Ai tools, input the suggested prompts to review your understanding:

•20 MCQs with answers about Arduino Uno

•10 MCQs with answers about temperature sensor LM35 •10 MCQs with answers about the ultrasonic range finder SRF05

•10 MCQs about interrupt in Arduino Uno

•10 MCQs about PWM in Arduino Uno

•MCQs about 7-segment LED

•MCQs about LCD1602

•…

•*Attach the Lab, and input prompt:* "MCQs for the attachment"

15

![](data:image/png;base64...)**FINAL PROJECT REQUIREMENTS**

•Wireless communications: Wifi/Bluetooth/LoRa •Read data from sensors

•Process the collected data

![](data:image/png;base64...)https://aita-lab.github.io

•Display/Visualize data in display device or web/mobile app •Control the actuators manually or automatically according to the processed data

•Interface: web app or mobile app

16

**FINAL PROJECT PLAN ![](data:image/png;base64...)**https://aita-lab.github.io ![](data:image/png;base64...)

![](data:image/png;base64...)17

**ON-GOING PROJECT ASSESSMENT ![](data:image/png;base64...)**https://aita-lab.github.io ![](data:image/png;base64...)

•On-going project assessment 1: Students (in groups) present Key Features, Block diagrams, flowcharts of their Final Project

•On-going project assessment 2: Students (in groups) present Key Features, Block diagram, Flowchart, Project demonstration

Final project report preparation: use Overleaf for professional report presentation:

https://drive.google.com/drive/folders/1e5jCUV8n-ijic S7\_oqdjbAuEQmkZVL8?usp=drive\_link

18

**FINAL PROJECT RUBRICS ![](data:image/png;base64...)**https://aita-lab.github.io ![](data:image/png;base64...)

| **#**  **1** | **Evaluation criteria**  Final report document | **Descriptions**  Assessment of the submitted final report | **Max.**  **points**  15 |
| --- | --- | --- | --- |
| **2** | Presentation | Evaluation of the oral presentation | 15 |
| **3** | Block diagram | Analysis of the operational principle of the system depicted in the diagram | 15 |
| **4** | Flowchart | Evaluation of the system programming depicted in the flowchart | 15 |
| **5** | Demonstration | Assessment of how well the system operates according to the intended design | 20 |
| **6** | Q&A | Evaluation of students' comprehension of their project's execution | 20 |
|  | **Total (in scale 100)** |  | **100** |

*\*Student contribution*

*![](data:image/png;base64...)*19

![](data:image/png;base64...)![](data:image/png;base64...)

https://aita-lab.github.io

**Arduino and NodeMCU-Based Smart Soil Moisture Balancer with IoT Integration**

**https://drive.google.com/file/d/1ejjs8NAGjzH5FUaSuIqwa-v-l\_0CYoLZ/view?usp=drive\_link**

20

**BLOCK DIAGRAM ![](data:image/png;base64...)**https://aita-lab.github.io ![](data:image/png;base64...)

![](data:image/png;base64...)21

**CIRCUIT SCHEMATIC - HARDWARE INTERFACING** ![](data:image/png;base64...)

**![](data:image/png;base64...)**https://aita-lab.github.io

![](data:image/png;base64...)22

![](data:image/png;base64...)https://aita-lab.github.io ![](data:image/png;base64...)![](data:image/png;base64...)

23

**PROGRAMMING FLOWCHART ![](data:image/png;base64...)**https://aita-lab.github.io ![](data:image/png;base64...)

![](data:image/png;base64...)24

![](data:image/png;base64...)**VIDEO DEMO**

**![](data:image/png;base64...)**https://aita-lab.github.io

•https://drive.google.com/file/d/1hd5tEJtZAGUE3RBJLUPVWo 7fSht9hHnD/view

•https://drive.google.com/file/d/1iUIBFzWAiSyFNIhoJP 23ijxHJ3CwYPJ/view

25