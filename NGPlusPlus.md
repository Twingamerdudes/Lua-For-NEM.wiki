![LuaForNEM](https://user-images.githubusercontent.com/81382687/233855360-e894efbb-b39e-4e24-b7bb-0fcdef48f058.png)
# NG++
## Intro
NG++ is a modification of NG+ that NEM provides. It adds new features like custom characters, triggers, and more. Here's how to use them.

## Transforms
Everything (besides cutscenes) can now have their position modified. To use them add this to an object
```json
"position": {
     "x": 0.0,
     "y": 0.0,
     "z": 0.0
},
"rotation": {
     "x": 0.0,
     "y": 0.0,
     "z": 0.0
},
"scale": {
     "x": 1.0,
     "y": 1.0,
     "z": 1.0
}
```
Changing these values will now shift the object transform

## New Characters
Adding characters to the map is pretty straightforward.

Inside your room JSON code, create a new array called NewCharacters.

Inside the NewCharacters array create a new object and just paste some default character values.

This requires position, rotation, scale, and a name. So make sure to include them as well.

Example code:
```json
"NewCharacters":[
      {
        "myName": "Desk Guy",
        "myFaction": 11,
        "spawnChatter": {
          "myChatter": "Hello there!",
          "secondDelay": 0.2,
          "amNarrative": false,
          "playInCombat": true
        },
        "myType": "Merc2_Sniper",
        "WipeDefaultHeld": true,
        "itemsHeld": [
          "R_MERC_L RETRO",
          "None"
        ],
        "position": {
          "x": 2.62,
          "y": 28.34,
          "z": 5.82
        },
        "rotation": {
          "x": 180.0,
          "y": 0.0,
          "z": 180.0
        },
        "scale": {
          "x": 1.0,
          "y": 1.0,
          "z": 1.0
        }
      }
    ],
```
## Triggers
Triggers are exciting. They allow the player to walk through something and make something happen.

Triggers can be connected using LinkedObject, luaScript, or both. LinkedObject links the trigger to an object and makes the object do something without code! luaScript makes the trigger execute a Lua script.

**If using LinkedObject with a hash code, the hash code must be defined!!**
LinkedObject example:
```json
"Entrances": {
      "E-1745887898": {
        "name": "door r1 / start",
        "disableSpawn": false,
        "VocationProhibited": 100,
        "VocationRequirement": 100,
        "SpawnPoints": 1,
        "ExitPoints": 1
      }
},
"Triggers":[
      {
        "name": "My Trigger",
        "position":{
          "x": -0.07,
          "y": 28.34,
          "z": -0.28
        },
        "rotation": {
          "x": 0.0,
          "y": 0.0,
          "z": 0.0
        },
        "scale": {
          "x": 5.0,
          "y": 1000.0,
          "z": 100.0
        },
        "LinkedObject": "E-1745887898",
        "flag": true
      }
]
```

luaScript example:
```json
"Triggers":[
      {
        "name": "My Trigger",
        "position":{
          "x": -0.07,
          "y": 28.34,
          "z": -0.28
        },
        "rotation": {
          "x": 0.0,
          "y": 0.0,
          "z": 0.0
        },
        "scale": {
          "x": 5.0,
          "y": 1000.0,
          "z": 100.0
        },
        "luaScript": "TestMod/test"
      }
]
```
Lua Code:
```lua
function NGInteraction(flag)
    Notice("Player has touched trigger")
end
```

Triggers also have other options that you can use. Here is a list of them below:

* Once (bool): should the trigger be only able to activate once
  - Defaults to true
* Flag (bool): True or false value, determines if entrances open/close, or if a locker closes or opens.
  - Defaults to false

## Custom cutscenes
You can also create cutscenes that can be triggered by triggers.

To create one, make an array called NewCutscenes in your rooms folder, any custom serials should be created in another array called ActorSerials. Serials must be named and have a gameObject name attached to them.

Example:
```json
"NewSerials":[
      {
        "name": "deskguy",
        "objectName": "Desk Guy"
      }
],
"NewCutscenes":[
      {
        "name": "Invasion",
        "ActorSerials": [
          "PSQUAD0",
          "deskguy"
        ],
        "Steps": [
          {
            "ActorSerial": "deskguy",
            "Blurb": "Wait a sec, you're the exterminators... EVERYONE RUN!"
          },
          {
            "ActorSerial": "PSQUAD0",
            "Blurb": "How did they know we were coming?!"
          }
        ]
      }
]
```
How to trigger it:
```json
"Triggers":[
      {
        "name": "Cutscene Trigger",
        "position":{
          "x": -0.07,
          "y": 28.34,
          "z": -0.28
        },
        "rotation": {
          "x": 0.0,
          "y": 0.0,
          "z": 0.0
        },
        "scale": {
          "x": 5.0,
          "y": 1000.0,
          "z": 100.0
        },
        "LinkedObject": "Invasion"
      }
]
```
Extra properties you can set for cutscenes:
* Skippable (defaults to true)
  - If the cutscene can be skipped
* CanCancel (defaults to false)
  - If the cutscene fucks up (like an actor was killed), then can it stop it?
## Interactive Callbacks
If you want to do something when the player is finished interacting with an interactive, you can define the interactives linked object.

Example:
```json
"Interactives": {
      "T--254152554": {
        "Explosion": "Fireburst",
        "FailSayLine": "Darn it, how do I work this thing?"
      },
      "I-1891611779": {
        "allPurposes": [
          {
            "Text_Highlight": "Sign in"
          }
        ],
        "RequirementMessage": "You're not signed in.",
        "RestrictionMessage": "You're not signed in.",
        "LinkedObject": "E-1453430287"
      }
},
"Entrances": {
      "E-1453430287": {
        "name": "door r3.5 / r3",
        "disableSpawn": false,
        "VocationProhibited": 100,
        "VocationRequirement": 100,
        "SpawnPoints": 1,
        "ExitPoints": 1
      }
},
```
## Custom Meshes
Custom Meshes can also be used in NG++. To use them, create a new list in your room json called NewMeshes.

In there, you can put custom meshes. Custom meshes must have a name, position, rotation, scale, and model.

Example:
```json
"NewMeshes":[
      {
        "name": "Cutscene Trigger",
        "position":{
          "x": -0.07,
          "y": 28.34,
          "z": -0.28
        },
        "rotation": {
          "x": 0.0,
          "y": 0.0,
          "z": 0.0
        },
        "scale": {
          "x": 2.0,
          "y": 2.0,
          "z": 2.0
        },
        "model": "test",
        "color":{
          "r": 0.5,
          "g": 0.0,
          "b": 1.0,
          "a": 1.0
        }
      }
]
```
Extra properties of custom meshes:
* Color (defaults to 1, 1, 1, 1)
  - What is the color of the object
* Collision (defaults to true)
  - Does the mesh have collision
