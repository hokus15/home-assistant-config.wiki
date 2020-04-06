# MQTT Topics Structure
After a while working with MQTT I've a bunch variety of different topic names with no common structure. At some point I've decided to harmonize and standarize my MQTT topic names using the following rules:
 
## Format
`<prefix>/<component>/<object_id>[/<suffix>]`

`<prefix>`:  One of `home`, `phone` or `car`

`<component>`: Home-Assistant component name: `alarm_control_panel`, `binary_sensor`, `camera`, `cover`, `fan`, `climate`, `light`, `lock`, `sensor`, `switch`, `vacuum`.

`<object_id>`: The ID of the device.

`<suffix>` (Optional): May be used to add additional topic hierarchy

### Examples

Topic to receive motion detection updates for the camera named `camera1` would be:

`home/camera/camera1/motion`: may have the following values: `ON` or `OFF` 

`home/camera/recibidor/motion/attributes` 

