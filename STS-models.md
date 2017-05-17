The Shot Template System (STS) models are called Dummies or (STDs, real mature guys). 

# Design

They are modeled in Autodesk Max (2017/2016). They are rigged and skinned to a standard biped skeleton. Please use standard names like: 

Bones | _
:--- | ---
Bip001_Pelvis | Bip001_R_Finger21
Bip001_Spine | Bip001_Head
Bip001_Spine1 | Bip001_HeadNub
Bip001_Spine2 | Bip001_R_Toe0
Bip001_Neck | Bip001_R_Toe0Nub
Bip001_R_Finger2 | etc..

The "Head" bone is dynamically moved for posing so make sure that the bone is called "Head" and that the entire head is weighted to the head bone.

**Taino: Send me a max file so people can download it as an example**

## Posing

Poses are important to express the body. A pose is made by creating a pose of animation on a single frame. It's important to pose in the correct order for consistency between models.

Frame Number | Pose Name
:--- | :---
0-0 | stand
1-1 | walk
2-2 | run
3-3 | point
4-4 | sit_in_chair
5-5 | hunch_over
6-6 | cross_arms
7-7 | hands_in_pockets
8-8 | cautious
9-9 | lean_back
10-10 | hold_something 
11-11 | turn_around
12-12 | wide_stance
13-13 | kneeling
14-14 | sit_on_floor
15-15 | squatting
16-16 | indian_style
17-17 | on_back
18-18 | slouch
19-19 | fall
20-20 | despair
21-21 | get_up
22-22 | on_fours
23-23 | sit_hug_knees
24-24 | holding_flashlight
25-25 | brace_for_explosion
26-26 | pushback_by_explosion
27-27 | touch_out_in_front
28-28 | gun_point_side
29-29 | punch
30-30 | sit_hands_on_table
31-31 | sit_talk
32-32 | door_open
33-33 | sit_hands_folded_under_chin
34-34 | standing_over_table
35-35 | walk_look_back
36-36 | jump_over
37-37 | sit_typing
38-38 | cellphone_chat
39-39 | climbing_up_stairs
40-40 | climbing_down_stairs
41-41 | dive
42-42 | hang_one_arm
43-43 | welcome_open_arms
44-44 | on_bicycle
45-45 | sit_lean_table
46-46 | on_skateboard
47-47 | cellphone_talk
48-48 | hips_back_arms_down
49-49 | run_lateral
50-50 | reach_above
51-51 | reach_jump_forward
52-52 | talk_explain


Here are some ideas for future poses that aren't standard yet.

POSE IDEA |
:--- |
getting up from ground to run
all fours looking forward
sitting arms around knees
holding flashlight
protecting yourself from explosion
blasted back from explosion
hand out touching the wall
pointing gun side stance
punching
sitting hands on table
leaning forward to talk (in over the shoulder)
opening a door
sitting over table hnads crossed under chin
standing hands on table leaning over it looking down
walking looking back
big jump over something
typing on a computer keyboard
holding a callphone
stepping up stairs
stepping down stairs
jumping off to dive
hanging from one arm
holding both arms out inviting
on bike
sitting leaning forward
on skateboard
talking on cellphone
lean back legs forward look forward
running leaning to the side
reaching for something above
jumping forward head first, reaching

# Exporting

Models are exported using this plugin: http://www.cgdev.net/json/download.php

![pasted image at 2017_05_13 10_35 am](https://cloud.githubusercontent.com/assets/441117/26026426/14aeadfa-37c9-11e7-9134-483c1ab0c014.png)

Please use these settings. 

When saving the file, please use the name structure: stdummy_name.jd all lowercase.

Model | Filename
:--- | :---
Male | stdummy_male.jd
Female | stdummy_female.jd
Box Model | stdummy_boxmodel.jd

# Future Consideration
 
hand posing