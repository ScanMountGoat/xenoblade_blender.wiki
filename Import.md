## Xenoblade Animation (.mot)
Import all animations from the selected .mot file. Import the wimdo model first and make sure the armature is selected. A separate action will be created for all the file's animations. The action can be selected by selecting the armature and then choosing an action from the dropdown in the Action Editor.

## Xenoblade Model (.wimdo)
Import all models from all of the selected .wimdo files. The corresponding .wismt and .chr or .arc files should be in the same folder. Make sure to select the appropriate game version to ensure that materials can assign the appropriate channels to the principled BSDF based on the decompiled shader data. 

## Xenoblade Map (.wismhd)
Import all the models from a .wismhd file. The corresponding .wismda file should be in the same folder. Map files can use a lot of temporary memory while importing due decoding all the image textures. Packing textures on import may require 16-32 GB of system memory for best performance. Specify an image folder and leave texture packing unchecked for better performance and memory usage.

## Xenoblade Model (.camdo)
Import all models from all of the selected Xenoblade Chronicles X .camdo files. The corresponding .casmt and .hkt files should be in the same folder to properly import textures and bones.
