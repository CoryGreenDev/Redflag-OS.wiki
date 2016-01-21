# ~The Most Common Issue~ 

Is when you're installing you do not copy the kernel to the right drive!

kernel.bin copy a:\kernel.bin

You don't change a:\ to the right **drive letter!**

So, say I have a CD-Controller and that's my A: Drive for some reason.

When I copy the kernel to the A drive it just writes it to the disk.

**The OS can only be ran on a Floppy** as the boot-loader is configured to install it to the first BootSector.

To fix this issue just change it to one of these!

kernel.bin copy f:\kernel.bin

kernel.bin copy d:\kernel.bin

kernel.bin copy e:\kernel.bin

ETC.

## Still Getting error's, crashes, bugs?

Send me an email @ corygreen5858@gmail.com


