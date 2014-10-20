| *Key* | *Description* |
|---|---|
| ? | Toggle information text at the bottom of the image window. |
| ESC | Quit Drishti. |
| Spacebar | Show command input dialog. |
| F2 | Toggle between lowres and hires modes. |
| TAB | Show the dialog for GiLighting. |
| | |
| a | Toggle axes display (hires only). |
| b | Toggle bounding box (hires only). |
| c | Add a clip plane (hires only).<br>Clip plane will always be added at the center of the volume with normal along Z-axis. |
| s | Toggle stereo display (hires mode).<br>Operational only when activated using -stereo command line option.<br>Users can also get stereo-like results by switching to red-cyan/blue anaglyph mode by pressing 2 or 3.|
| t | Add captions.<br>Once the captions are added, they can be edited, moved and animated. Hover over a caption to activate it and press spacebar to edit it.<br>Users can display frame number - $#f, time step number in volume - $#v[0-3] or interpolated values - $n(value),  within caption.<br>Example :<br>_$4f_ will display frame numbers with padded 0s.<br>_$3v0_ will display time step number for volume 0.<br>_$2v1_ will display time step number for volume 1.<br>_Temperature : $n(3.032)_ will display _Temperature : 3.03_ if [[floatprecision|Commands via Main Window#floatprecision]] is set to 2.<br>_Temperature : $n(3.032)_ will display _Temperature : 3_ if [[floatprecision|Commands via Main Window#floatprecision]] is set to 0.<br>If one keyframe has _$n(val1)_ and subsequent keyframe has _$n(val2)_ then the intermediate frames will have interpolated values between val1 and val2.|
