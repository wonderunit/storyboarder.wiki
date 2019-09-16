# OUTDATED
# REFER TO THIS PAGE NOW: https://github.com/wonderunit/storyboarder/wiki/Storyboarder-v1.14-TODO


- [ ] MINIMODE: audio
- [ ] MINIMODE: lights
- [ ] BUG: constraint bug
- [ ] camera and light objects should be emissive
- [ ] BUG: if you delete a character the bones helper will go away forever.
- [ ] Object attributes (compare with express-xr line-for-line)
- [ ] preloader: load scene assets, present to artist when ready
- [ ] sound
- [ ] Undo / Redo (buttons on right-hand controller)
- [ ] Implement lights
- [ ] Implement GUI
- [ ] Catch errors in model loading and handle, report to artist
- [ ] help
- [x] Character attributes (height, head, morph targets)
- [x] Set fog color to background color
- [x] Implement room
- [x] Custom models
- [x] Custom characters
- [x] Custom environments
- [x] Mini mode
- [x] Implement virtual camera
- [x] send back model, model changes
- [x] Fix Objects Material
- [x] use toon shader again
- [x] BUG: bones helper bones not show the correct height of a bone: example: make a tall and short character, switch between them. the bones will be too long or too short. [#1784](https://github.com/wonderunit/storyboarder/issues/1784)
- [x] DONT DO: prevent bone posing in mini mode **ACTUALLY THIS IS OK I LIKE IT**
- [x] BUG: gpu picker doesnt work on objects half the time - super annoying
- [x] Object dragging constrain bug - if i drag rotate and constrain and its "ray" drifts away from an object, app will crash
- [x] 2D BEFORE VR: shit is fuuuuuuuucked. makes tons of stats. doesnt show the ground. fps 5fps. super not good.
- [x] ground doesn't render in browser
- [x] room doesn't render in browser
- [x] BUG: rstats multiple, rewrite loader
- [x] BUG: use-interaction-manager called multiple times
- [x] virtual camera: doesn't show room
- [x] virtual camera: doesn't have border
- [x] virtual camera: bug when seen from reverse/selfie?
- [x] GPU picker: ability to exclude child objects from recursive picking
- [x] bones helper: extra bones? test w/ custom character?

Future 
- [ ] Implement IK 
- [ ] Implement Image type
- [ ] SG: react-three-fiber
  - [ ] cross-platform useGltf (pass the model name, but let useGltf determine how to load it from URL or file path depending on compile target)
- [ ] SG: Image type
- [ ] Multiuser
- [ ] drop object to floor-ish

before shipping:
- [ ] cleanup the old XR server
- [ ] remove old files (controller vs sgcontroller)