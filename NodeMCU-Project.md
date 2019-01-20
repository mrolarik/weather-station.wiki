# Project's circuit
![circuit](https://github.com/mrolarik/weather-station/blob/master/weather-station/ws_06.jpg)

# Equipments
* NodeMCU (ESP8266) x1
* breadboard x1
* dht11 x1
* LED x2

# Wiring
* LED (red) --> D6 (ใช้สำหรับสั่งเปิดปิดจาก Node-Red), ขาสั้น --> GND
* LED (yellow) --> D7 (ใช้สำหรับแสดงสถานะของการเชื่อมต่ออินเทอร์เน็ต), ขาสั้น --> GND
* DHT11: VCC --> 3V, Signal (Data Pin) --> D3, GND --> GND

# Code
[Arduino Code](https://github.com/mrolarik/weather-station/blob/master/nodemcu-dht11-led-on-off-mqtt.ino)

# Node-Red
* Flow  

![Flow](https://github.com/mrolarik/weather-station/blob/master/weather-station/node-red-flow-01.jpg)