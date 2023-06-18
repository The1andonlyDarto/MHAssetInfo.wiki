# Guide Credits

# Required Files
* extract-rise-pak.bat - [[Source Download](https://github.com/mhvuze/MonsterHunterRiseModding/raw/main/files/extract-rise-pak.zip)] - Batch file for unpacking pak files. Place anywhere, then drag a .pak file onto the .bat file. The latest version of RETool and the list file will be downloaded automatically. [Use this for the Game Pass PC version.](https://github.com/mhvuze/MonsterHunterRiseModding/raw/main/files/extract-rise-pak-gamepass.zip)
* RE Tool - [[Source Download](https://github.com/mhvuze/MonsterHunterRiseModding/raw/main/files/REtool.exe)] - Tool for unpacking .pak containers. Requires [mhrisePC.list](https://github.com/mhvuze/MonsterHunterRiseModding/blob/main/files/mhrisePC.list) file. This link is a custom version of RE Tool with pak and quest file decryption support by dtlnor.
* mhrisePC.list - [[Source Download](https://github.com/mhvuze/MonsterHunterRiseModding/blob/main/files/mhrisePC.list)] - Up to date file list for use with RE Tool. Updated for Sunbreak. See [Rise Modding Wiki](https://github.com/mhvuze/MonsterHunterRiseModding/wiki/Extracting-Game-Files-(PC)) for how to unpack .pak files using a list file.
* Noesis - [Official Download Page](https://richwhitehouse.com/index.php?content=inc_projects.php&showproject=91)
* RE Mesh Noesis Plugin - [[Github](https://github.com/alphazolam/fmt_RE_MESH-Noesis-Plugin)] - A plugin for Noesis that allows for importing and exporting of Monster Hunter Rise mesh files (.mesh.2008058288).
* Blender - [[Latest Download](https://www.blender.org/download/)]






# Getting Started - File Extraction
game files lol - Siroos your shit goes here


# Asset Processing - Noesis
Noesis is the main program we will be using for the first step in the process. To set up, first head over to your noesis plugin directory to install the RE Mesh Noesis plugin. The file directory for it is in `Noesis\Noesis\plugins\python`, which is relative to where you first extracted/installed the file for the original .zip file Noesis was downloaded as.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/01_NoesisPluginInstallation.png)

Alright, with the plugin installation out of the way, lets get on with loading up a model from Sunbreak. Malzeno should do well as an example. Once you've located the .mesh.2109148288 file you want to load, double click on it and this menu will appear. Make sure the checkbox for "Load Textures" is selected before clicking "Load".

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/02_Noesis_ModelLoading01_LoadTextures.png)

Now you should see your model loaded in with some textures as well. 

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/03_Noesis_ModelLoading02.png)

There's gonna be some heavy contrast with the lighting in Noesis, if you dislike the way it looks you can select the golden orb or press F5 to brighten things up a bit.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/04_Noesis_ModelLoading03_TextureToggle.png)

If you want to see the armature/skeleton of a given model, click the red skeleton button or press F6 and it'll show you how the bones of the model are connected.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/05_Noesis_ModelLoading04_ArmatureToggle.png)

## Noesis Graphical Rendering Issue

If you load in the model using the following preset (Load textures `and` Convert textures selected), it will lead to some unexpected results.
![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/06_Noesis_ModelLoading06ConvertTextures_LoadTextures.png)

And before you ask, no clicking the golden orb or pressing F5 does not help.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/07_Noesis_ModelLoading07ConvertTextures_LoadTextures_Issue.png)

## Noesis Animation Loading

Going back to the initial window you see when selecting a .mesh file, before clicking "load" you can select animations to load alongside the model. 

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/22_Noesis_AnimLoading07_Start.png)

Starting from the initial folder the .mesh file was located in, lets back out of this directory to the folder this folder is in.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/08_Noesis_AnimLoading01_DirectoryNav.png)

From here, you can see the "mod" and "mot" folders. The animation files for monsters are in the "mot" folder, so lets select that.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/09_Noesis_AnimLoading02_DirectoryNav.png)

From here, select a .motlist.528 file and it will show you all the selectable animations in that given file, as well as their length and if it is a looping animation or not.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/10_Noesis_AnimLoading03_DirectoryNav.png)

Once you've selected the animations you want to load, select "OK".

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/12_Noesis_AnimLoading04_AnimLoading.png)

And from there, select "Load" to load the mesh, animation and textures into Noesis at the same time.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/13_Noesis_AnimLoading05_AnimLoading.png)

Tah-dah!! Malzeno posing for the camera! As you can see, there is a animation player in the window preview now, which allows you to play, pause, and speedup or slow down the animation.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/14_Noesis_AnimLoading06_AnimLoaded.png)

## Exporting Models, Animations and Textures from Noesis

### Models/Animations
Alright, so now that you've got what you came for, you want to export it to use it in another program right? Well, Noesis lets you export what you've loaded into the preview window by accessing this menu here:

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/15_Noesis_ModelExporting01.png)

Once this menu is opened it looks something like this. You'll have the option to select the 3d model type your model will export as, in this example we're using .FBX, but other file types such as .GLTF are also usable through Noesis. 

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/16_Noesis_ModelExporting02_FBX.png)

### Textures

Alright, so now that the model is exported, you probably the texture to go along with it right? Well, thankfully once again Noesis has you covered. Right clicking an image file, such as this .tex.28, allows you to select the option to export the file. 

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/23_Noesis_SingleTextureConversion01_Selection.png)

From here you're given a large amount of different image file types you can export the file as. I prefer .png personally, but some people make use of .tga, its ultimately up to your personal preference or whatever program's preference you're forced to use :)

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/24_Noesis_SingleTextureConversion02_Options.png)

Alternatively, if you're sick and tired of needing to manually export individual files over and over, I highly recommend using Noesis's batch export process right here.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/17_Noesis_BatchTextureConversion01.png)

The following menu can be a little confusing at first, but I'll save you the grief of needing to manually open a folder for every single image file you convert, so just delete that blue highlighted part of that code line. From there, select "Folder batch" to specify which folder you want Noesis to batch convert the image files from.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/18_Noesis_BatchTextureConversion02_Preset.png) 

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/19_Noesis_BatchTextureConversion03_FolderSelection.png)

Then from there, just click export and you're now the proud owner of a handful of perfectly useable image files.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHSB_Guide/20_Noesis_BatchTextureConversion04_Execution.png)




## 
