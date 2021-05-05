To start editing visemes you will need to have a **Face Position List** component and a **Skinned Mesh Renderer** component. This is for deforming the face and saving the positions. The editor window will have to be open to access the saving button.
## Creating Visemes
In the editor window, select the viseme that you wish to edit, once you have selected it, the mesh should change to the current saved state of that viseme.
From here you will be able to adjust the meshes blend shapes to however you please and then press save. This is saved to the face position list. 
## Faces and Mouths
Above the viseme letter there is a drop down to change from editing mouth shapes to face shapes. The face shapes are the shames of the emotions the avatar will make when a response from the tone analyser comes back. 
## Splitting The Face
Under the apply button you have the blend regions, these are different regions of the face that are split up so that you can edit one without the others being effected. For example, setting a mouth position that effects the eyes does not move the eyes in the final composition. (This may be changed in the future with a layering approach instead).
