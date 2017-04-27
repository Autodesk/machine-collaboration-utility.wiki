In order to set up a multi-gantry 3D Printer system, each gantry's local coordinate system needs to be aligned to a universal coordinate system shared by all of the gantries. You can do this by using the offsetX, offsetY, and offsetZ settings of each gantry. Note, the offset settings for each gantry are accessed through a Chrome browser window. We will start editing the settings for bot1, whose UI can be found at the URL http://bot1.local. Reminder: you must be connected to the same network as the gantrys' Raspberry Pis in order for the ".local" address to work.

Here are the steps to coarsely align each gantry.

Note: These instructions cover the steps required for coarse alignment betwen gantries. Fine alignment procedures are hardware specific and not covered on this Wiki page.

<ol>
  <li>Update the name of each gantry</li>
  <ol>
    <li>Each gantry must be renamed to match its appropriate "botX" name. This name must be identical to the hostname. i.e. if the gantry can be found at http://bot1.local, you must rename the gantry to "bot1".</li>
    <li>
      <p>Click on the gantry name in the interface. The name can be found just to the right of the plus sign on the user interface (see image below). In this case, at "http://bot1.local", click on "bot1".</p>
      <img src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Multi-Bot-Calibration/Bot-List-1.png?raw=true"/>
    </li>
    <li>From the HardwareHub user interface, select the gantry's "settings" tab.</li>
    <li>Change the name of your gantry to its appropriate "botX" label. In this example, we will be naming "bot1".</li>
    <li>Click "Update" to update the name of the gantry.</li>
    <li>Verify that the gray box on the right was correctly updated.</li>
  </ol>
  <li>Home all axes of each gantry using the "home all" button.</li>
  <li>Jog each gantry as far as possible in the positive X direction using the jog buttons.</li>
  <li>Jog the first gantry, "bot1," to the approximate center of your build platform in XY. For example, if your build envelope is 1000 x 500 x 200 you would jog bot1 to the point X=500, Y=250.</li>
  <li>Jog the "bot1" gantry in the Z direction so that the nozzle is close to the bed but not touching.</li>
  <li>Place a strip of blue tape or similar directly below bot1's nozzle affixed to the build plate.</li>
  <li>
    <p>Set the Z axis offset for bot1</p>
    <ol>
      <li>Lower bot1 until it just contacts the blue tape.</li>
      <li>Note the Z position as the nozzle contacts the blue tape. For this example, let's say Z = 0.5mm.</li>
      <li>From the HardwareHub user interface, select the gantry's "settings" tab.</li>
      <li>Under the offsetZ setting, enter the value 0.5.</li>
      <li>Click "Update" to update the Z offset.</li>
      <li>Verify that the values on the right side of the screen update to match what you entered.</li>
      <li>Click on the "Dashboard" tab. Your position should now read X = 500, Y = 250, Z = 0.</li>
      <li>Jog up 10mm</li>
      <li>With a pen, mark roughly where the nozzle had made contact with the blue tape. We will calibrate all other gantry coordinate systems to this point.</li>
      <li>Home bot1 in X using the "Home X" button.</li>
    </ol>
  </li>
  <li>
    <p>Set the X and Y axis offset for bot2 (repeat for each gantry, in order ie 2,3,4....)</p>
    <ol>
      <li>Jog bot2 by eye so that it is directly above the mark on the tape from bot1.  REMINDER: this is COARSE alignment.  Get is as close as you can, but fine alignment will happen later.</li>
      <li>Note bot2's current position (For this example, let's say the gantry is at X = 650, Y = 245).</li>
      <li>Click on the "settings" tab.</li>
      <li>
        <p>Update the offsetX and offsetY settings for bot2</p>
        <ol>
          <li>For this example, we want to update the offsets so that bot2's position reads as X = 500, Y = 250</li>
          <li>The X position is currently 650 and it should be 500. We will set offsetX value to (Current Position - Desired Position), aka 650 - 500, or, 150</li>
          <li>The Y position is currently 245. We will set the offsetY value to (Current Position - Desired Position), aka 245 - 250, or, -5</li>
        </ol>
      </li>
      <li>Repeat bot1's step 7 for calibrating the Z axis offset.</li>
      <li>Verify that the gantry's dashboard position reads X = 500, Y = 250, Z = 0</li>
      <li>Home in X using the Home X button.</li>
    </ol>
  </li>
  <li>Repeat step 8 for all other gantries.</li>
</ol>

All of your gantries should now be coarsely aligned to the same coordinate system.
