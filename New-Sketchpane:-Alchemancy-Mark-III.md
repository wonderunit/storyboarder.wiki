# New Sketchpane: Alchemancy Mark III

This is the proposed plan for the new Sketchpane / drawing system / painting engine / sketching mechanism, however in this doc, it'll just be referred to as the Sketchpane. 

### What is Alchemancy Mark III?

Alchemancy Mark II is the current name of the Sketchpane engine of Storyboarder. Even though, as said above, the Sketchpane would be referred to as Sketchpane, we must talk about the most important aspect of a cutting edge, next generation Sketchpane: the pretentious marketing name. 

> Storyboarder paints fast. Really fast. For years, Storyboarder has set the bar for performance in creative applications with Alchemancy Mark II, Storyboarder’s exceptionally fluid drawing and painting engine. So how do you improve on already industry-leading performance? Meet Alchemancy Mark III, the next-generation painting engine built with technologies like Javascript, XML, text editors, and probably some PHP. Alchemancy Mark III has been designed to extract the full power of computer to provide creative professionals with incredible color depth, fluid and accurate painting, and more performance than ever before.

If you think we stole that from the Procreate website, no we didn't. We wrote it first. There is probably something wrong with the Github date stamp. 

Alchemancy, at its digitally emotional core, means the divination of your ideas into universal elixir of life and beauty. Every stroke you make is seminal. From god's gloryhole, to your storyboards, Alchemancy Mark III transforms the movement of your mortal dickbeaters into a symphony of eternal color, texture, form, and feeling.

But from here on out we'll just call it a Sketchpane.

## What is a Sketchpane?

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