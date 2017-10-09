<h3>Burning MCU onto an SD Card</h3>
<ol>
  <li>Download the latest "MCU" Raspberry Pi image <a href="https://github.com/Autodesk/machine-collaboration-utility#download-the-raspberry-pi-image">here</a>.</li>
  <li>Unzip the downloaded file.</li>
  <li>Install the unzipped "mcu_vX.X.X.img" file onto a micro SD card.
    <ul>
      <li>On Windows, you will use Win32DiskImager to write MCU onto the SD card. Download this software <a href="https://sourceforge.net/projects/win32diskimager/files/latest/download">here</a>.</li>
      <li>Install the Win32DiskImager software. Be sure to create a desktop icon.</li>
      <li>
        <p>When the software installation is complete, uncheck both "View Readme.txt" and "Launch Win32DiskImager".</p>
        <img alt="Win32 Setup" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/documentation/Asset-Storage/Wiki/Installing-MCU/win32.jpeg?raw=true" width="500">
        <br/>
        <br/>
        <br/>
      </li>
    </ul>
  </li>
  <li>
    <p>From your desktop, right-click on the "Win32DiskImager" icon and select "Run as administrator".</p>
    <img alt="Run as admin" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/documentation/Asset-Storage/Wiki/Installing-MCU/admin.png?raw=true" width="400">
    <br/>
    <br/>
    <br/>
  </li>
  <li>
    <p>Open a File Explorer window.</p>
    <img alt="Open file explorer" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/documentation/Asset-Storage/Wiki/Installing-MCU/file-explorer.jpeg?raw=true" width="400">
    <br/>
    <br/>
    <br/>
  </li>
  <li>
    <p>Take note of the available File Drives and their corresponding letters.</p>
    <img alt="Available drives before" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/documentation/Asset-Storage/Wiki/Installing-MCU/find-sd-before.jpeg?raw=true" width="400">
    <br/>
    <br/>
    <br/>
  </li>
  <li>
    <p>Insert your SD card. You should see the File Explorer window create an additional icon and corresponding letter.</p>
    <img alt="SD Card After" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/documentation/Asset-Storage/Wiki/Installing-MCU/find-sd-after.jpeg?raw=true" width="400">
    <br/>
    <br/>
    <br/>
  </li>
  <li>
    <p>In the Win32DiskImager software, select the letter that represents your SD Card. Make sure you have the correct drive for the SD card selected.</p>
    <img alt="Select SD Card" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/documentation/Asset-Storage/Wiki/Installing-MCU/select-card.jpeg?raw=true" width="500">
    <br/>
    <br/>
    <br/>
  </li>
  <li>
    <p>Click on the folder icon and select the unzipped "mcu_vX.X.X.img" file.</p>
    <img alt="Select SD Card" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/documentation/Asset-Storage/Wiki/Installing-MCU/select-image.jpeg?raw=true" width="500">
    <br/>
    <br/>
    <br/>
  </li>
  <li>
    <p>In the Win32 Disk Imager software, click on the "Write" button to write the MCU software onto your SD card.</p>
  </li>
  <li>
    <p>Select "Yes" to confirm. Note, this will delete any files currently stored on the SD card. Writing the SD card image should take 5-10 minutes. Go grab some coffee and talk to your dog about the weather.</p>
  </li>
  <li>
    <p>When the process is complete, a dialog box will pop up saying "Write Successful". Click "Ok".</p>
  </li>
  <li>
    <p>Remove the SD card from your computer.</p>
  </li>
</ol>
