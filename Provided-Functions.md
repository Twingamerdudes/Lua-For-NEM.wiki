![LuaForNEM](https://user-images.githubusercontent.com/81382687/233855360-e894efbb-b39e-4e24-b7bb-0fcdef48f058.png)
# Functions
## Intro
We have provided some functions for you so you can do stuff within the game. Here are the functions that you can call with their names and parameters.

## Functions you can use
### Godmode
Params: string object name

Makes object of type Combatant_Base invincible

Usage: `Godmode(Player)`
### Notice
Params: string text

Shows a message to the side of the screen

Usage: `Notice("This is a notice")`
### Change Property
Params: string object name, object[]properties, string type

Changes properties of an object

Usage: `ChangeProperty(Player, {0, 0, 0}, "position")`
### Get Property
Params: string object name, string type, string[] args (optional, defaults to null)

Get's a property of an object

Usage: `GetProperty(Player, "position")`

Usage 2: `GetProperty(Player, "speed", {"max"})`

Return type: object
### Get All Characters
Params: bool mustBeAlive (optional, defaults to false)

Get all characters in a scene

Usage: `GetAllCharacters()`

Notes: bool can be used to disable the searching of dead characters

Return type: string[]
### Get Key Down
Params: string key

Checks if a key is down

Usage: `if GetKeyDown("Semicolon") then`

Notes: The function uses unity syntax so putting ';' and 'k' won't work. However 'Semicolon' and 'K' work

Return type: bool
### Get Key
Params: string key

Checks if a key is pressed.

Usage: `if GetKey("Semicolon") then`

Notes: This will be called multiple times when a key is pressed unlike Get Key Down

Return type: bool
### Get Key Up
Params: string key

Checks if a key is not pressed

Usage: `if GetKeyUp("Semicolon") then`

Return type: bool
### Write To File
Params: string name, string contents, string path(optional, defaults to persistentPath)

Writes a file at a specified path

Usage: `WriteToFile("test.txt", "test")`
### Read File
Params: string path

Reads a file

Usage: `local file = ReadFile("test.txt")`

Return type: string
### Create Menu UI
Params: string heading, string subheading, string[] Button Names

Creates a UI with buttons

Usage: `CreateMenuUI("Test", "Cool Test", {"Ok", "Cancel"})`

Notes: Requires a ButtonCallback function with the params of id (int) to be made within your lua file

### Create Menu UI List
Params: string heading, string subheadding, string[] Button Names, string[] ItemNames, string SpriteIconName

Creates a UI with a list and buttons

Usage: `CreateMenuUI_List("Test", "Cool Test", {"Submit"}, {"Test", "Another Test"}, "corpus/Corpus_Sirus")`

Notes: Requires a ButtonCallback_List function with the params of id (int) and item (string) to be made within your lua file

### Change World Property
Params: object[] properties, string type

Changes properties of the world.

Usage: `ChangeWorldProperty({0.5}, "time scale")`
### Get World Property
Params: string type

Get's a world property.

Usage: `local timeScale = GetWorldProperty("time scale")`

Return Type: object
### Play Cutscene
Params: string name, bool callback (optional, defaults to false), id (optional defaults to 0, requires callback to be true)

Plays a cutscene, if the callback is true, then CutsceneCallback will be called.

Usage: `PlayCutscene("test.json")`

Notes: If using callbacks, you must have a CutsceneCallback function with the params of id (int) in your lua code.
### Spawn Character
Params: string name, float[] position, startInAttackMode (optional, defaults to false)

Spawns a character at the specified position and returns its gameObject name.

Usage: `SpawnCharacter("Dr. Christoff", {0, 0, 0})`

Return type: string
### Spawn Squad
Params: string[] names, float[] position, startInAttackMode (optional, defaults to false)

Spawns a squad of characters at the specified position and returns all members' gameObject names.

Usage: `SpawnSquad({"Grunt", "Grunt"}, {0, 0, 0})`

Return type: string[] (length of squad)
### Calculate Midpoints
Params: float[] xBorders, float[] zBorders

Calculates the midpoint of a room based on its borders.

Usage: `CalulateMidpoints(RoomBorderX, RoomBorderZ)`

Return type: float[] (Length of 2)

Notes: Good for spawning characters in the center of rooms

### Add Pause Text
Params: string message

Adds a pause message to the list of potential pause messages

Usage: `AddPauseText("Sore loser")`
### Clear Pause Text
Params: string message

Removes all pause messages from the pause messages list, then adds your pause message to the list

Usage: `ClearPauseText("Sore loser")`
### Play Music
Params: string name

Plays some music

Usage: `PlayMusic("event:/Music/Cheshyre/AAHW")`
### Notify
Params: string message
Notify the user in-game with your message

Usage: `Notify("This is a notification")`
### Run After
Params: float time, string functionName

Runs a function after the specified amount of time (in seconds).

Usage:
```lua
function test()
    Notify("Hello World")
end
function Start()
    RunAfter(2, "test")
end
```
### Spawn Weapon
Params: float[] pos, string category, string name.

Spawns a weapon at the specified position.

Usage: `SpawnWeapon({0, 0, 0}, "SMG", "TerrorNine")`

### Drop Weapon
Params: string character

Drops the current weapon of the character

Usage: `DropWeapon(Player)`

### Destroy
Params: string object

Destroys an object

Usage: `Destroy(Player)`

### SpawnMesh
Params: string nameOfMesh(used within unity), float[] pos, string objPath(starts at the models folder), bool collision (optional, defaults to false), float[] color (optional, defaults to null)

Creates a mesh at the specified position

Usage: `SpawnMesh("test mesh", GetProperty(Player, "position"), "test")`

Usage 2: `SpawnMesh("test mesh", GetProperty(Player, "position"), "test", true, {255, 0, 0})`

Notes: Models must be made with [FreeCAD](https://github.com/FreeCAD/FreeCAD/releases/tag/0.20.2) or else they will be displayed wrong (I don't know why)
### Get Mouse Button Down
Params: int type (must be a range from 0 to 2, uses unity mappings)

Checks if a mouse button is down

Return type: bool

Usage: 
```lua
if GetMouseButtonDown(0) then
   Notice("Left mouse is pressed")
end
```
### Get Mouse Button
Params: int type (must be a range from 0 to 2, uses unity mappings)

Checks if a mouse button is down

Return type: bool

Usage: 
```lua
if GetMouseButton(0) then
   Notice("Left mouse is pressed")
end
```

Notes: This will be called multiple times when a mouse button is pressed unlike Get Mouse Button Down
### Get Mouse Button Up
Params: int type (must be a range from 0 to 2, uses unity mappings)

Checks if the mouse button is up

Return type: bool

Usage: 
```lua
if GetMouseButtonUp(0) then
   Notice("Left mouse is not pressed")
end
```

### Get Mouse World Pos
Params: None

Gets the mouse position in world coords

Return type: float[] position

Usage: `ChangeProperty(Player, {GetMouseWorldPos()}, "position")`

### Get Mouse World Object
Params: none

Returns what gameObject the mouse is hovering over

Return type: string gameObjectName

Usage: `Notice("Mouse is hovering over"..GetMouseWorldObject())`

### Has Combatant Base
Params: string gameObjectName

Checks if an object is a character

Return type: bool character

Usage:
```lua
if HasCombatantBase(someObject)
    Notice(someObject.." is a character")
else
    Notice(someObject.." is not a character")
end
```
### Disable AI
Params: string character

Disables the AI/character

Usage: `DisableAI(Player)`

Notes: This can be very buggy, don't use unless needed too

### Overlap Sphere
Params: float[] position, float radius

Creates a collision sphere and returns the names of game objects inside of it.

Return type: string[]
### Remove Colliders
Params: string object

Removes all colliders from an object.

Usage: `RemoveColliders(Player)`
