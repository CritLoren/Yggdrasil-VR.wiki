![Yggdrasil VR](https://github.com/m-vlad/Yggdrasil-vr/blob/main/assets/smol-banner.png)

## Copying the `Game Folder Files`
After Wabbajack has completed its full installation you must now do some manual file copying to make sure that SKSE, DLL Plugin Loaders, 3D Audio Fixes & the included Reshade are properly setup in your Skyrim VR Install Folder:

1. Navigate to `X:\Yggdrasil VR\` (Or whatever your decided to name your install folder) then into the `Game Folder Files` subfolder (the path at the top of File Explorer should look like `X:\Yggdrasil VR\Game Folder Files`). You should see a folder similar to the left screenshot below (though not identical).

2. Press **Ctrl + A** to select all the files, **right click** and select `Copy`. Now go over to your base Skyrim VR folder (Not the Yggdrasil folder!), if you set up a Steam Library for your fresh install like you were earlier instructed to it should be located in a folder named similarly to `X:\SteamLibrary\steamapps\common\SkyrimVR` then **right click** and `Paste` the files. If asked to overwrite any files choose `YES`. Once all the files have been copied over, your Skyrim VR directory should look similar to the right screenshot below:

<img src="https://github.com/m-vlad/Yggdrasil-vr/blob/main/readme/gff-1.jpg" width="50%"><img src="https://github.com/m-vlad/Yggdrasil-vr/blob/main/readme/gff-2.jpg" width="50%">

## Setting up MO2
Now it’s time to open Mod Organizer 2. 
Navigate to `X:\Yggdrasil VR\` and open the `MO2 - Yggdrasil.exe` executable. If you see a window talking about "setting up MO2 to handle nxm links", press `Yes`. Your MO2 window should look similar (though not identical) to the screenshot underneath:
![Installer Preview](https://github.com/m-vlad/Yggdrasil-vr/blob/main/readme/mo2.png)

Next **click** the Wrench and Screwdriver icon on the top toolbar of Mod Organizer in order to open the `Settings` window. Once the window opens, switch to the `Nexus` tab (visible at the top of the window), then **click** the `Connect to Nexus` button under `Nexus Connection`.

Shortly after clicking, a window will open in your internet browser asking if you’d like to "authorize Mod Organizer 2 to use your Nexus Mods account". **Click** `Authorize`. It will then show that it has successfully logged into MO2 and instead of "Connect to Nexus" MO2 will now say "Connected". **Click** `OK`, MO2 will now restart again just like before, if it asks you to choose an Instance choose `Portable`.

## Setting up Physical Sneaking

There are a couple of mods we need to set up in the next steps, however one of the most important ones is *Auto Sneak and Jump VR*, which does not have an in-game menu:

1. If you're fine with using the mod however, you need to use the filter bar at the bottom of MO2, and type in "Auto Sneak". This will show the *Auto Sneak and Jump VR* mod at the top of the list. **Right click** it, then **press the last entry** - `Information....`
2. Once the window opens, move to the `INI Files` tab and select the only .ini file in the list on the left.

<img src="https://github.com/m-vlad/Yggdrasil-vr/blob/main/readme/auto-sneak-1.jpg" width="50%"><img src="https://github.com/m-vlad/Yggdrasil-vr/blob/main/readme/auto-sneak-2.jpg" width="50%">

To figure out correct values, disregard the comments in the file, get your (metric) height and substract 0.45 to get your `HeightChangeThreshold` value, and 0.15 for the `JumpThreshold`. For example if you’re 1.90m your `HeightChangeThreshold` should be 1.45 and `JumpThreshold` 1.75).

Test the values in-game, and adjust accordingly after the installation is complete.

***If you are unable to play standing, or just prefer playing sitting down, you can just untick the box next to Auto Sneak and Jump VR in the left panel in MO2 (you should also lower the in-game difficulty later on when we open Skyrim, as the gameplay difficulty Yggdrasil comes with assumes being able to i-frame dodge), however you'll have to find other ways to avoid damage from enemies (some dodge windows will still be given by *Physical Dodge VR*).***

### You're almost there now, just a couple more things to do [in game and you're ready to go ‣](https://github.com/m-vlad/Yggdrasil-vr/wiki/Launching-the-Game#setting-up-a-shortcut)