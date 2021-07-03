# Big Laser: Basic Cutting Tutorial

## Note:

The RD Works laser cutting tutorial has been depreciated. If you wish to learn how to use the Laser Cutter, please follow [the LightBurn tutorial](https://github.com/CCHS-Melbourne/LaserCutter/wiki/Laser-Tutorial-LightBurn). It's better in every way. Complete documentation for RD works is available in a folder in the back room.

## In RD Works:

### 1. Import

![Import icon](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Icon%20-%20Import.png?raw=true)

Import your **DXF** or **AI** file using either the **Import** button toward the left of the top toolbar or from the file menu.

[Check here](https://github.com/CCHS-Melbourne/LaserCutter/wiki/Laser-03-%22Big%22---Operation#importing-issues-and-limitations-of-rd-works) if RD Works is having problems with your file.

### 2. Delete Overlapping Lines

![Overlapping lines icon](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Icon%20-%20Delete%20Overlap.png?raw=true)

Highlight your design by dragging a box around it, click the **Delete Overlap** icon then press **OK**.
Often designs can contain overlapping lines which if not removed will result in the laser cutter taking multiple passes over the same path.

### 3. Cut Optimize

![Cut Optimize icon](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Icon%20-%20Cut%20Order.png?raw=true)

Click the **Cut Optimize** button on the tool bar then select **OK**. All the defaults are correct.

A toolpath will be created with the cuts ordered from internal to external. This reduces the risk that parts will move as they are cut from the material.

### 4. Select Power and Speed settings from the Parameter Library

![Layers](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Layers.png?raw=true)

Double click on the layer in the control panel on the right of the screen.

![Parameter Library button](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Parameter%20Library.png?raw=true)

Select **Parameter Library** and **Load** a setting from the list of materials. All materials cleared to be cut on the machine have settings saved already. Check the [Materials List](https://github.com/CCHS-Melbourne/LaserCutter/wiki/Materials-List) to see the full list of approved materials. Please consult an expert before proceeding if your material is not there.

### Also have something you'd like to engrave?

If your design also includes an Etch/Engrave component, please read the [Etching/Engraving](https://github.com/CCHS-Melbourne/LaserCutter/wiki/Laser-03-%22Big%22---Operation#etching--engraving) portion of the Laser Operation guide.

### 5. Download

![Download](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Download.png?raw=true)

Send your job to the laser cutter by clicking the **Download** button toward the lower right of the interface. Make sure the laser cutter has first been turned on following the [On procedure](https://github.com/CCHS-Melbourne/LaserCutter/wiki/Laser-03-%22Big%22---Operation#on-procedure). When prompted save your file as DEFAULT and overwrite the existing job.

## On the Laser Cutter:

### 6. Place the material on the bed

Often materials can be marked on the underside when the laser hits the cut bed, this is mostly apparent on very slow cuts. To minimize this issue, make use of scrap pieces of the same thickness to space your material from the bed. Make sure to consider where the cut will occur and place your spacers accordingly. If your design contains fast detailed movements of the laser head, there is potential for your material to move on top of your spacers. Take this into consideration when choosing to use spacers and how you use them.

If you are cutting acrylic, remove the protective paper film from both sides of the material to prevent potential fires.

### 7. Set the focal depth

Press the **Z/U** button, then navigate to the **Auto Focus** option. Make sure that the Z-height sensor is over your material, then press **Enter**. The machine will automatically raise the bed to the sensor, then lower it to the correct focal depth. Once the bed height is set, press **Esc** to exit the menu.

If you've used spacers to keep your material off the bed, it's best to place the sensor above a spacer to prevent flexing of the material during the process and thus setting an incorrect focal depth.

![Auto Focus](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Auto%20Focus.jpg?raw=true)

If you are not able to guide the head over the material because it's thickness combined with the spacers are too high, you may need to [lower the bed](https://github.com/CCHS-Melbourne/LaserCutter/wiki/Laser-03-%22Big%22---Operation#raising-and-lowering-the-bed) first. 

### 8. Set the origin

Use the arrow buttons to guide the head around the bed. In RD Works, the origin is wherever the center of the Green square is, typically this is in the top right corner of your part. Align the laser head appropriately over your material then press **Origin** to set the origin where the head is.

If your material is too thick to fit under the laser head in at it's current height, you may need to [lower the bed](https://github.com/CCHS-Melbourne/LaserCutter/wiki/Laser-03-%22Big%22---Operation#raising-and-lowering-the-bed).

### 9. Check the frame

When the **Frame** button is pressed, the head will trace a rectangle of the outer bounds of where the cut will take place. Use this to help determine that your material is correctly located and the cut will occur where you intend it to. This is especially useful for maximizing use of materials and scraps, or for determining that you pressed **Origin** correctly in step 8.

### 10. Turn on the fan

**!!!** Not turning on the fan is the fastest way to destroy the optics in the laser cutter. Not only does the exhaust keep smoke and gasses away from the mirrors, but a compressor that keeps positive pressure and thus all gasses and smoke out of the laser head and away from the lens is also triggered by the fan switch. Never start an operation without the fan running.

### 11. Press Start

Press the **Start/Pause** button to begin your cut. Keep an eye on your job to make sure that everything happens as expected. In case of fire, hit the emergency stop button immediately. There is a fire extinguisher attached to the pigeon holes nearby the machine if necessary.

### 12. Wait 60 seconds

Leave the fan on and the lid closed for 60 seconds after the cut has completed to allow for smoke and gasses to fully clear the chamber and prevent them from entering the space or your lungs.

### 13. Clean up after yourself

Remove your parts and all debris and material from the cut bed. Keep the surface on top of the laser cutter clear. Delete all files left on the desktop of the computer. Anything left on the computer may be deleted without warning.
