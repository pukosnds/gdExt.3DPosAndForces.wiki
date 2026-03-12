
## Camera is looking towards an Object
Checks if a specific object is within the camera's field of view.
### Object:
- The target object to check.
### Field of View:
- The detection angle. 
- **Tip:** Use a low value (e.g., **5**) for a "sniping" or "precise interaction" check, and a higher value (e.g., **45-60**) to detect if an object is simply on the player's screen.

## Camera is looking towards another Object (Radius Based)
A more forgiving version of the vision check that considers the object's physical size.
### Radius:
- The size of the detection sphere around the target.
- **Tip:** Essential for large boss fights or buildings. It prevents the condition from failing just because the player is looking at the "arm" of a giant instead of its exact center point.

## Camera is looking towards a Position
Checks if the camera is pointing at a specific set of 3D coordinates.
### Position X / Y / Z:
- The target 3D world coordinates.
- **Tip:** Use this to trigger environmental events (like a jump scare or a door opening) when the player looks at a specific corner of a room, even if there is no object there.

## Is looking towards another Object
Checks if Object A is facing Object B.
- **Tip:** Perfect for Stealth AI. Use this to determine if a guard "sees" the player or if an NPC is facing the character they are talking to.

## Which side from Object camera is looking
Detects the relative angle of the camera compared to an object's orientation.
### Side:
- Choose the face to check (**Front, Back, Left, Right, Up, Down**).
### ZToleration:
- The vertical threshold for "Up" and "Down" detection.
### Precision:
- **4** for basic sides, **8** for diagonals.
- **Tip:** This is the "Secret Sauce" for **2.5D Billboarding**. Use it to change the animation frame of a 2D sprite based on the camera's perspective (e.g., showing the back of a character when the player walks behind them).

## Pick the object nearest to the camera center
Filters the object list to only the one closest to the middle of the screen.
- **Tip:** The best way to handle **Object Interaction**. Use this with a "Key Pressed" event to ensure the player always picks up the item they are actually looking at, rather than one off to the side.

## Is Object behind the Camera
Checks if an object is outside the camera's view frustum on the back side.
- **Tip:** Excellent for performance optimization. You can use this to pause complex logic or hide high-poly sub-objects when the player isn't looking at them.