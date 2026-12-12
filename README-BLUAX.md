# BluAX build of AxeOS (ESP-Miner v2.15.4)

This branch builds a version of upstream [bitaxeorg/ESP-Miner](https://github.com/bitaxeorg/ESP-Miner) v2.15.4 that runs on the **Digital Shovel BluAxe** (also written "BluAx"). It is a community fork and is not affiliated with or endorsed by Digital Shovel or bitaxeorg.

## What the BluAxe is

- A Bitaxe-style solo miner made by Digital Shovel.
- One BM1370 ASIC, an EMC2101 fan controller, a TPS546 core regulator and a 128x32 SSD1306 OLED. The board is Gamma-class.
- Powered over USB-C by USB Power Delivery, which negotiates up to **15 V** (the PD range is 9-15 V). The same USB-C port is used for power and for USB flashing.
- Digital Shovel's own firmware identifies the board as board version **320**.

## The problem

- Stock AxeOS assumes the 5 V input of a Bitaxe Gamma. Its TPS546 regulator setup uses an input overvoltage fault limit of 6.5 V.
- When stock AxeOS is installed on a BluAxe through the web Update page, the regulator sees the ~15 V input as overvoltage and shuts the core supply down. The unit stays reachable on the network, but it reports a power fault, the ASIC core voltage is near 0 V, and it does not hash.
- A BluAxe updated this way was also found storing board version **602** (a Gamma value) instead of 320. A build that only knows board 320 would therefore still pick the Gamma setup.

## What changed

All changes are on top of upstream tag v2.15.4 (commit `d212a0f9`).

| File | Change |
| --- | --- |
| `main/power/TPS546.c`, `main/power/TPS546.h` | Adds `TPS546_CONFIG_BLUAX`. Its input overvoltage fault limit is **16.5 V**. The other values (VIN_ON 4.8 V, VIN_OFF 4.5 V, scale loop 0.25, VOUT 0.95-2 V, output overcurrent limits 55/75 A) are the BluAX regulator values. |
| `main/device_config.h` | Adds the `BLUAX` family (single BM1370, EMC2101, TPS546, nominal input 15 V) and board version `"320"`, using it. |
| `main/nvs_config.c` | Adds a board-ID fix that runs at the end of `nvs_config_init()`, before the device configuration and regulator are set up. If the stored `boardversion` is `"602"`, another `60x` value, or an unknown value, it is rewritten to `"320"` and `devicemodel` to `"bluax"`. The write is saved immediately and the in-memory copy is updated, so the BluAX setup is used on that same boot. `"320"`, `"dev"` and other known Bitaxe board versions are left unchanged. No other settings are touched. |
| `main/http_server/axe-os/src/app/components/update/update.component.html` | Disables the GitHub "Check" button on the Update page, so stock releases are not offered. Manual firmware upload stays enabled. Adds a notice that only BluAX firmware should be uploaded. |

The BluAX board configuration and regulator values come from Digital Shovel's GPL-3.0 ESP-Miner fork for the BluAX.

Web OTA firmware upload is **enabled**, so later fixes can be installed through the web UI.

## Recovery through the stock AxeOS web Update page

This applies to a BluAxe that is running stock AxeOS v2.13.0 and is still reachable on the network.

1. Download `esp-miner.bin` from the [release](https://github.com/miner-mods/ESP-Miner/releases/tag/v2.15.4-bluax.1). The file must be named exactly `esp-miner.bin`. The v2.13.0 page rejects any other name with "Incorrect file, looking for esp-miner.bin."
2. Open the device's web page and go to the **Update** page.
3. The page has two upload sections:
   - **"Update AxeOS"**, marked **(www.bin)**: **do not use this one.** v2.15.4 has the web UI built into the firmware, and no www.bin is needed.
   - **"Update Firmware"**, marked **(esp-miner.bin)**: choose `esp-miner.bin` here and upload it.
4. Wait for the upload to finish and for the device to restart. Do not disconnect power during the upload.
5. Reload the page. If the old page is still shown, force a reload in the browser.

Wi-Fi and pool settings are kept, because the update does not erase them.

On later updates from this BluAX build, the Update page has a single firmware upload. Upload a BluAX `esp-miner.bin` there.

## USB fallback

If the web UI cannot be reached, flash the factory image over USB-C with esptool. Put the board in download mode if needed (hold BOOT while pressing RESET), then run:

```
python -m esptool --chip esp32s3 write-flash 0x0 bluax-axeos-v2.15.4-bluax.1-factory.bin
```

Writing at 0x0 does not erase the settings (NVS) area. A full `erase-flash` would erase it, including Wi-Fi and pool settings.

## Expected readings after recovery

- The web UI is the v2.15.4 UI.
- `/api/system/info` shows `boardVersion` `"320"`.
- Input voltage is about 14.9-15 V, with no power fault.
- The ASIC core voltage is close to the configured value (about 1.15 V at the default setting).
- Hashrate rises toward the expected value for one BM1370 at the configured frequency.

## Warnings

- **Tested on one unit only.** Treat this as experimental.
- **Only for the BluAxe.** Other boards do not have the 15 V input.
- **Never flash this on other Bitaxe models.** The board-ID fix rewrites `"602"`, other `60x` values and unknown board versions to the BluAX board `"320"`, which would misconfigure those boards.
- Do not install stock AxeOS on a BluAxe. It will shut the board down again on the 15 V input.

## Building

Use ESP-IDF v6.0.2 or newer, as upstream v2.15.4 requires:

```
git clone --recursive -b bluax https://github.com/miner-mods/ESP-Miner.git
cd ESP-Miner
idf.py build
```

The firmware is `build/esp-miner.bin`. To make a factory image:

```
cd build
python -m esptool --chip esp32s3 merge-bin -o factory.bin --flash-mode dio --flash-freq 80m --flash-size 16MB @flash_args
```

## License

This project is licensed under the **GNU General Public License v3.0**, the same as upstream ESP-Miner and Digital Shovel's BluAX fork. The `LICENSE` file is unchanged. The source for the release binaries is this branch at the matching tag.
