# Creating Custom Meshes
## Intro
Custom meshes are something that the community has wanted for a bit, and so in 1.0.2a, I have introduced custom meshes. They are meshes that you can put in-game that everyone can see.
## Creating the mesh
Literally, just use [Blender](https://www.blender.org/), that's it.
## Importing the mesh
To use your mesh in the game, export it as an obj, and put the .mtl and .obj files in your models folder. Make sure any textures for the model go into the models folder.

Once you have put the mesh within the folder, you can now use the SpawnMesh function to spawn it.
Example:
```lua
SpawnMesh("test object", GetProperty(Player, "position"), "test", false, {255, 0, 0})
```

SpawnMesh takes in the gameObject name (what it will be called inside of unity), the position, the path to the mesh with name (no extension, path auto starts in the model's folder), whether it has collisions, and the RGB color value.

## Weapon Models
To add a custom model to your weapon, goto your weapon json, and a model attribute. The same rules for the path are applied here as in AddMesh

Example:
```json
{
  "FullName": "PermaBan Hammer",
  "ShortName": "PermaBan Hammer",
  "Description": "The true power of the ban hammer has been unleashed.",
  "myRef": "M_Breacher",
  "model": "Monkey"
}
```