![LuaForNEM](https://user-images.githubusercontent.com/81382687/233855360-e894efbb-b39e-4e24-b7bb-0fcdef48f058.png)
# Functions
## Intro
We have provided some functions for you so you can do stuff within the game. Here are the functions that you can call with their names and parameters.

## Functions you can use
### Godmode
Params: string object name

Makes object of type Combatant_Base be invincible

Usage: `Godmode(Player)`
### Notice
Params: string text

Shows a message to the side of the screen

Usage: `Notice("This is a notice")`
### Change Property
Params: string object name, object[]properties, string type

Changes properties of a object

Usage: `ChangeProperty(Player, {0, 0, 0}, "position")`
### Get Property
Params: string object name, string type, string[] args (optional, defaults to null)

Get's a property of a object

Usage: `GetProperty(Player, "position")`

Usage 2: `GetProperty(Player, "speed", {"max"})`

Return type: object
### Get All Characters
Params: bool mustBeAlive (optional, defaults to false)

Get's all characters in a scene

Usage: `GetAllCharacters()`

Notes: bool can be used to disable the searching of dead characters

Return type: string[]
### Get Key Down
Params: string key

Checks if a key is down

Usage: `if GetKeyDown("Semicolon") then`

Notes: Function uses unity syntax so putting ';' and 'k' won't work. However 'Semicolon' and 'K' work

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
Params: string name, string contents, string path(optional, defaults to persistent path)

Writes a file at a specfied path

Usage: `WriteToFile("test.txt", "test")`
### Read File
Params: string path

Reads a file

Usage: `local file = ReadFile("test.txt")`

Return type: string
### Create Menu UI
Params: string heading, string subheadding, string[] Button Names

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

Get's a wortld property.

Usage: `local timeScale = GetWorldProperty("time scale")`

Return Type: object
### Play Cutscene
Params: string name, bool callback (optional, defaults to false), id (optional defaults to 0, requires callback to be true)

Plays a cutscene, if callback is true, then CutsceneCallback will be called.

Usage: `PlayCutscene("test.json")`

Notes: If using callbacks, you must have a CutsceneCallback function with the params of id (int) in your lua code.
### Spawn Character
Params: string name, float[] position, startInAttackMode (optional, defaults to false)

Spawns a character at the specified position and returns it's gameObject name.

Usage: `SpawnCharacter("Dr. Christoff", {0, 0, 0})`

Return type: string
### Spawn Squad
Params: string[] names, float[] position, startInAttackMode (optional, defaults to false)

Spawns a squad of characters at the specified position and returns all memeber's gameObject names.

Usage: `SpawnSquad({"Grunt", "Grunt"}, {0, 0, 0})`

Return type: string[] (length of squad)
### Calculate Midpoints
Params: float[] xBorders, float[] zBorders

Calculates the midpoint of a room based on it's borders.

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
Notifys the user in game with you're message

Usage: `Notify("This is a notification")`

## Properties
postion: float[]

rotation: float[]

scale: float[]

corpus (requires object to have combatant base): int

speed (requires object to have combatant base), first property must be one of these types:
* acceleration
* deceleration
* max

Example: `ChangeProperty(Player, {"max", 16}, "speed")`

gravity: bool

strength: int

lethality: int

fall damage: bool

target: string

state, first property must be one of the types below:
* ragdoll
* dead
Example: `ChangeProperty(Player, {"ragdoll", true}, "state")`