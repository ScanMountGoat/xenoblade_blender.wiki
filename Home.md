Welcome to the xenoblade_blender wiki!

## Export
### Xenoblade Model (.wimdo)
Exports the currently selected armature and meshes as a .wimdo model. The path for the original .wimdo model is required to allow for preserving model data that can't be generated yet on export. This feature is very experimental and will not work properly for all models yet. A number of skinned and static meshes from Xenoblade 2 and Xenoblade 3 have already been successfully exported to work in game. Some models may require importing all meshes for exporting to work properly. Please mention the file path of the original .wimdo file when reporting issues to aid in debugging.

## Images
Importing provides the option to either use packed images in the Blender file or export the images to an external folder. Use the packed option to make the Blender file easier to share with others. Packed textures use more memory and will import slower. For stages, it's strongly recommended to leave image packing unchecked and specify a folder to generate PNG image files. Saving images to a folder will use less memory and import much faster.

## Materials
xenoblade_blender creates Blender materials for each of the materials in an imported model or map. This includes assigning materials to the appropriate Blender Principled BSDF inputs and splitting and assigning individual RGBA channels. Channel splitting requires the texture to have assignment information in the shader database. xenoblade_blender will also generate nodes to split and assign the RGBA channels for textures with assignment information in the shader database. 

Some generated Blender materials may contain unconnected texture nodes that are present in the material but don't contain enough information in the database to create Blender material nodes. These textures are likely still used in game and will need to be assigned manually in Blender's Shader Editor.

Make sure to select the appropriate game version in the drop down when importing for best results. If the model isn't found in the selected game database, the generated materials will assign textures based on their usage. This can usually correctly identify color, normal, and alpha maps but will not work for parameters like roughness.