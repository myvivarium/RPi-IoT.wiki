> [!IMPORTANT]  
> Start the Final Security Steps **only after** all the [Cloudflare Configuration](Cloudflare-Configuration) steps have been completed.

Add Zerotrust policies for security - go to Zerotrust tab on cloudflare -> Access -> Add an application -> Follow the screenshots below:

<img src="https://github.com/myvivarium/RPi-IoT/blob/ea4c5f24c5c416611cfb68ae245ea39f3e40e37f/images/Cloudflared-8.png" width="800">

<img src="https://github.com/myvivarium/RPi-IoT/blob/ea4c5f24c5c416611cfb68ae245ea39f3e40e37f/images/Cloudflared-9.png" width="800">

<img src="https://github.com/myvivarium/RPi-IoT/blob/ea4c5f24c5c416611cfb68ae245ea39f3e40e37f/images/Cloudflared-10.png" width="800">

<img src="https://github.com/myvivarium/RPi-IoT/blob/ea4c5f24c5c416611cfb68ae245ea39f3e40e37f/images/Cloudflared-11.png" width="800">

<img src="https://github.com/myvivarium/RPi-IoT/blob/ea4c5f24c5c416611cfb68ae245ea39f3e40e37f/images/Cloudflared-12.png" width="800">  

Now if you open a browser from anywhere and type in the domain linked to the tunnel - you will be taken to the main grafana page.

Once the above steps are completed, you can proceed to **[Integration with MyVivarium](Integration-with-MyVivarium)**