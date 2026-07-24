**Smart Gas and Fire Detection System**

Trần Minh Khang - SE190771
 Nguyễn Trần Trung Hiếu – SE205047
 Đoàn Văn Đạt - SE205085

**Abstract:** Gas leakage and fire hazards in domestic and industrial environments remain a major safety concern, with delayed detection and inadequate automatic mitigation exacerbating potential damage. This review addresses the design and implementation of an IoT-based safety system that integrates a gas sensor, smoke sensor, flame sensor, an auto shut-off valve controlled via a stepper motor, a water pump for fire suppression, and a SIM (cellular) communication module, all orchestrated by an ESP32 microcontroller. The system monitors gas concentration, smoke levels and flame presence in realtime, triggers automatic responses (valve shut-off, water pump activation), and sends alerts via the SIM/GSM network for remote notification. We review relevant literature, identify gaps in current systems (such as limited domain-specific integration, scalability issues, lack of context-aware decision making), and propose a comprehensive solution addressing both detection and active mitigation. The expected outcome is enhanced safety automation with rapid response, remote monitoring and reduced human intervention.

**1. Introduction**

Gas leakage is a serious problem that may lead to fire accidents, explosions, and health hazards. In many households and industrial environments, gases are commonly used for cooking, heating, and manufacturing processes. If these gases leak and accumulate in closed environments, they may become extremely dangerous.

Traditional gas detection systems usually rely on manual monitoring or standalone alarm devices that may not provide real-time monitoring or automated response mechanisms. With the development of modern technologies, smart monitoring systems can now automatically detect environmental changes and provide immediate warnings.

The advancement of the Internet of Things has enabled the development of intelligent safety systems that integrate sensors, microcontrollers, and communication technologies. These systems allow real-time monitoring of environmental conditions and can automatically trigger safety responses when dangerous situations are detected.

The objective of this project is to design and implement a Smart Gas and Fire Detection System that can monitor gas levels and environmental conditions. When dangerous gas levels are detected, the system activates alarms and ventilation devices to alert users and reduce gas concentration.

**2. Literature Review**

Several studies have been conducted on gas detection systems using sensor technology and microcontrollers. These systems aim to detect harmful gases and provide early warnings to prevent accidents. Gas sensors from the MQ series are commonly used because they are low-cost and effective for detecting combustible gases.

Previous research has demonstrated that integrating gas sensors with microcontrollers allows automatic monitoring and response systems. Such systems can detect gas concentration levels and trigger alarms when the gas level exceeds the safety threshold.

With the integration of IoT technology, modern gas detection systems can provide additional features such as remote monitoring, data analysis, and automated safety mechanisms. These improvements significantly enhance the reliability and efficiency of safety monitoring systems.

**3. Proposed System**

The proposed Smart Gas and Fire Detection System consists of sensors, a microcontroller, and output devices. The sensors continuously monitor environmental conditions and send the collected data to the microcontroller for processing.

The microcontroller analyzes the sensor data and determines whether the gas concentration level is within the safe range. If the gas level exceeds the predefined safety threshold, the system activates the buzzer alarm and ventilation fan.

The system also includes a motion sensor to detect human presence in the environment. This allows the system to provide additional monitoring capabilities and improve safety awareness.

Figure 1. Block Diagram of the Smart Gas and Fire Detection System

![](data:image/png;base64...)

The block diagram illustrates the interaction between sensors, the microcontroller, and output devices. Gas sensors detect gas concentration levels while the motion sensor detects movement in the environment. The microcontroller processes the data and controls the alarm and ventilation devices.

# 4. Hardware Components

The hardware components used in the system include sensors, a microcontroller, and output devices.

The main controller used in this project is the ESP32, which is widely used in IoT applications due to its processing capability and built-in wireless communication features.

Gas detection is performed using MQ series sensors such as MQ3 and MQ7. The MQ3 sensor is capable of detecting alcohol and gas vapors, while the MQ7 sensor is specifically designed to detect carbon monoxide gas, which is harmful to human health.

Motion detection is performed using the HC-SR501, which detects infrared radiation changes caused by human movement. This sensor helps monitor human presence in the environment.

The system also includes a buzzer for audio alarms and a ventilation fan to remove harmful gases when dangerous conditions are detected.

The system uses the following components:

| **Component** | **Function** |
| --- | --- |
| ESP32 | Microcontroller |
| MQ3 Sensor | Detects alcohol and gas |
| MQ7 Sensor | Detects carbon monoxide |
| HC-SR501 | Detects motion |
| Buzzer | Alarm notification |
| Fan | Ventilation |
| Breadboard | Circuit assembly |

# 5. System Flowchart

The operation of the system follows a sequence of processes starting with system initialization. After powering on, the microcontroller initializes all sensors and hardware components.

The sensors continuously monitor environmental conditions and measure gas concentration levels. The collected sensor data are sent to the microcontroller for analysis.

If the detected gas level exceeds the predefined safety threshold, the microcontroller activates the alarm buzzer and turns on the ventilation fan to remove gas from the environment. If no dangerous condition is detected, the system continues monitoring the environment.

Figure 2. Flowchart of the System Operation

**![](data:image/png;base64...)**

The flowchart illustrates the decision-making process used by the system to determine whether to activate the alarm and ventilation system.

# 6. Implementation

The system was implemented using sensors connected to the microcontroller through a breadboard and jumper wires. The MQ3 and MQ7 sensors are connected to analog input pins of the microcontroller to measure gas concentration levels.

The PIR motion sensor is connected to a digital input pin to detect motion in the environment. Output devices such as the buzzer and ventilation fan are connected to digital output pins and controlled by the microcontroller.

The system continuously reads sensor data and compares the measured gas concentration with a predefined threshold value. When the threshold is exceeded, the microcontroller immediately activates the alarm and ventilation system.

# 7. Results and Discussion

The prototype system was tested in a controlled environment to evaluate its performance. Gas from a lighter was released near the MQ3 sensor to simulate a gas leakage scenario.

During testing, the gas sensor successfully detected the presence of gas and triggered the warning system. The buzzer produced an audible alert to warn nearby users, and the ventilation fan was activated automatically to remove gas from the environment.

The results show that the proposed system can effectively detect gas leakage and provide early warnings. The system operates reliably and can be used as a low-cost safety monitoring solution for residential and industrial environments.

# 8 Conclusion

This project presented a Smart Gas and Fire Detection System based on IoT technology. The system integrates gas sensors, motion sensors, and a microcontroller to monitor environmental conditions and detect gas leakage.

The system can automatically activate alarms and ventilation devices when dangerous gas levels are detected. The experimental results demonstrate that the proposed system is effective, reliable, and cost-efficient.

Future improvements may include integrating mobile applications and cloud platforms for remote monitoring and real-time notifications.