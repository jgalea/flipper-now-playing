<h1 align="center">Flipper Now Playing</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-MIT-5C9E31?style=for-the-badge" alt="License"></a>
  <a href="https://rebelcode.com"><img src="https://img.shields.io/badge/BUILT%20BY-REBELCODE-8A2BE2?style=for-the-badge" alt="Built by"></a>
</p>

<p align="center"><b>A Flipper Zero app that shows what your iPhone is playing and controls it over Bluetooth.</b></p>

## What it does

Now Playing pairs with an iPhone as a Bluetooth remote and reads the current track over Apple Media Service (AMS), the GATT service iOS exposes to paired accessories. It works with whatever app is playing on the phone.

- Screen: player, title, artist, elapsed time and queue position, with long titles scrolling
- OK: play or pause
- Left / Right: previous or next track
- Up / Down: volume

`ams_client.c` is a self-contained AMS client you can reuse in other apps: allocate it after your BLE profile starts, free it before the profile stops, and read `AmsInfo` or send `AmsCommand`s.

## Firmware

AMS needs a GATT client, so the app needs two things from the firmware:

- the `ble_gatt_client_*` calls exported to apps, proposed for Unleashed in [unleashed-firmware#1228](https://github.com/DarkFlippers/unleashed-firmware/pull/1228)
- the Full BLE radio stack. On the Light stack the app shows "Needs the Full BLE stack".

Build the firmware with the Full stack:

```
./fbt COPRO_STACK_TYPE=ble_full COPRO_STACK_BIN=stm32wb5x_BLE_Stack_full_fw.bin COPRO_OB_DATA=scripts/ob_custradio.data updater_package
```

The Full stack leaves 843,776 bytes for the firmware, so a release build needs room made, for example by building Sub-GHz as an external app. Then build Now Playing against that firmware's SDK:

```
ufbt update --hw-target=f7 --local=path/to/flipper-z-f7-sdk-local.zip
cd now_playing
ufbt
```

Copy `dist/now_playing.fap` to `apps/Bluetooth` on the SD card.

## Pairing

Open Now Playing, then on the iPhone go to Settings > Bluetooth and pick "Control" followed by the Flipper's name. A phone already paired with the Remote app reconnects without pairing again.
