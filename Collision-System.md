
# Pygine Dictionary: Collision System Reference

Pygine's collision system is designed to handle interactions between objects in your 3D world, enabling physical responses and detection of overlaps.

---

## Collision System Reference

### `CollisionManager`

* **Description:** A static class that centrally manages collision rules and orchestrates the collision detection process between `obj` instances in the `Scene`.
* **Methods:**
    * `CollisionManager.initialize_layer_collision_rules(all_layers: List[int])`:
        * Initializes the engine's internal collision matrix.
        * By default, all layers provided in the `all_layers` list will be configured to collide with each other.
        * This function should be called **once at the start of your game** (typically in your main `.pyg` script).
        * **Example:**
            ```python
            ALL_GAME_LAYERS = [LAYER_DEFAULT, LAYER_PLAYER, LAYER_GROUND, LAYER_ENEMY]
            CollisionManager.initialize_layer_collision_rules(ALL_GAME_LAYERS)
            ```
    * `CollisionManager.set_layer_collision(layer1: int, layer2: int, collides: bool)`:
        * Explicitly sets or unsets whether objects on `layer1` should collide with objects on `layer2`. This allows for fine-grained control over interactions.
        * `collides=True`: Objects on these layers will collide (physical responses and `on_collision_` callbacks).
        * `collides=False`: Objects on these layers will ignore each other (they will pass through each other; only `on_trigger_` callbacks might fire if one is a trigger).
        * **Example:**
            ```python
            # Prevent players from colliding with enemies, allowing them to pass through
            CollisionManager.set_layer_collision(LAYER_PLAYER, LAYER_ENEMY, False)
            ```

### Collision Layers

* **Description:** Integer values used to categorize `obj` instances for collision filtering.
* **Definition:** You define these as constants in your main `.pyg` script.
* **Important:** Each layer must be a **power of 2** (e.g., 1, 2, 4, 8, 16, 32...). This seemingly odd requirement is because it allows Pygine to use efficient bitwise operations (like `OR |` and `AND &`) to quickly determine collision rules, similar to how many modern game engines handle collision matrices.
* **Example Definitions:**
    ```python
    LAYER_DEFAULT = 1    # 2^0
    LAYER_PLAYER = 2     # 2^1
    LAYER_ENEMY = 4      # 2^2
    LAYER_GROUND = 8     # 2^3
    LAYER_COLLECTIBLE = 16 # 2^4
    ```

### `AABB` (Axis-Aligned Bounding Box)

* **Description:** A simple, rectangular bounding volume defined by its `center` and `size`. An `AABB` is "axis-aligned" meaning its faces are always parallel to the world's X, Y, or Z axes.
* **Usage in Pygine:** When an `AABB` is assigned to `obj.collider`, it's considered to be in the object's **local space** (relative to the `obj`'s pivot). Pygine then automatically transforms this local `AABB` into a world-space `OBB` for accurate collision checks, taking into account the `obj`'s current world position, rotation, and scale.
* **Creation:**
    * `AABB.from_center_and_size(center: float3, size: float3) -> AABB`: Creates a new `AABB` instance.
        * `center` (`float3`): The local-space center of the bounding box relative to the `obj`'s pivot point. For models typically centered at their origin, `float3(0,0,0)` is common.
        * `size` (`float3`): The full dimensions (width, height, depth) of the box along its local axes.
* **Example:**
    ```python
    # Creates a 2x2x2 unit cube collider centered on the object's origin
    player.collider = AABB.from_center_and_size(float3(0, 0, 0), float3(2.0, 2.0, 2.0))
    ```

### `OBB` (Oriented Bounding Box)

* **Description:** A bounding box that can be arbitrarily rotated in 3D space, meaning its faces are *not necessarily* parallel to the world axes. `OBB`s provide more accurate collision detection for rotated objects than `AABB`s.
* **Usage in Pygine:** You generally **won't create `OBB`s directly** for `obj.collider` in your scripts. Pygine handles the conversion of your local `AABB`s into world-space `OBB`s internally (via `obj.get_world_collider()`) during collision checks to ensure precision.
* **Internal Creation Method (for reference - you usually won't call this):**
    * `OBB.from_aabb_and_transform(aabb: AABB, position: float3, world_rotation_matrix: np.ndarray, scale: float3) -> OBB`: This is used internally by Pygine to transform a local `AABB` into a world-space `OBB`, considering the object's world position, rotation (as a NumPy matrix), and scale.
