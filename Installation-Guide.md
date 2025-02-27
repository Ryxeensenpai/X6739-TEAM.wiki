**Follow the instructions carefully!!!**

**TWRP Methods in the bottom!**


**Step 1 :**
- First you must be on **XOS 14 Firmware with 722 version or above**
- Secondly you must already unlock your bootloader, (optional: disable vbmeta)
- After that you must have ADB Fastboot Platform Tools in your Pc/Laptop or bugjaeger on Second phones if you don't have Pc/Laptop
- Download all packages (Rom, Vendor_boot, boot, etc)

**Step 2 :**
- Reboot your device to bootloader
- Flash boot and vendor_boot in both slot using fastboot command

```
fastboot flash boot --slot=all /path/to/your/boot.img
```


```
fastboot flash vendor_boot --slot=all /path/to/your/vendor_boot.img
```


- After that reboot to recovery using command:

```
fastboot reboot recovery
```


- After you're in recovery, go to Wipe Data/Cache menu and select Format data/Factory reset

- Next, select Install Update/Apply Update

- Select between ADB or Sd Card.

**For ADB installation**

- You must download all the packages into laptop/pc/second phones if you use bugjaeger

- After select ADB option, in the ADB Fastboot Platform Tools (cmd), write command:

```
adb sideload /path/to/your/Rom.zip
```


*For Bugjaeger users can directly choose ADB Sideloading and select the rom.zip

- Wait until Installation process finish

*If you encounter any pop ups, just select Yes.

- After installation process done, you will see other pop up says whether you want to install new packages by reboot to recovery now or No. 

*If you want to install additional packages like GAPPS (especially for Vanilla Roms) or Custom kernel, select Yes. and if you want to choose reboot system select No and continue select Reboot System.

- Enjoy Your Custom Rom!

**NEW METHODS USING TWRP**
Since we boot twrp and test flash custom which is working perfectly fine. We Introduce you a new methods for **Flashing Custom Rom** 

# First you must have TWRP Installed on your device in both slots (A & B)

# Reboot to TWRP (Recovery)

# Click icon trash cane (Wipe Options) and select Format data and do formatting your data

# Next is going back to the menu and select Install menu, choose Storage which you use to store the Custom Rom (SD Card very recommended)

# Select your new custom Rom and do installing. (Don't choose anything just directly start your installation progress

# Wait until finish, and if it finish, reboot to recovery again and do your installation additional packages, maybe Gapps if you flash vanilla rom or flash custom kernel

# After all of that completed, now you save to reboot your device to system 