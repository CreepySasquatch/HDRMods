---
title: [Importing LUTs to LUT Switcher 3]
type: 
summary: 
description: Importing cube LUTs for LUT Switcher 3 to make them available in-game.
sidebar: false
---
> This guide is based off of the mod description from [LUT Switcher 3](https://www.nexusmods.com/cyberpunk2077/mods/16310) and the [Cyberpunk 2077 LUT guide](https://wiki.redmodding.org/cyberpunk-2077-modding/modding-guides/textures-and-luts/creating-a-lut-from-scratch)

**This guide is meant to help someone import cube LUTs that were original designed for other programs such as ReShade, Lightroom, or Photoshop.**  

**For importing custom LUTs please reference the above guides as I list some instructions here that may be counterproductive to your needs.**

## What you need
- [Wolvenkit](https://github.com/WolvenKit/WolvenKit/releases): Grab the version that has `WolvenkitSetup` in the name which acts as a normal Windows app installer. Needed to convert the cube LUTs to the format used by Cyberpunk.  This will also package the mod for you.
> Follow the guides listed [here](https://wiki.redmodding.org/wolvenkit) for more info on how to install and use Wolvenkit.
- [Notepad++](https://notepad-plus-plus.org/downloads/) or [Visual Studio Code](https://code.visualstudio.com/): Technically optional but makes it much easier to edit the `.yaml` file(s) that are needed to make the LUTs appear in the LUT Switcher 3 CET menu.
> I personally recommend Visual Studio Code as it's more modern and has more features compared to Notepad++


## Getting Started

1. Create a new project in Wolvenkit.  
1. Open the template folder I provided and place the contents of the raw and resource folders into their respective locations of your newly created Wolvenkit project. You can quickly access this by right clicking on raw or resource within Wolvenkit, then click on `Open in Windows Explorer`.   
1. Within the raw folder chain, rename the folder labeled `my_lut_mod` to the name of your LUT pack.  You can create additional folders under `luts` if you want to package more than one LUT pack under the same mod.  Avoid using spaces, capital letters, or special characters (except for underscore) for the LUT pack folders.  Use underscore `_` whenever you need to use a space.  
1. Within the resources folder chain, rename `my_lut_mod.yaml` to the same thing you renamed `my_lut_mod` to.  Make sure to keep `.yaml` intact at the end.  If you created additional folders under `luts` then make a separate .yaml file for each folder, making sure to keep the .yaml file named the same as the LUT folder name.

## Importing the LUTs

1. Now we need to prep the LUTs to import them into the game. To make the LUT files easier to import, you'll want to rename them so that they feature all lowercase letters, have no spaces in them (replace with underscores), and contain no other special characters besides the aforementioned underscores.  To make this easier I have supplied a Powershell rename script that will make this easier on you.
1. To use the Powershell rename script, open the `Powershell Rename Script` folder place all .cube LUTs you want renamed into the `Input` folder contained within it.
1. Go back to the main Powershell Rename Script folder, right click `Convert-LUTNames.ps1` and click `Open with Powershell`.  
    - If you don't see any new files in the `Output` folder, then right click an empty space in the folder and click `Open in Terminal`. This will open a new Powershell terminal with that folder location already selected. Then type `".\Convert-LUTNames.ps1"` (yes the quotes are needed) then press enter.  
    - If Windows blocks the script from running, then use the following command instead: `powershell.exe -ExecutionPolicy Bypass -File ".\Convert-LUTNames.ps1"` 
1. Copy the contents of the `Output` folder and place them into your renamed `my_lut_mod` folder.  
1. Back within Wolvenkit click on `Tools` (location on the top bar of Wolvenkit), then click on `Import Tool`
1. Check all the LUTs you want to import, then select one of them and change the following import settings:
    - Texture Group: TEXG_Generic_LUT
    - Raw Format: TRF_HDRFloat (use this setting even for SDR LUTs)
    - Compression: TCM_None
    - Uncheck the rest of the import settings.
1. Before clicking Import, click the `Copy Settings` button, which looks like two squares on top of each other.
1. Make sure all of your LUTs are selected, then click on the `Paste Settings` button, which looks like a clipboard. This will copy the import settings to the rest of your LUTs.
1. Click `Import Selected`, and wait for the import process to complete.  You'll see the status change to Ready in the bottom left corner of the main Wolvenkit window.  Close the Import Tool window.
1. If successfully imported, then the LUT files will be placed in the same folder structure under `archive` and have an `.xbm` file extension instead of `.cube`.  

## Editing the LUT YAML
> This section is designed to help non modders import cube LUTs from other sources such as ReShade, Lightroom, or Photoshop and should not be followed for LUTs designed specifically for Cyberpunk 2077.  
> For custom Cyberpunk LUTs please reference the guides listed here: [LUT Switcher 3](https://www.nexusmods.com/cyberpunk2077/mods/16310) and the [Cyberpunk 2077 LUT guide](https://wiki.redmodding.org/cyberpunk-2077-modding/modding-guides/textures-and-luts/creating-a-lut-from-scratch)

1. Open the .yaml file listed under resources.  
    - I've added a ton of comments (marked with `#`) to help you edit the .yaml file without having to follow this guide.  Any and all comments can be deleted when you no longer need them. 
1. For all lines listed, change `my_lut_mod` to the same thing you renamed the `my_lut_mod` folder to.  Make sure to keep the rest of the name intact, including the quotes.
1. `LUTSwitcher.my_lut_mod: "My LUT Mod"`
    - `"My LUT Mod"` can be renamed to anything you want.  This will appear as the LUT pack name in LUT Switcher 3, and as the group name if no group name is picked in the following line.
1.  `LUTSwitcher.my_lut_mod.group: "My LUT Group"`
    -  `"My LUT Group"` Useful if you want to combine multiple LUT packs under the same LUT group.  To see an example of this in an existing LUT pack, check out Nova LUT. If a group name is listed, then each LUT pack will be listed under it's own separate section with whatever you entered in the previous line.  
    - If you don't wish to use a group name, change this line to `LUTSwitcher.my_lut_mod.group: ""`
1. `LUTSwitcher.my_lut_mod.luts:`
    - rename `t"LUTSwitcher.my_lut_01"` to the first LUT name. 
    - Note that this doesn't have to match the file name exactly, as you will list the file path later in the file.
1. Rename `t"LUTSwitcher.my_lut_02"` to the second LUT name and add additional lines until every LUT in your LUT pack is listed.

### LUT Definitions
> For each line change `my_lut_01` to match the same exact name listed in `t"LUTSwitcher.my_lut_01`.  For example, if you changed `my_lut_01` to `filmic_lut_01` and each line should start with `LUTSwitcher.filmic_lut_01`.  This will be repeated with `my_lut_02`, etc.

1. `LUTSwitcher.my_lut_01: "My LUT 01"`
    - This is the name of the LUT as it will appear in the LUT Switcher interface.
1. `LUTSwitcher.my_lut_01.tooltip:` if you want to list any specific notes for a particular LUT then add them here, otherwise leave the line grayed out.
1. `LUTSwitcher.my_lut_01.inputMapping: n"CMF_sRGB"`
    - Leave as is unless you know what you're doing. `n"CMF_sRGB"` should be fine in most cases.
1. `LUTSwitcher.my_lut_01.outputMapping: n"CMF_sRGB"`
    - Same situation as the inputmapping.  Default value should work in most cases.
1. `LUTSwitcher.my_lut_01.LUT:` *file path*
    - SDR LUT file path
    - If you've followed my guide so far you should just need to change `my_lut_mod` like you have previously.  Every portion of the file path needs to have double backslashes `\\` separating them.
1. `LUTSwitcher.my_lut_01.LUThdr:` *file path*
    - HDR LUT file path
    - For a "proper" LUT mod this would be a completely separate LUT that was specifically made for HDR. However, if you copy and paste the file path for the SDR LUT into this line, it will allow the SDR LUT to "work" while in HDR mode.  
    - Please note that while the above workaround will get the SDR LUT to show up while in HDR, it does not automatically make it work *properly* and depending on the LUT it might not look correctly without needing some fine tuning with ENV Tuner, RenoDX, or ReShade.
    - If you don't have an HDR LUT *or* you don't care about HDR and don't want to use my workaround, then just enter `null` in this line without any quotes. So it should look like this: `LUTSwitcher.my_lut_01.LUThdr: null`    
1. Add the LUT definitions following the same format for every other LUT in the pack.  Then save the file.

{% include callout.html type="tip" content="<b>Pro Tip:</b> Do you have a ton of LUTs to add and don't want to spend an hour or more filling the rest of yaml file out yourself? 

If you don't mind using a little AI to spare yourself some sanity, you can use ChatGPT or your AI model of choice to reference your first LUT's definitions and have it fill out the rest of the file following the same format." %}

## Finishing the Mod

1. Back within Wolvenkit, click `Build` then `Pack project`.  Then import the finished mod into your mod manager of choice.  
    - If you are installing mods manually you can choose `Install mod` instead which will place the finished mod into the game folder for you in the appropriate location.
1. Load the game up and test to see if your new LUTs appear in LUT Switcher.  Assuming it works then you're good to go!
