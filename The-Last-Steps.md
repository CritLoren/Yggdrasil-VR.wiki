![Yggdrasil VR](https://github.com/m-vlad/Yggdrasil-vr/blob/main/assets/smol-banner.png)

## Copying the `Game Folder Files`
After Wabbajack has completed its full installation we must now do some manual file copying to make sure that SKSE, DLL Plugin Loaders, 3D Audio Fixes & the included Reshade are properly setup in your Skyrim VR Install Folder:

1. Navigate to `X:\Yggdrasil VR\` (Or whatever your decided to name your install folder) then into the `Game Folder Files` subfolder (the path at the top of File Explorer should look like `X:\Yggdrasil VR\Game Folder Files`).

2. Select all the files, **right click** and select **_Copy_**. Now go over to your base Skyrim VR folder (Not the Yggdrasil folder!), if you set up a Steam Library for your fresh install like you were earlier instructed to it should be located in a folder named similarly to `X:\SteamLibrary\steamapps\common\SkyrimVR` then **right click** and **_Paste_** the files. If asked to overwrite any files choose **_YES_**.

Here is a video guide (my folders have extra things in them, just pay attention to the process, not my folder contents):

[![explorer_vW2ZZPTr0C](https://user-images.githubusercontent.com/22298459/220106471-2b812b20-5cdc-40d5-aeda-01deb277adc0.gif)](https://user-images.githubusercontent.com/22298459/220105838-316ab740-15ca-4f69-a75b-d8a692f31e0a.mp4)


## Setting up MO2
Now it’s time to open **Mod Organizer 2**. 
Navigate to `X:\Yggdrasil VR\` and open the `MO2 - Yggdrasil.exe` executable. If you see a window talking about "setting up MO2 to handle nxm links", press **_Yes_**. Your MO2 window should look similar (though not identical) to the screenshot underneath:
![Installer Preview](https://github.com/m-vlad/Yggdrasil-vr/blob/main/readme/mo2.png)

## Setting up Physical Sneaking

There are a couple of mods we need to set up in the next steps, however one of the most important ones is *Auto Sneak and Jump VR*, which does not have an in-game menu.

> If you are unable to play standing, or just prefer playing sitting down, you can just untick the box next to _**Auto Sneak and Jump VR**_ in the left panel in MO2 and skip on to the next step. You will need to adjust your height offset in the VRIK MCM menu later and adjust your difficulty, but we'll come back to that later.

1. You need to use the filter bar at the bottom of MO2, and type in "Auto Sneak". This will show the *Auto Sneak and Jump VR* mod at the top of the list. **Right click** it, then **press the last entry** - **_Information...._**
2. Once the window opens, move to the **_INI Files_** tab and select the only .ini file in the list on the left.

<img src="https://github.com/m-vlad/Yggdrasil-vr/blob/main/readme/auto-sneak-1.jpg" width="50%"><img src="https://github.com/m-vlad/Yggdrasil-vr/blob/main/readme/auto-sneak-2.jpg" width="50%">

To figure out correct values, disregard the comments in the file, get your (metric) height and substract 0.40 to get your `HeightChangeThreshold` value, and 0.15 for the `JumpThreshold`. For example if you’re 1.90m your `HeightChangeThreshold` should be 1.50 or so and `JumpThreshold` around 1.75).

Test the values in-game, and adjust accordingly after the installation is complete.

### You're almost there now, just a couple more things to do [in game and you're ready to go ‣](https://github.com/m-vlad/Yggdrasil-vr/wiki/Launching-the-Game#setting-up-a-shortcut)