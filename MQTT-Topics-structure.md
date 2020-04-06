# MQTT Topics Structure
After a while working with MQTT I've a big variety of different topic names with no common structure. At some point I've decided to harmonize and standarize my MQTT topic names using the following rules:
 
## Format
`<prefix>/<component>/<object_id>[/<suffix>]`

`<prefix>`:  One of `home`, `phone` or `car`

`<component>`: Home-Assistant component name: `alarm_control_panel`, `binary_sensor`, `camera`, `cover`, `fan`, `climate`, `light`, `lock`, `sensor`, `switch`, `vacuum`.

`<object_id>`: The ID of the device.

`<suffix>` (Optional): May be used to add additional topic hierarchy

## Examples
Below you have a few examples on how I use the MQTT topic name format.

### Camera motion detection
Topic to receive motion detection updates for the camera named `camera1` would be:

`home/camera/camera1/motion`: may have the following values: `ON` for motion detected or `OFF` for motion not detected.

To be able to notify motion detection attaching videos or images I've created the following suffix topic:

`home/camera/camera1/motion/attributes`:

```json
 {
   "event_type": "motion",
   "camera": "<camera_id>",
   "camera_name": "<camera_name>",
   "camera_entity_id": "<camera.entity>",
   "detection_entity_id": "<entity to turn on/off motion detection>",
   "file_path": "<file_path>"
 }
```
### Phone Wifi status
Topic to expose the status of the Wifi. 

`phone/sensor/hokus/wifi`: `home` if it's connected at home WiFi, `Office` if it's connected at the office WiFi, `not_home` if not connected to WiFi or connected to an unknown WiFi.

### Car location
EV battery status.

`car/sensor/ioniq/battery`:

```json
{
  "soc_bms": 29.5, 
  "rapidChargePort": 0,
  "auxBatteryVoltage": 14.5,
  "fanFeedback": 0,
  "normalChargePort": 0,
  "soc_display": 29,
  "soh": 100.0,
  "fanStatus": 0,
  "charging": 0,
  "timestamp": 1583534626183,
  "availableChargePower": 98.0,
  "cumulativeChargeCurrent": 7624.3,
  "cumulativeDischargeCurrent": 7622.4,
  "cumulativeEnergyDischarged": 2689.0,
  "cumulativeEnergyCharged": 2751.1,
  "availableDischargePower": 98.0
}
```