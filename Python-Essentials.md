# Python Essentials for Pygine Developers

Pygine is built entirely with Python, so a solid understanding of core Python concepts is invaluable for creating games with the engine. This section highlights Python features and modules that you will frequently encounter and use in Pygine development.

**Understand that this is clearly just the basics of the basics.**

---

## 2.1 Basic Data Types and Structures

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

## 2.2 Control Flow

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