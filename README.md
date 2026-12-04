# Unidrift firmware

Firmware updates for Unidrift devices. The Unidrift app downloads them from here and installs them over Bluetooth.

- `hub/` — the USB receiver (hub)
- `sensor/` — the motion sensor

Don't edit these files by hand. They're created by `final_code/release_firmware.sh hub|sensor` in the main (private) repo.

## Versions

The app, hub and sensor always share one version number. App version N (`APP_PROTOCOL_VERSION`) installs hub and sensor firmware version N, by reading `v<N>.json`. It never installs any other version, so older apps never see firmware they don't support.

## Layout

```
hub/
  v3.json                 details of hub firmware v3 (read by app version 3)
  hub_nrf_v3.zip          one zip per version, never changed once published
  v4.json
  hub_nrf_v4.zip
  ...
  latest.json             copy of the newest v<N>.json, for people to look at
sensor/
  v3.json
  motion_sensor_v3.zip
  ...
  latest.json
```

App version N reads:

```
https://raw.githubusercontent.com/owheen/unidrift-firmware/main/hub/v<N>.json
https://raw.githubusercontent.com/owheen/unidrift-firmware/main/sensor/v<N>.json
```

## v<N>.json / latest.json

| Field | Meaning |
|---|---|
| `hubVersion` / `sensorVersion` | Firmware version (`HUB_PROTOCOL_VERSION` in hub_nrf.ino / `SENSOR_PROTOCOL_VERSION` in motion_sensor.ino). The app offers the update if the device's version is lower. |
| `file` | Zip file name, in the same folder. |
| `url` | Direct download link for the zip. |
| `sha256` | SHA-256 of the zip. The app checks this after downloading and refuses to install a file that doesn't match. |
| `size` | Zip size in bytes. |
| `notes` | Short description of the update, shown to the user. |
| `releasedAt` | Release date (UTC, ISO 8601). |
