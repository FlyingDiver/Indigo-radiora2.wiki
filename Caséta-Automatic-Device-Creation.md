1. You will need an Integration Report from your Smart Bridge for this process.  This is obtained using the mobile device application.  The report will be emailed to you by the application.

1. Select the "Create Devices from Caséta Smart Bridge Pro" menu option.

2. If you want all the created devices group by type (Dimmer, Keypad Button), select "Device Type".  If you want all devices located in a specific Area (Room) grouped together, select "Device Location". 

3. If you use the pseudo-buttons from your Smart Bridge Pro, check the box.

4. Paste the Integration Report (JSON data) into the text box.  The data starts with these lines:
```
{
 "LIPIdList" : {
   "Devices" : [
     {
```
and ends with this:
```
     }
   ]
 }
}
```

6. Click on the "Create" button.  Watch the Indigo log for the completion message.

The JSON data for the Smart Bridge Pro does not have as much detail as the XML data used for the RRA2.  In particular, the loads are not identified as Dimmers, Switches, Shades, etc.  So the plugin creates all devices as Dimmers. Shades generally work the same as Dimmers (100% is full Open).  If you need functionality specific to an Indigo device type, you will need to edit the device to change the type.  Unfortunately, you'll have to re-enter the Integration ID when you do this.  This should be corrected in a future release.

This process will not create duplicate devices.  You can use the auto create process to update your existing devices with button type and area (room) information, which makes the room popups in the dialog boxes more useful.
