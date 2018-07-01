Integration with Home Assistant

1. Install MQTT broker and configure (ex. Mosquitto)  http://pihome.pl/2016/09/15/instalacja-mosquitto-mqtt-brokera-na-xxxpi/
2. Configure MQTT in Home Assistant(HA), file configuration.yaml (https://www.home-assistant.io/addons/mosquitto/)
3. Configure module to connect with broker:  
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

5. Extra information from Module, using `Status` command (https://github.com/arendst/Sonoff-Tasmota/wiki/Commands)
Type `Status 0 or 1 , 2, 3, etc see (https://github.com/arendst/Sonoff-Tasmota/wiki/Commands)` in module Tasmota Web Console:  
![stat](https://user-images.githubusercontent.com/35450305/42132722-bd2d3a24-7d1d-11e8-8687-c33cf6687373.PNG)  
when you type `Status 0` module will return all additional data  

Step to reproduce:  
  
  
create sensors in sensors.yaml ( you can configure according to your needs)

  `- platform: mqtt`  
    `name: "SYPIALNIA_TOUCH_T1_2G_RSSI"`  
    `state_topic: "stat/SYPIALNIA_TOUCH_T1_2G/STATUS11"`  
    `value_template: "{{ value_json['StatusSTS']['Wifi'].RSSI }}"`  
    `unit_of_measurement: "%"`  
  `- platform: mqtt`  
    `name: "SYPIALNIA_TOUCH_T1_2G_UPTIME"`  
    `state_topic: "stat/SYPIALNIA_TOUCH_T1_2G/STATUS11"`  
    `value_template: "{{ value_json['StatusSTS'].Uptime }}"`  
  `- platform: mqtt`  
    `name: "SYPIALNIA_TOUCH_T1_2G_VERSION"`  
    `state_topic: "stat/SYPIALNIA_TOUCH_T1_2G/STATUS2"`  
    `value_template: "{{ value_json['StatusFWR'].Version }}"`  
  `- platform: mqtt`  
    `name: "SYPIALNIA_TOUCH_T1_2G_IP"`  
    `state_topic: "stat/SYPIALNIA_TOUCH_T1_2G/STATUS5"`  
    `value_template: "{{ value_json['StatusNET'].IPAddress }}"`  
  `- platform: mqtt`  
    `name: "SYPIALNIA_TOUCH_T1_2G_HOSTNAME"`  
    `state_topic: "stat/SYPIALNIA_TOUCH_T1_2G/STATUS5"`  
    `value_template: "{{ value_json['StatusNET'].Hostname }}"`  
  `- platform: mqtt`  
    `name: "SYPIALNIA_TOUCH_T1_2G_MAC"`  
    `state_topic: "stat/SYPIALNIA_TOUCH_T1_2G/STATUS5"`  
    `value_template: "{{ value_json['StatusNET'].Mac }}"`  
  `- platform: mqtt`  
    `name: "SYPIALNIA_TOUCH_T1_2G_TOPIC"`  
    `state_topic: "stat/SYPIALNIA_TOUCH_T1_2G/STATUS"`  
    `value_template: "{{ value_json['Status'].Topic }}"  

Then you can create automation to retrive date from module periodically, my automation example runs every 5 minutes:  

`- id: '1529707660668'`  
  `alias: Status ESP`  
  `trigger:`  
  `  platform: time`  
  `  minutes: /5`  
  `  seconds: 0`  
`  condition: []`  
`  action:`  
`  - data:`  
    `  payload: 0`  
    `  topic: cmnd/sonoffs/status`  
  `  service: mqtt.publish`  

Final result in HA  
![extra_info](https://user-images.githubusercontent.com/35450305/42132799-2545cf08-7d1f-11e8-82a3-15b8b862f72d.PNG)
