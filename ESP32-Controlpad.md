# ESP32 Controlpad

> The control pad is optional and independent of the browser dashboard.

The ESP32 bridge connects over a 115200-baud serial link and can stage a vessel or activate the abort action group only when the corresponding physical arm gate is active.

## Accepted controller

- ESP32-WROOM-32 DevKit V1
- Arduino IDE board selection: `DOIT ESP32 DEVKIT V1`
- Common CP210x and CH340 USB-to-serial adapters

## Default pins

| Function | GPIO | Wiring |
| --- | --- | --- |
| Stage arm/safe rocker | `4` | Switch between GPIO and ground |
| Stage fire button | `18` | Momentary button between GPIO and ground |
| Abort arm/safe rocker | `19` | Switch between GPIO and ground |
| Abort fire button | `21` | Momentary button between GPIO and ground |
| Stage-lock status | `LED_BUILTIN` | Board's built-in LED |

Inputs use internal pull-ups. If the board's LED polarity is reversed, swap `LED_ON_LEVEL` and `LED_OFF_LEVEL` in the firmware.

## Safety behavior

- Stage fire is accepted only while the stage rocker is armed.
- Abort fire is accepted only while the abort rocker is armed.
- The status LED follows KSP's stage-lock state.
- With no active flight, staging is locked and the LED is off.
- The bridge stops after ten failed kRPC attempts instead of retrying forever.

Test on a disposable craft before using the panel on an important mission.

## Upload firmware

1. Install Arduino IDE and Espressif's ESP32 board support.
2. Open `firmware/KSP_control.ino` from the release package.
3. Select `DOIT ESP32 DEVKIT V1` and the board's serial port.
4. Compile and upload.
5. Open Serial Monitor at 115200 baud and reset the board to verify rocker-state messages.

## Start the bridge

Choose an ESP32-capable option during first-run setup, or select the ESP32 **Set up** button later. Connect the programmed board and use the launcher to start the control-pad bridge after KSP and kRPC are ready.

If multiple candidate serial devices are connected, set `SERIAL_PORT` near the top of `panel_bridge.py`; the bridge will not guess between them.
