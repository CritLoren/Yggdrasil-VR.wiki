![Yggdrasil VR](https://github.com/m-vlad/Yggdrasil-vr/blob/main/assets/smol-banner.png)
## FAQ
### Q.1) I’m getting a constant “Waiting” message and my HMD view keeps freezing up. Is my PC too slow?
Unfortunately, this is a read/write issue, meaning something in your PC has troubles catching up. It’s usually an issue when the game is installed on a HDD as those are too slow for a modded Skyrim setup.

### Q.2) I have a black screen when I launch the game. I can see the game on my desktop but not in my hmd, why is that?
This is an issue with Steam. Disable theatre mode for Skyrim VR in the SteamVR settings.

### Q.3) I’m trying to load into my game but it’s just stuck in the main menu with the flame particles?
This is an issue with Skyrim not showing the window. What should actually be happening is a pop-up shows up that tells you some mods are missing and ask you if you want to proceed anyway or not at all. For some reason the window does not show up, however it is still waiting for your input. If this happened without you updating the list, then you must’ve disabled something by mistake. Check your MO2. Otherwise just press `Trigger` once.

### Q.4) I'm trying to pray but it says I need to sheathe my weapons? My hands are already empty.
There is a difference between having your weapons holstered and having empty hands, at least when it comes to Skyrim. You'll need to hold press the left `A` button (or `X` for Oculus) outside of menus, otherwise the game things you're still in fighting mode, just with your hands.

### Q.5) There's so many new mods! How do all of these work??
Most of the VR specific mods have videos made by [Cangar](https://www.youtube.com/user/TheCangar1). For anything else, right click on the mod entry in MO2 and go to their Nexus page. They usually have quite a bit of information. However I don't really recommend doing it — I'd rather you just immersed yourself in the game as if it's a new game and not just Skyrim, but you’re free to do as you please.

### Q.6) I'm getting a lot of stutters, what can I do?
If you're playing from an HDD, I am sorry to say that there's not much to do. Skyrim VR is just very demanding when it comes to drive read/writes and no matter how much optimisation I do, it'll still stutter. If you can't afford an SSD and would still like to play, look at the low performance tips down below.

### Q.7) I'm somehow in third person?! how do I go back
You accidentally triggered VRIK Selfie mode, lift your right palm up.

### Q.8) I was in a store and wanted to buy some stuff on display, but the merchant thought I was stealing?
To purchase things interact directly with the item via Grip/A. Using HIGGS to loot (over the shoulder) or use/eat them (putting them in your mouth) will count as a crime.

### Q.9) I'm having poor performance, how can I increase it?
1. Lower the Super Sampling, especially if you're using a Quest 2 (Also consider the other pins regarding Quest 2). **Do not use the in-game slider**

1a. If you're using Virtual Desktop, then you need to go into Steam VR's settings, go to Video, click "Per-Application" settings, chose Skyrim VR then make sure that the SS is set to about 1400x1400 to 1500x1500 (doesn't have to be exact, just shoot for that), that will fix the rendering issues.

1b. If you're using Oculus Air set the resolution in the Oculus Debug tool to 0.8 or 0.9 and ALSO get Open Composite, this will GREATLY improve game performance AND as a result perceived clarity. It is however not compatible with MageVR (disabled by default anyway), VR FPS Stabilizer and Virtual Desktop (use with Oculus Air Link instead).

2. If you have an NVIDIA GPU, update to version 471 of the driver.

3. Lower the fade sliders (Settings > Display or Settings > VR Performance) to minimum and see if that improves performance on your side.

As a last resort, you can disable the Asset Merges (X.X - Asset Merge - XXXXX) at the end of the left panel in MO2, under the `Compiled Assets` category. This will improve performance if your issue is VRAM related, at the cost of losing most texture replacers and potentially causing some objects to show up as purple since they have no texture anymore.

### Q.10) OK, I got how to increase performance, but what if I want to decrease it? I’ve got a good GPU, I wanna push it more!!
An easy “fix” for your high fps is to just install Scenery ENB and disable features until you reach a good compromise for your gameplay.

If you still have too high a framerate, consider increasing Super Sampling, increasing the fade sliders or using the INI tool to lower the setting for grass density, so you have denser grass.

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

### Q.13) I’m getting lost too often without the vanilla map/I don’t like Navigate VR.
If you're finding it hard to find your destination, get the clairvoyance spell. If you feel like this is not for you, scroll to the **Optional Mods** category in MO2 and enable *Re-enable Vanilla Map*. If you want to keep using the maps but need to use the full map for any reason (Northpoint for example doesn't have a map to buy) there is however a gesture done by hold pressing the stick on your left hand, then moving your hand in a down and back up motion fast (you’ll feel a vibration). This opens the vanilla world map.

### Q.14) I’m clipping through walls out of a sudden!
You might’ve accidentally triggered the `TCL` gesture (used for debugging and “creative gameplay”). Hold press the `stick` on your right controller and pull it to the right, then release the stick to toggle the feature on and off.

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

### Q.20) I see Dragonborn Speaks Naturally is installed and enabled but they’re not working. Why’s that?
By default, DSN is configured to only manage dialogue. This choice was made because the voice commands for the other features are a bit wonky and can trigger accidentally (you can have your journal opening randomly, or the map, or you’ll have the Flames spell equipped randomly).

### Q.21) Is it safe to add X?
No idea, but considering how complex this modlist is I won't be offering support for adding/removing mods nor will I offer support if you encounter any problems after, unless you can replicate them on a fresh Yggdrasil VR install. If you're fine with that, you might want to look into [Lively's Learn to Mod wiki](https://github.com/LivelyDismay/Learn-To-Mod/wiki). You'll want to disable all mods from the bottom to the Synthesis patch, Synthesis patch included, add your mod somewhere there, do conflict checking in xEdit and make a separate patch that you'll load right after, then run Synthesis and reenable the rest of the mods after. Don't ask me for more info on this.