# Introduction

Announcements are a new root node introduced in **v. 0.11.5**. Announcements that are able to be displayed to a player can be viewed using the "Announcements" button on the main menu.
The [syntax](DataFormat#grammar-specifications) for the definition of an announcement is:

```html
announcement <name> [<section-name> [<page-name>]]
	popup [<priority>]
	"display order" <order#>
	to display
		<condition-set>
	entry <header>
		scene <scene>
		<text>
```

## Characteristics

```html
announcement <name> [<section-name> [<page-name>]]
```

The "name" of an announcement is its unique identifier. The section name and page name specify where in the UI the announcement appears. If either the section or page name are omitted, then they will use the announcement's identifier. If the section and page name are specified, then the unique identifier will not be displayed in game.

If you intend to use announcements in a plugin, it is good decorum to make it clear either in the visible name of the announcement or in the text of the announcement which plugin it is coming from, as to not cause confusion with other plugins or with the base game.

```html
popup [<priority#>]
"display order" <order#>
to display
	<condition set>
```

Announcements can be made to popup when they are available to display to the player upon entering the main menu. A priority number can be provided to determine which announcement should be the one that pops up if multiple announcements are able to do so at once. Providing no number is the same as providing 0. The announcement with the highest priority is the one that will be displayed first.

`"display order"` is a number that determines the order that the announcement should be displayed within its section, ordered from lowest to highest. If an announcement isn't defined with a `"display order"`, then it will be given one automatically from a counter that increments by 1 for every new announcement that is defined, meaning that the default behavior of announcements is to display in the order they are defined.

A `to display` condition set can be used to limit when an announcement becomes visible. Any conditions specified here refer to global conditions (see `"global: "` on the [Player Conditions](Player-Conditions#modifiable) page), and do not need or allow the use of the `"global: "` prefix, since the global conditions are accessed directly and are the only conditions able to be used.

Announcements that have already been displayed to the player will be recorded in their global conditions (`"announcement: <name>"`) so that they do not pop up again. There is an "Announcement popups" preference that can be turned off to prevent the main menu from creating popups.

```
entry <header>
	scene <scene>
	<text>
```

An announcement can have any number of `entry` nodes, specified in order of appearance, and each entry can have any number of scenes and text. The entry's header will appear above any scene and text in the entry in a lighter text. Scenes are a path to an image to be displayed in the announcement.
