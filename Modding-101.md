WIP

# Introduction and Disclaimer
So, you want to modify Yggdrasil VR (or a different list and have found your way here), or you've just got some mods you've downloaded but you don't know how to make your list work. Fret not, I shall be going through some of the steps I have gone through in hopes that this knowledge may be helpful to you so you can get Skyrim just as you want it to be.

For the purposes of this guide I shall be assuming you use Mod Organizer 2. You can probably still follow some of these steps if you use Vortex, but I have no knowledge of how things work in Vortexland so I cannot provide any help with that nor can I confirm that these steps work 1:1 with that. I will also be skipping any steps to do with filtering through mods (don't download mods that make radical changes from new authors) sorting your load order and downloading patches (look into the mods you use in their `Requirements` tab on their nexus page, you can usually see mods that have patches for your mod among the `Mods requiring this file` category).

# Setting things up
Now that we've gone through that, let's start setting some things up. If you're on Yggdrasil VR you don't need to do the steps marked with an x, I cannot confirm if it's the case for the others though, so do follow up on these and double check:

1.x Download [zEdit](https://github.com/z-edit/zedit/releases/latest) and [xEdit](https://github.com/TES5Edit/TES5Edit/releases) (I usually go for the pre-release on this one because it's light years ahead in terms of fixes) and put them in a folder, I usually put my stuff in `MO2/Tools` where it gets its own folder if it doesn't have one already. You can also download Wrye Bash and Mator Smash, but throughout this guide I will be advising against their usage, not because they're bad, but because it's safer, more educational and better to method patch (I will be describing what that means later). We'll be using zEdit's zMerge functionality for merging, and xEdit for the important part, conflict checking.

2.x Download Deorder's [MO2 Plugins](https://github.com/deorder/mo2-plugins) and LostDragonist's [MO2 Plugins](https://github.com/LostDragonist/MO2-Plugins/releases/latest) and extract both of their contents into the `plugins` folder in your MO2 installation.