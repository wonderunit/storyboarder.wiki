- [ ] xr: update icons for changing properties
- [ ] property icons are squished

# TODO FOR VERSION 2.0

List of features in rough order for a 2.0 release. Anything not in bold is nice to have.

### SB: 
- [ ] **FEATURE: Help: Link to Youtube tutorials**
- [x] **FEATURE: Playhead based timing**
- [x] **FEATURE: Timeline icon**

### SG:
- [ ] **Camera height s/b meters https://github.com/wonderunit/storyboarder/issues/1753**
- [ ] **More objects in the object library (environmental and props [Object List](https://github.com/wonderunit/shot-generator-models/wiki/Objects))**
- [ ] **FEATURE: Show camera controls on screen (for back left right up / down, etc)**
- [ ] **FEATURE: Export Shot list (need to check it but more or less done!)**
- [ ] FEATURE: Attach items to character head
- [ ] FEATURE: CHARACTER: posture modifier
- [ ] FEATURE: CHARACTER: hand pose presets
- [x] **BUG: Environment model doesn't include all objects** [#1716](https://github.com/wonderunit/storyboarder/issues/1716)
- [x] **MODIFICATION: When adding objects or characters, make sure they are within the room**
- [x] **MODIFICATION: When adding characters make sure they are rotated towards the camera**
- [x] **FEATURE: Show room outline in top down view**
- [x] **FEATURE: Poses list should sort based on "importance"**
- [x] **FEATURE/BUG: Hide QR code for posing until we fix it**

### VR:
- [ ] **Revised BonesHelper: GPU picking for selection, fast rendering for cones**
- [ ] **Fix hostname/IP reporting (at least for VR) https://github.com/wonderunit/storyboarder/issues/1751**
- [ ] Large scenes are not saved https://github.com/wonderunit/storyboarder/issues/1752
- [x] MODIFICATION: When changing a character model, should set the characters default height (male 1.8, female 1.6, teen male 1.6, teen female 1.5 (i think))
- [x] MODIFICATION: When changing an object model, set scale to 1
- [x] **FEATURE: Environment model to display in VR**
- [x] **FEATURE: selected object should appear purple emissive**
- [ ] **BUG: When first starting up, initial rotation is wrong teleport rotation should compensate for hmd rotation**
- [ ] **BUG - Bone colors sometimes stick when hovering while posing. Should reset all other bone colors on hover.**
- [x] **MODIFICATION - Flatten camera outline, color purple, purple camera**
- [x] **MODIFICATION - Camera FOV translate to mm**
- [ ] **CHARLES: Create LOD for other models and document how to do it**
- [ ] **FEATURE - Implement LOD for all character models**
- [x] **FEATURE - Show where teleport to visually**
- [ ] FEATURE: implement IK in VR
- [ ] FEATURE: Multiple headsets in same scene
- [x] **FEATURE - Pose selector for character**
- [x] **FEATURE - Character model selector for character**
- [x] **FEATURE - Object model selector for object**
- [x] **BUG: Teleport (on quest if i walked away from start position, my teleport location is way off**
- [x] **BUG - If adding a character in blank scene, cant select character**

# List of all product features/fixes

Bold stuff is priority. If it's not on the list, it hasn't been thought of yet. Unless it has, and then it should be on this list!

### STORYBOARDER:

- [ ] **FEATURE: Playhead based timing**
- [ ] **FEATURE: Timeline icon**
- [ ] **FEATURE: Help: Link to Youtube tutorials**
- [ ] FEATURE: Exporting captions on video
- [ ] FEATURE: Thumbnail mode
- [ ] FEATURE: Overdraw (extend drawing area outside visible canvas area)
- [ ] FEATURE: Keyboard modifier to advance frames more

**Paid Version:**

- [ ] FEATURE: Custom exports for pdfs
- [ ] FEATURE: Layer support
- [ ] FEATURE: No watermarks
- [ ] FEATURE: Custom brushes

### SHOT GENERATOR:

- [ ] **More objects in the object library (environmental and props)**
- [ ] BUG: Editing a shot in VR should mark shot as dirty, prompt to save on close
- [ ] **BUG: Environment model doesn't include all objects**
- [ ] MODIFICATION: Standardize on metric units (shows in topdown and distance to character)
- [ ] **MODIFICATION: When adding objects or characters, make sure they are within the room**
- [ ] **MODIFICATION: When adding characters make sure they are rotated towards the camera**
- [ ] FEATURE: Objects should be renamed to their objects model name
- [ ] **FEATURE: Show room outline in top down view**
- [ ] FEATURE: Zoom into top down view, save it in the board (crop into top down view for exporting)
- [ ] FEATURE: Help window
- [ ] FEATURE: Remember shot generator window size
- [x] **FEATURE: Poses list should sort based on "importance"**
- [ ] FEATURE: CHARACTER: posture modifier
- [ ] FEATURE: CHARACTER: hand pose presets
- [ ] FEATURE: GROUP: Multiple object selection
- [ ] FEATURE: GROUP: Change Z (height)
- [ ] FEATURE: GROUP: Ripple
- [ ] FEATURE: GROUP: Copy / Paste
- [ ] FEATURE: ability to lock objects / properties
- [ ] FEATURE: color tinting characters (setting for basic colors, and displayed through the emissive material prop)
- [ ] HOUSEKEEPING: react three fiber
- [ ] **FEATURE/BUG: Hide QR code for posing until we fix it**
- [ ] FEATURE/BUG: WEBRTC phone rotation of bones
- [ ] FEATURE: next frame / previous frame in shot generator
- [ ] FEATURE: Bring back type in shot creation in sidebar (simplify - don't know how this should be designed)
- [ ] FEATURE: ability to attach objects (glasses, hat, hair, mustache) to characters (and save in presets)

**Needed for shooting soon:**

- [ ] **FEATURE: Export Shot list**

### VR:

- [ ] **BUG: When first starting up, initial rotation is wrong teleport rotation should compensate for hmd rotation**
- [ ] **BUG: Teleport (on quest if i walked away from start position, my teleport location is way off**
- [X] **BUG - If adding a character in blank scene, cant select character**
- [ ] **BUG - Bone colors sometimes stick when hovering while posing. Should reset all other bone colors on hover.**
- [X] BUG - character name isn't correct
- [ ] BUG - (low priority) adding a camera from controller in mini-mode goes to the wrong place
- [ ] **MODIFICATION - Flatten camera outline, color purple, purple camera**
- [ ] **MODIFICATION - Camera FOV translate to mm**
- [ ] **FEATURE: selected object should appear purple emissive**
- [ ] **FEATURE: Environment model to display in VR**
- [ ] **CHARLES: Create LOD for other models and document how to do it**
- [ ] **FEATURE - Implement LOD for all character models**
- [ ] **FEATURE - Show where teleport to visually**
- [X] **FEATURE - Pose selector for character**
- [ ] FEATURE - Hand pose selector for character
- [X] **FEATURE - Character model selector for character**
- [X] **FEATURE - Object model selector for object**
- [ ] FEATURE: new posing bone rotation system
- [ ] FEATURE - don't require reload scene in vr (if the scene has changed substantially, reload it)
- [ ] FEATURE - drop object to ground (or nearest floor object) somehow (from button press?)
- [ ] FEATURE - drop character to the ground (or nearest floor object) when selecting a pose
- [ ] FEATURE - offline mode in vr (tells user that the server isn't running)
- [ ] FEATURE - camera view toggle (a way to toggle through and preview each camera in a scene)
- [ ] FEATURE: implement IK in VR
- [ ] FEATURE: IK posing mirror mode
- [ ] FEATURE: save board to storyboarder
- [ ] FEATURE: insert new board
- [ ] FEATURE: next / prev board

#### BLUE SKY: FOR THE FUTURE:

- [ ] FEATURE: Voice recognition command set for adding and manipulating objects (this isn't possible yet because of quest jankiness)
- [ ] FEATURE: Multiple people in one vr scene
- [ ] FEATURE: Motion capture / pose capture with suit
- [ ] FEATURE: Virtual camera iPad

### STORYBOARDER WEBSITE:

- [ ] shot generator
- [ ] vr
- [ ] workflow
- [ ] tutorial 
- [ ] testimonials
- [ ] blog