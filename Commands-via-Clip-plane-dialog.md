Users can enter commands specific to clip plane via the clip plane dialog.  To invoke clip plane dialog, hover over a clip pland and press spacebar.  The commands given will the applicable to that particular clip plane for which the dialog was invoked.

[[images/clipplanedialog.png]]

<a name="top">
* [addrotation](#addrotation)
* [addrotation(x|y|z)](#addrotationx)
* [caption](#caption)
* [grid](#grid)
* [image](#image)
* [imageframe](#imageframe)
* [mop clip](#mop)
* [move](#move)
* [move(a|b|c)](#movea)
* [move(x|y|z)](#movex)
* [reorientcamera](#reorientcamera)
* [reslice](#reslice)
* [rotate](#rotate)
* [rotate(a|b|c)](#rotatea)
* [rotatescreen(x|y|z)](#rotatescreenx)
* [rotate(x|y|z)](#rotatex)
* [savesliceimage](#savesliceimage)
* [scale](#scale)
* [translate](#translate)
* [translate(x|y|z)](#translatex)
* [vscale](#vscale)

***
***

<a name="addrotation">
### addrotation
addrotation x y z a

Rotate by a degrees about the axis defined by vector x,y,z from its current orientation. The vector x,y,z is internally normalized.
```
Example :
addrotation 0.1 1.0 0.5 40
```
[Top](#top)
***

