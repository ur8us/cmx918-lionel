# Lionel CMX918 receiver board

<p align="center">
  <img src="images/lionel-transparent.png" alt="Lionel SDR receiver with its antenna and touchscreen display" width="520">
</p>

Lionel is a compact CMX918 receiver plug-in board for the [Waveshare RP2350-Touch-LCD-3.49](https://www.waveshare.com/wiki/RP2350-Touch-LCD-3.49). Together, the board and RP2350B display module form a receive-only SDR that can run either of the firmware options below.

See the receiver in action in the [Astra918 SDR YouTube playlist](https://www.youtube.com/playlist?list=PLYXwTpL7t0xE).

The Astra918 firmware specifies a receive tuning range of 70 kHz to 130 MHz, subject to hardware qualification. The Lionel configuration uses an external 38.4 MHz TCXO. Transmission is disabled in this configuration: the CMX918 LDIV input, RF outputs, PTT and TX LED are not connected.

See the [Lionel wiring table and project discussion on EEVblog](https://www.eevblog.com/forum/rf-microwave/astra918-cmx918rp2350-based-receiver-0-07-to-130-mhz/msg6368579/#msg6368579).

## Board

![Lionel CMX918 plug-in board, top](images/viber_image_2026-12-26_18-34-06-051.jpg)
![Lionel CMX918 plug-in board, top](images/viber_image_2026-12-26_18-34-11-317.jpg)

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

## Integration with the Waveshare module

![Lionel board installed on the Waveshare RP2350 display module](images/viber_image_2026-11-20_18-25-03-755.png)

When soldering the pins, leave a gap of about 1.5 mm between the Waveshare board (blue) and the plug-in board (green) so the assembly fits inside the enclosure. If the rear cover touches the plug-in board near the speaker compartment, file or trim that part of the cover slightly.

## Adding an RF connector

Use a short length of 50-ohm coaxial cable to connect the SMA connector to the plug-in board. Solder the cable to the board’s HF input. Drill a hole in the bottom of the plastic cover opposite the USB connector. File a little metal off the back of the SMA connector so it fits inside the enclosure.

![Lionel board installed on the Waveshare RP2350 display module](images/viber_image_2026-12-26_18-34-12-842.jpg)

## Adding an 8 MiB PSRAM chip

DRM and FT8 Extra require external PSRAM. Unscrew the Waveshare board from the top panel. Before disconnecting the ribbon cable, note how far it extends into the connector.

![Lionel board installed on the Waveshare RP2350 display module](images/viber_image_2026-12-26_18-34-11-577.jpg)

Place the 8-pin APS6404L PSRAM chip on top of the existing flash memory chip. Solder pins 2 through 8 of the PSRAM chip to the corresponding pins of the flash chip. Wire pin 1 of the PSRAM chip to GP19 on the Waveshare board and connect a 4.7–10 kΩ pull-up resistor between GP19 and 3V3.

![Lionel board installed on the Waveshare RP2350 display module](images/viber_image_2026-12-26_18-34-12-429.jpg)

Detach the LCD from the front panel before cutting a hole in the panel to make room for the PSRAM chip. Reattach the LCD with double-sided tape and reconnect it to the Waveshare board.

## Battery backup for the real-time clock

On the original Waveshare board, the clock stops when you turn off the module. To add battery backup, connect a small Schottky diode and a 3–5 kΩ resistor in series between VBAT and pin 10 (VDD) of the PCF85063AT.

![Lionel board installed on the Waveshare RP2350 display module](images/viber_image_2026-12-26_18-34-12-634.jpg)

## Warning

**Check the socket before reconnecting the speaker.** The speaker and external battery sockets are the same size. Plugging the speaker into the battery socket connects it directly across the lithium-ion battery, which can cause the speaker to overheat and burn out.

**Handle the speaker wires with care.** The connections where the wires attach to the speaker are very fragile. Grip the plug itself and avoid pulling on the wires.

## Firmware

- **Astra918** runs in USB-connected mode only. A host computer uses the receiver's USB I/Q and CAT interfaces. [Astra918 firmware on GitHub](https://github.com/ur8us/astra918sdr)
- **Lionel firmware** supports standalone operation using the LCD and touch controls. It includes built-in signal decoders such as FT8, DMR, and FM RDS. [Lionel firmware on GitHub](https://github.com/ur8us/lionel-firmware)

## Hardware files

Open `kicad-board.kicad_pro` in KiCad for the schematic and PCB layout. The project also includes the `cmx918-addon.kicad_sym` symbol library.
