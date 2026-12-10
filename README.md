# Lionel CMX918 receiver board

Lionel is a compact CMX918 receiver plug-in board for the [Waveshare RP2350-Touch-LCD-3.49](https://www.waveshare.com/wiki/RP2350-Touch-LCD-3.49). Together, the board and RP2350B display module form a receive-only SDR that can run either of the firmware options below.

The Astra918 firmware specifies a receive tuning range of 70 kHz to 130 MHz, subject to hardware qualification. The Lionel configuration uses an external 38.4 MHz TCXO. Transmission is disabled in this configuration: the CMX918 LDIV input, RF outputs, PTT and TX LED are not connected.

## Board

![Lionel CMX918 plug-in board](images/viber_image_2026-11-20_11-40-23-841.jpg)

## Integration with the Waveshare module

![Lionel board installed on the Waveshare RP2350 display module](images/viber_image_2026-11-20_18-25-03-755.png)

## Connections

The Lionel board connects to these RP2350 GPIOs:

| Signal | RP2350 GPIO |
| --- | --- |
| I²C SDA | GP6 |
| I²C SCL | GP7 |
| I/Q data | GP44 |
| I/Q frame | GP45 |
| I/Q clock | GP46 |
| CMX918 RESETN | GP43 |

See the [Lionel wiring table and project discussion](https://www.eevblog.com/forum/rf-microwave/astra918-cmx918rp2350-based-receiver-0-07-to-130-mhz/msg6368579/#msg6368579).

## Firmware

- **Astra918** runs in USB-connected mode only. A host computer uses the receiver's USB I/Q and CAT interfaces. [Astra918 firmware on GitHub](https://github.com/ur8us/astra918sdr)
- **Lionel firmware** supports standalone operation using the LCD and touch controls. It includes built-in signal decoders such as FT8, DMR, and FM RDS. [Lionel firmware on GitHub](https://github.com/ur8us/lionel-firmware)

See the receiver in action in the [Astra918 SDR YouTube playlist](https://www.youtube.com/playlist?list=PLYXwTpL7t0xE).

### Building Astra918 for Lionel

From the Astra918 firmware repository, run the following command to build the Lionel image.

```sh
python3 scripts/build_firmware.py --board lionel
```

The resulting file is `artifacts/astra918-lionel-i2c.uf2`. See the Astra918 README for build prerequisites and operating instructions.

## Hardware files

Open `kicad-board.kicad_pro` in KiCad for the schematic and PCB layout. The project also includes the `cmx918-addon.kicad_sym` symbol library.
