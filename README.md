# ESP32 Hub

A browser workbench for the Freenove ESP32-WROVER. Use USB to identify the board, flash firmware, and send Wi-Fi settings. The joystick and IMU views include simulation and can show USB telemetry from compatible firmware. A local Node hub relays WebSocket messages for the Live dashboard.

## Run locally

Requires Node.js 18 or newer. Use desktop Chrome or Edge for Web Serial.

```sh
npm start
```

Open [http://localhost:8080](http://localhost:8080). Try **Simulate board** in Setup or run the joystick simulation without hardware. The browser loads esptool-js and Three.js from CDNs.

## Flash and check the joystick

1. Plug in the WROVER and choose **Connect board** in Setup.
2. Choose **Add image** and select `joystick_ball.ino.merged.bin` at offset `0x0`.
3. Review the flash checks and select **Flash**. This is a factory image. It overwrites NVS and any saved Wi-Fi settings even when **Erase all flash first** is unchecked.
4. Open the joystick view and choose **Listen on USB**. Run the self-test with the stick at rest, then check axis readings and the button.

The checkout contains the compiled factory image. An app-only update requires a separately built application binary and a matching partition layout. The firmware source and build configuration are needed to reproduce the image.

## Enable the LAN hub

The server binds to loopback by default. To accept board connections, start it on a trusted LAN.

```sh
HOST=0.0.0.0 npm start
```

On PowerShell, run `$env:HOST = '0.0.0.0'; npm start`. Keep the browser on localhost for Web Serial and use the computer's LAN IP in the board's **Hub host** field. The Live dashboard connects to `ws://localhost:8080/ws` by default. The relay accepts connections without authentication, so keep it off public or shared networks.

## Firmware and browser interfaces

- USB connection and provisioning at 115200 baud. The browser sends newline-delimited JSON and waits for the firmware to acknowledge that Wi-Fi settings were saved.
- The USB joystick view uses firmware identity, self-test results, and sequenced joystick samples. The Live view uses a separate protocol with `device_id` and capability announcements.
- Next steps are publishing the firmware source and build settings and checking Wi-Fi reconnect and multi-board behavior on hardware.
