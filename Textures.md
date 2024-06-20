## Packed vs Unpacked
Importing provides the option to either use packed images in the Blender file or export the images to an external folder. Use the packed option to make the Blender file easier to share with others. Packed textures use more memory and will import slower. For stages, it's strongly recommended to leave image packing unchecked and specify a folder to generate PNG image files. Saving images to a folder will use less memory and import much faster due to Blender needing to create fewer copies of the image data.

## Editing Textures
xenoblade_blender currently does not provide any way to edit textures. Edit the model textures for wimdo models using [xc3_tex](https://github.com/ScanMountGoat/xc3_lib/releases). See the [README](https://github.com/ScanMountGoat/xc3_lib/tree/main/xc3_tex) for usage information.

xenoblade_blender will use the textures from the original wimdo file when exporting. Texture edits will need to be applied again after exporting.