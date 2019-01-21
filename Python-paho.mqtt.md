`dd`

`  
import random  
import time  
import paho.mqtt.client as mqtt  
  
broker_address = "203.158.199.14"  
client = mqtt.Client()  
client.connect(broker_address,11883,60)  
   
for i in range(100):    
  rno = random.randint(1,100)    
  print(i, rno)  
  client.publish("room/ubuntu",str(rno))  
  time.sleep(3)  
  
client.disconnect()  
  
`