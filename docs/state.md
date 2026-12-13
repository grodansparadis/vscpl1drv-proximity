# State and alternatives

## What is here

| File | What it is |
| :--- | :--------- |
| `bluetooth/linux/btproximity.c` | A test program that looks up a Bluetooth device by address and reads its name (GPL, from BlueZ `hcitool`). Build with `gcc btproximity.c -lbluetooth`; it needs root. |
| `bluetooth/linux/test.py` | A test script. |
| `bluetooth/docs/*.pl` | Example Perl scripts that lock the screen or mute the sound when a phone goes away. |

There is no `CanalOpen` and nothing a VSCP host can load.

## Alternatives

* [vscpl2drv-btdetect](https://github.com/grodansparadis/vscpl2drv-btdetect), a Level II driver for the VSCP
  daemon that detects Bluetooth devices.
