> [!NOTE]  
> A Google Workspace account is needed to make a G-chat webhook App.

> [!IMPORTANT]  
> Start the steps below **only after** all the [Final Security Steps](Final-Security-Steps) steps have been completed.

1. Start a Google space using your workspace account, making sure to check "Allow external members to join"

    <img src="https://github.com/myvivarium/RPi-IoT/blob/6d0a75c0ce3f9ca50e5f3524578c382d90b92348/images/GChat-alert-0.png" width="400">

2. Click on the drop-down on the Space and select "Apps an Integrations", then click on "Add Webhooks":

    <img src="https://github.com/myvivarium/RPi-IoT/blob/6d0a75c0ce3f9ca50e5f3524578c382d90b92348/images/GChat-alert-1.png" width="600">

3. Give the webhook app a name and assign an icon URL. You can use the default google chat icon URL: `https://developers.google.com/chat/images/chat-product-icon.png`. Click Save.

    <img src="https://github.com/myvivarium/RPi-IoT/blob/6d0a75c0ce3f9ca50e5f3524578c382d90b92348/images/GChat-alert-2.png" width="600">

4. You will see the webhook you just created and other webhooks that may be active in your space. You will find the Webhook URL here - click on the three dots and copy the URL.

   <img src="https://github.com/myvivarium/RPi-IoT/blob/6d0a75c0ce3f9ca50e5f3524578c382d90b92348/images/GChat-alert-3.png" width="600">

> [!CAUTION]
> Please do not share your Webhook URL publically, since this is a security risk.

5. Login to your Grafana instance that is hosted online, click on the three horizontal lines on the top left hand side, select Dashboards, and move your sensor dashboard (MyVivarium sensor data) into another folder (myvivarium):

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-4.png" width="800">

6. Now click on Alerting -> Contact Points -> Add Contact Point:
    
    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-5.png" width="800"> 

7. Assign a name, select the integration as Google Chat, and copy the webhook URL from the google space. Mention a title and message related to the alert:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-6.png" width="800">

8. Test the alert by clicking on the Test button and you will see this:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-7.png" width="800">

    Go ahead and "Send Test notification" and if everything works, you should see a message from your webhook in the google space:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-8.png" width="800">

Now that the alert integration with G-Chat is working, we will start defining some policies of when you should receive notifications. But before that, let's discuss the logic of alerts and alert notifications. Let's say you want to be alerted on an abnormal event - say, the light/dark cycle malfunctioning in the vivarium rooms. Malfunctions can happen in two ways:
- Lights OFF when it should not be OFF i.e. during the light phase
- Lights ON when it should not be ON i.e. during the dark phase

So we will define **two separate alerts** based on these types of malfunction. Now since in Grafana the "alert rules" i.e. conditions for both the alerts will be evaluated during both light and dark cycles, we also have to incorporate a "muting" policy i.e. you would not want to be notified when the alert for the daytime i.e. when the alert that detects the lights being OFF is activated during the dark cycle. In order to incorporate this muting, we will define two time phases for when notifications will be sent:
- A **daytime-mute** which will mute notifications of the lights being ON between 5 AM - 7 PM (buffer of 1 hr given the light/dark cycle in our vivarium is 6 AM - 6 PM)
- A **nighttime-mute** which will mute notifications of the lights being OFF between 5 PM - 7 AM.

9. Go to Notification Policies -> Add Mute Timing. Add the daytime-mute:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-9.png" width="800">

10. Now add another Mute Timing - the nighttime-mute. This will be split into two time ranges (Add another time range button) (17:00 to 24:00 and 00:00 to 07:00):

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-10.png" width="800">
    
    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-11.png" width="800">    

11. Now we will add some notification policies. Click on the three dots next to the "New nested policy" in "Default policy" and add a label "nighttime" with operator "=" and value "1". Select Google chat contact point and add the nighttime-mute to this policy:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-12.png" width="800">

    Click Save policy. Now make another "New nested policy" as before, this time with nighttime = 0 and add daytime-mute to this policy:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-13.png" width="800">

    Both policies should look like this:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-14.png" width="800">

    And mute timings like this:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-15.png" width="800">

12. Now we will set the first alert rule - to define conditions to alert when the room lights are OFF. Go to Alert rules and give it a name (holding-room-lights-Off) and select "InfluxDB" for "A" and in the measurement select "illuminance". Make sure to select "Options" next to "InfluxDB" and type in `43200` without any commas for "Max Data Points" and `1s` for "Min interval":

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-16.png" width="800">

    Next, scroll down to expressions and select "Mode" as "Drop Non-numeric values", and under "Threshold", mark "IS BELOW" as whatever number the illuminance threshold for determining "lights OFF" should be. In our case it is 50:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-17.png" width="800"> 

    Now test the alert condition by clicking on "Preview" and you will see something like this if you are testing lights OFF during the lights ON cycle:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-18.png" width="800">

    The alert is not activated since lights are not OFF.

    Add the evaluation behavior i.e. at what time-interval you want the rule to be evaluated. In terms of illuminance we have set a time of 15 minutes with a pending period of 15 minutes. Which means that if the lights are OFF for >30 minutes, an alert will be sent:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/2d4d82ffb3a31021253fa2193ab349538cb62b46/images/GChat-alert-18-1.png" width="800">

> [!TIP]
> Adjust your sensor threshold values, notification policies, and evaluation time interval based on your specific situation since this will vary across applications.

13. Add annotations for your alert:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-19.png" width="800">

    Finally, type into the labels and notifications the labels that you had provided in the notification policies i.e. nighttime = 1 or 0 and hit enter to add:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-20.png" width="800">

    You can preview routing and see if your notification policies and muting are being used:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-21.png" width="800">

14. Next we will set the second alert rule for lights ON in a similar way:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-22.png" width="800">

    Except this time Input B is ABOVE the threshold i.e. 50 and since testing was done during lights ON i.e. above threshold the alert is firing:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-23.png" width="800">

    Assign the annotation, and the label and notification and preview:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/ddfe79a33e19bc93bfb183176f8b0017338de2be/images/GChat-alert-24.png" width="800">

Give the system atleast 2 hours, and then it should be good to go! You may receive an alert prior to this - but not to worry. After a few hours, the alerts will only be sent based on your specific values provided. Keep in mind that this may have to be tweaked based on your specific application and need.

Testing of RPi-IoT system's G-Chat alert for abnormal Illuminance values:
![](https://github.com/myvivarium/RPi-IoT/blob/cd1cbba0bc05a313b97d57d876f53d0285ccf289/images/Event-Alert-GChat.gif)

Unless you are operating directly from the Pi, in order to get the "OPEN IN GRAFANA" link to work, the `docker-compose.yml` file inside the IOTstack folder should have the following added in the Grafana section:
````
GF_SERVER_ROOT_URL= https://your-specific-domain/
````