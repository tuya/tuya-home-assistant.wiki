This topic describes how to use the new version of the Tuya Home Assistant integration.

## Configure Home Assistant
1. Open a browser, enter `localhost:8123` in the address bar, and press Enter.
2. Create an account and log in.
3. Select **Configuration** > **Integrations**.
    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622023121fd4f328f769.png" width="70%" alt="Integrations">
4. Navigate to the **Integrations** tab, and click **ADD INTEGRATION**.
    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16220233086cbe9b608af.png" width="70%" alt="Add integration">
5. Search for and install the **Tuya v2**.

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/162320853943fdfc9239d.png" width="50%" alt="Install Tuya integration">

6. In the **Tuya Integration** window, select **Smart Home PaaS**.

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16253075327a25e7f75f4.png" width="50%" alt="Smart Home">

7. Complete Tuya credential. Check out the table below and enter each item.
   <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1625307571eea67f6adf1.png" width="50%" alt="Smart Home">
<span id="config"></span>
    | Field | Description |
    | ------- | -------- |
    | Access ID and Access Secret| Go to your cloud project on [Tuya IoT Platform](https://iot.tuya.com/cloud/). Find the **Access ID** and **Access Secret** on the **Project Overview** tab.|
    | Mobile App | Must select the one you used to link devices on the Tuya IoT Platform. |
    | Country Code | The country you select on logging in to Tuya Smart or Smart Life app.  |
    | Account | Tuya Smart or Smart Life app account. |
    | Password | The password of your app account. |

    > **Note**: The app mentioned in the table must be the one you used to link devices on the Tuya IoT Platform.
 

8. Click **SUBMIT**.

    On the **Overview** page, you can find and control the devices and virtual devices of your cloud project on the [Tuya IoT Platform](https://iot.tuya.com/). 

   <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16220243200165bd87d07.png" width="90%" alt="Overview">

## FAQ

**Q1. My devices have been paired with the Tuya Smart or Smart Life app in the old integration. Can they be seamlessly migrated to the new integration?**

Yes. All the pairing information is stored in the Tuya IoT Cloud. For the paired devices, you do not need to go through the pairing process again. However, you need to configure the automations in Home Assistant after migration.


**Q2. I get an error message saying **Invalid authentication**. How to fix this issue?**

<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1625307700fdcba246516.png" alt="image" style="zoom: 80%;" />


Please check the following things:

* Your cloud project on the [Tuya IoT Platform](https://iot.tuya.com/cloud/) should be created after May 25, 2021. Otherwise, you need to create a new project or migrate data to a new project. For more information, see [Operation on the Tuya IoT Platform](https://developer.tuya.com/en/docs/iot/migrate-from-an-older-version?id=Kamee9wtbd00b#title-3-Operation%20on%20the%20Tuya%20IoT%20Platform).
* On the [Tuya IoT Platform](https://iot.tuya.com/cloud/), you have linked devices by using Tuya Smart or Smart Life app in your cloud project.
* You entered the correct account and password of the Tuya Smart or Smart Life app in the **Account** and **Password** fields. Note that the app account depends on which app (Tuya Smart or Smart Life) you used to link devices on the [Tuya IoT Platform](https://iot.tuya.com/cloud/).


**Q3. Will I be billed after the 1-year free trial of the API product expires?**

After expiration, you can renew the subscription for free. The Trial Edition allows you to use all free API products but puts limits on the quota of API calls. For more information about the quota, see the [Pricing](https://developer.tuya.com/en/docs/iot/membership-service?id=K9m8k45jwvg9j).

**Q4. I got the following error. How to fix it?**

```
[tuya-openapi] Response: {
  "code": 2406,
  "msg": "skill id invalid",
  "success": false,
  "t": 1624477851701
}
```

<br>

|Error Code|Error Message|Solution |
|:----|:----|:----|
|1004| sign invalid| Incorrect Access ID or Access Secret. Please refer to [Parameter Configuration](#config).
|1106|permission deny|<ul><li> App account not linked with cloud project: On the [Tuya IoT Platform](https://iot.tuya.com/cloud/), you have linked devices by using Tuya Smart or Smart Life app in your cloud project. For more information, see [Link devices by app account](https://developer.tuya.com/en/docs/iot/Platform_Configuration_smarthome?id=Kamcgamwoevrx#title-3-Link%20devices%20by%20app%20account).</li><li> Incorrect username or password: Enter the correct account and password of the Tuya Smart or Smart Life app in the **Account** and **Password** fields. Note that the app account depends on which app (Tuya Smart or Smart Life) you used to link devices on the [Tuya IoT Platform](https://iot.tuya.com/cloud/).</li><li>Incorrect availability zone: See [Availibity Zone](#ava) and select the correct availability zone.</li><li>Incorrect countycode: Fill the [code](https://countrycode.org/) of the country you select on logging in to Tuya Smart or Smart Life app.</li></ul>|
|1100|param is empty| Empty parameter of username or app. Fill the parameters refer to [Parameter Configuration](#config).
|2017|schema does not exist| Incorrect app selected. Select the app you used to link devcies in the cloud project.| 
| 2406 | skill id invalid | Make sure that your cloud project on the [Tuya IoT Platform](https://iot.tuya.com/cloud/) should be created after May 25, 2021. Otherwise, you need to create a new project or migrate data to a new project. For more information, see [Operation on the Tuya IoT Platform](https://developer.tuya.com/en/docs/iot/migrate-from-an-older-version?id=Kamee9wtbd00b#title-3-Operation%20on%20the%20Tuya%20IoT%20Platform).|
| 28841105 |No permissions. This project is not authorized to call this API| Some APIs are not authorized, please  [Subscribe](https://developer.tuya.com/en/docs/iot/applying-for-api-group-permissions?id=Ka6vf012u6q76#title-2-Subscribe%20to%20cloud%20products) then [Authorize](https://developer.tuya.com/en/docs/iot/applying-for-api-group-permissions?id=Ka6vf012u6q76#title-3-Authorize%20projects%20to%20call%20the%20cloud%20product). The following APIs must be subscribed for this tutorial: <ul><li>Authorization</li><li>Smart Home Devices Management</li><li>Smart Home Family Management</li><li>Smart Home Scene Linkage</li><li>Smart Home Data Service</li><li>Device status notification</li></ul>|