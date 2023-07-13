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

`GetComponent<T>` returns a component of type `T` from this transform

`parent` change parent of this transform

### Material
Stores a shader and corresponding parameters, this is the base class of all materials, you would need a material class for each shader.

`Use()` make this material the current active material
#### MaterialDefault
Default material used to render 3D objects with Phong shading, can be generated from `MtlFile.LoadFile();`, can also be created using code
#### MaterialUnlit
Material that doesn't calculate lighting
#### MaterialUnlitSkybox
Same as `MaterialUnlit`, as the difference between skybox and normal object is handled in `SkyboxRenderer` class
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
### Game
表示游戏窗口.

`OnInitScene();` 会在程序开始时被调用一次,
#### Input
包含了一些用来处理输入的功能

`KeyboardState` 从游戏窗口中获取键盘状态

`MouseState` 从游戏窗口中获取鼠标状态

### Transform
表示一个变换, 可以形成一定结构, 也可以通过添加组件来实现一定功能

`AddComponent(newComponent);` 在这个变换上增加一个组件

`RemoveComponent(toRemove);` 从这个变换上删除一个组件

`GetComponent<T>` 返回一个`T`类的这个变换上的组件

`parent` 更改这个组件的父节点

### Material
储存着色器和对应的参数, 这是所有材质的基类, 你需要为每种不同的shader编写单独的材质类

`Use()` make this material the current active material
#### MaterialDefault
用于渲染3D模型的基本材质, 支持冯氏着色, 可以通过`MtlFile.LoadFile()`获取, 也可通过代码生成
#### MaterialUnlit
不考虑光照的材质
#### MaterialUnlitSkybox
与`MaterialUnlit`相同, 本应用于渲染天空盒, 但是天空盒需要的功能在`SkyboxRenderer`中实现了
## File Loading
这些类是用来处理资产的加载的. 资产一般会被存储在`Assets`文件夹中, 在生成项目时应把资产文件夹复制到包含`.exe`的文件夹中. 如果你在使用IDE, 或资产文件夹被正确安放, 你可以通过调用`FileUtils.AssetPath`来获取资产文件夹的位置.

对于资产加载中的限制, 请看 [this page](https://github.com/L1ttelY/SSSR/wiki/Obj-and-Mtl-file-loader)
### FileUtils
用于辅助资产加载的静态类.

`AssetPath` 获取资产文件夹的位置
### Shader
储存一个OpenGL program, 一般用`Material`类来使用

`Set...`系列函数是用于设置着色器的uniform变量的

`Use()`将这个着色器设置为当前使用的着色器
### MtlFile
处理`.mtl`文件的加载. 

`LoadFile()`加载一个文件, 返回一个包含生成的材质与`.mtl`中规定的名称的字典.
### ObjFile
处理`.obj`文件的加载.

`LoadFile()`加载一个文件, 返回一个表示被加载模型的`MeshData`对象.

