# On procedure

* Turn on the computer and monitor.
* Open the door and check that the cutting bed is clear of obstructions. The laser head will automatically return to machine origin when the machine is turned on - obstructions could potentially damage the machine. 
* With the lid closed, turn on the laser cutter by twisting to disengage the emergency stop button.
* Wait for the head to return to home (far right corner), then to return to its last set origin position.
* Check that the chiller has automatically turned on, if not power it on. It is currently located on the ground to the left of the cutter, underneath Black Laser. 
* Only turn on the exhaust fan just prior to cutting (and off 45 seconds after cutting).

# Off procedure

* Turn off the fan.
* Home the machine: Return the head to the far back-right of the cut bed **and set the origin there**.
* Turn off the laser cutter using the emergency stop button.
* Clear the cut bed of any materials and debris.
* Close the door.
* **Do NOT** turn off the chiller power switch. It will turn off automatically and resume next time the cutter is turned on.
* Remove all materials from the top of the laser cutter.
* Exit LightBurn/RD Works and shut down the computer.
***

# Laser head parts

![Laser head parts](https://raw.githubusercontent.com/CCHS-Melbourne/Laser-Cutters/master/WikiImages/Laser%20Head%20Parts.jpg)

***
# Moving the laser head

While not in the menu, the head can be controlled using the arrow buttons. Press **Esc** on the control panel to exit the menu.

![Console](https://raw.githubusercontent.com/CCHS-Melbourne/Laser-Cutters/master/WikiImages/Console.jpg)

# Raising and lowering the bed

Press the **Z/U** button on the console to enter the menu.

![Z Move](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Z-Move.jpg?raw=true)

Select the **Z Move** option and then press the **Left arrow** to lower the bed and the **Right arrow** to raise it.

Press **Esc** when done to exit the menu.



# Auto focus

Press the **Z/U** button located in the middle of the arrow buttons on [the machine console](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Console.jpg?raw=true) to enter the menu.

![Auto Focus option](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Auto%20Focus.jpg)
Use the up/down arrows to move through the menu to the Auto Focus option.
        
Press **Enter** on the console. The machine will raise the cut bed until it triggers the Z-Height sensor, lower, then raise again slowly to trigger the Z-Height sensor again. The cut bed will then lower to the pre-determined focal depth.

Press **Esc** when done to exit the menu.

# Setting the auto focus focal depth offset

Note: This section discusses changing the distance that the bed recedes from the Z-height trigger during the auto-focus process, and not the changing of the focal depth which is constant for the lens used.

In RDWorks, with the laser cutter turned on, goto the **User** tab in the control panel.

At the bottom of the control panel, select **Read**. RDWorks will retrieve the current setting from the laser cutter.

Scroll down to the **Other** section where you will find the **Focus Depth(mm)** setting. Change this setting then **Write** the new values to the laser cutter.

Note that changing the values will not change the final position after an auto-focus operation by a 1:1 ratio, it is in practice much smaller adjustment. The value an arbitrary unit (not metric millimetres) to be increased and decreased until the desired depth is achieved.

The process can be found in this document: https://www.bosslaser.com/Download_pdf/focus_depth.pdf

# Frame slop warning

When starting a cut with the laser head set to an origin of Y=0.0, or X=0.0, the laser cutter controller throws a 'frame slop' warning despite no apparent reason for the error to be given. This can typically be ignored (enter to continue, or move the head off Y=0.0), double check to make sure your cut will not actually exceed the limits of the cut area.

# Controller firmware settings

There are deep settings in the controller firmware for machine setup and default behaviours. In order to access/change them, you will need to load RD Works and **Read** the settings from the controller before editing, and then **Write** them back to the controller.

**There is no reason to ever edit these settings.** Everything is set up and working. If however we need to replace the controller at any stage, these settings will need to be checked.


# Lens and mirror maintenance 

Maintenance procedures are detailed on the [maintenance procedures page](https://github.com/CCHS-Melbourne/Laser-Cutters/wiki/Maintenance-Procedures).

Lenses and mirrors require semi-regular cleaning to keep the optics performing at optimal levels. Over time, oils and residue will build up on the lens. The more residue there is on the lens, the less light will be transmitted, converting that energy to heat instead. This in turn destroys the coating on the lens and bakes the foreign material onto the glass, permanently damaging it. To prevent all that, here at CCHS we clean the lens once a month.

![Particulate matter on focusing lens](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Big%20Laser%20Lens.jpg?raw=true)
This image shows the buildup of particulate matter on the lens and [in the barrel](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Barrel%20Particulate.jpg) after only 8 weeks of use. This period included some, but not a significant amount of plywood cutting. Clean the lens at regular intervals, especially if a lot of fibrous materials are being cut.

# Cleaning the Cut Bed

Cutting plywood results in the buildup of soot and [residue on the cut bed](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Charred%20Bed%2002%20-%20Residue.jpg?raw=true). When the laser passes over affected areas it results in flareups which can ignite the material being cut. The bed needs to be periodically cleaned to minimize fire risk.

![Charred cut bed in need of cleaning](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Charred%20Bed.jpg?raw=true)

The cut bed mesh is made from 303 stainless and can be cleaned with oven cleaner. [The process for cleaning the bed](https://github.com/CCHS-Melbourne/Laser-Cutters/wiki/Maintenance-Procedures#cleaning-the-bed) is documented in the maintenance procedures page of this wiki.