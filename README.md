# Lionel CMX918 receiver board

Lionel is a compact CMX918 receiver plug-in board for the [Waveshare RP2350-Touch-LCD-3.49](https://www.waveshare.com/wiki/RP2350-Touch-LCD-3.49). Paired with the RP2350B display module and [Astra918 firmware](https://github.com/ur8us/astra918sdr), it forms an SDR receiver with USB I/Q and CAT interfaces.

The Astra918 firmware specifies a receive tuning range of 70 kHz to 130 MHz, subject to hardware qualification. The Lionel configuration uses an external 38.4 MHz TCXO. Transmission is disabled in this configuration: the CMX918 LDIV input, RF outputs, PTT and TX LED are not connected.

## Board

![Lionel CMX918 plug-in board](images/viber_image_2026-11-20_11-40-23-841.jpg)

## Integration with the Waveshare module

![Lionel board installed on the Waveshare RP2350 display module](images/viber_image_2026-11-20_18-25-03-755.png)

## Connections

The Lionel firmware uses these RP2350 GPIOs:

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

In the [Astra918 firmware repository](https://github.com/ur8us/astra918sdr), build the Lionel image with:

```sh
python3 scripts/build_firmware.py --board lionel
```

The resulting file is `artifacts/astra918-lionel-i2c.uf2`. See the Astra918 README for build prerequisites and operating instructions.

## Hardware files

Open `kicad-board.kicad_pro` in KiCad for the schematic and PCB layout. The project also includes the `cmx918-addon.kicad_sym` symbol library.
