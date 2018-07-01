Integration with Home Assistant

1. Install MQTT broker and configure (ex. Mosquitto)  http://pihome.pl/2016/09/15/instalacja-mosquitto-mqtt-brokera-na-xxxpi/
2. Configure MQTT in Home Assistant(HA), file configuration.yaml (https://www.home-assistant.io/addons/mosquitto/)
3. Configure module:  
![tasmota_mqtt_config](https://user-images.githubusercontent.com/35450305/42132488-16dc0992-7d19-11e8-982c-8d940a8f560a.PNG)
4. Create switch, light  in HA  
 
` - platform: mqtt`  
    `name: "SALON_TOUCH_2G_1"`  
    `state_topic: "stat/SALON_TOUCH_T1_2G/POWER1"`  
    `command_topic: "cmnd/SALON_TOUCH_T1_2G/POWER1"`  
    `qos: 1`  
    `payload_on: "ON"`  
    `payload_off: "OFF"`  
    `payload_available: "Online"`  
    `payload_not_available: "Offline"`  
    `retain: true`  
  `- platform: mqtt`  
    `name: "SALON_TOUCH_2G_2"`  
    `state_topic: "stat/SALON_TOUCH_T1_2G/POWER2"`  
    `command_topic: "cmnd/SALON_TOUCH_T1_2G/POWER2"`  
    `qos: 1`  
    `payload_on: "ON"`  
    `payload_off: "OFF"`  
    `payload_available: "Online"`  
    `payload_not_available: "Offline"`  
    `retain: true`  

5. Extra information from Module, `Status` command (https://github.com/arendst/Sonoff-Tasmota/wiki/Commands)
Type Status 0 or 1 , 2, 3, etc see (https://github.com/arendst/Sonoff-Tasmota/wiki/Commands) in module Tasmota Web Console:
![tasmota_mqtt_config](https://user-images.githubusercontent.com/35450305/42132488-16dc0992-7d19-11e8-982c-8d940a8f560a.PNG)  


