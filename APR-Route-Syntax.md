* * *

# <a name="Table_of_Contents">Table of Contents</a>

* * *

1. [Primary Steps](#PrimarySteps)
   * [PickUp/PickUpDB](#pickup)
   * [Qpart/QpartDB](#qpart)
   * [QpartPart](#qpartpart)
   * [CRange](#crange)
   * [Done/DoneDB](#done)
   * [GetFP](#getfp)
   * [SetHS](#seths)
   * [UseHS](#usehs)
   * [UseGarrisonHS](#usegarrisonhs)
   * [Treasure](#treasure)
   * [UseFlightPath](#useflightpath)
   * [DropQuest](#dropquest)
2. [Optionals](#optionals)
   * [ExtraLineText](#extralinetext)
   * [RaidIcon](#raidicon)
   * [Fillers](#fillers)
   * [Button](#button)
   * [ButtonSpellId](#buttonspellid)
   * [Gossip](#gossip)
   * [ExtraActionB](#extraactionb)
   * [UseGlider](#useglider)
   * [ETA](#eta)
   * [SpecialETAHide](#specialetahide)
   * [PickupDB/QpartDB/DoneDB](#pickupdb)
   * [ChromiePick](#chromiepick)
   * [BlockQuests](#blockquests)
   * [LeaveQuest](#leavequest)
   * [SpellTrigger](#spelltrigger)
   * [Dontskipvid](#dontskipvid)
   * [PickedLoa](#pickedloa)
   * [BreadCrum](#breadcrum)
3. [Example Formatting](#exampleformatting)


* * *

## <a name="Primary Steps">Primary Steps</a>

* * *

For each step type, these are the sub-"units" needed:

### <a name="pickup">**PickUp/PickUpDB**</a>
A step used to pick up a quest.
* TT (coordinates)
* PickUpDB (optional) - used when there are multiple questIDs for the same quest (different faction/classes/etc). 

Sample:
```
    { -- Step XXX
        ["PickUp"] = {
            99999,
        },
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
    },
```
Sample with PickUpDB:
```
    { -- Step XXX
        ["PickUp"] = {
            99999,
        },
        ["PickUpDB"] = {
            99999,
            88888,
        },
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
    },
```

[[Back to top]](#top)

### <a name="qpart">**Qpart/QpartDB**</a>
* TT (coordinates) = where the arrow points to, 
* Trigger (coordinates) = spot where the arrow will disappear and 
* Range = the range from Trigger that the arrow will disappear
* QpartDB (optional) - used when there are multiple questIDs for the same quest (different faction/classes/etc). 

Sample:
```
    { -- Step XXX
        ["Qpart"] = {
            [99999] = {
                ["1"] = "1",
            },
        },
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Trigger"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Range"] = 99,
    },
```
Sample with QpartDB:
```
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
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Trigger"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Range"] = 99,
    },
```

[[Back to top]](#top)

### <a name="qpartpart">**QpartPart**</a>
* TT (coordinates) = where the arrow points to, 
* Trigger (coordinates) = spot where the arrow will disappear and 
* Range = the range from Trigger that the arrow will disappear
* TrigText - Trigger Text: indicates the part of the Qpart being completed. E.g., use 1/3, 2/3, 3/3 as the argument. 

Sample:
```
    { -- [Step XXX
        ["QpartPart"] = {
            [9999] = {
                ["1"] = "1",
            },
        },
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Trigger"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Range"] = 0.75,
        ["TrigText"] = "1/4",
    },
```

[[Back to top]](#top)

### <a name="crange">**CRange**</a>
* TT = where the arrow will point to,
* Trigger = spot where the arrow will disappear and
* Range = the range from Trigger that the arrow will disappear
* NOTE: Trigger + Range = where the CRange step will _complete_ and move to next step

Sample:
```
    { -- Step XXX
        ["CRange"] = 99999,
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Trigger"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Range"] = 99,
    },
```

[[Back to top]](#top)

### <a name="done">**Done/DoneDB**</a>
* TT (coordinates)
* DoneDB (optional) - used when there are multiple questIDs for the same quest (different faction/classes/etc). 

Sample:
```
    { -- Step XXX
        ["Done"] = {
            99999,
        },
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
    },
```
Sample with DoneDB:
```
    { -- Step XXX
        ["Done"] = {
            99999,
        },
        ["DoneDB"] = {
            99999,
            88888,
        },
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
    },
```

[[Back to top]](#top)

### <a name="getfp">**GetFP**</a>
* TT (coordinates)
* Trigger (coordinates)
* Range

Sample:
```
    { -- Step XXX
        ["GetFP"] = 99999,
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Trigger"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Range"] = 99,
    },
```

[[Back to top]](#top)

### <a name="seths">**SetHS**</a>
* TT (coordinates)
* HSZone (zoneID) (optional)

Sample:
```
    { -- Step XXX
        ["SetHS"] = 99999,
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
    },
```

[[Back to top]](#top)

### <a name="usehs">**UseHS**</a>
* TT (coordinates)

Sample:
```
    { -- Step XXX
        ["UseHS"] = 99999,
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
    },
```

[[Back to top]](#top)

### <a name="usegarrisonhs">**UseGarrisonHS**</a>
* TT (coordinates)

Sample:
```
    { -- Step XXX
        ["UseGarrisonHS"] = 99999,
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
    },
```

[[Back to top]](#top)

### <a name="treasure">**Treasure**</a>
* TT (coordinates)
* Trigger (coordinates)
* Range

Sample:
```
    { -- Step XXX
        ["Treasure"] = 99999,
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Trigger"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Range"] = 99,
    },
```

[[Back to top]](#top)

### <a name="useflightpath">**UseFlightPath**</a>
* TT (coordinates)
* Name (where to fly to)
* RaidIcon (NPCid of flight master) - optional
* Gossip = 1 (optional)

Sample:
```
    { -- Step XXX
        ["UseFlightPath"] = 99999,
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Trigger"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
        },
        ["Range"] = 99,
        ["Name"] = "Pinewood Post, Ohn'ahran Plains",
    },
```

[[Back to top]](#top)

### <a name="dropquest">**DropQuest**</a> ###
Used for a step where an NPC drops an item that starts a quest
* TT (coordinates)
* DroppableQuest (what mob drops the quest item)
    * Text (NPC Name)
    * Qid (quest ID of the quest given by the dropped item)
    * MobId (npcID of the mob that drops the item)

Sample:
```
    { -- Step XXX
        ["DropQuest"] = 99999,
        ["TT"] = {
            ["y"] = 9999.9,
            ["x"] = 9999.9,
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
### <a name="buttonspellid">ButtonSpellId</a>
### <a name="gossip">Gossip</a>
### <a name="extraactionb">ExtraActionB</a>
### <a name="useglider">UseGlider</a>
### <a name="eta">ETA</a>
- (afk timer); units=seconds
### <a name="specialetahide">SpecialETAHide</a> 
- hides timer to prevent QuestList from advancing (at least that is my guess-Pahonix); looks like is needed on current step and next step like a toggle on/off, though apparently not always?)
### <a name="pickupdb">PickupDB/QpartDB/DoneDB</a> 
- these are used when there are multiple questIDs for the same quest (different faction/classes/etc). They accompany a Pickup/Qpart/Done in the same step.
### <a name="chromiepick">ChromiePick</a> 
- custom function for picking timeline at Chromie, accompanies PickUp step
### <a name="blockquests">BlockQuests</a> 
- does this prevent a quest from being picked up? Accompanies PickUp step at start of WoD route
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

```
AAP.QuestStepList["525-DesMephisto-FrostfireRidge-p1"] = {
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
        ["ExtraActionB"] = 1,
        ["Gossip"] = 1,
        ["ExtraLineText"] = "go West",
        ["UseGlider"] = 1,
        ["RaidIcon"] = 44919,
        ["UseGarrisonHS"] = 34230,
        ["ChromiePick"] = 9,
        ["Button"] = {
            ["33454-1"] = 106958,
        },
        ["ButtonSpellId"] = {
            [161384] = "34461-2",
        },
        ["Trigger"] = {
            ["y"] = 5524.1,
            ["x"] = 4967.8,
        },
        ["CRange"] = 33815,
        ["Range"] = 17.15,
        ["SpecialETAHide"] = 1,
        ["ETA"] = 55,
        ["SpellTrigger"] = 342113,
        ["Dontskipvid"] = 1,
        ["TrigText"] = "1/2",
        ["PickedLoa"] = 2,
        ["BreadCrum"] = 99999
        ["TT"] = {
            ["y"] = 5540.3,
            ["x"] = 5013.1,
        },
    }, -- [1]
```

[[Back to top]](#top)