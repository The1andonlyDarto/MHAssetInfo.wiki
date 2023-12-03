# Guide Credits
 - [Soos](https://github.com/S1roos) - Animation Knowledge, Issue Diagnosis
 - [The1andonlyDarto](https://github.com/The1andonlyDarto) - Model and Texture editing, Guide page formatting
 - [Block137](https://github.com/Block137) - UV texture Insight
 - [Arturony](https://github.com/Arturony) - ReFrontier Usage, Python Script Editing


# Required Files
* [ReFrontier](https://drive.google.com/file/d/1i-myskLFhboXhTLqILVDznNFPaOaJT2S/view?usp=share_link) - [[Github](https://github.com/mhvuze/ReFrontier)] 
* Expected to compile on your own, so the download link I've included has a pre-compiled version that you can use immediately. File directory is `ReFrontier\ReFrontier\bin\Debug\ReFrontier.exe`
* [Noesis - Official Download Page](https://richwhitehouse.com/index.php?content=inc_projects.php&showproject=91) 
* This is the download link for Noesis, a very useful program for loading models and texture files, as well as exporting them into usable formats.
* [Noesis FMOD plugin](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Tools/Noesis%20Plugins/tex_MH1_apx.py)
* As far as I'm aware, this comes with noesis naturally, but the plugin has been hosted just in case it isn't something that natively comes with Noesis.
* [Blender 2.79c](https://drive.google.com/file/d/1kL66seIIO7Gxw5wX-3vI_EduxTdUBUWI/view?usp=share_link) - [[Official Download Page](https://download.blender.org/release/Blender2.79/latest/)]
* 2.79c specifically due to the plugins used for importing the animations. On the official blender download page 2.79c is referred to as "blender-2.79-e045fe53f1b0".
* [Monster Hunter Frontier Importer: edited by Arturony](https://drive.google.com/file/d/1Hou-y6jR_Y1ylv7WKOxMLEqd6cY-wuCn/view?usp=share_link) - [[Github for official release](https://github.com/AsteriskAmpersand/Monster-Hunter-Frontier-Importer)]
* Blender Plugin for 2.79 used for importing the .fmod and .fskl files that ReFrontier extracts. Edited by Arturony to streamline the .fskl conversion process.
* [Free HyperKinetics](https://drive.google.com/file/d/16Go20MkupqZBgr91v7I1PHBZsyxulhPx/view?usp=share_link) - [[Github](https://github.com/AsteriskAmpersand/MHW-Free-HyperKinetics)] - [[Documentation](https://github.com/Ezekial711/MonsterHunterWorldModding/wiki/Free-Hyperkinetics-and-Independent-TIML-Works-Overview)]
* Has a MHFU animation importing function that must be selected in the plugin installation window in blender. 

> **EDITORS NOTE** _Hyperkinetics works for MHFU animations, MHFZ anims are usable but not supported due to .fmod and .fskl importers messing them up on import._

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/01_HyperKineticsMHFUAnimActivation.png)

 > This option is only compatible with 2.79c, and will not appear using 2.79. Needs a client restart after selecting to take effect, make sure to save your user settings beforehand.



***


# **Getting Started**

## ReFrontier

### File Extraction
To begin, you're going to need the [ReFrontier](https://drive.google.com/file/d/1i-myskLFhboXhTLqILVDznNFPaOaJT2S/view?usp=share_link) executable file. 
Its normally expected for you to compile it on your own from their [Github files](https://github.com/mhvuze/ReFrontier), so the download link I've included has a pre-compiled version that you can use immediately. File directory is `ReFrontier\ReFrontier\bin\Debug\ReFrontier.exe`

Once you've downloaded  executable, your first step would be locating the files you wish to extract the contents of. Dragging and dropping like so is usually enough for most files.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/New_video_AdobeExpress.gif)

Alternatively, if you want to extract a lot of files at once, you can drag a folder onto the `ReFrontier.exe`. This will function as a batch process, going through each file in the folder one by one until each file has been extracted.

Here are some File directories for finding commonly sought after asset types;

* Player Armor (i.e. m00_arm.abn or f01_leg.abn) are contained in: `MHF-ZZ-Root-Folder\dat\extend\`

* Weapons (anything starting with 'w' i.e. we000.abn or wi500.abn) are also included in: `MHF-ZZ-Root-Folder\dat\extend\`

* Monsters (i.e. em080.pac or em80-hd.pac) are contained in `MHF-ZZ-Root-Folder\dat\emmodel` and `MHF-ZZ-Root-Folder\dat\emmodel-hd`, hd containing the higher resolution textures.

* Stages, which include Hunting Locals, Villages, Pubs and Hubs are contained in `MHF-ZZ-Root-Folder\dat\stage` and `MHF-ZZ-Root-Folder\dat\stage-hd`.
> Its worth noting that the `stage-hd` folder does not contain higher resolution textures for the models as you would expect, but rather it contains cubemap (fake reflection) textures used in tandem with the `emmodel-hd` textures in-game.

### Stage Extraction

 Refrontier has a wide variety of options that can be helpful when working with Frontier files. When typing Refrontier.exe on the console without any parameter it will return a list of all of the options and a short description of them. Here is a screenshot of that.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/02_ReFrontierUsage.png)

You can type Refrontier.exe <name of a folder> and it will unpack every single file that it finds within that directory. [Showed in this video](https://drive.google.com/file/d/1mauj2tPxtF5Moh9OVteFuV4LHxkgtHIL/view?usp=share_link), the usage of Refrontier with a folder and additional options. Alternatively, you can drag and drop the folder and it will unpack without any option.

The first method is to use some of the commands stated above. The command we are interested in here is `-autoStage` which is to be used for maps such as the various hubs and hunting locales. When unpacking some of the stage files, a message on the console would appear saying that the unpacked file might be stage-specific. If left alone, the data unpacked would be incomplete or be irrelevant in terms of usage. That’s why you can use that command to try and force the extraction of the additional files only if the program sees so. Don’t try to use -stageContainer on non stage-specific files because it would lead to an infinite loop of extraction between sub-folders. 
The other commands are useful when trying to modify the game, such as changing textures or adding models. 

You can also drag and drop individual .pac files onto the ReFrontier.exe in the file explorer and it will extract only that pak into the directory where it is located. This is particularly relevant if you're trying to extract a single, specific file.

# Model Importing
To continue this guide, there are 2 different programs you can use to process models. Both of which have guides written for how to use them;
 * [Noesis](https://github.com/The1andonlyDarto/MHAssetInfo/wiki/Using-Noesis-(Frontier-Z)) excells for quick model previews, but can support exporting as well.
 * [Blender](https://github.com/The1andonlyDarto/MHAssetInfo/wiki/Blender-Importing-(Frontier-Z)) is your best tool for this, but takes a little longer to get set up. Supports model editing, posing, and animations.