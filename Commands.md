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
