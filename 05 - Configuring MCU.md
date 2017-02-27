### Configuring your MCU instance

<ol start="0">
  <li>Per the instructions in step 4, ssh into your Raspberry Pi.</li>
  <li>
    <p>From the ssh terminal type "sudo raspi-config" and then hit "enter"</p>
    <p>During the following steps, enjoy the retro blue screen. Warning, your mouse is no good here. You can navigate by using the arrow keys on your keyboard. You can select a highlighted option by hitting "enter" on your keyboard</p>
  </li>
  <li>
    <p>Select "1 Expand Filesystem" and hit "enter".</p>
  </li>
  <li>
    <p>After the SD card is done resizing, select "OK" by hitting "enter".</p>
  </li>
  <li>
    <p>Navigate to "9 Advanced Options" and select it by hitting "enter".</p>
  </li>
  <li>
    <p>Navigate to "A2 Hostname" and select it by hitting "enter".</p>
  </li>
  <li>
    <p>Read the naming convention rules and then hit "enter"</p>
  </li>
  <li>
    <p>Erase (with backspace) the existing name "mcu" and replace it with a unique name, appropriate for the gantry that it will be connected to. i.e. "bot1".</p>
    <p><strong>Be sure to keep track of the new name.</strong></p>
  </li>
  <li>
    <p>After you have entered the desired name, hit "enter".</p>
  </li>
  <li>
    <p>Select "Finish". You have to use the "right" arrow in order to highlight it.</p>
  </li>
  <li>
    <p>Select "Yes" when asked to reboot.</p>
    <p>Don't worry. This will not restart your computer, this will only restart the Raspberry Pi.</p>
    <p>When the Pi reboots, the PuTTY connection will be lost; go ahead and close the terminal window.</p>
  </li>
  <li>
    <p>Your device should now be available at "http://unique-name.local", or per the name used in these instructions "http://bot1.local". Open Chrome and enter the appropriate url.</p>
    <p>Give the Raspberri Pi up to a minute or two to reboot; if your browser can't find the page at the url "http://your-bot-name.local", refresh until it shows up. If it takes longer than 5 minutes, there is a problem.</p>
    <p>Be sure to include "http://" or else the website may not load.</p>
    <p>If everything is set up correctly, your web-browser should look like this:</p>
  </li>
</ol>

### Your Raspberry Pi is now set up with HardwareHub!
