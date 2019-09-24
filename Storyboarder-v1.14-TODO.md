- [ ] CHARLES: Renew Windows Certificate

**STORYBOARDER:**
- [x] ERIC: Make it so the fader also fades the shot generator image
- [x] ERIC: Rename light layer to reference layer
- [ ] CHARLES: BUG: PDF Export aspect ratio is wrong

**Shot Generator:**
- [ ] ERIC: re: reference layer opacity, if there is a shot generator image, we should set it to 100%
- [ ]  ERIC: link to "how to create custom objects" next to custom 3d object file picker (design: circle with ? in it)
- [ ]  CHARLES: More objects in the object library (environmental and props Object List)
- [x]  ERIC: Fix hostname/IP reporting (at least for VR)
- [x]  ERIC: Character rotation bug from XR
- [x]  ERIC: default bg color should be .9
- [x]  ERIC: BUG: add objects on 2nd camera 
- [x]  ERIC: Make fog a setting

**XR:**
- [ ] ERIC: BUG: In VR, When you exit VR, you can no longer re-enter vr without refresh.
```disconnected {type: "disconnected", controller: T…E.VRController, target: T…E.VRController}
SceneManagerXR.js:404 Uncaught TypeError: Cannot read property 'hand' of null
    at SceneManagerXR.js:404
    at Array.map (<anonymous>)
    at SceneManagerXR.js:400
    at renderWithHooks (react-reconciler.development.js:4921)
    at updateFunctionComponent (react-reconciler.development.js:6610)
    at beginWork (react-reconciler.development.js:7620)
    at performUnitOfWork (react-reconciler.development.js:11295)
    at workLoop (react-reconciler.development.js:11335)
    at HTMLUnknownElement.callCallback (react-reconciler.development.js:2234)
    at Object.invokeGuardedCallbackDev (react-reconciler.development.js:2284)
(anonymous) @ SceneManagerXR.js:404
(anonymous) @ SceneManagerXR.js:400
renderWithHooks @ react-reconciler.development.js:4921
updateFunctionComponent @ react-reconciler.development.js:6610
beginWork @ react-reconciler.development.js:7620
performUnitOfWork @ react-reconciler.development.js:11295
workLoop @ react-reconciler.development.js:11335
callCallback @ react-reconciler.development.js:2234
invokeGuardedCallbackDev @ react-reconciler.development.js:2284
invokeGuardedCallback @ react-reconciler.development.js:2337
replayUnitOfWork @ react-reconciler.development.js:10561
renderRoot @ react-reconciler.development.js:11451
performWorkOnRoot @ react-reconciler.development.js:12325
performWork @ react-reconciler.development.js:12237
performSyncWork @ react-reconciler.development.js:12211
requestWork @ react-reconciler.development.js:12080
scheduleWork @ react-reconciler.development.js:11894
dispatchAction @ react-reconciler.development.js:5582
(anonymous) @ use-vr-controllers.js:74
dispatchEvent @ three.module.js:172
THREE.VRController.onGamepadDisconnect @ VRController.js:713
THREE.VRController.update @ VRController.js:797
(anonymous) @ use-vr-controllers.js:53
(anonymous) @ index.js:58
renderGl @ index.js:58
(anonymous) @ index.js:642
onAnimationFrame @ three.module.js:15190
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
requestAnimationFrame (async)
onAnimationFrame @ three.module.js:15192
react-reconciler.development.js:9100 The above error occurred in one of your React components:
    in Unknown (created by ConnectFunction)
    in ConnectFunction (created by SceneManagerXR)
    in Provider (created by SceneManagerXR)

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.```
- [ ] CHARLES: Standardize colors: specifically the purple
- [ ] CHARLES: Camera and Light objects should be emissive
- [ ] CHARLES: Write script for help and have it recorded
- [ ] VLAD: function to drop object (object or character) to floor or other object
- [ ] VLAD: in drop object, make sure it also works while in constrain mode
- [ ] VLAD: Implement IK 
- [ ] ARTTU: BUG: if you delete a character the bones helper will go away forever. (vlad posted code how to fix this)
- [ ] ARTTU: Implement GUI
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
