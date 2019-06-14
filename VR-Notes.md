### High Level Objective [VERY CLOSE]:
  
* **Add objects and characters**
  * ~~**when adding, element should be added in front of the hmd, rotated towards hmd, 1 meter away.**~~
  * ~~**also after adding, stay in the add menu, in case I want to add more stuff.**~~
* **Pose characters**
  * ~~**Highlight bones immediately on raycast in pose mode**~~
  * ~~**use grip to rotate bones in a character**~~

**Controllers should always work :D [Eric almost done with this]**

~~**BUG: Camera doesn't set rotation properties correctly in the model. To test, rotate a camera vertical.**~~

~~**Ability to deselect currently selected object by selecting nothing?**~~

~~**BUG: Virtual cameras show raycast lines. They shouldnt.**~~

**Performance:**
* ~~**Use LOD Character models**~~

Controller Interface:
* ~~when dragging, should smoothly rotate and move forward and away by using the analog stick~~
* A B buttons should undo redo?

Load externally specified models: currently custom objects don't load

ERIC: Design / Play sound events:
* When entering event
* while dragging event
* add / duplicate event
* delete event

BUG: Parameters don't always work. Especially on characters. On characters, the name doesnt show up.

Bigger enter vr button. Maybe it should be center as well?

BUG: When updating react model, it blocks the thread while posting it back to storyboarder. (i think)

2 grip mini mode
* When clicking both grips, the room should get small

Controller rays bug
* ~~The rays terminate the length at the floor when teleporting. Should they be fixed length?~~

Implement newer camera object:
* camera model displayed with camera inside of it
* display above camera note a box, just a plane, display visible on both sides.

Live camera in controller:
* Camera should be from the start of the raycast in the raycast direction
* ability to drop camera 

Brainstorm and implement a good way to show and select pose presents.

Similarly, Brainstorm and implement a good way to show and select objects.