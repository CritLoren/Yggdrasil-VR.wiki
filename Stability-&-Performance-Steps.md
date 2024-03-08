![Yggdrasil VR](https://github.com/m-vlad/Yggdrasil-vr/blob/main/assets/smol-banner.png)
# Stability Fixes
In order to remove as many outside causes for bugs and crashes, you **must** do the following:
#### 1. Make sure your system is up to date;
**Settings** > **Update & Security** > **Windows Update**

#### 2. [Add the Wabbajack folder, Yggdrasil VR destination folder and Skyrim VR folders to your antivirus' exclusions](https://www.google.com/search?q=how+to+add+exclusions+to+%5Binsert+antivirus%5D+antivirus);

#### 3. Increase your Pagefile (Virtual Memory) size
   1. Press `Windows` + `R` on your keyboard and enter `sysdm.cpl ,3`
   2. Under the **_Performance_** section, press **_Settings_**
   3. Go to the **_Advanced_** tab at the top, and at the **_Virtual memory_** section press **_Change..._**
   4. Disable **_Automatically manage paging file size_** for all drives
   5. If you have more than one drive, try enabling it for at least one more drive as a backup (make sure it has a decent bit of free space, like 15GB). Set the size to **_System managed size_**; if the total size is at least 30GB, you're good, otherwise set a custom size for the drive it's currently on and increase the maximum size to be at least 30GB.

#### 4. [Block any outgoing connections](https://www.wikihow.com/Block-a-Program-with-Windows-Firewall#Blocking-a-Program) from `SkyrimVR.exe` process in your Windows Firewall. This has been proven to greatly reduce CTD issues due to an odd interaction between the Skyrim VR binary and open external network connections.
![image](https://user-images.githubusercontent.com/22298459/204917475-c9d90fe4-08de-4821-9d0f-921c95d50370.png)

#### 5. Controlled Folder Access
Open the **Windows Security** app, and under **Virus and Threat Protection** go to **Ransomware Protection** and make sure **_Controlled Folder Access_** is off, like in the image below.
![image](https://user-images.githubusercontent.com/22298459/180663687-8d2e8e5d-4b3b-4d33-819a-40e75cb56761.png)

#### 6. Make sure your Graphics Drivers are up to date;
Nvidia:
![image](https://user-images.githubusercontent.com/22298459/212186429-c49fbc63-ac99-4915-ac72-fc1e6c061893.png)
AMD:
![image](https://user-images.githubusercontent.com/22298459/204917692-6c706eba-e67c-4023-bcb9-e302219f8472.png)

#### 7. If you have any Sonic Suite “tray” applications running in the background of your computer, close them before launching Skyrim VR.  It has been known to cause audio issues with Skyrim VR;

## Performance tips
### General Tips
These tips apply to all systems
#### 1. Once again, make sure you installed Yggdrasil VR on an SSD;
Preferably not your system one, though that is still better than an HDD.

#### 2. Toggle Gaming Mode;
**Settings** > **Gaming** > **Game Mode**
> Try switching it on/off to see if it changes your performance much

![image](https://user-images.githubusercontent.com/22298459/204915683-b1f630a5-238b-4714-8a46-ebf0c0ddd994.png)

#### 3. Disable Hardware-accelerated GPU scheduling;
**Settings** > **System** > **Display** > **Graphics**

![image](https://user-images.githubusercontent.com/22298459/204916177-7e3ce997-b71b-4989-be22-05b3677aab27.png)

#### 4.a) Adjust your Supersampling;
You want this as low as you can muster, within reason and preference - lowering it to 80% of your base HMD should be plenty. Look for signs of blurry text and loss of detail;

![image](https://user-images.githubusercontent.com/22298459/204919214-5b84a8bd-6868-463a-854d-a134ae33d53d.png)

#### 4.b) (WIRELESS) Adjust your Bitrate;
You want this as low as you can muster, within reason and preference. Look for signs of blotchiness, visual artifacts and loss of detail;

![image](https://user-images.githubusercontent.com/22298459/204919637-7943dd28-17ff-48f7-af4a-adc0707cee13.png)

#### 4.c) Play via cable (if you're currently playing wirelessly)
If after adjusting your Supersampling and bitrate you're still noticing performance issues, see if using a cable helps.

#### 5. Disable any sort of "Home" in your software of choice;
> You need to enable **Advanced Settings** in Steam VR for the option to be available

![image](https://user-images.githubusercontent.com/22298459/204920432-0a63f206-d62f-40fa-a376-7d916a6f1eda.png)

#### 6. Switch on any of the Upscaler Options (at the bottom of the left panel);
![image](https://github.com/CritLoren/Yggdrasil-VR/assets/22298459/7b5bd30e-9203-4b32-b82a-626c2c187f20)

#### 7. Change the graphic preset in-game, and if that's not enough, manually lower the fade sliders;
**Settings** > **VR Performance**

#### 8. (ADVANCED) Switch to Windows 10 LTSC;
This is quite an advanced process, but if nothing else helps and you really want to improve VR performance (especially if you also switched to Windows 11 but noticed a big downgrade in performance, even with all the changes above) I'd recommend switching to Win 10 LTSC. It has way fewer background tasks and in my case it has brought VR performance back from a stuttering mess to buttery smooth in all of my VR games. Results may vary and I'm not responsible if you ended up bricking your PC or losing precious files from this.

### Oculus Specific
If you're playing with an Oculus HMD, you have 4 mutually-exclusive options:
#### 1. [Oculus Killer](https://github.com/OpenOculus/OculusKiller)
> Basically disables Oculus' software outside of basic updates and the like, but you need to reapply it every update and it only works wired as far as I've heard; best paired with [VR FPS Stabilizer](https://www.nexusmods.com/skyrimspecialedition/mods/31392);
#### 2. [Steam Link](https://www.meta.com/en-gb/experiences/5841245619310585/)
> This is an alternative to Air Link, it works better in most cases and with some games it even works better than Virtual Desktop from what I've heard. It's also free, so worth trying out; best paired with [VR FPS Stabilizer](https://www.nexusmods.com/skyrimspecialedition/mods/31392);
#### 3. [Open Composite](https://www.nexusmods.com/skyrimspecialedition/mods/85389)
> the opposite of Oculus Killer (therefore incompatible), it forces Skyrim VR (and other games, though compatibility will vary) to run in Oculus mode, this yields much better performance than Oculus Killer but expect a buggy dash. **it is not compatible with the included upscaler mod** nor VR FPS Stabilizer (not included, but many people do use it so it's worth mentioning);
#### 4. [Virtual Desktop](https://www.vrdesktop.net)
> less performance improvement, but less of a hassle to set up, you do have to pay for it though.

### If you're going through the install process now, you're doing great so far! Let's go on and [download the list ‣](https://github.com/CritLoren/Yggdrasil-vr/wiki/Installing-the-list#downloading-the-installer)