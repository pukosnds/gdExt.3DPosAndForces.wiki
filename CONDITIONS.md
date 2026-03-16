Section explaining how the extension's conditions works.

---

## Camera is looking towards an Object
Checks if a specific object is within the camera's field of view.

| Parameter | Usage |
| :--- | :--- |
| **Object** | The target object to check. |
| **Field of View** | The detection angle. Use **5** for precision (sniping) or **45-60** for general screen detection. |

---

## Camera is looking towards another Object (Radius Based)
A more forgiving version of the vision check that considers the object's physical size.

| Parameter | Usage |
| :--- | :--- |
| **Object** | The target object to check. |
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
> Maybe you can make some kind of optimization with it, but not sure if will actually help with optimization...

---

## Is looking towards another Object
Checks if Object A is facing Object B.

| Parameter | Usage |
| :--- | :--- |
| **Object** | The Target (e.g., the Player). |

> [!TIP]
> You can make an AI system or some kind of not TOO precise detection instead of using lots of raycasts.

---

## Which side from Object camera is looking
Detects the relative angle of the camera compared to an object's orientation.

| Parameter | Usage |
| :--- | :--- |
| **Side** | Choose the face to check (**Front, Back, Left, Right, Up, Down**). |
| **ZToleration** | The vertical threshold for "Up" and "Down" detection. |
| **Precision** | **4** for basic sides, **8** for diagonals. |

---

## Pick the object nearest to the camera center
Filters the object list to only the one closest to the middle of the screen.

> [!TIP]
> Useful for aim assists, or an pickup object system.

---
