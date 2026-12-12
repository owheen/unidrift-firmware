# Unidrift firmware

Firmware updates for Unidrift devices. The Unidrift app downloads them from here and installs them over Bluetooth.

- `hub/` — the USB receiver (hub)
- `sensor/` — the motion sensor

Don't edit these files by hand. They're created by `final_code/release_firmware.sh hub|sensor` in the main (private) repo.

## Versions

Firmware versions are `<version>.<build>`, e.g. `3.1`.

- **version** is shared by the app, hub and sensor. App version N only installs firmware version N, so older apps never see firmware they don't support.
- **build** is a firmware-only fix within a version. App version N offers a newer build to devices on an older build of version N, with no app release needed.

Each build is made for one **hardware revision** H (`hw1`, `hw2`, ...), which every device reports to the app. The app only offers a device firmware from its own revision's folder, so firmware for one board is never installed on another. An old revision can be frozen by no longer publishing for it.

## Layout

```
hub/
  hw1/
    v3.json                   the newest build of hub firmware version 3 for hardware 1 (read by app version 3)
    hub_nrf_hw1_v3.1.zip      one zip per build, never changed once published
    hub_nrf_hw1_v3.2.zip
    v4.json
    hub_nrf_hw1_v4.1.zip
    ...
  hw2/
    ...
sensor/
  hw1/
    v3.json
    motion_sensor_hw1_v3.1.zip
    ...
```

App version N reads, for a device of hardware revision H:

```
https://raw.githubusercontent.com/owheen/unidrift-firmware/main/hub/hw<H>/v<N>.json
https://raw.githubusercontent.com/owheen/unidrift-firmware/main/sensor/hw<H>/v<N>.json
```

## v<N>.json

| Field | Meaning |
|---|---|
| `version` | Firmware version N. |
| `build` | Newest build of version N. The app offers it to devices on an older version or build. |
| `hardware` | Hardware revision H the firmware is built for. The app refuses a file whose revision doesn't match its folder. |
| `url` | Direct download link for the zip. |
| `sha256` | SHA-256 of the zip. The app checks this after downloading and refuses to install a file that doesn't match. |
| `size` | Zip size in bytes. |
| `notes` | Short description of the update, shown to the user. |
| `releasedAt` | Release date (UTC, ISO 8601). |
