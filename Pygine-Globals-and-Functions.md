# Pygine Dictionary: Core Globals & Functions

This is your go-to reference for classes, functions, and variables unique to Pygine that are globally available in your `.pyg` scripts.

---

## Core Engine Globals & Functions

These are automatically available for use when you write your `.pyg` scripts.

### `obj`

* **Description:** The fundamental building block of your game world. Every interactive or visible entity in your scene (players, enemies, environment pieces, cameras, etc.) is an `obj` instance.
* **Creation Example:**
    ```python
    my_object = obj("MyObjectName", model=cube_model, color=float4(1,0,0,1))
    ```
* **See also:** For a full, detailed reference, refer to the **[Obj Class Reference](Obj-Class-Reference)** page.

### `Input`

* **Description:** A static class for querying the current state of keyboard and mouse input. It allows you to detect if a key is currently held down, was just pressed, or was just released.
* **Methods:**
    * `Input.is_key_down(key_code: str) -> bool`:
        * Returns `True` if the key identified by `key_code` is currently being held down.
        * **Example:**
            ```python
            if Input.is_key_down("W"): # Checks if the 'W' key is currently pressed
                # Player is moving forward
            ```
    * `Input.is_key_pressed(key_code: str) -> bool`:
        * Returns `True` if the key was just pressed down in the **current frame**. This is ideal for single-action events like jumping, firing a weapon, or pausing the game, ensuring the action only triggers once per press.
        * **Example:**
            ```python
            if Input.is_key_pressed("SPACE"): # Checks if the 'SPACE' key was just pressed
                # Initiate a jump
            ```
    * `Input.is_key_released(key_code: str) -> bool`:
        * Returns `True` if the key was just released (lifted up) in the **current frame**.
        * **Example:**
            ```python
            if Input.is_key_released("R"): # Checks if the 'R' key was just released
                # Trigger a reload animation
            ```
* **`key_code` Values:** Use standard uppercase characters for letters ("A", "Z"), "SPACE" for the spacebar, and specific strings for special keys: "ESCAPE", "LEFT_SHIFT", "RIGHT_SHIFT", "LEFT_CONTROL", "RIGHT_CONTROL", "LEFT_ALT", "RIGHT_ALT", "TAB", "RETURN", "BACKSPACE", "DELETE", "UP", "DOWN", "LEFT", "RIGHT" (for arrow keys).

### `cube_model`, `pyramid_model`, `sphere_model`

* **Description:** Pre-loaded `Model` objects representing a unit cube, a unit pyramid, and a unit sphere. These are highly useful for prototyping, creating simple geometry, or acting as placeholders before custom models are loaded.
* **Usage:** Assign directly to an `obj`'s `model` parameter during creation.
* **Example:**
    ```python
    my_box = obj("Box", model=cube_model, color=float4(1, 0, 0, 1))
    my_cone = obj("Cone", model=pyramid_model, color=float4(0, 1, 0, 1))
    my_ball = obj("Ball", model=sphere_model, color=float4(0, 0, 1, 1))
    ```

### `Scene`

* **Description:** The central manager for all active `obj` instances in your game world. Objects *must* be added to the `Scene` for Pygine to manage them, render them, process their `update` methods, and include them in collision detection.
* **Methods:**
    * `Scene.add_object(obj_instance: obj)`:
        * Adds an `obj` to the scene. Once added, its assigned `update` method (if any) will be called every frame, it will be rendered, and it will be checked for collisions.
        * **Example:**
            ```python
            Scene.add_object(player)
            Scene.add_object(ground)
            ```
    * `Scene.remove_object(obj_instance: obj)`: (Implicit, but good to mention for completeness) Removes an object from the scene. It will no longer be updated, rendered, or participate in collisions.

### `main_camera`

* **Description:** The default `Camera` object that Pygine uses for rendering your scene. You will typically manipulate its `position` and `rotation` to control the viewpoint of your game.
* **Type:** `Camera` (see the [Camera Class Reference](Camera-Class-Reference) for more details on Camera objects).
* **Usage:**
    ```python
    main_camera.position.x = 10.0  # Move the camera's X position
    main_camera.rotation.y = 45.0  # Rotate the camera around its Y axis
    ```

### `float3`, `float4`

* **Description:** Custom vector classes in Pygine designed for representing 3D (`float3`) and 4D (`float4`) floating-point values. They are essential for handling:
    * **`float3`**: Positions (X, Y, Z), rotations (Euler angles X, Y, Z), and scales (X, Y, Z).
    * **`float4`**: Colors (Red, Green, Blue, Alpha - RGBA) and internally for quaternions.
* **Construction:**
    ```python
    pos = float3(x_value, y_value, z_value)
    color = float4(red_value, green_value, blue_value, alpha_value)
    ```
* **Attributes:**
    * `float3`: `.x`, `.y`, `.z`
    * `float4`: `.x`, `.y`, `.z`, `.w` (or `.r`, `.g`, `.b`, `.a` for colors)
* **Operations:** Support standard component-wise arithmetic operations (`+`, `-`, `*`, `/`) with other `float3`/`float4` instances or scalar numbers.
    ```python
    new_pos = old_pos + float3(0, 1, 0) # Move 1 unit up
    scaled_vec = my_vec * 2.0         # Double the length of the vector
    result_color = RED + GREEN        # Combine colors
    ```
* **Methods:**
    * `my_float3.normalize()`: Normalizes the vector, converting it into a unit vector (length 1.0) while preserving its direction. Returns `self` for chaining.
    * `my_float3.magnitude()`: Returns the length (magnitude) of the vector.
    * `my_floatN.to_list()`: Returns a standard Python list representation of the vector's components (e.g., `[x, y, z]` or `[r, g, b, a]`).

### `active_camera() -> Camera`

* **Description:** A function that returns the `Camera` object currently active for rendering. In most basic Pygine applications, this will be `main_camera`, but it provides flexibility if you implement camera switching.
* **Usage:**
    ```python
    current_cam = active_camera()
    # Now you can use current_cam.position, current_cam.rotation, etc.
    ```

### `get_delta_time() -> float`

* **Description:** Returns the time elapsed in seconds since the last frame was rendered. This is absolutely crucial for making your game logic (movement, rotation, physics, timers) run consistently regardless of the computer's frame rate. By multiplying movement speeds or forces by `delta_time`, your objects will move at the same speed on fast and slow machines.
* **Usage:**
    ```python
    player_speed = 5.0 # Units per second
    player.TranslateGlobal(0, 0, -player_speed * get_delta_time()) # Moves consistently
    ```

### `load_model_func(file_path: str) -> Model`

* **Description:** A function to load a 3D model from an `.obj` file. It parses the mesh data (vertices, faces, normals, UVs) and returns a `Model` object. This `Model` object can then be assigned to an `obj`'s `model` parameter.
* **`file_path`:** Should be an absolute path or a path relative to `PROJECT_ROOT_DIR`. Always use `os.path.join()` for robustness across different operating systems.
* **Example:**
    ```python
    custom_model = load_model_func(os.path.join(PROJECT_ROOT_DIR, "assets", "models", "my_character.obj"))
    my_character_obj = obj("MyCharacter", model=custom_model, color=WHITE)
    ```

### `load_texture_func(file_path: str) -> Texture`

* **Description:** A function to load an image file as a texture. Pygine supports common image formats (e.g., `.png`, `.jpg`, `.bmp`). The loaded `Texture` object can be assigned to an `obj.texture` attribute for rendering with visual details, lighting, and transparency.
* **`file_path`:** Similar to `load_model_func`, use `os.path.join()` to construct the path.
* **Example:**
    ```python
    player.texture = load_texture_func(os.path.join(PROJECT_ROOT_DIR, "assets", "textures", "player_skin.png"))
    ```

### `PROJECT_ROOT_DIR`

* **Description:** A string constant that points to the absolute path of your Pygine game's root directory (where your `main.py` executable lives). This is incredibly useful for reliably locating your asset files (models, textures) without hardcoding paths that might break on different machines or when the project moves.
* **Usage:** Always combine `PROJECT_ROOT_DIR` with `os.path.join()` when referencing files outside of your script's immediate directory.
    ```python
    # Correct way to get a texture path
    texture_path = os.path.join(PROJECT_ROOT_DIR, "assets", "textures", "my_texture.png")
    ```