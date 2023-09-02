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
Params: string name, string contents, string path(optional, defaults to the persistent path)

Writes a file at a specified path

Usage: `WriteToFile("test.txt", "test")`
### Read File
Params: string name, string path (optional, defaults to the persistent path)

Reads a file

Usage: `local file = ReadFile("test.txt")`

Return type: string
### Create Menu UI
Params: string heading, string subheading, string[] Button Names, string ids(optional defaults to null, if null, then ids are equal to the order of the buttons. Used within callbacks)

Creates a UI with buttons

Usage: `CreateMenuUI("Test", "Cool Test", {"Ok", "Cancel"}, {100, 200})`

Notes: Requires a ButtonCallback function with the params of id (int) to be made within your lua file

### Create Menu UI List
Params: string heading, string subheading, string[] Button Names, string[] ItemNames, string SpriteIconName, string ids(optional defaults to null, if null, then ids are equal to the order of the buttons. Used within callbacks)

Creates a UI with a list and buttons

Usage: `CreateMenuUI_List("Test", "Cool Test", {"Submit"}, {"Test", "Another Test"}, "corpus/Corpus_Sirus", {100, 200})`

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
Params: string name, float[] position, startInAttackMode (optional, defaults to false), Faction faction (optional, defaults to none)

Spawns a character at the specified position and returns its gameObject name.

Usage: `SpawnCharacter("Dr. Christoff", {0, 0, 0})`

Return type: string
### Spawn Squad
Params: string[] names, float[] position, startInAttackMode (optional, defaults to false), Faction faction (optional, defaults to none)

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
Params: string nameOfMesh(used within unity), float[] pos, string objPath(starts at the model's folder), bool collision (optional, defaults to false), float[] color (optional, defaults to null)

Creates a mesh at the specified position

Usage: `SpawnMesh("test mesh", GetProperty(Player, "position"), "test")`

Usage 2: `SpawnMesh("test mesh", GetProperty(Player, "position"), "test", true, {255, 0, 0})`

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

Notes: This can be very buggy, don't use it unless needed too

### Overlap Sphere
Params: float[] position, float radius

Creates a collision sphere and returns the game objects' names inside it.

Return type: string[]
### Remove Colliders
Params: string object

Removes all colliders from an object.

Usage: `RemoveColliders(Player)`
### Add Component
Params: string gameObjectName, string componentName

Adds a component to the specified object.

Notes: Since this requires a namespace, only unity engine, and some other DLLs are supported. Cannot directly add components that use a class within Assembly-CSharp.dll

Usage: `AddComponent(Player, "UnityEngine.Light")`

### Edit Component
Params: string gameObjectName, string componentName, string variableName, object value.

Edits a parameter of a component on the specified object.

Usage: `EditComponent(Player, "UnityEngine.Light", "intensity", 100)`

### Remove Component
Params: string gameObjectName, string componentName

Removes a component from the specified object

Usage: `RemoveComponent(Player, "UnityEngine.Light')

### Add Script to Object
Params: string gameObjectName, string luaScriptName

Attach a lua script to the specified object.

Usage: `AddScriptToObject(Player, "test.lua")`

### Get All Objects of Type
Params: string className

Returns all objects that have a specified class.

Return Type: string[] objects

Notes: Works the same internally as AddComponent but it searches instead of adding, so it has the same drawbacks as AddComponent

Usage: `GetAllObjectsOfType("UnityEngine.Light")

### Remove from Squad
Params: string combatantGameObjectName

Removes a combatant from its squad.

Usage: `RemoveFromSquad(Player)`

### Add to Squad
Params: string squadName, string combatantGameObjectName

Adds a combatant to a squad

Usage: `AddToSquad("Some_Squad", Player)`

### Is Dead
Params: string gameObjectName

Returns if a combatant is dead

Return type: bool dead

Usage: `Notice(IsDead(Player))`
### Return Random Object
Params: string type

Returns a random character or weapon. Anything other types will result in an error. Does not return a gameObject name

Notes: This outputs a list. To access a character, use `(variable)[1]`. For weapons, the category is `(variable)[1]` and the weapon name is `(variable)[2]`.

Return Type: string[] Stat_Card

Usage: `local RandomWeaponCategory = ReturnRandomObject("weapon")[1]`

Usage 2: `local RandomWeaponName = ReturnRandomObject("weapon")[2]`

### Spawn Character at Entrance
Params: string characterName, bool attackMode (optional, defaults to false), Faction faction (optional, defaults to None)

Spawns a character at an entrance.

Return Type: string characterGameObjectName

Usage: `SpawnCharacterAtEntrance("Zed")`

### Spawn Squad at Entrance
Params: string[] characters, bool attackMode (optional, defaults to false), Faction faction (optional, defaults to None)

Spawns a squad at an entrance.

Return Type: string[] charactersGameObjectNames

Usage: `SpawnSquadAtEntrance({"Zed", "Zed", "Zed"})`

### Get Squad Name
Params: string combatantGameObjectName

Returns the squad name a combatant is in

Return Type: string squadName

Usage: `Notice(GetSquadName(Player))`
### Make Leader
Params: string combatantGameObjectName

Makes a combatant the leader of their squad.

Usage: `MakeLeader(Player)`

### Exists
Params: string objectName

Checks if a gameObject exists

Return Type: bool exists

Usage: `Notice(Exists("a probably nonexistent gameObject"))`

### File Exists
Params: string fileName, string path (optional, defaults to the persistent path)

Checks if a file exists.

Return Type: bool exists

Usage: `Notice(FileExists("test.txt"))`

### Get Squad Roster
Params: string rosterName

Gets all gameObject names of everyone in a squad.

Return Type: string[] roster

Usage: `GetSquadRoster(GetSquadName(Player))`

### ToggleNGPlus
Params: bool toggle

Turns on and off NGPlus

Usage: `ToggleNGPlus(true)`

### Provoke
Params: string gameObjectName, AI_Wakeup.AlertStatus alertStatus

Provokes an NPC based on the type.

Usage: `Provoke(jebus, AlertStatus.Combat)`
### Play Custom Audio
Params: string fileName (audio name), bool loop (optional, defaults to false), float volume (optional, defaults to 0.5, goes from a range of 0-1)

Plays the specified audio with the specified volume.

Usage: `PlayCustomAudio("chicken.wav", true)`
### Destroy Audio Sources
**Important: this is very buggy and tracks for non-FMOD audio sources.**
Params: none

Destroys all audio sources.

Usage: `DestroyAudioSources()`
### Get Scene Variable
Params: string name

Return type: object

Gets a scene variable

Usage: `local value = GetSceneVariable("My Variable")`

### Set Scene Variable
Params: string name, object value

Sets a scene variable.

Usage: `SetSceneVariable("My Variable", "my value")`
### Get Global Variable
Params: string name

Return type: object

Gets a global variable

Usage: `local value = GetGlobalVariable("My Variable")`

### Set Global Variable
Params: string name, object value

Sets a global variable.

Usage: `SetGlobalVariable("My Variable", "my value")`

### Toggle Object
Params: string object, bool toggle

Toggles a Toggle_Object on or off

Usage: `ToggleObject("Toggle [Bars]", false)`
### Open Entrance
Params: string entrance, float timeOpen (optional, defaults to 1)

Opens a door for the specified time

Usage: `OpenEntrance("door r3 / r4", 5)`
### Close Entrance
Params: string entrance

Closes an entrance

Usage: `CloseEntrance("door r3 / r4")`

### Disable Lock
Params: string entrance

Disables the lock mechanism on an entrance

Usage: `DisableLock("door r3 / r4")`
### Debug
Params: string message

Just a simple Debug.Log, can be viewed from Player.Log

Usage: `Debug("Hello World!")`
### Set Faction
Params: string combatant, Faction faction

Set's a combatant's faction.

Usage: `SetFaction(Player, Faction.AAHW)`
### Get Faction
Params: string Combatant

Return Type: Faction faction

Get's a combatant's faction

Usage: `local faction = GetFaction(Player)`
### Add Menu
Params: string name

Adds a menu to the F Menu

Usage: `AddMenu("My Menu")`
### Remove Menu
Params: string name

Deletes a menu

Usage: `RemoveMenu("My Menu")`
### Add Element
Params: string menu, string name, string type (can only be a button for now)

Creates an element on a custom menu

Usage: `AddElement("My Menu", "My Button", "button")`
### Change Scene
Params: int sceneIndex

Takes the player to a scene

Usage: `ChangeScene(0)`
### Make Squad
Params: string name, string leaderGameObjectName, Factions faction

Creates a squad with a name and a leader with the specified faction.

Usage: `MakeSquad("My Squad", Player, Factions.Player)`
### Add Serial
Params: string gameObjectName, string serial

Assigns a serial string to a World Object to be used in Cutscenes.

Usage: `AddSerial(Player, "Player")`
### Serial Exists
Params: string serial

Checks if a serial string exists

Usage: `local exists = SerialExists("Player")`
### Remove Serial
Params: string gameObjectName, string serial

Removes a serial string.

Usage: `RemoveSerial(Player, "Player")`
### Return Full Name
Params: string gameObjectName

Returns the full stat_card name of an object

Usage: `local name = ReturnFullName(Player)`

Return Type: string
### Raycast
Params: float[] position, float maxDistance, int direction (optional defaults to 0), string layerMask (optional, defaults everything)

Sends a raycast based on the direction, distance, and position, then returns the object it hit. Direction goes from 0-5. 0 is forward, 1 is right, 2 is down, 3 is backward, 4 is left, and 5 is up. layerMask tells the raycast what layer of objects should it hit.

Usage: `local object = Raycast(Player, 1/0, 0)`

Return type: string
### Raycast Raw
Params: float[] position, float maxDistance, float[] direction (optional, defaults to 0, 0, 0), string layerMask (optional defaults to everything).

Same as the normal raycast function but the direction is a float[] (Vector3 when lua is being run by the interpreter).

Usage: `local object = Raycast(Player, 1/0, 0, {20, 0, 50})`

Return type: string
### Get Direction
Params: string object

Returns the direction the object is looking at

Usage: `local direction = GetDirection(Player)`

Return Type: float[]
### Play Emote
Params: string combatantName, int emote, float[] direction (optional, defaults to 0, 0, 0)

Makes a combatant play an emote. Emote is 0-4, where 0 is angry, 1 is combat, 2 is hunt, 3 is surprise, and 4 is idle. Direction is where the combatant will look at while doing the emote.

Usage: `PlayEmote(Player, 0)`
### GetChildren
Params: string parent

Gets the children objects of a parent

Usage: `local children = GetChildren(Player)`

Return type: string[]
### Give Behavior
Params: string combatantName, BehaviorList behavior

Gives a combatant a behavior

Usage: `GiveBehavior(Player, BehaviorList.Coward)`
### Remove Behavior
Params: string combatantName, BehaviorList behavior

Removes a combatant's behavior

Usage: `RemoveBehavior(Player, BehaviorList.Coward)`
### Has Behavior
Params: string combatantName, BehaviorList behavior

Returns if a combatant has a behavior

Usage:
```lua
if HasBehavior(Player, BehaviorList.Coward) then
   Notice("The player is a coward")
end
```

Return Type: bool
### Get All Behaviors
Params: string combatantName

Returns all of the behaviors a combatant has

Usage: `local behaviors = GetAllBehaviors(Player)`

Return Type: string[]