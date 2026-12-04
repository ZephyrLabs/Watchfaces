# Papier

Papier shows the time in serif numerals, with the weekday and date below. It follows the PineTime’s 12- or 24-hour setting.

![Papier at midnight on the emulated PineTime display](https://norulab.com/assets/portfolio/papier-pinetime-infinitime.png)

## Download and installation

The [Norulab preview release](https://github.com/Norulab/InfiniTime/releases/tag/papier-v1.0.0) includes the DFU ZIP, corresponding source with its submodules, build instructions and SHA-256 checksums. The ZIP replaces the application firmware on a PineTime running InfiniTime with a compatible MCUboot bootloader.

Follow the [InfiniTime update and recovery instructions](https://github.com/InfiniTimeOrg/InfiniTime/blob/840348c7541c78adbc996c905528debaf5d46669/doc/gettingStarted/updating-software.md), then choose **Settings → Watch face → Papier**. The preview has been tested in an emulator, including wake from sleep. Bluetooth installation and operation on a physical watch remain untested.

The [watch face source](https://github.com/Norulab/InfiniTime/tree/papier-v1.0.0/src/displayapp/screens) is available under GPLv3. The included digit artwork retains its [Bitstream/DejaVu notice](https://github.com/Norulab/InfiniTime/blob/papier-v1.0.0/doc/papier/FONT-LICENSE.txt).
