Welcome to the xenoblade_blender wiki!

## Import
### Xenoblade Animation (.mot)
Imports all animations from the selected .mot file. Import the wimdo model first and make sure the armature is selected. A separate action will be created for all the file's animations. The action can be selected by selecting the armature and then choosing an action from the dropdown in the Action Editor.

### Xenoblade Model (.wimdo)
Imports all models from a .wimdo file. The corresponding .wismt and .chr or .arc files should be in the same folder. Make sure to select the appropriate game version to ensure that materials can assign the appropriate channels to the principled BSDF based on the decompiled shader data. If the model isn't found in the selected game database, the generated materials will assign textures based on their usage. This can usually correctly identify color, normal, and alpha maps but will not work for parameters like roughness.

### Xenoblade Map (.wismhd)
Imports all the models from a .wismhd file. The corresponding .wismda file should be in the same folder. Map files can use a lot of temporary memory while importing due decoding all the image textures. It's recommended to have 16-32 GB of system memory for best performance. Systems with 8 GB should still work but may experience very slow import times for larger maps. This should hopefully be improved somewhat in future releases. 