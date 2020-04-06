# MQTT Topics Structure
After a while working with MQTT I've a bunch variety of different topic names with no common structure. At some point I've decided to harmonize and standarize my MQTT topic names using the following rules:
 
## Format
`<prefix>/<component>/<object_id>[/<suffix>]`

`<prefix>`:  One of > home, > phone or > car
`<component>`: Component name: > alarm_control_panel, > binary_sensor, > camera, > cover, > fan, > climate, > light, > lock, > sensor, > switch, > vacuum
`<object_id>`: The ID of the device.
`<suffix>` (Optional): May be used to add additional topic hierarchy

### Examples
`home/camera/recibidor/motion`: may have the following values: > ON or > OFF 

`home/camera/recibidor/motion/attributes` 
`{`
  `"event_type": "motion",`
  `"camera": "<camera_id>",`
  `"camera_name": "<camera_name>",`
  `"camera_entity_id": "<camera.entity>",`
  `"detection_entity_id": "<entity to turn on/off motion detection>",`
  `"file_path": "<file_path>"`
`}`

