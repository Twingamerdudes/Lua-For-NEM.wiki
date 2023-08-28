# Creating Custom Meshes
## Intro
Custom meshes are something that the community has wanted for a bit, and so in 1.0.2a, I have introduced custom meshes. They are meshes that you can put in-game that everyone can see.
## Creating the mesh
Creating a mesh might sound like an easy job until you realize that we can't use Blender. In this case, we must use [FreeCAD](https://github.com/FreeCAD/FreeCAD/releases/tag/0.20.2).

FreeCAD is a modeling software that actually exports models in a way that madness combat can load at runtime. Now since this isn't a FreeCAD tutorial, I'll leave it up to you to figure out how to use it.
## Importing the mesh
To use your mesh in the game, export it as an obj, and put the .mtl and .obj files in your models folder.

Once you have put the mesh within the folder, you can now use the SpawnMesh function to spawn it.
Example:
```lua
SpawnMesh("test object", GetProperty(Player, "position"), "test", false, {255, 0, 0})
```

SpawnMesh takes in the gameObject name (what it will be called inside of unity), the position, the path to the mesh with name (no extension, path auto starts in the models folder), whether it has collisions (you do not have to do this if you don't need color within your mesh), and the RGB color value.

## Limitations
While this is cool, there are limitations, like you can't have textures. Because of madness combat's special shader code, it is a pain in the ass to make textures (if you've made custom character textures before). It is also a pain to code it in. So you can only color it with an RGB Color value.