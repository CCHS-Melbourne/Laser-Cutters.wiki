This laser cutter was "loaned" to Melbourne Technical College in August 2022

# Specs

* Acquired: August 2015 (kindly donated to the CCHS by James Muraca)
* Laser type: CO2 Glass sealed laser tube
* Laser power: 40w
* Bed size: 300x400mm
* Firmware: GRBL
* Software: CamBam > Pronterface

***

# On Procedure

1. Check power cables to Laser Cutter, Air Compressor and Chiller unit are securely plugged in and
switched on at the wall
2. Check the Key is in the DISARMED position
3. Lift the cover over the cutting bed and ensure that there are no obstructions or any visible faults
/ damage. Place your piece on the cutting bed, aligning it to the rear-left corner
4. Ensure that all panels are properly shut and locked – there are 5 in total
5. Turn on the Exhaust Fan
6. Check plumbing connections are secure, then turn on the chiller unit (red switch on the front)
7. Twist the E-Stop button clockwise to disengage if needed
8. Turn on the Main Power – the Main Power button should illuminate, the LCD screen should turn
on and the air compressor will start running.
9. Turn the Key to the ARMED position – be aware the laser is now armed and may be activated by
software
10. Verify that the LCD screen displays “READY TO CUT” and the “ready” LED is lit – otherwise check
the Error Messages reference section below and rectify as needed

# Off Procedure

1. Turn the Key to DISARMED
2. Turn the Main Power OFF – this should also turn off the Air Compressor
3. If not using the Cutter again, turn off the Chiller
4. If not using the Cutter again, turn off the Exhaust Fan
5. Ensure all material has been removed from the cutting bed and that you are leaving the
machine in a clean state ready for the next person to use
6. If not using the Cutter again, shut down the laptop and close its lid

***

## LCD Error Messages

* “READY TO CUT” – machine is ready to cut and laser is armed
* “CLOSE COVER(S)” – ensure all 5 covers are properly closed and locked shut
* “E-STOP PRESSED” – twist the E-Stop clockwise to disengage
* “KEY OFF” – turn the Key to the ON position
* “CHECK FLOW RATE” – ensure the chiller is powered on and that liquid is flowing through the laser tube
* “CHECK TEMPERATURE 1” – the temperature of the coolant is outside acceptable limits, check the
chiller is powered on and that liquid is flowing through the laser tube
* “CHECK TEMPERATURE 2” – as above

## If a Fault Occurs

* Follow the power-down procedure
* If you plan on opening the side cover (marked “Dangerous Voltage Inside”) you should do so
only after disconnecting all mains supplies and you should have the permission of the 
committee and/or project champions. The HV (high-voltage) power supply can kill you if
mishandled.
* If the fault is “KEY OFF”, “E-STOP PRESSED” or “CLOSE COVER(S)”, the cause is pretty clear. If
none of these actually happened, there may be a fault with the interlock wiring or switches.
* If the fault is “CHECK FLOW” or “CHECK TEMPERATURE X”, check that the Chiller is operating
normally by observing the presence and flow of water through the laser tube (you should see
tiny bubbles moving through). If the tube is cool to the touch (not a temperature issue) and you
can clearly see the coolant flowing, there may be a fault with one or more sensors.
Do not attempt to repair the machine yourself without the approval of the committee and/or the
project champions. See the “Reporting a Problem / Contacting the Project Champions” section.

## Flashing Firmware

Flash the firmware using the standard procedure for uploading a sketch to an Arduino. The Laser Cutter
USB cable is used to do this.

[Current Firmware](https://github.com/CCHS-Melbourne/LaserCutter/wiki/Black-Laser-%5BMarlin-K40%5D)

## Maintenance

Check the water in the chiller is clean / replace with fresh distilled water / check water level
Clean the bed area and underneath the bed area

## General Machine Information

There are three controller boards on the cutter; a high-voltage power supply, an Arduino Mega and an
Arduino Uno. The high-voltage supply is positioned behind a plastic casing and is labelled with warnings
– under no circumstances must this be tampered with, modified or altered. The high-voltage supply
casing also houses the ammeter and potentiometer for adjusting the current to the laser tube. This
must not ever be touched – it is already set to an absolute maximum safe current limit. Altering this will
not make the machine cut better or cut thicker materials, it will just burn out the laser tube. Laser
power is set in the software. The tube may deteriorate with age and lose power. Do not adjust the
potentiometer to compensate as again, this will burn out the tube.

To protect the laser tube and the hackers using the machine, a separate controller has been installed to
monitor the state of the machine and intervene when certain conditions fall outside acceptable ranges.
It will in future perform other functions such as interfacing with access control systems and data logging
to monitor the condition and performance of the laser tube during its lifespan.

There is a flow sensor (http://tronixlabs.com.au/sensors/water-flow/adafruit-liquid-flow-meter-plastic1-2-nps-threaded/)
and two temperature sensors fitted to the machine for monitoring the flow of
coolant. In the event these fall outside normal values, the controller will open a relay and interrupt the
interlock circuit which is part of the HV supply.

At the time of writing, the interlock switches interrupt the HV interlock circuit directly. As a result, the
LCD does not display the “CLOSE COVER(S)”, “KEY OFF” and “E-STOP PRESSED” messages as double-pole
interlock switches are required to achieve this without relying solely on the safety microcontroller to
interrupt the laser, which we’re not prepared to do.

The machine is fitted with two end stop switches for homing. In Marlin these are recognised as the
X_MIN and Y_MIN. This means that the REAR LEFT corner of the cutting bed is the HOME, or 0,0
coordinate.

The main controller is an Arduino mega with a partial RAMPS shield. It is fitted only with the
components required to run two stepper drivers, the Laser control outputs and the end stops.
Little is known about the stepper motors currently installed as no data sheets could be found for the
parts. The old stepper drivers were rated at 1.5A. The X stepper motor is particularly small so current
has been adjusted to provide enough power to prevent skipping.
Mains wiring has been replaced throughout the unit to improve safety and comply with best practices.
The grounding has been tested between the pin at the mains inlet plug and various points on the chassis
surrounding mains wiring connections and the power supplies and found to be low-resistance and
reliably connected.

## PSU Wiring:

K+/KLaser - Test button (not functional on this power supply, does nothing)

G/IN/5V - Power control potentiometer

D+/D - Safety interlock (close circuit to enable laser)

5V/L - +5VDC from controller board to fire the laser, accepts PWM @ ~490hz (arduino default)

# Original Specifications

Original Manufacturer: Redsail

Model: M400 / 3040

Laser Tube: Sealed CO2 40 watts max

[OEM Manual](https://www.manualslib.com/manual/804295/Redsail-Rs3040a.html#manual) (do not use, use this document instead):


## Other Components:

* Genuine Arduino Mega 2560 + Partial RAMPS + 2x Pololu Stepstick Drivers
* Arduino Uno with 20x4 Character LCD + I2C backpack
* 12V, 2.5Amp PSU
* Unknown brand / model HV PSU
* Various switches and wiring upgrades / modifications
* Other components (stepper motors, mechanical parts) remain OEM

***

# Turnkey K40 Laser Arduino + Ramps Firmware

An example of this firmware in action: https://www.youtube.com/watch?v=6DKSxDIkqoA

Based on Marlin for 3D printers, for more info see https://github.com/MarlinFirmware/Marlin
Original credits for building this firmware from stock Marlin go to THinkscape and Lansing Makers Network and John for help with raster support. 
This firmware is based on their foundation work.

This firmware is designed to be used in conjunction with my Inkscape 0.91 gcode exporter https://github.com/TurnkeyTyranny/laser-gcode-exporter-inkscape-plugin

***

## Safety Warnings

Ensure that the Power Supply 5v rail is connected to RAMPS I2C 5v pin and that the D1 diode is removed from the RAMPS board as shown in the wiring diagram. If this pin is not connected the laser will fire when you disconnect your ramps board from USB power.

## Wiring

Wire your RAMPS board to your original laser end stops and laser power supply as shown in the wiring diagram in this repo.


## Configuring and compilation

Install the Arduino software IDE/toolset (Some configurations also work with 1.x.x)
   http://www.arduino.cc/en/Main/Software

* Download the Marlin firmware to your PC and extract it
   https://github.com/TurnkeyTyranny/buildlog-lasercutter-marlin/archive/master.zip

* Start the Arduino IDE.

    * Select Tools -> Board -> Arduino Mega 2560    or your microcontroller

    * Select the correct serial port in Tools ->Serial Port (Usually Com7 or the highest port number)

    * Open Marlin.ino found in the 'Marlin' directory


* Click the Verify/Compile button

* Click the Upload button
    If all goes well the firmware is uploading and you'll see the led on your arduino flashing wildly.
    The Arduino IDE will tell you when it has finished uploading.

* Utilise my exporter with Inkscape to design your cuts and rasters
    https://github.com/TurnkeyTyranny/laser-gcode-exporter-inkscape-plugin

* Burn your eyeballs out!

***

## Features of this repo

*   Modified for K40 power supplies that use 'Firing Pin Signal Low' to fire.
*   Design in Inkscape, export to GCode, print!
*   Raster image support, set your own max power level and have all pixel data appropriately shifted for intensity. Defaults to 270dpi
*   Set your own feed rate in mm per minute.
*   Vector cutting of lines and arcs at your given power level.
*   Pulse Per Millimetre cutting of vector lines at your own ppm rate and power - defaults to 60us pulses.

## Stock Marlin Features

*   Interrupt based movement with real linear acceleration
*   High steprate
*   Look ahead (Keep the speed high when possible. High cornering speed)
*   Full endstop support
*   SD Card support
*   SD Card folders (works in pronterface)
*   SD Card autostart support
*   LCD support (ideally 20x4)
*   LCD menu system for autonomous SD card printing, controlled by an click-encoder.
*   EEPROM storage of e.g. max-velocity, max-acceleration, and similar variables
*   many small but handy things originating from bkubicek's fork.
*   Arc support
*   Temperature oversampling
*   Dynamic Temperature setpointing aka "AutoTemp"
*   Support for QTMarlin, a very beta GUI for PID-tuning and velocity-acceleration testing. https://github.com/bkubicek/QTMarlin
*   Endstop trigger reporting to the host software.
*   Updated sdcardlib
*   Heater power reporting. Useful for PID monitoring.
*   PID tuning
*   CoreXY kinematics (www.corexy.com/theory.html)
*   Delta kinematics
*   Dual X-carriage support for multiple extruder systems
*   Configurable serial port to support connection of wireless adaptors.
*   Automatic operation of extruder/cold-end cooling fans based on nozzle temperature
*   RC Servo Support, specify angle or duration for continuous rotation servos.


## LCD Menu

If your hardware supports it, you can build yourself a LCD-CardReader+Click+encoder combination. It will enable you to realtime tune temperatures,
accelerations, velocities, flow rates, select and print files from the SD card, preheat, disable the steppers, and do other fancy stuff.
One working hardware is documented here: http://www.thingiverse.com/thing:12663
Also, with just a 20x4 or 16x2 display, useful data is shown.

## SD card folders

If you have an SD card reader attached to your controller, also folders work now. Listing the files in Pronterface will show "/path/subpath/file.g".
You can write to file in a subfolder by specifying a similar text using small letters in the path.
Also, backup copies of various operating systems are hidden, as well as files not ending with ".g".

If you place a file auto[0-9].g into the root of the sd card, it will be automatically executed if you boot the printer. The same file will be executed by selecting "Autostart" from the menu.
First *0 will be performed, than *1 and so on. That way, you can heat up or even print automatically without user interaction.

## Endstop trigger reporting

If an endstop is hit while moving towards the endstop, the location at which the firmware thinks that the endstop was triggered is outputed on the serial port.

This is useful, because the user gets a warning message.
However, also tools like QTMarlin can use this for finding acceptable combinations of velocity+acceleration.

## Implemented G Codes

*  G0  -> Go to a coordinate with laser not firing
*  G1  - Coordinated Movement X Y Z E with laser firing
*  G2  - CW ARC with laser firing
*  G3  - CCW ARC with laser firing
*  G4  - Dwell S<seconds> or P<milliseconds>
*  G7  - Raster data in base64 encoding. For more info see https://github.com/TurnkeyTyranny/laser-gcode-exporter-inkscape-plugin
*  G28 - Home all Axis
*  G90 - Use Absolute Coordinates
*  G91 - Use Relative Coordinates
*  G92 - Set current position to cordinates given

## M Codes

*  M0   - Unconditional stop - Wait for user to press a button on the LCD (Only if ULTRA_LCD is enabled)
*  M1   - Same as M0
*  M5   - Stop firing the laser immediately.
*  M17  - Enable/Power all stepper motors
*  M18  - Disable all stepper motors; same as M84
*  M20  - List SD card
*  M21  - Init SD card
*  M22  - Release SD card
*  M23  - Select SD file (M23 filename.g)
*  M24  - Start/resume SD print
*  M25  - Pause SD print
*  M26  - Set SD position in bytes (M26 S12345)
*  M27  - Report SD print status
*  M28  - Start SD write (M28 filename.g)
*  M29  - Stop SD write
*  M30  - Delete file from SD (M30 filename.g)
*  M31  - Output time since last M109 or SD card start to serial
*  M32  - Select file and start SD print (Can be used when printing from SD card)
*  M42  - Change pin status via gcode Use M42 Px Sy to set pin x to value y, when omitting Px the onboard led will be used.
*  M80  - Turn on Power Supply
*  M81  - Turn off Power Supply
*  M82  - Set E codes absolute (default)
*  M83  - Set E codes relative while in Absolute Coordinates (G90) mode
*  M84  - Disable steppers until next move, or use S<seconds> to specify an inactivity timeout, after which the steppers will be disabled.  S0 to disable the timeout.
*  M85  - Set inactivity shutdown timer with parameter S<seconds>. To disable set zero (default)
*  M92  - Set axis_steps_per_unit - same syntax as G92
*  M104 - Set extruder target temp
*  M105 - Read current temp
*  M106 - Fan on
*  M107 - Fan off
*  M109 - Sxxx Wait for extruder current temp to reach target temp. Waits only when heating
*         Rxxx Wait for extruder current temp to reach target temp. Waits when heating and cooling
*  M114 - Output current position to serial port
*  M115 - Capabilities string
*  M117 - display message
*  M119 - Output Endstop status to serial port
*  M126 - Solenoid Air Valve Open (BariCUDA support by jmil)
*  M127 - Solenoid Air Valve Closed (BariCUDA vent to atmospheric pressure by jmil)
*  M128 - EtoP Open (BariCUDA EtoP = electricity to air pressure transducer by jmil)
*  M129 - EtoP Closed (BariCUDA EtoP = electricity to air pressure transducer by jmil)
*  M140 - Set bed target temp
*  M190 - Sxxx Wait for bed current temp to reach target temp. Waits only when heating
*         Rxxx Wait for bed current temp to reach target temp. Waits when heating and cooling
*  M200 - Set filament diameter
*  M201 - Set max acceleration in units/s^2 for print moves (M201 X1000 Y1000)
*  M202 - Set max acceleration in units/s^2 for travel moves (M202 X1000 Y1000) Unused in Marlin!!
*  M203 - Set maximum feedrate that your machine can sustain (M203 X200 Y200 Z300 E10000) in mm/sec
*  M204 - Set default acceleration: S normal moves T filament only moves (M204 S3000 T7000) im mm/sec^2  also sets minimum segment time in ms (B20000) to prevent buffer underruns and M20 minimum feedrate
*  M205 -  advanced settings:  minimum travel speed S=while printing T=travel only,  B=minimum segment time X= maximum xy jerk, Z=maximum Z jerk, E=maximum E jerk
*  M206 - set additional homeing offset
*  M207 - set retract length S[positive mm] F[feedrate mm/sec] Z[additional zlift/hop]
*  M208 - set recover=unretract length S[positive mm surplus to the M207 S*] F[feedrate mm/sec]
*  M209 - S<1=true/0=false> enable automatic retract detect if the slicer did not support G10/11: every normal extrude-only move will be classified as retract depending on the direction.
*  M218 - set hotend offset (in mm): T<extruder_number> X<offset_on_X> Y<offset_on_Y>
*  M220 S<factor in percent>- set speed factor override percentage
*  M221 S<factor in percent>- set extrude factor override percentage
*  M240 - Trigger a camera to take a photograph
*  M280 - Position an RC Servo P<index> S<angle/microseconds>, ommit S to report back current angle
*  M300 - Play beepsound S<frequency Hz> P<duration ms>
*  M301 - Set PID parameters P I and D
*  M302 - Allow cold extrudes
*  M303 - PID relay autotune S<temperature> sets the target temperature. (default target temperature = 150C)
*  M304 - Set bed PID parameters P I and D
*  M400 - Finish all moves
*  M500 - stores paramters in EEPROM
*  M501 - reads parameters from EEPROM (if you need reset them after you changed them temporarily).
*  M502 - reverts to the default "factory settings".  You still need to store them in EEPROM afterwards if you want to.
*  M503 - print the current settings (from memory not from eeprom)
*  M540 - Use S[0|1] to enable or disable the stop SD card print on endstop hit (requires ABORT_ON_ENDSTOP_HIT_FEATURE_ENABLED)
*  M600 - Pause for filament change X[pos] Y[pos] Z[relative lift] E[initial retract] L[later retract distance for removal]
*  M907 - Set digital trimpot motor current using axis codes.
*  M908 - Control digital trimpot directly.
*  M350 - Set microstepping mode.
*  M351 - Toggle MS1 MS2 pins directly.
*  M928 - Start SD logging (M928 filename.g) - ended by M29
*  M999 - Restart after being stopped by error