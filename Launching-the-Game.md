![Yggdrasil VR](https://github.com/m-vlad/Yggdrasil-vr/blob/main/assets/smol-banner.png)
## Setting up a shortcut
Due to how MO2 works, you will have to launch Yggdrasil through it every time you want to play this list. Otherwise, the mods don't get loaded into the game and you'll be playing vanilla.

If you want to add Yggdrasil to your Oculus Dashboard or Steam VR games, you'll want to find a way to add a custom shortcut, then point it at `MO2 - Yggdrasil VR.exe` and in the launch options / arguments screen add in `"moshortcut://:Launch Yggdrasil VR"`, with the quotation marks.

## Performance tips
### General Tips
#### 1. Make sure you installed Yggdrasil VR on an SSD;
Preferably not your system one, though that is still better than an HDD.

#### 2. Make sure your system is up to date;
**Settings** > **Update & Security** > **Windows Update**

![image](https://user-images.githubusercontent.com/22298459/204917475-c9d90fe4-08de-4821-9d0f-921c95d50370.png)

#### 3. Make sure your Graphics Drivers are up to date;
Nvidia:
![image](https://user-images.githubusercontent.com/22298459/212186429-c49fbc63-ac99-4915-ac72-fc1e6c061893.png)
AMD:
![image](https://user-images.githubusercontent.com/22298459/204917692-6c706eba-e67c-4023-bcb9-e302219f8472.png)

#### 4. Toggle Gaming Mode;
**Settings** > **Gaming** > **Game Mode**
> Try switching it on/off to see if it changes your performance much

![image](https://user-images.githubusercontent.com/22298459/204915683-b1f630a5-238b-4714-8a46-ebf0c0ddd994.png)

#### 5. Disable Hardware-accelerated GPU scheduling;
**Settings** > **System** > **Display** > **Graphics**

![image](https://user-images.githubusercontent.com/22298459/204916177-7e3ce997-b71b-4989-be22-05b3677aab27.png)

#### 6.a) Adjust your Supersampling;
You want this as low as you can muster, within reason and preference - lowering it to 80% of your base HMD should be plenty. Look for signs of blurry text and loss of detail;

![image](https://user-images.githubusercontent.com/22298459/204919214-5b84a8bd-6868-463a-854d-a134ae33d53d.png)

#### 6.b) (WIRELESS) Adjust your Bitrate;
You want this as low as you can muster, within reason and preference. Look for signs of blotchiness, visual artifacts and loss of detail;

![image](https://user-images.githubusercontent.com/22298459/204919637-7943dd28-17ff-48f7-af4a-adc0707cee13.png)

#### 6.c) Play via cable (if you're currently playing wirelessly)
If after adjusting your Supersampling and bitrate you're still noticing performance issues, see if using a cable helps.

#### 7. Disable any sort of "Home" in your software of choice;
> You need to enable **Advanced Settings** in Steam VR for the option to be available

![image](https://user-images.githubusercontent.com/22298459/204920432-0a63f206-d62f-40fa-a376-7d916a6f1eda.png)

#### 8. Set up [VR Performance Toolkit](https://github.com/fholger/vrperfkit);
You'll need to restore the original `openvr_api.dll` file by using Steam's **Verify Integrity** first or deleting the current one and renaming the .bak file to remove `.bak` so it becomes a dll once again.

#### 9. Lower the fade sliders in-game;
**Settings** > **VR Performance**

#### 10. (ADVANCED) Switch to Windows 10 LTSC;
This is quite an advanced process, but if nothing else helps and you really want to improve VR performance (especially if you also switched to Windows 11 but noticed a big downgrade in performance, even with all the changes above) I'd recommend switching to Win 10 LTSC. It has way fewer background tasks and in my case it has brought VR performance back from a stuttering mess to buttery smooth in all of my VR games. Results may vary and I'm not responsible if you ended up bricking your PC or losing precious files from this.

### Oculus Specific
If you're playing with an Oculus HMD, you have 3 mutually-exclusive options:
#### 1. [Oculus Killer](https://github.com/OpenOculus/OculusKiller)
> basically disables Oculus' software outside of basic updates and the like, but you need to reapply it every update and it only works wired as far as I've heard; best paired with [VR FPS Stabilizer](https://www.nexusmods.com/skyrimspecialedition/mods/31392);
#### 2. [Open Composite](https://github.com/Kvitekvist/FUS/raw/main/openvr_api.dll)
> the opposite of Oculus Killer (therefore incompatible), it forces Skyrim VR (and other games, though compatibility will vary) to run in Oculus mode, this yields much better performance than Oculus Killer but expect a buggy dash, no compatibility with some mods (VR FPS Stabilizer and Mage VR, though neither is preinstalled on Yggdrasil VR) and poor compatibility with other games;
#### 3. [Virtual Desktop](https://www.vrdesktop.net)
> less performance improvement, but less of a hassle to set up, you do have to pay for it though.

## Booting into Skyrim
You are now ready to use your new modded Skyrim VR setup! You can either open your Steam VR menu and switch to your Virtual Desktop View or take off your headset and manually use your monitor and mouse to click the “Run” button in MO2, making sure that Yggdrasil VR is the selected option.

> Here are the Narsil Bindings that the modlist uses, familiarize yourself with them before launching the game:  
![Bindings](https://user-images.githubusercontent.com/22298459/205411593-c4da87cb-39be-4adc-bc15-a853f2490700.jpg)

## In-Game Setup
### Main Menu & Character Creation
Once you’ve booted to the Skyrim VR you will initially be floating in a black void as everything loads (Yggdrasil (the broken sword) might appear to be floating slightly below you somewhere. Don’t panic, this means that things are still loading). Eventually embers will appear and Yggdrasil and the main menu will pop into view directly in front of you.

> If you're getting a radial grey border effect, it sounds like you're using an AMD or Nvidia GPU older than 16XX, in which case you want to open the `openvr_mod.cfg` file in your Skyrim VR game folder, and under Foveated Rendering you want to set `"enabled"` to false.  
![image](https://user-images.githubusercontent.com/22298459/180659543-bae08697-7f71-440a-a4eb-a4bd2dc852ed.png)

Now you just need to select **_New Game_** and wait for the Realm of Lorkhan to finish loading. Design your character as you’d prefer and then name yourself as usual (Look around for a keyboard if it looks like it's stuck asking you for a name).

> If the game crashes at this step, you've set up the wrong Open Composite version, you need to use the one [linked above](https://github.com/Kvitekvist/FUS/raw/main/openvr_api.dll) and put that in your Skyrim VR folder.

After choosing your name you'll be asked for your pronouns, and finally choosing a class. If at any point after pronouns the game freezes, restart the game and try again (not sure why this happens, it requires further investigation). The class doesn't limit what you can do, but it will provide a starting point and some boons depending on what you choose.

### VRIK & MCMs
Once you’ve finalized your choices and given control of your character you’ll see a bunch of messages start popping up. These are the various mods and MCM menus initializing that you **MUST WAIT THROUGH** before leaving the Realm of Lorkhan. You'll know when this happens as a message will show up telling you it's done. If you're prompted for any input for mod initialization, press Yes.

After you're done setting up the character, go into your **_Magic_** menu (`B` by default) and in the **_Powers_** tab select **_Dragonborn Awakening_**. Close the menu, and press the **Shout** button on your controller (`A` by default) to select if your character will be a Dragonborn or not. If you haven't played Skyrim before, I'd recommend you choose **yes**, as choosing **no** will cut off a few quests preemptively, as you're just a regular person.

Once you've chosen this, you can use the same **_Magic_** menu to equip the **_VRIK Calibration Power_** to recalibrate your height (make sure to deselect it after, otherwise you might accidentally trigger it). Once you're done calibrating it I recommend opening the same menu and unequipping it, just so you don't accidentally trigger it while you're getting used to the controls.

> If you chose to disable ***Auto Sneak and Jump VR*** in the last step, open the ***VRIK*** MCM menu by opening your **Settings** menu, go to the **Mod Configuration** entry and then you should find it near the bottom. Once there, look for a ***Height Offset** setting in relation to sneaking, set that to -20.

## The end of a trial & the beginning of a journey

If you don't know where to go from the Realm of Lorkhan, or you haven't used this mod before, think of it as writing your character sheet in D&D. Make up a character concept, grab any equipment, spells or standing stones that feel fitting, then choose a shard close to a place that would make sense for them to start in. If you just want to start the main quest, you can go straight to Whiterun, or if you want it to make sense for your character go to Riverwood, and you'll hear townsfolk talk about the dragon attack on Helgen and how someone needs to do something.. Head over to Whiterun to report it to the Jarl then. ***Whatever you do, don't follow the first quest marker from the Realm, unless you want a (quite unfair) challenge!***

> By default Yggdrasil VR removes the ***Map*** menu in favour of a paper map approach that encourages you to focus on your surroundings to know where you are. If you find that too hard to get into or too annoying to play with exit the game, and in MO2 scroll to the **Optional Mods** category and enable ***Re-enable Vanilla Map***. If you want to keep using the maps but need to use the full map for any reason (Vigilant for example doesn't have a map to buy) you can either look for a sign post and interact with it, or you can use the debug gesture done by hold pressing the stick on your left hand, then moving your hand in a down and back up motion fast (you’ll feel a vibration). Both of these open the vanilla map.

Congratulations on finishing this installation! I bet it must've felt like a trial at points. And while this trial may have ended, your journey has just begun. Enjoy it, and [share your cool moments on the Discord](https://discordapp.com/channels/819223849769631785/857421531926888448)! If you'd like a head start on some mechanics that might be easy to miss, check out the [Gameplay Tips section](https://github.com/m-vlad/Yggdrasil-VR/wiki/Gameplay-Tips).

_P.S.: Don't disable any mods unless you know what you're doing, especially on an existing save!_