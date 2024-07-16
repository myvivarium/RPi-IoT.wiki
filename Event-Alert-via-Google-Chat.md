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

    <img src="https://github.com/myvivarium/RPi-IoT/blob/6d0a75c0ce3f9ca50e5f3524578c382d90b92348/images/GChat-alert-4.png" width="800">
     