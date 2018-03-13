I've configured the system to get instant notifications using telegram including snapshots when one of the cameras triggers a motion detection.

### Motion detection activation
Motion detection is activated automatically as soon as no one is at home.

I have an assistant that doesn't use the WiFi so (appart from legal implications) I cannot track her device with nmap.

My wife and I share a Google Calendar where she introduces her working shifts. As the assistant working hours varies depending on my wife's working shift I use the Google Calendar component to automatically set her presence.

I also have a virtual device to temporarily set as 'home' when actually no one of the family is at home. To do so, I've created a switch to enable a delay to activate motion detection and a slider to configure the delay in minutes.

![Security activation delay](https://raw.githubusercontent.com/hokus15/home-assistant-config/master/security_activation_delay.png)

### Cameras configuration
The configuration for my cameras has been set to upload a snapshot to an FTP every time a motion is detected.

You have to tweak the camera configuration (sensibility, motion detection zones, number of snapshots taken,...) to fit your needs (and not get too many notifications).

Each camera uploads the snapshots into a different folder in the same FTP.

### FTP
The FTP is configured in the same Raspberry Pi Home-Assistant is installed.

To avoid draining the SD space I've set a daily crontab to delete snapshots older than 7 days.

This is how the crontab configuration looks like:
```
0 0 * * * sudo find /home/camera/* -mtime +7 -exec sudo rm {} \;
```

### incron

We need to connect the FTP with home-assistant. To achieve this I've used incron.

As described in [iNotify website] (http://inotify.aiken.cz/?section=incron&page=about&lang=en): *This program is an "inotify cron" system. It consists of a daemon and a table manipulator. You can use it a similar way as the regular cron. The difference is that the inotify cron handles filesystem events rather than time periods.*

I've configured incron to execute a script called `motion_detected.sh` every time a new file is written and closed in the FTP folders.

This is how it looks like my incrontab configuration:
```
/home/camera/C1/snap IN_CLOSE_WRITE sudo bash /home/pi/motion_detected.sh $@/$# recibidor
/home/camera/FI9853EP/snap IN_CLOSE_WRITE sudo bash /home/pi/motion_detected.sh $@/$# piscina
/home/camera/WVC54CGA/snap IN_CLOSE_WRITE sudo bash /home/pi/motion_detected.sh $@/$# caseta
```

### Send pictures using telegram
The script `motion-detected.sh` check the current status of the alarm, if it's already triggered, it exits, otherwise calls home-assistant API to turn on the `notify_motion_detection_script`.
It waits for 10 seconds and publishes alarm status 1 to MQTT topic `home/camera/<camera name>/alarm` (that means, alarm triggered). After that, a notification is sent using Telegram including the snapshot.

It gets 2 parameters:
  1. Name of the snapshot file name
  2. Name of the camera that triggered the alarm

To run the script without providing a password to Home-Assistant, I've added `127.0.0.1` to `trusted_networks` list in `configuration.yaml` file.

This is how the script looks like:
```
#!/bin/sh
alarm_status=`mosquitto_sub --cafile /etc/ssl/certs/ca-certificates.crt -h <mqtt_host> -p <mqtt_port> -u <mqtt_user> -P <mqtt_password> -t "home/camera/$2/alarm" -C 1`
if [ $alarm_status -eq 0 ]; then
    curl -s -X POST -H "Content-Type: application/json" -d '{"data": {"file": "'$1'", "camera": "'$2'"}}' "http://localhost:8123/api/services/script/notify_motion_detection"
fi
```

The `home/camera/<camera name>/alarm` topic is back to 0 after 30 seconds using an automation.
