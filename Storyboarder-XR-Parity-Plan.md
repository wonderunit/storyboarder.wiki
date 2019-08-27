- [ ] implement gui
```
GUI

  initialize
    load mesh
    set up state
    draw interface texture
    listen for event for object selection

  interact(u,v)
    get u,v and do appropriate thing 
    dispatch event if nec
    change mesh for state if nec
    draw ui texture if nec
```
- [ ] Select with grip
```
You should be able to select the objects with the grip button like before
```
- [ ] GPU picking
```
Gpu picking is needed for selecting posed characters
But if the interaction manager detects that the GPU picker got the GUI, 
  it should then perform a raycast to it can get the UV coords of the intersection
```
- [ ] Character attributes (height, head, morph targets)
- [ ] Object attributes (compare with express-xr line for line)
- [x] Bone helper highlight
- [ ] Implement room
- [ ] Mini mode
- [ ] Custom models
- [ ] Custom characters
- [ ] Custom environments
- [ ] Teleportation
- [ ] implement virtual camera
``` 
Currently, virtual camera updates every second unless user has selected it. 
It should only update on scene change, unless the user is near by the camera. Then update 1/sec
```
- [ ] Initialize view behind active camera
- [ ] Fix Objects Material
- [ ] Object dragging constrain bug
```
Everytime the constrain happens, it rotates the object around. I think the math is wrong somewhere
```
- [ ] implement lights
```
maybe lights shouldnt effect the scene?
```
- [ ] undo/redo
- [ ] cross-platform useGltf (pass the model name, but let useGltf determine how to load it from URL or file path depending on compile target)
- [ ] send back model, model changes, multi user?

before shipping:
- [ ] cleanup the old XR server
- [ ] remove old files (controller vs sgcontroller)