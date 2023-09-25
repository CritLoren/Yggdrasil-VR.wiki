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

3. Create an empty folder on the root of an SSD with enough space (170 GB at least if you're having the downloads separately, 300 GB otherwise). Here is an example of how the path would look like: `X:/Yggdrasil VR/`. This is where you will point the Wabbajack Installer's Installation Location.
> If you have the 300gb free storage for this list, you can continue as is, however if you don't have enough storage on the drive, or simply want to have the less important files stored somewhere else you may want to create a `MO2 VR Downloads` folder on another drive (can be an HDD this time around).

# Skyrim's Own Initialisation
Before we launch Wabbajack and proceed with the install, you need to launch Skyrim VR directly from Steam at least once before moving any further. This will decrypt your newly installed game files and create the registry entries needed for Wabbajack to locate your game install. **This is a mandatory step**. It's recommended, if you haven't played Skyrim VR before, to get accustomed to the gameplay (but not the controls necessarily) before continuing on - that means playing through the base tutorial.

### You're doing great so far! Let's actually [start downloading Yggdrasil VR ‣](https://github.com/m-vlad/Yggdrasil-vr/wiki/Installing-the-list#downloading-the-installer)