Since I found owntracks was draining my phone battery I decided to use another approach for presence detection. In my case it's pretty accurate.

## Pros
It works from every device that may has internet access and can publish to MQTT.
It may work for other locations than home if you setup the phone to publish location with a tool like Tasker.

## Cons
It's relying on cloud services (IFTTT and Google Wifi) to work even when I'm at home.

## Setup
I've connected [IFTTT service with Google Wifi](https://ifttt.com/google_wifi).
As soon as a device connects to the Google WiFi, it triggers an applet that uses HomeAssistant Webhooks to launch an script that publishes the status to an MQTT topic. Simple isn't it? :sweat_smile:

### Device tracker
```yaml
device_tracker:
  - platform: mqtt
    devices:
      # Updated when hokusphone is connected to a WiFi
      hokusphone_wifi: phone/sensor/hokus/wifi
      # Updated when geniphone is connected to a WiFi
      geniphone_wifi: phone/sensor/geni/wifi
```

### Script
Following scripts are only to notify `home` or `not_home` states.

I have 2 scripts per device, one for connected to home wifi, and the other for disconnected from home wifi.

The scripts publishes to MQTT topic the `home` or `not_home` states.

Next script publishes the home state when my wife's phone is connected to home WiFi.

```yaml
presence_geniphone_connected_home_wifi:
  alias: '[Presence - Geni] GeniPhone connected to home Wi-Fi'
  sequence:
    - service: mqtt.publish
      data:
        payload: 'home'
        retain: true
        topic: 'phone/sensor/geni/wifi'
```

### Automation
I use an automation to process any IFTTT webhook call.

```yaml
- alias: 'Webhook - IFTTT - Received'
  trigger:
    platform: event
    event_type: ifttt_webhook_received
    event_data:
      action: call_service
  action:
    service_template: '{{ trigger.event.data.service }}'
    data_template:
      entity_id: '{{ trigger.event.data.entity_id }}'
```
### IFTTT
You can call any service by just passing a json object like the follwing, specifiying the service and the entity id as follows:
```json
{
   "action":"call_service",
   "service":"script.turn_on",
   "entity_id":"script.presence_geniphone_connected_home_wifi"
}
```