# Table of Contents

* [Introduction](#introduction)
* [Text replacements](#text-replacements)
* [Basic mission characteristics](#basic-mission-characteristics)
* [Conditions](#conditions)
* [Source and destination filters](#mission-location-filters)
* [Distance Calculation Settings](#distance-calculation-settings)
* [Non-Player Characters (NPCs)](#non-player-characters-npcs)
* [Mission Timers](#mission-timers)
* [Mission Action Triggers](#mission-action-triggers)

# Introduction

Missions are a key part of Endless Sky. They are used to advance the plot, flesh out the universe, and offer role-playing opportunities for the player. The simplest possible mission is as follows:

```html
mission "Name"
	job
```

This mission will appear in the job board on every planet. If accepted, it can be completed by landing at that same planet again. To make it show up on the job board again even after it's been completed, add the `repeat` tag:

```html
mission "Name2"
	job
	repeat
```

To make it more interesting, add a `description` that will appear on the job board, and a `dialog` confirmation that the mission was completed:

```html
mission "Name2"
	description "Take off and land again! It's fun!"
	job
	repeat
	on complete
		dialog "You did it! You're amazing."
```

Now make it ask the player to land on Earth using a `destination` tag, and pay them once they get there:

```html
mission "Name2"
	description "Go to earth."
	destination Earth
	job
	repeat
	on complete
		dialog "You did it! You're amazing."
		payment 5000
```

Now add some cargo, and mention it in the description using text replacement tokens:

```html
mission "Name2"
	description "Bring <cargo> stuff to earth."
	destination Earth
	cargo "pickled herring" 5
	job
	repeat
	on complete
		dialog "You did it! You're amazing."
		payment 5000
```

And so on. The sky's the limit. Missions can become very complex. Here is a full list of everything that can go into a mission:

```html
mission <name>
	name <name>
	description <text>
	color (unavailable | unselected | selected) (<color-name> | <#r> <#g> <#b>)
	blocked <message>
	"reminder name" <name>
	reminder <message>
	deadline [<days> [<multiplier>]]
	cargo (random | <name>) <number> [<number> [<probability>]]
		illegal <fine> [<message>]
		stealth
	passengers <number> [<number> [<probability>]]
	illegal <fine> [<message>]
	stealth
	invisible
	(priority | minor | non-blocking)
	(job | landing | assisting | boarding | shipyard | outfitter | "job board" | entering | transition)
	autosave
	"apparent payment" <amount>
	boarding
		"override capture"
	repeat [<number>]
	clearance [<message>]
		...
	ignore clearance
	infiltrating
	waypoint <system>
	mark <system>
	stopover [<planet>]
		...
	substitutions
		<text> <replacement>
			[<condition set>]
		...
	"offer precedence" <value>
	to (offer | complete | fail | accept)
		<condition> <comp> <value>
		(has | not) <condition>
		never
		(and | or)
			...
	(source | destination) <planet>
	(source | destination | complete at)
		[(not | neighbor)] planet <name>...
			<name>...
		[(not | neighbor)] system <name>...
			<name>...
		[(not | neighbor)] government <name>...
			<name>...
		[(not | neighbor)] attributes <name>...
			<name>...
		[(not | neighbor)] outfits <name>...
			<name>...
		[(not | neighbor)] category <name>...
		[(not | neighbor)] near <system> [[<min>] <max>]
		[(not | neighbor)] distance [<min>] <max>
		neighbor
			...
		not
			...
	"distance calculation settings"
		["all wormholes" | "only unrestricted wormholes" | "no wormholes"]
		"assumes jump drive"
	npc (save | kill | board | assist | disable | "scan cargo" | "scan outfits" | evade | accompany | capture | provoke)...
		"in flight spawning"
		to (spawn | despawn)
			<condition> <comp> <value>
			(has | not) <condition>
			(and | or)
				...
		on (kill | board | assist | disable | "scan cargo" | "scan outfits" | capture | provoke | destroy | encounter | bribe)
			("mark for despawn" | "unmark for despawn")
			personality <type>...
			government <name>
			"self destruct"
			...
		government <name>
		"cargo settings"
			...
		personality <type>...
			<type>...
			confusion <name>
			confusion
				...
		system <system>
		system
			system <name>...
				<name>...
			government <name>...
				<name>...
			near <system> [[<min>] <max>]
			distance [<min>] <max>
		placement
			position <x#> <y#>
			distance <distance#> [<angle#>]
			orbit
				distance <distance#>
				period <period#>
				offset <offset#>
			spread <distance#>
			velocity <speed#> <angle#>
			weapon [<random-scaling#>]
				...
		dialog <text>
			<text>...
			phrase <phrase>
				...
				to display
					<conditions>
		dialog phrase <phrase>
		conversation <name>
		conversation
			...
		ship <model> [<name>]
		fleet <name> [<count>]
		fleet [<count>]
			...
	timer <base-time#> [<random-time#>]
		"pause when inactive"
		optional
		"activation requirements"
			peaceful
			(cloaked | uncloaked)
			solo
			idle [<speed#>]
			system <system name>
			system
				<location-filter>
		on (deactivation | timeup)
			<action>
	on (offer | complete | accept | decline | defer | fail | abort | visit | stopover | waypoint | enter [<system>] | land [<planet>] | daily | disabled | deadline)
		[system | planet]
			<filter>
		log [<category> <header>] (<text> | scene <image>)
			(<text> | scene <image>)
			mark <system>...
				<system>
				...
			circle <system>...
				<system>
				...
		remove log <category> [<header>]
		dialog <text>
			<text>...
			phrase <phrase>
				...
				to display
					<conditions>
		dialog phrase <phrase>
		conversation <name>
		conversation
			...
		outfit <outfit> [<number>]
		require <outfit> [<number>]
		(give | take) ship <model> [<name>]
			count <count>
			id <id>
			unconstrained
			"with outfits"
			"requires outfits"
		payment [<base> [<multiplier>]]
		fine <amount>
		debt <amount>
			interest <amount>
			term <days>
		<condition> (= | += | -=) <value>
		<condition> (++ | --)
		(set | clear) <condition>
		event <name> [<delay> [<max>]]
		fail [<mission-name>]
		music <name>
		mute
		mark <system> [<mission-name>]
		unmark <system> [<mission-name>]
		message <name>
		message
			...
		clearance grant <planet> [(full | limited) [<message>]]
		clearance revoke <planet>
```

Each of these parts of the mission description is described in detail below.

# Text replacements

See the [using text substitutions](TextSubstitutions.md) page for full details on using text replacements. The following details are for the contextual substitutions supported only by missions.

Certain characteristics of a mission, such as the cargo or the destination planet, may be chosen at random. In order to refer to those randomly chosen elements in descriptive text, you can use the following placeholders:

* `<commodity>` = name of commodity being carried
* `<tons>` = "1 ton" or "N tons," where N is the amount of cargo
* `<cargo>` = "`<tons>` of `<commodity>`"
* `<bunks>` = the number of passengers
* `<passengers>` = "passenger" or "passengers"
* `<fare>` = "a passenger" or "N passengers," where N is the number of passengers
* `<origin>` = the name of the planet that the mission was offered on, or the name of the ship you boarded for `boarding` and `assisting` missions, or the name of the system for `entering` and `transition` missions
* `<planet>` = destination planet
* `<system>` = destination system
* `<destination>` = "`<planet>` in the `<system>` system"
* `<stopovers>` = a list of all stopover destinations
* `<planet stopovers>` = a list of all stopover planets (unlike `<stopovers>` this doesn't include any system name, just the planets) **(v. 0.10.1)**
* `<waypoints>` = a list of all waypoint systems
* `<marks>` = a list of all marked systems
* `<payment>` = "1 credit" or "N credits," where N is the payment amount from the `on complete` block (or, beginning in **v. 0.10.0**, the "apparent payment" of the mission, if one is given), unless the replacement is in an `on *` block or below a conversation `action` node that has its own payment, in which case that `on *` block's or the most recent `action`'s payment is used
* `<fine>` = "1 credit" or "N credits," where N is the fine amount with the same behavior as `<payment>`; this is not the fine as defined by an `illegal` line
* `<date>` = the deadline for the mission (in the format "Day, DD Mon YYYY", "Day Mon DD, YYYY", or "YYYY-MM-DD", depending on user settings)
* `<day>` = the deadline in conversational form ("the DDth of Month" or "Month DDth", depending on user settings)
* `<npc>` = the name of the first ship in the last `npc` block in the mission definition
* `<npc model>` = the model of the first ship in the last `npc` block in the mission definition **(v. 0.10.0)**

These placeholders will be substituted in any text contained within the mission that gets displayed to the player, including but not limited to:
* the mission name
* the mission description
* the blocked, clearance, or fine messages
* dialogs and conversations contained in the mission
* custom substitutions defined in the mission **(v. 0.10.9)**
* NPC names
* names of ships gifted to the player
* messages or logs contained in the mission

For example, the mission description might be, "Deliver `<cargo>` to `<destination>` by `<date>`."

Missions can also make use of custom text replacements through use of the `substitutions` node. All text replacements aside from [player](TextSubstitutions.md#player-substitutions) and [condition](TextSubstitutions.md#condition-substitutions) substitutions are made when a mission is instantiated, i.e. before the mission is offered.

# Basic mission characteristics

```html
mission <name>
```

The mission name must be unique. Mission names cannot start with numerals.

```html
name <name>
```

Because the mission name must be unique, if you want to have the same name displayed for two different missions, you can specify the display name separately. This is useful, for example, if you want to have multiple jobs that all get displayed as "ferry passengers to `<planet>`".

```html
description <text>
```

This is a short description of the mission, with enough detail to make it clear to the player what they need to do to complete the mission, and what could cause the mission to fail.

```html
color (unavailable | unselected | selected) (<color-name> | <#r> <#g> <#b>)
```

Starting in **v. 0.10.13**, the color used to display the name of a mission in the missions panel can be modified. Colors can either be provided by name to refer to root-defined colors, or RGB values can be provided directly. There are three possible color categories that can be edited:
* `unavailable`: You don't have enough space for the mission, or it's a mission you've accepted but can't complete at the moment due to remaining objectives.
* `unselected`: You don't have the mission selected in the missions list, and it's available.
* `selected`: You do have the mission selected in the missions list, and it's available.

If these are not provided, then the default dim, medium, and bright colors will be used.

```html
blocked <message>
```

This is a short message that is displayed to the player if this mission's `to offer` conditions pass, but either the `to accept` conditions do not, the `on offer` or `on accept` actions can't be done (which may be the result of `require`, `outfit <outfit> -1`, or some other action), or the player does not have enough cargo space or bunks available. (This does not count cargo space occupied by ordinary commodities, or bunks occupied by crew, because you will automatically sell / fire them if a special mission is offered.) The message uses all the standard text substitutions given above, as well as `<capacity>`, which is a string describing how much additional capacity you need (e.g. "another bunk and 14 more tons of cargo space"), as well as `<conditions>`, which evaluates to "do not meet" if there is a `to accept` that you fail, or "meet" if you pass the `to accept`.

Prior to **v. 0.10.0**, only the lack of space for the mission would trigger its blocked dialog.

```html
"reminder name" <name>
reminder <message>
```

Beginning in **v. 0.11.5**, missions can be given reminder text. If present, a mission that is available but not yet accepted will appear on your map as an active mission with this text as the mission's description. Similar to the `blocked` message, this message is capable of using the `<capacity>` text substitution, displaying as "X bunk(s) and Y ton(s) of cargo space."

A reminder will be displayed if the following criteria are met:
* The mission offers from a specific planet (instead of from a location filter), meaning it can't offer in space. If a mission is given a reminder node and does not meet this criteria, a warning will be printed to the error logs.
* The mission's `to offer` conditions are met.
* The mission has no `to fail` node, or the `to fail` conditions aren't met.
* The mission wasn't offered before, or has remaining offer chances if the mission has a limited number of `repeat`s.

It is good practice to add a reminder to every mission that meets any of the following criteria:
* The mission has a `blocked` dialog.
* The mission offers from the spaceport and is a continuation of a mission chain.

The `"reminder name"` is the name that the mission appears with when its reminder is being displayed. If not present, then the mission's display name is used.

```html
deadline [<days#> [<multiplier#>]]
```

The number of days you have to complete the mission. If the number of days is left out (i.e. the line is just the word `deadline`), a default deadline is calculated. If you specify a "multiplier", the number of hyperspace jumps between the mission source and the mission destination is used to pick a sane deadline. If the mission has waypoints or stopovers then the number of jumps needed to visit all waypoints and stopovers before reaching the destination is used. The default multiplier value is `2`, and the default days value is `0`. The mission's deadline is then calculated using the formula:

`days + multiplier * (number of hyperspace jumps to the destination)`

You can also combine multiple deadline statements; for example, to set the deadline to the default with 2 additional days, one can write:

```c++
deadline
deadline 2
```

*Note: any missions requiring non-hyperspace travel (i.e. via wormhole or jump drive) are classified as having 0 hyperspace jumps* in the above formula.

```html
cargo (random | <name>) <number#> [<number#> [<probability#>]]
	illegal <fine#> [<message>]
	stealth
```

This specifies the cargo that you are carrying. If `<name>` is one of the standard commodity names defined in the "trade" data, it will be replaced by a random one of the specific names for that commodity, e.g. "Food" might be replaced by "canned fruit" or "evaporated milk".

Beginning in **v. 0.10.1**, the cargo name can also use the [nested phrase syntax](TextSubstitutions.md#nested-phrases) to be replaced with one random value from the phrase.

If the given cargo name is the word `random`, a basic commodity type will be chosen based on the relative commodity prices at the source and destination system. That is, it will attempt to pick a commodity that would make sense as an export from the one system to the other.

If the name of the cargo does not match a standard commodity name, a nested phrase, or `random`, then that exact name is what will be displayed.

If two amounts are given instead of one, that means that a random amount should be chosen in between those two numbers (inclusive).

If three numbers are given, a random number will be chosen by adding the first number to a random number chosen from a negative binomial distribution with the given number of successes needed and probability. This produces numbers that are generally somewhat low but can occasionally be quite high, if you want to every once in a while have massive cargo missions, for example. You can experiment with values using a tool like [this one](https://homepage.divms.uiowa.edu/~mbognar/applets/nb1.html) and supplying values for `r` (the second value) and `p` (the third value). Smaller values of probability result in larger average cargo sizes.

**Prior to v. 0.9.9**, the `illegal` and `stealth` attributes apply only to cargo and should be children of the `cargo` definition. Starting in **v. 0.9.9**, they are attributes of the mission itself and apply both to cargo and to passengers:

```html
illegal <fine#> [<message>]
```

If the mission is marked as `illegal`, governments that care about such things will levy the given fine against you if you are caught carrying its cargo (or, **starting in v. 0.9.9**, its passengers as well). If the fine is negative, being caught with this cargo while in flight is counted as an "atrocity" (the government that catches you immediately becomes your enemy, no matter how good your reputation was previously), and if you are caught in a spaceport with the cargo the result is a death sentence (game over).

If the fine amount in the `illegal` line is followed by another token, that token is displayed as a message when you are caught with this cargo.

```html
stealth
```

If the mission is marked as `stealth`, it will fail if you are caught with the mission cargo (or, **starting in v. 0.9.9**, with the passengers as well).

```html
passengers <number#> [<number#> [<probability#>]]
```

This specifies the number of passengers. As with the `cargo` specification, if there are two or three numbers, they are used to pick a random number.

```html
invisible
```

This specifies that the mission does not show up in the player's list of missions, and cannot be aborted. Invisible missions also won't show map markers of any kind, such as the mission's destination or any stopovers/waypoints, nor will a message be displayed if the mission fails.

```html
(priority | minor | non-blocking)
```

If a mission is marked with `priority`, (prior to **v. 0.10.13**) only other "priority" missions can be offered alongside it. Beginning in **v. 0.10.13**, missions marked `non-blocking` can also be offered at the same time. Note that this tag's primary intent is for use in the intro missions to prevent other missions from interrupting the player while they are going through the tutorial. Misuse of this tag can very easily result in breaking mission chains. For example, if you have mission chains A and B, the next mission in both chains has the same source, and chain A's next mission has `priority`, then chain A's next mission offering will prevent chain B's mission from offering. This then creates a confusing break in the narrative of chain B. If you are using `priority` to prevent mission chains from conflicting with one another, then it is often far better to instead change the offer conditions of the missions to prevent a conflict, such as by preventing chain B from starting if chain A is active.

If a mission is marked with `minor`, it will be offered only if no other missions are being offered at the same time, except, beginning in **v. 0.10.11**, missions marked `non-blocking`.
In general, any mission that starts a completely new mission string, and that could instead be offered at a later date, should be marked "minor." Missions continuing a string should not be marked "minor."

Beginning in **v. 0.10.11**, if a mission is marked `non-blocking`, it will not prevent "minor" missions from offering alongside it. Any number of "non-blocking" missions may be offered at the same time as a "minor" mission, though no more than one "minor" mission will offer at a time. In **v. 0.10.13**, this was extended to also allow any number of "non-blocking" missions to offer alongside "priority" missions.

```html
(job | landing | assisting | boarding | shipyard | outfitter | "job board" | entering | transition)
```

This specifies where this mission will be shown, if someplace other than the spaceport.

* `job`: it will only appear on the job board (and only if the current planet matches the [source filter](#mission-location-filters)). Note that `job` missions do not run their `on offer` [action](#triggers) until they are accepted, but dialogs and conversations from the `on offer` will not appear. Place dialogs and conversations in the `on accept` action of a `job` mission instead.
* `landing`: it shows up as soon as you land instead of waiting for you to visit the spaceport or some other location. This can be used, for example, to show a special conversation the first time you land on a particular planet or on any planet belonging to a certain species. It can also be used for a continuation of an active mission.
* `assisting` or `boarding`: it will be shown when you repair a friendly ship or plunder a hostile ship, respectively. **These missions are never shown when boarding a ship that you have boarded before, that belongs to you, or that is an NPC in an active mission.** In either case, if the `on offer` conversation results in a conversation exit code of `launch`, `flee`, or `depart`, the ship in question will be destroyed.
* `shipyard` or `outfitter`: it will be shown when you enter the shipyard or outfitter respectively. **(v. 0.10.0)**
* `"job board"`: it will be offered either when pressing the job board button or when opening up the missions panel on the map. Note that this is separate from the `job` location, which causes the mission to appear as a job. This instead offer the mission like a normal mission, just upon entering the job board panel. **(v. 0.10.11)**
* `entering`: it will be offered after you have finished taking off from a planet or wormhole, or after you have finished jumping into a system. The `source` filter can be used to filter which systems the mission can offer in, instead of filtering for planets. **(v. 0.10.13)**
* `transition`: it will be offered after you have transitioned to a new system or immediately after departing from a planet. This differs from `entering` in that an `entering` mission waits until you have regained control of your ship, while `transition` mission offer while you are still in the process of jumping between systems or taking off from a planet. **(v. 0.11.0)**

All `assisting`, `boarding`, `entering`, and `transition` missions must explicitly define a destination, as they have no source planet to implicitly set as the destination.

```html
autosave
```

This specifies that a snapshot named "autosave" should be created when this mission is accepted. If a snapshot with this name already exists, it will be overwritten.

```html
"apparent payment" <amount>
```

Beginning in **v. 0.10.0**, a mission can define an "apparent payment" which is used in the job board when sorting available jobs.
If no apparent payment is given, the payment of the "on complete" action of the mission will be used.
Additionally, if an apparent payment is given, its value will be used for the text replacements in the display name, description, blocked, and clearance messages of the mission, as well as in any `on *` actions that do not have their own payment.

```html
boarding
	"override capture"
```

Beginning in **v. 0.10.0**, the `boarding` tag described above can optionally be given a child tag `"override capture"`. If a boarding mission with this tag is offered by a ship with the `uncapturable` tag, then the ship will become capturable. If the mission is declined, then the ship will become capturable one time and leaving the boarding panel will turn the ship uncapturable again. If the mission is accepted, then the source ship will be capturable for so long as the mission is active, even upon leaving the boarding panel and returning.

```html
repeat [<times#>]
```

If the word `repeat` appears by itself, this mission can be offered any number of times. If a number is given, that is the maximum number of times this mission can be offered. By default, each mission can only be offered once, so specifying `repeat 1` is unnecessary.

If you want a mission to be offered any number of times but to limit the number of instances of the mission that can be active concurrently, you can decrement the `"<mission name>: offered"` condition (described [below](#conditions)) whenever the mission is completed, failed, or declined.

```html
clearance [<message>]
	[{filter specification...}]
```

This gives you landing clearance on the destination and stopover planets of the mission, even if normally you would not be allowed to land there or would have to pay a bribe. Note that this only waives the reputation (`"required reputation"`) and bribe requirements needed to land on a planet. If a planet has [extra landing conditions](MapData#planets) such as from `attributes "requires: <attribute>"` or `to land`, then `clearance` will not bypass these requirements.

If a `clearance` tag appears followed by a message and you hail the destination or stopover planet, that message will be shown as the hail text, landing permission will be granted, and you will not have to pay a bribe. The message will be shown even for friendly planets so that this can be used to customize their hail, e.g. "Welcome back, Captain `<last>`! Everyone's waiting for you at the spaceport."

If a `clearance` tag appears with no message, clearance is automatically granted without needing to hail the planet. You can use this, for example, if the mission involves secretly landing on a planet under the cover of darkness and the last thing you want to do is inform the authorities that you're coming.

If a specific destination is given (i.e. `destination <planet>`) and no clearance is included in the mission, you must pay a bribe if you are not allowed to land on that planet. (Sometimes bribing the authorities could be part of the mission plot.)

If the destination is specified via a filter, the filter will not match planets you cannot land on unless this mission contains a `clearance` tag, or, beginning in **v. 0.10.1**, if the mission has the `ignore clearance` tag. *Omitting the tag may make it impossible for a particular mission to be offered.* Beginning with **v 0.9.13**, stopover or destination filters that explicitly list planets for which the player needs clearance as an option in the filter's `planet` list will now match these previously forbidden destinations.

The `clearance` tag may have child entries that specify a [location filter](LocationFilters), the same as the `source` and `destination` tags [described below](#mission-location-filters). In this case, you have clearance on all planets that match that filter, in addition to on the destination planet.

```html
ignore clearance
```

Beginning in **v. 0.10.1**, a mission can be given the `ignore clearance` tag to override the behavior described above. A destination or stopovers specified by a [location filter](LocationFilters) will be able to select planets the player does not have permission to land on. Unlike when `clearance` is given, however, the mission will not itself allow the player to land on the selected planet if they would not otherwise be able to. They will need to find their own way. This allows the creation of missions that require the player to land at a randomly selected hostile (Pirate, for example) world by offering a bribe.

```html
mission "A Mission with Phrases"
	name "${Party} on <planet>"
	description "Take <cargo> to <planet> for a ${party} and receive <payment>. Avoid being detected or you will pay 50,000 credits."
	cargo "${amazing} ${party supplies}" 100
	illegal 50000 "You think we'll let a ${shakespearean insults} break the law?"
	clearance `The ${band} band manager responds to your hail with landing coordinates.`
	blocked `You need more cargo space for this ${fun} mission.`
	on offer
		dialog "A ${person} offers you an odd deal: bring <cargo> to a ${party} on <planet> for <payment>. It sounds illegal, but fun."
```

Beginning in **v. 0.10.1**, the `name`, the `description`, the `illegal`, `clearance`, and `blocked` messages, any `dialog` text within `on *` actions or associated with `npc`s, and the `cargo` string can contain nested phrases, with the phrase name bounded by `&{` and `}`.

```html
infiltrating
```

This indicates that you do not have access to any of the services on the destination planet, including refueling or repairing; all you can do is complete your mission and then leave. This is useful for missions that involve you landing secretly somewhere other than the spaceport; it wouldn't make sense to then allow the player to then walk around the spaceport or purchase things.

```html
waypoint <system>
waypoint
	{filter specification...}
```

This specifies a system which you must fly through in order to complete the mission. You do not have to land on any planets or spend any amount of time there. Waypoints are marked on the map in red until they have been visited. Beginning with **v. 0.9.9**, all visited waypoints of the currently selected mission are marked by a faint circle in the player's map panel.

```html
mark <system>
```

Introduced in **v. 0.10.7**, this specifies a system that will be marked on the map. This can be used to highlight optional objectives of a mission or systems which may be important to the mission in some other way but do not need to be visited. Marked system do not become unmarked upon being visited and share the same marker as waypoints and stopovers.

```html
stopover [<planet>]
stopover
	{filter specification...}
```

This specifies a planet that you must visit in order to complete the mission. The planet can either be named explicitly, or selected using a "filter" in the same format as the [`source` and `destination` filters](#mission-location-filters). As with waypoints, any number of stopovers may be specified. After completing a stopover, its system will be marked with a faint circle for the remainder of the mission (**v 0.9.9+**). Beginning with **v 0.9.13**, planets selected by a filter to be a stopover are no longer required to have a spaceport (unlike a mission's destination). If a mission's randomly picked stopover planet(s) should have a spaceport, this can be achieved by adding an `attributes "spaceport"` line to the filter specification.

```html
substitutions
	<text> <replacement>
		[<condition set>]
	...
```

Beginning with **v. 0.9.15**, this specifies custom text replacements that apply only to the text of the mission they're defined within. Substitutions defined within a mission take precedence over global substitutions and are overtaken in precedence by [hardcoded text replacements](#text-replacements). For more information on custom text replacements, see the [creating substitutions](TextSubstitutions) page.

```html
"offer precedence" <value>
```

Beginning with **v. 0.10.11**, this is an integer value which can be used to change the order that missions are offered. Missions with a higher offer precedence will be offered first. The default precedence value is 0, and this value can be negative. For missions with the same offer precedence, they will be offered in alphabetical order (more specifically, ASCII lexical ordering) according to the identifier of the mission (i.e. the name of the mission specified on the `mission <name>` line, not the display name of the mission specified by the `name` token). This was also the behavior prior to the addition of this node.

Prior to **v. 0.11.5**, the way that the game determined which `minor` missions should offer if multiple minor missions were capable of offering at the same time meant that the mission with the lowest precedence would be the one to offer, and all higher precedence missions that could have also offered at the same time would be discarded. This was changed in **v. 0.11.5** so that the minor mission with the highest precedence is the one to offer.

Missions with the `job`, `boarding`, or `assisting` tags are not affected by this token. All available jobs will appear in the jobs board in whatever order is determined by the job sorting that the player has chosen. Only a single `boarding` or `assisting` mission can offer at a time, and the first mission in alphabetical (ASCII lexical) order which is able to offer will be the one that does offer.

# Conditions

["Conditions"](Player-Conditions) are named values that represent things the player has done. Conditions start out with a value of zero, and can only have integer values. Conditions can have almost any name you want, as long as you make sure not to use the same name in two places. A few names are reserved for special purposes and may be read-only. A list of these reserved conditions can be found [here](Player-Conditions#reserved-conditions-autoconditions).

Conditions are checked at several times when processing a mission: when determining whether the mission can be offered right now (in the `to offer` tag), and when determining whether it has been completed (in the `to complete` tag) or failed (in the `to fail` tag), and, beginning in **v. 0.10.0**, determining whether it can be accepted (in the `to accept` tag):

```html
to (offer | complete | fail | accept)
	<condition> <comp> <value>
	(has | not) <condition>
	never
	(and | or)
		...
```

The `<comp>` comparison operator can be `==`, `!=`, `<`, `>`, `<=`, or `>=`. As a special shortcut, you can write `has <condition>` instead of `<condition> != 0`, or `not <condition>` instead of `<condition> == 0`. The `never` condition always evaluates to false, so it can be used to create a mission that can never succeed.

Conditions can be changed when you are offered a mission or when you accept, decline, fail, or complete it, as described later in this document. You can "chain" missions together by having one depend on the `"<mission name>: done"` condition that is automatically set by a previous mission upon completion. Since all your existing missions complete before new ones are offered, that condition will be set before the check is done for what new missions are available.

A mission will not be offered if any of the `to fail` conditions are met, and will fail if it is active and one of those conditions changes so that it is satisfied. Using the `random` keyword in a `to fail` tag is possible, but not recommended.

Beginning in **v. 0.10.0**, missions can be given `to accept` conditions. For jobs, if the mission can offer then it will appear on the jobs board, but if it can't be accepted then it will appear grayed out with the "accept mission" button unable to be clicked. For non-job missions, if the mission's `to offer` conditions passed but the `to accept` conditions do not, then the `blocked` dialog will appear, if it exists.

The condition set is satisfied only if every condition listed is true. If instead you want it to succeed if any of the listed conditions are true (e.g. you have completed mission A *or* mission B), you can use an `or` sub-clause. Within an `or` clause you can have `and` clauses (and so on), allowing you to check any arbitrary logical combination. For example, if you want a mission to be offered if "(has A or (has B and has C)) and (has D)":

```html
to offer
	or
		has A
		and
			has B
			has C
	has D
```

# Mission "Location" filters

```html
(source | destination) <planet>
(source | destination | complete at)
	<filter>
```

A mission can be offered from a planet or ship, but all missions must have a destination planet. For missions offered on a planet, if no destination is given that same planet is used. This can be useful for missions that should end on the same planet they start on, such as "Kill pirate ship 'X' and return here for payment."

For missions offered by a ship, you must always specify a destination, even if the mission is designed to always be "declined" - e.g. a message where the pilot thanks you for repairing them but asks for no further help.

If no source is specified, the mission will be offered whenever its `to offer` conditions are satisfied; this can be used to create a mission that is offered as soon as you complete another.

For the source and destination, you can either specify one particular planet, or give a set of constraints that the planet must match. These sets of constraints are referred to as a [location filter](LocationFilters), as they are applied to the game's ships, systems, and planets in order to conditionally select locations for mission events.

Note that if a location filter is provided for the `destination`, one planet at random in the game that matches the location filter will be chosen as the mission's destination once it is offered.

Beginning in **v. 0.10.13**, the `complete at` node can be used as an alternative method of specifying mission destinations; instead of picking one random planet to mark as the mission destination, every planet that matches the `complete at` location filter can be landed on in order to complete the mission.

If a mission has a `destination` and a `complete at` node, then the `complete at` node will take precedence.
Note that only the `destination` will place a marker on the map; a `complete at` node will not place a marker on every planet that matches its filter.

An example usage of this is allowing a mission to complete when landing on any pirate planet, instead of needing to land on one particular pirate planet.
```html
complete at
	government "Pirate"
```

The code for `complete at` runs when the player lands at a planet, but this might change in the future (to allow completing missions elsewhere, possibly mid-flight). If you want to make sure that missions end on a planet in the future, then make sure that the `complete at` filter only contains planet destinations.

# Distance calculation settings

The distance from the source to the destination, and to every waypoint or stopover in between if they exist, is used to determine mission attributes such as payment multipliers and deadlines. The default behavior of this distance calculation is to only make use of hyperspace links and exclude wormholes, but beginning in **v. 0.10.1**, the distance calculation can have its behavior defined by the mission.

```
"distance calculation settings"
	["all wormholes" | "only unrestricted wormholes" | "no wormholes"]
	"assumes jump drive"
```

One of the following tags may be provided to determine whether wormholes are used in distance calculations:
* `"all wormholes"`: All wormholes may be used.
* `"only unrestricted wormholes"`: Excludes wormholes that require special access to be used, such as requiring an attribute on the ship in order to enter.
* `"no wormholes"`: No wormholes will be used. The default behavior.

The other available tag, `"assumes jump drive"`, allows the distance calculation to make use of unlinked jumps using default jump drive stats (200 fuel and 100 range). 

# Non-player characters (NPCs)

NPCs are ships that are associated with the mission in some way. This includes friendly ships the player must protect, and hostile ships the player must fight off or destroy:

```html
npc (save | kill | board | assist | disable | "scan cargo" | "scan outfits" | evade | accompany | capture | provoke)...
	"in flight spawning"
	to (spawn | despawn)
		<condition> <comp> <value>
		(has | not) <condition>
		(and | or)
			...
	on (kill | board | assist | disable | "scan cargo" | "scan outfits" | capture | provoke | destroy | encounter | bribe)
		("mark for despawn" | "unmark for despawn")
		personality <type>...
		government <name>
		"self destruct"
	government <name>
	"cargo settings"
		...
	personality <type>...
		<type>...
		confusion <name>
		confusion
			...
	system (<system> | destination)
	system
		system <name>...
			<name>...
		government <name>...
			<name>...
		near <system> [[<min#>] <max#>]
		distance [<min#>] <max#>
	placement
		position <x#> <y#>
		distance <distance#> [<angle#>]
		orbit
			distance <distance#>
			period <period#>
			offset <offset#>
		spread <distance#>
		velocity <speed#> <angle#>
		weapon [<random-scaling#>]
			...
	planet <name>
	dialog <text>
		<text>...
		phrase <phrase>
			...
			to display
				<conditions>
	dialog phrase <phrase>
	conversation <name>
	conversation
		...
	ship <model> [<name>]
	fleet <name> [<count#>]
	fleet [<count#>]
		...
```

### NPC Objectives

Each `npc` tag may have one or more tags following it, specifying what the player must do with the given NPC:

* `save`: The mission fails if the given NPC is destroyed.
* `kill`: To complete the mission, the given NPC must be dead.
* `board`: To complete the mission, the player must board the given NPC. If the ship is destroyed before being boarded, the mission fails. (Note that if the ship is friendly, you will "assist" it instead of boarding it, and this condition will not be satisfied.)
* `assist`: To complete the mission, the player must assist the given NPC (i.e. board it while it is disabled and the player is friendly with it, thus repairing it).
* `disable`: To complete the mission, the player must disable the given NPC.
* `"scan cargo"`: To complete the mission, the player must scan the given NPC's cargo. If the NPC is destroyed before being scanned, the mission fails.
* `"scan outfits"`: Same, but the player must use an outfit scanner instead of a cargo scanner.
* `evade`: You cannot complete the mission if any members of this NPC are in the same system as you.
* `accompany`: You can only complete the mission if all members of this NPC are in the same system as you. Prior to **v. 0.10.0**, the `accompany` tag also implicitly had the behavior of the `save` tag. Now, ships that have been destroyed or captured don't count toward the accompany objective, and the `save` tag must be given to npc ships that you want to both be alive and with the player.
* `capture`: To complete the mission, the player must capture the given NPC. Capturing an NPC also counts as destroying it for the purposes of the mission, so this objective can't be combined with an objective like accompany or save.
* `provoke`: To complete the mission, the player must provoke the given NPC. Provocation occurs when an NPC is friendly and is made hostile by the player attacking it.

### NPC Spawn/Despawn Conditions

```html
"in flight spawning"
to (spawn | despawn)
	<condition> <comp> <value>
	(has | not) <condition>
	(and | or)
		...
```

Starting in **v. 0.9.13**, `to (spawn | despawn)` works similarly to `to (offer | complete | fail | accept)` for missions, containing a condition set that must be met for something to occur.

An NPC will not spawn if its `to spawn` conditions are not met, and any spawned NPC will despawn if its `to despawn` conditions are met. NPCs will only spawn once the player departs from a planet and despawn once the player lands, but these conditions are evaluated at multiple points: after accepting the mission, on each departure, on each system jump, and on each landing.

Beginning in **v. 0.11.3**, the `"in flight spawning"` tag can be included. Since spawn conditions are checked on each system jump, having this tag present means that the NPCs will spawn as the player jumps into the next system if its spawn conditions are met. Without this tag, NPCs will continue to only spawn in after departing from a planet.

Should an NPC have a `to (spawn | despawn)` as well as an objective (e.g. `save`), then the objective of the NPC will be ignored if the NPC has not yet spawned or has been flagged for despawning. (Remember that an NPC is only despawned when you land, but it could be flagged for despawning earlier than that by the multiple points that the conditions are evaluated.) This means that you can potentially create secondary or alternative objectives for missions (e.g. you must either complete this NPC objective, or go to this planet to despawn the NPCs instead, and in the reverse, you must go to this planet, or go to some other planet to spawn NPCs with a new objective).

When combined with an `action` node in a [`conversation`](WritingConversations), this can allow the choices a player makes in a conversation to alter whether NPCs spawn after the mission is accepted.

### NPC Trigger Actions

```html
on (kill | board | assist | disable | "scan cargo" | "scan outfits" | capture | provoke | destroy | encounter | bribe)
	("mark for despawn" | "unmark for despawn")
	personality <type>...
	government <name>
	"self destruct"
```

Starting in **v. 0.10.1**, `on *` nodes can be added to NPCs to trigger actions on various state changes for the NPC. The current triggers are as follows and trigger under these conditions:

* `kill`: Every ship in the NPC has been destroyed or captured, matching the behavior of the `kill` objective. Prior to v.0.10.3, didn't trigger on captured ships.
* `destroy`: Every ship in the NPC has been destroyed. **(v. 0.10.3)**
* `capture`: Every ship in the NPC has been captured.
* `board`: Every ship in the NPC has been boarded. Will not repeat on subsequent boarding actions.
* `assist`: Every ship in the NPC has been assisted. Will not repeat on subsequent assist actions.
* `disable`: Every ship in the NPC has been disabled. Will not repeat on subsequent disable actions.
* `"scan cargo"`: Every ship in the NPC has had its cargo scanned. Will not repeat on subsequent scan actions.
* `"scan outfits"`: Every ship in the NPC has had its outfits scanned. Will not repeat on subsequent scan actions.
* `provoke`: Any ship in the NPC is provoked. A ship is provoked when it is friendly and then you intentionally damage it. Will not repeat on subsequent provoke actions.
* `encounter`: Any ship in the NPC is encountered by your flagship. A ship is encountered if your flagship and the NPC ship are in the same system and are both targetable (i.e. not in hyperspace, not in the middle of taking off from a planet, and not cloaked). Will not repeat on subsequent encounter actions. **(v. 0.10.5)**
* `bribe`: Any ship in the NPC is bribed. Bribing a ship that isn't in the NPC but belongs to the same government will not trigger this action. Will not repeat on subsequent bribe actions. **(v. 0.11.5)**

The following actions can occur when one of the above triggers are met.

```html
("mark for despawn" | "unmark for despawn")
```

Added in **v. 0.11.5**. This NPC will be marked or unmarked for despawning. Marking an NPC for despawning has the same behavior as if a `to despawn` node's condition were met, meaning that the ships in the NPC will despawn the next time they or the player land. If a ship has been marked for despawning, another action can cause it to become unmarked. If a ship has a `to despawn` node, using `"unmark for despawn"` won't prevent `to despawn` conditions that have been met from despawning the ship.

```html
personality <type>...
```

Added in **v. 0.11.5**. The ship in this NPC will change to the given personality.

```html
government <name>
```

Added in **v. 0.11.5**. The ships in this NPC will change to the given givernment.

```html
"self destruct"
```

Added in **v. 0.11.5**. Every ship in this NPC will self destruct.

`on *` nodes for NPCs can also use all the same actions that missions can use as described in the [Triggers](#mission-action-triggers) section.

### Other NPC Settings

```html
government <name>
```

This specifies what government all the ships connected to this NPC specification will have. If no government is given, they are set to the player's government, as escorts.

```html
"cargo settings"
	...
```

Beginning in **v. 0.10.1**, NPCs can manipulate their cargo similarly to how fleets can. If an NPC spawns a fleet that contains cargo settings, but the NPC also has cargo settings, then the NPC overrides the fleet. More details about cargo settings can be found on the [Creating Fleets](CreatingFleets#cargo) page.

```html
personality <type>...
	<type>...
	confusion <name>
	confusion
		...
```

This defines the NPC's [personality](ShipPersonalities). Beginning in **v. 0.11.3**, a [confusion profile](CreatingConfusions) may also be referenced or defined by a `confusion` node within the `personaility` node, overriding any confusion settings provided by the NPCs government.

If an NPC is specified as starting out in your current system and its personality is *not* `staying` or `waiting`, it will take off from the planet along with you (e.g. a ship you are escorting). A ship that is `entering` the current system might, for example, be a pirate raid chasing the fleet you are escorting, and a ship `staying` in a certain system might be a target you must locate for a "bounty hunting" mission. (Any ship that is not `staying` will actively seek the player out if it is in a different system, unless it is also `uninterested`.)

```html
system (<system> | destination)
```

This specifies the exact system the NPC will start in: either the named system, or the mission's destination system if the given name is literally the word `destination`. (The `destination` keyword is only supported in **0.9.1 and up.**) Note that if no system is specified, either in this way or using a filter (below), the NPC will start in the current system.

```html
system
	system <name>...
		<name>...
	government <name>...
		<name>...
	near <system> [[<min#>] <max#>]
	distance [<min#>] <max#>
```

This specifies a [location filter](LocationFilters) for choosing what system the NPC starts out in. The `system`, `government`, `near`, and `distance` filters operate the same way they do in the descriptions in the previous section, and can be used instead of naming a particular system. For example, you could have the NPC start out in any "Pirate" system, or within two jumps of the current system. The other location filter options are also available, including `not` and `neighbor`.

```html
planet <name>
```
This specifies the exact name of the starting planet for all ships in the NPC definition. A specified starting planet allows the NPCs to depart from a planet other than that which the player is landed on. If the NPCs do not start in the system in which the named planet is located, or the NPCs have an "entering" personality, this value is ignored.

```html
placement
	position <x#> <y#>
	distance <distance#> [<angle#>]
	orbit
		distance <distance#>
		period <period#>
		offset <offset#>
	spread <distance#>
	velocity <speed#> <angle#>
	weapon [<random-scaling#>]
		...
```

Beginning in **v. 0.11.5**, NPCs can be given a `placement` node that controls how they are placed into the system they spawn in. This node has the following children:
* `position <x#> <y#>`: The exact X and Y coordinates to place the NPC into the system.
* `distance <distance#> [<angle#>]` The exact distance from the system center to place the NPC with a set angle, or a random angle if no angle is provided.
* `orbit`: An orbit to place the NPC at, with the same `distance`, `period`, and `offset` child nodes as [objects in systems](MapData#objects). If you copy the distance, period, and offset of a stellar object in a system, the NPC will be spawned on top of that planet on whatever date the NPCs are spawned.
	* The above three nodes are mutually exclusive with one another. If any of them are provided (and no `velocity` node is provided), then the ships in the NPC will start with a velocity of 0.
	* If no `placement` node is present, or none of the above child nodes are specified, then the placement of the NPCs will be randomized to be close to one of the objects in the system.
* `spread <distance#>`: If an NPC only contains one ship, then it will be placed exactly at the center of the point in the system defined by one of the child nodes defined above. All other ships will be spawned at a random point within a circle around the center with a radius equal to the spread distance. If not specified, the default spread distance is 500 units.
* `velocity <speed#> <angle#>`: The velocity to place the ships in the NPC with, measured as a speed and angle. If not specified, the angle will be randomized and the speed will be randomized to some point between 0 and the ship's max speed.
* `weapon`: A [weapon definition](CreatingOutfits#weapon-attributes) to be applied as damage to the ships in the NPC when they are placed into their system. An optional numeric value can be given alongside the `weapon` node that specifies a random scaling, measured as a fraction of the base damage. For example, a weapon that has `"hull damage" 100` and is given a random scaling of 1.5 will deal somewhere between 100 and (1 + 1.5) * 100 = 250 damage. This random value is rerolled for each ship in the NPC. The damage is dealt as if a single projectile with the given weapons stats hit each ship in the NPC. This means that the actual impact on the ship is subject to the attributes of the ship being impacted, and the ship's shields will mitigate or eliminate the effect of certain damage types if the weapon does not have shield piercing.

Note that, aside from `weapon`, the child nodes of `placement` will only be used if the NPC is placed already flying in the system it spawns within. This means that NPCs with the `entering` personality or that lack the `waiting` personality in systems where they have a friendly planet to depart from will not have their spawning placement changed. Any present `weapon` node is always applied regardless of where the NPC spawns.

```html
dialog <text>
	<text>...
	phrase <phrase>
		...
		to display
			<conditions>
dialog phrase <phrase>
conversation <name>
conversation
	...
```

This defines a dialog or conversation to be shown when you have first satisfied all the requirements of a given NPC. For more details on the syntax, see the "Triggers" section below. Beginning with **v. 0.9.9**, conversations shown when completing an NPC can also use special keywords to influence the player's flagship or the NPC ship.

If you want to retrieve passengers or cargo by boarding a ship, set up the mission so that you are considered to be carrying them from the very start (for example, the cargo might be called "reserved mission space" or "mission cargo"). Otherwise, it would be possible for the player to board a ship and then discover they do not have enough cargo or passenger space to complete the mission.

```html
ship <model> [<name>]
```

This specifies a single ship as an NPC. The first argument is the model type (or named variant), such as "Falcon", or "Star Barge (Armed)". The second is the ship's name. A ship with no given name will use the model name as the ship name. Beginning in **v. 0.10.9**, phrases and substitutions are expanded NPC ship names.

If you want to customize an NPC (for example, having it start out with a particular cargo), you will need to define a variant of the ship and then reference that variant here. Placing the entire ship definition within the NPC definition is supported (because that is how NPC ships are loaded from a saved game) but will not work properly if the ship definition contains any outfits that are not defined yet when the mission definition is parsed. When loading NPCs from saved games, the rest of the game data has finished loading, but this is not otherwise guaranteed.

```html
fleet <name> [<count#>]
fleet [<count#>]
	...
```

This specifies an entire fleet of ships. The first format refers to one or the standard fleets, such as "pirate raid" or "Small Republic". The second format gives a custom fleet, using the same syntax as normal [`fleet` data entry](CreatingFleets). Every ship in the fleet will have the requirements given in the first line (such as `kill` or `save`). Optionally, you can specify a count to create more than one copy of the fleet.

# Mission Timers

```html
timer <base-time#> [<random-time#>]
	"pause when inactive"
	optional
	"activation requirements"
		peaceful
		(cloaked | uncloaked)
		solo
		idle [<speed#>]
		system <system name>
		system
			<location-filter>
	on (deactivation | timeup)
		<action>
```

Beginning in **v. 0.11.0**, missions can be given `timer` nodes. Number nodes must at least be given an integer value that is the number of frames that need to pass in order for the timer to be considered completed. Unless the `optional` child node is provided, completion of timers becomes a mission objective. Timers can be given an optional second value that is a random number of frames that can be added to the timer. For example, if a mission contained `timer 600 600`, then the timer would tick for anywhere from 600 to 1200 frames (10 to 20 seconds) before being completed.

By default, timers will run whenever the player is not in hyperspace or taking off from a planet/wormhole. Timers can be given a series of `"activation requirements"` that limit when the timer is running though:
* `peaceful`: The player cannot be firing any weapons on their flagship. (Anti-missile turrets do not count against you.)
* `cloaked`: The player's flagship must be fully cloaked.
* `uncloaked`: The player's flagship must be fully uncloaked.
* `solo`: The player must not have any other escorts in the system with them. (Docked fighters don't count as being "in system" for the purposes of this requirement. Deploying the fighters would cause them to count against you, though.)
* `idle`: The player must not be sending any movement commands to their flagship and must be moving slowly. The default speed limit is a velocity of 5, but an optional value can be provided to this requirement to change how fast/slow the player is allowed to move.
* `system`: The name of an exact system, or a full [location filter](LocationFilters). The player must be within the named system, or within a system that matches the location filter.

Multiple activation requirements can be applied to the same timer. If at any point the player does not meet the activation requirements, the timer will reset its count back to 0, unless the `"pause when inactive"` tag is present, in which case the timer will pause.

Timer nodes are able to have triggers that run under certain circumstances:
* `on deactivation`: Runs the first time, and only the first time, that the timer is deactivated after having been activated.
* `on timeup`: Runs when the timer as completed.

For more details on triggers/mission actions, see the section below.

# Mission Action Triggers

A mission can also specify what happens at various key parts of the mission:

```html
on (offer | complete | accept | decline | defer | fail | abort | visit | stopover | waypoint | enter [<system>] | land [<planet>] | daily | disabled | deadline)
	[system | planet]
		<filter>
	log [<category> <header>] (<text> | scene <image>)
		(<text> | scene <image>)
		mark <system>...
			<system>
			...
		circle <system>...
			<system>
			...
	remove log <category> [<header>]
	dialog <text>
		<text>...
		phrase <phrase>
			...
			to display
				<conditions>
	dialog phrase <phrase>
	conversation <name>
	conversation
		...
	outfit <outfit> [<count#>]
	require <outfit>
	(give | take) ship <model> [<name>]
		count <count>
		id <id>
		unconstrained
		"with outfits"
		"requires outfits"
	payment [<base> [<multiplier>]]
	fine <amount>
	debt <amount>
		interest <amount>
		term <days>
	<condition> (= | += | -=) <value#>
	<condition> (++ | --)
	(set | clear) <condition>
	event <name> [<delay#> [<max#>]]
	fail [<mission-name>]
	music <name>
	mute
	mark <system> [<mission-name>]
	unmark <system> [<mission-name>]
	message <name>
	message
		...
	clearance grant <planet> [(full | limited) [<message>]]
	clearance revoke <planet>
```

Here are the events that can trigger a response:

* `offer`: when the initial mission is offered. This is the place to put the conversation or dialog that introduces the mission. (If the mission is a `job`, then `on offer` will trigger when the mission is accepted, although `on accept` will also trigger, so it's better to just move any desired actions into the `on accept`.)
* `complete`: when the mission is completed. This is when the player gets paid.
* `accept`: if the player agrees to accept a mission.
* `decline`: if the player decides to decline a mission.
* `defer`: if the player decides to defer a mission.
* `fail`: if the mission fails. If the mission fails mid-flight, this only triggers on the next landing. Always triggers instantly when used in place of `on abort`.
* `abort`: if the mission is aborted by the player. If no `on abort` action exists and the player aborts a mission, then any `on fail` action will be triggered instead.
* `visit`: you land on the mission's destination, and it has not failed, but you have also not yet done whatever is needed for it to succeed.
* `stopover`: you have landed on the last of the planets that are specified as a "stopover" point for this mission.
* `waypoint`: you have visited the last of the systems that are specified as a "waypoint" for this mission.
* `enter [<system>]`: your ship enters the given system for the first time since this mission was accepted. If no system is specified, a [location filter](LocationFilters) in the trigger body under a `system` node can be provided, triggering upon entering the first mtaching system. Otherwise, this triggers as soon as your ship takes off from the current planet.
* `land [<planet>]`: you land on the given planet for the first time since this mission was accepted. If no planet is specified, a [location filter](LocationFilters) in the trigger body under a `planet` node can be provided, triggering upon landing on the first matching planet. Otherwise, this triggers upon the first landing on any planet. Note that if both an `on stopover` and `on land` action could trigger on the same landing, only the `on stopover` action will occur. **(v. 0.11.0)**
* `daily`: every time the date advances (i.e. every jump between systems and departure from a planet). **(v. 0.9.15)**
* `disabled`: if the player's flagship becomes disabled. **(v. 0.10.3)**
* `deadline`: if the mission has a deadline that has elapsed and caused the mission to fail. **(v. 0.11.5)**

A mission is capable of having multiple `enter` and `land` triggers, but can only have one of every other trigger type. If multiple `enter` or `land` triggers are provided that do not have a specific system, planet, or location filter that they trigger by, then they will run one at a time in the order they are defined on subsequent triggers. For example:
```
on enter
	dialog "This will appear the first time you depart from the mission's source."
on enter
	dialog "This will appear after you jump the first time."
on enter
	# Nothing happens on the second jump.
on enter
	dialog "Welcome to your third jump."
```

Note that some triggers are incapable of generating `dialog`s or `conversation`s under certain circumstances. These triggers include:
* `offer` if the mission is also a `job`. (The job's `on accept` node should be used instead.)
* `accept` if the mission is not a `job`.
* `decline` and `defer` under any circumstance.
* `daily` under any circumstance prior to **v. 0.11.5**.

Beginning in **v. 0.10.9**, most of these triggers will not activate when the mission is already failed. In some cases, it still might be useful to keep track of the player until they land even if the mission failed. In these cases, you can make the triggers work by using `"can trigger after failure"`.
```html
on disabled
	"can trigger after failure"
	...
```

Beginning with **v. 0.9.9**, the `enter` action supports determining the system with a [location filter](LocationFilters). This filter is formatted in the same manner as `source` or `destination` for missions, or `system` for NPCs.
```html
on enter
	system
		<filter>
	...
``` 

```html
log [<category> <header>] (<text> | scene <image>)
	(<text> | scene <image>)
	mark <system>...
		<system>
		...
	circle <system>...
		<system>
		...
```

This creates a log entry in the player's log book, which is found on the player info page. Log entries are capable of having an optional category and header that they go under. If no category is given, then the log entry's header will be the date that the log was given, while the category will be the year.

An example of how one might use the log category and header includes creating a category of logs on the various factions of the game, with the headers being each of the factions. Existing vanilla categories are `"People"`, `"Minor People"`, and `"Factions"`. If a log is given with a category and header that already has an entry, then the new log will go below the existing entry under the same header.

Beginning in **v. 0.11.0**, a `scene` image can be specified at any point. This will generally be an image from images/scene/, but you can use other images as well, such as ship images or planet images. The image should be no more than 400 pixels wide, as the image is not scaled to match the size of the UI. Note that no swizzle will be applied to ship images, and these images cannot be animated at the moment.

Beginning in **v. 0.11.3**, logbooks can include systems to mark or circle. When the player selects this log from the logbook, the listed systems will be marked or circled on the map. Additionally, all dated log entries will recorded the system that player was located in when the entry was written.

```html
remove log <category> [<header>]
```

Beginning with **v. 0.10.11**, this removes a log entry specified by the category and header. With no header provided, it removes the whole category. You can't remove logs with no custom category (those which are sorted by date).

```html
dialog <text>
	<text>...
	phrase <phrase>
		...
		to display
			<conditions>
dialog phrase <phrase>
```

This gives a message to be displayed in a dialog message to the user. If the trigger is `on offer`, the dialog will have "accept" and "decline" buttons. Otherwise, it is a purely informational message and only an "okay" button is shown.

Each token following the `dialog` tag will be a separate paragraph. The first token may appear either on the same line or indented on a subsequent line. Beginning in **v. 0.10.9**, each line of text can also be given a `to display` node with a [condition set](Player-Conditions). Prior to **v. 0.11.3**, `to display` nodes were evaluated the moment the mission was created. Now, they are evaluated the moment the dialog is displayed, meaning that dialogs can react to condition changes that occurred during the mission.

`dialog phrase` can be used to create a single phrase that is used for multiple dialogs, instead of needing to copy and paste the same dialog over and over again. An example of where this is used in game is for `on visit` dialogs. Phrases can also be provided as child nodes that either refer to a named phrase or define a full phrase in place. The `to display` node can be used for named phrases, but not phrases defined in place. Phrases will be converted into a single line of text once the mission is instantiated, meaning that repeat displays of the same dialog (such as through an `on visit` node) will display the same message every time for the same mission.

As mentioned previously, text replacement is done on keywords like "`<destination>`" and "`<payment>`" within the dialog text.

```html
conversation <name>
conversation
	...
```

This specifies that a conversation will be shown to the player at this point in the mission. When a mission is being offered, the conversation can return `accept` or `decline`; conversations can also return special values like `die` or `explode` (if the conversation ends with the player dying or their flagship exploding) or `launch` (if the player should take off from the planet immediately).

For conversations that are offered when boarding a ship or completing an NPC, if the conversation ends with `launch`, `flee`, or `depart`, the ship in question will die.

As with the dialogs, text substitution is done throughout the conversation.

The syntax for conversations is described [here](WritingConversations).

```html
outfit <outfit> [<number#>]
require <outfit> [<number#>]
```

At this point in the mission, the named ship outfit (or some number of them, if a number is given) is installed in the player's flagship, or placed in the player's cargo if the flagship has no outfit space for it. If the number is negative, outfits are taken away, checking the player's flagship and the cargo holds of all in-system ships, or only the flagship's cargo if this is trigger is occurring while in flight or while boarding. If a mission removes outfits in its "complete" phase, it cannot be completed unless that outfit exists. This makes it possible to loan the player an outfit for the duration of a mission, or to require that the player disable a non-NPC ship and steal a particular piece of technology from it.

If the outfit cannot be installed due to lack of space, a warning message will be shown so the player knows that the outfit is not actually active (and may in fact be lost if they leave the planet).

The `require` keyword checks that the player has at least one of the named outfit, but does not take it away. For example, this could be used in the `on offer` phase to only offer a mission to players who have a "Jump Drive". Starting with **v. 0.9.9**, a specific quantity can be required, including 0 (i.e. the player cannot have any). If a non-zero quantity is specified, then the player's flagship is checked alongside the cargo holds of all in-system escorts, or only the flagship's cargo if this is a boarding mission. If a quantity of zero is specified, then the player cannot have that outfit anywhere on any of their ships.

Beginning in **v. 0.9.15**, if the outfit being gifted has the "map" attribute, then the player will be given the information from that map as if they had purchased it from the outfitter. If an outfit with the "map" attribute is being required by a mission and the required value is 0, then the player must have the nearest systems that match the size of the map outfit unvisited, but if the required value is greater than 0 then the nearest systems must be visited.

```html
give ship <model> [<name>]
```

Starting in **v. 0.9.13**, missions can gift ships to the player. The named ship model is given to the player. This ship model can be a [ship variant](CreatingShips#variants). It is optional that the given ship has a name, but if no name is provided then a random name will be generated from the civilian phrase. Beginning in **v. 0.10.9**, substitutions and phrases are expanded in gift ship names.

```html
(give | take) ship <model> [<name>]
	id <id>
	count <count#>
	unconstrained
	"require outfits"
	"with outfits"
```

Starting in **v. 0.10.3**, additional parameters may be given when giving a ship and a ship may also be taken.

```html
id <id>
```

When giving a ship, an identifying string may be provided. The gifted ship will then be associated with this id which can be used to take that specific ship at a later point. IDs of ships in the player's possession must be unique.

```html
count <count#>
```

A count may be specified to give or take more than one ship at a time. Note that an id may only be used if this value is equal to 1 (the default.)
Only non-zero, positive integer values are supported.

```html
unconstrained
"require outfits"
"with outfits"
```

The `unconstrained`, `"require outfits"`, and `"with outfits"` options are only applicable when taking a ship.

Ordinarily, when taking a ship, it will need to be in the player's system, not disabled, and not parked.
If `unconstrained` is specified, any ship the player owns may be taken, if it matches the other parameters.
If `"require outfits"` is specified, only ships with all the outfits present on the base model of the ship being taken will be selected, however this alone will not take the outfits as well.
If `"with outfits"` is specified, any outfits present on the base model specified in the `take ship` action will be taken as well as the ship, instead of being added to the local stock.

Note: while it may currently be possible to take a ship while the player is in flight, the behavior when this is done should be considered undefined and subject to change.

```html
payment [<base#> [<multiplier#>]]
```

This specifies the payment for a mission, which depends on the number of jumps between the source and destination and the amount of cargo and passengers. If the mission has waypoints or stopovers then the number of jumps needed to visit all waypoints and stopovers before reaching the destination is used. The exact formula is used to determine the final payment:

```c++
base + multiplier * (jumps + 1) * (10 * (# of passengers) + (tons of cargo))
```

If no base or multiplier is given, the default is base = 0, multiplier = 150. If a single value is given, it denotes a flat payment (i.e. multiplier = 0).

Multiple instances of `payment` are acceptable and useful in certain circumstances. For example, many of the generic human jobs have two payments. The first payment line is blank, indicating a job with no base amount and the default multiplier. The second line just contains a single value, which is interpreted as a flat amount. This allows a job to have a base amount, while otherwise scaling according to whatever the current default multiplier is. This allows the default multiplier to be adjusted globally without needing to edit individual jobs.
```
	on complete
		payment
		payment 2000
```

Normally, a `payment` value would only be given in the "on complete" section, but you can also have a negative value to be subtracted if the player fails the mission, or you could use a "payment" to advance the player some money when they first accept a mission. If the "on complete" payment is negative, the player cannot complete the mission if they have fewer than that number of credits.

```html
fine <amount#>
```

This specifies the fine for a mission, a high interest (0.006%, equivalent to a credit score of 0), short term (60 days) mortgage that must be paid.

```html
debt <amount>
	interest <amount>
	term <days>
```

Beginning in **v. 0.10.7**, mission actions may give debt to the player. Debt behaves similarly to a mortgage from the bank, except you receive no credits up front (unless your action also uses a `payment` node). A mission action may contain multiple `debt` nodes. This node has two optional children:
* `interest`: the interest rate of the debt where a value of 1 = 1%. Must currently be within the [range](https://en.wikipedia.org//wiki/Interval_(mathematics)) [0, 0.999]. If not present, uses your credit score to determine the interest rate in the same way that a normal mortgage would. May be explicitly set to 0%.
* `term`: the number of days that the debt must be paid within. Defaults to 365 days if not present.

```html
<condition> (= | += | -=) <value#>
<condition> (++ | --)
(set | clear) <condition>
```

This is used to adjust the "conditions" described previously, which form the requirements for other missions. You can either set the condition to a certain value (using the `=` operator), or add or subtract a value using `+=` or `-=`. As a shortcut, `++` means `+= 1` and `--` means `-= 1`. **You must place a space between the condition, the operator, and the value in order for the parser to interpret it correctly.**

The `set` and `clear` tags are shortcuts for `= 1` and `= 0`, respectively.

To change the player's reputation or combat rating, you may alter the `"reputation: <government>"`, or `"combat rating"` conditions. For example, a "bounty hunting" mission might automatically alter your reputation on whatever planet the mission ends on ("reputation"), and a mission for the Navy might improve your reputation with the Republic but reduce your reputation with the Free Worlds.

```html
event <name> [<delay#> [<max#>]]
```

This specifies that the given event happens at this point in the mission. Events may permanently alter planets or solar systems. If a delay is given, the event will occur that number of days from now. If both a minimum and a maximum delay is given, the number of days from now will be chosen randomly from within that interval. If no delay is given, the event will occur on the next day. Beginning in **v. 0.10.7**, events that are given a delay of 0 will be applied instantly, without requiring a day change to occur first. Event names cannot start with numerals.

```html
fail [<mission-name>]
```

This causes the named mission (or this mission, if no name is given) to fail immediately. The name should be the unique mission name that is used in condition strings, etc., not the "display name" that is shown to the player. This can be used, for example, to create a mission which gives you an item or payment if it is accepted, but is not actually added to your mission list. If you have multiple active missions of the same identifier (which may occur for repeatable missions such as jobs), then a `fail` action that specifies the identifier of those missions will fail all of them at once.

Prior to **v. 0.10.3**, `fail` with no mission name would fail all missions of the same name of the mission that the action was called by, just as if the mission name were explicitly defined. After this version, `fail` properly only fails the mission that called the action.

```html
music <name>
mute
```

Beginning in **v. 0.10.7**, using the `music` node causes the specified music track to begin playing once the action is triggered. The track name must be a path relative to the `sound` folder. For example, if you wanted to play the machinery sound that is used as ambient music for stations, you would provide the track name `ambient/machinery`.

If you provide `<ambient>` as the track name, then whichever music track is being played by your current planet will be played instead, or your current system if you're not on a planet.

The `mute` node can be used to stop all music tracks from playing.

```html
mark <system> [<mission-name>]
unmark <system> [<mission-name>]
```

Beginning in **v. 0.10.7**, the `mark` node can be used to mark new systems while the mission is active, while `unmark` can be used to unmark systems that have been marked, removing their marker from the map.

Beginning in **v. 0.11.0**, it is possible to mark or unmark systems in other active missions by giving the identifier of that mission. All instances of the named mission in the player's active mission list will be affected by each `mark` or `unmark`. If any matching mission is not marking a system being `unmark`ed or has already marked a system being `mark`ed, there will be no effect. If there are no matching missions, there will be no effect.

```html
message <name>
message
	...
```

Beginning in **v. 0.11.0**, actions can send [messages](CreatingMessages) to the list at the bottom of the screen. You can use either an existing named definition or provide your own. Messages defined as phrases can choose a different text from the phrase each time this action is run, but they cannot use custom substitutions defined by this mission.

```html
clearance grant <planet> [(full | limited) [<message>]]
clearance revoke <planet>
```

Beginning in **v. 0.11.5**, actions can grant clearance to planets. Unlike the `clearance` tag described above that is a direct child of the `mission`, clearance granted in this manner will persistent beyond the mission ending. Clearance access can either be "full", which is the default if no clearance level is named and allows full access to a planet's services after landing, or "limited," which is equivalent to having the `infiltrating` tag present and restricts your access to the planet's services while landed. Note that clearance is checked before checking if you have the reputation necessary to land on a planet, meaning that granting limited clearance to a planet that the player already has access to will restrict their access to that planet's services. An optional message can also be provided to the clearance, which will require the player to hail the planet before they can land. Omission of this message means that the planet can be landed on without hailing it.

Clearance granted in this way can then be revoked by a separate action later on.

One of the primary purposes of granting and revoking clearance in this manner instead of using the `clearance` tag for a mission destination is if the next mission in the chain is able to be blocked. Take the following example.

```
mission "Example A"
	passenger 1
	destination "Scary Castle"
	clearance

mission "Example B"
	source "Scary Castle"
	passenger 2
	blocked "Bet you didn't bring an extra bunk."
	to offer
		has "Example A: done"
```

If two missions were structured in this manner and the player is unable to land on "Scary Castle" without clearance, then mission B being blocked by a lack of passenger space will require the player to depart from the planet in order to go get more bunk space. Upon attempting to return to the planet, the clearance that was granted by the first mission will no longer be present, causing the player to be locked out of this storyline.

In this case, the missions should instead use the clearance action.

```
mission "Example A"
	passenger 1
	destination "Scary Castle"
	on accept
		clearance grant "Scary Castle"

mission "Example B"
	source "Scary Castle"
	passenger 2
	blocked "Bet you didn't bring an extra bunk."
	to offer
		has "Example A: done"
	on offer
		clearance revoke "Scary Castle"
```

Clearance is granted by the first mission after it has been accepted by the player, and is only revoked by the second mission after confirming that the player has enough passenger space and the second mission has offered.
