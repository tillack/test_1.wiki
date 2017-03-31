# How to format a SD card with the FasTrak3 manufacturing SD image
Things you will need:
* 16GB SD card
* Manufacturing SD image
* Mac computer with SD card reader

Steps:
1) Copy the manufacturing SD image to your local machine. 
For this demonstration the manufacturing SD image is:

`/Users/jonathan/Documents/Development/VisiTrak/FasTrak3/manuf-210317b.rawgz`

2) With the SD card inserted, run the following command to determine the path of the SD card:
    
`diskutil list`

For this example, the output is:

    ...(info on other disks)...
    /dev/disk2 (internal, physical):
    #:                       TYPE NAME                    SIZE       IDENTIFIER
    0:     FDisk_partition_scheme                        *16.0 GB    disk2
    1:             Windows_FAT_16 boot                    67.1 MB    disk2s1
    2:                      Linux                         15.9 GB    disk2s2

So I need to use the path `/dev/disk2`

3) All partitions on the SD card need to be unmounted before we can write the image. To unmount the SD card partitions use the following command:

`diskutil unmountDisk /dev/disk2`

You should get a confirmation message that the partitions were successfully unmounted:

`Unmount of all volumes on disk2 was successful`

4) Copy the manufacturing SD image to the SD card. For this example, the command is:

`sudo dd if=/dev/disk2 | gzip -c | dd of=/Users/jonathan/Documents/Development/VisiTrak/FasTrak3/manuf-210317b.rawgz`

Note that the path to the SD card (`/dev/disk2` in this example) and the path to the manufacturing SD image (`/Users/jonathan/Documents/Development/VisiTrak/FasTrak3/manuf-210317b.rawgz` in this example) must be edited for your setup.

Copying the manufacturing SD image to the SD card will take a long time to complete ( > 1 hour). 

The command is finished when the command prompt re-appears.