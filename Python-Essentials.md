# Python Essentials for Pygine Developers

Pygine is built entirely with Python, so a solid understanding of core Python concepts is invaluable for creating games with the engine. This section highlights Python features and modules that you will frequently encounter and use in Pygine development.

**Understand that this is clearly just the basics of the basics.**

---

## 1.1 Basic Data Types and Structures

### Variables

* **`int` (Integer):** Whole numbers without a fractional component (e.g., `5`, `-10`, `100`).
    ```python
    my_int = 10
    ```

* **`float` (Floating-point number):** Decimal numbers (e.g., `3.14`, `0.5`, `10.0`). These are used extensively in Pygine for representing positions, rotations, scales, and colors.
    ```python
    my_float = 5.75
    position_x = 25.0
    ```

* **`str` (String):** Text enclosed in single or double quotes (e.g., `"Player Name"`, `'my_texture.png'`). Used for names, tags, file paths, etc.
    ```python
    player_name = "Hero"
    asset_file = 'model.obj'
    ```

* **`bool` (Boolean):** Represents truth values, either `True` or `False`. Used for flags, conditions, and logical checks (e.g., `is_grounded`, `is_trigger`).
    ```python
    is_game_over = False
    player_active = True
    ```

### Collections

* **`list` (List):** An ordered collection of items. Lists are **mutable**, meaning you can change their contents (add, remove, modify elements) after they are created.
    ```python
    my_list = [1, 2, 3]
    my_list.append(4)     # Adds 4 to the end: [1, 2, 3, 4]
    print(my_list[0])     # Accesses the first element, because lists start at 0 (output: 1)
    my_list[1] = 5        # Modifies the second element: [1, 5, 3, 4]
    ```

* **`tuple` (Tuple):** An ordered collection of items, similar to lists. However, tuples are **immutable**, meaning their contents cannot be changed after creation. They are often used for fixed-size data where the elements should not be modified.
    ```python
    my_tuple = (10, 20, 30)
    # my_tuple[0] = 5   # This would raise a TypeError because tuples are immutable
    ```
    Pygine's `float3` and `float4` types conceptually behave like fixed-size tuples for numerical data, though they are custom classes internally.

* **`dict` (Dictionary):** An unordered collection of **key-value pairs**. Each value is associated with a unique key. Dictionaries are **mutable** and highly useful for storing associated data, similar to how objects store properties or game entities might store attributes.
    ```python
    my_dict = {"name": "Player", "health": 100, "level": 1}
    print(my_dict["name"])    # Access value by key (output: Player)
    my_dict["health"] = 90    # Modify a value
    my_dict["score"] = 500    # Add a new key-value pair
    print(my_dict)            # Output: {'name': 'Player', 'health': 90, 'level': 1, 'score': 500}
    ```

* **`set` (Set):** An unordered collection of **unique** items. Sets are **mutable**. They are efficient for tracking unique relationships or for operations like checking membership, union, intersection, etc. (e.g., Pygine might use them internally to track objects currently `_colliding_with` another object).
    ```python
    my_set = {1, 2, 3, 2}  # Duplicate '2' is automatically removed
    print(my_set)         # Output: {1, 2, 3} (order may vary)
    my_set.add(4)
    print(3 in my_set)    # Output: True
    ```

---

## 1.2 Control Flow

Control flow statements dictate the order in which code instructions are executed.

### `if` / `elif` / `else`

Used for **conditional execution**, allowing your code to make decisions based on whether certain conditions are `True` or `False`.

```python
if player.is_grounded:
    print("Player is on solid ground.")
    # You might enable jump logic here
elif player.velocity.y > 0:
    print("Player is currently moving upwards.")
    # Perhaps disable ground-based actions
else:
    print("Player is falling or not on the ground.")
    # Handle mid-air state or landing preparation
```

### `for loops`

Used to iterate over sequences (like lists, tuples, strings, or ranges of numbers) or other iterable objects.

```python
# Iterate through a range of numbers (0 to 9)
for i in range(10):
    print(f"Loop iteration: {i}")

# Iterate through a list of game objects
# for game_obj in Scene.get_all_objects():
#     game_obj.update(main_camera, get_delta_time())
```

### `while loops`

Used to repeat a block of code as long as a specified condition remains True. Be careful with while loops in game development, as an infinite loop can freeze your game! They are generally not used for your main game loop, but for specific tasks that need to repeat until a condition is met.

```python
# Example: Waiting for a specific condition (simplified, generally not for main game loop)
timer = 0.0
while timer < 5.0:
    # Simulate some work being done over time
    timer += get_delta_time()
    # In a real game, you'd yield control back to the engine
    # This example would block the game if not handled carefully
print("Timer reached 5.0 seconds.")
```

## 1.3 Functions and Object-Oriented Programming (OOP)

### Functions (def)

Functions are reusable blocks of code that perform a specific task. They help organize your code, make it more readable, and prevent repetition. Be carefull to initiate your function **before** it is used for the first time, as it may cause errors !

```python
def greet(name):
    """
    This function takes a name and prints a greeting message.
    """
    print(f"Hello, {name}!")

# Call the function
greet("Pygine User") # Output: Hello, Pygine User!

# Functions can return values
def calculate_distance(pos1, pos2):
    # This assumes pos1 and pos2 are float3-like objects with x, y, z attributes
    dx = pos1.x - pos2.x
    dy = pos1.y - pos2.y
    dz = pos1.z - pos2.z
    return math.sqrt(dx**2 + dy**2 + dz**2)

# player_pos = player.get_world_position()
# ground_pos = ground.get_world_position()
# dist = calculate_distance(player_pos, ground_pos)
# print(f"Distance to ground: {dist}")
```

### Classes (class)

Classes are blueprints for creating objects. In Pygine, the obj class is a prime example; it's the blueprint for every interactive entity in your game. OOP allows you to model real-world concepts or game entities with their own data (attributes) and behaviors (methods).

```python
class MyComponent:
    """
    An example of a custom component class you might create.
    """
    def __init__(self, owner_object): # The constructor method
        self.owner = owner_object
        print(f"Component created for {self.owner.name}")

    def activate(self): # A method (behavior) of the class
        print("Component activated!")

# Example usage:
# First, you need an instance of an obj (or any object to be the 'owner')
# my_game_obj = obj("MyGameEntity")
#
# Then, create an instance of MyComponent, passing the owner object
# comp = MyComponent(my_game_obj)
# Output: Component created for MyGameEntity
#
# Call a method on the component instance
# comp.activate()
# Output: Component activated!
```
* `self`: Within a class method, self is a convention (and a requirement for the first parameter) that refers to the instance of the class itself. It allows methods to access and modify the specific object's attributes (e.g., self.owner, self.health) and call other methods of that object.

* `__init__`: This is a special method in Python classes, known as the constructor. It's automatically called when a new object (an "instance") of the class is created. It's typically used to initialize the object's attributes.

### Imports

Imports allow you to use code from other Python files (modules) or packages in your current script. This is how Pygine's core components become available to your `.pyg` scripts.

```python
import os                       # Imports the entire 'os' module
from core.datatypes import float3 # Imports only 'float3' from the 'core.datatypes' module
```

## 1.4 Useful Modules

Python's standard library and external packages provide powerful tools.

* `math` module: Provides standard mathematical functions and constants. You'll frequently use this for calculations involving angles, distances, and more complex physics.

```python
import math

angle_degrees = 90
angle_radians = math.radians(angle_degrees) # Convert degrees to radians
print(f"90 degrees in radians: {angle_radians}") # Output: ~1.5707...

sine_value = math.sin(angle_radians)
print(f"Sine of 90 degrees: {sine_value}")   # Output: 1.0 (or very close)

# Other useful functions: math.sqrt(), math.cos(), math.tan(), math.atan2(), math.degrees()
```

* `os.path`: Part of the os (operating system) module, os.path provides functions for manipulating file paths. This is crucial for correctly loading assets (models, textures) from your project, as it ensures paths work correctly across different operating systems (Windows uses \ for paths, Linux/macOS use /).

```python
import os

# Constructing a path to an asset
asset_folder = "assets"
texture_folder = "textures"
texture_name = "my_texture.png"

# Use os.path.join for cross-platform compatibility
full_path = os.path.join(asset_folder, texture_folder, texture_name)
print(f"Constructed path: {full_path}")
# On Windows: assets\textures\my_texture.png
# On Linux/macOS: assets/textures/my_texture.png

# Check if a file exists
if os.path.exists(full_path):
    print("Texture file found!")
else:
    print("Texture file not found.")
```

* `numpy` (NumPy): A fundamental package for scientific computing with Python. Pygine uses NumPy internally for high-performance numerical operations, especially with arrays and matrices for 3D transformations, vector math, and physics calculations. While you might not directly manipulate NumPy arrays often as a Pygine user, understanding its role can be helpful. The @ operator in Python can be used for matrix multiplication, often powered by NumPy.

```python
import numpy as np

# Example: Simple vector (conceptually similar to float3)
vec = np.array([1.0, 2.0, 3.0])
print(f"NumPy vector: {vec}")

# Example: Matrix multiplication (Pygine uses this internally for transforms)
# This is a conceptual example, Pygine handles this for you.
rotation_matrix = np.array([
    [0, -1, 0],
    [1,  0, 0],
    [0,  0, 1]
])
rotated_vec = rotation_matrix @ vec
print(f"Rotated vector (conceptual): {rotated_vec}")
```