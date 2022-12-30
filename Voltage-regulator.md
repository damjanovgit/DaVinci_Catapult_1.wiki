### Description 
The LM317 DC-DC converter is an electronic circuit for converting a DC source voltage from one level to a lower level. It requires only two external resistors to set the output voltage. The device features a typical line regulation of 0.01% and typical load regulation of 0.1%. This module is important in some portable electronic devices such as cell phones and laptops, which are primarily supplied by power from batteries. The step-down voltage can be easily adjusted and is therefore more efficient than using multiple batteries to achieve the same thing.

### Specifications
*  Output current: 1.5 A (minimum), 2.2 A (typical)
* Input and output voltage difference (VI - VO) : 40 VDC (maximum)
*  Adjustable output voltage range: 1.2 ~ 37 v
*  Working temperature: 55 ° C to + 150 ° C
*  Output current: 1.5 A
*  Input voltage: 4.2 ~ 40 V
*  Working temperature: 0 ° C to 125 ° C
*  Characteristic frequency: 100 (MHz)
*  Module size: 35.6mm x 16.8mm

Basic circuit schematic is given below.

![image](https://user-images.githubusercontent.com/116368163/209880620-5c6c0d8d-875e-4957-8691-8616ab3328f9.png)



### Calculations

We need DC/DC converter to adjust voltage from 12Vto 3,3V so we can use it as supply for microcontroller. For that we need to use some specific values of resistors. We calculate it from formulas: Vout = 1.25 {1 + (R2 / R1)}  => R2  =  R1   {(Vout / 1.25) – 1} 
R1 resistance should be as smaller as possible, so we will set R1 to 240 Ohm, and R2 should be something around 393 Ohms(it is possible to use standard resistor value of 390 Ohms). It is recommended for input capacitance to be 0,1uF, and output capacitance 1uF, and they should be physically near to LM317.
You can find more information about LM317 component on this [link](https://www.alldatasheet.com/view.jsp?Searchword=Lm317%20datasheet&gclid=CjwKCAiA76-dBhByEiwAA0_s9XMKAb5pm6n1KBjdbS3eRP9-RcN8aIkqhh8F_BB2ena5JeAjfp5bJhoC-EkQAvD_BwE).
