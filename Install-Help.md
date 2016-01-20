# **Welcome to the Redflag-OS Install wikipedia.**


Thank you for checking the OS.

## Install Help
I would use a Virtual Machine as this is very basic.
But do what you want.

Step 1)  Get a  3.5 Inch Floppy Disk and install NASM. Link:  [http://www.nasm.us/](http://www.nasm.us/)

Step 1.5)  If you are running a VM download a floppy disk image of windows 95 and then just format it.
Download that [Here](http://www.allbootdisks.com/downloads/Disks/Windows_95_Boot_Disk_Download48/Diskette%20Images/Windows95a.img).

Step 2)  Download this Project as a .zip and extract it to the NASM directory. (C:\Users\[USERNAME]\AppData\Local\nasm)

Step 3) Run nasmpath.bat

Step 4) Type out these commands in order.

----------------------------------------
Part 1 Commands:
----------------------------------------

debug

n boot.bin

l 0

w 0 0 0 1

quit

Part 2 Commands:
----------------------------------------

kernel.bin copy a:\kernel.bin

Step 5)

----------------------------------------

Reboot and enjoy!