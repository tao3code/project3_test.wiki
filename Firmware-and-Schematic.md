# Firmware
The robot has 13 MCUs(Micro-Controller-Unit), when you put something at its Serial port, you are talking with these MCUs. Firmware is the program of MCU, the software in ROM.

![That's it](https://github.com/tao3code/stuff/blob/master/mcus.jpg)

That are MCUs of the robot. There are 13.

MCU_0 controls air compressor(the engine), voltage sensor, pressure sensor and gyroscope. The rest 12 MCUs are cylinder controllers. All of the MCUs are connected to the system bus, we can access them by its index number. Each MCU has a index number, which is written in firmware. 

# Operation Commands
The robot has a USB-A, with a USB-to-Serial chip, connect the uart ports of all MCUs. You can send characters to the USB-A, using uart protocol. Every MCU will receive your input and check if they are _**Operation Commands**_, if yes, something will happen, and a response message is send back to you immediately; If not, nothing will happen.
## Format of Operation Commands
`>INDEX OPCODE [PAR1] [PAR2] ... [PARn];`

_**INDEX**_ can be 0~C, that is index of the 13 MCUs in hexadecimal. You can only talk to 1 MCU in one command.

_**OPCODE**_ tells the selected device what to do. For example, we want to know what opcode is supported by MCU_0, we can use opcode _**'help'**_. Put these to robot:`>0 help;`. It may answers:`Supported: help test meg12 engine pressure gyroscope voltage`

Opcode may have parameters, we will show these in next section.

# Test
Find a computer, Then connect robot to your computer with a USB cable. Your computer should has USB-to-Serial driver, and some kind of Terminal application. If you are using Windows, install CH3410 driver and _**putty**_ to do this test. IF you are using Linux, like Ubuntu, just connect cable and run _**minicom**_. Communication baud rate should be 115200, 8 bit, 1 stop bit and no parity bit. 
## Test with Ubuntu 14
### Step 1, connect robot
You should see `/dev/ttyUSB*` appears
### Step 2, setup minicom
### Step 3, start test
Now you can send characters to robot with minicom. 
#### (1) Query Devices
First we should check if the 13 MCUs is OK, use opcode _**report**_, no parameter.  Put these to robot.

`>0 report;`

and watch the return message from robot, it may look like this

`IF board, ID:0 FAIL:0000 SUM:0000`

It tells you the device name 'IF board', abbrevation for Interface Board. That would be the most important information, it means MCU_0 controls all devices on interface board. The return message of MCU_0 is defined in `include/import/firmware.h` as MESSAGE_0. The rest 12 MCUs control cylinders, you can query them in the same way:
`>1 report;`
...
`>9 report;`
`>A report;`
`>B report;`
`>C report;`
#### (2) Check Voltage Supply
The robot is designed to work with 12v voltage, and 11~13v voltage supply is suitable. Although robot has its over voltage protection circuit, do nothing when voltage is too high. If voltage is less than 11V, the electromagnets for cylinders are not able to work.

Send this:

`>0 voltage;`

And you may get this:

`VOL: 7E"`

That is defined in `include/import/firmware.h` as MESSAGE_VOL. Voltage value is a number from 0~ff, wich is the ADC value for voltage 0~15V.
#### (3) Check Presure
The compressed air drives robot move, you should check air presure often.
Send this:

`>0 presure;`

And you may get this:

`VOL: 3F"`

That is defined in `include/import/firmware.h` as MESSAGE_AIR. Pressure value is a number from 0~ff, machs 0~10psi.
#### (4) Turn on Air Compressor

# Get code and build

How to build and install firmware is depend on MCU vendor tools, it is not for free now. We may find a free way in the future. You can preview the code now.
# Schematic 