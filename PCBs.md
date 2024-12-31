- [PCB for "walk engine"](https://github.com/teuler/hexpodling/wiki/PCBs#pcb-for-walk-engine)
- [PCB for "behaviour engine"](https://github.com/teuler/hexpodling/wiki/PCBs#pcb-for-behaviour-engine)

## PCB for "walk engine" (server)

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

Connector | Description | Server Pico | Client Pico.
--- | --- | --- | ---
**bat** | Connector to measure servo battery voltage. In addition, this input is used to auto-power-up board via a relay (see also J3)  | GP28/ADC2 |
**SC** | Connector for [18-channel Maestro Mini servo controller](https://www.pololu.com/product/1354) via serial port (UART 2) | GP4/RX, GP5/TX |
**buzz** | Connector for passive piezo buzzer | GP6 |
**pot** | Connector for potentiometer | | GP28/ADC2
**J1** | Jumper; needs to stay open to enable I2C connector | |
**J2** | Socket for [5V step-up voltage regulator](https://www.pololu.com/product/2562) module, which supports all 5V devices of the board. Note that enable pin is not supported. | |
**J3** | Jumper; set to shortcut relay. Then, only the power switch determines if the board is powered or not. | |
**Cli** | Connector to robotling client board to receive commands via serial connection (UART 1) | GP0/TX, GP1/RX |
**I2C** | Stemma QT connector to I2C bus, with ground and 3V | GP19/SCL, GP18/SDA |

## PCB for "behaviour engine" (client)

Other than in the previous design, the "client" PCB carries both Pico microcontrollers and connects to the "server" PCB via the socket that was meant to take the TinyPICO.  

[<img align="right" src="https://github.com/teuler/hexpodling/blob/master/pictures/pcb_hexpodling_client_v2.png" alt="Drawing" width="400"/>](https://github.com/teuler/hexpodling/blob/master/pictures/pcb_hexpodling_client_v2.png)

### Features

* Sockets for two [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/) microcontrollers
* Connector for (round) TFT display (J5)
* Extension connector (J3) for additional sensors etc.
* 2x NeoPixels for indicating status of server and client
* Protection of battery when Picos are powered via USB
* Server and client are connected via serial interface plus two handshake lines

### Versions

* 0.3 - Prototype  
* 0.4 - Updated version
  * Small changes to adapt to [FeatherS2](https://feathers2.io/#home) pinout. 
  * Added the option to power the FeatherS2 from the LiPo connected to the "walk engine" board (including protection diode).
* 2.0 - New design for two Pico microcontrollers

### Circuit diagrams

Circuit diagram for new (v2.0) client PCB (also as [PDF](https://github.com/teuler/hexpodling/blob/master/pictures/circuit_hexbotling_client_v2.pdf)):
[<img src="https://github.com/teuler/hexpodling/blob/master/pictures/circuit_hexbotling_client_v2.png" alt="Drawing" width="960"/>](https://github.com/teuler/hexpodling/blob/master/pictures/circuit_hexbotling_client_v2.png)



