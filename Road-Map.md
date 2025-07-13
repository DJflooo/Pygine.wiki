# Pygine's Road Map

I have many things I wanna add to Pygine. Here, you will find a simplified road map for every near updates that are coming.

**Updates will not be consistent, so some might be added a few weeks after the previous one, while some might be more than a year after.**

---

## v0.1: Beta Testing (Current Version)

### Core Features:

* Objects: Fundamental `obj` class for representing entities in the scene.

* Rendering: Basic 3D object rendering pipeline.

* Basic Scene: Management of objects within a game world.

* `.obj` Model Support: Ability to load and display 3D models from `.obj` files.

* Custom Textures: Support for applying custom image textures to objects.

* Basic Collision Detection: Initial implementation of collision detection.

* Input Handling: Basic keyboard and mouse input (e.g., `Input.is_key_down`, `is_key_pressed`).

* Delta Time: Provides `get_delta_time()` for frame-rate independent logic.

* Camera System: `main_camera` and `active_camera()` for scene view.

## v0.2: Interfaces and Images (Next Version)

**Focus:** Expanding visual capabilities and adding foundational utilities.

### To Be Added:

* 2D Image Objects: Introduce a dedicated `Image` or `Sprite` object type for 2D graphics (UI elements, 2D game components).

* Simple UI Support: Basic functionalities for user interfaces (e.g., clickable buttons, static UI elements).

* Pygine-Custom Methods:

  * `Instantiate()`: A method for dynamically creating new objects from prefabs or existing objects during runtime.

  * `Destroy()`: A method to remove objects from the scene during runtime.

  * `Refresh()`: A method to update an object's internal state or rendering properties.

  * Others (e.g., `FindObject`, `FindObjectsByTag` for scene querying).

* Multiple Lights Rendering Support: Allow for more than one light source in a scene (e.g., directional, point, spot lights).

* Scene Camera 'Debug Mode': Implement debugging tools within the editor/play mode.

## v0.3: Builds & Modularity

**Focus:** Enabling deployable projects and introducing a more flexible object architecture.

### To Be Added:

* Project Building: Functionality to package a Pygine project into a standalone executable or distributable format.

* UI Text Support: Ability to display dynamic text elements within the UI.

* Component-Based Object Behavior: A system where `obj` instances can have multiple "components" attached (e.g., `RigidbodyComponent`, `MeshRendererComponent`, custom `PlayerControllerComponent`). This is a significant architectural shift that greatly improves flexibility and reusability.

* Improved Asset Pipeline: More robust loading and management for models, textures, and other assets.

## v0.4: Physics and Performance

**Focus:** Enhancing realistic interactions and optimizing engine performance.

### To Be Added:

* Advanced Physics System:

  * Rigidbodies: Automatic handling of physical properties like mass, friction, and restitution for objects.

  * Forces & Torque: Ability to apply forces and rotational forces to objects.

  * Constraints: (e.g., hinges, fixed joints) for more complex physical setups.

* Collision Layers/Masks Refinement: More granular control over which layers collide with each other (beyond simple true/false).

* Occlusion Culling / Frustum Culling: Optimizations to only render objects visible to the camera, improving performance for complex scenes.

* Basic Scene Graph Optimizations: Potentially using spatial partitioning for faster collision queries and rendering.

* Performance Profiling Tools: Basic in-engine tools to measure frame rate, CPU/GPU usage, and identify bottlenecks.

## v0.5: Audio and Animation

**Focus:** Bringing life to games with sound and movement.

### To Be Added:

* Audio System:

  * Sound Effects: Playing one-shot sounds.

  * Background Music: Looping audio playback.

  * Positional Audio: Sounds that emanate from specific points in 3D space.

* Basic Animation System:

  * Keyframe Animation: Support for animating object properties (position, rotation, scale) over time.

  * Skeletal Animation (not sure): If possible, support for animating character models with bones.

* Event System: A more robust way for objects to communicate with each other (e.g., when a player picks up an item, or an enemy takes damage).

## Beyond v0.5: Expanding Horizons

* Input Manager Overhaul: More flexible input mapping (rebindable keys, gamepad support).

* Networking: Basic multiplayer capabilities (don't expect something crazy).

* Scripting API Enhancements: More exposed engine functionalities to Python scripts.

* Post-Processing Effects: (e.g., bloom, depth of field, color grading) for visual fidelity.

* Particle System: For effects like explosions, smoke, fire.

* Terrain System: Tools for creating and managing large outdoor environments.

* Editor Enhancements: Visual Editor instead of doing everything by coding (a bit like Unity/Unreal). Probably for 0.8, 0.9 or 1.0.