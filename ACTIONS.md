**ACTIONS THAT YOU MIGHT WANT TO KNOW HOW IT WORKS.**

# FORCES AND IMPULSES

## Impulse

| Parameter | Usage |
| --- | --- |
| Object | The Objet that will have forces applied to |
| Force | The instantaneous magnitude. You should probably keep this low (between `0.1` and `1.0`) for most objects, but it depends on the mass |
| Angle | The horizontal 2D direction (Yaw). Maybe you want to fill with `Object.Angle()` to push it forward or `Camera.Angle() + 90` to align with the camera's view. |
| Rotation | The vertical 3D direction (Pitch). You can use something like `CameraRotationX()` or `Object.RotationY()` for elevation. |

## Impulse Towards Position
Pushes an object instantly toward a specific coordinate.

| Parameter | Usage |
| --- | --- |
| [same as impulse](https://github.com/pukosnds/gdExt.3DPosAndForces/wiki/ACTIONS/#impulse) | |
| Position X/Y/Z | Target Position where the impulse will point.|

## Impulse At Point
Same as Impulse, but applied to a specific offset, creating a "kick" that induces rotation.
| Parameter | Usage |
| --- | --- |
| [same as impulse](https://github.com/pukosnds/gdExt.3DPosAndForces/wiki/ACTIONS/#impulse) | |
| PointX / PointY / PointZ | Point where the force will start|
> [!TIP]
> You probably don't want to use direct numbers for IT, instead, use `Raycast3D::IntersectionX/Y/Z`or other expressions at the point params to make an object spin realistically.

## Force (Physics)
Continuous acceleration over time.
| Parameter | Usage |
| --- | --- |
|Same params as Impulse| |
> [!TIP]
> Unlike impulses, this should be used inside an event without a "Trigger Once" condition. A value of **0.5** here is not the same 0.5 for impulses.

## Force Towards Position (Physics)
Continuously pulls an object toward a point.
### Same params as Impulse
- Use this for "Tractor Beams". It’s smoother than an impulse because the object accelerates gradually toward the target.

## Force At Point (Physics)
Continuous force applied to a specific spot. Useful for simulating a localized engine thrust or a constant push on a specific part of a larger machine.
### Same params as Impulse

## Linear Force (Non-Physics)
Moves an object by directly changing its coordinates.
### Same params as Impulse
- Use this for UI elements or "Ghost" objects that don't need to collide with the physics world but need to move smoothly in 3D space.

## Linear Force Towards Position (Non-Physics)
### Same params as Impulse
- Perfect for simple 3D projectiles. Don't need gravity or complex physics, just a straight line toward a target.

## Linear Force (Physics)
Directly overrides the linear velocity of a physics body.
### Same params as Impulse
- Set to **Additive** to keep existing momentum, or **Non-Additive** to instantly "lock" the object's speed (useful for character movement to prevent sliding).

---

# PARENTING

## Positioning an object relative to the camera Pos and Angle
The essential action for FPS Viewmodels (Hands/Weapons).
###   Object:
> The object that will follow the camera view.
###   Distance:
> A value between `15` and `45` usually keeps the weapon model visible without it clipping through the camera's near-plane. But feel free to test other ones!
###   VerticalOffset:
> `0` for Doom-style (center). `-15` to `-25` for modern shooters like Call of Duty or Halo.
###   HorizontalOffset:
> Use positive/negative values to move the weapon to the left or right side of the screen.
###   Lerp:
> Set to `0.1` or `0.2`for a "heavy" weapon feel (sway), or `0` for competitive shooters where the gun must stay perfectly still.
###   Follow Angles:
> Keep this **Enabled** if you want the gun to tilt up and down with the camera.
***
## Positioning an object relative to the camera (Physics)
> **Tip:** Use this when the player is "holding" a physical object (like in Half-Life or Portal). It uses velocity to pull the object, so it can still collide with walls while being carried.
***
## Positioning an Object in front of Another
Advanced parenting for 3D attachments.
> Use this to attach a "Flashlight" or a "Laser Sight" to a gun model. It calculates the offset automatically even if the main object is rotating.
###   Point:
> Use **"Center"** for most cases, or **"Origin"** if you have specific pivot points defined in your 3D model.
***
## Copy position of an object
> The fastest way to "teleport" an object to another. Use this for 3D particles that need to spawn exactly where an explosion or a player is.
***
## Separate Camera from Object (Camera Collision)

### OBSTACLE:
> What camera will avoid.
### FOCALPOINT: 
> What camera will focus.
### RayDistance:
> Raycast distance, if you are using `ThirdPersonBehavior`, try use `Object.ThirdPersonCamera::Distance()`.

>[!TIP]
> Use this in 3rd Person games. It detects if a wall is between the player and the camera and moves the camera closer to prevent "seeing through" the world.

***


