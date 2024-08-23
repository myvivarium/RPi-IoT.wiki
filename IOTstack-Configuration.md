> [!IMPORTANT]  
> Start the IOTstack Configuration **only after** all the [Pi configuration steps](Pi-Configuration-Steps) have been completed.

1. Once you have remoted into the Pi, open a terminal:

    ````
    sudo apt install -y curl
    curl -fsSL https://raw.githubusercontent.com/SensorsIot/IOTstack/master/install.sh | bash
    ````
    The Pi will automatically restart, so you will lose the remote connection. Select 'no' when prompted by the TigerVNC viewer application. Restart
    the TigerVNC server using `ssh` from your client laptop or computer
    ````
    ssh pi@<IP address of pi>
    ````
    or, if you already have DuckDNS setup, then:
    ````
    ssh pi@<domain-of-pi>.duckdns.org
    ````
    Enter authentication credentials, and then:
    ````
    tigervncserver
    ````
    Access vncserver from the tigervnc viewer application and open a terminal

3. Check for and `cd` into the IOTstack folder
    ````
    ls
    cd IOTstack/
    ````

4. Enter the IOTstack menu:
    ````
    ./menu.sh
    ````
    Maximize terminal screen for best view

5. Build Stack -> X duckdns; X grafana; X influxdb; X portainer-ce
    Hit Escape

6. Open a browser and start a DuckDNS account or login to an existing one: **[Link](https://www.duckdns.org/)** and add a domain - make sure your pi's public ip is same as the duckdns domain displayed

7. Go back to the terminal and while in the IOTstack folder:
    ````
    nano docker-compose.override.yml
    ````
    Paste the content below into the window adding the necessary details:
    ````
    version: '3.6'
    services:
      duckdns:
        environment:
         TOKEN: <Your DuckDNS TOKEN>
         SUBDOMAINS: <Your DuckDNS domain>
    ````
    Hit Ctrl+x, then y, then enter

8. Now modify the IOTstack config yaml file: 
    ````
    nano docker-compose.yml
    ````
    The Grafana settings in particular need to modified. Modify the setting to match this example: **[Link](https://github.com/myvivarium/RPi-IoT/blob/2a471094a8ffc1d36e3948bc366b93bbafc1d9ab/IOTstack-config.txt){:target="_blank"}**

    Hit Ctrl+x, then y, then enter

9. If you're not already in it, `cd` into the IOTstack folder and start the IOTstack menu:
    ````
    cd IOTstack/
    ./menu.sh
    ````
    Docker commands -> Start stack -> hit enter -> Wait for stack to complete a few installation steps -> Go back -> Exit

    Verify the docker containers are running:
    ````
    docker ps
    ````

10. Let's create an influxdb database for the sensor data and then quit. We will send sensor data to this database later.
    ````
    docker exec -it influxdb influx
    ````
    ````
    create DATABASE multisensors
    ````
    ````
    quit
    ````
    
Once the above steps are completed, you can proceed to **[I2C sensor configuration](I2C-sensor-configuration)**