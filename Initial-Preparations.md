![Yggdrasil VR](https://github.com/m-vlad/Yggdrasil-vr/blob/main/assets/smol-banner.png)

# Cleaning Up
The first step, we’re going to delete any files you may have still lingering from old installations or previous mod packs or mod lists. Cleaning your system of any Skyrim VR related files ensures that Wabbajack will run into as few problems as possible during installation. 

1. Please delete the following directories if they exist (where X is the drive you have Skyrim VR installed; copy the text for each line in the address bar of a file manager window):
- `X:\Program Files (x86)\Steam\steamapps\common\SkyrimVR`
- `X:\Program Files (x86)\Steam\steamapps\common\Skyrim VR Mods`
- `%LocalAppData%\LOOT\Skyrim VR`
- `%LocalAppData%\Skyrim VR`
- `%LocalAppData%\Mod Organizer`
- `%AppData%\Mod Organizer`

And make sure you have undeployed any Vortex installations to your Skyrim VR folder, if you've previously used Vortex for Skyrim VR.

2. Next reinstall Skyrim VR **in English** making sure **it IS NOT installed into a `Program Files` directory** but instead in a Steam Library folder (due to permission issues). [See here](https://support.steampowered.com/kb_article.php?ref=7418-YUBN-8129) for instructions on how to set-up a Steam Library folder. If you only have one storage drive and cannot normally create a second Steam Library folder use [this tool](https://github.com/LostDragonist/steam-library-setup-tool/wiki/Usage-Guide) to do so.

3. Create an empty folder on the root of the same drive you installed Skyrim VR on. Here is an example of how the path would look like: `X:/Yggdrasil VR/`. This is where you will point the Wabbajack Installer’s Installation Location. If you have the 300gb free storage for this list, you can continue as is, however if you don't have enough storage on the drive, or simply want to have the less important files stored somewhere else you may want to create a `MO2 VR Downloads` folder on another drive (can be an HDD this time around). That drive needs to have at least 130GB free storage.

# Skyrim's Own Initialisation
Before we launch Wabbajack and proceed with the install, you need to launch Skyrim VR directly from Steam at least once before moving any further. This will decrypt your newly installed game files and create the registry entries needed for Wabbajack to locate your game install. **This is a mandatory step**. It's recommended, if you haven't played Skyrim VR before, to get accustomed to the gameplay (but not the controls necessarily) before continuing on - that means playing through the base tutorial.

# Stability Fixes
## General Fixes
In order to remove as many outside causes for bugs and crashes, you **must** do the following:
- [Add the Wabbajack folder, Yggdrasil VR destination folder and Skyrim VR folders to your antivirus' exclusions](https://www.google.com/search?q=how+to+add+exclusions+to+%5Binsert+antivirus%5D+antivirus);
- If you have any Logitech Keyboard or Mouse “tray” applications running in the background of your computer, close them before launching Skyrim VR.  It has been known to cause random CTD issues with Skyrim VR;
- If you have any Sonic Suite “tray” applications running in the background of your computer, close them before launching Skyrim VR.  It has been known to cause audio issues with Skyrim VR;
- [Block any outgoing connections](https://www.wikihow.com/Block-a-Program-with-Windows-Firewall#Blocking-a-Program) from `SkyrimVR.exe` process in your Windows Firewall. This has been proven to greatly reduce CTD issues due to an odd interaction between the Skyrim VR binary and open external network connections.

## Controlled Folder Access
Open the **Windows Security** app, and under **Virus and Threat Protection** go to **Ransomware Protection** and make sure **_Controlled Folder Access_** is off, like in the image below.

![image](https://user-images.githubusercontent.com/22298459/180663687-8d2e8e5d-4b3b-4d33-819a-40e75cb56761.png)

## Virtual Memory
- You should also make sure that your memory (RAM + Pagefile) is at least **40GB**. If it's not, do the following steps:
   1. Press `Windows` + `R` on your keyboard and enter `sysdm.cpl ,3`
   2. Under the **_Performance_** section, press **_Settings_**
   3. Go to the **_Advanced_** tab at the top, and at the **_Virtual memory_** section press **_Change..._**
   4. Disable **_Automatically manage paging file size_** for all drives
   5. If you have more than one drive, try enabling it for at least one more drive as a backup (make sure it has a decent bit of free space, like 15GB). Set the size to **_System managed size_**.
Otherwise, set a custom size for the drive it's currently on and increase the maximum size to be at least 30GB.

### You're doing great so far! Let's actually [start downloading Yggdrasil VR ‣](https://github.com/m-vlad/Yggdrasil-vr/wiki/Installing-the-list#downloading-the-installer)