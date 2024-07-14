> [!IMPORTANT]  
> Start the Service File Configuration **only after** all the [InfluxDB and Grafana Configuration](InfluxDB-and-Grafana-Configuration) steps have been completed.

1. To ensure the influxdb-multisensor.py script runs even if the device reboots, we will use a service file.
    ````
    sudo nano /lib/systemd/system/influxdb-multisensor.service
    ````

2. Copy and paste the contents from `influxdb-multisensor.service` [found within the RPi-IoT folder or here: **[Link](https://github.com/myvivarium/RPi-IoT/blob/3b7bb15343f2f2a57d06eb8e16ad353a92fbe11d/multisensors/influxdb-multisensor.service)**] into the new service file making sure to check the `WorkingDirectory` and `ExecStart` file path locations match the location of the "multisensors" folder

 