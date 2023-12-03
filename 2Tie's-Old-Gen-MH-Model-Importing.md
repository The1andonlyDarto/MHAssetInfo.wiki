# Guide Credits
[AsteriskAmpersand](https://github.com/AsteriskAmpersand) - Developing the original [.fmod importer](https://github.com/AsteriskAmpersand/Monster-Hunter-Frontier-Importer) for Blender 2.79

[2Tie](https://github.com/2Tie) - Editing Asterisk's .fmod plugin, Creating Animation and Hitbox importer plugins.
# Disclaimer

This is a slightly different way to import models, using 2Tie's tools for Blender 2.79c.

If you're only interested in frontier models, and don't care about their animations, please stick to using [this workflow](https://github.com/The1andonlyDarto/MHAssetInfo/wiki/Getting-Started-(Frontier-Z)#guide-credits).

If you are interested in using the animations for assets from the following games, please, continue reading: 
* Monster Hunter (ps2)
* Monster Hunter G (ps2)
* Monster Hunter Freedom (psp)
* Monster Hunter Dos (ps2)
* Monster Hunter Freedom (psp)
* Monster Hunter Freedom Unite (psp)
* Monster Hunter Frontier Z

***

# Required Files
* [2Tie's Addons](https://drive.google.com/file/d/15rCCcZWy1YBcEY0g1eX3WK3vLuqUYgh3/view?usp=sharing) - Blender plugins for 2.79c. Includes the following;
1. Import-Export: MHF FMod Model Importer 
1. Animation: Outbreak/Monster Hunter animation importer 
1. Import-Export: Monster Hunter Hitboxes Importer
* [Blender 2.79c](https://drive.google.com/file/d/1kL66seIIO7Gxw5wX-3vI_EduxTdUBUWI/view?usp=share_link) - [[Official Download Page](https://download.blender.org/release/Blender2.79/latest/)] 2.79c specifically due to the plugins used for importing the animations. On the official blender download page 2.79c is referred to as "blender-2.79-e045fe53f1b0".
* _Optional;_ [2Tie's mhmultitool](https://drive.google.com/file/d/11UF2OFuebTHmBV1OzGQO18aP87ebS6My/view?usp=sharing) - 2Tie's importer tools are intended to be used with these extraction tools, but they aren't entirely necessary. Details will be provided during the guide on how to emulate its output method.
* _Required for 2Tie's mhmultitool;_ [.NET Core 3.1](https://dotnet.microsoft.com/en-us/download/dotnet/3.1) - Codebase required for 2Tie's mhmultitool to run.

***

# Getting Started

## File Extraction

For this guide there are 2 separate ways to extract the files for these assets.

### Method 1: ReFrontier
This method is described in detail [HERE](https://github.com/The1andonlyDarto/MHAssetInfo/wiki/Getting-Started-(Frontier-Z)#file-extraction), so please refer to this prewritten guide, and return here once you're done.

### Method 2: 2Tie's Extraction Tools.
1. To begin, unzip the "mhmultitool.zip" that you downloaded, and navigate inside to here. The "em076-hd.pac" was manually placed after extraction, for demonstration purposes.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/01_Extraction_001.png?raw=true)

2. From here, click on the "APX Viewer.exe", navigate to the file directory where your files are kept, and manually select which file type you want to access. For this test we'll be selecting the "PAC archive (*.pac)" option.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/01_Extraction_002.png?raw=true)

3. Next, Select the file in your window and click "Open".

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/01_Extraction_003.png?raw=true)

4. Once the process is done, you should see a white window pop up with the file name in the top left corner of the window bar. From here, navigate to the "export" folder that was just produced in the "mhmultitool" folder. This folder is where all exports will end up using this tool.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/01_Extraction_004.png?raw=true)

5. For the final step in this process, navigate the "export" directory until you locate the files you extracted using the tool. They should all be in one folder like so.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/01_Extraction_005.png?raw=true)

At this point, you're ready to begin using the blender importer plugins.

# Importing into Blender
## Blender Plugin Installation
In order for blender to be able to import .amo and .ahi files, as well as _tbl.bin animation files later, we'll need to install [2Tie's Addons](https://drive.google.com/file/d/15rCCcZWy1YBcEY0g1eX3WK3vLuqUYgh3/view?usp=sharing).

Here's how you can install said plugins;
1. Select "User Preferences" under the 'file' tab in your main Blender window.

![](https://github.com/The1andonlyDarto/MHAssetInfo/raw/main/Images/MHFZ_Guide/37_Blender_PluginInstallation01.png)

2. Once you are inside the User Preferences Window, navigate to the "Add-ons" tab and select the "Install Add-on from File".

![](https://github.com/The1andonlyDarto/MHAssetInfo/raw/main/Images/MHFZ_Guide/38_Blender_PluginInstallation01.png)

3. Select the `2tie blender addons.zip` file you downloaded from google drive [Download link here](https://drive.google.com/file/d/15rCCcZWy1YBcEY0g1eX3WK3vLuqUYgh3/view?usp=drive_link).

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/02_Plugin%20Installation_001.png?raw=true)

4. Click on the checkbox next to the following plugins, "Animation: Outbreak/Monster Hunter animation importer", "Import-Export: MHF FMod Model Importer", and "Import-Export: Monster Hunter Hitboxes Importer".
Once activated, Save your User Settings. After saving, close and re-open your Blender application, this way the plugin will activate as intended.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/02_Plugin%20Installation_002.png?raw=true)

## Blender Plugin Usage

Once you have the plugin installed you should be able to see 3 new options in your "Import" selection. We're going to go over those new options in the order they're used during the model importing process.

1. Select "MH MOD (.amo), MH AMH (.amh) from the Import tab, and import an .amo/.amh file of your choice. For the sake of this guide I am using em076 (Tigrex) as an example. Ps2 games will use the .amh file format, and Frontier models will use the .amo format.

> Note, -HD .amo files have issues importing the textures using currently 2Tie's file output method for textures, prefered method is still using ReFrontier's texture name order scheme, just rename the .fmod file extension to .amo and the .fskl file to .ahi, and drag/drop the texture files into the folder containing your .amo/.ahi files before performing this step.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_001.png?raw=true)

If done successfully, you should see a model like the below image.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_002.png?raw=true)

2. (.amo import only, otherwise continue to step 3) Return to the Import tab, and import the .ahi file that was also in the same folder as the .amo model you importer earlier. 

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_003.png?raw=true)

3. Once imported, make sure to parent the meshes under the armature in the Outliner window (for .amo import), then select the Armature and change it to the "Edit" mode in the Model Viewing window.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_004.png?raw=true)
![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_005.png?raw=true)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_006.png?raw=true)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_007.png?raw=true)

## Animation Importing

4. From here, you have the option to select animations. It takes some work, but generally you can have up to 200 animation slots to choose from. 0-99 with the monster subtable unchecked, and 0-99 with the monster subtable checked. You can only load one animation at a time.
> More research required, but it appears that the animations for the unchecked table are common animations shared between other monsters, while the monster subtale animations are unique to that monster in particular.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_008.png?raw=true)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_009.png?raw=true)

###  For ReFrontier Extraction Method Users
4.1 The animation file is always going to be this file right here in the root of a freshly extracted monster file, the "0003_.bin" here. Add a "_tbl" at the end of the name for the importer plugin to be able to select it.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_017.png?raw=true)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_018.png?raw=true)

5. Once these animations are loaded in, exit your armature's "Edit" mode and they will be selectable in the Action editor tab of the Dope Sheet window. They'll have the same name as their table/subtable and numeric ID within that table.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_010.png?raw=true)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_011.png?raw=true)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_012.png?raw=true)

> Tip, when selecting different animations, sometimes there'll be cases where animation actions aren't cleared from anim to anim. (Like in the case of body locations being off center, or severed tails not moving back to their default spot). If this happens, open your armature in pose mode, press the "A" key on your keyboard, and navigate to the Pose tab. Once there, select "Clear Transforms" and then "All". Finally, move the keyframe in your Action Editor window, it should refresh your pose to what its supposed to be.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_013.png?raw=true)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_014.png?raw=true)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_015.png?raw=true)

6. Take your time looking through the different animations, and have fun!

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/2Tie_Guide/03_Plugin%20Usage_016.png?raw=true)