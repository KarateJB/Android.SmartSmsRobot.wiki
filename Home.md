# Smart SMS Robot Guide

<p align="center">
  <img src="https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/001.jpg" alt="main"/>
</p>

## Features

<p align="center">
  <img src="https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/002.jpg" alt="features"/>
</p>

| Feature | Description |
|:--------|:------------|
| SMS event | A **SMS event** means a SMS sending schedule. Your SMS will be send at you scheduled time automatically. |
| SMS Browser | When you get a SMS, you can save it and lock it. The locked SMS will be encrypted and only you can see the decrypted content. |
| Backup & Recovery | Export/Import your data includes saved SMS in Smart SMS Robot. |
| Guide | Learn how to use **Smart SMS robot**. |
| Language/語言 | Choose the language of User interface. |

## SMS Event

### Create SMS Event

#### 1. Select the receivers from your Phonebook

![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/003.jpg)

#### 2. Set the date and time when your SMS will be sent

![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/004.jpg)

#### 3. Edit your SMS message

![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/005.jpg)  ![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/006.jpg)

#### 4. Save SMS Event

You can also enable 【Send GEO?】 to append your GPS position behind you message.
Or enable 【Send Log?】 to send back a log to yourself.

![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/007.jpg)

#### 5. Confirm SMS Events

The saved SMS events are listed on 【Records】.

![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/008.jpg)

### Edit Saved SMS Event

In 【Records】, click any SMS event to show the dialog as the following picture.
Choose **Update** and edit settings, click **Update** after everything is done. 


![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/010.jpg)  ![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/011.jpg)  ![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/012.jpg)

### Delete Saved SMS Event

In 【Records】, click any SMS event to show the dialog and choose **Delete**.

![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/013.jpg)


### Optional Settings

![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/014.jpg)

- Startup Service on/off
  - Enable it to start **Smart SMS Robot** service automatically when your mobile phone power on.
  - **Smart SMS Robot** service will be started when you open the APP.
  - Note that scheduled SMS WILL NOT be sent if **Smart SMS Robot** service is turned off or terminated.
- Send Notification on/off
  - A message will appears in your notification line when a scheduled SMS had been sent successfully.
- Send-Log on/off
- Send-My-GPS on/off



## Lock/Unlock SMS

If **Smart SMS robot** is working, it will pop up once you receive a new SMS.
Click **Save** to save the SMS and review your saved SMS in 【Browse】.

![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/015.jpg)

Now try 【Lock】, set a password and all the saved SMS will be encrypted.

![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/016.jpg)  ![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/017.jpg)


Use 【Unlock】 to decrypt your SMS by the password.

![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/018.jpg)


## Backup and Recovery

### Backup

Go to【Backup&Recovery】, click **Backup** and the database will be copied to your SD card. 
The default path is `sdcard\Smart SMS robot\SMART_SMS_ROBOT.db`.

> - SD card in your mobile phone is required for **Backup**.
> - The previous backup will be overwritten.

![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/019.jpg)  ![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/020.jpg)

### Recovery

While you have a backup database file in your SD card, click **Recovery** to recover the data.

![](https://github.com/KarateJB/Android.SmartSmsRobot/blob/master/assets/021.jpg)


## FAQ

1. How to get Smart SMS Robot?
   
   This was my side project in 2011 and it is not no longer maintained.
   I removed the APK from Google Play Store and there is no way that you can install it from Google Play Store.

2. Is sending SMS FREE by using **Smart SMS Robot**?
   
   **Smart SMS Eobot** is NOT a SMS service. It sends a normal SMS through your telecommunication service. So the cost depends on your country and telecommunication companies.






