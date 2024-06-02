## Xenoblade Model (.wimdo)
Exports the currently selected armature and meshes as a .wimdo model. The path for the original .wimdo model is required to allow for preserving model data that can't be generated yet on export. 

### Skin Weights
The model format has a limit of 4 weights per vertex. This can be enforced in Blender using Mesh > Weights > Limit Total in Edit Mode. Weights will be normalized on export, so there is no need to normalize weights within Blender.

### Meshes
Meshes should be split by material since meshes can only have a single material in game. Meshes should be split by UVs or any additional attributes like normals. All meshes should consist only of triangles. All transforms should and all modifiers other than the armature modifier should be applied before exporting. These limitations will be handled automatically in a future release.

### Mesh Naming
Blender meshes are assigned the index of the original mesh in the .wimdo model on import. The addon uses these indices to assign undocumented fields from the original mesh at that index on export. This can reduce the risk of crashes in game after exporting. If this behavior is not desired, simply delete the prefix from the mesh name in Blender. The values after the prefix like the material name are ignored, so names like "0" are equivalent to "0.body" for exporting.

### Updating Models
Updating a model export to use a newer addon version will typically only require updating the addon and then exporting the scene again. If the Blender scene has been lost or is no longer compatible with the latest addon version, import the exported wimdo with the latest version and export again using the wimdo export file as the original wimdo path. This will preserve as much of the data as possible while still applying any new improvements or fixes from the latest version of the addon. Make sure the original .arc or .chr file is in the same folder.

### Limitations
This feature is very experimental and will not work properly for all models yet. A number of skinned and static meshes from Xenoblade 2 and Xenoblade 3 have already been successfully exported to work in game. Please mention the file path of the original .wimdo file when reporting issues to aid in debugging.

Some models may require importing all meshes for exporting to work properly. Some character costume models for Xenoblade 3 will cause massive FPS issues in game. These issues will hopefully be resolved for the next release.
