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
- [x] ERIC: Warn before closing if changes received from XR have not been saved
- [x] ERIC: SG - new outline code. (it fixes some empty spaces)

**XR:**
- [x] ERIC: executable size too large: vendor three files
- [ ] ERIC: Custom WebXR Enter Button
- [ ] ERIC: Wait for Characters to complete rendering before allowing user to enter XR
- [ ] VLAD: IK: Scaling a custom character causes bug: 
```Uncaught TypeError: Cannot read property 'parent' of null
    at IKHelper.updatePoleTarget [as updatePoleTargets] (use-interactions-manager.js:312)
    at IKHelper.deselectControlPoint (IkHelper.js:109)
    at onDragControlPointExit (use-interactions-manager.js:955)
    at Interpreter.exec (interpreter.ts:675)
    at Interpreter.execute (interpreter.ts:218)
    at Interpreter.update (interpreter.ts:238)
    at interpreter.ts:488
    at Scheduler.process (scheduler.ts:62)
    at Scheduler.schedule (scheduler.ts:46)
    at Interpreter.send (interpreter.ts:485)
```

- [ ] VLAD: IK: end targets move when moving the hips around, they shouldn't
- [ ] VLAD: IK: the pole targets seem to be saved in the wrong order. when I switch between characters, the elbow pole targets become the knees.
- [ ] CHARLES: GUI: New Icons
- [x] CHARLES: Standardize colors: specifically the purple
- [x] CHARLES: Camera and Light objects should be emissive
- [x] VLAD: Implement IK 
- [x] ARTTU: GUI: Height limits for child and baby characters should be different (Baby becomes too large)
- [x] ARTTU: GUI: BUG: Something weird happening with baby and morph targets. Also happens in SG. Maybe I can fix by adding a morph target to baby?
- [x] ARTTU: help
- [x] ARTTU: GUI: Add object name label to settings pane at the top
- [x] ARTTU: GUI: Add "distance" to setting for light
- [x] ARTTU: GUI: STILL BUG: Camera settings should have ability to set active camera. If you set as active camera and then select it, it locks up.
- [x] ARTTU: GUI: Draw a quote on the back of the GUI
- [x] ARTTU: GUI: MAYBE? Fade GUI out when disabled (like when dragging?) Not sure how I feel about this.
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
- [x] Hide "Switch Hand" toggle in UI settings
- [x] CHARLES: Write script for help and have it recorded
- [x] ARTTU: GUI: Change camera FOV to mm
- [x] ERIC: Sound for drop to floor
- [x] ARTTU: GUI: If mode is in "add" when selecting an object, it should go to settings. Currently, it just stays in "add" mode
- [x] ARTTU: BUG: Fix lockup when clicking on character grid "dead zone" (no item)
- [x] ARTTU: GUI: BUG? On settings objects like camera and light, there is no extended params, so maybe we shouldn't have the arrow? Could either clear the canvas arrow or use a different mesh?

**Before shipping:**
- [x] ERIC: cleanup the old XR server
- [x] ERIC: only one XR server, at :1234
- [x] ERIC: remove old files (controller vs sgcontroller)

Future 
- [ ] Implement Image type
- [ ] SG: react-three-fiber
  - [ ] cross-platform useGltf (pass the model name, but let useGltf determine how to load it from URL or file path depending on compile target)
- [ ] SG: Image type
- [ ] Multiuser
