There are three types of custom 3d objects: 

* Objects (Static objects)
* Characters (Objects with bone structure, ie: human, dog, cat, etc.)
* Environments (Single static object used for the environment: Room, City Block, Cave, Tunnel)

Format: GLB. 

Specs / Guidelines

Notes on importing models you downloaded from the internet: Unfortunately, 3D models aren't like 


Design considerations:

Exporting from Blender




1unit = 1m

apply scale and rotation to objects

check normals - recalculate outside if inverted

bevel edges: 0.004 so outline shows up

delete camera and lights

merge into one object: apply modifiers and join

Export GLTF format: GLB Selected Objects Apply Modifiers +Y Up

