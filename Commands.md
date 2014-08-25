<a name="top">
* [addplight](#addplight)
* [addrotation](#addrotation)
* [addrotationanimation](#addrotationanimation)
* [addrotationx](#addrotationx)
* [addrotationy](#addrotationy)
* [addrotationz](#addrotationz)
* [autospin](#autospin)
* [backgroundrender](#backgroundrender)
* [blend](#blend)
* [caption](#caption)
* [clip](#clip)
* [colorbar](#colorbar)
* [countcells](#countcells)
* [crop](#crop)
* [deselectall](#deselectall)
* [disablegrabpoints](#disablegrabpoints)
* [disablevolumeupdates](#disablevolumeupdates)
* [displace](#displace)
* [dissect](#dissect)
* [enablegrabpoints](#enablegrabpoints)
* [enablevolumeupdates](#enablevolumeupdates)
* [floatprecision](#floatprecision)
* [geosteps](#geosteps)
* [getangle](#getangle)
* [getsurfacearea](#getsurfacearea)
* [getvolume](#getvolume)
* [glow](#glow)
* [grid](#grid)
* [interpolatevolumes](#interpolatevolumes)
* [loadbarepoints](#loadbarepoints)
* [loadgrid](#loadgrid)
* [loadimage](#loadimage)
* [loadnetwork](#loadnetwork)
* [loadpath](#loadpath)
* [loadpathgroup](#loadpathgroup)
* [loadply](#loadply)
* [loadpoints](#loadpoints)
* [loadvector](#loadvector)
* [masktf](#masktf)
* [mix](#mix)
* [mop](#mop)
* [move](#move)
* [movescreenx](#movescreenx)
* [movescreeny](#movescreeny)
* [movescreenz](#movescreenz)
* [movex](#movex)
* [movey](#movey)
* [movez](#movez)
* [path](#path)
* [point](#point)
* [pointcolor](#pointcolor)
* [pointsize](#pointsize)
* [removebarepoints](#removebarepoints)
* [removepoints](#removepoints)
* [rescale](#rescale)
* [resetcamera](#resetcamera)
* [resetfov](#resetfov)
* [resetimage](#resetimage)
* [resettempdir](#resettempdir)
* [reslice](#reslice)
* [rotate](#rotate)
* [rotatescreenx](#rotatescreenx)
* [rotatescreeny](#rotatescreeny)
* [rotatescreenz](#rotatescreenz)
* [rotatex](#rotatex)
* [rotatey](#rotatey)
* [rotatez](#rotatez)
* [savepath](#savepath)
* [savepoitns](#savepoitns)
* [scalebar](#scalebar)
* [setfov](#setfov)
* [setlod](#setlod)
* [tempdir](#tempdir)
* [texsizereducefraction](#texsizereducefraction)
* [translate](#translate)
* [translatex](#translatex)
* [translatey](#translatey)
* [translatez](#translatez)

<a name="addplight">
### addplight
Add point/string light source.

If there is a single point then a point light source is added.  When multiple points are available then string light is added.  A string light is nothing but multiple light sources at the nodal points on a path.

Once added the light source can be manipulated.  Hover over the light source and press space bar to bring up the parameter dialog for that light source.  Users can change light buffer size, light colour, shadows etc for the light source.

Press DEL while hovering over the light source to remove it.

Light sources are animatable.

[Top](#top)
***

<a name="addrotation">
### addrotation
addrotation
addrotation x y z a

Rotate camera by a degrees about the axis defined by vector x,y,z from its current orientation. The vector x,y,z is internally normalized.

```
Example :
addrotation 0.1 1.0 0.5 40
```
[Top](#top)
***

<a name="addrotationx">
### addrotationx
addrotationx
addrotationx a

Rotate camera by a degrees about X-axis from its current orientation.

```
Example :
addrotationx 30
```
[Top](#top)
***

<a name="addrotationy">
### addrotationy
addrotationy
addrotationy a

Rotate camera by a degrees about Y-axis from its current orientation.

```
Example :
addrotationy 30
```
[Top](#top)
***

<a name="addrotationz">
### addrotationz
addrotationz
addrotationz a

Rotate camera by a degrees about Z-axis from its current orientation.

```
Example :
addrotationy 30
```
[Top](#top)
***

<a name="addrotationanimation">
### addrotationanimation
addrotationanimation
addrotationanimation [x/y/z] [angle] [frames]
Simplest way to add rotation animation to keyframe editor.  Two keyframes will be added to the keyframe editor.  First frame with rotation angle 0 and second frame is set at frame number [frames] with rotation angle set to [angle].

Default value for axis is x-axis, angle is 360 degrees and frames is also 360.

Examples :
addrotationanimation
addrotationanimation y 90 400

[Top](#top)
***


<a name="autpspin">
### autospin
autospin
autospin [off]
When left mouse button is quickly dragged and released, model goes into auto-spin mode.
autospin off : switch off auto-spin
autospin : switch on auto-spin

[Top](#top)
***

<a name="backgroundrender">
### backgroundrender
backgroundrender
backgroundrender [no]
Toggle rendering to framebuffer object. Default is render to framebuffer object. By rendering to framebuffer object, the image is drawn and saved properly even when other windows overlap the render window.

When backgroundrender is switched off, regions of the render window occluded by other overlapping windows are not drawn, consequently the images may be saved with parts of overlapping windows.

When users want to save images with transparent background - set the background colour to black and switch off backgroundrender.
[Top](#top)
***

<a name="blend>
### blend

[Top](#top)
***


<a name="caption">
### caption

[Top](#top)
***


<a name="clip">
### clip

[Top](#top)
***


<a name="colorbar">
### colorbar

[Top](#top)
***


<a name="countcells">
### countcells

[Top](#top)
***


<a name="crop">
### crop

[Top](#top)
***


<a name="deselectall">
### deselectall

[Top](#top)
***


<a name="disablegrabpoints">
### disablegrabpoints

[Top](#top)
***


<a name="disablevolumeupdates">
### disablevolumeupdates

[Top](#top)
***


<a name="displace">
### displace

[Top](#top)
***


<a name="dissect">
### dissect

[Top](#top)
***


<a name="enablegrabpoints">
### enablegrabpoints

[Top](#top)
***


<a name="enablevolumeupdates">
### enablevolumeupdates

[Top](#top)
***


<a name="floatprecision">
### floatprecision

[Top](#top)
***


<a name="geosteps">
### geosteps

[Top](#top)
***


<a name="getangle">
### getangle

[Top](#top)
***


<a name="getsurfacearea">
### getsurfacearea

[Top](#top)
***


<a name="getvolume">
### getvolume

[Top](#top)
***


<a name="glow">
### glow

[Top](#top)
***


<a name="grid">
### grid

[Top](#top)
***


<a name="interpolatevolumes">
### interpolatevolumes

[Top](#top)
***


<a name="loadbarepoints">
### loadbarepoints

[Top](#top)
***


<a name="loadgrid">
### loadgrid

[Top](#top)
***


<a name="loadimage">
### loadimage

[Top](#top)
***


<a name="loadnetwork">
### loadnetwork

[Top](#top)
***


<a name="loadpath">
### loadpath

[Top](#top)
***


<a name="loadpathgroup">
### loadpathgroup

[Top](#top)
***


<a name="loadply">
### loadply

[Top](#top)
***


<a name="loadpoints">
### loadpoints

[Top](#top)
***


<a name="loadvector">
### loadvector

[Top](#top)
***


<a name="masktf">
### masktf

[Top](#top)
***


<a name="mix">
### mix

[Top](#top)
***


<a name="mop">
### mop

[Top](#top)
***


<a name="move">
### move

[Top](#top)
***


<a name="movescreenx">
### movescreenx

[Top](#top)
***


<a name="movescreeny">
### movescreeny

[Top](#top)
***


<a name="movescreenz">
### movescreenz

[Top](#top)
***


<a name="movex">
### movex

[Top](#top)
***


<a name="movey">
### movey

[Top](#top)
***


<a name="movez">
### movez

[Top](#top)
***


<a name="path">
### path

[Top](#top)
***


<a name="point">
### point

[Top](#top)
***


<a name="pointcolor">
### pointcolor

[Top](#top)
***


<a name="pointsize">
### pointsize

[Top](#top)
***


<a name="removebarepoints">
### removebarepoints

[Top](#top)
***


<a name="removepoints">
### removepoints

[Top](#top)
***


<a name="rescale">
### rescale

[Top](#top)
***


<a name="resetcamera">
### resetcamera

[Top](#top)
***


<a name="resetfov">
### resetfov

[Top](#top)
***


<a name="resetimage">
### resetimage

[Top](#top)
***


<a name="resettempdir">
### resettempdir

[Top](#top)
***


<a name="reslice">
### reslice
reslice
reslice [sampling] [tag]

Save resliced volume as defined by the current orientation. The selected subvolume is resliced along the view direction.  Users can save value or opacity using this option.

The amount of sampling is governed by the sampling parameter.  Default value is 1 - i.e. take every voxel.  Sampling parameter can take real values - for e.g. 0.5 (upscale by factor of 2), 0.25 (upscale by factor of 4), 2.5 (downsample by factor of 2.5) etc.  Values greater than 1 will result in downscaling the volume and those less than 1 will result in upscaled volume.

The tag parameter controls the tagged voxels that are saved.  Default value is -1 - i.e. save all voxels whether they are tagged or not.

Applying this operation to double volumes gives the ability to perform volume calculations such as A-B, |A-B|, A+B, min(A,B), max(A,B), A*B and A/B, where A and B are voxel value/opacity of respective volumes.
```
Example :
reslice 2 : downsample by factor of 2, save all voxels.
reslice 2 0 : downsample by factor of 2, save only voxels that are tagged 0.
reslice 2 1 : downsample by factor of 2, save only voxels that are tagged 1.
reslice 0.5 : upsample by factor of 2, save all voxels.
reslice 0.25 : upsample by factor of 4, save all voxels.
```
[Top](#top)
***


<a name="rotate">
### rotate

[Top](#top)
***


<a name="rotatescreenx">
### rotatescreenx

[Top](#top)
***


<a name="rotatescreeny">
### rotatescreeny

[Top](#top)
***


<a name="rotatescreenz">
### rotatescreenz

[Top](#top)
***


<a name="rotatex">
### rotatex

[Top](#top)
***


<a name="rotatey">
### rotatey

[Top](#top)
***


<a name="rotatez">
### rotatez

[Top](#top)
***


<a name="savepath">
### savepath

[Top](#top)
***


<a name="savepoitns">
### savepoitns

[Top](#top)
***


<a name="scalebar">
### scalebar

[Top](#top)
***


<a name="setfov">
### setfov

[Top](#top)
***


<a name="setlod">
### setlod

[Top](#top)
***


<a name="tempdir">
### tempdir

[Top](#top)
***


<a name="texsizereducefraction">
### texsizereducefraction

[Top](#top)
***


<a name="translate">
### translate

[Top](#top)
***


<a name="translatex">
### translatex

[Top](#top)
***


<a name="translatey">
### translatey

[Top](#top)
***


<a name="translatez">
### translatez

[Top](#top)
***






