A component is an object that uses or modifies the transformation given by a transform object. After creating a component, you should bind it to a trasform by calling `transform.AddComponent(component);`, and then `Component.Enable();` will be called once and `Component.Update(float);` will be called every fram afterwards. You can unbind the component by calling `transform.RemoveComponent(toRemove);`.

### CameraMovement
Fetch input and move and rotate its transform, used to control camera movement
### Renderer
Base class for other classes that renders an object
#### CubeRenderer
Renders a cube
#### CubicSphereRenderer
Renders a cubic sphere, note that tangent on this is broken
#### MeshRenderer
Renders a `MeshData` created by `ObjFile.ReadFile(string);`
#### SkyboxRenderer
Renders a skybox
#### TerrainRenderer
Renders a terrain
### Light
Represents as a light
### Camera
Represents a camera

***

组件可以使用或更改transform的变换. 在创建组件后, 你需要用`transform.AddComponent(component);`来将组件绑定到变换上, 这会调用`Component.Enable();`一次, 并在后面的每一帧中调用一次`Component.Update(float);`. 你可以调用`transform.RemoveComponent(toRemove);`来将组件从变换上解除.

### CameraMovement
获取输入并移动和旋转transform, 用于控制摄像头移动.
### Renderer
所有渲染器的基类
#### CubeRenderer
渲染一个立方体
#### CubicSphereRenderer
渲染一个立方体型的球, 这上面的切线是有问题的
#### MeshRenderer
渲染一个由`ObjFile.ReadFile(string);`生成的`MeshData`对象 
#### SkyboxRenderer
渲染一个天空盒
#### TerrainRenderer
渲染一个地形
### Light
表示一个光照
### Camera
表示一个摄像头