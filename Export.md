## Xenoblade Model (.wimdo)
Exports the currently selected armature and meshes as a .wimdo model. 

The path for the original .wimdo model is required to allow for preserving model data that can't be generated yet on export. Newer versions of the addon store the path used for importing in an `original_wimdo` custom property for the armature on import to avoid needing to specify it for each export operation.

### Useful Tools
Edit the model textures in the .wimdo model using [xc3_tex](https://github.com/ScanMountGoat/xc3_lib/releases). See the material node groups in Blender for which channels of each texture are used for outputs like specular or metallic.

Use [xc3_viewer](https://github.com/ScanMountGoat/xc3_lib/releases) for quickly previewing models before testing in game. Make sure to set the appropriate shader database to preview material texture assignments.

### Skin Weights
The model format has a limit of 4 weights per vertex. This can be enforced in Blender using Mesh > Weights > Limit Total in Edit Mode. Weights will be normalized on export, so there is no need to normalize weights within Blender.

### Mesh Naming
Blender meshes are assigned the index of the original mesh in the .wimdo model on import. The addon uses these indices to assign undocumented fields from the original mesh at that index on export. This can reduce the risk of crashes in game after exporting. If this behavior is not desired, simply delete the prefix from the mesh name in Blender. The values after the prefix like the material name are ignored, so names like "0" are equivalent to "0.body" for exporting.

### Updating Models
Updating a model export to use a newer version xenoblade_blender version will typically only require updating the addon and then exporting the scene again. If the Blender scene has been lost or is no longer compatible with the latest addon version, import the exported wimdo with the latest version and export again using the wimdo export file as the original wimdo path. This will preserve as much of the data as possible while still applying any new improvements or fixes from the latest version of the addon. Make sure the original .arc or .chr file is in the same folder.

### Limitations
This feature is experimental and may not work properly for all models. Please mention the file path of the original .wimdo file when reporting issues to aid in debugging.

Xenoblade 3 models are missing additional mesh passes using the default import settings, so exported models will not have the transition wipe effect used on the character menu. Not including _speff meshes doesn't appear to have any negative impact on gameplay.

Materials cannot be edited in any way due to materials being linked to compiled shader code. Each mesh in Blender should have an assigned material with the name of an existing material from the imported model.

Skeleton edits are not supported like transforming, adding, or deleting bones.

The armature's rotation is not applied on export. When parenting new meshes, zero the rotation on the armature, parent the mesh, apply any transforms on the mesh, and set the armature rotation back to 90 degrees. This will be simplified in a future release.

Meshes should be split by material since meshes can only have a single material in game. Meshes should be split by UVs or any additional attributes like normals. All meshes should consist only of triangles. All transforms and all modifiers other than the armature modifier should be applied before exporting. These limitations will be handled automatically in a future release.