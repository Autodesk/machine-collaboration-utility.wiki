The Raspberry Pi that controls ALL of the gantries is not connected to any of the gatries.  It is, however, connected to the same network as the other Raspberry Pis. We call this Rapberry Pi the "Conductor."

In this example, the Conductor's hostname should be set to "conductor" so that its user interface is available at http://conductor.local.

In order for the "Conductor" Raspberry Pi to work, it needs to know the name and IP address of each gantry.

<ol>
  <li>Go to the Conductor user interface at http://conductor.local</li>
  <li>
    <p>Set up the "conductor" user interface.</p>
    <ol>
      <li>Select "Conductor _______" where the ______ is the name of your particular board type (Smoothieboard or Printrboard, etc.).</li>
      <li>Click the "Create" button.</li>
    </ol>
  </li>
  <li>From the main page ("http://conductor.local") select "Conductor___________", just to the right of the plus sign.</li>
  <li>Add "botA" to the Conductor by adding its name, "botA" and it's endpoint "http://botA.local/v1/bots/solo" to the Player form at the bottom of the page.</li>
  <li>Click the green Add Player button.</li>
  <li>Repeat for any additional gantries, i.e. botB, botC, botD, etc...</li>
  <li>When you have added all of your gantries, click the green "Connect" button.  You should now see "BotA," "BotB" etc. buttons at the top of the screen.</li>
  <li>By clicking on each of the individual gantries available at "http://conductor.local" (botA, botB, etc...), verify that each of the gantries is providing position feedback in the "POSITIONING" field.  You should see a number in the position fields.</li>
  <li>In case of errors, sometimes a reboot of the software is necessary. We have built in a reset button at the bottom right of the screen. Clicking it will restart HardwareHub and refresh your page.</li>
</ol>
