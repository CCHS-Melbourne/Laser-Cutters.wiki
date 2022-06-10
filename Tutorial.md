# Basic Laser Cutting Tutorial


![Critical](https://github.com/CCHS-Melbourne/Laser-Cutters/blob/master/WikiImages/Critical.png?raw=true)

The laser cutter can be potentially dangerous or easily damaged if not treated with respect. Please read each step carefully, pay particular attention to the steps containing this warning symbol. Familiarise yourself with the [Rules](https://github.com/CCHS-Melbourne/Laser-Cutters/wiki/Rules) for use, they are almost entirely focused on the safe operation of the machine.

## Load LightBurn:

![LightBurn Icon](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/LightBurn%20-%20Icon.jpg?raw=true)

## 1. Import

![Import](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/LightBurn%20-%20Tool%20Bar%20-%20Import.png?raw=true)

Import your **DXF, AI, SVG, or PDF** vector file using either the **'Import'** button toward the left of the top toolbar or from the file menu. All the lines and shapes in your file will be grouped into a single object. If you need to move things around or to place them on different layers you will first need to ungroup everything by right-clicking the selected object and choosing 'ungroup' or by using the menu option to do the same.

## 2. Layers

LightBurn does not recognise the layers used by the software used to create the file. Instead, layers are created according to the colours used in your file. If everything in your file needs to be cut with the same setting, then everything can be on the same layer. If not, select the objects which need to be on their own layer and create a new layer for them by clicking on one of the colours in the lower left of the interface.

![Layer Bar](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/LightBurn%20-%20Layers%2001.png?raw=true)

## 3. Select settings from the material library.

![Library](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/LightBurn%20-%20Library.png?raw=true)

[All materials which have been cleared to be cut](https://github.com/CCHS-Melbourne/LaserCutter/wiki/Materials-List) on the laser cutter have settings included in the material library. Optimal settings have already been determined, all you need to do is assign the right settings to your layers.

The library is accessible by clicking on the **Library** tab at the bottom of the interface panels on the right.

Navigate through the tree to find the material and setting you wish to use and then - with the appropriate layer selected - click the **Assign to layer** button.


## 4. Do you have a layer you'd like engraved?

Etch settings are also included in the material library. They can be found under the **No Thickness** section of the appropriate material.

For **Vector etching**, the function is the same as a cut setting but with lower power and/or faster speed.

For **Fill etching**, the laser head will pass back and forth over the material many times, line by line to create the image. This can be very slow for large areas, so typically we try to avoid using it.

## 5. Optimize settings

![Optimize](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/LightBurn%20-%20Laser%20-%20Optimize.png?raw=true)

From the **Laser** tab, make sure that **Optimize cut path** is turned on.

Open the **Optimization Settings** menu and make sure that the **Remove overlapping lines** option is turned on.

Look through the cut order and priority setting and make sure that everything makes sense. You may need to re-order your layers by clicking on the layer, then pressing the up and down arrows to the right of the layers to re-order them.

## 6. Preview

![Preview](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/LightBurn%20-%20Tool%20Bar%20-%20Preview.png?raw=true)

Click the Preview button to open the preview window. In here you can check to see that everything cuts as expected and in a logical order.

## 7. Send your job to the laser cutter

![Send](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/LightBurn%20-%20Laser%20-%20Send.png?raw=true)

Send your job to the laser cutter by clicking the **Send** button on the right of the **Laser** tab. Make sure the laser cutter has first been turned on following the [On procedure](https://github.com/CCHS-Melbourne/LaserCutter/wiki/Laser-Operation#on-procedure). When prompted, save your file as the default option and overwrite the existing job.

## 8. Place the material on the bed

Materials such plywood and cardboard can be placed directly on the cut bed.

Acrylic can be marked on the underside when the laser reflects off the cut bed, this is most apparent on very slow cuts. To minimize this, make use of the blocks or spacer bolts to space your material off the bed. Make sure to consider where the cut will occur and place your spacers accordingly. Try to avoid having the laser head pass over a block during your cut.

If you are cutting acrylic, remove the protective paper from both sides of the material to prevent potential fires. The plastic protective film can be left on, but it is advisable to remove it from the top surface if you have etch layers. 

## 9. Set the focal depth

Use the arrow buttons on [the machine's console](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Console.jpg?raw=true) to guide the head over your material.

Press the **Z/U** button, then navigate to the **Auto Focus** option. Make sure that the Z-height sensor is over your material*, then press **Enter**. The machine will automatically raise the bed to the sensor, then lower it to the correct focal depth. Once the bed height is set, press **Esc** to exit the menu.

*If you've used spacers to keep your material off the bed, it's best to place the sensor above a spacer to prevent flexing of the material during the process and thus setting an incorrect focal depth (or crashing the head).

![Auto Focus](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Auto%20Focus.jpg?raw=true)

## 10. Set the origin

The origin is the position from which the laser cutter will start its operation. This position can be set anywhere on the cut bed. 

Use the arrow buttons on [the machine's console](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Console.jpg?raw=true) to guide the head around the bed. In LightBurn, the Origin is wherever the centre of the Green square is, typically this is in the top right corner of your part, though it can be changed easily by changing the Job Origin location in the **Laser** tab. Align the laser head appropriately over your material then press **Origin** on the machine console to set the origin where the head is.

## 11. Check the frame

When the Frame button on the machine console is pressed, the head will trace a rectangle of the outer bounds of where the cut will take place. Use this to help determine that your material is correctly located and the cut will occur where you intend it to. This is especially useful for maximizing use of materials and scraps, or for determining that you pressed Origin correctly in step 9.

## 12. Turn on the camera (Optional)

![Camera](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/LightBurn%20-%20Camera.png?raw=true)

From the **Camera Control** tab, select the USB camera from the drop-down menu. It takes a few seconds for the camera to initialize. Having the camera on screen while cutting will allow other people in the space more familiar with the machine to identify when [things are going wrong](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/Fire.jpg?raw=true).

## 13. Turn on the fan

**!!!** Not turning on the fan is bad for a bunch of reasons. Not only does the exhaust keep smoke and gasses away from the mirrors, but a compressor that keeps positive pressure and thus all gasses and smoke out of the laser head and away from the lens is also triggered by the fan switch. This airflow additionally serves to cool the lens. Never start an operation without the fan running.

## 14. Press Start

**! Before pressing start**, note that there's a known issue where sometimes the head will move to the first cut position, then the bed will raise (or lower) unexpectedly and will not stop. **Hit the E-STOP immediately** if this happens. (This behaviour has not occurred since updating Lightburn.)

Ask for assistance. You may need to clear your material from the bed before turning the machine back on. Keep in mind that as soon as you do turn it on, the head will move quickly to the machine home, then back to wherever the origin is set.
To fix this issue, reset the focal depth and try re-sending your job to the laser cutter.

Press the **Start/Pause** button on the laser cutter to begin your cut. While it is possible to start the job from the **Laser** tab, using this method cut can result in errors.

Keep an eye on your job to make sure that everything happens as expected. In case of fire, hit the emergency stop button immediately. There is a fire blanket on the left leg of the rack mounted above the laser cutter, and an extinguisher on the wall a meter to the right of the machine if necessary.

## 15. Wait 45 seconds

The lid may be opened as soon as the smoke clears for cardboard and ply and other non-plastic material.

![Critical](https://github.com/CCHS-Melbourne/Laser-Cutters/blob/master/WikiImages/Critical.png?raw=true)

If you've been cutting plastic of any kind, however, leave the exhaust fan on and the lid closed for 45 seconds after the cut has completed allowing for smoke and gasses to fully clear the chamber and prevent them from entering the space or your lungs. There should be a timer located nearby. While all materials cleared to be cut are considered "safe", that doesn't mean that they pose no risk if fumes are inhaled.

## 16. Clean up after yourself

Remove your parts and all debris and material from the cut bed. Keep the surface on top of the laser cutter clear. Delete all files left on the desktop of the computer. Anything left on the computer may be deleted without warning.

## 17. Home the machine and set the origin there

![Critical](https://github.com/CCHS-Melbourne/Laser-Cutters/blob/master/WikiImages/Critical.png?raw=true)

![Home](https://github.com/CCHS-Melbourne/LaserCutter/blob/master/WikiImages/LightBurn%20-%20Laser%20-%20Home.png?raw=true)

Return the head to the back right of the cut bed **and set the origin there**. Background: Immediately after being turned on, the laser head will return to machine home (back right) then move very quickly to the last origin position. If the origin is not located at the back of the machine there is potential for the head to rapidly and unexpectedly move into the cut area. This could potentially harm the machine or the operator if the **On procedure** is not followed correctly. Turn off the machine following the [Off procedure](https://github.com/CCHS-Melbourne/LaserCutter/wiki/Laser-Operation#off-procedure) if nobody else is waiting to use it.

## 18. Label and date your material

If you've purchased a sheet of plywood or acrylic and wish to leave the remainder at the space, please label it with your name and the date (Month and year is enough).