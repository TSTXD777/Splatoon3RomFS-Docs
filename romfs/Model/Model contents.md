All files here follow the schema `{typePrefix}_{filename}.bfres.zs`

TODO reformat this page as it was done in a hurry

This folder contains the 3Dmodels, textures, bones, animations

BFRES File structure:

rootfile
- Models (subfolder)
	- 3D Model
		- Objects (subfolder)
			- Mesh
		- Materials (subfolder)
			- Material
		- Skeleton (subfolder)
			- Root Bone
				- Children Bones
- Textures (subfolder)
	- 2D Textures
- Animations (subfolder)
- Embedded Files (subfolder)

It is recommended to only have a single material per object.

TODO Create file explaining the Materials' Parameters, Render Info, Shader Options, and User Data (These are specific to Splatoon 3's Hoian_Uber shader)