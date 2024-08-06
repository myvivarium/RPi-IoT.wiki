1. Connect the 128 GB micro SD card to a computer or laptop which you will use for initial install and Pi management.

2. Image the SD card with the 64-bit Raspberry Pi Bookworm OS using the Raspberry Pi Imager software: **[Link](https://www.raspberrypi.com/software/)**.

![](https://github.com/myvivarium/RPi-IoT/blob/897bbc5b89bfdca452b67b434f6a7ec601beba4a/images/Pi-imaging.gif)

> [!NOTE]  
> While any 64-bit OS may be installed on the Pi, we have successfully tested our system using the Raspberry Pi 64-bit Bookworm OS

3. Make sure you have a monitor, keyboard, and a mouse connected to the Pi. Insert the SD card into the Pi and power it up.

4. During initial setup, make sure the Pi has the username 'pi'

> [!NOTE]  
> Steps 5-11 below are for using TigerVNC to remote into the Pi so a monitor connection is not always required

5. Open a terminal:
    ````
    sudo raspi-config
    ````
    - Select Display options -> VNC resolution -> 1280X720
    - Select Interface options -> SSH -> enable; VNC -> enable; I2C -> enable

6. Go back to the terminal:
    ````
    sudo apt update && sudo apt upgrade
    sudo apt install tigervnc-standalone-server
    sudo nano /etc/tigervnc/vncserver-config-mandatory
    ```` 
    Scroll to the `localhost` section and change the config to:
    ````
    # $localhost should the TigerVNC server only listen on localhost for
    #            incoming VNC connections
    #
    # $localhost = "yes";
    $localhost = "no";
    ````
    Hit Ctrl+x, then y, then hit enter to save

7. Set a password to access the tigervnc session
    ````
    sudo tigervncpasswd
    ````
    Type `n` when it asks for the `viewer-only password`

8. Now open raspi-config
    ````
    sudo raspi-config
    ````
    Advanced options -> Wayland -> Change to X11 -> \<OK\> -> \<finish\> and reboot

9. Open terminal and initiate the tigervnc server
    ````
    tigervncserver
    ````
    You should see tigervnc server details

10. Open and browser and start a free DuckDNS account **\[[Link](https://www.duckdns.org)\]** or login to an existing one. Add the Pi's IP address to a unique sub-domain. Make a note of the Pi's IP. A DuckDNS especially comes in handy if the Pi gets assigned a new IP address upon restart.

    <img src="https://github.com/myvivarium/RPi-IoT/blob/397e18b57386b4356e00cfed8d320a2c552830e2/images/DuckDNS.png" width="800">

11. Install TigerVNC on the computer you are trying to connect from: **[Link](https://tigervnc.org/)**. Once installed, start the application and enter the VNC server details (the machine you are connecting to - the Pi) as \<IP address of raspberry pi\>:5901 (making sure that the computer you are trying to connect from is also on the same network to which the Pi is connected)

> [!IMPORTANT]  
> The TigerVNC server has to be restarted on the Pi each time the Pi restarts. Use ssh to do this:
>````
> ssh pi@<IP address of pi>
>````
> enter authentication credentials and then:
> ````
> tigervncserver
> ````

12. Once you have remoted in, you can perform all management or maintenance on the Pi remotely. 

> [!NOTE]  
> If the Pi's IP changes, use DuckDNS to identify the IP of the Pi. You can also ssh into the Pi if preferred.

Once the above steps are completed, you can proceed to **[IOTstack configuration](IOTstack-configuration)**