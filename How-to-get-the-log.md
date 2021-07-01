## How to get the log
With Home Assistant **logger** integration, we can get tuya integration's log which can help us fix bugs and develop new device drivers.

Add the following to your **configuration.yaml** file:
```python
logger:
  default: critical
  logs:
    custom_components.tuya_v2: debug
```
Then you can get the log from **home-assistant.log** 

<img src="https://images.tuyacn.com/smart/hass/hass_integrations_log_file.png" width="30%"/>

or **Configuration/Logs** with "LOAD FULL HOME ASSISTANT LOG"

<img src="https://images.tuyacn.com/smart/hass/hass_integrations_log_full.png" width="60%"/>

