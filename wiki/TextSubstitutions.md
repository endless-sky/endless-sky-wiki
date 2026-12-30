# Introduction

Substitutions are wildcard pieces of text that will get replaced with a separate piece of text before being displayed to the player.

# Types of Substitutions

### Contextual Substitutions

Contextual substitutions are the most common substitutions to encounter. They take the form `<label>`, and the different types of labels you can use depend on where the text is being defined. For more on contextual substitutions, see the [substitutable text](#substitutable-text) section below.

### Player Substitutions

Player substitutions also take the form of `<label>`, but differ from other substitutions in that they are typically populated the moment the text is displayed to the player. By contrast, something like the contextual substitutions in missions are made when the mission is created instead of when the text in the mission is displayed to you. By being populated on the fly, this means that these substitutions will display up-to-date information about the player.

Exceptions to this on the fly behavior are as follows:
- Mission names and NPC names created by missions will be populated with player conditions when the mission is created so that the mission name doesn't change while it's active.
- Log entries created by missions will populate their player substitutions the moment the log entry is created so that the log entry becomes a snapshot in time of what your state was at that moment.

Note that these substitutions are considered "reserved," and you will be prevented from defining custom substitutions that use the same labels.

* `<first>`: The player's first name.
* `<last>`: The player's last name.
* `<original first>`: The player's original first name, from when the pilot was first created. Will only differ from `<first>` if the player was given the opportunity to change their name. **(v. 0.11.1)**
* `<original last>`: The player's original last name, from when the pilot was first created. Will only differ from `<last>` if the player was given the opportunity to change their name. **(v. 0.11.1)**
* `<date>`: The current date in the format "Day, DD Mon YYYY", "Day Mon DD, YYYY", or "YYYY-MM-DD", depending on the value of the "Date format" preference. If used in the context of a mission, will be overwritten by that mission's deadline if it has one. **(v. 0.9.9)**
* `<day>`: The current date in the format "the DDth of Month" or "Month DDth", depending on the value of the "Date format" preference. If used in the context of a mission, will be overwritten by that mission's deadline if it has one. **(v. 0.9.9)**
* `<current date>`: The same as `<date>`, but won't be overwritten by another source. **(v. 0.11.5)**
* `<current day>`: The same as `<day>`, but won't be overwritten by another source. **(v. 0.11.5)**
* `<ship>`: The name of the player's flagship, or the name of an NPC if used in text that is created by an NPC interaction (e.g. a `conversation` created by an NPC action).
* `<model>`: The display model of the player's flagship, or the display model of an NPC if used in text that is created by an NPC interaction. **(v. 0.10.9)**
* `<flagship>`: The name of the player's flagship. **(v. 0.10.14)**
* `<flagship model>`: The display model of the player's flagship. **(v. 0.10.14)**
* `<current planet>`: The planet that the player is currently landed on, if any. **(v. 0.11.1)**
* `<current system>`: The system that the player is currently in. **(v. 0.11.1)**
* `<previous planet>`: The planet that the player was landed on prior to the current one. **(v. 0.11.1)**
* `<previous system>`: The system the player was in prior to the current one. **(v. 0.11.1)**
* `<start planet>`: The display name of the planet the player started on. **(v. 0.11.1)**
* `<start system>`: The display name of the system containing the planet the player started on. **(v. 0.11.1)**
* `<start date>`: The in-game date the player started their journey, in a short form (i.e. matching the format used by `<date>`). **(v. 0.11.1)**
* `<start long date>`: The date the player started their journey, in a more verbose form (i.e. matching the format used by `<day>`. **(v. 0.11.1)**
* `<start credits>`: The amount of credits the player started their journey with. **(v. 0.11.1)**
* `<start credit score>`: The credit score the player started their journey with. **(v. 0.11.1)**
* `<start debt>`: The total amount of debt, of all kinds, that the player started their journey with. **(v. 0.11.1)**

### Global Substitutions

Beginning with **v0.9.15**, content creators are able to create custom substitutions.

The [syntax](DataFormat#grammar-specifications) for the definition of a custom substitution is:

```html
substitutions
	<text> <replacement>
		[<condition set>]
	...
```

A `substitutions` node can be defined in two places. The first place is as a child of a `missions` node, as described in the [creating missions](CreatingMissions#text-replacements) page. Substitutions defined in this way apply only to the mission they are defined within. The second way to define substitutions is with the `substitutions` node being a root node. Substitutions defined in this way are applied globally to all text.

```html
<text> <replacement>
```

Substitutions search for the text on the left and replace it with the text on the right whenever it is found within a piece of text. Multiple replacements of the same text can be defined, but whichever replacement is evaluated last is the one that gets used.

Beginning in **v. 0.10.9**, custom substitutions can contain phrases and nested substitutions. Nested phrases and substitutions will be expanded recursively (with guards against infinite recursion), meaning that you can have multiple layers of substitutions that reference other substitutions. Nested phrases are recursively expanded first, then substitutions are recursively expanded. This means that nested phrases can contain nested substitutions, but nested substitutions should not contain any nested phrases, as otherwise they will remain unexpanded.

As mentioned above, you can't use the same label as a [player substitution](#player-substitutions).

```html
<text> <replacement>
	[<condition set>]
```

Text replacement lines are able to define a [condition set](Player-Conditions) that determines whether the text replacement is used. This allows for certain text replacements to only be used under certain circumstances. Combining this with defining multiple replacements for the same piece of text, you can create a substitution that reacts to the player's actions or attributes. See the [examples section](#examples) below for more details.

Note that currently, the condition sets for substitutions are evaluated when the mission is instantiated. This means that actions taken during a mission can not change the outcome of any substitutions, as they have already made their text replacements. If you wish to change the outcome of text based on conditions that could have changed during the mission, then you should instead use [`branch`](WritingConversations#branch) or `to display`.

### Nested Phrases

```js
	`"${flowers} are the best flower!`
```

Using the `${<phrase>}` syntax, text can contain text that is randomly generated from the named phrase. For more details, see the page on [creating phrases](CreatingPhrases#using-phrase-to-place-phrases-within-words). This feature was first implemented in **v. 0.10.0** to mission text and a few other locations, and expanded to cover all forms of displayed text in **v. 0.11.5**.

### Condition Substitutions

Using the `&[<format>@<condition>]` syntax, text can refer to the value of the [player's conditions](Player-Conditions), with various optional formats that can be used. These substitutions are made at the same time as the [player substitutions](#player-substitutions) described above, meaning that the values the player will see are up to date as they are viewed.

Given the following conditions and text:
```html
	"abc" 5000000
	"xyz" 5000
```
```js
	`"I need &[xyz] cows tomorrow."`
	`"I need &[tons@xyz] of cows tomorrow."`
	`"I need &[scaled@abc] cows tomorrow."`
	`"I need &[credits@abc] of cows tomorrow."`
	`"I need &[number@abc] cows tomorrow."`
	`"I need &[raw@abc] cows tomorrow."`
	`"I need &[playtime@abc] of your life."`
```

You will get:
```js
	`"I need 5,000 cows tomorrow"`
	`"I need 5,000 tons of cows tomorrow."`
	`"I need 5M cows tomorrow."`
	`"I need 5M credits of cows tomorrow."`
	`"I need 5,000,000 cows tomorrow."`
	`"I need 5000000 cows tomorrow."`
	`"I need 57d 20h 53m 20s of your life."`
```

This feature was first added in **v. 0.10.1** to mission conversations, and expanded to cover all forms of displayed text in **v. 0.11.5**.

### Command Substitutions

Command substitutions also take the form of `<label>`, and are used to convert the name of a command (as seen in the controls menu) into the name of the key that activates that command. For example, `<Initiate hyperspace jump>` would become `"J"` if that was the key that the player had mapped to that command.

Prior to **v. 0.11.5**, only help dialogs and messages supported this substitution type.

# Substitution Precedence

Notice that of the different substitution formats, global, contextual, player, and command substitutions all share the same format of `<label>`. This means that it's possible for the same label to exist in different substitution types. As noted, player substitutions are reserved and will be prevented from being used in custom global or contextual substitutions. But if a global and contextual substitution share the same label, the contextual substitutions will take precedence over the global substitutions. See the [order of precedence](#order-of-precedence) example for more.

Command substitutions will take precedence over both global and contextual substitutions, although it is not expected that command substitutions will be used outside of help text.

# Substitutable Text

The following locations within the game support all of the text substitutions described above, unless otherwise stated, along with information on what contextual substitutions they support. (Note that not all areas of text in the game have their own contextual substitutions.)
- All [mission-related](CreatingMissions.md) text, including the mission's name and description, any dialogs, conversations, or log entries created by the mission, the names of NPCs or ships gifted to the player from the mission, and more.
  - See the page on creating missions for the supported contextual substitutions.
- Planet and spaceport [descriptions](MapData.md#planets). **(v. 0.11.5)**
  - `<planet>`: The name of the planet.
  - `<government>`: The government of the planet.
- [Spaceport news](CreatingNews.md). **(v. 0.11.5)**
  - `<planet>`: The planet you're in the spaceport of.
  - `<government>`: The government of the planet.
- [Ship](CreatingShips.md) and [outfit](CreatingOutfits.md) descriptions. **(v. 0.11.5)**
- NPC [hails](CreatingGovernments.md#hails).
  - `<npc>`: The name of the NPC. **(v. 0.9.9)**
  - `<npc model>`: The name of the ship model of the NPC. **(v. 0.11.5)**
  - `<government>`: The name of the NPC's government. **(v. 0.11.5)**
- Planet hails, including [tribute messages](MapData.md#tribute).
  - `<planet>`: The name of the planet. **(v. 0.11.5)**
  - `<government>`: The name of the planet's government. **(v. 0.11.5)**
  - `<credits>`: The number of credits paid by this planet per day as tribute upon dominating it. Added in **v. 0.11.1** for only the message sent when a planet surrenders, and expanded to work in all planet hails in **v. 0.11.5**.
- [Messages](CreatingGovernments.md#illegals-and-atrocities) that appear when you are scanned with illegal items. **(v. 0.11.5)**
- UI tooltips and help dialogs. **(v. 0.11.5)**
  - Exception: tooltips do not support player substitutions. Condition substitutions can only access global conditions.
- [Start descriptions](Creating-Starts). **(v. 0.11.5)**
  - Do not support player substitutions since they are outside of the context of a player. Condition substitutions can only access global conditions.
- [Announcements](Creating-Announcements). **(v. 0.11.5)**
  - Do not support player substitutions since they are outside of the context of a player. Condition substitutions can only access global conditions.

# Examples

### Using global substitutions

Global substitutions are defined by a `substitutions` root node. This node can be placed in any data file at any point, and the new replacements will be added to a global list by the game.

```
substitutions
	"<author>" "Michael Zahniser"

phrase "thank the author"
	word
		"Remember to thank the author, <author>!"

mission "Wow!"
	...
	on offer
		conversation
			`You walk into the spaceport and run into none other than <author>, the creator of the game!`
			...
```

The above substitution, phrase (should it be used as a ship hail), and mission would result in the hail, "Remember to thank the author, Michael Zahniser!" and the mission conversation, "You walk into the spaceport and run into none other than Michael Zahniser, the creator of the game!"

### Using mission substitutions

Mission substitutions are defined by a `substitutions` node that is a child of a mission.

```
mission "Oh no"
	...
	landing
	substitutions
		"<nemesis>" "Blue"
	dialog
		`When you land, you walk within the line of sight of your nemesis <nemesis>, who challenges you to a duel. Do you accept?`
```

Substitutions will apply to all text generated by a mission (e.g. conversations, dialogs, mission description). The above would result in the dialog, "When you land, you walk within the line of sight of your nemesis Blue, who challenges you to a duel. Do you accept?"

### Order of precedence

```
substitution
	"<greeting>" "Hello there"
	"<mission>" "destroy"
	"<planet>" "Luna"

mission "Destroy the Moon?"
	...
	destination "Earth"
	substitutions
		"<mission>" "travel to"
		"<planet>" "New Boston"
	on offer
		conversation
			`<greeting>. I want you to <mission> <planet>.`
			...
```

The above conversation would read, "Hello there. I want you to travel to Earth." The global substitution `<greeting>` is never overridden and thus gets used. The substitution `<mission>` is defined globally and within the mission, but the mission-specific substitution takes precedence over the global definition. The substitution `<planet>` is defined by all three sources, but the hardcoded replacement of the mission's destination planet takes precedence over the other two substitution sources.

### Order of execution

```
substitution
	"<storage>" "<container> of <commodity>"

mission "Forrest Gump"
	...
	cargo "chocolates" 1
	substitutions
		"<container>" "a box"
	on offer
		dialog
			"You sit down on a bench next to Forrest Gump. He offers you <storage>."
```

The above dialog would read, "You sit down on a bench next to Forrest Gump. He offers you a box of chocolates." Since global substitutions are executed first, the sentence `He offers you <storage>.` becomes `He offers you <container> of <commodity>.` The `<container>` text is then replaced with "a box" by the mission substitutions, and `<commodity>` is replaced by "chocolates" from the hardcoded substitutions.

The same behavior would be observed if `<storage>` was defined above `<container>` within the mission substitutions. But if the order was reversed then the dialog would read, "He offers you \<container\> of chocolates," since the `<container>` replacement would have already been executed before the text "\<container\>" was added to the dialog.

### Using condition sets on replacements

```
substitutions
	"<net worth>" "poor"
	"<net worth>" "rich"
		"net worth" >= 100000000
```

The above substitutions would replace `<net worth>` with "poor", unless the player's net worth condition is above 100m credits, in which case the replacement would become "rich". Should the player's net worth drop, then the "poor" replacement would be used again.

Since substitutions are evaluated in the order they are defined, you must be careful with how you order conditional substitutions. For example, if instead of defining the "poor" replacement first, the "rich" replacement were defined first, then the "poor" replacement would always overwrite the "rich" replacement, since an empty condition set is always true. Similarly, if there were some third replacement with a condition of `"net worth" >= 1000000`, then that would need to be defined between the two in the example, as if it were defined first then it would be overwritten by "poor," and if it were defined last then it would always overwrite "rich."

### Changing substitutions through events

The global substitutions list can be added to through [events](CreatingEvents). 

```
substitutions
	"<title>" "Captain"

event "player warlord"
	substitutions
		"<title>" "Warlord"

mission "You are now a warlord"
	to offer
		"reputation: Pirate" > 100
		"reputation: Merchant" < 100
	on offer
		event "player warlord"
		fail
```

The above data would change the player's title replacement from "Captain" to "Warlord" after you get a high enough pirate reputation and a low enough merchant reputation. The distinction between using an event to make this change and defining the substitution like below is that the above data creates a permanent change, while the below data would change the player's title back to "Captain" if they improved their reputation with merchants or lost reputation with pirates.

```
substitutions
	"<title>" "Captain"
	"<title>" "Warlord"
		"reputation: Pirate" > 100
		"reputation: Merchant" < 100
```
