- [ ] Renew Windows Certificate

STORYBOARDER:
- [ ] Rename light layer to reference layer
- [ ] Make it so the fader also fades the shot generator image
- [ ] BUG: PDF Export aspect ratio is wrong

Shot Generator:
- [ ]  BUG: add objects on 2nd camera 
- [ ]  new outline code. (it fixes some empty spaces)
- [ ]  More objects in the object library (environmental and props Object List)
- [ ]  Fix hostname/IP reporting (at least for VR)

XR:
- [ ] BUG: Morph target index is wrong for skinny and muscular when sent back to SG
- [ ] BUG: GUI Camera FOV is inverted when it's sent back to SG
- [ ] Standardize colors: specifically the purple
- [ ] MINIMODE: audio diminish?
- [ ] MINIMODE: lights multiply distance and intensity by scale?
- [ ] BUG: constraint bug
- [ ] Camera and Light objects should be emissive
- [ ] BUG: if you delete a character the bones helper will go away forever.
- [ ] Object attributes (compare with express-xr line-for-line)
- [ ] Preloader: load scene assets, present to artist when ready
- [ ] Sound
- [ ] Undo / Redo (buttons on right-hand controller)
- [ ] Implement lights
- [ ] Implement GUI
- [ ] Catch errors in model loading and handle, report to artist
- [ ] help

Before shipping
- [ ] cleanup the old XR server
- [ ] remove old files (controller vs sgcontroller)

Future 
- [ ] Implement IK 
- [ ] Implement Image type
- [ ] SG: react-three-fiber
  - [ ] cross-platform useGltf (pass the model name, but let useGltf determine how to load it from URL or file path depending on compile target)
- [ ] SG: Image type
- [ ] Multiuser
- [ ] drop object to floor-ish