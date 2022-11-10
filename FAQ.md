![Yggdrasil VR](https://github.com/m-vlad/Yggdrasil-vr/blob/main/assets/smol-banner.png)

### Q.1) I’m getting a constant “Waiting” message and my HMD view keeps freezing up. Is my PC too slow?
Unfortunately, this is a read/write issue, meaning something in your PC has troubles catching up. It’s usually an issue when the game is installed on a HDD as those are too slow for a modded Skyrim setup.

### Q.2) I have a black screen when I launch the game. I can see the game on my desktop but not in my hmd, why is that?
This is an issue with Steam. Disable theatre mode for Skyrim VR in the SteamVR settings.

### Q.3) I’m trying to load into my game but it’s just stuck in the main menu with the flame particles?
This is an issue with Skyrim not showing the window. What should actually be happening is a pop-up shows up that tells you some mods are missing and ask you if you want to proceed anyway or not at all. For some reason the window does not show up, however it is still waiting for your input. If this happened without you updating the list, then you must’ve disabled something by mistake. Check your MO2. Otherwise just press `Trigger` once.

### Q.4) I'm trying to pray but it says I need to sheathe my weapons? My hands are already empty.
There is a difference between having your weapons holstered and having empty hands, at least when it comes to Skyrim. You'll need to hold press the left `A` button (or `X` for Oculus) outside of menus, otherwise the game things you're still in fighting mode, just with your hands.

### Q.5) I have a weird grey effect on the edges of my screens, how do I get rid of it?
It sounds like you're using an AMD or Nvidia GPU older than 16XX, in which case you want to open the `openvr_mod.cfg` file in your Skyrim VR game folder, and under Foveated Rendering you want to set `"enabled"` to false.

![image](https://user-images.githubusercontent.com/22298459/180659543-bae08697-7f71-440a-a4eb-a4bd2dc852ed.png)

### Q.6) The shadows of things seem to be offset somehow and my hands have theirs way outside my hands? How do I fix this?
Make sure **Dynamic Resolution** is off in the **Settings** > **VR Performance Settings** menu. If that doesn't fix things, you can go to your PC while the game is running, press the Home key with the Skyrim window in focus, and in the newly opened Reshade UI from the top drop down menu switch to VR Vision and press apply. You lose the ambient occlusion, but since it wasn't working correctly in the first place there's not much of a loss.

### Q.7) I want to be able to see my character, so I can see how I look.
What you want is the **VRIK Selfie mode**, You can turn the feature on in the VRIK MCM under the name *Selfie Mode* in one of the last categories. After you enable it, just lift your right palm up to toggle the feature on or off.

### Q.8) I was in a store and wanted to buy some stuff on display, but the merchant thought I was stealing?
To purchase things interact directly with the item via Grip/A. Using HIGGS to loot (over the shoulder) or use/eat them (putting them in your mouth) will count as a crime.

### Q.9) I'm having poor performance, how can I increase it?
If you're playing from an HDD, I am sorry to say that there's not much to do. Skyrim VR is just very demanding when it comes to drive read/writes and no matter how much optimization I do, it'll still stutter. If you can't afford an SSD and would still like to play, look at the low performance tips down below:

1. Lower the Super Sampling, especially if you're using a Quest 2. **Do not use the in-game slider**, instead use the relevant steps below:

1a. If you're using Virtual Desktop, then you need to go into Steam VR's settings, go to Video, click "Per-Application" settings, chose Skyrim VR then make sure that the SS is set to about 1400x1400 to 1500x1500 (doesn't have to be exact, just shoot for that), that will fix the rendering issues.

1b. If you're using Oculus Air set the resolution in the Oculus Debug tool to 0.8 or 0.9 and ALSO get Open Composite, this will GREATLY improve game performance AND as a result perceived clarity. It is however not compatible with MageVR (not included in the list), VR FPS Stabilizer (also not included in the list) and Virtual Desktop (use with Oculus Air Link instead).

2. If you have an NVIDIA GPU, update to version 471 of the driver.

3. Lower the fade sliders (**Settings** > **Display** or **Settings** > **VR Performance**) to minimum and see if that improves performance on your side.

As a last resort, you can disable the Asset Merges (**X.X - Asset Merge - XXXXX**) at the end of the left panel in MO2, under the `Compiled Assets` category. This will improve performance if your issue is VRAM related, at the cost of losing most texture replacers and potentially causing some objects to show up as purple since they have no texture anymore.

### Q.10) OK, I got how to increase performance, but what if I want to decrease it? I’ve got a good GPU, I wanna push it more!!
Go into the INI Configurator (launch from MO2) and look for `iMinGrassSize`, set that to 20, and close the configurator. Now add an ENB (I recommend Cabbage, but you'll have to lower the brightness in-game) and increase the fade sliders under **Settings** > **VR Performance** as high as you can, and you're set! If you still have too high a framerate, consider increasing Super Sampling.

### Q.11) How do I sell my stuff? / I can't filter items in my inventory?
Toggle trade direction
In the barter menu or the gift menu, keep hitting "left" until you've reached the first item on the category list (titled "All"). Hit "left" again and the trade direction should toggle.

Sorting items
This applies to any screen where you can see an inventory list. With the first item in the list selected (or nothing selected), hit "up" once to move the sorted column to the next one. Hit "up" twice in quick succession to change the sort direction.

For trackpad users, trying using "slow swipe" and "fast swipe" to differentiate between these two actions. The number of controller vibrations indicates how many "up" events the game has registered.

Fast scrolling
If you have a lot of items to scroll through, try moving one of your sticks to the full extent in the direction you want to scroll, then move your other stick in the same direction slowly until you find a sweet spot where the scrolling speeds up drastically. It may take a few tries to get it right.

### Q.12) I'm confused about the controls/How do I X?
![Narsil Bindings for VR](https://staticdelivery.nexusmods.com/mods/1704/images/61282/61282-1641330388-611918414.png)

If the controls are somehow too confusing or get in the way, you can disable Narsil Bindings in the optional mods section in MO2 and that'll default to the VRIK bindings.

### Q.13) I’m getting lost too often without the vanilla map/I don’t like Navigate VR.
If you're finding it hard to find your destination, get the clairvoyance spell. If you feel like this is not for you, scroll to the **Optional Mods** category in MO2 and enable *Re-enable Vanilla Map*. If you want to keep using the maps but need to use the full map for any reason (Northpoint for example doesn't have a map to buy) there is however a gesture done by hold pressing the stick on your left hand, then moving your hand in a down and back up motion fast (you’ll feel a vibration). This opens the vanilla world map.

### Q.14) I’m clipping through walls out of a sudden/I'm stuck and I want a way to get out!
You might’ve accidentally triggered the `TCL` gesture (used for debugging and “creative gameplay”). Hold press the `stick` on your right controller and in one motion push it forward and then back, then release the stick to toggle the command on or off.

### Q.15) I can’t enter locked places, including my own house that I have a key for! It only prompts me to wait or knock.
This is sadly a byproduct of Simpler Knock, a mod that lets you knock at people’s doors and potentially  get invited inside outside of the NPC’s regular hours. If you know you own the place or simply want to break in, sneak first and that should give you the vanilla behaviour.

### Q.16) I’m not getting any experience even though I’ve fought tens of enemies!
Check first that you’re not tired (`Spell` menu > `Status` (last tab)). If that’s not the case, something might be blocking the Uncapper plugin from working correctly. [Open an issue](https://github.com/m-vlad/Yggdrasil-VR/issues/new?assignees=&labels=&template=bug_report.md&title=) and post your SKSE & Uncapper logs from My documents\My Games\Skyrim VR folder on the #narsil-support channel on the Wabbajack discord server.

### Q.17) I don’t want the survival mechanics/I play as undead, where do I disable them?
Check in the SunHelm MCM.

### Q.18) I’m fine with it triggering sometimes by accidents, how do I activate spell/weapon/shout commands back?
You'll need to download Dragonborn Unlimited for that.

### Q.19) I can’t sneak? I’m pressing the button and it flashes for a second but nothing happens.
*Auto Sneak and Jump* is managing your sneaking, and due to how it works, it will continuously check your current hmd position to know whether you’re physically sneaking or not. Sadly there isn’t a way to have both physical sneaking and button sneaking with the current way of doing things, so you’re going to have to disable auto sneak and jump if you want to use the button method.

### Q.20) I see Dragonborn Speaks Naturally is installed and enabled but I can't shout via my voice or change equipment. Why’s that?
By default, I have configured it to only manage dialogue. This choice was made because the voice commands for the other features are a bit wonky and can trigger accidentally (you can have your journal opening randomly, or the map, or you’ll have the Flames spell equipped randomly). Reinstall DSN if you want to bring that back.

### Q.21) Is it safe to add X?
No idea, but considering how complex this modlist is I won't be offering support for adding/removing mods nor will I offer support if you encounter any problems after, unless you can replicate them on a fresh Yggdrasil VR install. If you're fine with that, you might want to look into [Lively's Learn to Mod wiki](https://github.com/LivelyDismay/Learn-To-Mod/wiki). You'll want to disable all mods from the bottom to the Synthesis patch, Synthesis patch included, add your mod somewhere there, do conflict checking in xEdit and make a separate patch that you'll load right after, then run Synthesis and reenable the rest of the mods after. Don't ask me for more info on this.

### Q.22) I don't want to, or am physically unable to crouch, how do I make it go back to vanilla?
Disable "Auto Sneak and Jump VR" from under `Optional Mods` in MO2, then in-game go into the VRIK MCM, set the crouch height offset to -20, and adjust from there if your character's body clips weirdly into the camera when they're crouching.