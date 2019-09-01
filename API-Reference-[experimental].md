# Devices

## /device/info
### Returns public information about a device
Required parameters:
- `device_uuid`: The device

Responses:
- Success:
```json
{
  "uuid": "<UUID of the device>",
  "name": "<Name of the device>",
  "owner": "<Owner of the device>",
  "powered_on": "<Device powered on [boolean]>"
}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /device/ping
### Returns power state of a device
Required parameters:
- `device_uuid`: The device to ping

Responses:
- Device is online:
```json
{"online": true}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /device/get_all
### Returns all devices you own
No parameters

Responses:
- Success:
```json
{
  "devices": [{
    "uuid": "<UUID of the device>",
    "name": "<Name of the device>",
    "owner": "<Owner of the device>",
    "powered_on": "<Device powered on [boolean]>"
  }]
}
```

## /device/create
### Creates a device
Required parameters:
- `gpu`: The name of the graphics processing unit
- `cpu`: The name of the central processing unit
- `motherboard`: The name of the motherboard
- `ram`: The name of the memory
- `disk`: The name of the disk

Responses:
- Success:
```json
{
  "uuid": "<UUID of the device>",
  "name": "<Name of the device>",
  "owner": "<Owner of the device>",
  "powered_on": "<Device powered on [boolean]>"
}
```
- A part does not exist (gpu, cpu, motherboard, ram or disk):
```json
{"error": "element_<part>_not_found"}
```
- A part is missing from the inventory (gpu, cpu, motherboard, ram or disk):
```json
{"error": "<part>_not_in_inventory"}
```
- The motherboard socket is not compatible with the cpu:
```json
{"error": "incompatible_cpu_socket"}
```
- The motherboard has not enough ram slots:
```json
{"error": "not_enough_ram_slots"}
```
- A ram type is incompatible with the motherboard:
```json
{"error": "incompatible_ram_types"}
```
- The drive interface is not compatible with the motherboard:
```json
{"error": "incompatible_drive_interface"}
```
- No memory was chosen:
```json
{"error": "missing_ram"}
```
- No hard drive was chosen:
```json
{"error": "missing_hard_drive"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /device/starter_device
### Creates a device to start from
No parameters

Responses:
- Success:
```json
{
  "uuid": "<UUID of the device>",
  "name": "<Name of the device>",
  "owner": "<Owner of the device>",
  "powered_on": "<Device powered on [boolean]>"
}
```
- You already have a device:
```json
{"error": "already_own_a_device"}
```


## /device/power
### Turns a device on or off
Required parameters:
- `device_uuid`: UUID of the device

Responses:
- Success:
```json
{
  "uuid": "<UUID of the device>",
  "name": "<Name of the device>",
  "owner": "<Owner of the device>",
  "powered_on": "<Device powered on [boolean]>"
}
```
- No permission to turn on/off the device
```json
{"error": "permission_denied", "origin": "user"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /device/change_name
### Changes the name of a device
Required parameters:
- `device_uuid`: UUID of the device you want to rename
- `name`: The name you want to change to

Responses:
- Success:
```json
{
  "uuid": "<UUID of the device>",
  "name": "<Name of the device>",
  "owner": "<Owner of the device>",
  "powered_on": "<Device powered on [boolean]>"
}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- No permission to rename the device
```json
{"error": "permission_denied", "origin": "user"}
```
- Missing or invalid parameters *(Note: `name` must not have more than 15 letters)*:
```json
{"error": "invalid_input_data"}
```

## /device/delete
### Deletes a device, including services
Required parameters:
- `device_uuid`: UUID of the device you want to delete

Responses:
- Success:
```json
{"ok": true}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- No permission to delete the device:
```json
{"error": "permission_denied", "origin": "user"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /device/spot
### Returns a random device
No parameters

Responses:
- Success:
```json
{
  "uuid": "<UUID of the device>",
  "name": "<Name of the device>",
  "owner": "<Owner of the device>",
  "powered_on": "<Device powered on [boolean]>"
}
```

## /exist _[MS]_
### Returns whether a device with a certain uuid exists
Required parameters:
- `device_uuid`: UUID of the device you want to know whether it exists or not

Responses:
- The device exists:
```json
{"exist": true}
```
- The device does not exist:
```json
{"exist": false}
```

## /owner _[MS]_
### Returns the owner UUID of a certain device
Required parameters:
- `device_uuid`: UUID of the device you want to know the owner from

Responses:
- Success:
```json
{"owner": "<Owner UUID of the device>"}
```
- Missing or invalid `device_uuid`:
```json
{"error": "device_not_found", "origin": "user"}
```

# Files

## /file/all
### Returns all files of a device
Required parameters:
- `device_uuid`: The device you want to get all files from

Responses:
- Success:
```json
{
  "files": [{
    "uuid": "<UUID of the file>",
    "device": "<UUID of the device the file is on>",
    "filename": "<Name of the file>",
    "content": "<Content of the file>"
  }]
}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- No permission to see the files on the device:
```json
{"error": "permission_denied", "origin": "user"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /file/info
### Returns information about a file
Required parameters:
- `device_uuid`: The device the file you want to get information about is on
- `file_uuid`: The UUID of the file you want to get information about


Responses:
- Success:
```json
{
  "uuid": "<UUID of the file>",
  "device": "<UUID of the device the file is on>",
  "filename": "<Name of the file>",
  "content": "<Content of the file>"
}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- File not found:
```json
{"error": "file_not_found", "origin": "user"}
```
- No permission to see the files on the device:
```json
{"error": "permission_denied", "origin": "user"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /file/move
### Moves a file to another location
Required parameters:
- `device_uuid`: The device the file you want to move is on
- `file_uuid`: The UUID of the file you want to move
- `filename`: The new filename

Responses:
- Success:
```json
{
  "uuid": "<UUID of the file>",
  "device": "<UUID of the device the file is on>",
  "filename": "<Name of the file>",
  "content": "<Content of the file>"
}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- File not found:
```json
{"error": "file_not_found", "origin": "user"}
```
- A file with the specified filename already exists:
```json
{"error": "file_already_exists", "origin": "user"}
```
- No permission to move files on the device:
```json
{"error": "permission_denied", "origin": "user"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /file/update
### Changes the content of a file
Required parameters:
- `device_uuid`: The device the file you want to change is on
- `file_uuid`: The UUID of the file you want to change
- `content`: The new content of the file

Responses:
- Success:
```json
{
  "uuid": "<UUID of the file>",
  "device": "<UUID of the device the file is on>",
  "filename": "<Name of the file>",
  "content": "<Content of the file>"
}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- File not found:
```json
{"error": "file_not_found", "origin": "user"}
```
- No permission to change files on the device:
```json
{"error": "permission_denied", "origin": "user"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /file/delete
### Deletes a file
Required parameters:
- `device_uuid`: The device the file you want to delete is on
- `file_uuid`: The UUID of the file you want to delete

Responses:
- Success:
```json
{"ok":  true}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- File not found:
```json
{"error": "file_not_found", "origin": "user"}
```
- No permission to delete files on the device:
```json
{"error": "permission_denied", "origin": "user"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /file/create
### Creates a new file
Required parameters:
- `device_uuid`: The UUID of the device to create the file on
- `filename`: The name of the file you want to create
- `content`: The content of the new file

Responses:
- Success:
```json
{
  "uuid": "<UUID of the file>",
  "device": "<UUID of the device the file is on>",
  "filename": "<Name of the file>",
  "content": "<Content of the file>"
}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- No permission to create files on the device:
```json
{"error": "permission_denied", "origin": "user"}
```
- A file with the specified filename already exists:
```json
{"error": "file_already_exists", "origin": "user"}
```
- Missing or invalid parameters *(Note: `filename` must not be empty and must have more than 64 letters, the length of `content` is also limited)*:
```json
{"error": "invalid_input_data"}
```

# Hardware

## /hardware/build
### Checks if all parts of a device build are compatible and returns the performance of it
Required parameters:
- `gpu`: The name of the graphics processing unit
- `cpu`: The name of the central processing unit
- `motherboard`: The name of the motherboard
- `ram`: The name of the memory
- `disk`: The name of the disk

Responses:
- Success:
```json
{
  "success": true,
  "performance": [
    "<CPU performance [number]>",
    "<RAM performance [number]>",
    "<GPU performance [number]>",
    "<Disk performance [number]>",
    "<Network speed [number]>"
  ]
}
```
- A part does not exist (gpu, cpu, motherboard, ram or disk):
```json
{"error": "element_<part>_not_found"}
```
- The motherboard socket is not compatible with the cpu:
```json
{"error": "incompatible_cpu_socket"}
```
- The motherboard has not enough ram slots:
```json
{"error": "not_enough_ram_slots"}
```
- A ram type is incompatible with the motherboard:
```json
{"error": "incompatible_ram_types"}
```
- The drive interface is not compatible with the motherboard:
```json
{"error": "incompatible_drive_interface"}
```
- No memory was chosen:
```json
{"error": "missing_ram"}
```
- No hard drive was chosen:
```json
{"error": "missing_hard_drive"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /hardware/resources
### Returns the current resource usage of the device
Required parameters:
- `device_uuid`: The device you want to know the resource usage of

Responses:
- Success:
```json
{
    "cpu": "<CPU usage [number 0-1]>",
    "ram": "<RAM usage [number 0-1]>",
    "gpu": "<GPU usage [number 0-1]>",
    "disk": "<Disk usage [number 0-1]>",
    "network": "<Network usage [number 0-1]>"
}
```
- Device not found:
```json
{"error": "device_not_found"}
```

## /hardware/register _[MS]_
###
Required parameters:
- `device_uuid`
- `service_uuid`
- `user`

Responses:
- Success:
```json
{
    "service_uuid": "The UUID of the service",
    "cpu": "<[number]>",
    "ram": "<[number]>",
    "gpu": "<[number]>",
    "disk": "<[number]>",
    "network": "<[number]>"
}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- The service is already running:
```json
{"error": "service_already_running", "origin": "service"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /hardware/stop _[MS]_
###
Required parameters:
- `device_uuid`
- `service_uuid`
- `user`

Responses:
- Success:
```json
{"success": true}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- The service is not running:
```json
{"error": "service_not_running", "origin": "service"}
```

## /hardware/scale _[MS]_
###
Required parameters:
- `device_uuid`
- `service_uuid`
- `user`

Responses:
- Success:
```json
{
    "service_uuid": "The UUID of the service",
    "cpu": "<[number]>",
    "ram": "<[number]>",
    "gpu": "<[number]>",
    "disk": "<[number]>",
    "network": "<[number]>"
}
```
- Device not found:
```json
{"error": "device_not_found", "origin": "user"}
```
- The service was not found:
```json
{"error": "service_not_found", "origin": "service"}
```
