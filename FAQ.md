### I get a message _error linking texProgObj_ ?
  The error occurs because the graphics card on the machine does not support the required OpenGL version (OpenGL 2.0 or higher).  Please try updating the graphics driver.

***

### How to reorient volume ?
  Reorient the image the way you want, so that view direction coincides with the final Z-axis.  Then give [reslice](Commands via Main Window#reslice) command.  The volume data that is stored in the texture memory will be rendered and stored as volume.  The current level of subsampling will affect the final volume size.  The data will be linearly interpolated.

  Reoriented volume can also be sub-sampled or super-sampled before storing to change the size of the data.

  If the data has been painted, tagged voxels for specific tag value can be saved as volume.

***

### How to resample/rescale volume ?
  Use [rescale](Commands via Main Window#rescale) command.  The volume data that is stored in the texture memory will be rendered and stored as volume.  The current level of subsampling will affect the final volume size.  The data will be linearly interpolated.

  The volume can be sub-sampled or super-sampled before storing to change the size of the data.

  If the data has been painted, tagged voxels for specific tag value can be saved as volume.