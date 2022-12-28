# Circuit Documentation
## Introduction
The purpose of this circuit is to drive six stepper motors and communicate with a PC over UART-USB. The motors are used in a catapult project at a university.

## Circuit Description
The circuit consists of six stepper motor drivers, a microcontroller, and a UART-USB interface. The microcontroller receives commands from the PC over the UART-USB interface and sends signals to the stepper motor drivers to control the motors.

## Circuit Operation
The microcontroller receives commands from the PC and converts them into control signals for the stepper motor drivers. The motor drivers use these signals to move the motors to the desired positions. The UART-USB interface allows the microcontroller to communicate with the PC, allowing the user to control the motors remotely.

## Circuit Diagram
![pcb](https://user-images.githubusercontent.com/91777560/209848123-29c5171c-afeb-4fd4-897a-b16112dece5c.png)

## Required components
* 6 stepper motor drivers
* [Microcontroller](https://www.tme.eu/Document/03cc0ddc2cd114f3e32a5ca47d154d1f/PIC24FJxxxGA702-DTE.pdf)
* UART-USB interface
* 6 stepper motors
* [8 latch IC](https://eu.mouser.com/ProductDetail/onsemi/MC74HC175ADG?qs=qg33o%252B8vzFoIlG2G0iHepQ%3D%3D)
* [Decoder 3/8](https://eu.mouser.com/ProductDetail/Texas-Instruments/SN74HCS237QDRQ1?qs=81r%252BiQLm7BRJlAHNZgIr4g%3D%3D)
* [ULN2003](https://eu.mouser.com/ProductDetail/STMicroelectronics/ULN2003D1013TR?qs=YnPipOpXm6FQ98RZGZk5Pg%3D%3D)
* [Crystal](https://eu.mouser.com/c/passive-components/frequency-control-timing-devices/crystals/?frequency=8%20MHz&series=WE-XTAL&termination%20style=Radial)
