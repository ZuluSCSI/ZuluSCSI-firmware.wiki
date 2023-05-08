The ZuluSCSI initiator mode is specific to the RP2040-based full-size and Compact Homebrew ZuluSCSI boards, and enables RP2040-based ZuluSCSI boards to initiate SCSI transfers from SCSI devices such as hard drives, CD-ROM drives, Magneto Optical drives, Zip/Jaz/Orb drives, and other removable drives. In order to enable initiator mode, the DIP switch labeled INITIATOR must be switched to the ON position. The current implementation allows you to image the contents of any hard drive it finds on the bus, to a file on an SD card. 

As of firmware version 2023.5.4, the initiator mode support is considered production quality. Always make sure the SD card you're using has enough free capacity to fit the capacity of the hard drive you're dumping. If the drive you're dumping is larger than 4GB, you _must_ use an exFAT-formatted SD card, as FAT32's maximum file size is 4GB.

Here's example output from zululog.txt, after a successful HDD read/dump:
```
[10ms] DIP switch settings: debug log 0, termination 1
[10ms] SCSI termination is enabled
[12ms] SCSI initiator mode selected by DIP switch, expecting SCSI disks on the bus
[31ms] SD card detected, FAT32 volume size: 7572 MB
[32ms] SD MID: 0x03, OID: 0x53 0x44
[32ms] SD Name: SA08G
[32ms] SD Date: 4/2016
[33ms] SD Serial: 0x94C8FDB8
[785ms] Initialization complete!
[785ms] Platform: ZuluSCSI RP2040
[785ms] FW Version: 1.0.9-devel Sep 30 2022 13:52:19
[3073ms] SCSI id 1 capacity 2503872 sectors x 512 bytes
[3076ms] Starting to copy drive data to HD10_imaged.hda
[4555ms] SCSI read succeeded, sectors done: 512 / 2503872 speed 2978 kB/s
[4629ms] SCSI read succeeded, sectors done: 1024 / 2503872 speed 3591 kB/s
[4697ms] SCSI read succeeded, sectors done: 1536 / 2503872 speed 3912 kB/s
[4776ms] SCSI read succeeded, sectors done: 2048 / 2503872 speed 3360 kB/s
[4852ms] SCSI read succeeded, sectors done: 2560 / 2503872 speed 3495 kB/s
[4925ms] SCSI read succeeded, sectors done: 3072 / 2503872 speed 3591 kB/s
[4993ms] SCSI read succeeded, sectors done: 3584 / 2503872 speed 3855 kB/s
[5062ms] SCSI read succeeded, sectors done: 4096 / 2503872 speed 3855 kB/s
[5138ms] SCSI read succeeded, sectors done: 4608 / 2503872 speed 3495 kB/s
[5214ms] SCSI read succeeded, sectors done: 5120 / 2503872 speed 3449 kB/s
[5286ms] SCSI read succeeded, sectors done: 5632 / 2503872 speed 3692 kB/s
[5355ms] SCSI read succeeded, sectors done: 6144 / 2503872 speed 3855 kB/s
[5425ms] SCSI read succeeded, sectors done: 6656 / 2503872 speed 3799 kB/s
[5498ms] SCSI read succeeded, sectors done: 7168 / 2503872 speed 3591 kB/s
[5581ms] SCSI read succeeded, sectors done: 7680 / 2503872 speed 3799 kB/s
[5661ms] SCSI read succeeded, sectors done: 8192 / 2503872 speed 3318 kB/s
-- snip --
[356925ms] SCSI read succeeded, sectors done: 2491392 / 2503872 speed 3013 kB/s
[357009ms] SCSI read succeeded, sectors done: 2491904 / 2503872 speed 3158 kB/s
[357083ms] SCSI read succeeded, sectors done: 2492416 / 2503872 speed 3855 kB/s
[357165ms] SCSI read succeeded, sectors done: 2492928 / 2503872 speed 3236 kB/s
[357251ms] SCSI read succeeded, sectors done: 2493440 / 2503872 speed 3084 kB/s
[357322ms] SCSI read succeeded, sectors done: 2493952 / 2503872 speed 3744 kB/s
[357406ms] SCSI read succeeded, sectors done: 2494464 / 2503872 speed 3158 kB/s
[357478ms] SCSI read succeeded, sectors done: 2494976 / 2503872 speed 3692 kB/s
[357563ms] SCSI read succeeded, sectors done: 2495488 / 2503872 speed 3120 kB/s
[357650ms] SCSI read succeeded, sectors done: 2496000 / 2503872 speed 3013 kB/s
[357735ms] SCSI read succeeded, sectors done: 2496512 / 2503872 speed 3120 kB/s
[357807ms] SCSI read succeeded, sectors done: 2497024 / 2503872 speed 3640 kB/s
[357907ms] SCSI read succeeded, sectors done: 2497536 / 2503872 speed 2621 kB/s
[357991ms] SCSI read succeeded, sectors done: 2498048 / 2503872 speed 3158 kB/s
[358062ms] SCSI read succeeded, sectors done: 2498560 / 2503872 speed 3744 kB/s
[358136ms] SCSI read succeeded, sectors done: 2499072 / 2503872 speed 3855 kB/s
[358217ms] SCSI read succeeded, sectors done: 2499584 / 2503872 speed 3276 kB/s
[358305ms] SCSI read succeeded, sectors done: 2500096 / 2503872 speed 3013 kB/s
[358376ms] SCSI read succeeded, sectors done: 2500608 / 2503872 speed 3744 kB/s
[358460ms] SCSI read succeeded, sectors done: 2501120 / 2503872 speed 3158 kB/s
[358532ms] SCSI read succeeded, sectors done: 2501632 / 2503872 speed 3692 kB/s
[358616ms] SCSI read succeeded, sectors done: 2502144 / 2503872 speed 3158 kB/s
[358689ms] SCSI read succeeded, sectors done: 2502656 / 2503872 speed 3640 kB/s
[358773ms] SCSI read succeeded, sectors done: 2503168 / 2503872 speed 3158 kB/s
[358852ms] SCSI read succeeded, sectors done: 2503680 / 2503872 speed 3360 kB/s
[358887ms] SCSI read succeeded, sectors done: 2503872 / 2503872 speed 2891 kB/s
[358888ms] Finished imaging drive with id 1
```