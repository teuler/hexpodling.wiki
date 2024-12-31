- [PCB for "walk engine"](https://github.com/teuler/hexpodling/wiki/PCBs#pcb-for-walk-engine)
- [PCB for "behaviour engine"](https://github.com/teuler/hexpodling/wiki/PCBs#pcb-for-behaviour-engine)

## PCB for "walk engine"

[<img align="right" src="https://github.com/teuler/hexpodling/blob/master/pictures/hexpod_v0_4.png" alt="Drawing" width="400"/>](https://github.com/teuler/hexpodling/blob/master/pictures/hexpod_v0_3.png)

### Features

* Socket for [TinyPICO](https://www.tinypico.com/) ESP32 module running [MicroPython](https://micropython.org/) - __now this socket is used as interface to the second PCB, which is stacked on top.__
* 8-channel servo current sensing (for estimating the servo load)
* Connector for [18-channel Maestro Mini servo controller](https://www.pololu.com/product/1354)
* Socket for [5V step-up voltage regulator](https://www.pololu.com/product/2562) module
* Connector for measuring servo battery voltage 
* Connectors for piezo buzzer, 1-cell LiPo battery, potentiometer (e.g. mode selection), and I2C (Stemma QT)
* Option to auto-power-up board when servo voltage is detected

### Versions

* 0.3 - Prototype  
  * Socket for serial [HC05 BlueTooth module](https://www.reichelt.de/arduino-4duino-wireless-modul-hc-05-6-pin-arduino-hc-05-6-p170172.html?PROVID=2788&gclid=EAIaIQobChMIzsLmkZKi6gIVh63tCh0BCQXaEAQYAiABEgKVlPD_BwE&&r=1)
  * **Issue**: Load detection does not work by servo channel but only total current, because current sense amplifiers are connected the wrong way (polarity wrong).
* 0.4 - Updated and fixed version
  * Load detection fixed
  * Socket for serial HC05 Bluetooth module removed (as the TinyPICO supports BLE)
  * Stemma QT I2C connector added
  * Optional relay added to enable auto-powerup upon detection of servo voltage

### Connectors, sockets, jumpers, and LEDs

The LED 1 (yellow, _GP2_) and a NeoPixel (_GP3_) are controlled by the "walk engine" (_GP2_) and, hence, activated in a program state/activity-dependent manner. 

LED 2 (red) is directly connected to the error pin of the Maestro Mini servo controller and indicates servo issues. LED 3 (green) is on whenever the board is powered by the battery.

Connector | Description | Connected to ...
--- | --- | ---
**bat** | Connector to measure servo battery voltage. In addition, this input is used to auto-power-up board via a relay (see also J3)  | GP28/ADC2
**SC** | Connector for [18-channel Maestro Mini servo controller](https://www.pololu.com/product/1354) via serial port (UART 2) | GP4/RX, GP5/TX 
**buzz** | Connector for passive piezo buzzer | GP6
**pot** | Connector for potentiometer | GP28/ADC2<br>(__client Pico__)
**J1** | Jumper; if set, pull-down `D26` as dataline to client (`D` in `Cli`); if not, `D25`, `D26` can be used as I2C bus. |
**J2** | Socket for [5V step-up voltage regulator](https://www.pololu.com/product/2562) module, which supports all 5V devices of the board. Note that enable pin is not supported. |
**J3** | Jumper; set to shortcut relay. Then, only the power switch determines if the board is powered or not. 
**Cli** | Connector to robotling client board to receive commands via serial connection (UART 1) | GP0/TX, GP1/RX
**I2C** | Stemma QT connector to I2C bus, with ground and 3V | GP19/SCL, GP18/SDA

## PCB for "behaviour engine"

[<img align="right" src="https://github.com/teuler/hexpodling/blob/master/pictures/pcb_hexpodling_client_v2.png" alt="Drawing" width="400"/>](https://github.com/teuler/hexpodling/blob/master/pictures/pcb_hexpodling_client_v2.png)

### Features

* Socket for [FeatherS2](https://feathers2.io/#home) ESP32-S2 module running [CircuitPython](https://circuitpython.org/)
* 2x I²C connectors ([Stemma QT](https://learn.adafruit.com/introducing-adafruit-stemma-qt) format)
* 2x serial ports, one to connect to the "walk engine" board (`Cli`), and one extra (`COM2`) accessible via a [Stemma QT](https://learn.adafruit.com/introducing-adafruit-stemma-qt) connector or as pins
* 8-channel analog-in (`Ain`), 5V-tolerant, with 5V power supply
* 4x digital I/O (`DIO`) with 5V power supply (**warning: I/O pins are not 5V-tolerant**)
* Power via 1-cell LiPo battery or from 5V step-up voltage regulator (selectable)
* 1x connector for NeoPixel, onboard LED

### Versions

* 0.3 - Prototype  
* 0.4 - Updated version
  * Small changes to adapt to [FeatherS2](https://feathers2.io/#home) pinout. 
  * Added the option to power the FeatherS2 from the LiPo connected to the "walk engine" board (including protection diode).

### Connectors, sockets und jumpers

Connector | Description | FeatherS2
--- | --- | ---
**J2** | Socket for [5V step-up voltage regulator](https://www.pololu.com/product/2562) module, which supports all 5V devices of the board. Note that enable pin is not supported. |
**J3** | 3.3V power from the Feather's standard 3V3 pin or from the FeatherS2's extra 3V3 pin. |
**J4** | If jumper set, then Feather is supplied with 5V from regulator via the `VUSB` pin (**FeatherS2 only**). In this case, no battery must be connected to `LiPo` |
**DIO** | 4x digital I/O (**not 5V-tolerant**), each with ground and 5V pins | pins IO17,IO17, IO7,(IO6)
**Ain** | 8x analog-in (5V-tolerant), each with ground and 5V pins | pins SCK,MOSI, MISO,IO3
**Cli** | Serial connection to host board | pins TX,RX
**COM2** | Additional serial port (e.g. for [TeraRanger Evo Mini 1](https://www.terabee.com/shop/lidar-tof-range-finders/teraranger-evo-mini/)) | pins IO33,IO5 (TX2,RX2)
**I2C1,2** | I2C ports, each with 3.3V and ground | pins SCL,SDA 
**NP** | NeoPixel | pin A10

