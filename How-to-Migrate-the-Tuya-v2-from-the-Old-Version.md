Regarding the installation of the new Tuya Home Assistant integration, we provide two options for different situations. The first option is to delete the old Tuya Home Assistant integration and migrate to the new version. The second option is to install the new version and keep the old version as it is, because the old and new versions can coexist. This topic describes how to migrate to the new version from the old version.

## Background

We always strive to provide the best development experience possible and keep updating our Home Assistant integration capabilities. Since the old version of Tuya Home Assistant integration supports limited categories and control commands, now we bring you our new integration with extended support for more categories and commands.

Our new integration is built on Tuya's standard APIs and tackles the limits of categories and accessible control commands. We deliver more development-friendly features including virtual device debugging, official authorization, and technical supports, which will help you efficiently work on development with the Tuya ecosystem.

The following table lists the differences between the old and new version:

| Items | Old integration | New integration |
|:----|:----|:----|
| Supported category | Since the old interface only applies to voice control scenarios and six types of Tuya's devices, the control commands and device types are obviously limited. | Built on Tuya's standard OpenAPI, the new integration supports devices of all types and most of the control commands. <blockquote>**Note**: It supports all the devices that are controlled based on cloud-to-cloud connectivity. For more information, see [Standard Instruction Set](https://developer.tuya.com/en/docs/iot/standarddescription?id=K9i5ql6waswzq). |
| Driver development | Supports real device testing only. | Supports option for testing virtual devices, which improves the efficiency of debugging drivers for different categories. |
|Verification method|Not supports official verification. | Supports Tuya official secure authorization and verification to protect your account from intrusion. |
| Technical support | No Tuya official support provided. | Supports Tuya official technical support and integration iteration. If you have any problems, submit a [service ticket](https://service.console.tuya.com/8/3/create?source=support_center) to request support.|
| Operation on Tuya IoT Platform | No operation is needed on the Tuya IoT Platform. | Create a cloud project of Smart Home PaaS on the Tuya IoT Platform. |
| Installation | Official installation method of Home Assistant. | Two options: copy method and HACS installation |
| Integration initialization | Requires four items of information: Account of Tuya IoT Platform, Account Password, Country Code, and Mobile App. | Requires seven items of information: Region, Access ID, Access Secret, Mobile App, Country Code, App Account, and App Account Password. <blockquote><b>Note</b>: Regarding the Mobile App, you must select the one you used to link devices on the Tuya IoT Platform. |
| App | Supports Tuya Smart, Smart Life, and Jinvoo Smart. | Supports Tuya Smart and Smart Life currently. To request support for OEM apps, submit a [service ticket](https://service.console.tuya.com/8/3/create?source=support_center) and let us know.
| Response speed | Second | Millisecond |


## Things to note

* If you have never created a cloud project of **Smart Home PaaS** type on the [Tuya IoT Platform](https://iot.tuya.com/cloud/), you can create one directly. For more information, see [Create cloud project](#new).


* If you have created a cloud project of **Smart Home PaaS** type before May 25, 2021, you need to unlink devices in your old project and then go through the **Link Devices** process for your new project. For more information, see [Migrate from old project](#old).

    > **Note**: If you have already created two cloud projects of **Smart Home PaaS** type, you need to sign up for a new account on the [Tuya IoT Platform](https://iot.tuya.com/cloud/) and create a cloud project again.


## Procedure

>**Note**: During migration, the automation setup of the old Tuya Home Assistant Integration cannot run on the Home Assistant.


### Operation on the Tuya IoT Platform

<span id=new></span><big>**Create cloud project** </big>
Before installation, you need to create a cloud project of **Smart Home PaaS** type on the [Tuya IoT Platform](https://iot.tuya.com/cloud/). For more information about project creation, see [Tuya IoT Platform Configuration Guide Using Smart Home PaaS](https://developer.tuya.com/en/docs/iot/Platform_Configuration_smarthome?id=Kamcgamwoevrx).

<br>


<span id=old></span><big>**Migrate from old project (for project of Smart Home PaaS type created before May 25, 2021)**</big>
1. Log in to the [Tuya IoT Platform](https://iot.tuya.com).
2. In the navigation pane on the left, click **Cloud** > **Projects**. Select your project of **Smart Home PaaS** type.
    ![Old project](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16226298483a3ad1eeaac.png)

3. Click **Link Devices** > **Link devices by App Account** and unlink the app.
    ![Unlink](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622629854320f3ed9225.png)

4. Create a new cloud project of **Smart Home PaaS** type. For more information about the procedure, see [Tuya IoT Platform Configuration Guide Using Smart Home PaaS](https://developer.tuya.com/en/docs/iot/Platform_Configuration_smarthome?id=Kamcgamwoevrx).
5. In your new project, click **Link Devices** > **Link devices by App Account**. Click **Add App Account** and scan the QR code with the Tuya Smart or Smart Life app.
    ![Add app account](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622629857c5a8128d537.png)

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16226298608042ef8d898.png" width="50%" alt="[Add app account">


### (Optional) Delete the old version

1. Log in to the Home Assistant.
2. Select **Configuration** > **Integrations**.
3. On the **Integrations** tab, select **⋮** > **Delete**.
    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622032530158e850e27d.png" width="80%" alt="Delete">

### Install the new integration

For more information about installing new integration, see [How to Use Tuya Home Assistant Integration](https://developer.tuya.com/en/docs/iot/Home_Assistant_Integration?id=Kamcjcbvk2mu8).