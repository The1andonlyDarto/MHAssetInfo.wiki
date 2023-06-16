# Required Files
* [ReFrontier](https://drive.google.com/file/d/1i-myskLFhboXhTLqILVDznNFPaOaJT2S/view?usp=share_link) - [[Github](https://github.com/mhvuze/ReFrontier)] - Expected to compile on your own, so the download link I've included has a pre-compiled version that you can use immediately. File directory is `ReFrontier\ReFrontier\bin\Debug\ReFrontier.exe`
* [Blender 2.79c](https://drive.google.com/file/d/1kL66seIIO7Gxw5wX-3vI_EduxTdUBUWI/view?usp=share_link) - 2.79c specifically due to the plugins used for importing the animations. 
> **OUTDATED** _Hyperkinetics works for MHFU animations, MHFZ anims are usable but not supported due to .fmod and .fskl importers messing them up on import._
* [Monster Hunter Frontier Importer](https://drive.google.com/file/d/1Hou-y6jR_Y1ylv7WKOxMLEqd6cY-wuCn/view?usp=share_link) - [[Github](https://github.com/AsteriskAmpersand/Monster-Hunter-Frontier-Importer)] - Used for importing the .fmod and .fskl files that ReFrontier extracts.
* [Free HyperKinetics](https://drive.google.com/file/d/16Go20MkupqZBgr91v7I1PHBZsyxulhPx/view?usp=share_link) - [[Github](https://github.com/AsteriskAmpersand/MHW-Free-HyperKinetics)] - [[Documentation](https://github.com/Ezekial711/MonsterHunterWorldModding/wiki/Free-Hyperkinetics-and-Independent-TIML-Works-Overview)] - Has a MHFU animation importing function that must be selected in the plugin installation window in blender.
 > This option is only compatible with 2.79c, and will not appear using 2.79. Needs a client restart after selecting to take effect, make sure to save your user settings beforehand.

![](https://github.com/The1andonlyDarto/MHAssetInfo/Images/MHFZ_Guide/01_HyperKineticsMHFUAnimActivation.png)

***


# **Getting Started**

## ReFrontier

 Refrontier has a wide variety of options that can be helpful when working with Frontier files. When typing Refrontier.exe on the console without any parameter it will return a list of all of the options and a short description of them. Here is a screenshot of that.

[insert 02_ReFrontierUsage.png here]

You can type Refrontier.exe <name of a folder> and it will unpack every single file that it finds within that directory. [Showed in this video](https://drive.google.com/file/d/1mauj2tPxtF5Moh9OVteFuV4LHxkgtHIL/view?usp=share_link), the usage of Refrontier with a folder and additional options. Alternatively, you can drag and drop the folder and it will unpack without any option.

 The first method is to use some of the commands stated above. The command we are interested in here is `-autoStage`. When unpacking some of the stage files, a message on the console would appear saying that the unpacked file might be stage-specific. If left alone, the data unpacked would be incomplete or be irrelevant in terms of usage. That’s why you can use that command to try and force the extraction of the additional files only if the program sees so. Don’t try to use -stageContainer on non stage-specific files because it would lead to an infinite loop of extraction between sub-folders. 
The other commands are useful when trying to modify the game, such as changing textures or adding models. 

## Model Importing

First, drag and drop the .pac file of your choice onto the ReFrontier.exe, it will spit out a decompressed folder with subfolders and .bin files inside. The first folder at the top when alphabetically sorted will contain a .fmod and .fskl file. When importing models into blender, The .fmod file comes first, and the .fskl file comes second. Once both are imported, run the command in the section below to create an armature from the empty bones the .fskl imported. Once that is done, feel free to delete the empties. Additionally you should parent the meshes under the armature. Just drag and drop the mesh onto the armature, and select the “With Empty Groups” option. 

It appears that - when imported - armatures are 100 times larger than they should be canonically. If you’re wanting accurate scales, create an empty bone and parent the model armature under it, setting the empty’s scale to “0.01”. 

*NOTE, DO NOT SET SCALE, WILL RUIN ANIMATIONS. Use empties for scaling instead

## Empty Hierarchy to Armature

`bpy.ops.frontier_tools.convert_fskl()`

 This command, run in the console with an empty hierarchy selected will convert it to an armature compatible with importing animations.

>  A modification has been done to the plugin in the download link for the “Monster Hunter Frontier Importer” in the required files section, more specifically the __init__.py file, to add a menu for the conversion of the empties created by the import process of .fmod into an armature. To use it, after importing the .fmod files, go to File > Import > MHF Converter (.fskl) and it will create the armature.

***

# Animation Files
 The animation file is the .bin file starting with “0003_”. This file is not decompressed during the ReFrontier process, and it’s often the 2nd largest file in the folder, but in the case of monsters like Unknown, it is the largest .bin present.

 Once your animation file has been located, manually rename the file extension to ".fua" and load it in via the Hyperkinetics FU .fua animation importer with the armature selected in the model viewer window. 

 You’ll be able to select animations using the “Dope Sheet” editor window in blender.
[insert 03_DopeSheet.png here]