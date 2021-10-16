[![En](https://img.shields.io/badge/Docs-English-orange)](https://github.com/tuya/tuya-home-assistant/wiki/Install-Tuya-v2)[![Zh](https://img.shields.io/badge/Docs-中文-orange)](https://github.com/tuya/tuya-home-assistant/wiki/%E5%AE%89%E8%A3%85-Tuya-v2)

## 安装 Home Assistant
请参考 [Home Assistant 官方安装指导](https://www.home-assistant.io/installation/) 来安装 **Home Assistant Core**。
如果您使用 Windows 系统，则可以参考 [在 Windows 系统上安装 Home Assistant](https://github.com/tuya/tuya-home-assistant/wiki/%E5%9C%A8-Windows-%E7%B3%BB%E7%BB%9F%E4%B8%8A%E5%AE%89%E8%A3%85-Home-Assistant) 进行更本土化的安装。

您也可以参考涂鸦智能 Demo 中心的 [基于树莓派搭建 Home Assistant 开发环境](https://developer.tuya.com/en/demo/setuphomeassistantdevenv/?_source=b1441bb02314be3e594a0448891aac58) 在树莓派上进行安装。

## 安装涂鸦 Home Assistant 插件

>**注意**：涂鸦新版本 Home Assistant 插件（官方）可以和旧版本（第三方）兼容，两个版本可以同时安装，您无需先卸载旧版本后再安装新版本。

有以下两种安装方式：

* 拷贝文件安装
* 通过 [HACS](https://hacs.xyz/) 进行安装

### 拷贝文件安装

1. 下载 [tuya-home-assistant repo](https://github.com/tuya/tuya-home-assistant?_source=a8502ebc9cd2966eaef661d1945d4284).
2. 解压后把 `custom_components/tuya/` 文件夹中的内容拷贝至 Home Assistant 配置目录, 例如 `~/.homeassistant`.

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16238163372b1ef921aab.png" width="30%" alt="Installation">

### 通过 HACS 安装

1. 参考 [HACS 官方安装指导](https://hacs.xyz/docs/installation/installation/) 安装 HACS。

2. 参考 [HACS 初始化配置](https://hacs.xyz/docs/configuration/basic) 完成初始化配置。

3. 启动并登录 Home Assistant，选择 **HACS** > **Integrations** > **⋮** > **Custom repositories**。

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16221073906e836eba5eb.png" width="80%" />

4. 在地址栏中输入 `https://github.com/tuya/tuya-home-assistant`，并在 **Category** 下拉列表中选择 **Integration**后，单击 **ADD**。

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/162384530830e42682b3c.png" width="55%" />

5. 在弹出的对话框中，单击 **INSTALL**。

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16238453803774d728b74.png" width="55%" />

#### 重启 Home Assistant

在 Home Assistant 主页选择 **Configuration** > **Server Controls** > **RESTART** 重启 Home Assistant。
    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16242415480daab38307a.png" width="60%" />


#### 安装 Tuya v2

选择 **Configuration** > **Integrations** > **ADD INTEGRATION**, 输入关键字 **tuya** 后找到并安装 **Tuya v2**.
    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/162320853943fdfc9239d.png" width="50%" />

## 输入初始化配置信息

在涂鸦插件安装窗口中，选择 **Smart Home PaaS** 并单击 **SUBMIT**。提交后需要配置初始化参数。

<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16256397792068fafbcc9.png" width="30%"/>

请参考下列表格进行填写。 

| 参数项 | 描述 |
| ------- | -------- |
| Access ID 和 Access Secret| 访问 [Tuya IoT 平台云开发项目](https://iot.tuya.com/cloud/)，在对应项目的 **授权密钥** 区域中找到 **Access ID** 和 **Access Secret**.|
| 移动应用 | 必须为在涂鸦 IoT 平台上用来接入设备的 App。|
| 国家码 | 登录涂鸦智能或智能生活 App 时选择的国家对应的国家码。 |
| 账号 | 涂鸦智能或智能生活 App 账户。|
| 密码 | 涂鸦智能或智能生活 App 密码。 |

> **注意**: 表格中提到的 App 必须为在涂鸦 IoT 平台上用来接入设备的 App。
