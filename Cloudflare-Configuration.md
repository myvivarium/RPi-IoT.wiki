> [!IMPORTANT]  
> Start the Cloudflare Configuration **only after** all the [Service File Configuration](Service-File-Configuration) steps have been completed.

1. Open a browser and add the domain you registered to access the sensor data to Cloudflare (See **[Pre-requirements](Pre-requirements)**)

2. We will now install the arm64 version of Cloudflared on the Pi. Open a terminal:
    ````
    sudo wget -O cloudflared https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64
    ````
    ![](https://github.com/myvivarium/RPi-IoT/blob/bea21518b761f6f682d73ab3dad43e722ce1dc79/images/Cloudflared-3.png)

    ````
    sudo mv cloudflared /usr/local/bin
    sudo chmod +x /usr/local/bin/cloudflared
    cloudflared -v
    ````
    ![](https://github.com/myvivarium/RPi-IoT/blob/bea21518b761f6f682d73ab3dad43e722ce1dc79/images/Cloudflared-4.png)

3. Make sure you have already logged into your cloudflare account so you don't have to enter credentials again
    ````
    cloudflared login
    ````

4. Select the domain that you registered with cloudflare in order to add a tunnel and hit authorize. If everything worked you should recieve a "Success" notification. Close the browser window

5. On the terminal, create a tunnel and give it a name
    ````
    cloudflared tunnel create <NAME>
    ````
    Make a note of the tunnel ID and the location of the credentials json file

6. Back to cloudflare on the browser, add a DNS Record on the domain where grafana will be accessed with type: CNAME, Name: choose any name, Content: \<tunnel id\>.cfargotunnel.com and then hit save:

    <img src="https://github.com/myvivarium/RPi-IoT/blob/89d6cb31e7f2c895232fce897eefd7052d924004/images/Cloudflared-1.png" width="800">

    <img src="https://github.com/myvivarium/RPi-IoT/blob/89d6cb31e7f2c895232fce897eefd7052d924004/images/Cloudflared-2.png" width="800">

7. Now let's configure the tunnel to access grafana: switch back to terminal
    ````
    sudo nano /home/pi/.cloudflared/config.yml
    ````
    The file should look like this:
    ````
    tunnel: XXX <Enter tunnel ID here>
    credentials-file: /home/pi/.cloudflared/<name of credentials file - same as tunnel ID>.json
    
    ingress:
      - hostname: <domain that you selected preceded by a CNAME for the domain which will be specific to accessing this instance of grafana graphing values from this particular Pi and sensor assembly>
        service: http://localhost:3000
      - service: http_status:404

    ````
    Ctrl+X -> Y -> Enter

8. `cd` into the cloudflared folder and check if all necessary files are present - you should typically have 20 files
    ````
    cd /home/pi/.cloudflared
    ls -al
    ````
9. Run the tunnel:
    ````
    cloudflared tunnel run <Tunnel name>
    ````
    ![](https://github.com/myvivarium/RPi-IoT/blob/dd9c95de542b9a86e1a010b3199ac035e624ea1f/images/Cloudflared-5.png)

10. In another terminal, in order to run the tunnel as a service
    ````
    sudo cloudflared --config /home/pi/.cloudflared/config.yml service install
    ````
    Output should be something like this:
    ![](https://github.com/myvivarium/RPi-IoT/blob/43a963442e574385aeb559a7e2b456437f0dacb8/images/Cloudflared-6.png)
    
    ````
    sudo systemctl start cloudflared
    systemctl status cloudflared
    ````

    ![](https://github.com/myvivarium/RPi-IoT/blob/43a963442e574385aeb559a7e2b456437f0dacb8/images/Cloudflared-7.png)

    Check if cloudflared runs as it should upon reboot:
    ````
    sudo shutdown -r now
    ````
    After reboot:
    ````
    systemctl status cloudflared
    ````
    You should see the same output as the screenshot above.

Once the above steps are completed, you can proceed to **[Final Security Steps](Final-Security-Steps)**