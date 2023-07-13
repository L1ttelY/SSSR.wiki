SSSR can load a subset of `.obj` and `.mtl` files, supporting:

`v vn vt f mtllib usemtl` lines for `.obj` file, and

`newmtl Kd Ka Ks map_Kd map_Ka map_Ks bump` for `.mtl` file.

SSSR cannot handle `illum`, but contains an unlit shader/material, so you can change a model to use unlit shader with code.

SSSR find texture with `map_Kd map_Ka map_Ks bump` to find textures.

***
SSSR可以加载`.obj`和`.mtl`文件的一个子集, 具体支持:

`.obj`文件的`v vn vt f mtllib usemtl`功能和

`.mtl`文件的`newmtl Kd Ka Ks map_Kd map_Ka map_Ks bump`功能.

SSSR不能处理`illum`, 但是包含了不处理光线的着色器和材质, 可以在代码中更改模型的材质来实现不考虑光线的效果

SSSR通过`map_Kd map_Ka map_Ks bump`来找到模型对应的纹理