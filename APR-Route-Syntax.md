* * *

# <a name="Table_of_Contents">Table of Contents</a>

* * *

1. [Primary Steps](#PrimarySteps)
    * [PickUp/PickUpDB](#pickup)
    * [Qpart/QpartDB](#qpart)
    * [QpartPart](#qpartpart)
    * [Waypoint](#waypoint)
    * [Done/DoneDB](#done)
    * [GetFP](#getfp)
    * [SetHS](#seths)
    * [UseHS](#usehs)
        * [UseGarrisonHS](#usegarrisonhs)
        * [UseDalaHS](#usedalahs)
    * [Treasure](#treasure)
    * [UseFlightPath](#useflightpath)
        * [Boat](#)
        * [NodeID](#)
        * [Name](#)
    * [DropQuest](#dropquest)
        * [DroppableQuest](#)
    * [ZoneDoneSave](#)
2. [Optionals](#optionals)
    * [ExtraLineText](#extralinetext)
        * [ExtraLine](#)
    * [RaidIcon](#raidicon)
    * [Fillers](#fillers)
    * [Button](#button)
    * [SpellButton](#spellButton)
    * [Gossip](#gossip)
	* [GossipOptionIDs](#gossipoptionids)
    * [UseGlider](#useglider)
    * [ETA](#eta)
    * [SpecialETAHide](#specialetahide)
    * [PickupDB/QpartDB/DoneDB](#pickupdb)
    * [ChromiePick](#chromiepick)
    * [LeaveQuest](#leavequest)
    * [LeaveQuests](#)
    * [SpellTrigger](#spelltrigger)
    * [Dontskipvid](#dontskipvid)
    * [PickedLoa](#pickedloa)
    * [BreadCrum](#breadcrum)
    * [Faction](#)
    * [Race](#)
    * [Gender](#)
    * [Class](#)
    * [HasAchievement](#)
    * [DontHaveAchievement](#)
    * [ExitTutorial](#)
    * [WarMode](#)
    * [Grind](#)
    * [ZoneStepTrigger](#)
    * [Range](#)
    * [Coord](#)
    * [NoArrow](#)
    * [QuestLineSkip](#)
    * [Group](#)
    * [GroupTask](#)
    * [LoaPick](#)
    * [SpecialLeaveVehicle](#)
    * [VehicleExit](#)
    * [SpecialFlight](#)
    * [Bloodlust](#)
    * [InVehicle](#)
    * [DoIHaveFlight](#)
    * [NoAutoFlightMap](#)
    * [DenyNPC](#)
    * [TrigText](#)
    * [Emote](#)
    * [InstanceQuest](#)
3. [Example Formatting](#exampleformatting)


* * *

## <a name="Primary Steps">Primary Steps</a>

* * *

For each step type, these are the sub-"units" needed:

### <a name="pickup">**PickUp/PickUpDB**</a>
A step used to pick up a quest.
* Coord (coordinates)
* PickUpDB (optional) - used when there are multiple questIDs for the same quest (different faction/classes/etc).

Sample:
```lua
    { -- Step XXX
        ["PickUp"] = {
            99999,
        },
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
    },
```
Sample with PickUpDB:
```lua
    { -- Step XXX
        ["PickUp"] = {
            99999,
        },
        ["PickUpDB"] = {
            99999,
            88888,
        },
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
    },
```

[[Back to top]](#top)

### <a name="qpart">**Qpart/QpartDB**</a>
* Coord (coordinates) = where the arrow points to,
* Range = the range from Coord that the arrow will disappear
* QpartDB (optional) - used when there are multiple questIDs for the same quest (different faction/classes/etc).

Sample:
```lua
    { -- Step XXX
        ["Qpart"] = {
            [99999] = {
                ["1"] = "1",
            },
        },
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
        ["Range"] = 99,
    },
```
Sample with QpartDB:
```lua
    { -- Step XXX
        ["Qpart"] = {
            [99999] = {
                ["1"] = "1",
            },
        },
        ["QpartDB"] = {
            99999,
            88888,
        },
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
        ["Range"] = 99,
    },
```

[[Back to top]](#top)

### <a name="qpartpart">**QpartPart**</a>
* Coord (coordinates) = where the arrow points to,
* Range = the range from Coord that the arrow will disappear
* TrigText - Coord Text: indicates the part of the Qpart being completed. E.g., use 1/3, 2/3, 3/3 as the argument.

Sample:
```lua
    { -- [Step XXX
        ["QpartPart"] = {
            [9999] = {
                ["1"] = "1",
            },
        },
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
        ["Range"] = 0.75,
        ["TrigText"] = "1/4",
    },
```

[[Back to top]](#top)

### <a name="waypoint">**Waypoint**</a>
* Coord = where the arrow will point to,
* Range = the range from Coord that the arrow will disappear
* NOTE: Coord + Range = where the Waypoint step will _complete_ and move to next step

Sample:
```lua
    { -- Step XXX
        ["Waypoint"] = 99999,
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
        ["Range"] = 99,
    },
```

[[Back to top]](#top)

### <a name="done">**Done/DoneDB**</a>
* Coord (coordinates)
* DoneDB (optional) - used when there are multiple questIDs for the same quest (different faction/classes/etc).

Sample:
```lua
    { -- Step XXX
        ["Done"] = {
            99999,
        },
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
    },
```
Sample with DoneDB:
```lua
    { -- Step XXX
        ["Done"] = {
            99999,
        },
        ["DoneDB"] = {
            99999,
            88888,
        },
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
    },
```

[[Back to top]](#top)

### <a name="getfp">**GetFP**</a>
* Coord (coordinates)
* Range

Sample:
```lua
    { -- Step XXX
        ["GetFP"] = 99999,
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
        ["Range"] = 99,
    },
```

[[Back to top]](#top)

### <a name="seths">**SetHS**</a>
* Coord (coordinates)
* HSZone (zoneID) (optional)

Sample:
```lua
    { -- Step XXX
        ["SetHS"] = 99999,
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
    },
```

[[Back to top]](#top)

### <a name="usehs">**UseHS**</a>
* Coord (coordinates)

Sample:
```lua
    { -- Step XXX
        ["UseHS"] = 99999,
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
    },
```

[[Back to top]](#top)

### <a name="usegarrisonhs">**UseGarrisonHS**</a>
* Coord (coordinates)

Sample:
```lua
    { -- Step XXX
        ["UseGarrisonHS"] = 99999,
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
    },
```

[[Back to top]](#top)

### <a name="usedalahs">**UseDalaHS**</a>
* Coord (coordinates)

Sample:
```lua
    { -- Step XXX
        ["UseDalaHS"] = 99999,
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
    },
```

[[Back to top]](#top)

### <a name="treasure">**Treasure**</a>
* Coord (coordinates)
* Range

Sample:
```lua
    { -- Step XXX
        ["Treasure"] = 99999,
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
        ["Range"] = 99,
    },
```

[[Back to top]](#top)

### <a name="useflightpath">**UseFlightPath**</a>
* Coord (coordinates)
* Name (where to fly to)
* RaidIcon (NPCid of flight master) - optional
* Gossip = 1 (optional)

Sample:
```lua
    { -- Step XXX
        ["UseFlightPath"] = 99999,
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
        ["Range"] = 99,
        ["Name"] = "Pinewood Post, Ohn'ahran Plains",
        ["NodeID"] = 2798,
    },
```

[[Back to top]](#top)

### <a name="dropquest">**DropQuest**</a> ###
Used for a step where an NPC drops an item that starts a quest
* Coord (coordinates)
* DroppableQuest (what mob drops the quest item)
    * Text (NPC Name)
    * Qid (quest ID of the quest given by the dropped item)
    * MobId (npcID of the mob that drops the item)

Sample:
```lua
    { -- Step XXX
        ["DropQuest"] = 99999,
        ["Coord"] = {
            ["x"] = 9999.9,
            ["y"] = 9999.9,
        },
        ["DroppableQuest"] = {
            ["Text"] = "NPC Name",
            ["Qid"] = 99999,
            ["MobId"] = 999999,
        },
    },
```

[[Back to top]](#top)

* * *

## <a name="optionals">**Optionals:**</a>

* * *

### <a name="extralinetext">ExtraLineText</a>
### <a name="raidicon">RaidIcon</a>
 - puts a skull icon on npcID
### <a name="fillers">Fillers</a>
### <a name="button">Button</a>
### <a name="spellButton">SpellButton</a>
### <a name="gossip">Gossip</a>
### <a name="gossipoptionids">GossipOptionIDs</a>
 - allows use of multiple GossipOptionIDs on the same step

Sample:
```lua
{ Qpart = { [57977] = { 2 } }, GossipOptionIDs = { 52974, 52975, 52976, 52977 }, Fillers = { [57264] = { 1 } }, Range = 0.61, Coord = { y = -4236.3, x = -5284.7 } }, }, -- [1]
```
### <a name="useglider">UseGlider</a>
### <a name="eta">ETA</a>
- (afk timer); units=seconds
### <a name="specialetahide">SpecialETAHide</a>
- hides timer to prevent QuestList from advancing (at least that is my guess-Pahonix); looks like is needed on current step and next step like a toggle on/off, though apparently not always?)
### <a name="pickupdb">PickupDB/QpartDB/DoneDB</a>
- these are used when there are multiple questIDs for the same quest (different faction/classes/etc). They accompany a Pickup/Qpart/Done in the same step.
### <a name="chromiepick">ChromiePick</a>
- custom function for picking timeline at Chromie, accompanies PickUp step
### <a name="leavequest">LeaveQuest</a>
- abandons a quest in QuestLog
### <a name="spelltrigger">SpellTrigger</a>
- ???
### <a name="dontskipvid">Dontskipvid</a>
- prevents cutscene skipping on that step
### <a name="pickedloa">PickedLoa</a>
- BFA Horde specific - indicates steps to be completed depending on which Loa is selected. QuestIDs 47438 ([Picking a Side](https://wowhead.com/quest=47438))
### <a name="breadcrum">BreadCrum</a>
- Indicates a step that can be skipped? Depends on certain quest(s) being already completed

[[Back to top]](#top)

* * *

## <a name="exampleformatting">Example Formatting</a>

* * *

```lua
AAP.RouteQuestStepList["Route_Name"] = {
    {
        ["PickUp"] = {
            33815, -- [1]
        },
        ["PickUp"] = {
            34592, -- [1]
            34375, -- [2]
        },
        ["Done"] = {
            33868, -- [1]
        },
        ["Done"] = {
            34592, -- [1]
            34375, -- [2]
        },
        ["Qpart"] = {
            [34364] = {
                ["1"] = "1",
            },
        },
        ["Qpart"] = {
            [34592] = {
                ["1"] = "1",
            },
            [34375] = {
                ["1"] = "1",
            },
        },
        ["QpartPart"] = {
            [9999] = {
                ["1"] = "1",
            },
        },
        ["Fillers"] = {
            [34822] = {
                ["1"] = "1",
            },
        },
        ["Fillers"] = {
            [33119] = {
                ["1"] = "1",
            },
            [33898] = {
                ["1"] = "1",
            },
        },
        ["PickUp"] = {
            62000,
        },
        ["PickUpDB"] = {
            62000,
            57879,
            57878,
        },
        ["Qpart"] = {
            [62000] = {
                ["1"] = "1",
                ["2"] = "2",
                ["3"] = "3",
                ["4"] = "4",
            },
        },
        ["QpartDB"] = {
            62000,
            57879,
            57878,
        },
        ["Done"] = {
            62000,
        },
        ["DoneDB"] = {
            62000,
            57879,
            57878,
        },
        ["GetFP"] = 99999,
        ["SetHS"] = 62707,
        ["UseHS"] = 34230,
        ["UseFlightPath"] = 34230,
        ["Gossip"] = 1,
        ["ExtraLineText"] = "go West",
        ["UseGlider"] = 1,
        ["RaidIcon"] = 44919,
        ["UseGarrisonHS"] = 34230,
        ["ChromiePick"] = 9,
        ["Button"] = {
            ["33454-1"] = 106958,
        },
        ["spellButton"] = {
            [161384] = "34461-2",
        },
        ["Waypoint"] = 33815,
        ["Range"] = 17.15,
        ["SpecialETAHide"] = 1,
        ["ETA"] = 55,
        ["SpellTrigger"] = 342113,
        ["Dontskipvid"] = 1,
        ["TrigText"] = "1/2",
        ["PickedLoa"] = 2,
        ["BreadCrum"] = 99999
        ["Coord"] = {
            ["y"] = 5540.3,
            ["x"] = 5013.1,
        },
{ Qpart = { [57977] = { 2 } },GossipOptionIDs = { 52974, 52975, 52976, 52977 }, Fillers = { [57264] = { 1 } },Range = 0.61,Coord = { y = -4236.3, x = -5284.7 } },}, -- [1]
```

[[Back to top]](#top)
