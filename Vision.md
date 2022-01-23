This page is for general vision notes.

For specific notes related to the Jetson, check the `Jetson` page.

## Camera FOV

Microsoft Lifecam 3000 HD:
* Diagonal FOV is 68.5 degrees
* Calculate horz. and vert. FOV using http://vrguy.blogspot.com/2013/04/converting-diagonal-field-of-view-and.html
* Aspect ratio 4:3
* Horz = 57.15 degrees
* Vert = 44.44 degrees

Results: If camera is rotated 90 degrees so the horizontal becomes the vertical, the camera can remain fixed and still have the hub in its FOV throughout the entire distance range.