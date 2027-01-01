# T-LoRa Pager Firmware Notes

**Version:** 2.8.4 (draft)
**Base:** upstream `develop` plus T-LoRa Pager device UI fixes

## Summary

- Rebases the T-LoRa Pager device UI fixes onto current upstream `develop`.
- Uses the device-ui `pager` branch at commit `2077c5f`, which includes the native `480x222` view, pager keyboard support, and rotary input support.
- Recovers `DEFAULT` display mode to `COLOR` on the T-LoRa Pager TFT so `tftSetup()` runs after flashing from non-MUI firmware. The transition disables Bluetooth, matching the admin display-mode transition.
- Limits the external-notification wake exception to TFT builds and declares the TFT wake callback unconditionally.

## Build and flash

```sh
pio run -e tlora-pager
pio run -e tlora-pager-tft
```

The web-flasher release zip includes the factory image, application image, LittleFS image, `mt-esp32s3-ota.bin`, and the target manifest.

## Verification

- `tlora-pager` and `tlora-pager-tft` PlatformIO builds pass.
- The web-flasher zip upload was validated at `flasher.meshtastic.org`.
- Hardware display, keyboard, and rotary-input verification is still pending.
