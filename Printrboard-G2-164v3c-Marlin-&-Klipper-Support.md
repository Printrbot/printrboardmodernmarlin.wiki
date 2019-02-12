I have been working to bring Marlin and Klipper firmware to the G2 printrboard.

## Marlin
**Status**
* Marlin bugfix-2.0.x Compiles and programs using Marlin-Config
* I'm able to connect over terminal and run M43 to get pin status 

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



