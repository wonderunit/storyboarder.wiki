# TODO FOR v1.17.0

# Features
* Shot Generator and VR: Character Hand Pose Presets
* Shot Generator: Ability to Lock Objects
* Shot Generator: Ability to Group Objects together
* Shot Generator: UI Slightly better redesigned (Easier to use, easier to understand)
* Shot Generator: Ability to attach objects to Character (Mustache, glasses, hair)
* Multiuser: Multiple headsets can interact with the same scene.
* VR: HUD that shows the active cameras and boards in a scene. Change boards, save, insert and set the active camera

## List of all product features/fixes

Bold stuff is priority. If it's not on the list, it hasn't been thought of yet. Unless it has, and then it should be on this list!

### STORYBOARDER:
- [ ] **PDF Exporter aspect ratio wrong**
- [ ] **FEATURE: Bring back type in shot creation in sidebar (simplify - don't know how this should be designed)**
- [ ] **BUG: photoshop importing still crappy (force import button)**
- [ ] **FEATURE: Ability to import PSD files into Storyboarder**
- [ ] FEATURE: Thumbnail mode
- [ ] FEATURE: Overdraw (extend drawing area outside visible canvas area)
- [ ] FEATURE: Help: Link to Youtube tutorials
- [ ] FEATURE: Exporting captions on video
- [ ] Usability review (context menu on right click, actions on key up, etc.)
- [ ] FEATURE: Keyboard modifier to advance frames more

### Paid Version:
- [ ] FEATURE: Custom exports for pdfs
- [ ] FEATURE: Layer support
- [ ] FEATURE: No watermarks
- [ ] FEATURE: Custom brushes

### SHOT GENERATOR:
- [ ] **VLAD: FEATURE: CHARACTER: hand pose presets**
- [ ] **SERGEY: FEATURE: ability to lock objects / properties**
  - [ ] **BUG: In XR, should not allow user to drag locked object around**
  - [ ] **MODIFICATION: Add unload and lock icons**
- [ ] **SERGEY: FEATURE: Redesign: Reforming of the SHOT Generator Window UI**
  - [ ] **FEATURE: Show camera controls on screen (for back left right up / down, etc)**
  - [ ] **FEATURE: Center shot generator 3d view**
  - [ ] **FEATURE: VR icon in shot generator button**
  - [ ] **FEATURE: tabs for object properties**
  - [ ] **FEATURE: Add tooltips**
- [ ] **VLAD: FEATURE: ability to attach objects (glasses, hat, hair, mustache) to characters (and save in presets)**
- [ ] **SERGEY: Multiuser**
- [ ] **SERGEY: FEATURE: Ability to group objects**
  - [ ] **FEATURE: Ability to move on x,y,z**
  - [ ] **FEATURE: Ability to rotate around center of group**
  - [ ] **FEATURE: duplicate to new group**
  - [ ] **FEATURE: GROUP: Copy / Paste**
  - [ ] FEATURE: GROUP: Ripple
- [ ] **CHARLES: MODIFICATION: Add importance values for poses**
- [ ] **VLAD: FEATURE: Button to drop object or character to the floor (or object underneath)**
- [ ] HOUSEKEEPING: react three fiber
- [ ] FEATURE: Rotation gizmo for 3d objects
- [ ] FEATURE: Ability to zoom in and out of overhead view
- [ ] FEATURE: Ability to change camera position by property (shot type, angle)
- [ ] FEATURE: Camera controls: rotate around selected object (COMMANDORCONTROL + MOUSE), truck camera left right forward and back (ALT+mouse)
- [ ] FEATURE: Shading modes: Outline, Flat, Wireframe, Shaded
- [ ] BUG: atmospherics recreate when modifying a scene.
- [ ] FEATURE:  Environment Textures (Cubemaps)
- [ ] FEATURE: Remember shot generator window size
- [ ] FEATURE: Zoom into top down view, save it in the board (crop into top down view for exporting)
- [ ] FEATURE: Help window
- [ ] FEATURE: CHARACTER: posture modifier
- [ ] FEATURE: Export Shot list (need to check it but more or less done!)
- [ ] FEATURE: Random Camera Exploration
- [x] ~~FEATURE: Add image type~~
- [x] ~~BUG: Editing a shot in VR should mark shot as dirty, prompt to save on close~~
- [x] ~~Camera height s/b meters https://github.com/wonderunit/storyboarder/issues/1753~~
- [x] ~~FEATURE: color tinting characters (setting for basic colors, and displayed through the emissive material prop)~~
- [x] ~~FEATURE: Add image type~~
- [x] ~~FEATURE: Export GLB~~
- [x] ~~Camera height s/b meters https://github.com/wonderunit/storyboarder/issues/1753~~
- [x] ~~FEATURE: color tinting characters (setting for basic colors, and displayed through the emissive material prop)~~
- [x] ~~FEATURE: Objects should be renamed to their objects model name~~

### VR:
- [ ] **ARTTU: FEATURE: HUD on top**
  - [ ] **BUG (in branch): In SG: when clicking between character and object, the object selector is showing the wrong items**
  - [ ] **BUG (in branch): In SG: when creating a second character, it is a t-pose**
  - [ ] **MODIFICATION: Add icons (save, insert, hud toggle)**
  - [ ] **FEATURE: save board to storyboarder**
  - [ ] **FEATURE: insert new board**
  - [ ] **FEATURE: next / prev board**
- [ ] **VLAD: MINOR BUG: pose capture should have 5 beeps not 6**
- [ ] **VLAD: BUG: Pose Capture will lock up undo while in pose capture**
- [ ] **VLAD: BUG: When character is marked invisible in SG, but is visible in XR**
- [ ] **SERGEY: FEATURE: Multiuser: Multiple headsets in same scene**
  - [ ] **BUG: Second user to come into scene, doesnt see the first user's headset and controllers**
  - [ ] **BUG: Cant update object/character parameters in ui (they do update, but they dont live update in the ui)**
  - [ ] **BUG: When taking headset off, and then putting back on, unable to interact in XR without a refresh**
- [ ] **VLAD: FEATURE - Hand pose selector for character**
  - [ ] **MODIFICATION: Add icons for tabs**
  - [ ] **MODIFICATION: Default to both hands**
- [ ] FEATURE - don't require reload scene in vr (if the scene has changed substantially, reload it)
- [ ] FEATURE: Include character presets in the extended params
- [ ] FEATURE: Bigscreen mode
- [ ] FEATURE: Toggle lock in XR
- [ ] FEATURE: Add analytics to VR
- [ ] FEATURE: Drawing on top of image in VR
- [ ] FEATURE: new posing bone rotation system
- [ ] FEATURE: offline mode in vr (tells user that the server isn't running)
- [x] ~~FEATURE: IK: Ability to rotate the hip bone~~
- [x] ~~FEATURE: add image type in VR [ separate: with simple drawing tool]~~
- [x] ~~FEATURE: IK: Ability to rotate the hip bone~~
- [x] ~~FEATURE: add image type in VR~~
- [x] ~~FEATURE: IK posing mirror mode~~

### STORYBOARDER WEBSITE:

- [ ] shot generator
- [ ] vr
- [ ] workflow
- [ ] tutorial 
- [ ] testimonials
- [ ] blog