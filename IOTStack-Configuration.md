> [!IMPORTANT]  
> Start the IOTStack Configuration **only after** all the [Pi configuration steps](Pi-Configuration-Steps) have been completed.

1. Once you have remoted into the Pi, open a terminal:

    ````
    sudo apt install -y curl
    curl -fsSL https://raw.githubusercontent.com/SensorsIot/IOTstack/master/install.sh | bash
    ````

2. The Pi would have restarted, so you will have to restart the TigerVNC server using `ssh` from your client laptop or computer
    ````
    ssh pi@<IP address of pi>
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
    Modify the file as seen below
    ````
    version: '3.6'
    services:
      duckdns:
        environment:
         TOKEN: <Your DuckDNS TOKEN>
         SUBDOMAINS: <Your DuckDNS domain>
    ````

8. Now modify the IOTstack config yaml file: 
    ````
    nano docker-compose.yml
    ````
    The config yaml file should look like this: **[Link](

    


