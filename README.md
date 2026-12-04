# Unidrift firmware

Firmware updates for Unidrift devices. The Unidrift app downloads them from here and installs them over Bluetooth.

- `hub/` — the USB receiver (hub)
- `sensor/` — the motion sensor

Don't edit these files by hand. They're created by `final_code/release_firmware.sh hub|sensor` in the main (private) repo.

## Layout

```
hub/
  latest.json             the newest receiver firmware; the app checks this
  hub_nrf_v2.zip          one zip per version, never changed once published
  hub_nrf_v3.zip
  ...
sensor/
  latest.json             the newest motion sensor firmware
  motion_sensor_v1.zip
  ...
```

The app reads `latest.json` from:

```
https://raw.githubusercontent.com/owheen/unidrift-firmware/main/hub/latest.json
https://raw.githubusercontent.com/owheen/unidrift-firmware/main/sensor/latest.json
```

## latest.json

| Field | Meaning |
|---|---|
| `hubVersion` / `sensorVersion` | Firmware version (`HUB_PROTOCOL_VERSION` in hub_nrf.ino / `SENSOR_PROTOCOL_VERSION` in motion_sensor.ino). The app offers the update if this is higher than the device's version. |
| `file` | Zip file name, in the same folder. |
| `url` | Direct download link for the zip. |
| `sha256` | SHA-256 of the zip. The app checks this after downloading and refuses to install a file that doesn't match. |
| `size` | Zip size in bytes. |
| `notes` | Short description of the update, shown to the user. |
| `releasedAt` | Release date (UTC, ISO 8601). |
