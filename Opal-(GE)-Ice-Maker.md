## esp32-ble2mqtt/data/config.json:

```
{
  "wifi": { ... },
  "mqtt": {
    "server": { ... },
    "publish": {
      "retain": true
    },
    "topics" :{
      "prefix": "opal-ice-maker/",
      "get_suffix": "/get",
      "set_suffix": "/set"
    }
  },
  "ble": {
    "whitelist": [
      "D8:28:C9:17:61:BA"
    ],
    "services": {
        "whitelist": [
          "3e6763c5-9429-40cc-909e-bebf8c7487be"
        ],
        "definitions": {
            "3e6763c5-9429-40cc-909e-bebf8c7487be": {
                "name": "device-service"
            }
        }
    },
    "characteristics" : {
        "definitions": {
           "79994230-4b04-40cd-85c9-02dd1a8d4dd0": {
            "name": "make-ice",
            "types": ["uint8"]
           },
           "097a2751-ca0d-432f-87b5-7d2f31e45551": {
            "name": "make-state",
            "types": ["uint8"]
           },
           "5bcbf6b1-de80-94b6-0f4b-99fb984707b6": {
            "name": "ice-bin-state",
            "types": ["uint8"]
           },
           "37988f00-ea39-4a2d-9983-afad6535c02e": {
            "name": "night-light",
            "types": ["uint8"]
           }
        }
     }
  }
}
```

## Home Assistant sensors.yaml:
```
  - name: Opal Ice Maker Connected
    scan_interval: 60
    platform: mqtt
    state_topic: opal-ice-maker/d8:28:c9:17:61:ba/Connected

  - name: Opal Ice Maker Status
    scan_interval: 60
    platform: mqtt
    state_topic: opal-ice-maker/d8:28:c9:17:61:ba/device-service/make-state
    value_template: >
      {% if value == '1' %}
      making ice
      {% elif value == '2' %}
      add water
      {% elif value == '3' %}
      idle full
      {% else %}
      idle
      {% endif %}

  - name: Opal Ice Maker Bin
    scan_interval: 60
    platform: mqtt
    state_topic: opal-ice-maker/d8:28:c9:17:61:ba/device-service/ice-bin-state
    value_template: "{{ 'open' if value == '1' else 'closed'}}"

  - name: Opal Ice Maker Night Light
    scan_interval: 60
    platform: mqtt
    state_topic: opal-ice-maker/d8:28:c9:17:61:ba/device-service/night-light
    value_template: "{{ 'on' if value == '0' else 'off'}}"
```

There are a number of other characteristics listed but, I have not figured out what they do you yet.

