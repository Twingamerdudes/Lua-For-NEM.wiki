![LuaForNEM](https://user-images.githubusercontent.com/81382687/233855360-e894efbb-b39e-4e24-b7bb-0fcdef48f058.png)
# Object properties
## Intro
Object properties are things about an object you can set or get using the ChangeProperty and GetProperty functions.
## Object Properties
### Position
Type: float[]

The position of an object.
### Rotation
Type: float[]

The rotation of an object.
### Scale
Type: float[]

The scale of an object.
### Character
Type: string

The current character of the object (Object must be a character).

### Corpus
Type: int

The number of corpus a character has.
### Speed
Type: float

How fast a character accelerates and decelerates. It can also be its max speed.

Notes: If you are setting it, property 1 must be the type of speed (can be acceleration, deceleration, or max). The first arg should be the type of speed.

Example: `ChangeProperty(Player, {"max", 16}, "speed")`

Example 2: `GetProperty(Player "speed", {"max"})`
### Strength
Type: int

How strong a character is.
### Lethality
Type: int

How lethal a character is
### Fall damage
Type: bool

If the character is affected by fall damage.
### Target
Type: string

The character's current target (gameObject name)
### Gravity
Type: bool

If the character is affected by gravity or not.
### Weapon
Type: string.

The current weapon the player has.

The first property must be the category of the weapon, the second property must be the weapon name (Only applies when setting the property)

Example: `ChangeProperty(Player, {"SMG", "TerrorNine"}, "weapon")`

Example 2: `GetProperty(Player "weapon")`
### State
Type: Bool

Determines the state of the character. States can be ragdoll or dead states.

Notes: If setting state, property 1 must be the type. If getting, argument 1 must be the type.

Example: `ChangeProperty(Player, {"ragdoll", true}, "state")`

Example 2: `GetProperty(Player, "state", {"ragdoll"})`

# World properties
## Intro
World properties are properties about the world that you can set or get using ChangeWorldProperty or GetWorldProperty.
## World properties
### Time Scale
Type: float

How fast time goes.

### Gravity
Type: float

The gravity scale of the world.