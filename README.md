# Teleoperated_Torso

### Brief Description
---------------------

Robotic torso controlled wirelessly via a vr headset

### Table Of Contents
---------------------
* [Problem Statement / Goal](#Problem-Statement)
* [Design Overview](#Design-Overview)
* [Frame](#Frame)
* [Electronics](#Electronics)
  * [List of Components](#List-of-Components)
  * [Power System Overview](#Power-System-Overview)
  * [Power System Block Diagram](#Power-System-Block-Diagram)
  * [Logic System Overview](#Logic-System-Overview)
  * [Logic System Block Diagram](#Logic-System-Block-Diagram)
  * [Electronics Photos](#Electronics-Photos)
* [Software](#Software)
  * [Software Overview](#Software-Overview)
  * [Unity Code](#Unity-Code)
  * [Arduino Code](#Arduino-Code)

### Problem Statement / Goal
----------------------------

My inspiration for this project comes from space. Astronauts aboard the ISS need to complete spacewalks to do required maintenance and updates to the station. There are however a couple problems with space walks, they are very physically demanding, take a long time, and increase the astronauts exposure to radiation. The goal of this project is to make a robot that can complete the space walk while being controlled by an astronaut inside the station, or from ground control. 

### Design Overview
-------------------

The design of this robotic teleoperated torso (RTT) consists of two arms and a head. The robot is controlled using a stand alone vr headset and is designed to mimic the movements of the person using the headset. For example, if the user extends their right arm out in front of themselves, the robot should, with minimal latency, also extend its right arm out in front of itself.

## Frame

The frame for the robot was designed entirely in Onshape and 3D printed using PLA. There are 6 parts: The Body, Camera Mount, Left Bicep, Right Bicep, Left Forearm, and Right Forearm. The proportions for the design match my personal proportions scaled by a factor of 0.4. Picture of the frame are shown below.

Picture of the frame

## Electronics

#### List of Components:
------------------------

- Arduino UNO R4 Wifi
- Buck Converter (8-40V input, 12V 6A output)
- Bus Servo Adapter
- Li-Po Battery (3300mAh, 50C, 14.8V)
- PCA9685 Servo Driver
- Serial Bus Servo x2
- UBEC (8A, 15A peak)
- 20kg Digital Servo x6
- XT60 Switch

#### Power System Overview
--------------------------

The main power supply is a 14.8V Li-Po battery. The 14.8V line runs directly through a heavy duty XT60 switch to allow for easy toggling of the power system. It is then split creating to sides, a lower voltage 6V side and a higher voltage 12V side. This is to correctly power the different components with the needed voltages. For example, the digital servos require 6V to run while the serial bus servos require 12V.

12V Side: A buck converter is used to step down the voltage from 14.8V to 12V. Then the output is split to power the bus servo adapter and the Arduino UNO R4 Wifi.\
6V Side: A UBEC is used to lower the voltage from 14.8V to 6V. The 6V is then wired to the screw terminal of the servo driver board and is used to power the servos.\
5V line: The Arduino has internal components that lower the input voltage from 12V to 5V. The 5V output from the arduino is connected to the servo driver to power the boards logic.

#### Power System Block Diagram
-------------------------------

<img width="850" height="517" alt="image" src="https://github.com/user-attachments/assets/ae96e4f4-f1a4-4ccd-a7af-852fc6ed5d20" />

#### Logic System Overview
--------------------------

The microcontroller running the RTT is an Arduino R4 WIFI. The Arduino connects to Unity over WIFI. Unity gives the Arduino the already calculated joint angles. Then the Arduino converts those joint angles into signals (PWM for the digital servos and Serial Commands for the Serial Bus Servos) and sends those signals to the correct driver to move the servos. The PCA9685 Servo Driver connects to the arduino using an I2C line, and the Bus Servo Adapter connects to the Arduino using a UART line.

#### Logic System Block Diagram
-------------------------------

<img width="430" height="374" alt="image" src="https://github.com/user-attachments/assets/df1da4d7-ab91-4585-bb6e-c4cda1c88b62" />

#### Electronics Photos
----------------------

photos

## Software

#### Software Overview
----------------------

When turned on the code stored on the Arduino automatically starts running. It begins by connecting to the internet and securing an IP address, then it waits for unity to send in data. Next Unity connects to the VR headset through Meta Quest Link, a built in feature of Meta Quest headsets that connects the stand alone VR headset to a computer. Once Unity is connected the code is run. The Unity code continuously collects the positioning data from the VR headset and converts it into joint angles, then those angles are sent over WIFI to the Arduino. Now that the Arduino has incoming data, it decodes that data packets, maps the angles to the correct signals for which servos are being used, and sends out the signals to the driver boards. 

#### Unity Code
---------------

Unity's code is broken into multiple code files. DataHandler, NeckCalc, RightArmCalc, LeftArmCalc (not currently implemented), and Webcam.

DataHandler: Connects to the arduino using wifi, sends data to the arduino, and collects incoming data from the arduino.

DataHandler starts by using the Arduinos established IP address (manually inputed) to set up a connection through the Wifi router. Next it sets the frequency to send data to 20 hertz. Then DataHandler creates a slider from 0 to 180 assigned to the third servo's angle which is used as a test pin to test servos with manual control. Next the code sets up a UpdClient so that it can send data out through update packets. Now everything is set up for the code to process and send out the data. To do this it first pulls in the angles calculated in the other code files. Then it calls two functions, HandleOutgoingData(), and HandleIncomingData(). HandleOutgoingData() begins by comparing all the joint angles to the previous cycles angles to see if any changed, and by starting a send timer. Every cycle if the data changes or the time since the last send has been greater than 1/20 seconds, then the code proceeds to place all the joint angles into a string separated by letters going in alphabetical order, for example "{neckYawAngle}a{neckPitchAngle}b...". Finally using the UpdClient the function encodes the string into bytes and sends it to the arduino. HandleIncomingData() is not used yet in this project. The function however, checks if there is data from the arduino, decodes it, checks if anything was lost, then cleans up the network.

NeckCalc: Uses the positioning data of the VR headset to calculate joint angles for the camera mount

NeckCalc begins by tracking a vector that points straight of the front of the headset. The vector is defined using euler angles and is collected using a built in function of Unity's XR interaction toolkit. Only the pitch and yaw angles are used which avoids cases of gimbal lock. The pitch and yaw angles are then mapped to the servo angles using basic math. 

RightArmCalc and LeftArmCalc: Uses the positioning data of the respective VR controller to calculatie joint angles for the arms






#### Arduino Code
-----------------


