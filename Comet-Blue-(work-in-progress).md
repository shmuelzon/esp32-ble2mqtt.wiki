This is my (partially complete) configuration for integrating my Comet Blue thermostat-radiator-valves with Home Assistant.
## Updates
2019-11-23: Changed automation to trigger TRV-pairing on trv-connecting and/or HASS-boot

## ToDo's
I still have the following issues:
* Sending the pincode will probably only work if it is "000000" (sending: ```0,0,0,0```). 
* The "current temperature" value can be 255 which seems to be an indication of "undefined". It now displays 127,5 degrees.
* The battery value is not correct yet.
* Setting the manual temperature is not yet implemented.
* After a while my Comet Blue device become "invisible" for my ESP32 device.
* The data of the device will be polled every minute
* I now have both a mqtt-climate entity and mqtt-sensors. I'll have to complete the mqtt-climate entity.
* The mqtt-climate-entity does not support a value-template yet. I'll try to implement this via a intermediary topic.
* I'm pretty sure that the Comet Blue devices support only 1 connection at a time. Thus it's probably a good idea to drop the connection after triggering an update.



## esp32-ble2mqtt/data/config.json:
```
{
  "wifi": {...},
  "mqtt": {
    "server": { ...},
    "publish": { ... },
    "topics" :{
      "prefix": "ble/",
      "device_name": "Address",
      "get_suffix": "/Get",
      "set_suffix": "/Set"
    }
  },
  "ble": {
    "whitelist": ["xx:xx:xx:xx:xx:xx","xx:xx:xx:xx:xx:xx"],
    "services": {
        "definitions": {
            "47e9ee00-47e9-11e4-8939-164230d1df67": {
                "name": "ThermostatService"
            }
        }
    },
    "characteristics" : {
        "blacklist": ["00002a05-0000-1000-8000-00805f9b34fb"],
        "definitions": {
           "47e9ee01-47e9-11e4-8939-164230d1df67": {
                "name": "Time",
                "types": [ "uint8","uint8","uint8","uint8","uint8"]
           },
           "47e9ee10-47e9-11e4-8939-164230d1df67": {
                "name": "SwitchpointMonday"
           },
           "47e9ee11-47e9-11e4-8939-164230d1df67": {
                "name": "SwitchpointTuesday"
           },
           "47e9ee12-47e9-11e4-8939-164230d1df67": {
                "name": "SwitchpointWednesday"
           },
           "47e9ee13-47e9-11e4-8939-164230d1df67": {
                "name": "SwitchpointThursday"
           },
           "47e9ee14-47e9-11e4-8939-164230d1df67": {
                "name": "SwitchpointFriday"
           },
           "47e9ee15-47e9-11e4-8939-164230d1df67": {
                "name": "SwitchpointSaturday"
           },
           "47e9ee16-47e9-11e4-8939-164230d1df67": {
                "name": "SwitchpointSunday"
           },
           "47e9ee20-47e9-11e4-8939-164230d1df67": {
                "name": "Holiday1"
           },
           "47e9ee21-47e9-11e4-8939-164230d1df67": {
                "name": "Holiday2"
           },
           "47e9ee22-47e9-11e4-8939-164230d1df67": {
                "name": "Holiday3"
           },
           "47e9ee23-47e9-11e4-8939-164230d1df67": {
                "name": "Holiday4"
           },
           "47e9ee24-47e9-11e4-8939-164230d1df67": {
                "name": "Holiday5"
           },
           "47e9ee25-47e9-11e4-8939-164230d1df67": {
                "name": "Holiday6"
           },
           "47e9ee26-47e9-11e4-8939-164230d1df67": {
                "name": "Holiday7"
           },
           "47e9ee27-47e9-11e4-8939-164230d1df67": {
                "name": "Holiday8"
           },
           "47e9ee2a-47e9-11e4-8939-164230d1df67": {
                "name": "Flags",
                "types": ["uint24"]
           },
           "47e9ee2b-47e9-11e4-8939-164230d1df67": {
                "name": "Temperature",
                "types": [ "uint8" ,"uint8","uint8","uint8","uint8","uint8","uint8"]
           },
           "47e9ee2c-47e9-11e4-8939-164230d1df67": {
                "name": "Battery",
                "types": [ "uint8"]
           },
           "47e9ee2d-47e9-11e4-8939-164230d1df67": {
                "name": "2d"
           },
           "47e9ee2e-47e9-11e4-8939-164230d1df67": {
                "name": "LcdTimer",
                "types": [ "uint8","uint8" ]
           },
           "47e9ee30-47e9-11e4-8939-164230d1df67": {
                "name": "Pin",
                "types": [ "uint8","uint8","uint8","uint8" ]
           },
           "47e9ee40-47e9-11e4-8939-164230d1df67": {
                "name": "WriteAndNotifyFW"
           }
        }
    }
  },
  "log": {
    "host": "192.168.11.3",
    "port": 5000
  }
}
```

## Home Assistant automations.yaml:
```
  - alias: Trigger TRV pairing on HASS start
    initial_state: true
    trigger:
    - platform: homeassistant
      event: start
    action:
    - service: mqtt.publish
      data:
        topic: ble/xx:xx:xx:xx:xx:xx/Connected
        payload: false


  - alias: Pair TRV
    initial_state: true
    trigger:
      platform: mqtt
      topic: ble/xx:xx:xx:xx:xx:xx/Connected
      payload: 'true'
    action:
    - service: mqtt.publish
      data:
        topic: ble/xx:xx:xx:xx:xx:xx/ThermostatService/Pin/Set
        payload: "0,0,0,0"

  - alias: Update TRV
    trigger:
    - platform: time_pattern
      minutes: "/1"
    condition:
    - condition: state
      entity_id: sensor.trv_connected
      state: "true"
    action:
    - service: mqtt.publish
      data:
        topic: ble/xx:xx:xx:xx:xx:xx/ThermostatService/Temperature/Get
        payload: ""
    - service: mqtt.publish
      data:
        topic: ble/xx:xx:xx:xx:xx:xx/ThermostatService/Battery/Get
        payload: ""
    - service: mqtt.publish
      data:
        topic: ble/xx:xx:xx:xx:xx:xx/ThermostatService/Flags/Get
        payload: ""
    - service: mqtt.publish
      data:
        topic: ble/xx:xx:xx:xx:xx:xx/ThermostatService/Time/Get
        payload: ""

```

## Home Assistant sensors.yaml:
```
- name: Trv connected
    scan_interval: 60
    platform: mqtt
    state_topic: ble/xx:xx:xx:xx:xx:xx/Connected

  - name: Trv time
    scan_interval: 60
    platform: mqtt
    state_topic: ble/xx:xx:xx:xx:xx:xx/ThermostatService/Time

  - name: Trv status
    scan_interval: 60
    platform: mqtt
    state_topic: ble/xx:xx:xx:xx:xx:xx/ThermostatService/Flags

  - name: Trv temperature current
    unit_of_measurement: "°C"
    scan_interval: 60
    platform: mqtt
    state_topic: ble/xx:xx:xx:xx:xx:xx/ThermostatService/Temperature
    value_template: "{{ value.split(',')[0] | float / 2 }}"

  - name: Trv temperature manual
    unit_of_measurement: "°C"
    scan_interval: 60
    platform: mqtt
    state_topic: ble/xx:xx:xx:xx:xx:xx/ThermostatService/Temperature
    value_template: "{{ value.split(',')[1] | float / 2 }}"

  - name: Trv battery
    unit_of_measurement: "%"
    scan_interval: 60
    platform: mqtt
    state_topic: ble/xx:xx:xx:xx:xx:xx/ThermostatService/Battery
```

## Home Assistant climate.yaml:
```
  - platform: mqtt
    name: trv1
    initial: 21
    min_temp: 8
    max_temp: 24
    precision: 0.5
    temp_step: 0.5
    current_temperature_topic: ble/xx:xx:xx:xx:xx:xx/ThermostatService/Temperature
    current_temperature_template: "{{ value.split(',')[0] | float / 2 }}"
    availability_topic: ble/xx:xx:xx:xx:xx:xx/Connected
    payload_available: "true"
    payload_not_available: "false"
    temperature_command_topic: ble/xx:xx:xx:xx:xx:xx/ThermostatService/Temperature/temp
    modes:
      - "off"
      - "auto"
```

## Home Assistant entities-card:
```
entities:
  - entity: sensor.trv_temperature_current
  - entity: sensor.trv_temperature_manual
  - entity: sensor.trv_battery
  - entity: sensor.trv_connected
  - entity: sensor.trv_status
  - entity: sensor.trv_time
type: entities
```

## Home Assistant thermostat-card:
```
entity: climate.trv1
type: thermostat
```