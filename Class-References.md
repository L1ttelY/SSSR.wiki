### Game
Represents the game window.

`OnInitScene();` is called when the game starts, and the code used to generate the scene goes here.
#### Input
Contains some functions for input handling

`KeyboardState` fetch keyboard state from game window

`MouseState` fecth mouse state from game window
### Transform
Represents a transformation, can form a hierarchy, and can has components attatched to create certain functionalities.

`AddComponent(newComponent);` add a new component to this transform

`RemoveComponent(toRemove);` remove a component from this transform

`GetComponent<T>` returns a component of type T from this transform

### Material
Stores a shader and corresponding parameters, this is the base class of all materials, you would need a material class for each shader.
#### MaterialDefault
Default material used to render 3D objects with Phong shading, can be generated from `MtlFile.LoadFile();`, can also be created using code
#### MaterialUnlit
Material that doesn't calculate lighting
#### MaterialUnlitSkybox
Same as `MaterialUnlit`, as the difference between skybox and normal object is handled in `SkyboxRenderer` class

`Use()` make this material the current active material
## File Loading
These classes are used to load assets. Assets are typically stored in the `Assets` folder, which should be copied to the folder containing the `.exe` file after building. You can call `FileUtils.AssetPath` to get the path of the Assets folder, if you're using the IDE, or if the Assets folder is copied to the built location.

For limitations on file loading, check [this page](https://github.com/L1ttelY/SSSR/wiki/Obj-and-Mtl-file-loader)
### FileUtils
A static class used to help loading files.

`AssetPath` get the current path of the Assets folder
### Shader
Stores an OpenGL program, should be created by using `Material` class

`Set...` functions are used to set uniforms of bound shader

`Use()` make this shader the current active shader
### MtlFile
Handles loading of a `.mtl` file. 

`LoadFile()` load a file, returns a dictionary contains names of generated materials and their names listed in the `.mtl` file.
### ObjFile
Handles loading of a `.obj` file.

`LoadFile()` load a file, returns a `MeshData` that represents the loaded model.

***
