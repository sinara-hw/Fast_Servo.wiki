# Stabilizer

High-speed, low-latency servo (Stabilizer-compatible) module.  It can be controlled by Kasli or work stand-alone with PoE supply.

Design files (schematics, PCB layouts, BOMs) can be found at [Fast_Servo/releases](https://github.com/sinara-hw/Fast_Servo/releases).

## Overview

It is a faster version of [Stabilizer](https://github.com/sinara-hw/Stabilizer/wiki) module with much lower latency.

   - 100 or 125MHz 16bit ADC. 
   - 100 or 125MHz 16bit DAC. Here we have only parallel busses. Do we need some interpolation?
   - Hardware compatibility with Stabilizer. The ADC range would be limited to 1V
   - 10/100T Ethernet with PoE and USB interfaces
   - full compatibility with Stabilizer mezzanines (3V3 signaling)
   - Trenz FPGA 4x5cm modules. One can choose Artix, ZynQ and Kintex devices
   - power supply, PoE, low-speed ADC and DAC with similar performance as in Stabilizer
   - optionally some high-speed connector to mezzanines with routed LVDS + gigabit transceivers
   - SATA?

An artists impression
![](https://user-images.githubusercontent.com/4325054/65373175-62031200-dc7a-11e9-96c0-b6812da3498e.png)