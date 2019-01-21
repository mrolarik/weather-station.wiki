# การส่งข้อมูลจากโปรแกรม Python ไปยัง Node-Red

การส่งข้อมูลไปยังโปรแกรม Node-Red ด้วยโปรแกรมภาษา Python นั้นจะต้องใช้ Protocol ที่ชื่อ mqtt โดยต้องติดตั้งไลบรารี่ด้วยคำสั่งดังต่อไปนี้
`$ sudo pip install paho-mqtt`

* [อ่านเพิ่มเติม MQTT](https://github.com/mrolarik/simple-iot/wiki/MQTT-(Message-Queue-Telemetry-Transport))


จากสร้างไฟล์โปรแกรมภาษา Python โดยกำหนดชื่อเป็น `paho-publisher.py` และพิมพ์คำสั่งดังต่อไปนี้

```
import random  
import time  
import paho.mqtt.client as mqtt  
  
broker_address = "xxx.xxx.xxx.xx"  
client = mqtt.Client()  
client.connect(broker_address,1883,60)  
   
for i in range(100):    
  rno = random.randint(1,100)    
  print(i, rno)  
  client.publish("room/ubuntu",str(rno))  
  time.sleep(3)  
  
client.disconnect()  
  
```

* ขั้นตอนถัดไปให้รันโปรแกรมที่สร้างขึ้นด้วยคำสั่งดังต่อไปนี้ `$ python paho-publisher.py`
* หากโปรแกรมทำงานสมบูรณ์จะแสดงข้อความ เช่น
```
(0, 10)
(1, 15)
(2, 51)
```

* จากนั้นให้ตรวจสอบที่เว็บบราวเซอร์เพื่อดูข้อมูลที่ส่งมาจากโปรแกรม Python
![gauge](https://github.com/mrolarik/weather-station/blob/master/weather-station/mqtt-node-red-gauge.png)

* โดยที่ Flow ของ Node-Red สามารถกำหนดได้ดังต่อไปนี้

![node-red flow](https://github.com/mrolarik/weather-station/blob/master/weather-station/mqtt-node-red.png)
