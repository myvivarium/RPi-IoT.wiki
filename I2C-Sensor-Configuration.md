> [!IMPORTANT]  
> Start the I<sup>2</sup>C Configuration **only after** all the [IOTstack configuration](IOTstack-Configuration) steps have been completed. Additionally, make sure the sensors have been connected to the Pi in the configuration shown in the [Materials](/RPi-IoT/wiki/Materials/) section

OPTIONAL: Before installing libraries for the sensors run the following to not recieve "error: externally-managed-environment" error:
````
sudo rm /usr/lib/python3.11/EXTERNALLY-MANAGED
````
1. Let's install all the libraries for the sensors including some general ones
    ````
    sudo apt-get install -y i2c-tools libgpiod-dev python3-libgpiod
    sudo pip3 install adafruit-blinka adafruit-platformdetect
    ````
    Temperature and humidity sensor:
    ````
    sudo pip3 install adafruit-circuitpython-sht31d
    ````
    Illuminance sensor:
    ````
    sudo pip3 install adafruit-circuitpython-veml7700
    ````
    Presence sensor:
    ````
    sudo pip3 install adafruit-circuitpython-vl53l1x
    ````

2. Let's check the I<sup>2</sup>C port to see if all three sensors are detected
    ````
    i2cdetect -y 1
    ````
    If all sensors are detected, it should look like this (with addresses 10, 29, and 44 responding):

    ![](https://github.com/myvivarium/RPi-IoT/blob/abe74c9647844f3346e8cee224de81132ed4b795/images/i2c-detect.png)

Once the above steps are completed, you can proceed to **[InfluxDB and Grafana Configuration](InfluxDB-and-Grafana-Configuration)**

> [!TIP]
> If you need to use more than one sensor with the same address, such as two SHT31 temperature and humidity sensors, then you will need to incorporate a [multiplexer](https://www.adafruit.com/product/5664)
