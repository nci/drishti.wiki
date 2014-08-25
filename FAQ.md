### Is it possible to export a segmented volume (tag data or image data) as TIFF slices so that it can be imported into another program like Avizo?
   Once the volume is segmented in Drishti (classified using transfer functions and/or painting), you can save the volume using [rescale](Commands via Main Window#rescale) or [reslice](Commands via Main Window#reslice) option.  This will save the raw volume applying the current transfer function - i.e. all voxels that are transparent are saved as 0 values.  The data has 13 byte header.

If Avizo allows reading raw files, then the saved raw file can be used directly - you just need to make sure that Avizo ignore the 13 byte header.

Otherwise, load the raw file in importer and use "Save Images" option to save individual slice images.

***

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

***

### How to save painted volume ?
  Use [rescale](Commands via Main Window#rescale) or [reslice](Commands via Main Window#reslice) command.

***
