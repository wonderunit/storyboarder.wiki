# New Sketchpane: Alchemancy Mark II

This is the proposed plan for the new Sketchpane / drawing system / painting engine 

What is a sketchpane?

What's the most important part about the sketchpane? The name. What;s it mean?

How did the old sketchpane work?




New sketchpane is a GL context where all the layers are stacked in order.

The content (layers) in a sketchpane is a fixed size. You can scale the content in and out and rotate it, effectively allowing the user to zoom in and out and rotate.

When the user is drawing a stroke, the user places the pointerdown, moves the pointer, picks the pointer up, and the stroke is complete.

The input of the stroke action and the drawing of the stroke should be thought of as related but seperate things.

For example, on the Microsoft Surface, the input for the pen surface is very noise, because its pen input method is pretty shitty. Therefore, the input of the stroke should be smoothed before sending to the sketchpane for rendering. 

What is a stoke?

collection of brush plot points

When drawing strokes, a stroke is composed of many brush nodes (polygon sprites) along a 


Brush Properties

Brush Image
Rotate
Invert
Grain Image
Rotate
Invert

# Stroke

| Quality | Value |
|-|-|
| Spacing | [close-far away]    |
| Smoothing       | [little-a lot]         |
| Jitter          | [on line-random spray]         |
| Falloff        | [none-opacity falloff]         |
| **Stroke Taper** | |
| Start        | [0]         |
| End        | [100%]         |
| Opacity        | [0-100]         |
| Size        | [0]         |


Spacing [close-far away]
Smoothing [little-a lot]
Jitter [on line-random spray]
Falloff [none-opacity falloff]

[Stroke Taper]
Start [0]
End [100%]
Opacity [0-100]
Size

# Shape

scatter
rotation

randomize
Azimuth

# Grain

Movement [static stamp-rolling]
Scale
Zoom
Rotation
Filtered (Antialiased) BOOLEAN

# Dynamics 

rendering: Normal | Glazed | Wet Mix

Opacity:
speed [-100% - 100%]
Jitter [none - 100%]

Size:
Speed  [-100% - 100%]
Jitter [none - 100%]

# Stylus Settings

Pressure:

Opacity [-100% - 100%]
Bleed [0-100]
Size [-100% - 100%]
Softness [0-100]

Tilt:

Angle [0-90]
Opacity [0-100%]
Gradiation (how it changes as tilt happens) [0-100]
Bleed

# General
Name:

Blend Mode: [ALL THE BLEND MODES]

Size Limits
Max
Min

Opacity Limit
Max
Min