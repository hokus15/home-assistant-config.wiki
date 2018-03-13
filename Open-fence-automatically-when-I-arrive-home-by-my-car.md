I've set up some automations to open the fence whan I arrive home with my car.

## Requirements:
### Hardware:
* My mobile phone.
* Old Android mobile phone (with data plan) that is plugged always (hidden) in the car.
* USB car power adapter.
* USB iBeacon.

### Software
* [Tasker](http://tasker.dinglisch.net) in both my mobile phone and the Car phone.
* [MQTT Publisher Plugin](https://play.google.com/store/apps/details?id=net.nosybore.mqttpublishplugin)
* [Beacon Locator](https://play.google.com/store/apps/details?id=com.samebits.beacon.locator) app.

## Overview
When I turn on the car, the USB iBeacon starts to transmit. That allows [Beacon Locator](https://play.google.com/store/apps/details?id=com.samebits.beacon.locator) app to detect it and execute a 
[Tasker](http://tasker.dinglisch.net) action that using MQTT advises Home-Assistant that I'm driving my car.

On the phone plugged always in the car I have a [Tasker](http://tasker.dinglisch.net) profile to notify the car position to Home-Assistant every 15 seconds when it detects power. When power is not detected it goes into flight mode.

Now that Home-Assistant knows that I'm driving my car (or at least my mobile is in the car and the car is powered on) as well as the position of the car, when it enters `Home` zone (previously defined in Home-Assistant) the fence opens automatically a few seconds before I arrive home.

## Detailed configuration
TODO