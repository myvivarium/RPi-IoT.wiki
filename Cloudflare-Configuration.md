1. Open a browser and add the domain you registered to access the sensor data to Cloudflare (See **[Pre-requirements](Pre-requirements)**)

2. We will now install the arm64 version of Cloudflared on the Pi. Open a terminal:
    ````
    sudo wget -O cloudflared https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64
    sudo mv cloudflared /usr/local/bin
    sudo chmod +x /usr/local/bin/cloudflared
    cloudflared -v
    ````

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
