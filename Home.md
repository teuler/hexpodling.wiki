## Hexbotling?

The "hexbotling" is driven by two microcontrollers communicating via a serial connection: 
* A [TinyPICO](https://www.tinypico.com/) ESP32 microcontroller implements the "walk engine", which controls the servos, sequences leg movements and gaits (inverse kinematics), and manages the power. The "walk engine" accepts simple commands via an onboard serial port or via BLE. With the latter, the robot can be remote-controlled. 
* A [Feathers2](https://feathers2.io/) ESP32-S2 microcontroller implements the second controller board ("behaviour engine") for autonomous behaviour. It has connectors for various sensors.


## Content

1. [Board](https://github.com/teuler/hexbotling/wiki/Board)  
2. [3DOF legs](https://github.com/teuler/hexbotling/wiki/3DOF-legs)  

## Repository structure

```
├───board                          PCB as .fzz (Fritzing), BOM
├───pictures                       Pictures for WiKi
└───printed_parts                  Printed parts, .stl
```