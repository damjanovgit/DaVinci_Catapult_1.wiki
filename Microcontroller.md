# Microcontroller documentation
## Introduction to PIC24FJ64GA702 microcontroller
The PIC24FJ64GA702 is a microcontroller (MCU) in the PIC24 family of MCUs made by Microchip Technology. It is based on the 16-bit PIC24 microcontroller architecture and features a 64KB flash memory and 8KB of SRAM.

Some key features of the PIC24FJ64GA702 include:

* 16-bit Modified Harvard Architecture
* 64KB flash memory, 16KB SRAM
* Hardware multipliers and DSP instructions
* 10-bit A/D converter with up to 16 channels
* Configurable logic cells (CLCs) for custom digital logic
* Up to four capture/compare/PWM (CCP) modules for pulse-width modulation and timing applications
* Multiple communication peripherals, including UART, I2C, and SPI

The PIC24FJ64GA702 is suitable for a wide range of applications, including control systems, data acquisition, and automotive and industrial control. It is available in a 28, 44, 48-pin QFN package.
![PIC24FJ64GA702-R6X-Regular](https://user-images.githubusercontent.com/116347913/209854099-3bf14d28-627f-4213-9796-505d6fed2e3a.jpg)

## Basic Connection Requirements
Getting started with the PIC24FJ256GA705 family of 16-bit microcontrollers requires attention to a minimal set of device pin connections before proceeding with development. 
The following pins must always be connected:
* All VDD and VSS pins
* All AVDD and AVSS pins, regardless of whether or not the analog device features are used
* M̅C̅L̅R̅ pin
* VCAP pin

Recommended minimum connections are shown in the image below

![Screenshot 2022-12-28 190433](https://user-images.githubusercontent.com/116347913/209854410-19d4da57-9f02-40d9-93ee-4468659118c1.png)

Recommended values are:
* C1 through C6: 0.1 µF, 50 V Ceramic
* C7: 10 µF, 50 V Ceramic 
* R1: 10 kΩ
* R2: 100 Ω - 470 Ω

Minimal connections and pins for programming and communication with PC are shown in schematic below
![Screenshot 2022-12-28 195956](https://user-images.githubusercontent.com/116347913/209861717-20134efd-29d8-4a4f-a912-cd8445e9d001.png)
