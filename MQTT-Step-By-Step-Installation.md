![MQTT Flow Diagram](http://www.steves-internet-guide.com/wp-content/uploads/MQTT-Protocol-Commands.jpg)
----------------------------------------------------------------------------------------------------------
Copy code from: https://github.com/yogeshshivramjadhav/MQTT.git
----------------------------------------------------------------------------------------------------------
## Step 1: Download MQTT broker from following link 
### https://mosquitto.org/download/ and install exe .
----------------------------------------------------------------------------------------------------------
## Step 2:
###  After installation path will be run cmd in run as admin mode and switch path to 
### 	C:\Program Files\Mosquito
----------------------------------------------------------------------------------------------------------
## Step 3: 
### Edit config file from directory 
 
## Step 4: 
### Add following lines in config file 
 
### port 1883
### listener 9001
### protocol websockets

----------------------------------------------------------------------------------------------------------
### Port 1883 is the port number  where broker is running . 1883 is default port no. 
### Listener is port no  on which subscriber will get published message. 
### Protocol is web socket . 
### If you running this on internet or cloud you need forward both ports  + allow same ports from internal firewall by adding TCP rules or else your socket will not get connect.
----------------------------------------------------------------------------------------

## Step 5: 
### Stop and then start Service 
### 	To get effect of config file you need to stop and then start service.
### 	To stop service open command prompt by Run as admin mode 
### Switch directory to following mode     
### Then run following command to Stop
###  
### Start : net start mosquitto
### Stop : net stop mosquitto
----------------------------------------------------------------------------------------
## Step 6: 
### Now it’s time to create subscriber.
### 	Open Command Prompt  ( called subscriber ) in run as admin mode.
### Sub Command : mosquitto_sub -t KolhapurTempRoutine -h localhost
###  mosquito_sub is subscription command 
### KolhapurTempRoutine is topic. Event – Message published on this topic on localhost will get notified to you. 
### Keep the screen as it is in listen mode and follow step no 5.
----------------------------------------------------------------------------------------
## Step 7: 
### Create publisher 
### Open another command promt (called publisher ) in run as admin mode.
### Switch directory to   and run following command.
### Pub Command : mosquitto_pub -t KolhapurTempRoutine -h localhost -m “Temp:10;Hum:20”
----------------------------------------------------------------------------------------
# Publish and Subscribe using web socket 
### Download publisher and subscriber code from following link 
### Publisher Web Socket 
### Subscriber web socket
### Edit Publisher and Subscriber : 
### Edit code in notepad or any other relevant tool and edit following 
###  
### 9001 is the port that we added in config file in step no 3.
### Open both files in bowser 
### Enter message to publish and click send button and then check subscriber tab.
### You will get following output.
Publish						Subscriber 
   
----------------------------------------------------------------------------------------

Ref : https://cdnjs.cloudflare.com/ajax/libs/paho-mqtt/1.0.1/mqttws31.js
----------------------------------------------------------------------------------------
