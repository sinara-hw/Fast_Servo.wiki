# Stabilizer

High-speed, low-latency servo (Stabilizer-compatible) module.  It can be controlled by Kasli or work stand-alone with PoE supply.

Design files (schematics, PCB layouts, BOMs) can be found at [Fast_Servo/releases](https://github.com/sinara-hw/Fast_Servo/releases).

## Overview

It is a faster version of [Stabilizer](https://github.com/sinara-hw/Stabilizer/wiki) module with much lower latency.

   - 3U form factor
   - Trenz TE0715-04 SoC module (XC7Z015)
   - 2 channel 125MHz 16bit ADC (LTC2195) 
   - 2 channel 125MHz 14bit DAC (AD9117)
   - Si5340 any frequency generator based clock source with external MMCX reference or internal XO
   - Manually switchable 50 Ohm input termination
   - Mezzanine hardware compatibility with Stabilizer (please confirm particular compatibility before ordering)
   - Sinara compatible EEM connector (can be used as triggering source or as a configuration interface to [ARTIQ](https://github.com/m-labs/artiq) or to connect external DIO module)
   - 10/100 Ethernet
   - Power supply with PoE, rear jack connector or EEM port
   - USB interface
   - MicoSD slot

## Prototype 

### Version 1.0
![Fast Servo (1)](https://user-images.githubusercontent.com/9166701/170535857-bac3f645-9354-47d2-afef-4c4263a8925f.png)

![](https://user-images.githubusercontent.com/4325054/161437233-b051d26c-3730-4d78-8707-891197c2672a.jpg)