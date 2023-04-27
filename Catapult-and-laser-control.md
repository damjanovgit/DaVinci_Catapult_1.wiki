This chapter describes how to control the catapult and lasers using the appropriate commands.

# Control commands

Controlling the catapult and lasers is done by entering appropriate characters into the serial communication terminal. The communication takes place via the UART interface. UART communication speed is 9600 kps, 8 data bits and 1 stop bit are sent. The table below represents the commands with the corresponding characters and description.

| Command | Functionality |
| :------: | :------: | 
| a | Laser 1 left rotation |
| d | Laser 1 right rotation |
| s | Stop laser 1 rotation |
| j | Laser 2 left rotation |
| l | Laser 2 right rotation |
| k | Stop laser 2 rotation |
| c | Calibration |
| f | Launch |
| p | Positioning of the catapult |
| b | Rotate catapult left |
| m | Rotate catapult right |
| n | Stop rotating |
| z | Tension management |
| u | Tension management |
| i | Firing |
| o | Firing |

Using the commands **a**, **d**, **j** and **l** we control the lasers by turning them left or right until we aim at the target. 
When the laser rays are intersected, it means that the target is aimed, and we stop their movement with the **s** and **k** commands. 
Once we have determined the position of the target, we use the **p** command to position the catapult so that it is ready for launch. 
Then, use command **f** to fire a cannonball. Using the **b**, **m**, **n**, **z**, **u**, **i**, **o** commands, manual control of all other motors is enabled for testing purposes.