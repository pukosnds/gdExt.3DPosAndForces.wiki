Section explaining how the extension's conditions works.
> [!NOTE]
> Objects Actions and Conditions for this documentation will not take into account the first object (like Is Looking Conditions or Objects Parenting Actions).

---

## Camera is looking towards an Object
Checks if a specific object is within the camera's field of view.

| Parameter | Usage |
| :--- | :--- |
| **Object** | The target object to check. |
| **Object3D** | The 3D Behavior of the object. |
| **Field of View** | The detection angle. Use **5** for precision (sniping) or **45-60** for general screen detection. |

---

## Camera is looking towards another Object (Radius Based)
A more forgiving version of the vision check that considers the object's physical size.

| Parameter | Usage |
| :--- | :--- |
| **Object** | The target object to check. |
| **Object3D** | The 3D Behavior of the object. |
| **Radius** | The size of the detection sphere around the target. |

> [!TIP]
> Essential for large boss fights. It prevents the condition from failing just because the player is looking at the "arm" of a giant instead of its exact center point.

---

## Camera is looking towards a Position
Checks if the camera is pointing at a specific set of 3D coordinates.

| Parameter | Usage |
| :--- | :--- |
| **Position X / Y / Z** | The target 3D world coordinates. |

> [!TIP]
| Use this to trigger environmental events (like a jump scare) when the player looks at a specific corner of a room, even if there is no object there.

---

## Is looking towards another Object
Checks if Object A is facing Object B.

| Parameter | Usage |
| :--- | :--- |
| **Object A** | The "Looker" (e.g., a Guard). |
| **Object3D A** | 3D Behavior of Object A. |
| **Object B** | The Target (e.g., the Player). |
| **Object3D B** | 3D Behavior of Object B. |

> [!TIP]
| Perfect for Stealth AI to determine if a guard "sees" the player or if an NPC is facing the character they are talking to.

---

## Which side from Object camera is looking
Detects the relative angle of the camera compared to an object's orientation.

| Parameter | Usage |
| :--- | :--- |
| **Object** | The 3D Object to check. |
| **Object3D** | The 3D Behavior of the object. |
| **Side** | Choose the face to check (**Front, Back, Left, Right, Up, Down**). |
| **ZToleration** | The vertical threshold for "Up" and "Down" detection. |
| **Precision** | **4** for basic sides, **8** for diagonals. |

> [!TIP]
| This is the "Secret Sauce" for **2.5D Billboarding**. Use it to change the animation frame of a 2D sprite based on the camera's perspective.

---

## Pick the object nearest to the camera center
Filters the object list to only the one closest to the middle of the screen.

| Parameter | Usage |
| :--- | :--- |
| **Object** | The group or object type to filter. |
| **Object3D** | The 3D Behavior. |

> [!TIP]
| The best way to handle **Object Interaction**. Use this with a "Key Pressed" event to ensure the player interacts with the item they are actually looking at.

---

## Is Object behind the Camera
Checks if an object is outside the camera's view frustum on the back side.

| Parameter | Usage |
| :--- | :--- |
| **Object** | The object to check. |
| **Object3D** | The 3D Behavior. |

> [!TIP]
| Excellent for performance optimization. Use this to pause complex logic or hide sub-objects when the player isn't looking at them.