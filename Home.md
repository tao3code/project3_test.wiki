Welcome to the project3_test wiki!
# What is this?
There is a robot, and this is its software. We will introduce the hardware first, before we discuss the  software.

![That's it](https://github.com/tao3code/stuff/blob/master/robot.jpg)

That is the robot, this is a prototype. Please forget the 'J' pipe at the buttock, a seat is missing.

# Overview
The robot is designed to help people walking. It is pneumatic, driven by an air compressor. This kind of propulsion system has advantages for motive force, cost price, and is easy for mechanics design. Leave the control problems to the software.

## How to get the robot
Please wait, not ready for supply yet....

Maybe we should build an emulator first. 
## About the name
Name is not important, the important thing is how to make it working...
# Hardware
Hardware is the mechanical structure, pneumatic system and electrical circuit of the robot。
## Mechanical Structure
The robot is just simply some metal pipes connected by bearings, like bones and joints. There is always an air cylinder between two linked pipes, like muscle. The cylinder set the metal bones in motion, when its piston rod is pulled by compressed air.

![That's it](https://github.com/tao3code/stuff/blob/master/motion.gif)

## Pneumatic System
An air compressor is the source of motive force for all cylinders. And each cylinder is controlled by a solenoid valve.

![That's it](https://github.com/tao3code/stuff/blob/master/compressor.jpg) 

That is the air compressor.

The solenoid valve is off by default, and its output air gate is selected by 2 electromagnets.
So that wen can control the cylinder by electrical circuit. 

![That's it](https://github.com/tao3code/stuff/blob/master/Pneumatic.jpg) 

That how does the pneumatic system works: the cylinder rode is pushed by compressed air, its direction is controlled by solenoid valve. The compressor generates compressed air. 

The robot has 12 air cylinders. Each cylinder can be charged back or forth, its length and speed are measured by a cylinder controller. The cylinder controller controls a solenoid valve, too.

![That's it](https://github.com/tao3code/stuff/blob/master/cylinder.jpg) 

That is a cylinder controller mounted on a cylinder.



## Electrical System
An interface board, with a 12V-10A DC powes the hole system, controls the air compressor. It also has an air sensor, a voltage sensor and a gyroscope. An USB-A is the input/output port of the robot.

![That's it](https://github.com/tao3code/stuff/blob/master/ifbord.jpg)

That is the interface board, we are testing the air sensor.

Interface board and all of the cylinder controllers are connected to the bus, 

## Summary
Actually, the robot is just a combination of many devices, each device can be accessed and controlled individually, It is the software's responsibility to use these devices and perform walk motions.

User can send _**Operation Command**_ to its USB or serial port, to do these jobs: Charge one of the cylinders, read its length and speed; Turn on/off compressor; Get current pressure; Get current voltage; get current gyroscope.

_**Operation Commands**_ is defined by [firmware](https://github.com/tao3code/project3_test/wiki/Firmware-and-Schematic)
## Todo:
We can not afford to build more robots, and the prototype still need improvement. It is possible to use an emulator, but where it is?
# Software
You can [get source code and build](https://github.com/tao3code/project3_test/wiki/Build-then-Test) the software by your own.

The software need to check the robot all the time, and send right Operation Command, to make robot work. To make such many things together, the software must have its 'framework'. Besides, we have a basic problem and a 'scientific' problem: 1, hardware should be operated in right way; 2, robot needs to work in smart way. So rest of the code is divide into infrastructure part and algorithm part. 

![That's it](https://github.com/tao3code/stuff/blob/master/framework.jpg)

That is the topology of software.

## framework
In a programmer's view, this is daemon-client style. We use client to send commands, the daemon processes them with its command system and return some information.
The daemon does real jobs, without UI, working background, client runs under linux shell now. Someday when we need to run under some kind of window system, just update client.
## Infrastructure
Calculate prerequisite before device operation and check result, make sure hardware is OK.
## Algorithm




  
