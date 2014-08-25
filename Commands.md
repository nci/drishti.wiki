<a name="top">
* [addplight](#addplight)
* [reslice](#reslice)

<a name="addplight">
### addplight
Add point/string light source.

If there is a single point then a point light source is added.  When multiple points are available then string light is added.  A string light is nothing but multiple light sources at the nodal points on a path.

Once added the light source can be manipulated.  Hover over the light source and press space bar to bring up the parameter dialog for that light source.  Users can change light buffer size, light colour, shadows etc for the light source.

Press DEL while hovering over the light source to remove it.

Light sources are animatable.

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
