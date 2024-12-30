## Hexpodling
[<img align="right" src="https://github.com/teuler/hexpodling/blob/master/pictures/hexpodling2_1.png" alt="Drawing" width="400"/>](https://github.com/teuler/hexpodling/blob/master/pictures/hexpodling2_1.png)
The "Hexpodling" is a work-in-progress, 3-degrees of freedom (3DOF) hexapod robot based on the [Vorpal](https://vorpalrobotics.com/wiki/index.php/Vorpal_The_Hexapod) from Vorpal Robotics. The original Vorpal is remote-controlled and 2DOF; it is aimed at teaching in schools. 

There was an earlier version that used ESP32 microcontrollers and MicroPython. I switched to MMBasic because I liked the idea of a BASIC controlled robot, plus I was not happy with the performance of MicroPython for the leg control.

This robot is driven by two "brains" communicating via a serial connection: 
* A [Raspberry Pi Pico microcontroller](https://www.raspberrypi.com/products/raspberry-pi-pico/) implements the "walk engine", which controls the servos, sequences leg movements and gaits (inverse kinematics), and manages the power. The "walk engine" acts as a server and accepts simple commands via an onboard serial port. It runs MMBasic using the [PicoMite firmware](https://geoffg.net/picomite.html) by Peter Mather and Geoff Graham.
* A second Pico microcontroller acts as a client and will implement autonomous behaviour. It has connectors for various sensors. It also runs MMBasic.

> Note: _There was an earlier version that used ESP32 microcontrollers ([TinyPICO](https://www.tinypico.com/)) and MicroPython. I switched to MMBasic because I liked the idea of a BASIC controlled robot, plus I was not happy with the performance of MicroPython for the leg control._

## Content

1. [Mechanics](https://github.com/teuler/hexpodling/wiki/Mechanics)  
2. [Electronics](https://github.com/teuler/hexpodling/wiki/Electronics)
3. [PCBs](https://github.com/teuler/hexpodling/wiki/PCBs)  

## Repository structure

```
├───pcbs                           PCB as Fritzing or KiCad files, BOM
├───code        
|    ├───micropython               MicroPython code (DEPRECIATED)
|    |    ├───hexpodling           Code for both boards   
|    |    └───modules              Additional Python modules    
|    └───mmbasic                   MMBasic code for both boards                   
├───pictures                       Pictures for WiKi
└───printed_parts                  Printed parts, .stl
```