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

***

# Getting Started

## File Extraction

For this guide there are 2 separate ways to extract the files for these assets.

### Method 1: ReFrontier
This method is described in detail [HERE](https://github.com/The1andonlyDarto/MHAssetInfo/wiki/Getting-Started-(Frontier-Z)#file-extraction), so please refer to this prewritten guide, and return here once you're done.

### Method 2: 2Tie's Extraction Tools.
1. To begin, unzip the "mhmultitool.zip" that you downloaded, and navigate inside to here. The "em076-hd.pac" was manually placed after extraction, for demonstration purposes.

[image here]
1. From here, click on the "APX Viewer.exe", navigate to the file directory where your files are kept, and manually select which file type you want to access. For this test we'll be selecting the "PAC archive (*.pac)" option.

[image here]
1. Next, Select the file in your window and click "Open".

[image here]
1. Once the process is done, you should see a white window pop up with the file name in the top left corner of the window bar. From here, navigate to the "export" folder that was just produced in the "mhmultitool" folder. This folder is where all exports will end up using this tool.

[image here]
1. For the final step in this process, navigate the "export" directory until you locate the files you extracted using the tool. They should all be in one folder like so.

[image here]

At this point, you're ready to begin using the blender importer plugins.

# Model Importing
