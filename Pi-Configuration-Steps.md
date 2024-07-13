1. Connect the 128 GB micro SD card to a computer or laptop which you will use for initial install and Pi management

2. Image the SD card with the Pi Imager, using the 64-bit OS

![](https://github.com/myvivarium/RPi-IoT/blob/897bbc5b89bfdca452b67b434f6a7ec601beba4a/images/Pi-imaging.gif)

3. Insert the SD card into the Pi and boot up the Pi.

4. During initial setup, make sure the Pi has the username 'pi'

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
    ```` 