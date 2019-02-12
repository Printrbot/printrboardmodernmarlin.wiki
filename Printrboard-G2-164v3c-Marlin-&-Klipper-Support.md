I have been working to bring Marlin and Klipper firmware to the G2 printrboard.

## Marlin
**Status**
* XYZ Home
* Fan and Heater Mosfets work but heater mosfet is on by default which is dangerous. Don't mess with this firmware on your printer until its complete.


https://github.com/MarlinFirmware/Marlin/issues/13020

## Klipper
**Status**
What's Working:
* Stepper motors move, you can home just fine.
* Endstops function
* Thermistor values are correct
**Issues: **
* Fans and Heaters won't turn on
* Hardware PWM has not yet been implemented in Klipper for the SAM3X8C. Stepper motor Vref doesn't work great on software PWM.

https://github.com/KevinOConnor/klipper/issues/1121



