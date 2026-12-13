# AVR Kit

A through-hole ATmega328P trainer board, designed in KiCad 10 by Sherif Fathy.

![AVR Kit, 3D view](avr-kit-isometric.png)

## What is on the board

- **Microcontroller:** ATmega328P-PU in a DIP-28 socket, 16 MHz crystal, reset button
- **Power:** 9 V DC barrel jack (centre positive, 7.5-12 V), reverse-polarity diode, L7805 regulator, power LED
- **Programming:** 6-pin AVR ISP header and a 6-pin UART header in FTDI-cable order
- **Port headers:** PORTB (PB0-PB5), PORTC (PC0-PC5), PORTD (PD0-PD7), +5V/GND
- **Peripherals, each on its own header** (patch them to the port headers with jumper wires):
  - 8 LEDs with 330R resistors
  - 4 push buttons with 10k pull-ups
  - 16x2 character LCD socket (4-bit mode, R/W tied low, contrast trimmer)
  - two common-cathode 7-segment digits with a 330R resistor network and transistor digit drivers
  - active buzzer with transistor driver
  - 10k trimmer for the ADC
  - 4x4 keypad header (rows PD4-PD7, columns PB0-PB3)
- **Board:** 160 x 100 mm, two layers, all through-hole, four M3 mounting holes

![Board, top view](avr-kit-board.png)

## Files

| File | What it is |
| --- | --- |
| `avr-kit.kicad_pro` | KiCad project |
| `avr-kit.kicad_sch` | Schematic |
| `avr-kit.kicad_pcb` | Routed board |
| `avr-kit.net` | Netlist |
| `avr-kit-schematic.pdf` | Schematic as PDF |
| `avr-kit-bom.csv` | Bill of materials with manufacturer part numbers |
| `avr-kit.3dshapes/` | 3D models used by the board that are not in KiCad's own library |
| `avr-kit-*.png` | Renders |

![Schematic](avr-kit-schematic.png)

## Status

This is a design that has **not been built or tested yet**.

- KiCad's electrical rules check and design rules check pass with no errors.
- Pinouts of the transistor, regulator, 7-segment display, barrel jack and trimmer were compared with what a web search reported, not with the datasheets themselves. Check them before ordering parts.
- The UART header pin order and the LCD pinout follow the usual FTDI cable and HD44780 module. Check them against your own adapter and module.
- The LCD backlight resistor (100R) is a safe starting value; adjust it for your module.
- No buzzer part is chosen: any 5 V active buzzer, 12 mm, 7.6 mm pin pitch.
- Stock of the parts in the bill of materials was not checked.

No manufacturing files (Gerbers, drill) are included yet.

## Opening the project

Open `avr-kit.kicad_pro` in KiCad 10. For the 3D view, tick **Use board stackup colors** in the 3D viewer's Appearance panel.

## 3D models

The models in `avr-kit.3dshapes/` were made for this project: the axial resistors with colour bands and the Bourns 3386P trimmer are simplified drawings, and the LCD and green LED models are recoloured copies of models from the KiCad library.

## License

This project is released under the [MIT License](LICENSE).

The exception is the recoloured copies of KiCad library models in `avr-kit.3dshapes/` (`WC1602A_*.step` and `LED_D5.0mm_green.step`). They are derived from the KiCad libraries and stay under the KiCad library licence, CC-BY-SA 4.0 with the KiCad library exception.
