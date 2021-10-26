A codebase to study graphics programming, rendering, modeling, post-processing, shading etc. techniques.

* 2021-10-25
    * highlighting hovered object with wireframe overlay
    * highlighting selected object with a yellow outline
    * Phong shading
    * Basic material system (ambient, diffuse, specular, shininess) per `MeshRenderer`
    * Multiple lights (point or directional)

![AureoLab Editor 2021-10-25 02-56-30](https://user-images.githubusercontent.com/6636020/138650706-43f57465-5406-4b56-86af-d8db31f6cc78.gif)


* 2021-10-08
    * display hovered object's name
    * Click to select object
    * ImGuizmo manipulation of selected object
    * Normal, UV, Depth debug visualizations

![AureoLab-Editor-2021-10-08-00-51-22](https://user-images.githubusercontent.com/6636020/136502095-e7ee4b5e-d337-489e-8832-85a68ed8d94e.gif)

# Features

* AureoLab engine with an app wrapper to create client apps that statically link to it.
* CMake based build system.
  * Each vendor/dependency is included in the project just as a `CMakeLists.txt` file in its own folder under `Aureolab/vendors`. 
  * CMake download their source code from GitHub and builds them under `_deps` folder. This way, we can study their source code, put breakpoints, and get meaningful debug messages that point to the relevant part of the dependency's code.
  * All dependency libraries are then linked to `AureoLab` engine.
  * It's a bit tricky to figure out correct `CMakeLists.txt` for each dependency. It requires lots of trial and error even if the dependency has a `CMakeLists.txt`. C++ build system is little bit decentralized/non-standard but so far I didn't encounter a dependency I was not able to wrap with CMake.
* Window app via GLFW. 
  * Inputs for mouse, keyboard
  * timer
* Logging via spdflog
* some math utilities (compose/decompose transform matrix)
* Event dispatch system (instead of listeners).
  * Adding new events, routing some. (from windowing system -> app -> layers and client app)
* loading OBJ files into BasicVertex
* Scene with ECS and some components

## API, Abstractions
* to support multiple back-ends. Currently only OpenGL but potentially can use DirectX, Vulkan etc.

## Apps

* Editor (See below)
* TestBed: both for visual "unit tests" of AureoLab and using AureoLab features in an unstructured app.
* ShaderBoy: shader visualizer that recompiles the shader if source file is modified.
* DependencyTestBed: another test bed that does not link to the AureoLab engine and directly uses the dependency libraries (instead of using AureoLab API)

Starting a new app: ... 
* Application class
* EntryPoint
* Layer system

## Editor

* Made using ImGui docking branch which provides dockable panels.
  * ImGui allows PassThrough for apps where `ImWindow`s hover over whole app window where actual output is rendered, i.e. rendering is done into the framebuffer of Windowing system. Or, no passthrough and render into a separate framebuffer
* To manipulate and visualize a Scene
  * Uses EnTT Entity-Component System (ECS)
  * Has a registry of entities which can have various components.
* Panels
  * Viewport Panel:
    * Scene is rendered into the viewport's FrameBuffer and it's content is displayed into Viewpoint ImWindow as texture.
  * Scene Hierarchy Panel:
    * List all objects in the scene
    * Select object by clicking on its name
    * Deselect object
  * Inspector Panel: Lists components of selected object/Entity
  * Main Menu Bar:
  * Other stats: FPS, viewport size.
* Editor Camera (move by holding Alt and left click: orbit, middle click: pan, right click: zoom. or scroll to zoom). Can change the FOV and roll too.
  * has a focus point, and orbits around it from a distance
* ImGuizmo for UI to transform selected object.
* Components
  * Tag: name of an object. Every object created into the scene it.
  * Transform: translation, rotation, scale vectors. Every object created into the scene it.
  * Mesh:
  * Mesh Renderer: