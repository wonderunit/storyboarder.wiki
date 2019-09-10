- [ ] BUG: bones helper bones not show the correct height of a bone: example: make a tall and short character, switch between them. the bones will be too long or too short. [#1784](https://github.com/wonderunit/storyboarder/issues/1784)
- [ ] BUG: if you delete a character the bones helper will go away forever.
- [ ] BUG: gpu picker doesnt work on objects half the time - super annoying
- [ ] GPU picker: ability to exclude child objects from recursive picking
- [x] Set fog color to background color
- [ ] Object dragging constrain bug - if i drag rotate and constrain and its "ray" drifts away from an object, app will crash
- [ ] preloader: load scene assets, present to artist when ready
- [ ] UI: helper code to create objects by object type
- [ ] prevent bone posing in mini mode
- [ ] use toon shader again
- [ ] Implement GUI
- [x] Character attributes (height, head, morph targets)
- [ ] Object attributes (compare with express-xr line-for-line)
- [x] Implement room
- [x] Custom models
- [x] Custom characters
- [x] Custom environments
- [x] Mini mode
- [x] Implement virtual camera
- [ ] Fix Objects Material
- [ ] Implement lights
- [ ] Undo / Redo (buttons on right-hand controller)
- [ ] send back model, model changes, multi user?
- [ ] sound
- [ ] Catch errors in model loading and handle, report to artist

Future 
- [ ] Implement IK 
- [ ] Implement Image type
- [ ] SG: react-three-fiber
  - [ ] cross-platform useGltf (pass the model name, but let useGltf determine how to load it from URL or file path depending on compile target)
- [ ] SG: Image type

before shipping:
- [ ] cleanup the old XR server
- [ ] remove old files (controller vs sgcontroller)