# Unidrift firmware

Firmware updates for the Unidrift USB receiver (hub). The Unidrift app downloads them from here and installs them over Bluetooth.

Don't edit these files by hand. They're created by `final_code/release_hub_firmware.sh` in the main (private) repo.

## Layout

```
hub/
  latest.json        the newest hub firmware; the app checks this
  hub_nrf_v2.zip     one zip per version, never changed once published
  hub_nrf_v3.zip
  ...
```

The app reads `latest.json` from:

```
https://raw.githubusercontent.com/owheen/unidrift-firmware/main/hub/latest.json
```

## latest.json

| Field | Meaning |
|---|---|
| `hubVersion` | Hub protocol version (`HUB_PROTOCOL_VERSION` in hub_nrf.ino). The app offers the update if this is higher than the connected hub's version. |
| `file` | Zip file name, in the same folder. |
| `url` | Direct download link for the zip. |
| `sha256` | SHA-256 of the zip. The app checks this after downloading and refuses to install a file that doesn't match. |
| `size` | Zip size in bytes. |
| `notes` | Short description of the update, shown to the user. |
| `releasedAt` | Release date (UTC, ISO 8601). |
