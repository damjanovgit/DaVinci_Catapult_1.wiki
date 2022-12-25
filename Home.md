# Circuit Documentation
## Introduction
The purpose of this circuit is to drive six stepper motors and communicate with a PC over UART-USB. The motors are used in a catapult project at a university.

## Circuit Description
The circuit consists of six stepper motor drivers, a microcontroller, and a UART-USB interface. The microcontroller receives commands from the PC over the UART-USB interface and sends signals to the stepper motor drivers to control the motors.

## Circuit Operation
The microcontroller receives commands from the PC and converts them into control signals for the stepper motor drivers. The motor drivers use these signals to move the motors to the desired positions. The UART-USB interface allows the microcontroller to communicate with the PC, allowing the user to control the motors remotely.

## Circuit Diagram
![scheme](https://user-images.githubusercontent.com/91777560/209472951-bfa7ece8-f3f6-4c6b-957f-77424b5afd33.png)

## Bill of Materials
* 6 stepper motor drivers
* Microcontroller
* UART-USB interface
* 6 stepper motors
