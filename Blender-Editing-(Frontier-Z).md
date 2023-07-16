Previous Article: [Blender Importing](https://github.com/The1andonlyDarto/MHAssetInfo/wiki/Blender-Importing-(Frontier-Z))

# Blender Editing

## Mesh Seperation

Starting out, your Frontier models are going to be joined in odd ways. In order to separate them out, you first need to select your object you want to edit.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/56_Blender_Editing_MeshSeperation_01.png)

Then enter edit mode, 

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/57_Blender_Editing_MeshSeperation_02.png)

and press "P". Once you press "P" a menu will appear with 3 different options. Select "Separate by Material".

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/58_Blender_Editing_MeshSeperation_03.png)

Looks like everything separated out into their own objects, seeing as they're all highlighted with a deep orange color now. From here, exit edit mode.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/59_Blender_Editing_MeshSeperation_04.png)

Here's what the act of separation looks like in the Outliner window. Note how the separated meshes retain the same name as its parent mesh, but add numbers on the end to avoid using identical names.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/60_Blender_Editing_MeshSeperation_05.png)
![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/61_Blender_Editing_MeshSeperation_06.png)

***

Just in case you don't want to do it manually, here are 2 scripts Pitt worked on that automatically separate these meshes, and the the latter will merge similar materials together that use the same textures.

In order to use them, load the script into the Text Editor window in blender and select "Run Script".

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/95_Blender_MeshSeperation_Script.png)

No Merge Script: [Download](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Tools/MHFZ%20Tools/Frontier_MatNoMerge.txt)

Merge Script: [Download](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Tools/MHFZ%20Tools/Frontier_MatMerge.txt)

***

## Tail Reattachment Surgery

All monsters with severable tails load in with them severed. This is incredibly inconvenient, but there is a way to re-attach them.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/62_Blender_Editing_TailSurgery_01.png)
![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/63_Blender_Editing_TailSurgery_02.png)

First, select the armature object, and select the armature tab in the Properties window, as shown.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/64_Blender_Editing_TailSurgery_03_Menu.png)

Then select the "Names" checkbox under the display tab.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/65_Blender_Editing_TailSurgery_04_Menu.png)

This will allow you to see the names of an armature's bones using the model viewer.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/66_Blender_Editing_TailSurgery_05_BoneNames.png)

From here, navigate to the Outliner window and open up the bone parent/child hierarchy until you find the bones used on the tail.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/67_Blender_Editing_TailSurgery_06_BoneChildren.png)

You may notice, there are 3 extra bones at the bottom here, parented under the Armature bone. These belong to the severed tail, which is currently inside Espinas's body.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/68_Blender_Editing_TailSurgery_07_BoneChildren.png)

From here, we begin the re-attachment process. While the Armature Object is selected, navigate to the model viewing window and switch to "Pose" mode.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/69_Blender_Editing_TailSurgery_08_PoseMode.png)

Select the first bone of the severed tail (In this case, Bone.045). From here, navigate to the Properties window again, select the Bone Constraint tab, and select "Add Bone Constraint".

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/71_Blender_Editing_TailSurgery_10_BoneConstraint.png)

From here, begin with selecting "Copy Location". "Copy Rotation" and "Copy Scale" will be applied afterwards.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/70_Blender_Editing_TailSurgery_09_BoneConstraint.png)

Here's what a Bone Constraint modifier looks like. You won't need to make any changes aside from the parent object, which would be that box icon right there.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/72_Blender_Editing_TailSurgery_11_BoneConstraint.png)

Select the name for the Armature, which would be "Armature.001" in this case.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/73_Blender_Editing_TailSurgery_12_BoneConstraint.png)

Then, select the bone you want to be constrained to. In order to keep the tail synced, select "Bone.042".

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/74_Blender_Editing_TailSurgery_13_BoneConstraint.png)

From here, add the other two modifiers, "Copy Rotation" and "Copy Scale". To speed things up, you can hover over the previous variable lines with your mouse and copy their contents using Ctrl C into the other fields for these new modifiers.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/75_Blender_Editing_TailSurgery_14_BoneConstraint.png)

Once you've done this to all 3 tail bones respectively, it syncs up with the main body armature! Voilà!

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/76_Blender_Editing_TailSurgery_15_BoneConstraint.png)

## Emission Materials

The importer for Frontier models makes no distinction between regular solid materials, and ones that should be glowing. You can easily identify textures used as an emission by their distinctive black background, with colored detailing on top. Usually lacking of any alpha channel, editing is required for it to look right in blender.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/77_Blender_Editing_EmissionMat_01.png)

Here's what the material node setup looks like by default. We're going to edit it to better work for an emission texture.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/78_Blender_Editing_EmissionMat_02.png)

Here's a simple setup that works better. You may note how the Emission Shader node is added to the Principled BSDF node output before being sent through the Mix shader node for transparency. Since the original texture had no alpha channel, you can use the RGB texture as a mask for the transparency Mix shader.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/79_Blender_Editing_EmissionMat_03.png)

Without any additional edits, here's how the model appears. Good, but the color is lacking in strength. Lets fix that.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/80_Blender_Editing_EmissionMat_04.png)

Going back to the Texture node, click the "Color" tab, and select "Non-Color Data" as your color option.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/81_Blender_Editing_EmissionMat_05.png)

See how those colors pop? Looks much closer to how they appear in-game.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/82_Blender_Editing_EmissionMat_06.png)

## Eye Emissions.

This is a personal thing I enjoy doing, since it helps with the way they look in blender. First, lets identify the object that contains the eye mesh - in this case it's Espinas's head.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/84_Blender_EyeEmission_01.png)

From here, select the mesh of the eye. Vertex, edge or face selection work for this.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/85_Blender_EyeEmission_02.png)

Then press Ctrl + L. This will automatically select any geometry attached to what you've selected. 

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/86_Blender_EyeEmission_03.png)

Make sure you've selected both eyes, and press "P" once again, this time selecting "Separate by Selection"

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/88_Blender_EyeEmission_05.png)

In order to make sure its material is kept unique from the mesh you just separated it from, go into the material window and click the number next to its name right here. This will assign a copy of that material to the mesh you currently have selected.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/89_Blender_EyeEmission_06.png)

From here, quickly edit the node setup to something like this. That little yellow dot there is called a "Reroute". Very handy for cleaning up node setups.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/90_Blender_EyeEmission_07.png)

And Presto! Glowing Eyes!

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/91_Blender_EyeEmission_08.png)

The glowing effect isn't going to look very good in your default material viewing mode. Quick fix coming right up.

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/93_Blender_EyeEmission_10.png)

Click on the Viewport Shading tab and select "Rendered".

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/92_Blender_EyeEmission_09.png)

Aaaand there we go! Looking good!

![](https://github.com/The1andonlyDarto/MHAssetInfo/blob/main/Images/MHFZ_Guide/94_Blender_EyeEmission_11.png)