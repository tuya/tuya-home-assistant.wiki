[![En](https://img.shields.io/badge/Docs-English-orange)](https://github.com/tuya/tuya-home-assistant/wiki/Tuya-v2-Release-Notes) [![Zh](https://img.shields.io/badge/Docs-中文-orange)](https://github.com/tuya/tuya-home-assistant/wiki/Tuya-v2-%E7%89%88%E6%9C%AC%E8%AF%B4%E6%98%8E%E4%B9%A6)

## V1.3.1

### Release Date

2021.07.04

### New Supported Products

- Circuit Breaker (dlq)
- Luminance Sensor (ldcg)

### Fixed Issues

- Fixed the issue where contact sensors cannot be added. [14](https://github.com/tuya/tuya-home-assistant/issues/14)[37](https://github.com/tuya/tuya-home-assistant/issues/37)
- Fixed the issues where some color lights cannot be turned on. [42](https://github.com/tuya/tuya-home-assistant/issues/42)
- Fixed the issues where some humidifiers cannot work correctly. [36](https://github.com/tuya/tuya-home-assistant/issues/41)

### New Features

- Removed the **Region** field that is previously required when you set up your Tuya credential.

## V1.3

### Release Date

2021.06.30

### Important Notes

New IoT projects created after 2021-06-30 must use v1.3 or later version as the Tuya Open API sign algorithm is updated.

### Supported New Products

- Pet water feeder (cwysj)
- Robot Vaccum (sd)
- Thermostat (wk)

### Fixed Issues

- Support current, power, voltage on some devices, like socket, power strip and switch [#17](https://github.com/tuya/tuya-home-assistant/issues/17)
- Support vacuum [#9](https://github.com/tuya/tuya-home-assistant/issues/9)
- Support Thermostat [#7](https://github.com/tuya/tuya-home-assistant/issues/7)
- Support Pet Water Feeder [#23](https://github.com/tuya/tuya-home-assistant/issues/23)
- Fix AC shows incorrect temperature [#15](https://github.com/tuya/tuya-home-assistant/issues/15)

### New Features

- Replace print with python logging
- Update [tuya-iot-python-sdk](https://github.com/tuya/tuya-iot-python-sdk/releases) to 0.3.0

<div>
        &copy; 2014 - 2021 Tuya Inc. All Rights Reserved.
</div>