# Parts list

The parts needed for each version of the Pi Clock.
This list is from 2015: links to the shops I used then can be found
[in this issue](https://github.com/richelbilderbeek/pi_clock/issues/1).

## Arduino

The RGB LED and minimal versions need an Arduino.
Either use:

- 1x Arduino Bare Bones kit

Or use these loose components, for which you need to upload the bootloader:

- 2x capacitor, 47 pF (22 pF would suffice)
- 1x crystal (Q16 MHz HC 49/S), 16 MHz, capacity 32 pF, resonance resistance 50 Ohm
- 1x ATmega chip
- 1x IC socket, 28 pin

## NeoPixel version

- 1x DC plug (with or without cable)
- 1x capacitor: bipolar, 3300 uF, 6.3 Volt or polar, 1000 uF, 15 Volt
- 1x clock module
- 1x NeoPixel ring with 12 LEDs
- 1x battery holder for 3 AA batteries
- 1x battery snap clip

## RGB LED version

- 1x Arduino, see [above](#arduino)
- 12x RGB LED
- 6x resistor, 2200 Ohm (red-red-red-gold)
- 12x resistor, 1000 Ohm (brown-black-red-gold)
- 2x resistor, 1000000 Ohm (brown-black-green-gold)
- 2x 74HC595 shift register
- 1x speaker

To power it, use either:

- 1x battery holder for 3 AA batteries and 1x battery snap clip
- 1x 5 Volt DC adapter

## Minimal version

- 1x Arduino, see [above](#arduino)
- 1x speaker (a piezo buzzer)
