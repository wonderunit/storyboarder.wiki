# HIGH LEVEL

We need a small remote control that mounts on a camera rig. It communicates with a remote system over wifi. The remote has 4 buttons: Record, Next Shot, Previous Shot, and Impromptu Shot. The display shows three main pieces of information: Current Scene, Shot, and Take number. It could also show recording status, and errors that the remote system is alerting.

[SKETCH]

# Backstory

We are making a movie. We are shooting a complete version of the movie with almost no crew as a "beta test" - we call it "proto production". This requires us to create software and hardware tools that help us automate procedural and organizational tasks that are normally done by multiple people. We are sort of building a "one man band" system for shooting a movie.

We have storyboarded the entire movie, shot for shot using software we've created called Storyboarder. The software allows us to set up shots in 3D by placing characters, objects and cameras to easily create shots.

Now that we have all of our shots storyboarded, we need to shoot each of those shots so that we can edit it together into a movie. Typically, a movie has ~100 scenes and ~2,000 shots. With around 2,000 shots that need to be photographed, we essentially have a 2,000 item "todo" list. Additionally, multiple takes of each shot are collected. So if there are 3 takes on average for every shot, this will result in 6,000 video clips.

Organization and management of all these video clips is a nightmare.

OLD SOLUTION: Someone called a "Script Supervisor" is in charge of making sure all of the shots are gathered and organized. They log every shot on a paper notebook. Additionally, there is another person called a "Second Assistant Camera (2nd. AC)" that writes shot information on a clapper board and claps the board in front of the camera, so metadata is permanently tied to the clip. This is prone to a lot of human error, delays, and high cost.

OUR SOLUTION: Because we have rich metadata from our digital storyboards, we are able to import those boards into a system we call: "Shot Core". Shot Core's job is to make sure we shoot all the shots we need, and keep them organized. First, shots are ordered into a schedule, which is really simply a single ordered list of shots. This allows us to reorder shots in case we want to shoot scenes or shots out of order. When in production (shooting), Shot Core is running, letting the small crew know which shot is the current shot, and performing automatic tasks like logging takes, shuttling files off the camera onto a NAS. As we shoot, the takes are incremented and logged automatically, but we need a way to advance Shot Core to the next shot once we are done. We are shooting with a camera that has full API access, so we can control every aspect of the camera remotely from Shot Core.

INITIALLY, AND INCORRECTLY, we started creating a large device called "Slater". It is a digital clapper board that mimics similar features and functionality of an oldschool clapper board. It had an E-ink display and would display all of the metadata for the shot. Buttons on the device would advance the shot, tell the camera to start recording, and tell the camera to stop. It was designed to be shown in front of the camera for every take. The camera is very heavy and the same person operating the camera would also have to put the Slater in front of the camera. That is very annoying, and actually not even needed. 

WHAT WE ACTUALLY NEED, (and this is where you come in :D), is a small, easily accessible device that allows the operator to start recording, stop recording. After some takes, when the shot is complete, an ability to go to the next shot in the schedule. (Additionally an additional button to go to the previous shot if accidentally pressed). Also, rarely, we need to add an impromptu shot that wasn't scheduled. So an additional out of the way button that can be pressed when we need that. As far as display, we need to be able to see the current scene, shot, and take. This device will only interact with Shot Core. The buttons will send information to Shot Core over wifi and it will get its display information from wifi.

# Technical Requirements

## Input

4 Buttons:

* Record (Very commonly used)
* Next Shot (Commonly used after a few takes)
* Previous Shot (Though we might be able to remove this button with a double click)
* Impromptu Shot (We might be able to remove this button with a super long press)

## Display

Key Information:

* Scene
* Shot 
* Take

* Recording status 
* Error status

I was thinking about .49" 64x32 OLED display. It's tiny and can display the essential information nicely. [https://www.youtube.com/watch?v=VTSgDLIUP0A]

There is a newer color OLED display that is .96" 96x64 which could be interesting and might allow us to show an actual storyboard image. https://learn.adafruit.com/096-mini-color-oled

## Power 
  
The camera rig has a battery that can be tapped into. It outputs 18v-12v depending on the battery charge. I think we need to step down the power to 5v or whatever is appropriate.

# Communication

  information sent via WIFI
  or LANC

mount
  should mount 

# FUTURE CONSIDERATIONS