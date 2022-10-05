![Yggdrasil VR](https://github.com/m-vlad/Yggdrasil-vr/blob/main/assets/smol-banner.png)
## Setting up a shortcut
Due to how MO2 works, you will have to launch Yggdrasil through it every time you want to play this list. Otherwise, the mods don't get loaded into the game and you'll be playing vanilla.

If you want to add Yggdrasil to your Oculus Dashboard or Steam VR games, you'll want to find a way to add a custom shortcut, then point it at `MO2 - Yggdrasil VR.exe` and in the launch options / arguments screen add in `"moshortcut://:Launch Yggdrasil VR"`, with the quotation marks.

## Performance tips
### Oculus HMDs
If you're playing with an Oculus HMD, you have 3 mutually-exclusive options:
#### 1. [Oculus Killer](https://github.com/OpenOculus/OculusKiller)
> basically disables Oculus' software outside of basic updates and the like, but you need to reapply it every update and it only works wired as far as I've heard; best paired with VR FPS Stabilizer;
#### 2. [Open Composite](https://gitlab.com/znixian/OpenOVR/-/tree/master) ([Mirror](https://cdn.discordapp.com/attachments/819223850394320959/914299042253668452/OpenComposite.zip))
**Open VR version only, ignore the deprecated remark on the github page, the new Open XR version does ***not*** work with Skyrim VR and you ***will*** get issues. You've been warned.**
> does the same thing as Oculus Killer, but the other way around - it makes it so all Steam VR calls go to Oculus instead, but you can't get overlays, VR FPS stabilizer and quite a few games to work with it. The list is set up to work with Open Composite out of the box, so it's just a matter of extracting the zip from before into a folder on your system and setting that up. For more information check out [the app's own readme](https://gitlab.com/znixian/OpenOVR);
#### 3. [Virtual Desktop](https://www.vrdesktop.net)
> less performance improvement, but less of a hassle to set up, you do have to pay for it though.

### Non-Oculus HMDs
If you're not playing with an Oculus HMD, or simply prefer to use Steam VR you’re going to want to start up Steam VR the same as you usually do and wait until you load into either Steam VR Home (Which, by the way, I recommend disabling. It will improve performance, since it's usually kept in memory even while playing) or into an Empty Loading environment, this will depend on how you have Steam VR setup on your system.

## Booting into Skyrim
You are now ready to use your new modded Skyrim VR setup! You can either open your Steam VR menu and switch to your Virtual Desktop View or take off your headset and manually use your monitor and mouse to click the “Run” button in MO2, making sure that Yggdrasil VR is the selected option.

## In-Game Setup
### Main Menu & Character Creation
Once you’ve booted to the Skyrim VR you will initially be floating in a black void as everything loads (Yggdrasil (the broken sword) might appear to be floating slightly below you somewhere. Don’t panic, this means that things are still loading). Eventually embers will appear and Yggdrasil and the main menu will pop into view directly in front of you.  

Now you just need to select `New Game` (Check [Narsil Bindings for VR](https://www.nexusmods.com/skyrimspecialedition/mods/61282) for the control scheme Yggdrasil uses) and wait for the Realm of Lorkhan to finish loading. Design your character as you’d prefer and then name yourself as usual (Look around for a keyboard if it looks like it's stuck asking you for a name). After choosing your name you'll be asked for your pronouns, and finally choosing a class. If at any point after pronouns the game freezes, restart the game and try again (not sure why this happens, it requires further investigation). The class doesn't limit what you can do, but it will provide a starting point and some boons depending on what you choose.

### VRIK & MCMs
Once you’ve finalized your choices and given control of your character you’ll see a bunch of messages start popping up. These are the various mods and MCM menus initializing that you **MUST WAIT THROUGH** before leaving the Realm of Lorkhan. You'll know when this happens as a message will show up telling you it's done. If you're prompted for any input for mod initialization, press Yes.

After you're done setting up the character, go into your `Magic` menu (`B` by default) and in the `Powers` tab select `Dragonborn Awakening`. Close the menu, and press the **Shout** button on your controller (`A` by default) to select if your character will be a dragonborn or not. If you haven't played Skyrim before, I'd recommend you choose **yes**, as choosing **no** will cut off a few quests preemptively, as you're just a regular person.

Once you've chosen this, you can use the same Magic menu to equip the VRIK Calibration Power to recalibrate your height (make sure to deselect it after, otherwise you might accidentally trigger it).

## The end of a trial & the beginning of a journey

Congratulations on finishing this installation! I bet it must've felt like a trial at points. And while this trial may have ended, your journey has just begun. Enjoy it, and [share your cool moments on the Discord](https://discordapp.com/channels/819223849769631785/857421531926888448)! If you'd like a head start on some mechanics that might be easy to miss, check out the [Gameplay Tips section](https://github.com/m-vlad/Yggdrasil-VR/wiki/Gameplay-Tips).

_P.S.: Don't disable any mods unless you know what you're doing, especially on an existing save!_