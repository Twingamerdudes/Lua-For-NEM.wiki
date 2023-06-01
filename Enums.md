# Enums
## Intro
Lua for NEM 1.0.4 p2 has added two enums to use in provided Functions:
* Factions
* AlertStatus

## Using enums
Using enums is simple. To use them, access the properties they contain.

Example: `SetFaction(Player, Factions.AAHW)`

Example 2: `Provoke("Jebus", AlertStatus.Combat)`

## Enum values
Factions can be any faction that is in the game or custom. 

Examples: AAHW, Player, None, Zeds.

AlertStatus has 3 values. None, Hunting, and Combat. Which are all self-explanatory.