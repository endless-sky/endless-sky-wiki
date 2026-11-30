# Table of Contents

* [Introduction](#introduction)
* [Gamerules](#gamerules)
	* [Depreciation](#depreciation)
	* [Person Ships](#person-ships)
	* [NPC Behavior](#npc-behavior)
	* [Ship Locking](#ship-locking)
	* [System Behavior](#system-behavior)
	* [Miscellaneous](#miscellaneous)

# Introduction

Beginning in **v. 0.11.1**, gamerule presets are a collection of gamerules that can be selected by a player when on the gamerules panel, accessible during new pilot creation or from the main menu if the pilot's gamerules are editable. The player is still able to modify individual gamerules after choosing a preset. The purpose of a preset is to represent a collection of gamerule values that work well together or lead to a certain type of gameplay not experienced with other collections of gamerules.

The syntax for a gamerules preset is as follows:

```html
"gamerules preset" "<name>"
	"<rule>" <value>
```

The name "Default" is a special preset that will always be created by the game, even if the data for it is not present, and it will always be the selected gamerules preset if the player does not edit the gamerules of their pilot. 

# Gamerules

There are four different types of gamerule in terms of what the value of the gamerule can be:
* Integer: The value should be given as a whole number.
* Decimal: The value should be given as a decimal number.
* Boolean: The value must be given as the words "true" or "false", or the numbers 1 or 0.
* Enum: The value is a string, and the rule has a list of allowable string values that it can have.

Some rules may also have no value at all (called "optional" rules), represented by the string "unset".

These are the gamerules that are currently available:

## Depreciation

The depreciated value of an item that is "age" days old is calculated with the following equation where: "base value" is the undepreciated value of the item; min is "depreciation min"; "grace period" is "depreciation grace period"; daily is "depreciation daily"; and "max age" is "depreciation max age", and age is at greater than "grace period" and less than "max age".
`"depreciated value" = "base value" * (min + (1 - min) * (daily ^ (age - "grace period")) * ("max age" + "grace period" - age) / "max age")`

* `"depreciation aging active"`: A boolean rule that controls whether outfits will lose value over time due to depreciation. Even if aging is deactivated, the gamerules that control the value of plundered or captured goods are still able to take effect. **(v. 0.11.5)**
* `"depreciation min"`: A decimal rule whose value must be between 0 and 1, inclusive, where 0 = 0% and 1 = 100%. Represents the lowest value that an outfit or ship can depreciate to relative to its full price. All gifted items start at this value, and all purchased items start at 100% value and then depreciate toward this value according to the other depreciation gamerules.
* `"depreciation captured"`: A decimal rule in the range of 0 to 1 that determines the value that outfits and ships captured during boarding have. Only outfits installed on a ship at the moment of capture count as captured. This can be less than `"depreciation min"`. If the value is above the minimum and aging is active, then items will depreciate toward the minimum. **(v. 0.11.5)**
* `"depreciation plundered"`: A decimal rule in the range of 0 to 1 that determines the value that outfits plundered from the ship's installed outfits during boarding have. This can be less than `"depreciation min"`. If the value is above the minimum and aging is active, then items will depreciate toward the minimum. **(v. 0.11.5)**
* `"depreciation jettisoned"`: An optional decimal rule in the range of 0 to 1 that determines the value that outfits jettisoned from a ship or ejected from an exploding ship will have when picked back up. This can be less than `"depreciation min"`. If the value is above the minimum and aging is active, then items will depreciate toward the minimum. If left unset, then jettisoned or ejected outfits will retain the value they had before being jettisoned. **(v. 0.11.5)**
* `"depreciation cargo is plunder"`: A boolean rule that determines if outfits taken from the cargo hold of a ship or which are still in the ship's cargo hold at the moment it is captured should use `"depreciation plundered"` if true or `"depreciation min"` if false. **(v. 0.11.5)**
* `"depreciation grace period"`: An integer rule whose value must be greater than or equal to 0. Represents the number of days that must pass before a newly purchased outfit or ship will begin to depreciate. This allows you to have a short amount of time to test out an item and then sell it back at full value if you decide that you do not like it.
* `"depreciation max age"`: An integer rule whose value must be greater than or equal to 0. Represents the number of days that must pass, after the grace period has ended, in order for an outfit or ship to become fully depreciated.
* `"depreciation daily"`: A decimal rule whose value must be between 0 and 1, inclusive, where 0 = 0% and 1 = 100%. Represents the percentage of an item's depreciable value that it maintains day over day. Only impacts the exponential term of the depreciation calculation. If set to 100%, an item will still linearly lose value.

## Person Ships

* `"person spawn period"`: An integer rule whose value must be greater than or equal to 1. Sets the number of frames on average that the game waits before attempting to spawn a person ship. The game rolls a random number between 0 and this value minus one every frame. If the value lands on 0, a person ship spawn attempt is made. There are 60 frames in a second.
* `"no person spawn weight"`: An integer rule whose value must be greater than or equal to 0. When a person ship spawn attempt is made, this is the "weight" of the chance of having the spawn attempt fail. Each person ship has a "weight" associated with it which determines its chance of spawning. The chance of any single person ship spawning is its weight divided by the sum of the weights of all person ships and this value. That means that the chance of a spawn attempt failing is this number over that sum.

## NPC Behavior

* `"npc max mining time"`: An integer rule whose value must be greater than or equal to 0. Randomly spawned NPCs with the `mining` personality will spend this many frames mining in the current system before deciding to do something else. The purpose of this limit is so that NPC ships can be seen by the player to show how to mine without stripping the system bare of minable asteroids. This limit does not apply to mining ships that are spawned by a mission.
* `"universal frugal threshold"`: A decimal rule whose value must be between 0 and 1, inclusive, where 0 = 0% and 1 = 100%. Ships with the `frugal` personality will only use weapons that consume ammo or fuel while their health (shields + hull - the hull level when they become disabled) is at or below this percentage, or if the hostiles in the system are considerably stronger than them.

## Fleet Size Limitation

* `"fleet size limitation"`: An enum gamerule that controls whether the number of escorts you can have active (i.e. unparked and alive) at once is limited. It has the following values:
  * `"none"`: You are not limited at all in the number of escorts you can have. (The default value.)
  * `"ship capacity"`: You are limited by the number of escorts you can have. Carried ships (fighters, drones, and any custom bay categories) do not count toward this limit.
  * `"crew capacity"`: You are limited by the base required crew of all of your escorts. The base required crew is used instead of the current required crew because the purpose of this mechanic is to limit the number of ships you can have, not limit how you can outfit them. If the current required crew were used, then you could be prevented from installing a turret because it would add required crew to a ship that puts you over your fleet capacity. For automata ships, the "crew equivalent" attribute is used. Carried ships (fighters, drones, and any custom bay categories) do not count toward this limit.
  * `"administrative capacity"`: You are limited by the "administrative cost" of your escorts. Each ship has a cost to it defined by the ship node mentioned below. If a ship does not list an "administrative cost", then its cost is 0 if it is a carried ship and 1 otherwise.
* `"default max escort count"`, `"default max escort crew"`, and `"default admin cap"`: Determine the default capacity for the corresponding limitation type. Since these are only the defaults, they have no effect on existing pilots. After a pilot has been created, these defaults get copied into the player's save file and can then be modified by the conditions mentioned below.

## System Behavior

* `"universal ramscoop"`: A boolean rule that controls whether the universal ramscoop is active on all ships. This ramscoop provides a very small amount of fuel to every ship regardless of whether it has an actual ramscoop installed. The strength of this ramscoop falls off much more strongly than normal ramscoops, requiring you to be as close to a star as possible to have any real gain in fuel. Having this enabled prevents needing to reload your save file if you run out of fuel and no NPCs spawn in the system.
* `"system arrival min"`: An optional decimal rule whose value can be any number. Represents the minimum arrival distance for all systems. Applies to both hyperdrive and jump drive travel. If the system has a defined arrival distance greater than this value, then it will be used instead. If this gamerule has a value of "unset", then the value defined by the system will always be used.
* `"system departure min"`: A decimal rule whose value must be greater than or equal to 0. Represents the minimum departure distance for all systems. A ship can only jump out of a system if it is farther from the system center than the departure distance. If a system has a defined departure distance greater than this value, then it will be used instead.
* `"habitable based arrival distance"`: A boolean rule that controls whether systems that do not define their own arrival distance use the habitable distance as their arrival distance. **(v. 0.11.3)**
* `"habitable arrival min"`: An optional decimal rule that determines the minimum arrival distance when the arrival distance is being generated from the habitable distance. **(v. 0.11.3)**
* `"habitable arrival max"`: An optional decimal rule that determines the maximum arrival distance when the arrival distance is being generated from the habitable distance. **(v. 0.11.3)**

## Fleet Spawn Behavior

* `"fleet multiplier"`: A decimal rule whose value must be greater than or equal to 0, where 0 = 0%, 1 = 100%, 1.5 = 150%, and so on. Represents a global fleet spawn rate multiplier for random fleet spawns within systems.
* `"take off protection"`: An enum rule that controls what types of fleets can already be spawned in when you take off from a planet. **(v. 0.11.5)**
  * `"off"`: Any fleet can be spawned in when you take off from a planet.
  * `"loose"`: Fleets hostile to the government of the system you're in won't be spawned in. For example, pirate fleets won't be pre-spawned in Republic systems, but they can still be pre-spawned in pirate systems. Disables raid fleets on take off regardless of the raid fleet's relationship with the system government.
  * `"strict"`: Fleets hostile to the player won't be spawned in when you take off, even if you're in a hostile system. Also disables raid fleets on take off.
* `"take off protection duration"`: An integer rule that controls the number of frames after taking off where hostile fleets are prevented from spawning. This protection is lost the moment you jump into another system. **(v. 0.11.5)**

## Raid Fleet Behavior

* `"raid fleet roll chance"`: A decimal rule that controls the chance that a raid fleet spawn attempt occurs. A random number between 0 and 1 is rolled, and if it is less than this value, only then does it roll the individual fleet spawn attempts. When set to 0%, the `"raid chance in system: <system>"` condition always returns 0, but the `"pirate attraction"` condition will still return non-zero values. It will also hide the piracy threat information from the player info panel. **(v. 0.11.5)**
* `"raid attraction multiplier"`: A decimal rule that multiplies against the raid attraction level of your fleet. **(v. 0.11.5)**
* `"raid deterrence multiplier"`: A decimal rule that multiplies against the raid deterrence level of your fleet. **(v. 0.11.5)**
* `"raid fleet spawn attempts"`: An integer gamerule that determines how many raid fleet spawn attempts occur each time you enter a system. **(v. 0.11.5)**

## Hardcore Settings

* `"permadeath mode"`: An enum rule that controls whether permadeath is active an how it behaves. **(v. 0.11.3)**
  * `"off"`: Permadeath mode is off.
  * `"lock on death"`: The pilot becomes locked upon the death of the player. Locked pilots cannot have their save files loaded.
  * `"delete on death"`: The pilot's save files will be deleted upon the death of the player. The pilot profile will be retained with information about the player's moment of death, which can be reviewed from the load manu.
  * `"lock on takeoff"`: The pilot becomes locked when you take off from a planet, and is unlocked when you land again. The pilot will remain locked if the game closes while you aren't landed.
  * `"delete on takeoff"`: The pilot's save files will be deleted when you take off from a planet. Save files are only retained if you leave the game while landed.
* `"restricted save loading"`: A boolean rule that, if true, prevents you from loading save files when you aren't landed on a planet. Forced to on if the permadeath mode is set to "lock on takeoff" or "delete on takeoff". **(v. 0.11.3)**
* `"single save file"`: A boolean rule that controls whether you are restricted to only having a single save file. Prevents the creation of autosaves and snapshots if active. Forced to on if the permadeath mode is set to "delete on takeoff". **(v. 0.11.3)**

## Friendly Fire Settings

* `"friendly fire same gov probability"`: A decimal rule that controls the percent probability that a projectile will collide with a ship belonging to the same government. Can go from 0 (0%, no friendly fire) up to 1 (100%, guaranteed friendly fire). Slower projectiles will have a lower chance of friendly fire so that their overall likelihood of a collision is similar to that of a hitscan weapon like a beam, as a slow-moving projectile that doesn't cause friendly fire on one frame could still overlap with a ship can cause friendly fire on the next frame. Weapons with the `"safe"` attribute are exempt from friendly fire. **(v. 0.11.5)**
* `"friendly fire allied gov probability"`: A decimal rule like `"friendly fire same gov probability"`, but applies to friendly ships of a different government. Friendlies hit this way will not be provoked. If the friendly ship was explicitly targeted, provocation will work as usual. **(v. 0.11.5)**
* `"friendly fire fighter prob multiplier"`: A decimal rule with a value between 0 (0%) and 1 (100%) that applies to carried ships to multiply against either of the two rules above to determine the probability of a fighter experiencing or causing friendly fire. **(v. 0.11.5)**
* `"friendly fire carrier exception"`: A boolean rule that, if true, causes carrier groups to become immune to friendly fire. Carriers cannot hit their own fighters and fighters cannot hit their own carriers or other fighters from the same carrier. **(v. 0.11.5)** 
* `"friendly fire damage multiplier"`: A decimal rule  with a value between 0 (0%) and 1 (100%) that acts as a multiplier on the damage dealt by friendly fire. This only affects accidental friendly fire; targeted ships will take full damage. Blast damage is not affected either. **(v. 0.11.5)**

## Capture Settings

* `"capture profit sharing"`: An enum rule that controls the behavior of profit sharing the value of captured ships. **(v. 0.11.5)**
  * `"off"`: You keep the full value of ships you capture.
  * `"dead crew"`: Death benefits must be paid to the families of crew members who died in the process of capturing a ship. A minimum payment per casualty may also be applied regardless of a successful capture.
  * `"surviving crew"`: Surviving crew members must be paid a bonus based on the value of captured ships.
  * `"all crew"`: Both dead and surviving crew must be paid according to the rules stated above.
* `"capture captain shares"`: A decimal rule with a value greater than or equal to zero that controls the number of shares that you receive toward the value of captured ships. **(v. 0.11.5)**
* `"capture dead crew shares"`: A decimal rule with a value greater than or equal to zero that controls the number of shares that each family of a dead crew member receives toward the value of captured ships. **(v. 0.11.5)**
* `"capture surviving crew shares"`: A decimal rule with a value greater than or equal to zero that controls the number of shares that each surviving crew member receives toward the value of captured ships. **(v. 0.11.5)**
* `"capture minimum death benefit"`: An integer rule with a value greater than or equal to zero that controls a minimum number of credits that must be paid to the families of dead crew members, even if capture of a ship was unsuccessful. **(v. 0.11.5)**
* `"capture value basis"`: An optional decimal rule with a value greater than or equal to 0 that controls what percentage of the value of a captured ship is used to determine the size of a share. If unset, then the sale value of the ship (as defined by the `"depreciation min"` rule) is used. **(v. 0.11.5)**
* `"lock on capture"`: A boolean rule that controls whether or not ships become "locked" when captured. A locked ship cannot be your flagship, fire its weapons, hold any passengers or cargo, recharge its shields or hull, repair or refuel other ships, use its fighter or drone bays, or activate its cloaking device. **(v. 0.11.5)**
* `"rewiring cost multiplier"`: A decimal rule whose value must be greater than or equal to 0, where 0 = 0% and 1 = 100%. Locked ships can be unlocked at a shipyard by rewiring them. The cost of rewiring is a percentage of the base hull's value before depreciation. **(v. 0.11.5)**
* `"locked ship value multiplier"`: A decimal rule whose value must be between 0 and 1, where 0 = 0% and 1 = 100%. The hull of a locked ship will sell for the `"locked ship value multiplier"` multiplied by the value of the ship with depreciation (if depreciation is active). **(v. 0.11.5)**

## Crossfire Settings

Crossfire is defined as a projectile collision that occurs against a ship that was not the intended target of the projectile. A ship which is immune to crossfire will therefore only collide with projectiles that were directly targeted at it. Note that this does not apply immunity to explosions that happen near a ship.

Projectiles that were fired at a ship prior to it being disabled will lose their targeting and collision with the ship if it is disabled while the projectile is in flight and the ship is protected by crossfire immunity.

* `"crossfire disabled only"`: A boolean gamerule that controls whether crossfire immunity is only applied to disabled ships if true, or all ships if false. This rule applies to projectiles fired by non-carriable ships. **(v. 0.11.5)**
* `"crossfire carriable disabled only"`: A boolean gamerule that controls whether crossfire immunity is only applied to disabled ships if true, or all ships if false. This rule applies to projectiles fired by carriable ships. **(v. 0.11.5)**
* `"crossfire receiving immunity"`: An enum rule that controls which non-carriable ships are immune to receiving crossfire. **(v. 0.11.5)**
* `"crossfire carriable receiving immunity"`: An enum rule that controls which carriable ships are immune to receiving crossfire. **(v. 0.11.5)**
* `"crossfire creating immunity"`: An enum rule that controls which non-carriable ships are immune to creating crossfire. **(v. 0.11.5)**
* `"crossfire carriable creating immunity"`: An enum rule that controls which carriable ships are immune to creating crossfire. **(v. 0.11.5)**
* The four above enum rules share the same values:
  * `"none"`: all ships can receive/create crossfire.
  * `"only player"`: player-owned ships are immune to receiving/creating crossfire.
  * `"all"`: all ships are immune receiving/creating crossfire.

## Miscellaneous

* `"lock gamerules"`: A boolean rule that controls whether gamerules can be altered after a pilot has been created. If true, the gamerules button will not appear on the main menu for that pilot.
* `"universal ammo restocking"`: A boolean rule that controls whether the ammo for most secondary weapons that you have installed or in your cargo will be available for purchase at any outfitter, even if that outfitter does not normally sell ammo of that type. The description of each secondary weapon will indicate whether it can be restocked anywhere when this rule is true.

## Deprecated Gamerules:

* `"spawn raid fleets"`: A boolean rule that controls whether raid fleets spawn when your pirate attraction is too high. Added in **v. 0.11.1** and replaced in **v. 0.11.5** by `"raid fleet roll chance"`. `true` was converted to 100% and `false` to 0%.
* `"disabled fighters avoid projectiles"`: An enum rule that was renamed to `"crossfire carriable receiving immunity"` in **v. 0.11.5**.
