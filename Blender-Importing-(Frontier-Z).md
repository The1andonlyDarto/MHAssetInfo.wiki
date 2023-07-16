Previous Article: [Getting Started](https://github.com/The1andonlyDarto/MHAssetInfo/wiki/Getting-Started-(Frontier-Z)#getting-started)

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

Next Article: [Blender Editing](https://github.com/The1andonlyDarto/MHAssetInfo/wiki/Blender-Editing-(Frontier-Z))
