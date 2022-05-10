# ZuluSCSI

## Table of contents

* [Introduction to ZuluSCSI](#introduction-to-ZuluSCSI)
  * [Overview](#introduction-overview)
  * [ZuluSCSI History](#introduction-history)
  * [ZuluSCSI Models](#introduction-models)
  * [Features](#introduction-features)
    
* [Using ZuluSCSI](#using-the-ZuluSCSI)
  * [Quickstart Guide](#using-quickstart)
  * [Understanding SCSI](#using-scsi) 
  * [Installation](#using-installation)
  * [General Use](#using-general)
  * [Understanding File Systems](#using-formats)
  * [Advanced Options](#using-advanced)
  * [Transferring Data](#using-transferring)
  
* [Limitations](#limitations)
  * [File Systems and Formatting](#limitations-formatting)

  
## <a id="introduction-to-ZuluSCSI"></a> Introduction to ZuluSCSI

### <a id="introduction-overview"></a> Overview
ZuluSCSI is an image-based SCSI hard drive emulator, where disks are represented as images that are stored on a FAT32 or exFAT-formatted SD card. SCSI (pron. "scuzzy") stands for Small Computer System Interface, and was a data connection and transfer standard from the mid 1980s and was used in a range of devices. 

A number of companies utilised the SCSI standard for their products. Arguably the most well known was Apple Computer, adopting the SCSI standard for its Macintosh line of computers from 1986 until it was phased out in favour of the IDE standard in 1997.

### <a id="introduction-history"></a> ZuluSCSI History & Lineage

ZuluSCSI development began in November of 2021, and was developed by Rabbit Hole Computing, in response to ongoing semiconductor shortages, which began in late 2020, and have become more severe since mid-late 2021.

### <a id="introduction-models"></a> ZuluSCSI Models

| Device version | Description |
| :-- | :-- |
| ZuluSCSI v1.0 | Is a compact version of the original ZuluSCSI design. It has a 50 pin internal SCSI connector, a standard floppy-style Berg power connector, hardware termination and uses a micro SD card for storage. It can be configured to emulate up to seven\* separate SCSI devices. |
| ZuluSCSI v1.1 | Has a 50 pin internal SCSI connector, a Berg power connector, software configurable termination and uses a full sized SD card for storage. It can be configured to emulate up to seven separate SCSI devices. |
| ZuluSCSI Mini | Has a compact form factor, a plastic case, a DB25 pin external SCSI connector, permanently enabled termination and uses a micro SD card for storage. It can be configured to emulate up to seven separate SCSI devices. |
| ZuluSCSI PowerBook Edition | Is a variation on the ZuluSCSI Mini, modified for use within an Apple Macintosh PowerBook laptop. It has a 50 pin internal connector, fixed, permanently enabled SCSI termination, and uses a microSD card for storage. It can be configured to emulate up to seven separate SCSI devices. |

### <a id="introduction-features"></a> Features

| Hardware Version/Edition | V1.0      | V1.1      | V1.0 Mini | V1.0 PowerBook |
|-----------------------------------------------------------------------------------------------------------------|-----------|-----------|-----------|----------------|
| Emulates a range of different devices, <br>including hard drives, CD-ROMs,<br>SCSI floppy, and removable media. | Yes       | Yes       | Yes       | Yes            |
| Software configurable termination                                                                               | Yes       | Yes       | Always On | Always On      |
| Multiple drives on a single card, <br>each with a unique SCSI ID                                                | Up to 7   | Up to 7   | Up to 7   | Up to 7        |
| Low power consumption, can operate solely on power from the<br> SCSI connector in most instances                | Yes       | Yes       | Yes       | Yes            |
| Compatible with a wide range of SCSI enabled computers and device                                               | Yes       | Yes       | Yes       | Yes            |
| SD Card Type                                                                                                    | Full Size | Full Size | MicroSD   | MicroSD        |

## <a id="configuration"></a> ZuluSCSI Configuration

By default, ZuluSCSI will search for files with a specific filename structure, for files ending in .img, .hda, or .iso format.

Upon initialization, the firmware searches for files on a FAT32 or exFAT-formatted SD card, with filenames of "HDn.img" or "HDn.hda", where 'n' is unique SCSI ID, 0-7. SCSI ID 7 is almost always reserved for the ID of the SCSI controller itself, and shouldn't be used.

All ZuluSCSI configuration is done via an optional, text-based "ini" configuration file, and therefore, there's no graphical configuration utility, such as there is with SCSI2SD (scsi2sd-util and scsi2sd-util6)

If present, the ZuluSCSI fimrware will parse the contents of 'zuluscsi.ini' file during initialization, and will log information about detected and configured files to 'zululog.txt'

### <a id="firmware-update"></a> ZuluSCSI Firmware Update process

The ZuluSCSI firmware update process is as simple as placing a firmware file in the root directory of an SD card, and then turning on/applying power to the ZuluSCSI. The custom bootloader will look for an "zuluSCSIxxx.bin" firmware file, and, if present, it will self update on power-up, which takes approximately two seconds. During the update, the LED will flash rapidly, then remove the firmware update file from the SD card, and finally reboots, to execute the new firmware.

### <a id="dip-switches"></a> ZuluSCSI DIP switch settings

ZuluSCSI V1.0 and V1.1 include a four-position DIP switch setting, with four switches. The default position for these switches is OFF, except for the Termination (labelled TERM on the board) DIP switch, which is enabled by default, and should remain so as long as the ZuluSCSI is either the only or last device on your device's physical SCSI bus.

### <a id="troubleshooting"></a> ZuluSCSI Troubleshooting

Once firmware has loaded, the LED indicator will normally report disk activity.

It also reports following status conditions:

- 1 fast blink on boot: Firmware successfully loaded, and at least one image file loaded successfully
- 3 fast blinks: No images found on SD card
- 5 fast blinks: SD card not detected
- Continuous morse pattern: firmware crashed, morse code indicates crash location

If a crash occurrs, the firmware will also attempt to save information to a separate `zuluerr.txt` log file, on the root of the SD card.

If you apply power to ZuluSCSI and there's no LED activity, double-check that the 'BOOT' DIP switch is in the OFF position. If it is enabled, the built-in DFU bootloader will load from ROM, and firmware in the flash area of the microcontroller will not be executed.

## <a id="using-the-ZuluSCSI"></a> Using the ZuluSCSI



### <a id="using-quickstart"></a> Quickstart guide
If you've just received your first ZuluSCSI, and you're keen to get started as quickly as possible, here are the basic steps for getting your ZuluSCSI up and running as a single hard drive.

Remove the ZuluSCSI from its antistatic bag, and copy at least one disk image file (which can be a blank file) to a FAT32 or exFAT-formatted SD card. You can use any capacity SD card you like. For fixed hard drive images, name your image file "HDx.img" or "HDx.hda", where 'x' is a unique SCSI ID, between 0 and 7. Files named "CDx.iso" or "CDx.img" will automatically be configured by the ZuluSCSI firmware as a removable SCSI CD-ROM drive, with a standard 2048-byte sector size.  

In order for the ZuluSCSI V1.x to be used with the original, un-patched **Apple HD SC Setup** formatting utility, included with earlier Macintosh operating systems, DIP switch SW1, closest to the SD card socket, should be switched to the ON position. This switch changes the SCSI product & manufacturer IDs to values that Apple's HD SC Setup utility has whitelisted as supported. If the SW1 switch is not in the on position, HD SC Setup will not recognise the ZuluSCSI as a suitable/usable SCSI hard drive due to its [limitations](#limitations-formatting). With SW1 off, you would need to use a third-party hard drive formatting utility, such as **Hard Disk Toolkit**, **Silverlining** or **Lido**. There is also a patched version of the **Apple HD SC Setup** utility available with the Apple-imposed limitations removed.

Place at least one file in the root of the SD card, with a name such as "HD5.img", "HD5.hda", or CD5.img" Multiple SCSI IDs can be mapped to various different files by setting the filenames of different images according to the formula described here.

Power down your vintage device and connect the ZuluSCSI to the device's SCSI ribbon cable via the 50 pin connector, or in the instance of the ZuluSCSI Mini use the external 25 pin connector. In most instances, the ZuluSCSI can be powered from the SCSI bus, so the power connecter can be left disconnected. 

Power on your vintage device and start using your ZuluSCSI!

For more information about transferring files to and from the SD card, or using pre-configured SD cards, read the [transferring data](#using-transferring) section.

### <a id="using-scsi"></a> Understanding SCSI

The original SCSI standard allows a maximum of 7 devices to be connected to the host. Strictly speaking there is allowance for 8, but as the host is actually counted as one of those devices, only 7 can be used.

Each device must be assigned a unique ID ranging from 0 to 7, and multiple devices can be connected via daisy chain. SCSI termination is also required for the first and last device of the SCSI chain to prevent the reflection of electrical signals. When a single SCSI device is connected, termination is required. For two devices, only the device at the end of the chain must be terminated. 

Older SCSI devices are typically with the use of "resistor packs". For internal devices, these resistor packs are typically yellow or black, long and thin and have a single row of metal pins. There are usually two or three termination resistors, they are usually located close to the 50 pin SCSI connector and can be removed to disable termination. With ZuluSCSI, termination is enabled and disabled by a single jumper switch, labeled TERM.

If devices in the SCSI chain are not correctly configured (incorrect termination or conflicting SCSI IDs) it may result in some devices not being accesible or issues with device reliability. When using a SCSI inspector, such as SCSI Probe, it will inform you if the SCSI chain is not correctly terminated.

If you are encountering an issue when using a ZuluSCSI in conjunction with vintage devices, it may be caused by incorrect termination or conflicting SCSI IDs.

SCSI has gone through a number of improvements throughout the years. The first SCSI standard, known as SCSI-1 allows a theoretical maximum transfer rate of 5 MBps. A later version of SCSI, known as SCSI-2 improved reliability and increased the theoretical maximum transfer speed to 10MBps. Older computers, such as the Macintosh II series use SCSI-1. New computers, such as the Apple Power Macintosh Series use the faster SCSI-2 standard for their internal SCSI bus.

### <a id="using-installation"></a> Installation

SCSI devices should not be connected or disconnected while the host device is powered on, so power down your device before installation.

Given the sheer number of devices that can use the ZuluSCSI, we cannot provide instructions on opening specific host devices for internal installation. Search for relevant guides for your host device on the internet.

Connect the ZuluSCSI to the device's SCSI ribbon cable via the 50 pin connector, or in the instance of the ZuluSCSI Mini use the external 25 pin connector. In most instances, the ZuluSCSI can be powered from the SCSI bus, so the power connecter can be left disconnected.

If your device does not provide SCSI termination power (such as the Apple Macintosh IIsi) you will need to provide power to the ZuluSCSI. This can be done either with the ZuluSCSI power conector, or by powering the ZuluSCSI from the USB connector.

Make sure the ZuluSCSI is properly secured into a suitable drive mounting bay using the ZuluSCSI mounting bracket.

Once the ZuluSCSI is connected and securely mounted, and your host device is safe to use, power on your host device.

### <a id="using-general"></a> General use

Assuming you're starting with a pre-made image, in general, all you need to do is decide which SCSI ID you're going to use, and simply copy a raw image file to the target SD card, 

### <a id="using-formats"></a> Understanding filesystems

When formatting mass storage devices, such as floppy discs and hard drives, it is done using a specific file system. Different operating systems use different file systems, such as NTFS for Windows and APFS for Macintosh. Other common formats are FAT, exFAT, HFS and HFS+.

The ZuluSCSI allows the use of modern SD storage media in place of a traditional mechanical SCSI drive. When you install a ZuluSCSI in a vintage computer, the computer does not know that it's operating with a modern, solid state drive. When formatting an SD card using a vintage computer, the card will be formatted _using the vintage file system._ In doing so, the SD card may no longer be accessible in modern computers, if the file system is no longer supported.

For example, vintage Macintosh computers used HFS or Hierarchical File System for mass storage devices. This file system was used from 1985 until it was replaced by HFS+ (or HFS Extended) in 1998, with the introduction of Mac OS 8.1. If you use a ZuluSCSI on a vintage Mac and format the SD card with HFS, you may not be able to access the card's contents using a modern Macintosh. For more information, see [Limitations](#limitations).

### <a id="using-advanced"></a> Advanced options
[Not yet written]
<!--
## <a id="limitations"></a> Limitations

At present, ZuluSCSI 
-->
