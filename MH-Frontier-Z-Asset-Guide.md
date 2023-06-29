# Guide Credits
 - [Soos](https://github.com/S1roos) - Animation Knowledge, Issue Diagnosis
 - [The1andonlyDarto](https://github.com/The1andonlyDarto) - Model and texture editing, Guide page formatting
 - [Block137](https://github.com/Block137) - UV texture Insight
 - [Arturony](https://github.com/Arturony) - ReFrontier Usage, Python Script Editing


# Required Files
* [ReFrontier](https://drive.google.com/file/d/1i-myskLFhboXhTLqILVDznNFPaOaJT2S/view?usp=share_link) - [[Github](https://github.com/mhvuze/ReFrontier)] - Expected to compile on your own, so the download link I've included has a pre-compiled version that you can use immediately. File directory is `ReFrontier\ReFrontier\bin\Debug\ReFrontier.exe`
* [Noesis - Official Download Page](https://richwhitehouse.com/index.php?content=inc_projects.php&showproject=91) - This is the download link for Noesis, a very useful program for loading models and texture files, as well as exporting them into usable formats.
* [Noesis FMOD plugin](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Tools/Noesis%20Plugins/tex_MH1_apx.py) - As far as I'm aware, this comes with noesis naturally, but the plugin has been hosted just in case it isn't something that natively comes with Noesis.
* [Blender 2.79c](https://drive.google.com/file/d/1kL66seIIO7Gxw5wX-3vI_EduxTdUBUWI/view?usp=share_link) - [[Official Download Page](https://download.blender.org/release/Blender2.79/latest/)] 2.79c specifically due to the plugins used for importing the animations. On the official blender download page 2.79c is referred to as "blender-2.79-e045fe53f1b0".
* Blender Plugin: [Monster Hunter Frontier Importer](https://drive.google.com/file/d/1Hou-y6jR_Y1ylv7WKOxMLEqd6cY-wuCn/view?usp=share_link) - [[Github](https://github.com/AsteriskAmpersand/Monster-Hunter-Frontier-Importer)] - Used for importing the .fmod and .fskl files that ReFrontier extracts.
* [Free HyperKinetics](https://drive.google.com/file/d/16Go20MkupqZBgr91v7I1PHBZsyxulhPx/view?usp=share_link) - [[Github](https://github.com/AsteriskAmpersand/MHW-Free-HyperKinetics)] - [[Documentation](https://github.com/Ezekial711/MonsterHunterWorldModding/wiki/Free-Hyperkinetics-and-Independent-TIML-Works-Overview)] - Has a MHFU animation importing function that must be selected in the plugin installation window in blender.
> **EDITORS NOTE** _Hyperkinetics works for MHFU animations, MHFZ anims are usable but not supported due to .fmod and .fskl importers messing them up on import._

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/01_HyperKineticsMHFUAnimActivation.png)

 > This option is only compatible with 2.79c, and will not appear using 2.79. Needs a client restart after selecting to take effect, make sure to save your user settings beforehand.



***


# **Getting Started**

## ReFrontier

### File Extraction

Once you've downloaded the [ReFrontier](https://drive.google.com/file/d/1i-myskLFhboXhTLqILVDznNFPaOaJT2S/view?usp=share_link) executable, your first step would be locating the files you wish to extract the contents of. Dragging and dropping like so is usually enough for most files.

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



## Noesis Usage

### Model Previewing

[Noesis](https://richwhitehouse.com/index.php?content=inc_projects.php&showproject=91) as it turns out, comes with a plugin for reading .fmod files ReFrontier extracts.

The plugin should be located in the file directory `Noesis\Noesis\plugins\python`, which would be wherever you extracted the file for the original .zip file noesis was downloaded as.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/30_NoesisPluginLocation.png)

If this plugin is not present, download it from [this link](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Tools/Noesis%20Plugins/tex_MH1_apx.py).

If it works, you should be able to click on any .fmod files and load them into noesis. Noesis lacks the model editing features blender has, but in terms of loading in a model with the texture with a click of a button, its utility as a model previewer cannot be ignored.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/31_NoesisPluginUse.png)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/32_NoesisPluginUse2.png)

Just keep in mind that some models/textures the plugin struggles with properly rendering. Currently unknown as to why, but the model itself is fine, it just has issues reading the textures for whatever reason.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/33_NoesisPluginUse3_TextureIssues.png)

 In this case, the rendering issue can be circumvented by pressing F5 or clicking the golden orb icon with your mouse. 

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/34_NoesisPluginUse3_TextureIssues.png)

### Noesis Usage - Exporting

When exporting a model from Noesis, navigate to the "file" tab, and select the "export" option. 

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/35_NoesisPluginUse3_Exporting01.png)

From there, you can select various options which will carry over on export. By default `.fbx` is the file type used, but selecting that will reveal a drop down which has other file formats such as `.gltf` and `.dae`.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/36_NoesisPluginUse3_Exporting02.png)



# Importing into Blender

## Blender Plugin Installation

In order for Blender to be able to import .fmod and .fskl files, the [Monster Hunter Frontier Importer](https://drive.google.com/file/d/1Hou-y6jR_Y1ylv7WKOxMLEqd6cY-wuCn/view?usp=share_link) plugin is required. 

Here's how you can install said plugin;

Step 1: Select "User Preferences" under the 'file' tab in your main Blender window.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/37_Blender_PluginInstallation01.png)

Step 2: Once you are inside the User Preferences Window, Navigate to the "Add-ons" tab and select "Install Add-on from File".

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/38_Blender_PluginInstallation01.png)

Step 3: Select the `Monster-Hunter-Frontier-Importer.zip` file and click "Install Add-on from File". 

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/39_Blender_PluginInstallation01.png)

Step 4: Click on the checkbox next to your plugin that you just installed in order to activate it. Once activated, Save your User Settings. After saving, close and re-open your Blender application, this way the plugin will activate as intended.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/40_Blender_PluginInstallation01.png)

## Blender Plugin Usage

Alright. Once you have the plugin installed you should be able to see 3 new options in your "Import" selection. We're going to go over those new options in the order they're used during the model importing process.

Step 1: Select "MHF FMOD (.fmod)" from the Import tab, and import an `.fmod` file of your choice. For the sake of this guide I am using em080 (espinas) as an example.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/41_Blender_PluginUsage_01_FMOD.png)

If done successfully, you should see a model like the below image.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/42_Blender_PluginUsage_02_FMOD.png)

Step 2: Return to the Importing tab and select "MHF FSKL (.fskl)", and import the `.fskl` file found in the same folder as the `.fmod` you used earlier.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/43_Blender_PluginUsage_03_FSKL.png)

You should see some small dots and lines now. Those dots are called "Empties", and are currently unusable, for now.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/44_Blender_PluginUsage_04_FSKL.png)
![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/45_Blender_PluginUsage_05_FSKL_Select.png)

Step 3: Once again, return to the Importing tab and select the "MHF Converter (.fskl)" option. This is an edit done by Arturony to the original MHF-Importing plugin, automatically converting those Empties from earlier into a posable Armature you can use.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/46_Blender_PluginUsage_06_FCONVERT.png)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/47_Blender_PluginUsage_07_FCONVERT_Armature.png)

Step 4: Navigate to the "Outliner" window, and left-click each mesh one-by-one, parenting them to the armature.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/53_BlenderPluginUsage_13_OutlinerLocation.png) 
![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/48_Blender_PluginUsage_08_FCONVERT_Armature_Parent.png)

While parenting them to the armature, select the "Armature Deform -> With Empty Groups" option. This way the meshes will properly deform when the armature is being posed.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/49_Blender_PluginUsage_09_FCONVERT_Armature_EmptyGroup.png)

Step 5: Once your meshes are all parented, select the armature and enter it into "Pose Mode". Each bone here can be manipulated using your move, rotate and scale tools in Blender.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/54_Blender_PluginUsage_14_FCONVERT_Armature_PoseMenu.png)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/55_Blender_PluginUsage_15_FCONVERT_Armature_PoseMenu.png)

Step 6: Pose your model, have fun!

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/51_Blender_PluginUsage_11_FCONVERT_Armature_Posed.png)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/52_Blender_PluginUsage_12_FCONVERT_Armature_PosedRendered.png)



***
# ANYTHING BELOW IS A WORK IN PROGRESS
***

## Model Importing - Blender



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

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/03_DopeSheet.png)

 Selecting the Action Editor using the drop down.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/04_ActionEditor.png)

From there navigate over to the ![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/05_ActionEditorNew.png) and select your animations.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/06_ActionEditorAnimList.png)

## Animation Retention

A big issue that comes from saving a 2.79c file and opening it up later once you’re done, is that the animations that are not currently in use will be removed to save space. In order to retain the animations that were just imported, run the following script using a new file in the “Text Editor” editor window. When run, this will toggle every animation in the file to be a fake user. Otherwise, Blender will delete a majority of the animations when you save a non-2.79 blend file.

Also works on newer versions of blender 2.8+

________________________________________

`import bpy`
`from itertools import chain`

`for i in chain(bpy.data.actions):`
    `i.use_fake_user = True`

________________________________________
![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/07_TextEditorAnimRetention01.png)
![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/08_TextEditorAnimRetention02.png)
![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/09_TextEditorAnimRetention03.png)

## Some Animation Notes
* Most animation files will have their own little quirks with some things that are wrong. Most of these things are minor annoyances and can be fixed with a bit of rotation or scaling. 
* Bone.001 seems to be the root bone for most animations that have their translations intact.
* The actions are all labeled as FUAnim-XX/YYY; with XX being 00 or 01. 00 is mostly common animations, and 01 is mostly the monster-specific (aka fun) stuff. YYY simply denotes the number of the animation.
* Many animations don’t have root rotational data This is most evident in the turning animations, where the monsters don’t actually end up facing 90 degrees to the side. The older games used math in-game to turn the monsters, unlike the newer games using actual root rotation in the animations. 
* Not all of the location positions seem to be actually keyframed? When switching actions, if the monster has moved 5 feet forward during a run animation for example, swapping to an idle animation will have them still 5 feet forward rather than over the origin. This also happens with tail cut animations, where the tail will become “unrigged” for other actions. Annoying at worst, this can be fixed by selecting the rest position, applying it as the rest pose, and then selecting an action again. 

## Fixing Broken Animations

# Rotation Issues
In the case of a ‘broken animation’ with incorrect bone rotations such as:

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/10_BrokenAnimationsRotationIssues01.png)

First, select all of the bones of the skeleton in pose mode
 Then, in the graph editor, change the pivot to ‘2D Cursor’

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/11_BrokenAnimationsRotationIssues02GraphEditor.png)

Search only for ‘rotation’ so the graph editor only displays the X, Y, and Z Euler Rotation keyframes.
Click in the graph box once to focus on that window, then press A until all of the curves are highlighted yellow
Press S to scale, Y to lock to the Y-Axis, and type .66 to scale all of the keyframes by a factor of 2/3.

When done correctly, the animation should look like this. Congrats! Note that you’ll need to do this for any animation that seems broken in this way. The animations may still be jittery/shaky, this is due to file compression on older-gen games.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/12_BrokenAnimationsRotationIssues03Fix.png)

While all of these steps can be done in 2.79, these screenshots are from Blender 3. I’d recommend swapping to at least 2.8+ because they have better UI, and the plugin itself makes 2.79c a little unstable. Note that you won’t lose any data going to a higher version of blender.

# Scaling Issues

This is an example of a 'broken' animation due to incorrect scaling:

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/13_BrokenAnimationsScalingIssues01.png)

Step 1. Select every bone in pose mode
Step 2. Use box select (B) to unselect (hold middle click) the root bones
Step 3. Clear Scale with Alt+S or Translations with Alt+G
Step 4. Insert available keyframe (I) at frame 0
Note that some bones DO use scaling, the neck, and the chest here for example. To preserve them, be sure to deselect them before clearing the scalar keys. Keep in mind DO NOT delete the translations for root bones (the first five bones in the hierarchy). If deleted, your animation will be centered on the origin of the armature.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/14_BrokenAnimationsScalingIssues02.png)

 Yay, no more chicken neck and snail eyes!

### Model Processing

 Ok, so, you might have noticed at this point that there’s only a handful of meshes, but a lot of materials, right? Well, in short, these materials separate out different parts of a given mesh within 1 mesh type. If you’re wanting to condense the materials down from 60+ to less than ten, here’s a short guide on separating out the different meshes.
First, while in edit mode, use Ctrl+A, then P and select “By Material”.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/15_ModelProcessing01ByMaterial.png)

 Now you should have all your meshes separated by material! Don’t forget to unlink the extra materials in case there’s any stragglers. Keeping 1 material per mesh is good practice as it is. You can use Node groups to create synced materials across different texture sheets.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/16_ModelProcessing02ByMaterial.png)

### Textures

 When the textures are first extracted from the .pac file, they’re encoded using the “Indexed color 8-bit gamma integer” format, which applications like gimp hate. This leads to nasty artifacting in Alpha channels and the inability to decompose the image into RGB/A channels. 

![Image Example using Gimp as the program of choice](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/17_TexturesAlphaArtifacting01Gimp.png)
![Image Example using Paint.net as the program of choice](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/18_TexturesAlphaArtifacting02PaintNet.png)
![Image Example using Photoshop as the program of choice](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/19_TexturesAlphaArtifacting03Photoshop.png)

Left Image: Gimp | Middle Image: Paint.net | Right Image: Photoshop

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/20_TexturesAlphaArtifacting04GimpIndexedColor.png)
Top Image: Error when trying to decompose an "Indexed color" format image

 If you want to continue using Gimp, Instead of opening the image directly, make a canvas the same dimensions as the image (i.e. 512x512), drag the image into the file from file explorer, and directly export the image as a png. This results in the image being converted to a proper “RGB color 8-bit gamma integer” format. 
 This process works for RGB images but not RGBA images. If you want good Alpha channels, just use paint.net. Paint.net does not share these issues either, but for both its good practice to load the image in via dropping it into a layer instead of directly opening it. The important thing here is being able to convert the format into RGB(good), while directly opening the image opens it in an Indexed format (bad).

## Fixing Normal Map Textures

There are two types of NM, OpenGL and DirectX. The type of NM is determined by the direction on the Y axis the green channel intensity is coming from. OpenGL’s green channel comes from the north (Y+) while DirectX comes from the south (Y-). Frontier’s normal map textures are usually OpenGL, but sometimes are DirectX. Below are some examples on how to spot them.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/21_FixingNormalMaps01_Y_Axis.jpg)

If you’re wanting to use applications such as Blender that use OpenGL, just make sure the NM appears correct for its use case. The Green color channel of the normal map texture may need to be inverted to fit the correct use.

[>insert example of monsters using DirectX normal map textures, and how they appear once they’re inverted to the OpenGL format.]

Some monsters have some texture islands forcibly transformed (flipped and/or rotated at 90° increments) causing normal directions to be incorrect on these areas. 

Identified islands marked

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/22_FixingNormalMaps02_Islands.png)

Corresponding meshes shown in pink

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/23_FixingNormalMaps03_Islands.png)

Example of effect, light source at Z+. Notice the bottom-right area of the 3D cursor. Also notice the seam in the middle of the tail where the lighting appears inverted.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/24_FixingNormalMaps04_Bad_Y_Axis_BW.png)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/25_FixingNormalMaps05_Bad_Y_Axis_RGB.png)

After fixing the normal maps:

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/26_FixingNormalMaps06_Good_Y_Axis_BW.png)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/27_FixingNormalMaps07_Good_Y_Axis_RGB.png)

Comparing normal map textures;

Original:
![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/28_FixingNormalMaps08_Original_NormalMap.png)

Edited:
![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/29_FixingNormalMaps09_Edited_NormalMap.png)