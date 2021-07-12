This topic describes creating a  project on the Tuya IoT platform and connecting devices by your Tuya Smart or Smart Life account.

## Prerequisites

Registrate [Tuya Smart or Smart Life app](https://developer.tuya.com/en/docs/iot/tuya-smart-app-smart-life-app-advantages?id=K989rqa49rluq#title-1-Download).

## Create a project

1. Log in to the [Tuya IoT Platform](https://iot.tuya.com/).
2. In the left navigation bar, click **Cloud** > **Projects**.
3. On the page that appears, click **Create**.
4. In the **Create Project** dialog box, configure **Project Name**, **Description**, **Industry**, and **Availability Zone**. In the **Development Method** field, select **Smart Home PaaS** from the dropdown list.
	> **Note:** Select All Available Zone.
	
	<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622030427d285b460b84.png" height="300pt"/>

5. Click **Create** to continue project configuration.
6. In **Configuration Wizard**, select **Device status notification** API. 
    	<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622125804d11f95a118f.png" height="500pt"/>
	> **Note:** **Smart Home PaaS** API has been selected as default.
7. Click **Authorize**.
   
## Get authorization key

Click the created project to enter the **Project Overview** page and get the **Authorization Key** used to make API calls. 


<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/162208268849af51b8af3.png" height="300pt"/>

## Link devices by app account

Link devices by your app account and copy the **Device ID** in the **Device List** to the clipboard for specifying `device_id` later.

1. Navigate to the **Link Devices** tab.
2. Click **Link devices by App Account** > **Add App Account**.
    ![app account.png](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/goat/20210407/0b29081957d64fc7b4babb676674b03f.png)
3. Scan the QR code that appears using the **Tuya Smart** app or **Smart Life** app. 
    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16220137160a864a6099d.png" height="300pt"/>
4. Click **Confirm** on your **Tuya Smart** or **Smart Life** app. 
5. Navigate to the **Device List** tab. You can find the devices that have been added through your **Tuya Smart** or **Smart Life** account.
	![image.png](https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/goat/20210407/cf3e32f2f42548188e406e45b852ef6a.png)
