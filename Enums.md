![LuaForNEM](https://user-images.githubusercontent.com/81382687/233855360-e894efbb-b39e-4e24-b7bb-0fcdef48f058.png)
# Enums
## Intro
Lua for NEM 1.0.4 p2 has added two enums to use in provided Functions:
* Factions
* AlertStatus
* BehaviorList

## Using enums
Using enums is simple. To use them, access the properties they contain.

Example: `SetFaction(Player, Factions.AAHW)`

Example 2: `Provoke("Jebus", AlertStatus.Combat)`

## Enum values
Factions can be any faction that is in the game or custom. 

Examples: AAHW, Player, None, Zeds.

AlertStatus has 3 values. None, Hunting, and Combat. Which are all self-explanatory.

## Enum definitions
These are the enum definitions from c# so that you know what is in the enums.

### Factions
```cs
public enum Factions
{
	Player,
	TwoShoes,
	AAHW,
	Nexus,
	MERCs,
	Bandits,
	Daisies,
	Zeds,
	None,
	Environment,
	Neutral,
	Enemy,
	Toughs,
	Spaghett,
	Vampires,
	N51,
	PrivSec,
	Machine,
	Any = 100,
	NEM_Start = 20,
	GruntArmy,
	Boes,
	Junklanders,
	Deserters,
	PointTakers,
	ACRA,
	Workshop,
	NEWTAB,
	ZEAL,
	ZeroVec
}
```
### AlertStatus
```cs
public enum AlertStatus
{
	Unaware,
	Hunting,
	Combat,
	Match = 100
}
```
### BehaviorList
```cs
public enum BehaviorList
{
	Mindless,
	Hunter,
	Coward,
	Personal,
	Turtle,
	Evasive,
	Enraged,
	ItchyFinger,
	WhiteNinja,
	GrenadeLover,
	ChargeUpLover,
	ChargeUpRanged_REMOVED,
	FavorDual,
	Runner,
	Accurate,
	SlowWitted,
	Tactical,
	Pack_UNUSED,
	ChargeUpASAP,
	Defensive,
	ThrowsOften,
	Focused,
	ADD,
	Generous_UNUSED,
	Indirect,
	Bubble,
	HotFoot,
	Camper,
	Sniper,
	NoSprint,
	Sharky,
	FreeAttacker,
	TargetShy,
	HoldCover,
	SprintOnlyInPursuit,
	Deadly,
	GetAwayFromMe,
	LastManStanding_UNUSED,
	ScoutAhead_UNUSED,
	TattleTale,
	ChargeAttack_Angry,
	NeverStow,
	TurtleForever,
	RearSmash,
	NoWakeupAlertAllies,
	Networked_UNUSED,
	GrappleMasher,
	ForeverAutofire,
	ButtonMasher,
	Catlike,
	LeapSlam,
	LeapGrappler,
	ChargeAttack_Bullrush,
	ChargeAttack_Grapple,
	Teleport_DodgeFlank,
	Teleport_DodgePursue,
	NoPathing,
	CounterAttacks,
	LeapPursue,
	NoCombat,
	Teleport_Panic,
	NeverHeavyH2H,
	NoMeleeFlocking,
	NoAttack,
	JamAttack,
	UsePatrolPath,
	UseGuardPosts,
	XRay,
	MagicWandAllAutos,
	ChargeUpMax,
	IgnoreSiege,
	SpreadsJoy
}
```