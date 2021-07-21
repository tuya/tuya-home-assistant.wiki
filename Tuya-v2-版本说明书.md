[![En](https://img.shields.io/badge/Docs-English-orange)](https://github.com/tuya/tuya-home-assistant/wiki/Tuya-v2-Release-Notes) [![Zh](https://img.shields.io/badge/Docs-中文-orange)](https://github.com/tuya/tuya-home-assistant/wiki/Tuya-v2-%E7%89%88%E6%9C%AC%E8%AF%B4%E6%98%8E%E4%B9%A6)

## V1.3.1

### 发布日期

2021.07.04

### 新增支持品类

- 断路器 (dlq)
- 亮度传感器 (ldcg)

### 已修复问题

- 修复了无法添加接触传感器的问题。[14](https://github.com/tuya/tuya-home-assistant/issues/14)[37](https://github.com/tuya/tuya-home-assistant/issues/37)
- 修复了部分彩灯无法开启的问题。 [42](https://github.com/tuya/tuya-home-assistant/issues/42)
- 修复了部分加湿器无法正常工作的问题。 [36](https://github.com/tuya/tuya-home-assistant/issues/41)

### 新特性

- 删除了之前设置涂鸦凭证（初始化配置）时需要填写的 **地区** 字段。

## V1.3

### 发布日期

2021.06.30

### 重要事项

涂鸦 Open API 签名算法已更新，因此创建于 2021-06-30 之后的云开发项目必须使用 v1.3 或更高版本的插件。

### 新增支持品类

- 宠物喂食器 (cwysj)
- 吸尘器 (sd)
- 温控器 (wk)

### 已修复问题

- 支持部分设备的电流、功率和电压，比如插座、排插、开关。[#17](https://github.com/tuya/tuya-home-assistant/issues/17)
- 支持吸尘器。[#9](https://github.com/tuya/tuya-home-assistant/issues/9)
- 支持温控器。[#7](https://github.com/tuya/tuya-home-assistant/issues/7)
- 支持宠物喂食器。[#23](https://github.com/tuya/tuya-home-assistant/issues/23)
- 修复了空调温度显示错误。[#15](https://github.com/tuya/tuya-home-assistant/issues/15)

### New Features

- 由 print 替换日志输出方法为 logging。
- 更新 [tuya-iot-python-sdk](https://github.com/tuya/tuya-iot-python-sdk/releases) 至 0.3.0 版本。

<div>
        &copy; 2014 - 2021 Tuya Inc. All Rights Reserved.
</div>