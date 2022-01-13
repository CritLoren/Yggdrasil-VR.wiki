![Narsil VR](https://github.com/m-vlad/narsil-vr/blob/main/assets/1.5.2%20-%20Steam%20Banner.png)

## General Fixes
In order to remove as many outside causes for bugs and crashes, you must do the following:
- If you have any Logitech Keyboard or Mouse “tray” applications running in the background of your computer, close them before launching Skyrim VR.  It has been known to cause random CTD issues with Skyrim VR;
- If you have any Sonic Suite “tray” applications running in the background of your computer, close them before launching Skyrim VR.  It has been known to cause audio issues with Skyrim VR;
- [Add the Wabbajack folder, MO2 and Skyrim VR folders to your antivirus' exclusions](https://www.google.com/search?q=how+to+add+exclusions+to+%5Binsert+antivirus%5D+antivirus).
- [Block any outgoing connections](https://www.wikihow.com/Block-a-Program-with-Windows-Firewall#Blocking-a-Program) from `SkyrimVR.exe` process in your Windows Firewall. This has been proven to greatly reduce CTD issues due to an odd interaction between the Skyrim VR binary and open external network connections.

## Virtual Memory
- You should also make sure that your memory (RAM + Pagefile) is at least **30GB**. If it's not, do the following steps:
   1. Press Windows + R on your keyboard and enter `sysdm.cpl ,3`
   2. Under the `Performance` section, press `Settings`
   3. Go to the `Advanced` tab at the top, and at the `Virtual memory` section press `Change...`
   4. Disable `Automatically manage paging file size` for all drives
   5. If you have more than one drive, try enabling it for at least one more drive as a backup (make sure it has a decent bit of free space, like 15GB). Set the size to `System managed size`.
Otherwise, set a custom size for the drive it's currently on and increase the maximum size to be at least 20GB.