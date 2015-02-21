## Master Controller

A master "brain" supervises a number of culture-chamber "slave" microcontrollers.

(Note: the master controller configuration is under development and this page may become stale often.)

We are using the Raspberry Pi 2 Model B ([released early in 2015](http://www.raspberrypi.org/raspberry-pi-2-on-sale/)) as this master controller. This low-cost single-board computer runs Ubuntu 14.10 and [ROS](http://www.ros.org). It communicates with the slaves (using a virtual serial port protocol) over USB.

![](http://www.raspberrypi.org/wp-content/uploads/2015/01/Pi2ModB1GB_-comp-500x283.jpeg)

## Raspberry Pi Initial Setup

### Create OS Image on Micro SD Card

See also [this](http://www.raspberrypi.org/forums/viewtopic.php?f=56&t=98997&sid=c9d9428d6a9bf0077ab6f508357733ac)

1. Download the Ubuntu 14.10 (uneric) version compiled for RPi2 from [torrent](http://vps.dryft.net/raspuntu-tjc-2015-02-16.zip.torrent) or [zipfile mirror](http://lucario.info/archive/raspuntu-tjc-2015-02-16.zip).

1. Transfer to a micro SD card, minimum 4GB. (Instructions mostly from [eLinux.org](http://elinux.org/RPi_Easy_SD_Card_Setup#Flashing_the_SD_Card_using_Linux_.28including_on_a_Raspberry_Pi.21.29))
 1. Extract the OS image from the zip file, with
`unzip `

 Run '''df -h''' to see what devices are currently mounted

 If your computer has a slot for SD cards, insert the card. If not, insert the card into an SD card reader, then connect the reader to your computer.
 Run '''df -h''' again. The device that wasn't there last time is your SD card. The left column gives the device name of your SD card. It will be listed as something like "/dev/mmcblk0p1" or "/dev/sdd1". The last part ("p1" or "1" respectively) is the partition number, but you want to write to the whole SD card, not just one partition, so you need to remove that part from the name (getting for example "/dev/mmcblk0" or "/dev/sdd") as the device for the whole SD card. Note that the SD card can show up more than once in the output of df: in fact it will if you have previously written a Raspberry Pi image to this SD card, because the Raspberry Pi SD images have more than one partition. 
# Now that you've noted what the device name is, you need to unmount it so that files can't be read or written to the SD card while you are copying over the SD image. So run the command below, replacing "/dev/sdd1" with whatever your SD card's device name is (including the partition number)
#* '''umount /dev/sdd1'''
#* If your SD card shows up more than once in the output of df due to having multiple partitions on the SD card, you should unmount all of these partitions.
# In the terminal write the image to the card with this command, making sure you replace the input file '''if=''' argument with the path to your .img file, and the "/dev/sdd" in the output file '''of=''' argument with the right device name ('''this is very important:''' you '''will''' lose all data on the hard drive on your computer if you get the wrong device name). Make sure the device name is the name of the whole SD card as described above, not just a partition of it (for example, sdd, not sdds1 or sddp1, or mmcblk0 not mmcblk0p1)
#* '''dd bs=4M if=~/2012-12-16-wheezy-raspbian.img of=/dev/sdd'''
#** Please note that block size set to 4M will work most of the time, if not, please try 1M, although 1M will take considerably longer.
#* Note that if you are not logged in as root you will need to prefix this with '''sudo '''
#* The dd command does not give any information of its progress and so may appear to have frozen. It could take more than five minutes to finish writing to the card. If your card reader has an LED it may blink during the write process. To see the progress of the copy operation you can run '''pkill -USR1 -n -x dd''' in another terminal (prefixed with '''sudo''' if you are not logged in as root). The progress will be displayed (perhaps not immediately, due to buffering) in the original window, not the window with the '''pkill''' command.
# Instead of dd you can use dcfldd; it will give a progress report about how much has been written.
# Another option to monitor progress is to use Pipe Viewer (pv). Pipe '''dd''' input part through '''pv''' to the output part of '''dd''':
#*<pre>dd bs=4M if=2014-09-09-wheezy-raspbian.img | pv | dd of=/dev/mmcblk0</pre>
#*<pre>2,02GB 0:06:34 [10,4MB/s] [       <=>                              ]</pre>
# You can check what's written to the SD card by dd-ing from the card back to your harddisk to another image, and then running diff (or md5sum) on those two images. There should be no difference.
# As root run the command '''sync''' or if a normal user run '''sudo sync''' (this will ensure the write cache is flushed and that it is safe to unmount your SD card)
# Remove SD card from card reader, insert it in the Raspberry Pi, and have fun



See also [this](http://wiki.ros.org/indigo/Installation/UbuntuARM)