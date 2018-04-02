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

6. Click on the "Create" button.  This can take several minutes to complete, as downloading the XML data from the repeater isn't very fast.  Watch the Indigo log for the completion message.

This process will not create duplicate devices.  You can use the auto create process to update your existing devices with button type and area (room) information, which makes the room popups in the dialog boxes more useful.

