# Changelog

## Changed in v51

* Updated for 12.1.7
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Achievement rewards now show your progress
    * Requirement text shows "or" groups as alternatives
    * Translation support for the map button menu, options, and loot tooltips
    * Performance improvements when refreshing maps
    * Avoid a secret error when checking for vehicle status
    * Don't duplicate some tooltip lines when showing certain types of related point

## Changed in v50

* Gorgrond: stop showing the long-removed Sunken Treasure
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Update Krowi_WorldMapButtons-1.4 to v11
    * Performance improvements for points with routes
    * Avoid some taint issues with points that have no loot
    * Rares dropping mounts, toys or pets could show as less notable

## Changed in v49

* Garrison follower treasures now use the standard reward display
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * When Blizzard's own map pin already shows extra content, the plugin now attaches its tooltip below instead of showing nothing

## Changed in v48

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Timed world-event points show their timing in tooltips, and glow on the map while active or about to start
    * Cosmetic set loot wasn't properly counting as knowable, so points could vanish too early
    * Shared loot now respects the "this character only" setting
    * Try to avoid widget-related taint when inserting on world map pins

## Changed in v47

* Updated for 12.1.0
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)

## Changed in v46

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Turning on "Transmog exact items" didn't take effect until you reloaded

## Changed in v45

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Points you can't reach yet because of your level or your covenant now show as inaccessible with an explanation, rather than being hidden outright
    * Fixed an error that happened every time you entered a dungeon
    * Points that only appear while you have a particular buff vanished the moment you entered combat
    * Creature names could stay stuck at "Unknown" for the rest of the session
    * Fixed errors when checking points of interest, both across zones and on maps that have none
    * Routes to nearby and related points could corrupt the route of the point they belong to
    * Tooltips no longer list requirements that have nothing useful to say
    * Hovering a treasure could show none of its routes, or draw them to points that aren't shown
    * Treasures could stay visible after you'd collected everything, if one of the items had an appearance the game can't track
    * Shift-left-click to send a link to chat was broken
    * Transmog set rewards only counted as collected if you'd also finished the attached quest
    * Fixed several errors showing faction, calendar event and transmog set names

## Changed in v44

* Updated for 12.0.7
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)

## Changed in v43

* Updated for Midnight
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)

## Changed in v42

* Updated for 11.2.7

## Changed in v41

* Updated for 11.2.0
* Bring in systems improvements from [my War Within plugin](https://www.curseforge.com/wow/addons/handynotes-war-within), notably:
    * Fix creating waypoints for all related points from the right-click menu. Thanks to Taurenkey for this!

## Changed in v40

* Updated for 11.1.7

## Changed in v39

* Updated for 11.1.5

## Changed in v38

* Updated for 11.1.0
* Bring in systems improvements from [my War Within plugin](https://www.curseforge.com/wow/addons/handynotes-war-within)

## Changed in v37

* Bring in systems improvements from [my War Within plugin](https://www.curseforge.com/wow/addons/handynotes-war-within), notably:
    * Redesign of the settings and menus
    * Filters for rares and treasure so you can choose to show only "notable" ones, which you can configure
    * Color the rare icons to show whether they've got any of those notable things on them -- purple for unknown transmog, blue for more exclusive things
    * Setting for whether to track transmog by shared appearance, or from the specific item (the previous behavior)
    * Support for MapPinEnhanced when setting waypoints

## Changed in v36

* Updated for 11.0.2

## Changed in v35

* Updated for 11.0.0

## Changed in v34

* Updated for 10.2.0
* Handler updates:
  * Routes can appear on the minimap
  * Avoid some possible tooltip errors with other addons
  * Minimap routes should respect display settings
  * New config "only show notable NPCs": enable and rares will only be shown if they've got something for you (achievements or transmogs)

## Changed in v33

* Various achievement mobs have their achievement-criteria added for better completion-checking
* Give the mount-dropping rares a special icon
* Various things should always show on the minimap:
  * Ever-Shifting Mirror portals
  * Voidtalon portals
  * All treasures
* Warleader Tome's route in Nagrand is now shown
* Orumo's note now mentions the apparent workaround to its summoning mechanic

## Changed in v32

* Don't show the Ever-Shifting Mirror portals for people who don't have the toy
* The labels on the portals were inverted
* Fix a coordinate in the note for the Snow Hare's Foot in Frostfire
* Use Blizzard waypoints if TomTom isn't available

## Changed in v31

* Add the portals for the Ever-Shifting Mirror toy
* Fix an error that occurred with the "groups" item in the dropdown menu

## Changed in v30

* Updated for 10.0.2

## Changed in v29

* Updated for 10.0.0

## Changed in v28

* Use LibUIDropDownMenu-4.0 to avoid the taint mess of UIDropDownMenu
* Just use the TOC title for the tooltips
* Show a tooltip on the map icon
* Don't create the point dropdown until it's needed
* Label for criteria=true case should show achievement name
* Some cosmetic items were incorrectly saying they don't drop

## Changed in v27

* Updated for 9.2.7

## Changed in v26

* Updated for 9.2.5, fixing transmog errors
* Systems updates from [HandyNotes: Shadowlands Treasures](https://www.curseforge.com/wow/addons/handynotes-shadowlands-treasures)

## Changed in v25

* Updated for 9.2

## Changed in v24

* Updated for 9.1
* Datamined for missing loot data
* Cross/check in tooltips for knowable loot

## Changed in v23

* Rearranged a lot of data, with various incidental fixups
* Fixed the Voidtalon portals not showing up in zones where you own the treasure map
* Changed the behavior of the treasure-map suppression -- if you set the "show found" option, the treasure-map treasures will now show again
* Fixed Dekorhan's position
* Systems updates from [HandyNotes: Shadowlands Treasures](https://www.curseforge.com/wow/addons/handynotes-shadowlands-treasures):
    * Toggle for the overlay button if you want to disable it
    * Rares which drop collectable loot can be told to count as complete if you've got their drop
    * Rares which are part of an achievement can be told to count as complete if you've got the achievement, regardless of their quest status
    * Changed how tooltips anchor on the map

## Changed in v22

* Added a bunch of missing drops
* Cleaned up some overly long labels

## Changed in v21

* Cleaned up some data, filled out Tanaan Jungle rares better

## Changed in v20

* Pick up fixes and improvements from [HandyNotes: Shadowlands Treasures](https://www.curseforge.com/wow/addons/handynotes-shadowlands-treasures)

## Changed in v19

* Update for 9.0.2

## Changed in v18

* After many years, hide the bugged Sunken Treasure in Shadowmoon Valley

## Changed in v17

* Updated for Shadowlands API changes
* Fixed icons being all over the place while in caves, by update for the new UIMapID system

## Changed in v16

* Updated for Battle for Azeroth API changes
* Fixed TomTom integration

## Changed in v15

* Update for 7.2
* Fix the lunchbox location in Talador
* Add an explanation for acquiring Ahm in Talador
* Fractured Sunstone in Arak has a new questid
* Fix Leorajh's coordinates in Arak
* Add missing Dusty Lockbox in Shadowmoon

## Changed in v14

* Update for 7.1
* Remove the Demon Hunter starting zone
* Finally add the new questid for the formerly-bugged Shadowmoon Valley treasure
* Use named texture atlases, so it's less likely icons will randomly change in future patches

## Changed in v13

* Change how map icons are generated, to use new 7.0 APIs

## Changed in v12

* Updated for 7.0
* Add Voidtalon portals
* Include pre-launch Legion treasures, like Demon Hunter starting zone, temporarily

## Changed in v11

* New option: hide treasures in zones whose map you own
* Added: Ancestral Greataxe
* Include Fen Tao in the Horde side of Ashran as well

## Changed in v10

* The Pepes for I Found Pepe are now listed
* Various missing followers were added

## Changed in v9a

* TOC bumped

## Changed in v9

* Added Tanaan Jungle treasures
* Followers: Goldmane, Dagg, Fen Tao
* For repeatable treasures with a toy, count knowing the toy as "already found"

## Changed in v8

* Followers: Archmage Vargoth
* Fill in missing bits of Frostfire, mostly involving hunting things down inside
  Bladespire Fortress.

## Changed in v7

* The hide-node menu item wasn't clickable if TomTom wasn't installed
* Use the followers API to check whether a follower is already known, so we
  don't have to rely on quest completion
* Follower: Leorajh

## Changed in v6

* Followers: Abu'gar, Artificer Romuul, Tormmok
* ...make faction-specific notes work

## Changed in v5

* Allow hiding of specific nodes
* Fill out Horde garrison
* Allow faction-specific nodes
* Notes on many treasures

## Changed in v4

* Fill out Shadowmoon

## Changed in v3

* If all we know about a node is that there's an NPC, actually display an icon
* Watch for the LOOT_CLOSED event to refresh nodes
* New option: don't show the full item tooltip

## Changed in v2

* Fix adding TomTom waypoints
* Fix lots of small issues with treasure locations and notes

## Changed in v1

* Add: Nagrand, Spires of Arak, Talador, Gorgrond
* Option to not show NPCs

## Changed in v0.1

* Initial release
* Partial Frostfire and Shadowmoon
