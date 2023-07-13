SSSR can load a subset of obj and mtl files, supporting:
`v vn vt f mtllib usemtl` lines for .obj file, and
`newmtl Kd Ka Ks map_Kd map_Ka map_Ks bump` for .mtl file.
SSSR cannot handle `illum`, but contains an unlit shader/material, so you can change a model to use unlit shader with code.
SSSR find texture with `map_Kd map_Ka map_Ks bump` to find textures.