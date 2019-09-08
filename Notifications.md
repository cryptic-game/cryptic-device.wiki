# Hardware

## update-workload
### Notifies a changed resource usage of a device
Structure:
```json
{
  "notify-id": "resource-usage",
  "origin": "<device-hardware-register, device-hardware-scale or device-hardware-stop>",
  "device-uuid": "<UUID of the device with the changed workload [string, UUID]>",
  "data": {
    "cpu": "<CPU usage [number, 0-1]>",
    "ram": "<RAM usage [number, 0-1]>",
    "gpu": "<GPU usage [number, 0-1]>",
    "disk": "<Disk usage [number, 0-1]>",
    "network": "<Network usage [number, 0-1]>"
  }
}
```
Origin:
- `device-hardware-register`: The change was caused by a new service
- `device-hardware-scale`: The change was caused by a changed service property
- `device-hardware-stop`: The change was caused by a service stopping
