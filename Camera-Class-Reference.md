# Pygine Dictionary: `Camera` Class Reference

The `Camera` object in Pygine controls what is seen on the screen and how your 3D world is projected to the viewer. While Pygine manages the rendering pipeline, you directly manipulate the camera's position and orientation to define the player's or scene's viewpoint.

---

## `Camera` Class Reference

The primary camera you'll interact with is the globally available `main_camera` object.

### Key Attributes

* **`position`** (`float3`):
    * The camera's **world-space position** in the 3D scene. Manipulating this attribute moves the camera.
    * **Usage:**
        ```python
        main_camera.position.x = 10.0  # Move camera 10 units along X
        main_camera.position.y += 5.0  # Move camera 5 units up
        ```

* **`rotation`** (`float3`):
    * The camera's **Euler angles** (in degrees) representing its orientation in world space.
    * Pygine's camera typically looks along its local **-Z axis**.
    * **Yaw (Y-rotation):** Controls the left/right look.
    * **Pitch (X-rotation):** Controls the up/down look.
    * **Roll (Z-rotation):** Typically kept at `0.0` for standard camera views.
    * **Usage:**
        ```python
        main_camera.rotation.y = 45.0   # Rotate camera 45 degrees to the right (yaw)
        main_camera.rotation.x = -30.0  # Rotate camera 30 degrees downwards (pitch)
        ```
* **(Other attributes like FOV, near/far clip planes are internal for now):** While not directly exposed for manipulation in v0.1, internal parameters like Field of View (FOV) and near/far clipping planes (which define the visible range of the camera) exist and are handled by the engine.

### Usage Example

You will typically modify `main_camera.position` and `main_camera.rotation` within an `obj.update` function (like the `game_camera_update` function in the [Getting Started](Getting-Started) tutorial) to implement dynamic camera behaviors (e.g., third-person follow, first-person control, cinematic shots).

```python
# Example from Getting Started (simplified)
# Assuming 'camera_controller' is an obj instance with this update function assigned
def game_camera_update(active_cam, delta_time):
    # ... (logic to calculate target_pos and look_direction based on player) ...

    # Smoothly move the camera
    active_cam.position.x += (target_pos.x - active_cam.position.x) * lerp_factor
    active_cam.position.y += (target_pos.y - active_cam.position.y) * lerp_factor
    active_cam.position.z += (target_pos.z - active_cam.position.z) * lerp_factor

    # Make the camera look at the player
    # ... (logic to calculate pitch_radians and yaw_radians) ...
    active_cam.rotation.x = math.degrees(pitch_radians)
    active_cam.rotation.y = math.degrees(yaw_radians)
    active_cam.rotation.z = 0.0
```

---

## `Scene Camera`

This is the second camera you may use. It is made for you to freely move around and through objects.

Just remember that the `Main Camera` and the `Scene Camera` share the same position and rotation, so if one moves, the other one does too.

### Controls

Here are the built-in controls :

WASD = Move around.

A/E = Go Up/Down.

Arrow Keys/Left Click = Look Around.