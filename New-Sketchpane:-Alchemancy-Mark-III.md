# New Sketchpane: Alchemancy Mark III

This is the proposed plan for the new Sketchpane / drawing system / painting engine / sketching mechanism, however in this doc, it'll just be referred to as the Sketchpane. 

### What is Alchemancy Mark III?

Alchemancy Mark II is the current name of the Sketchpane engine of Storyboarder. Even though, as said above, the Sketchpane would be referred to as Sketchpane, we must talk about the most important aspect of a cutting edge, next generation Sketchpane: the pretentious marketing name. 

> Storyboarder paints fast. Really fast. For years, Storyboarder has set the bar for performance in creative applications with Alchemancy Mark II, Storyboarder’s exceptionally fluid drawing and painting engine. So how do you improve on already industry-leading performance? Meet Alchemancy Mark III, the next-generation painting engine built with technologies like Javascript, XML, text editors, and probably some PHP. Alchemancy Mark III has been designed to extract the full power of computer to provide creative professionals with incredible color depth, fluid and accurate painting, and more performance than ever before.

If you think we stole that from the Procreate website, no we didn't. We wrote it first. There is probably something wrong with the Github date stamp. 

Alchemancy, at its digitally emotional core, means the divination of your ideas into universal elixir of life and beauty. Every stroke you make is seminal. From god's gloryhole, to your storyboards, Alchemancy Mark III transforms the movement of your mortal dickbeaters into a symphony of eternal color, texture, form, and feeling.

But from here on out we'll just call it a Sketchpane.

## What is the Sketchpane?

In simple terms: it's a component that holds a canvas that you can draw onto. There is one canvas inside of the Sketchpane. You can draw on the canvas, but you can't draw outside of it in the Sketchpane. You can change zoom into the canvas and pan around in the Sketchpane. You can also resize the sketchpane itself (Imagine resizing the window). 

### What is the canvas?

* To avoid ambiguity, the canvas is a general term and shouldn't be confused with Javascript's Canvas Object. 

The canvas is the document that contains the imagery. The canvas can also contain layers. The layers are stacked on top of each other in a specific order and composited according to their blend mode. [https://threejs.org/examples/webgl_materials_blending.html]

### What is a layer?

Each layer is an image (a bitmap, a texture). Layers should, but don't necessarily have to, be the same size as the canvas. Layer's dimensions should be in the form of pixels – not points, picas, or inches or anything dumb like that.

### What happens when I draw?

When you draw, you actually aren't actually drawing directly to a layer on the canvas. The first thing is we determine which layer we want to be drawing on. Then we create a new temporary layer/texture directly above that layer. As we draw the stroke, it is drawn to that temporary layer. When we lift the pointer, we are essentially ending the stroke. When this happens, we draw the temporary layer to the layer we meant to be drawing on. We clear the temporary layer.

#### Why draw to a temporary layer?

It's very possible as you're drawing that we might want to change the way the stroke looks. Imagine you were drawing a line. You were drawing, but then the app realized you wanted a straight line, it could straighten the line you already drew. I know sounds crazy, but it's not.

### So how is a stroke drawn?

First, it's important to know that a stroke is not driven directly by a pointer input. Yes, a pointer input can result in a stroke being rendered, however, the pointer input is first processed, and that processor tells the Sketchpane what to do. So imagine you were drawing like a crazy person. Crazy zig zags and such. The app may want to smooth your inputs into smoother strokes, so it doesn't look jagged when it renders.

At a super high level, a stoke can be thought of as thousands of rectangular brush textures along a line. 

A stroke is collection of line segments. A line segment is a collection of brush node plots.

A stroke can also change while it's being drawn. WHAT? WHY? OK. Remember when the iPad came out, and everyone was jizzing all over themselves that there is no lag? Well, that's just impossible. There's always lag. Photoshop and Sketchbook pro have a 2 frame delay before they draw what you input, so they can smooth the line and draw it to the screen. But the iPad does something kinda smart, they predict where you will be next, and they are mostly right, unless they aren't, and it fixes itself so fast you don't even notice it. It's the fixing itself part that is dynamic.

So every frame, as the stroke is being updated, the drawing is being updated. This results in many rectangular brush textures as their own polygons, living on the screen. That's cool. But what if my line is like, REALLY REALLY REALLY LONG? Won't that get super slow? That could be like a billion nodes?

#### Optimization!

Yes - too many nodes is not cool. Those newly added nodes could still be moving around. But the older nodes, at the beginning of the line segment, they are likely static, and will not change. THEREFORE, you can draw those nodes to the temporary texture. THEREFORE, you can have a super duper long line and it's always drawing the last bits to the texture so there aren't that many dynamic brush nodes composited in real time. Pretty sweet, eh?

## How did the old Sketchpane work?

Oh, you mean Alchemancy Mark II? It kinda worked as described above. The only problem is how it was built. The layers were rendered at HTML Canvas Objects on top of each other and composited by the DOM. This is OK for small canvases on websites, but for huge canvases that are also being scaled by the DOM, this is really super slow. Also, we used HTML Canvases to render the brush strokes. This wasn't that slow, but we couldn't render brushes like we will propose below.

We did our best to profile the performance and eek out every last optimization we could. But on slower machines, drawing sucks. It's super slow. Users report "jaggies", "lag", and other non specific words that developers hate.

## What is the solution? OpenGL.

Most computers have a graphics card capable of doing lots of graphics specific operations very quickly and concurrently. For example, using DOM rendering, we struggle to display more than 3 layers and maintain 60 fps. Using OpenGL, we can display 10+ layers at 4K squared resolution, and not miss a single frame.

### OpenGL Tests:

1. Can layers work?
10+ 4K layers composited on top of each other with various blend types maintaining 60fps.
2. Can long strokes work?
Multiple (1000+) textures rendered to a renderTexture (layer) maintaining 60fps.
3. Can strokes be shaders?
Multiple (1000+) textures as fragment shaders rendered to a renderTexture maintaining 60fps.

I think the answers to all these questions are yes!

----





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
Min# ## ## ### 