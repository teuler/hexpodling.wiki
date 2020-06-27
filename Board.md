## Features

* Socket for [TinyPICO](https://www.tinypico.com/) ESP32 module running [**MicroPython**](https://micropython.org/)
* 8-channel servo current sensing
* Socket for serial HC05 BlueTooth Module
* Connector for [18-channel Maestro Mini servo controller](https://www.pololu.com/product/1354)
* Connectors for servo battery voltage, buzzer, 1-cell LiPo battery, and potentiometer (e.g. mode selection)
* Supports [**MicroPython**](https://micropython.org/)

## Board 

### Current PCB

![](https://github.com/teuler/hexbotling/blob/master/pictures/hexpod_v0_3.png) 

### Versions

* 0.3 - Prototype  

### Connectors, sockets und jumpers

Anschluss | Beschreibung | MicroPython
--- | --- | ---
**bat** | Connector to measure servo battery voltage | pin 33 (ADC1/5)
**SC** | Servo controller via serial port |
**buzz** | Connector for passive piezzo buzzer |
**pot** | Connector for potentiometer | pin 32 (ADC1/4)
**J1** | Jumper; if set TinyPICO uses 5V supply from **Cli** connector. In this case, **J2** must be empty (no voltage regulator) |
**J2** | Socket for [5V step-up voltage regulator](https://www.pololu.com/product/2562) module, which supports all 5V devices of the board |
