
**Everything you need to know about how the FP3D actions work.**

> [!IMPORTANT]
> Objects Actions and Conditions for this documentation will not take into account the first object (like Is Looking Conditions or Objects Parenting Actions). so you probably will see only the second object.

---

# FORCES AND IMPULSES

> [!NOTE]
> You probably want forces to be called every frame while the condition is true, whereas Impulses are typically triggered once.

## Impulse
| Parameter | Usage |
| --- | --- |
| Object | The Object that will have forces applied to |
| Force | The instantaneous magnitude. You probably want pretty low variables (between `0.1` and `1.0`) for most objects but it depends on its mass. |
| Angle | The horizontal 2D direction (Yaw). E.g., `Object.Angle()` or `Camera.Angle() + 90`. |
| Rotation | The vertical 3D direction (Pitch). E.g., `CameraRotationX()` or `Object.RotationY()`. |

## Impulse Towards Position
| Parameter | Usage |
| --- | --- |
| Object | The Object that will have forces applied to |
| Force | The instantaneous magnitude. |
| Angle | (Yaw) Horizontal direction towards the target. |
| Rotation | (Pitch) Vertical direction towards the target. |
| Position X/Y/Z | Target Position where the impulse will point. |

## Impulse At Point
| Parameter | Usage |
| --- | --- |
| Object | The Object that will have forces applied to |
| Force | The instantaneous magnitude. |
| Angle | Horizontal 2D direction (Yaw). |
| Rotation | Vertical 3D direction (Pitch). |
| Point X/Y/Z | Specific point coordinates where the force will hit the object. |

> [!TIP]
> Probably you want to use expressions instead of numbers, like, you could use `Raycast3D::IntersectionX/Y/Z` for the point parameters to make objects spin realistically based on where they were hit.

## Force (Physics)
| Parameter | Usage |
| --- | --- |
| Object | The Object that will have forces applied to |
| Force | Continuous acceleration magnitude. |
| Angle | Horizontal 2D direction (Yaw). |
| Rotation | Vertical 3D direction (Pitch). |

## Force Towards Position (Physics)
| Parameter | Usage |
| --- | --- |
| Object | The Object that will have forces applied to |
| Force | Continuous acceleration magnitude. |
| Angle | Horizontal 2D direction towards the target. |
| Rotation | Vertical 3D direction towards the target. |
| Position X/Y/Z | Target coordinates to pull the object towards. |

## Force At Point (Physics)
| Parameter | Usage |
| --- | --- |
| Object | The Object that will have forces applied to |
| Force | Continuous acceleration magnitude. |
| Angle | Horizontal 2D direction (Yaw). |
| Rotation | Vertical 3D direction (Pitch). |
| Point X/Y/Z | Coordinates where the continuous force is applied. |

## Linear Force (Non-Physics)
| Parameter | Usage |
| --- | --- |
| Object | The Object to move. |
| Force | Movement speed/magnitude. |
| Angle | Horizontal 2D direction (Yaw). |
| Rotation | Vertical 3D direction (Pitch). |

## Linear Force Towards Position (Non-Physics)
| Parameter | Usage |
| --- | --- |
| Object | The Object to move. |
| Force | Movement speed/magnitude. |
| Position X/Y/Z | Target coordinates. |

## Linear Force (Physics)
| Parameter | Usage |
| --- | --- |
| Object | The Physics Object. |
| Force | Speed magnitude to set or add to velocity. |
| Angle | Horizontal 2D direction (Yaw). |
| Rotation | Vertical 3D direction (Pitch). |
| Additive | **Additive** (adds to current speed) choose between yes and no to activate/deactivate. |

---

# PARENTING

>[!NOTE]
> You normally would want to use parenting constantly every frame while condition is true. If you do prefer you can use the FPSParenting with FPSAnimation behaviors, check the behaviors section to know in details how they work.

## Positioning an object relative to the camera Pos and Angle
| Parameter | Usage |
| --- | --- |
| Object | The object that will follow the camera view (Viewmodel). |
| Distance | Forward gap (try `15` to `45`). |
| VerticalOffset | Height offset (`0` for center, `-20` for modern FPS). |
| HorizontalOffset | Side offset (Positive for right, Negative for left). |
| Lerp | Smoothing factor (`0.1` for sway, `0` for rigid). |
| Follow Angles | Toggle if the object copies camera rotation. |

## Positioning an object relative to the camera (Physics)
| Parameter | Usage |
| --- | --- |
| Object | The physics object to be "carried". |
| Distance | Gap between camera and object. |
| Lerp | Speed of the "magnetic" pull. |

## Positioning an Object in front of Another
| Parameter | Usage |
| --- | --- |
| Object | The follower object (e.g., Laser sight). |
| Target | The parent object (e.g., Gun). |
| Distance | Forward offset from the target. |
| Point | Anchor selection: **"Center"** or **"Origin"**. |

---

# POSITIONS
General actions for positions.
> [!NOTE]
> You normally would want to use some of these constantly, every frame while true.

## Copy position of an object
| Parameter | Usage |
| --- | --- |
| Object | The object that will move. |
| Target | The object to copy the position from. |

## Separate Camera from Object (Camera Collision)
| Parameter | Usage |
| --- | --- |
| Obstacle | The group/object the camera cannot pass through. |
| FocalPoint | The object the camera is following/looking at. |
| RayDistance | Collision check distance (Try `Object.ThirdPersonCamera::Distance()`). |

> [!TIP]
> This prevents the camera from clipping into walls in Third Person setups.

## Overlay Object 
Projects a 2D object (like a UI Icon or Nameplate) onto a 3D coordinate, automatically handling screen projection and scaling based on distance.

| Parameter | Usage |
| :--- | :--- |
| **Object** | The 2D object to be projected (e.g., an HP bar or Icon). |
| **Position X / Y / Z** | The 3D world coordinates where the object should "float". |
| **Offsets (X/Y/Z)** | Fine-tuning the projection point relative to the target coordinates. |
| **Change Scale?** | **Yes/No** - If enabled, the object gets smaller as it gets farther away. |
| **Invert Scale?** | **Yes/No** - Flips the scaling logic (useful for inverted UI effects). |
| **Scale Offset** | Adds/Subtracts a value to the final scale (e.g., `+0.2` or `-0.2`). |
| **Hide if off-screen?** | **Yes/No** - Automatically hides the object if it's behind the camera or out of bounds. |

> [!TIP]
> **The Ultimate UI Tool:** Use this to create **"World-Space UI"**. It is perfect for floating health bars, quest markers, or "Press E to Interact" prompts that need to follow a 3D target while remaining on the 2D interface layer. For an more specific behavior, you can use the expression.

---