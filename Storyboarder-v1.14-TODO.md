- [ ] CHARLES: Renew Windows Certificate

**STORYBOARDER:**
- [ ] ERIC: Make it so the fader also fades the shot generator image
- [ ] ERIC: Rename light layer to reference layer
- [ ] CHARLES: BUG: PDF Export aspect ratio is wrong

**Shot Generator:**
- [ ]  ERIC: Character rotation bug from XR
- [x]  ERIC: default bg color should be .9
- [x]  ERIC: BUG: add objects on 2nd camera 
- [ ]  ERIC: Make fog a setting
- [ ]  CHARLES: More objects in the object library (environmental and props Object List)
- [x]  ERIC: Fix hostname/IP reporting (at least for VR)

**XR:**
- [ ] CHARLES: Standardize colors: specifically the purple
- [ ] CHARLES: Camera and Light objects should be emissive
- [ ] CHARLES: Write script for help and have it recorded
- [x] ERIC: Flip controller model for right hand
- [x] ERIC: Catch errors in model loading and handle, don't need to report to artist
- [ ] VLAD: BUG: constraint bug (happens reliably in minimode)
- [ ] VLAD: function to drop object (object or character) to floor or other object
- [ ] VLAD: Implement IK 
- [ ] ARTTU: BUG: if you delete a character the bones helper will go away forever. (vlad posted code how to fix this)
- [ ] ARTTU: Implement GUI
- [ ] ARTTU: BUG: Morph target index is wrong for skinny and muscular when sent back to SG
- [ ] ARTTU: BUG: GUI Camera FOV is inverted when it's sent back to SG
- [ ] ARTTU: help
- [x] ERIC: Sound
- [x] ERIC: MINIMODE: audio diminish?
- [x] ERIC: MINIMODE: lights multiply distance and intensity by scale?
- [x] ERIC: Undo / Redo (buttons on right-hand controller)
- [x] ERIC: Object attributes (compare with express-xr line-for-line)

**Before shipping:**
- [ ] ERIC: cleanup the old XR server
- [ ] ERIC: remove old files (controller vs sgcontroller)

Future 
- [ ] ERIC: SG - new outline code. (it fixes some empty spaces)
- [ ] Implement Image type
- [ ] SG: react-three-fiber
  - [ ] cross-platform useGltf (pass the model name, but let useGltf determine how to load it from URL or file path depending on compile target)
- [ ] SG: Image type
- [ ] Multiuser
