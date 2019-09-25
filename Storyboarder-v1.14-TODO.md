- [ ] CHARLES: Renew Windows Certificate

**STORYBOARDER:**
- [ ] CHARLES: BUG: PDF Export aspect ratio is wrong
- [x] ERIC: Make it so the fader also fades the shot generator image
- [x] ERIC: Rename light layer to reference layer

**Shot Generator:**
- [ ]  CHARLES: More objects in the object library (environmental and props Object List)
- [x]  ERIC: Fix hostname/IP reporting (at least for VR)
- [x]  ERIC: Character rotation bug from XR
- [x]  ERIC: default bg color should be .9
- [x]  ERIC: BUG: add objects on 2nd camera 
- [x]  ERIC: Make fog a setting
- [x] ERIC: re: reference layer opacity, if there is a shot generator image, we should set it to 100%
- [x]  ERIC: link to "how to create custom objects" next to custom 3d object file picker (design: circle with ? in it)

**XR:**
- [ ] CHARLES: Standardize colors: specifically the purple
- [ ] CHARLES: Camera and Light objects should be emissive
- [ ] CHARLES: Write script for help and have it recorded
- [ ] VLAD: Implement IK 
- [ ] ARTTU: help
- [x] ERIC: Sound
- [x] ERIC: MINIMODE: audio diminish?
- [x] ERIC: MINIMODE: lights multiply distance and intensity by scale?
- [x] ERIC: Undo / Redo (buttons on right-hand controller)
- [x] ERIC: Object attributes (compare with express-xr line-for-line)
- [x] ERIC: Flip controller model for right hand
- [x] ERIC: Catch errors in model loading and handle, don't need to report to artist
- [x] VLAD: BUG: constraint bug (happens reliably in minimode)
- [x] ARTTU: BUG: Morph target index is wrong for skinny and muscular when sent back to SG
- [x] ARTTU: BUG: GUI Camera FOV is inverted when it's sent back to SG
- [x] ERIC: BUG: In VR, When you exit VR, you can no longer re-enter vr without refresh.
- [x] ARTTU: BUG: if you delete a character the bones helper will go away forever. (vlad posted code how to fix this)
- [x] ARTTU: Implement GUI
- [x] VLAD: function to drop object (object or character) to floor or other object
- [x] VLAD: in drop object, make sure it also works while in constrain mode

**Before shipping:**
- [ ] ERIC: cleanup the old XR server
- [ ] ERIC: only one XR server, at :1234
- [ ] ERIC: remove old files (controller vs sgcontroller)

Future 
- [ ] ERIC: SG - new outline code. (it fixes some empty spaces)
- [ ] Implement Image type
- [ ] SG: react-three-fiber
  - [ ] cross-platform useGltf (pass the model name, but let useGltf determine how to load it from URL or file path depending on compile target)
- [ ] SG: Image type
- [ ] Multiuser
