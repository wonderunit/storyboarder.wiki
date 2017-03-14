# How the Sketch Pane works

At first glance, someone might think that implementing a drawing canvas is a simple trivial task. 

You just have a canvas, and you draw some brush image on the canvas every frame at the position of the cursor.

But what if the user moves the cursor really fast so that between frames, there is a gap between brush plots? You could draw a line between the last point and the current point to fill in the gaps.

With almost all implementations of drawing canvas widgets, you'd be done. This implementation is the Canada Goose jacket of drawing canvases. 

## PROBLEMS WITH A SIMPLE SOLUTION:

**Transparency**

What if you have a brush that is semi-transparent? If you move the cursor slowly, the brush images will build up and it wont look very semi-transparent at all.

**Lines aren't smooth**

What if you draw a nice circle quickly? It will more like an octogon than a smooth circle. Jagged straight lines everywhere. It doesn't look like a fluid sketch at all.

## BENEFITS:

**Speed**

It is fast. It doesn't take much compute to draw the canvas.

**Responsive**

It is responsive. There is no notecable delay between the cursor movement and the display of the art on the canvas.

---

GOAL:

We want to maintain something that is fast and reponsive, but actually smooth and doesnt built up over time.



LAYERS:

  Flat canvas image
  The layer that the brush layer is stamped onto

  Drawing layer



