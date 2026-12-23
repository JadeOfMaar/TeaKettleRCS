# Tea Kettle RCS

## 1.4
* Added built-in resource converter "Kettle" (ThermalPower producer). Requires Sterling Systems.
* Added thrust type switch. Choose between Thermal Nozzle and Microwave Electrothermal (electric) in `TeaKettleRCS/Patches/00_Tweaks.cfg`
* Attached heatsink upgrade system from Sterling Systems. ThermalPower storage improves with tech unlocks.
* Scaled back Isp values (for scale, LH2 at 1120, reduced to 920).

## 1.3.1
* Added Carbon Monoxide and Nitrogen options for parity with Rational Resources Nuclear Family. Thanks to user DareMightyThingsJPL.

## 1.3.0
* Fixed a fatal issue with Classic Stock Resources.
* Reduced thrust multiplier for when Sterling Systems installed. (4x --> 2x.)
* Updated detections:
  * Require only Community Resource Pack and not one of 3 or more certain part mods that depend on that.
  * Recalculate ThermalPower demands for when Sterling Systems installed. (It may have been excessively high.)

## 1.2.0
* Added Waterfall configs.
* Raised thrust from 4kN to 8kN.
* Split fuel switch patch for CRP vs Classic Stock.

## 1.1.0
* Fixed mod detection for fuel options.
* Added 3-way options to "Brick" RCS thruster.
* Allowed LiquidFuel option to persist with LqdHydrogen and other options.
* Minor nerf to Isps.

## 1.0.0
* Initial release.
