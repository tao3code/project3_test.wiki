Welcome to the project3_test wiki!
# What is this?
There is a robot, and this is its software. We will introduce the hardware first, before we discuss the  software.

![That's it](https://github.com/tao3code/stuff/blob/master/robot.jpg)

That is the robot we are talking about, this is a prototype. Please forget the 'J' pipe at the buttock, a seat is missing.

# Overview
The robot is designed to help people walking. It is pneumatic, driven by an air compressor. This kind of propulsion system has advantages for motive force, cost price, and is easy for mechanics design. Leave the control problems to the software.

## How to get the robot
Please wait, not ready for supply yet....

Maybe we should build an emulator first. 
## About the name
Name is not important, the important thing is how to make it working...
# Hardware
## details
The robot is just simply some metal pipes connected by bearings, like bones and joints. There is always an air cylinder between two linked pipes, like muscle. An air compressor is the source of motive force for all cylinders.

![That's it](https://github.com/tao3code/stuff/blob/master/compressor.jpg) 

That is the air compressor.
 
The robot has 12 air cylinders. Each cylinder can be charged back or forth, its length and speed are measured by a wire encoder.

![That's it](https://github.com/tao3code/stuff/blob/master/cylinder.jpg) 

That is the encoder mounted on a cylinder.

The robot has an interface board, with a 12V-10A DC powered the hole system. This board controls all the cylinders and air compressor, and has an air sensor, a voltage sensor and a gyroscope. An USB-A and a serial is the input/output port of the robot.

![That's it](https://github.com/tao3code/stuff/blob/master/ifboard.jpg) 

## summary
Actually, the robot is just a combination of many devices, each device can be accessed and controlled individually, It is the software's responsibility to use these devices and perform walk motions.


It is possible to use an emulator, but where it is?
# Software
Because the robot is controlled via USB, any Computer with USB can be used to run control software. It is support to run under Linux now, more OS will be supported in the future. 
# Build and Run
## Prepare devices
### test the robot
### emulator
  
