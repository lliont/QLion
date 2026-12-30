# QLion
Resources for the QLion Gold card for Sinclair QL

The QXL.WIN file from WIN_image.zip in the Win_image directory must be written to a fresly FAT32 formatted HC SD card ( 4GB to 32GB partition ).

You'll find a Users Guide in the doc directory

The latest and recommended firmware is 3.4 that is a lot faster, supports 90 sprites, 16K sample buffer and video base offset. There is also a 3.4 fail safe version that is a bit slower but has all the latest features and POKE 8388627,2 gives it boost.  
The latest ROM file for the flash is the one that contains patched JS QDOS for 4MB and patched Minerva for microdrive/NET without the screen flickering. 

By default the digital sample buffer is 8K for compatibility with existing software, to enable a 16K buffer and make the card more Next KS2/KS3 compatible do a POKE 8388665,1 before executing a Spectrum Next program that uses digital samples. 

A FAT driver that gives access to the SD card is included in the bin folder. It creates a sda1_ disk device. It loads with lrespr fat_drv_bin. This also adds a Fixexe command that easily adds or changes dataspace value to a executable to fix it if it has lost it.

I made a Norton commander-like file manager that is very simple with no pointer environment requirement and is also available in the bin folder, do a EX qlnc. This utility should work on a standard QL also. If you copy it using the fat driver it doesn't need anything else, if you copy it with another tool it may need to fix it's dataspace so you can use the Fixexe command explained above, enter fixexe win1_qlnc,1000

 
 
![QLion Gold](https://github.com/user-attachments/assets/068718e4-98b5-4f7b-a557-45dae55bf14b)


If you want to update the firmware be careful of the cheap USB Blaster clones that work only for windows 7.
The USB blaster should be based on the FTDI's FT245+ IC to work well with the Quartus drivers.

