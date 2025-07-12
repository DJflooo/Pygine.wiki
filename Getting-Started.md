# Getting Started with Pygine

This guide will walk you through the essential steps to create and run your very first 3D application with Pygine.

(Just a quick disclaimer : all of this can seem a it scary, with so much written, but once again you don't necessarly need to understand eveything, only the things you 'need' to understand for later)

---

## 1. The Pygine Workflow

A typical Pygine application involves these core steps:

1.  **Imports:** Bring in the necessary Pygine components and other Python modules you'll need.
2.  **Layer Setup:** Define and configure collision layers for your game's objects to control physical interactions.
3.  **Utility Constants:** Define reusable `float3` and `float4` values for positions, scales, and colors, making your code cleaner.
4.  **Object Creation:** Instantiate `obj` objects, assigning them models, colors, tags, collision layers, and configuring their initial transforms (position, rotation, scale) and physics properties (like gravity).
5.  **Collider Definition:** Add Axis-Aligned Bounding Box (AABB) colliders to your objects if they need physical interaction or trigger detection.
6.  **Scene Population:** Add all created objects to the global `Scene` to make them part of the game world.
7.  **Logic Definitions:** Write Python functions for object updates (e.g., movement, rotation, AI behavior) and collision/trigger callbacks.
8.  **Callback Assignment:** Assign these functions to the respective `obj.update`, `obj.on_collision_enter`, etc., attributes of your objects.
9.  **Camera Setup:** Configure the game camera to follow players, provide a fixed view, or implement other camera behaviors.

---

## 2. Your First Pygine Script (`first_script.pyg`)

Let's get your hands dirty with a basic Pygine script. While you might not write every line from scratch immediately, understanding its structure is key!

### Setting Up Your Script

1.  Inside your Pygine project, navigate to the `scripts/` folder.
2.  Create a new file named `first_script.pyg` in this directory.
3.  Copy and paste the entire script provided below into `first_script.pyg`.
4.  To run it, simply launch `main.py` from your Pygine project root (e.g., by clicking the green "Run" arrow in VS Code, or running `python main.py` in your terminal). Pygine automatically detects and executes `.pyg` files in the `scripts/` directory.

### The Script Explained

Every Pygine game script (`.pyg` file) begins with essential imports and definitions to set up your game world.

```python
# Essential Pygine imports and globally available elements:
# These are core components provided by Pygine that you'll use to build your game.
# - obj: The fundamental building block for all interactive elements in your game world (players, enemies, environment objects).
# - Input: A utility to easily check keyboard and mouse input states (e.g., if a key is pressed or held down).
# - cube_model, pyramid_model, sphere_model: Pre-defined 3D mesh data for basic shapes, useful for placeholders or simple objects.
# - Scene: Your game's central manager for all objects. You add objects to the Scene to make them part of the game world.
# - main_camera: The default Camera object, providing a viewpoint into your 3D world.
# - float3, float4: Custom data types (vectors) for representing 3D positions/rotations/scales (float3) and colors/quaternions (float4).
# - active_camera(): A function that returns the currently active Camera object (either main_camera or another one you define).
# - get_delta_time(): Returns the time elapsed since the last frame. This is crucial for frame-rate independent movement and physics.
# - load_model_func(file_path): A function to load custom 3D models from .obj files.
# - load_texture_func(file_path): A function to load image files as textures to apply to your models.
# - PROJECT_ROOT_DIR: A global variable pointing to the base directory of your Pygine project, useful for constructing asset paths.

from core.collision_manager import CollisionManager # Used to set up which types of objects can collide with each other.
import os # Python's operating system module, used here for path manipulation (e.g., joining folder names).
import math # Provides mathematical functions like sine, cosine, square root, etc., commonly used in game logic. (everybody LOVES math)
import numpy as np # A powerful library for numerical operations, especially with arrays and matrices, often used internally by 3D engines.
from core.datatypes import AABB # Imports the Axis-Aligned Bounding Box class, used for defining basic collision shapes.

# --- 1. Define Collision Layers ---
# Collision layers help categorize game objects and define which categories can interact physically.
# Each layer is assigned a power of 2 (1, 2, 4, 8, etc.) because this allows them to be combined
# using bitwise operations (like OR `|` or AND `&`) for efficient collision rule management.
LAYER_DEFAULT = 1    # A general-purpose layer for objects that don't need special rules.
LAYER_PLAYER = 2     # Specifically for the player character.
LAYER_GROUND = 4     # For ground, platforms, or any static environment elements the player can stand on.
LAYER_ENEMY = 8      # Example layer for enemy characters or dangerous objects.

# Initialize collision rules:
# By default, all layers defined in `ALL_GAME_LAYERS` will collide with each other.
# This list is passed to the CollisionManager to set up the initial collision matrix.
ALL_GAME_LAYERS = [LAYER_DEFAULT, LAYER_PLAYER, LAYER_GROUND, LAYER_ENEMY]
CollisionManager.initialize_layer_collision_rules(ALL_GAME_LAYERS)

# Example of how to prevent specific layers from colliding:
# Uncomment the line below if you wanted the Player and Enemy layers to pass through each other.
# CollisionManager.set_layer_collision(LAYER_PLAYER, LAYER_ENEMY, False)

# --- 2. Define Reusable Colors (using float4) ---
# Defining colors as variables makes your code cleaner and easier to read.
# float4 is used because colors often have Red, Green, Blue, and Alpha (transparency) components.
RED = float4(1.0, 0.0, 0.0, 1.0) # Full Red, no Green, no Blue, fully Opaque (Alpha = 1.0)
GREEN = float4(0.0, 1.0, 0.0, 1.0) # Full Green, fully Opaque
WHITE = float4(1.0, 1.0, 1.0, 1.0) # Full Red, Green, Blue (results in White), fully Opaque
TRANSPARENT = float4(0.0, 0.0, 0.0, 0.0) # No color, fully Transparent (Alpha = 0.0)

# --- 3. Define Reusable Scales (using float3) ---
# Similar to colors, defining common scales as variables improves code clarity.
# float3 is used for scale as it has X, Y, and Z components.
PLATFORM_SCALE = float3(10.0, 1.0, 10.0) # Creates a wide, flat platform.
PLAYER_SCALE = float3(0.5, 0.5, 0.5) # Makes the player cube smaller.

# --- 4. Create Game Objects ---
# This section is where you instantiate (create) the actual objects that will populate your game world.

# Create a player object:
# Every game object (`obj`) needs a unique name.
player = obj(
    "MyPlayer",      # Unique name for this specific object instance.
    model=cube_model,    # Assigns the built-in cube mesh for its visual representation.
    color=GREEN,     # Sets the player's primary color.
    tag="Player",    # A string tag for quick identification (e.g., in collision checks).
    layer=LAYER_PLAYER # Assigns the player to its dedicated collision layer.
)
player.position.y = 5.0 # Sets the player's initial height in the world.
player.Scale(PLAYER_SCALE) # Applies the predefined player scale.
player.apply_gravity = True # Enables gravity for the player, making it fall if not supported.
player.velocity = float3(0, 0, 0) # Initializes the player's movement speed and direction to zero.
player.is_grounded = False # A custom flag to track if the player is currently on solid ground (important for jumping).

# Add a collider to the player:
# Colliders are invisible shapes used to detect physical interactions.
# An AABB (Axis-Aligned Bounding Box) is defined by its local center and total size.
# Pygine automatically converts this local AABB into an OBB (Oriented Bounding Box) in world space
# during collision checks, accounting for the object's position, rotation, and scale.
player.collider = AABB.from_center_and_size(float3(0, 0, 0), float3(2.0, 2.0, 2.0)) # Basic pre-given shapes will always be 2x2x2. If you import your own, you will have to do trial and error
player.is_trigger = False # False means it's a "solid" collider (causes physical response); True means it's a "trigger zone" (detects overlap without physical blocking).

# Load a texture for the player:
# Attempts to load an image file from the 'assets/textures' folder and apply it to the player.
player_texture_path = os.path.join(PROJECT_ROOT_DIR, "assets", "textures", "player_texture.png")
if os.path.exists(player_texture_path): # Checks if the texture file actually exists at the specified path.
    player.texture = load_texture_func(player_texture_path)
else:
    print(f"Warning: Player texture not found at {player_texture_path}")

# Create a ground platform:
ground = obj(
    "Ground",
    model=cube_model,
    color=WHITE,
    tag="Ground",
    layer=LAYER_GROUND,
    is_static=True # Static objects (like ground) don't move and are optimized for collision checks, improving performance.
)
ground.position.y = -2.0 # Positions the ground below the player.
ground.Scale(PLATFORM_SCALE) # Scales the cube into a large, flat platform.
ground.apply_gravity = False # Prevents the ground from falling due to gravity.

# Add a collider to the ground:
ground.collider = AABB.from_center_and_size(float3(0, 0, 0), float3(2.0, 2.0, 2.0))
ground.is_trigger = False