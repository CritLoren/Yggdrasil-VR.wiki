![Yggdrasil VR](https://github.com/m-vlad/Yggdrasil-vr/blob/main/assets/smol-banner.png)
## Setting up a shortcut
Due to how MO2 works, you will have to launch Yggdrasil through it every time you want to play this list. Otherwise, the mods don't get loaded into the game and you'll be playing vanilla.

If you want to add Yggdrasil to your Oculus Dashboard or Steam VR games, you'll want to find a way to add a custom shortcut, then point it at `MO2 - Yggdrasil VR.exe` and in the launch options / arguments screen add in `"moshortcut://:Launch Yggdrasil VR"`, with the quotation marks.

## Performance tips
### General Tips
#### 1. Make sure you installed Yggdrasil VR on an SSD;
Preferably not your system one, though that is still better than an HDD. I'm sorry but Hard Drives won't be fast enough for this modlist, or likely any others except the lightest of them all.
> You don't have to have both the installed list and downloads on the same drive, you can set the download folder on an HDD and even delete it afterwards. You will need to redownload it all if you need to reinstall/update however.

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
You'll need to restore the original openvr_api.dll file by using Steam's **Verify Integrity** first.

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