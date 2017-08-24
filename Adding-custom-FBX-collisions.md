Since URoboSim currently ignores mesh collision tags in the URDF, it is relying on UE4 to generate collisions when the mesh is imported. Most of the time this works out fine but if for example you have a mesh of a wheel, the collision that UE4 generates will likely not be insufficient. In this case one needs to add a custom collision shape to the wheel's fbx. This is how it was done for the pr2's wheel with Blender.

1. File->Import->FBX, select pr2's wheel fbx file
2. Create->Cylinder
3. Rename the cylinder to UCX_wheel_M_mod. It has to follow this naming convention of UCX_[name of imported fbx].
4. Reshape the UCX_wheel_M_mod to be the desired shape for collisions.
5. Save and export

To verify:
Drag the FBX into UE4 and double click on it to open the FBX editor window. Click on Collision->Simple collision and you should see a green outline of the newly added custom collision.


