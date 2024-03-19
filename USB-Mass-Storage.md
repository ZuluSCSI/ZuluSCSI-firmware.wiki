**USB Mass Storage for ZuluSCSI**

### Theory of operation

1. Set EnableUSBMassStorage=1 in the [SCSI] section of zuluscsi.ini
1. Connect ZuluSCSI to a computer with a USB cable. **The device ZuluSCSI is installed in must be powered off!**
1. ZuluSCSI LED should turn on solid and begin blinking. It is now in Mass Storage mode.
1. A drive corresponding to your SD card will show up in finder/explorer/etc.
1. Perform any changes you wish. 
1. Eject the drive/drag it to trash to eject.
1. ZuluSCSI LED should go out, and ZuluSCSI resumes normal operation. 

The USB cable can now be unplugged (or it may be left plugged in to access Serial console), and the device attached to ZuluSCSI may be powered on.

**If a USB cable is not attached to a PC at power on, ZuluSCSI will function normally.** In other words, ZuluSCSI's behavior will change only when the USB cable is connected to a PC whereupon it will enter Mass Storage Mode.

### Important notes

- ZuluSCSI start-up will be delayed up to a second with Mass Storage enabled.
- If ZuluSCSI has entered Mass Storage mode, ZuluSCSI **will not act as a SCSI emulator**. This is expected behavior: don't turn on the device ZuluSCSI is installed in while using MSC mode as it will not see any Zulu disks.
- It may take 10-15 seconds for the SD card to become accessible on the PC during which the LED will be blinking. This is normal. Transfer speeds are USB 1.1 speeds of around 1MB/second. Fast blinking represents reads, slow blinking represents writes.
- If the LED goes out instead of beginning to blink when plugged into a PC, ZuluSCSI did not enter mass storage mode. Try unplugging ZuluSCSI and plugging it back in to try again; this can occur if the computer is slow to scan the USB device.
- **Do not allow the computer to go to sleep while a transfer is in progress. ZuluSCSI may eject itself if the computer goes to sleep.** 
- Once mass storage mode has been exited, or if it was never entered, it is not possible to enter mass storage mode again until the ZuluSCSI has been powered off.
- A SD card must be installed in the ZuluSCSI to use mass storage mode. It will not enter mass storage mode otherwise.