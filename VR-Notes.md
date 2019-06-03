### High Level Objective [VERY CLOSE]:
  
* add objects and characters
  * when adding, element should be added in front of the hmd, 1 meter away.
  * also after adding, stay in the add menu, in case I want to add more stuff.
* pose characters

Ability to deselect currently selected object by selecting nothing?

Better Interaction Feedback
* Highlight bones immediately on raycast in pose mode

Controllers should always work :D

Load externally specified models: currently custom objects don't load

Brainstorm and implement a good way to show and select pose presents.

Similarly, Brainstorm and implement a good way to show and select objects.

Parameters don't always work. Especially on characters. On characters, the name doesnt show up.

Bigger enter vr button. Maybe it should be center as well?

Performance: 
* Use LOD Character models

BUG: Camera doesn't set rotation properties correctly in the model. To test, rotate a camera vertical.

BUG: Virtual cameras show raycast lines. They shouldnt

BUG: When updating react model, it blocks the thread while posting it back to storyboarder. (i think)

Controller Interface:
* when dragging, should smoothly rotate and move forward and away by using the analog stick
* A B buttons should undo redo?

Design / Play sound events:
* When entering event
* while dragging event
* add / duplicate event
* delete event

2 grip mini mode
* When clicking both grips, the room should get small

Controller rays bug
* The rays terminate the length at the floor when teleporting. Should they be fixed length? 

Implement newer camera object:
* camera model displayed with camera inside of it
* display above camera note a box, just a plane, display visible on both sides.

Live camera in controller:
* Camera should be from the start of the raycast in the raycast direction
* ability to drop camera 

