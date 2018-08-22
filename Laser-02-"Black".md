# Specs

* Acquired: August 2015 (kindly donated to the CCHS by James Muraca)
* Laser type: CO2 Glass sealed laser tube
* Laser power: 40w
* Bed size:
* Firmware: GRBL
* Software: CamBam > Pronterface

# Known issues

# LCD Error Messages

“READY TO CUT” – machine is ready to cut and laser is armed

“CLOSE COVER(S)” – ensure all 5 covers are properly closed and locked shut*

“E-STOP PRESSED” – twist the E-Stop clockwise to disengage*

“KEY OFF” – turn the Key to the ON position*

“CHECK FLOW RATE” – ensure the chiller is powered on and that liquid is flowing through the laser tube

“CHECK TEMPERATURE 1” – the temperature of the coolant is outside acceptable limits, check the
chiller is powered on and that liquid is flowing through the laser tube

“CHECK TEMPERATURE 2” – as above

# If a Fault Occurs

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

# Flashing Firmware

Flash the firmware using the standard procedure for uploading a sketch to an arduino. The Laser Cutter
USB cable is used to do this.

# Maintenance

Check the water in the chiller is clean / replace with fresh distilled water /check water level
Clean the bed area and underneath the bed area
