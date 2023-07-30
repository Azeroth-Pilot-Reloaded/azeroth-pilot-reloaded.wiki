For each step type, these are the sub-"units" needed:

**PickUp/PickUpDB**
* TT (coordinates)
* PickUpDB (optional) - used when there are multiple questIDs for the same quest (different faction/classes/etc). 

Sample:
```
     {	-- Step XXX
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
     {	-- Step XXX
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
**Qpart/QpartDB**
* TT (coordinates) = where the arrow points to, 
* Trigger (coordinates) = spot where the arrow will disappear and 
* Range = the range from Trigger that the arrow will disappear
* QpartDB (optional) - used when there are multiple questIDs for the same quest (different faction/classes/etc). 

Sample:
```
     {	-- Step XXX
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
     {	-- Step XXX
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
**QpartPart**
* TT (coordinates) = where the arrow points to, 
* Trigger (coordinates) = spot where the arrow will disappear and 
* Range = the range from Trigger that the arrow will disappear
* TrigText - Trigger Text: indicates the part of the Qpart being completed. E.g., use 1/3, 2/3, 3/3 as the argument. 

Sample:
```
	{
	 -- [Step 377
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
**CRange**
* TT = where the arrow will point to,
* Trigger = spot where the arrow will disappear and
* Range = the range from Trigger that the arrow will disappear
* NOTE: Trigger + Range = where the CRange step will _complete_ and move to next step

Sample:
```
     {	-- Step XXX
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

**Done/DoneDB**
* TT (coordinates)
* DoneDB (optional) - used when there are multiple questIDs for the same quest (different faction/classes/etc). 

Sample:
```
     {	-- Step XXX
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
     {	-- Step XXX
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
**GetFP**
* TT (coordinates)
* Trigger (coordinates)
* Range

Sample:
```
     {	-- Step XXX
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
**SetHS**
* TT (coordinates)
* HSZone (zoneID) (optional)

Sample:
```
     {	-- Step XXX
          ["SetHS"] = 99999,
          ["TT"] = {
               ["y"] = 9999.9,
               ["x"] = 9999.9,
          },
     },
```
**UseHS**
* TT (coordinates)

Sample:
```
     {	-- Step XXX
          ["UseHS"] = 99999,
          ["TT"] = {
               ["y"] = 9999.9,
               ["x"] = 9999.9,
          },
     },
```
**UseGarrisonHS**
* TT (coordinates)

Sample:
```
     {	-- Step XXX
          ["UseGarrisonHS"] = 99999,
          ["TT"] = {
               ["y"] = 9999.9,
               ["x"] = 9999.9,
          },
     },
```
**Treasure**
* TT (coordinates)
* Trigger (coordinates)
* Range

Sample:
```
     {	-- Step XXX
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
**UseFlightPath**
* TT (coordinates)
* Name (where to fly to)
* RaidIcon (NPCid of flight master) - optional
* Gossip = 1 (optional)

Sample:
```
     {	-- Step XXX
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
**Optionals:**
* ExtraLineText
* RaidIcon - puts a skull icon on npcID
* Fillers
* Button
* ButtonSpellId
* Gossip
* ExtraActionB
* UseGlider
* ETA (afk timer); units=seconds
* SpecialETAHide (hides timer to prevent QuestList from advancing, at least that is my guess; looks like is needed on current step and next step like a toggle on/off, though apparently not always?)
* PickupDB/QpartDB/DoneDB - these are used when there are multiple questIDs for the same quest (different faction/classes/etc). They accompany a Pickup/Qpart/Done in the same step.
* ChromiePick - custom function for picking timeline at CHromie, accompanies PickUp step
* BlockQuests - does this prevent a quest from being picked up? Accompanies PickUp step at start of WoD route
* LeaveQuest - abandons a quest in QuestLog
* SpellTrigger - ???
* Dontskipvid - prevents cutscene skipping on that step
* PickedLoa - BFA Horde specific - indicates steps to be completed depending on which Loa is selected. QuestIDs 47438 (Picking a Side)

Example Formatting:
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
		["TT"] = {
			["y"] = 5540.3,
			["x"] = 5013.1,
		},
	}, -- [1]
	```
