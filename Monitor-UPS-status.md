I have a APC Back-UPS 650VA UPS attached to my raspberry pi.

This UPS gives power to my main internet router, my raspberry pi and my QNAP NAS.

Monitor the UPS status is very useful to know when a power outage has occured (and receive a telegram notification) and also know when the power is back to normal.

**Note that the following configuration is not used any more. Since version 0.34 a nut sensor was released. I leave it here only for information purpose.**

To monitor the UPS status in Home Assistant I use a MQTT sensor.

### Publish the UPS status to MQTT

To publish the UPS status to MQTT I use [NUT] (http://networkupstools.org/).

Once you have NUT installed an running you can configure it to publish UPS status to MQTT topic.

To do this, just edit `/etc/nut/upsmon.conf` file and set the `NOTIFYCMD` command top publish the status to MQTT:

```
NOTIFYCMD "mosquitto_pub --cafile /etc/ssl/certs/ca-certificates.crt -h <mqtt_host> -p <mqtt_port> -u <mqtt_user> -P <mqtt_password> -t \"home/ups/status\" -r -m $NOTIFYFLAG"
```

I've also adapted the `NOTIFYMSG` values:

```
NOTIFYMSG ONLINE        "ONLINE"
NOTIFYMSG ONBATT        "ONBATT"
NOTIFYMSG LOWBATT       "LOWBATT"
NOTIFYMSG FSD           "FSD"
NOTIFYMSG COMMOK        "COMMOK"
NOTIFYMSG COMMBAD       "COMMBAD"
NOTIFYMSG SHUTDOWN      "SHUTDOWN"
NOTIFYMSG REPLBATT      "RPLBATT"
NOTIFYMSG NOCOMM        "NOCOMM"
NOTIFYMSG NOPARENT      "NOPARENT"
```

and `NOTIFYFLAG` values:

```
NOTIFYFLAG ONLINE       EXEC+SYSLOG
NOTIFYFLAG ONBATT       EXEC+SYSLOG
NOTIFYFLAG LOWBATT      EXEC+SYSLOG
NOTIFYFLAG FSD  EXEC+SYSLOG
NOTIFYFLAG COMMOK       EXEC+SYSLOG
NOTIFYFLAG COMMBAD      SYSLOG
NOTIFYFLAG SHUTDOWN     EXEC+SYSLOG
NOTIFYFLAG REPLBATT     EXEC+SYSLOG
NOTIFYFLAG NOCOMM       EXEC+SYSLOG
NOTIFYFLAG NOPARENT     EXEC+SYSLOG
```

![UPS Monitor](https://raw.githubusercontent.com/hokus15/home-assistant-config/master/UPS_monitor.png)
