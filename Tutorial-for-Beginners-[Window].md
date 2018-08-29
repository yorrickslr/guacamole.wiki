## Tutorial - Beginner
### 0 - Getting started and opening a window
*You can find the associated tutorial under* `tutorial/beginner/0_window`

##### First things first
---
The very first step is initializing guacamole. This important has to be done before anything else.
```cpp
gua::init(argc, argv);
```
As you can see, `gua` is the guacamole namespace. 
The next step is creating a scenegraph. The scenegraph is the central structure of guacamole rendering.
All nodes created afterwards will be added to the scenegraph, which will then be passed to the renderer. 
```cpp
gua::SceneGraph graph("main_scenegraph");
```
To identify the scenegraph, a name is given to it.
