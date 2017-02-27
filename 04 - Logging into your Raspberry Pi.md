### Logging into your Raspberry Pi

Prerequisite - You will need to have Bonjour installed in order to access each Raspberry Pi at a "Human-Friendly" IP address.  
Download Bonjour Print Services for Windows [here](http://support.apple.com/downloads/DL999/en_US/BonjourPSSetup.exe).  
After installing Bonjour, and also in the case of networking issues, restarting the computer is a good first-step for troubleshooting.  

<ol>
  <li>
    <p>Download the application PuTTY <a href="https://the.earth.li/~sgtatham/putty/latest/x86/putty-0.67-installer.msi">here</a>. We will use this application to log into the Raspberry Pi.</p>
  </li>
  <li>
    <p>Install the PuTTY application.</p>
  </li>
  <li>
    <p>Open the PuTTY application.</p>
  </li>
  <li>
    <p>Enter "mcu.local" into the "Host Name (or IP address)" field and then click "Open".</p>
  </li>
  <li>
    <p>PuTTY will now open a terminal. If this is your first time connecting, your will be asked to approve a security certificate; go ahead and accept by hitting "enter". Once the terminal is up, it will prompt you for a user. Enter "pi" and then hit "enter".</p>
    <p>PuTTY will ask for a password. The default password is "raspberry". Enter this into the terminal.</p>
    <p>You'll notice that when you type, nothing happens. The terminal hides your typed password on purpose. Just keep typing the password. When you have finished typing "raspberry" hit "enter".</p>
  </li>
</ol>
