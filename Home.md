## Hexbotling

The "Hexbotling" is a work-in-progress, 3-degrees of freedom (3DOF) hexapod robot based on the [Vorpal](https://vorpalrobotics.com/wiki/index.php/Vorpal_The_Hexapod) from Vorpal Robotics. The original Vorpal is remote-controlled and 2DOF; it is aimed at teaching in schools. 

The Hexbotling is driven by two "brains" communicating via a serial connection: 
* A [TinyPICO](https://www.tinypico.com/) ESP32 microcontroller implements the "walk engine", which controls the servos, sequences leg movements and gaits (inverse kinematics), and manages the power. The "walk engine" accepts simple commands via an onboard serial port or via BLE. With the latter, the robot can be remote-controlled. It runs [MicroPython](http://docs.micropython.org/en/latest/).
* A [Feathers2](https://feathers2.io/) ESP32-S2 microcontroller implements the second controller board ("behaviour engine") for autonomous behaviour. It has connectors for various sensors. It runs [CircuitPython](https://circuitpython.org/), [Adafruit](https://www.adafruit.com/)'s fork of MicroPython.

## Content

1. [Boards](https://github.com/teuler/hexbotling/wiki/Boards) 
2. [Electronics](https://github.com/teuler/hexbotling/wiki/Electronics) 
3. [Mechanics](https://github.com/teuler/hexbotling/wiki/Mechanics)  

## Repository structure

```
├───boards                         PCB as .fzz (Fritzing), BOM
├───code                           (Micro)Python code
|    ├───hexbotling                Hexbotling code for both boards   
|    └───modules                   Additional Python modules            
├───pictures                       Pictures for WiKi
└───printed_parts                  Printed parts, .stl
```