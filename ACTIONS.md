all the actions that you might want to use!

# FORCES AND IMPULSES

## Impulse
### Object:
the object that will be have forces applied into it
### Force:
the force that will be applied, for impulses you probably don't want something higher than **1** or even **0.5**, but it depends on mass.
### Angle:
well, self explanactory is the 2D direction you can choose `Object.Angle` or `Camera.Angle+90` for it.
### Rotation:
this is the 3D direction, the yaw, equivalent to `Object.RotationY` or `CameraRotationX`.

## Impulse At Point
same as impulse but it has 3 paramaters
### PointX:
### PointY:
### PointZ:
you probably want to fill it up with `Raycast3D::IntersectionX/Y/Z` or other expression function and not direct values.

## Force (Physics)
the same as Impulses. the only difference is that the values are not so strong as it, like, 0.5 will be weak compared to impulses at 0.5.
## Linear Force


# PARENTING

## Positioning an object relative to the camera Pos and Angle
### Object:
The object that will be in front of camera.
### Distance:
The forward distance between the object and camera. Positive Numbers are forward
### VerticalOffset
0 is center, other values put the object in one side of the camera, 0 for doom, -20 for modern FPS.
### HorizontalOFfset
0 is center, other values put the object above or under camera, -20 seems to be good, teak it properly!
### Lerp 
An multiplier for an delay, 0.2 makes the object follow the camera slowly, 0 disables it.