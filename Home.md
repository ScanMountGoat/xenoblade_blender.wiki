Welcome to the xenoblade_blender wiki!

## Import
### Xenoblade Animation (.mot)
Imports all animations from the selected .mot file. Import the wimdo model first and make sure the armature is selected. A separate action will be created for all the file's animations. The action can be selected by selecting the armature and then choosing an action from the dropdown in the Action Editor.

### Xenoblade Model (.wimdo)
Imports all models from all of the selected .wimdo files. The corresponding .wismt and .chr or .arc files should be in the same folder. Make sure to select the appropriate game version to ensure that materials can assign the appropriate channels to the principled BSDF based on the decompiled shader data. 

### Xenoblade Map (.wismhd)
Imports all the models from a .wismhd file. The corresponding .wismda file should be in the same folder. Map files can use a lot of temporary memory while importing due decoding all the image textures. Packing textures on import may require 16-32 GB of system memory for best performance. Specify an image folder and leave texture packing unchecked for better performance and memory usage.

### Xenoblade Model (.camdo)
Imports all models from all of the selected Xenoblade Chronicles X .camdo files. The corresponding .casmt files should be in the same folder.

## Export
### Xenoblade Model (.wimdo)
Exports the currently selected armature and meshes as a .wimdo model. The path for the original .wimdo model is required to allow for preserving model data that can't be generated yet on export. This feature is very experimental and will not work properly for all models yet. A number of skinned and static meshes from Xenoblade 2 and Xenoblade 3 have already been successfully exported to work in game. Some models may require importing all meshes for exporting to work properly. Please mention the file path of the original .wimdo file when reporting issues to aid in debugging.

## Images
Importing provides the option to either use packed images in the Blender file or export the images to an external folder. Use the packed option to make the Blender file easier to share with others. Packed textures use more memory and will import slower. For stages, it's strongly recommended to leave image packing unchecked and specify a folder to generate PNG image files. Saving images to a folder will use less memory and import much faster.

## Materials
xenoblade_blender creates Blender materials for each of the materials in an imported model or map. This includes assigning materials to the appropriate Blender Principled BSDF inputs and splitting and assigning individual RGBA channels. Channel splitting requires the texture to have assignment information in the shader database. xenoblade_blender will also generate nodes to split and assign the RGBA channels for textures with assignment information in the shader database. 

Some generated Blender materials may contain unconnected texture nodes that are present in the material but don't contain enough information in the database to create Blender material nodes. These textures are likely still used in game and will need to be assigned manually in Blender's Shader Editor.

Make sure to select the appropriate game version in the drop down when importing for best results. If the model isn't found in the selected game database, the generated materials will assign textures based on their usage. This can usually correctly identify color, normal, and alpha maps but will not work for parameters like roughness.