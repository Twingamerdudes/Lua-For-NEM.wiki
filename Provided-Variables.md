![LuaForNEM](https://user-images.githubusercontent.com/81382687/233855360-e894efbb-b39e-4e24-b7bb-0fcdef48f058.png)

# Provided Variables
## Intro
We have provided some variables for you to use in you're program. Like the player, deltaTime, and more.

## Variables
### Player
Type: string gameObjectName

Player's gameObject name
### DeltaTime
Type: float deltaTime

Time passed since the last frame
### CurrentRoom
Type: string name

Name of the current room the player is in
### RoomBorderX
Type: float[] borders (length of 2)

The x borders of the current room
### RoomBorderZ
Type: float[] borders (length of 2)

The z borders of the current room.

### AssignedObject
Type: string gameObjectNames

If the lua script is attached to an object, this will be the parent object's gameObject name.

### PlayerRoster
Type: string[] playerRoster

All combatants in the player's squad. They are gameObject names.

### Scene Number
Type: int sceneNumber

The build index of the current scene