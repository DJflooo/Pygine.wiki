# Pygine Script Snippets

This page provides ready-to-use code snippets for common game development tasks in Pygine. You can copy and paste these into your `.pyg` scripts as a starting point for your projects. Remember to adjust object names, paths, and specific values (`PLAYER_SPEED`, `JUMP_FORCE`, etc.) to fit your game's needs.

---

## 1. Essential Setup

These are foundational elements you'll likely need in every Pygine project.

### 1.1 Global Constants (Colors, Scales, Layers)

Define standard colors, common object scales, and collision layers to keep your code organized and readable.

```python
from core.collision_manager import CollisionManager
import os # Needed for os.path.join
import math # Needed for math functions
import numpy as np # Needed for vector-matrix multiplication if using advanced transformations

# --- Collision Layers ---
# Layers for collision filtering. Must be powers of 2.
LAYER_DEFAULT = 1          # 00001
LAYER_PLAYER = 2           # 00010
LAYER_ENEMY = 4            # 00100
LAYER_GROUND = 8           # 01000
LAYER_PROJECTILE = 16      # 10000

# --- Initialize Collision Rules ---
# Call this once at the start of your game (e.g., in your main .pyg script)
# By default, all layers in this list will collide with each other.
ALL_GAME_LAYERS = [LAYER_DEFAULT, LAYER_PLAYER, LAYER_ENEMY, LAYER_GROUND, LAYER_PROJECTILE]
CollisionManager.initialize_layer_collision_rules(ALL_GAME_LAYERS)

# Example: Custom collision rules (uncomment/modify as needed)
# CollisionManager.set_layer_collision(LAYER_PLAYER, LAYER_ENEMY, False) # Player ignores Enemy physically
# CollisionManager.set_layer_collision(LAYER_PLAYER, LAYER_PROJECTILE, False) # Player ignores Projectile physically
# CollisionManager.set_layer_collision(LAYER_GROUND, LAYER_PROJECTILE, False) # Projectiles ignore Ground

# --- Basic Colors (RGBA) ---
RED = float4(1.0, 0.0, 0.0, 1.0)
GREEN = float4(0.0, 1.0, 0.0, 1.0)
BLUE = float4(0.0, 0.0, 1.0, 1.0)
YELLOW = float4(0.6, 0.6, 0.1, 1.0)
ORANGE = float4(0.9, 0.5, 0.1, 1.0)
LIGHT_PINK = float4(1.0, 0.3, 0.3, 1.0)
CYAN = float4(0.0, 1.0, 1.0, 1.0)
PURPLE = float4(1.0, 0.0, 1.0, 1.0)
BROWN = float4(1.0, 1.0, 0.0, 1.0)
BLACK = float4(0.0, 0.0, 0.0, 1.0)
DARK_GREY = float4(0.3, 0.3, 0.3, 1.0)
GREY = float4(0.5, 0.5, 0.5, 1.0)
LIGHT_GREY = float4(0.7, 0.7, 0.7, 1.0)
WHITE = float4(1.0, 1.0, 1.0, 1.0)
TRANSPARENT = float4(0.0, 0.0, 0.0, 0.0)

# --- Basic Scales (float3) ---
SPAWN = float3(20.0, 1.0, 20.0)       # Large flat area
BIG_PLATF = float3(15.0, 1.0, 15.0)   # Large platform
PLATF = float3(10.0, 1.0, 15.0)       # Medium platform
SMALL_PLATF = float3(5.0, 1.0, 5.0)   # Small platform
HIGH_OBSTACLE = float3(1.0, 5.0, 10.0) # Tall and long obstacle
OBSTACLE = float3(1.0, 1.0, 10.0)     # Long obstacle
SMALL_OBSTACLE = float3(0.5, 0.8, 5.0) # Small, short obstacle
```

---

## 2. Character Controllers

These snippets provide basic logic for controlling a player character.

### 2.1 Basic Platformer Character Controller (W-S for Move, A-D for Turn, Space for Jump)

This controller allows a player obj to move forward/backward relative to its own facing direction (controlled by A/D for turning) and jump. It includes basic ground detection via collision callbacks.

```python
# --- Dependencies (make sure these are at the top of your script) ---
# from core.collision_manager import CollisionManager
# import os
# import math
# import numpy as np

# --- Assumes you have defined: ---
# obj: Your player obj instance (e.g., 'player = obj(...)')
# LAYER_PLAYER, LAYER_GROUND: Your collision layers
# player.is_grounded = False (add this attribute to your player obj after creation)

# --- Constants for Player Movement ---
PLAYER_MOVE_SPEED = 6.0    # Units per second (how fast the player moves horizontally)
PLAYER_ROT_SPEED = 180.0   # Degrees per second (how fast the player turns)
JUMP_FORCE = 16.0          # Upward velocity when jumping

# --- Helper Function ---
# Call this function to reset player position, e.g., on falling off the map
def Respawn_Player(player_obj):
    player_obj.MoveGlobal(0.0, 0.0, 0.0) # Reset to origin or specific spawn point
    player_obj.SetVelocity(0.0, 0.0, 0.0) # Stop all movement
    player_obj.is_grounded = False
    print(f"{player_obj.name} respawned!")

# --- Player Collision Callbacks ---
# Assign these functions to your player.on_collision_enter, etc.
# Example: player.on_collision_enter = on_player_collision_enter

def on_player_collision_enter(self_obj, other_obj, collision_normal):
    # print(f"[{self_obj.name}] JUST COLLIDED with [{other_obj.name}]! Normal: {collision_normal}")

    # Stop upward motion if hitting head on something (collision from below)
    if collision_normal.y < -0.7: # If normal points mostly downwards (e.g., (0, -1, 0))
        self_obj.velocity.y = 0

    # Detect ground contact (collision from above)
    if collision_normal.y > 0.7: # If normal points mostly upwards (e.g., (0, 1, 0))
        self_obj.is_grounded = True
    
    # Example: If player hits an obstacle, respawn
    if other_obj.GetTag() == "Obstacle":
        Respawn_Player(self_obj)

def on_player_collision_stay(self_obj, other_obj, collision_normal):
    # print(f"[{self_obj.name}] IS COLLIDING with [{other_obj.name}]... Normal: {collision_normal}")
    
    # Continuously check for ground contact
    if collision_normal.y > 0.7:
        self_obj.is_grounded = True

def on_player_collision_exit(self_obj, other_obj, collision_normal):
    # print(f"[{self_obj.name}] STOPPED COLLIDING with [{other_obj.name}]! Normal: {collision_normal}")
    
    # If player leaves ground object, set is_grounded to False
    # You might want to refine this (e.g., only set false if NO ground contact is made with ANY ground object)
    if other_obj.GetTag() == "Ground": # Or check if layer is LAYER_GROUND
        self_obj.is_grounded = False

def on_player_trigger_enter(self_obj, other_obj, collision_normal):
    # print(f"[{self_obj.name}] JUST ENTERED trigger zone of [{other_obj.name}]! Normal: {collision_normal}")
    
    # Example: Player falls into a "Void" trigger zone
    if other_obj.GetTag() == "Void":
        Respawn_Player(self_obj)

def on_player_trigger_exit(self_obj, other_obj, collision_normal):
    # print(f"[{self_obj.name}] JUST EXITED trigger zone of [{other_obj.name}]! Normal: {collision_normal}")
    pass # No action needed on exit from void typically

# --- Player Update Logic ---
# Assign this function to your player.update
# Example: player.update = player_platformer_update

def player_platformer_update(self_obj, current_active_camera, delta_time):
    # --- Handle Movement Input ---
    # Reset horizontal velocity to zero for this frame's calculation to prevent gliding
    self_obj.SetVelocity(0.0, self_obj.velocity.y, 0.0) 

    desired_local_z_move_input = 0.0 # Forward/backward
    rotation_input_y = 0.0           # Left/right turning

    if Input.is_key_down("W"):
        desired_local_z_move_input -= 1.0 # Forward (relative to player's -Z)
    if Input.is_key_down("S"):
        desired_local_z_move_input += 1.0 # Backward (relative to player's -Z)

    # --- Handle Rotation Input (A/D for turning player) ---
    if Input.is_key_down("A"):
        rotation_input_y += 1.0 # Turn left (positive Y rotation)
    if Input.is_key_down("D"):
        rotation_input_y -= 1.0 # Turn right (negative Y rotation)

    # Apply Player Rotation
    if abs(rotation_input_y) > 1e-6: # Check if there's significant input
        self_obj.Turn(0.0, rotation_input_y * PLAYER_ROT_SPEED * delta_time, 0.0)

    # --- Apply Player Movement based on Player's Own Orientation ---
    if abs(desired_local_z_move_input) > 1e-6:
        # Get the player's current forward vector based on its rotation
        player_yaw_matrix = matrix_from_euler_angles(0, self_obj.rotation.y, 0)
        local_forward = np.array([0.0, 0.0, -1.0], dtype='f4') # Pygine's local Z-axis for forward
        world_forward_vector = player_yaw_matrix @ local_forward

        # Add velocity in the calculated world-forward/backward direction
        self_obj.velocity.x += world_forward_vector[0] * -desired_local_z_move_input * PLAYER_MOVE_SPEED
        self_obj.velocity.z += world_forward_vector[2] * -desired_local_z_move_input * PLAYER_MOVE_SPEED

    # JUMPING:
    if Input.is_key_pressed("SPACE") and self_obj.is_grounded:
        self_obj.SetVelocity(float3(self_obj.velocity.x, JUMP_FORCE, self_obj.velocity.z))
        self_obj.is_grounded = False
        # print("Jump initiated!")

# --- Setup Player Object ---
# (Example, adapt this for your player creation)
# player = obj(
#     "Player", model=pyramid_model, color=GREEN,
#     tag="Player", layer=LAYER_PLAYER
# )
# player.Scale(0.5, 0.5, 0.5)
# player.collider = AABB.from_center_and_size(float3(0, 0, 0), float3(2.0, 2.0, 2.0))
# player.is_trigger = False
# player.apply_gravity = True
# player.is_grounded = False # IMPORTANT: Add this custom attribute!

# --- Assign Callbacks and Update Function to your Player Obj ---
# player.update = player_platformer_update
# player.on_collision_enter = on_player_collision_enter
# player.on_collision_stay = on_player_collision_stay
# player.on_collision_exit = on_player_collision_exit
# player.on_trigger_enter = on_player_trigger_enter
# player.on_trigger_exit = on_player_trigger_exit
```

---

## 3. Camera Controllers

Snippets for controlling your game camera.

### 3.1 Third-Person Follow Camera

This camera follows a target obj (e.g., your player) from a set distance and height, always looking at the target. It includes smoothing for a more cinematic feel.

```python
# --- Dependencies (make sure these are at the top of your script) ---
# import math
# import numpy as np

# --- Assumes you have: ---
# main_camera: The global Camera object
# player: Your player obj instance (or any obj you want to follow)

# --- Constants for Camera Follow ---
CAMERA_FOLLOW_DISTANCE = 10.0 # How far behind the target the camera should be
CAMERA_HEIGHT_OFFSET = 3.0    # How high above the target the camera should be
CAMERA_SMOOTH_SPEED = 5.0     # How quickly the camera moves to its target position (higher = snappier)

# --- Camera Update Logic ---
# Assign this function to a dummy obj's update, or directly to main_camera.update if it were an obj
# Example:
# main_camera_controller_obj = obj("Main Camera Controller")
# main_camera_controller_obj.update = third_person_follow_camera_update
# Scene.add_object(main_camera_controller_obj)

def third_person_follow_camera_update(self_obj, current_active_camera, delta_time):
    # Ensure this update is for the main camera
    if current_active_camera is not main_camera:
        return

    # --- CAMERA POSITION FOLLOW ---
    # Calculate the desired position of the camera behind the player, relative to player's facing direction.

    # Define the local offset for the camera relative to the player
    # +Z in local space means backward if player's forward is -Z (standard for OpenGL-like)
    local_offset_vector = np.array([0.0, CAMERA_HEIGHT_OFFSET, CAMERA_FOLLOW_DISTANCE], dtype='f4')

    # Get the player's full model matrix (includes position, rotation, scale)
    # We only need the rotation part to transform the offset direction
    player_model_matrix = player.get_model_matrix()
    player_rotation_matrix_3x3 = player_model_matrix[:3, :3]

    # Transform the local offset into world space based on player's current orientation
    world_offset_vector = player_rotation_matrix_3x3 @ local_offset_vector
    
    # Calculate the target world position for the camera
    target_camera_position = float3(
        player.position.x + world_offset_vector[0],
        player.position.y + world_offset_vector[1],
        player.position.z + world_offset_vector[2]
    )

    # Smoothly move camera towards target position (linear interpolation)
    # Clamp factor to prevent overshooting, especially with varying frame rates
    pos_lerp_factor = min(1.0, CAMERA_SMOOTH_SPEED * delta_time)

    current_active_camera.position.x += (target_camera_position.x - current_active_camera.position.x) * pos_lerp_factor
    current_active_camera.position.y += (target_camera_position.y - current_active_camera.position.y) * pos_lerp_factor
    current_active_camera.position.z += (target_camera_position.z - current_active_camera.position.z) * pos_lerp_factor

    # --- CAMERA ROTATION (LOOK-AT) ---
    # Make the camera always look at the player's position.

    # Vector from camera's current (interpolated) position to player's position
    look_direction = float3(
        player.position.x - current_active_camera.position.x,
        player.position.y - current_active_camera.position.y,
        player.position.z - current_active_camera.position.z
    )
    
    # Normalize the look direction to a unit vector
    magnitude = math.sqrt(look_direction.x**2 + look_direction.y**2 + look_direction.z**2)
    if magnitude > 1e-6: # Avoid division by zero
        look_direction.x /= magnitude
        look_direction.y /= magnitude
        look_direction.z /= magnitude
    else:
        # Fallback if camera is exactly on player (should rarely happen with offset)
        look_direction = float3(0, 0, -1) # Default to looking along -Z

    # Calculate pitch (rotation around X-axis for up/down look)
    # For a camera looking down -Z, positive Y is up, so atan2(y, sqrt(x^2 + z^2)) gives pitch
    pitch_radians = math.atan2(look_direction.y, math.sqrt(look_direction.x**2 + look_direction.z**2))
    
    # Calculate yaw (rotation around Y-axis for left/right look)
    # For a camera looking down -Z, atan2(-x, -z) aligns with standard yaw calculations
    yaw_radians = math.atan2(-look_direction.x, -look_direction.z)

    # Convert radians to degrees and assign to camera's rotation
    current_active_camera.rotation.x = math.degrees(pitch_radians)
    current_active_camera.rotation.y = math.degrees(yaw_radians)
    current_active_camera.rotation.z = 0.0 # Keep roll at zero for standard camera

    # Optional: Normalize angles to keep them within 0-360 range (good for consistency)
    current_active_camera.rotation.x %= 360.0
    current_active_camera.rotation.y %= 360.0
```

---

## 4. Object Behaviors

Snippets for common non-player object interactions and animations.

### 4.1 Simple Rotating Obstacle

Makes an obj continuously rotate around its local Y-axis.

```python
# --- Assumes you have defined: ---
# obstacle: Your obstacle obj instance (e.g., 'obstacle = obj(...)')

# --- Constants ---
OBSTACLE_ROT_SPEED = 30.0 # Degrees per second

# --- Update Logic ---
# Assign this function to your obstacle.update
# Example: obstacle.update = simple_rotating_obstacle_update

def simple_rotating_obstacle_update(self_obj, current_active_camera, delta_time):
    # Rotate the obstacle around its local Y-axis
    self_obj.Turn(0, OBSTACLE_ROT_SPEED * delta_time, 0)
```

---

## 5. Scene Management

### 5.1 Adding Objects to Scene (Typical Initialization)

The basic setup for bringing your created `obj` instances into the game world for rendering, updating, and collision detection.

```python
# --- Assumes you have created your obj instances (e.g., player, ground, obstacle, etc.) ---
# Example:
# player = obj("Player", model=pyramid_model, ...)
# ground = obj("Ground", model=cube_model, ...)
# obstacle = obj("Obstacle", model=cube_model, ...)
# hat = obj("Hat", model=custom_hat_model, ...)
# main_camera_controller_obj = obj("Main Camera Controller")


# --- Add all game objects to the scene ---
# This is typically done once during your game's initialization phase.
Scene.add_object(player)
Scene.add_object(ground)
Scene.add_object(obstacle)
# If 'hat' is a child of 'player', you don't need to add it separately to the scene.
# Pygine will handle children automatically if the parent is in the scene.
# Scene.add_object(hat) # Only if hat is NOT parented to another object already in scene
Scene.add_object(main_camera_controller_obj) # If using a dummy object for camera logic
```

---

## 6. Asset Loading

### 6.1 Loading Custom Models

How to load `.obj` models for your objects, with basic error handling.

```python
# --- Dependencies (make sure these are at the top of your script) ---
# import os

# --- Example: Loading a Custom Model (.obj) ---
try:
    # Construct the absolute path to your .obj file using PROJECT_ROOT_DIR
    obj_file_path = os.path.join(PROJECT_ROOT_DIR, "assets", "models", "my_custom_model.obj")
    
    if os.path.exists(obj_file_path):
        custom_model_obj = obj(
            "CustomObject",
            model=load_model_func(obj_file_path), # Directly load the model
            color=WHITE, # Or any color
            tag="Interactable",
            layer=LAYER_DEFAULT,
            is_static=True # Set to False if it moves
        )
        custom_model_obj.Scale(1.0, 1.0, 1.0) # Adjust scale as needed
        # custom_model_obj.collider = AABB.from_center_and_size(float3(0,0,0), float3(2,2,2)) # Add collider if needed
        Scene.add_object(custom_model_obj)
        print(f"Loaded custom model from: {obj_file_path}")
    else:
        print(f"Warning: Custom OBJ file not found at {obj_file_path}. Skipping.")

except Exception as e:
    print(f"An error occurred while trying to load the custom OBJ model: {e}")
```

### 6.2 Loading Custom Textures

How to load textures for your objects, with basic error handling.

```python
# --- Dependencies (make sure these are at the top of your script) ---
# import os

# --- Example: Loading a Texture (.png, .jpg, etc.) ---
# Assign texture to an existing obj instance
# Example: player = obj(...)
# Example: obstacle = obj(...)

player_texture_path = os.path.join(PROJECT_ROOT_DIR, "assets", "textures", "player_skin.png")
loaded_player_texture = load_texture_func(player_texture_path)
if loaded_player_texture:
    player.texture = loaded_player_texture
    print(f"Loaded player texture from: {player_texture_path}")
else:
    print(f"Failed to load player texture at {player_texture_path}. Player will render with solid color.")

obstacle_texture_path = os.path.join(PROJECT_ROOT_DIR, "assets", "textures", "wall.png")
loaded_obstacle_texture = load_texture_func(obstacle_texture_path)
if loaded_obstacle_texture:
    obstacle.texture = loaded_obstacle_texture
    print(f"Loaded obstacle texture from: {obstacle_texture_path}")
else:
    print(f"Failed to load obstacle texture at {obstacle_texture_path}. Obstacle will render with solid color.")
```