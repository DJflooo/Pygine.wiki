# Pygine Dictionary: `obj` Class Reference

The `obj` class is the fundamental building block for every interactive or visible entity within your Pygine game world. Understanding how to create, configure, and control `obj` instances is central to developing with Pygine.

---

## 3.2 `obj` Class Reference

### Constructor

When you create a new `obj`, you can pass various arguments to define its initial properties:

```python
obj(
    name: str = "Unnamed",
    model: Model = None,
    collider: Union[AABB, OBB] = None, # Typically an AABB for local colliders
    is_trigger: bool = False,
    color: float4 = None, # Defaults to magenta if None
    tag: str = "Default",
    layer: int = 1,
    is_static: bool = False
)
```

* `name` (`str`, default: `"Unnamed"`): A unique string identifier for this specific object instance, useful for debugging, logging, or finding objects by name.

* `model` (`Model`, default: `None`): A `Model` object (like `cube_model`, `pyramid_model`, `sphere_model`, or one loaded via `load_model_func`). This determines the visual mesh of the object. If `None`, the object will still exist and have properties, but won't render unless a model is assigned later.

* `collider` (`Union[AABB, OBB]`, default: `None`):

Defines the shape used for collision detection for this object.

You'll typically assign an `AABB` (Axis-Aligned Bounding Box) here. If an `AABB` is provided, Pygine considers it to be in the object's local space and automatically transforms it into a world-space `OBB` (Oriented Bounding Box) for accurate collision checks (when using a built-in shape, the `AABB`'s scale will *always* be 2.0, 2.0, 2.0).

* `is_trigger` (`bool`, default: `False`):

If `True`, this object's collider will only detect overlaps (`on_trigger_enter`/`exit` callbacks will fire) but won't cause physical responses (like pushing other objects or stopping movement). Useful for detection zones (e.g., score zones, damage zones).

If `False`, it's a "solid" collider that participates in physical interactions.

* `color` (`float4`, default: `None`): The object's RGBA color. This color is used if no texture is assigned, or it can tint the texture if one is present. Defaults to magenta if `None`.

* `tag` (`str`, default: `"Default"`): A string label (e.g., `"Player"`, `"Enemy"`, `"Ground"`, `"Collectible"`) for quickly identifying categories of objects in collision callbacks or when searching the scene.

* `layer` (`int`, default: `1`): An integer representing the object's collision layer. Used in conjunction with `CollisionManager` to define fine-grained rules about which objects can collide or trigger with each other. Layers should typically be powers of 2 (1, 2, 4, 8, etc.).

* `is_static` (`bool`, default: `False`):

If `True`, the object is assumed to be completely immobile in the world (e.g., floors, walls, fixed scenery).

Setting an object as static allows Pygine's collision detection system to perform optimizations and avoid unnecessary checks against it, improving performance, especially for large environments.

## Key Attributes

These attributes hold the current state of your obj and can be read or modified directly.

* `id` (`int`): A unique integer ID automatically assigned to each `obj` instance by Pygine.

* `name` (`str`): The name string assigned in the constructor.

* `position` (`float3`): The object's local position relative to its parent `obj`. If the object has no parent, this is its world-space position.

* `rotation` (`float3`): The object's local Euler angles (in degrees, YXZ order of application) relative to its parent. Controls the object's orientation.

* `scale` (`float3`): The object's local scale relative to its parent. Controls the object's size.

* `model` (`Model`): The `Model` object currently assigned to this `obj` for rendering. Can be changed at runtime.

* `collider` (`Union[AABB, OBB]`): The `AABB` or `OBB` object assigned as its collision shape. Can be `None`.

* `is_trigger` (`bool`): The current trigger status (read-only after construction unless collider is reassigned).

* `is_static` (`bool`): The current static status (read-only after construction).

* `velocity` (`float3`): The object's world-space linear velocity. Manipulate this attribute directly to apply movement over time, especially for physics-driven objects.

* `acceleration` (`float3`): The object's world-space linear acceleration. While `velocity` is often directly set, `acceleration` can be used for more complex physics (e.g., continuous forces) and is used by Pygine for gravity.

* `apply_gravity` (`bool`): If `True`, Pygine's physics system will automatically apply a downward force (gravity) to this object's velocity each frame.

* `gravity_multiplier` (`float`, default: `1.0`): Scales the effect of gravity on this specific object. A value of 0.0 disables gravity for this object (if `apply_gravity` is `True` it will still try to apply a 0.0 force). A value of 2.0 makes gravity twice as strong.

* `is_grounded` (`bool`): A common flag used in platformer games to track if a character is currently standing on solid ground. Note: This flag is not automatically managed by Pygine's physics; you need to manage it yourself within your on_collision_enter and on_collision_exit callbacks (as shown in the [Getting Started](Getting Started) tutorial).

* `color` (`float4`): The object's current RGBA color. Can be changed at runtime.

* `texture` (`Texture`): The `Texture` object currently applied to this `obj`. Can be changed at runtime.

## Update and Collision Callbacks

These are special attributes that you assign your own Python functions to. Pygine will automatically call these functions at specific times during the game loop (for update) or when collision events occur.

* `obj.update`: `Callable[[Camera, float], None]`

A function assigned to this attribute will be called every frame for this object.

It receives two arguments: `current_active_camera` (the camera currently being used for rendering) and `delta_time` (the time elapsed since the last frame).

This is where you implement your object's custom logic: movement, AI, input handling, animations, etc.

Example:

```python
def player_movement_logic(active_cam, dt):
    # Implement player movement using Input and dt
    pass
player.update = player_movement_logic
```

* `obj.on_collision_enter`: `Callable[['obj', 'obj', float3], None]`

Called once in the very first frame that this object's solid collider (where `is_trigger` is `False`) starts touching another solid collider.

* `obj.on_collision_stay`: `Callable[['obj', 'obj', float3], None]`

Called in every frame while this object's solid collider continues to touch another solid collider. Useful for continuous effects or maintaining `is_grounded` state.

* `obj.on_collision_exit`: `Callable[['obj', 'obj', float3], None]`

Called once in the very first frame that this object's solid collider stops touching another solid collider.

* `obj.on_trigger_enter`: `Callable[['obj', 'obj', float3], None]`

Called once in the very first frame that this object's trigger collider (`is_trigger` is `True`) starts overlapping any other collider (solid or trigger).

* `obj.on_trigger_exit`: `Callable[['obj', 'obj', float3], None]`

Called once in the very first frame that this object's trigger collider stops overlapping another collider.

### Callback Arguments:

* `self_obj`: The `obj` instance that owns this specific callback (i.e., the object whose `on_collision_enter` or `on_trigger_enter` method is being called).

* `other_obj`: The `obj` instance that `self_obj` collided or triggered with.

* `collision_normal` (`float3`): A vector indicating the direction of the collision.

For `on_collision_enter`/`stay`/`exit`, it points from `other_obj` to `self_obj` at the point of impact. It's often used to determine the surface hit (e.g., if `collision_normal.y > 0.7`, `self_obj` hit something below it, indicating ground).

For triggers, its meaning can be less direct but still indicates an overlap direction.

## Transformation Methods

These methods are used to control the obj's position, rotation, and scale in the game world.

* `obj.MoveGlobal(x_or_vector: Union[float, float3, List[float]], y: float = None, z: float = None)`:

**Description:** Sets the object's world-space position to the specified coordinates. This method intelligently adjusts the object's local position relative to its parent to achieve the desired world position.

Usage:

```python
player.MoveGlobal(0, 10, 0)         # Sets player's world position to (0, 10, 0)
player.MoveGlobal(float3(0, 10, 0)) # Same as above, using float3
```

* `obj.TranslateGlobal(x_or_vector: Union[float, float3, List[float]], y: float = None, z: float = None)`:

**Description:** Moves the object by a specified delta vector in world-space. It adds the delta to the object's current world position.

Usage:

```python
player.TranslateGlobal(0, 0, -5 * get_delta_time()) # Moves player 5 units forward (along -Z) per second
```

* `obj.AddVelocityLocal(x_or_vector: Union[float, float3, List[float]], y: float = None, z: float = None)`:

**Description:** Adds a velocity vector specified in the object's local coordinate space to the object's current world-space velocity. This is useful for character movement where input (e.g., "forward") should be relative to the character's facing direction.

Usage:

```python
player.AddVelocityLocal(0, 0, -5) # Adds -5 units/sec along the player's local Z-axis (forward)
```

* `obj.Turn(x_or_vector: Union[float, float3, List[float]], y: float = None, z: float = None)`:

**Description:** Rotates the object by the given delta degrees on its local X, Y, and Z axes.

Usage:

```python
obj.Turn(0, 90 * get_delta_time(), 0) # Rotates the object 90 degrees per second around its local Y-axis
```

* `obj.Scale(x_or_float3: Union[float, float3, List[float]], y: float = None, z: float = None)`:

**Description:** Sets the object's local scale on its X, Y, and Z axes.

Usage:

```python
my_object.Scale(2.0, 2.0, 2.0)             # Uniformly scales to double its size
my_object.Scale(float3(2.0, 1.0, 0.5))     # Non-uniform scale (wider, normal height, shallower)
```

## Physics Methods

* `obj.SetVelocity(x_or_vector: Union[float, float3, List[float]], y: float = None, z: float = None)`:

**Description:** Sets the object's world-space velocity to a specific vector. This overrides any current velocity.

Usage:

```python
player.SetVelocity(0, 10, 0) # Sets an upward velocity of 10 units/sec, commonly used for jumps
```

## Utility Methods

* `obj.get_world_position() -> float3`:

**Description:** Calculates and returns the object's current world-space position, taking into account its own position attribute and the transformations of all its parent objects in the hierarchy.

* `obj.SetColor(x_or_vector: Union[float, float4, List[float]], y: float = None, z: float = None, w: float = None)`:

**Description:** Sets the object's RGBA color. You can provide a `float4` or individual float components.

Usage:

```python
my_object.SetColor(RED)            # Using a predefined float4 color
my_object.SetColor(1.0, 0.0, 0.0, 1.0) # Setting color directly (Red, Opaque)
```

* `obj.GetTag() -> str`:

**Description:** Returns the string tag assigned to the object.

* `obj.GetLayer() -> int`:

**Description:** Returns the integer layer assigned to the object.

## Hierarchy Methods and Properties

* `obj.parent: obj` (Property Getter/Setter):

Description: Gets or sets the parent `obj` of this object. When you set a parent, this `obj` becomes a child of the specified parent, and its position, rotation, and scale become relative to that parent. Setting a parent automatically adds self to the parent's internal list of children and updates internal physics state for efficient calculations.

Usage:

```python
child_obj.parent = parent_obj # Makes child_obj a child of parent_obj
```

* `obj.add_child(child_obj: 'obj')`:

**Description:** A convenience method to add another `obj` as a child of this object. This is equivalent to setting `child_obj.parent = self`.

Usage:

```python
player.add_child(hat) # Attach a hat object to the player
```

* `obj.remove_child(child_obj: 'obj')`:

**Description:** Removes a specified child `obj` from this object. This is equivalent to setting `child_obj.parent = None`, which effectively detaches the child from the parent, making its transformations world-space again.