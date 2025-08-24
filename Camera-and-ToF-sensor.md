An [ESP32-Cam AI Thinker](https://randomnerdtutorials.com/esp32-cam-ai-thinker-pinout/) camera is mounted at the front of the robot. It can be activated (powered) and controlled by the robot's client board. When activated, it connects to the local WiFi network and starts streaming, which can be started/stopped via serial commands from the client. 

In addition, the ESP32 on the camera board controls a [VL53L5CX](https://www.sparkfun.com/sparkfun-qwiic-mini-tof-imager-vl53l5cx.html) time-of-flight sensor (8x8 pixels); its ranging data is forwarded to the robot's client board on request and independently of the video stream.

- [ESP32 camera](https://github.com/teuler/hexpodling/wiki/Camera-and-ToF-sensor#camera-esp32cam) 
- [VL53L5CX time-of-flight (ToF) sensor](https://github.com/teuler/hexpodling/wiki/Camera-and-ToF-sensor#vl53l5cx-time-of-flight-tof-sensor)

## ESP32 camera

[<img src="https://github.com/teuler/hexpodling/blob/master/pictures/Hexapod_board3_ESP32Cam_v1A.jpg" alt="Drawing" width="720"/>](https://github.com/teuler/hexpodling/blob/master/pictures/Hexapod_board3_ESP32Cam_v1A.jpg)

## VL53L5CX time-of-flight (ToF) sensor
### Power
Power is received from the ESP32Cam board, by soldering a cable to U1 (see below). This has the advantage that the ToF sensor is only powered on, when the ESP32 has already booted.

[<img src="https://github.com/teuler/hexpodling/blob/master/pictures/Hexapod_board3_ESP32Cam_v1.jpg" alt="Drawing" width="720"/>](https://github.com/teuler/hexpodling/blob/master/pictures/Hexapod_board3_ESP32Cam_v1.jpg)

