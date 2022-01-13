![Narsil VR](https://github.com/m-vlad/narsil-vr/blob/main/assets/1.5.2%20-%20Steam%20Banner.png)

# Cleaning Up
The first step, we’re going to delete any files you may have still lingering from old installations or previous mod packs or mod lists. Cleaning your system of any Skyrim VR related files ensures that Wabbajack will run into as few problems as possible during installation. 

1. Please delete the following directories if they exist (where X is the drive you have Skyrim VR installed; copy the text for each line in the address bar of a file manager window):
- `X:\Program Files (x86)\Steam\steamapps\common\SkyrimVR`
- `X:\Program Files (x86)\Steam\steamapps\common\Skyrim VR Mods`
- `%LocalAppData%\LOOT\Skyrim VR`
- `%LocalAppData%\Skyrim VR`
- `%LocalAppData%\Mod Organizer`
- `%AppData%\Mod Organizer`
And make sure you cleanly remove Vortex and any deployed mods as well, if you've previously used Vortex for Skyrim VR.

2. Next reinstall Skyrim VR **in English** making sure **it IS NOT installed into a Program Files directory** but instead in a Steam Library folder (due to permission issues). [See here](https://support.steampowered.com/kb_article.php?ref=7418-YUBN-8129) for instructions on how to set-up a Steam Library folder. If you only have One storage drive and cannot normally create a second Steam Library folder use [this tool](https://github.com/LostDragonist/steam-library-setup-tool/wiki/Usage-Guide) to do so.

3. Create an empty folder on the root of the same drive you installed Skyrim VR on. Here is an example of how the path would look like: `X:/Narsil VR/`
This is where you will point the Wabbajack Installer’s Installation Location.

If you don't have enough storage on the drive to have both the install and the downloads, or simply want to have the files stored somewhere else you may want to create a MO2 VR Downloads folder on another drive (like a storage HDD; the downloads drive's speed does not matter past the installation). That drive needs to have at least as much free space as mentioned at the top of this page.

# Skyrim's Own Initialisation
Before we launch Wabbajack and proceed with the install, you need to launch Skyrim VR directly from Steam at least once before moving any further. This will decrypt your newly installed game files and create the registry entries needed for Wabbajack to locate your game install. **This is a mandatory step**. It's recommended, if you haven't played Skyrim VR before, to get accustomed to the gameplay (but not the controls necessarily) of this title.