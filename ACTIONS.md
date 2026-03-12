# FORCES AND IMPULSES

## Impulse
### Object:
- The target physics-enabled object.
### Force:
- The instantaneous magnitude. **Tip:** Keep this low (between **0.1 and 1.0**) for most objects; higher values might cause the physics engine to "teleport" the object through thin walls.
### Angle:
- The horizontal 2D direction (Yaw). Use `Object.Angle()` to push it forward or `Camera.Angle() + 90` to align with the player's view.
### Rotation:
- The vertical 3D direction (Pitch). Use `CameraRotationX()` for a projectile-like launch or `Object.RotationY()` for relative elevation.

## Impulse Towards Position
Pushes an object instantly toward a specific coordinate.
### Position X/Y/Z:
- Great for "Grappling Hook" or "Black Hole" effects. Use `TargetObject.X()`, `TargetObject.Y()`, and `TargetObject.Z()` to create a homing impulse.
- You could also use for AI systems, like sport games and such.

## Impulse At Point
Same as Impulse, but applied to a specific offset, creating a "kick" that induces rotation.
### PointX / PointY / PointZ:
- You probably don't want to use direct numbers for it, instead, use `Raycast3D::IntersectionX/Y/Z`or other expressions to make an object spin realistically.

## Force (Physics)
Continuous acceleration over time.
-Unlike impulses, this should be used inside an event without a "Trigger Once" condition. A value of **0.5** here is not the same 0.5 for impulses.

## Force Towards Position (Physics)
Continuously pulls an object toward a point.
- Use this for "Tractor Beams". It’s smoother than an impulse because the object accelerates gradually toward the target.

## Force At Point (Physics)
Continuous force applied to a specific spot. Useful for simulating a localized engine thrust or a constant push on a specific part of a larger machine.

## Linear Force (Non-Physics)
Moves an object by directly changing its coordinates.
- Use this for UI elements or "Ghost" objects that don't need to collide with the physics world but need to move smoothly in 3D space.

## Linear Force Towards Position (Non-Physics)
- Perfect for simple 3D projectiles. Don't need gravity or complex physics, just a straight line toward a target.

## Linear Force (Physics)
Directly overrides the linear velocity of a physics body.
- Set to **Additive** to keep existing momentum, or **Non-Additive** to instantly "lock" the object's speed (useful for character movement to prevent sliding).

---

# PARENTING

## Positioning an object relative to the camera Pos and Angle
The essential action for FPS Viewmodels (Hands/Weapons).
### Object:
- The object that will follow the camera view.
### Distance:
- A value between `15` and `45` usually keeps the weapon model visible without it clipping through the camera's near-plane. But feel free to test other ones!
### VerticalOffset:
- `0` for Doom-style (center). `-15` to `-25` for modern shooters like Call of Duty or Halo.
### HorizontalOffset:
- Use positive/negative values to move the weapon to the left or right side of the screen.
### Lerp:
- Set to `0.1` or `0.2`for a "heavy" weapon feel (sway), or `0` for competitive shooters where the gun must stay perfectly still.
### Follow Angles:
- Keep this **Enabled** if you want the gun to tilt up and down with the camera.

## Positioning an object relative to the camera (Physics)
- **Tip:** Use this when the player is "holding" a physical object (like in Half-Life or Portal). It uses velocity to pull the object, so it can still collide with walls while being carried.

## Positioning an Object in front of Another
Advanced parenting for 3D attachments.
- Use this to attach a "Flashlight" or a "Laser Sight" to a gun model. It calculates the offset automatically even if the main object is rotating.
### Point:
- Use **"Center"** for most cases, or **"Origin"** if you have specific pivot points defined in your 3D model.

## Copy position of an object
- The fastest way to "teleport" an object to another. Use this for 3D particles that need to spawn exactly where an explosion or a player is.

## Separate Camera from Object (Camera Collision)
- Use this in 3rd Person games. It detects if a wall is between the player and the camera and moves the camera closer to prevent "seeing through" the world.