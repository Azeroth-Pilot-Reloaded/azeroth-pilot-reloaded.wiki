For each step type, these are the sub-"units" needed:

Qpart/QpartDB
* TT (coordinates) = where the arrow points to, 
* Trigger (coordinates) = spot where the arrow will disappear and 
* Range = the range from Trigger that the arrow will disappear

CRange
* TT = where the arrow will point to,
* Trigger = spot where the arrow will disappear and
* Range = the range from Trigger that the arrow will disappear
* NOTE: Trigger + Range = where the CRange step will _complete_ and move to next step

Pickup/PickupDB
* TT (coordinates)

Done/DoneDB
* TT (coordinates)

GetFP
* TT (coordinates)
* Trigger (coordinates)
* Range

SetHS
* TT (coordinates)
* HSZone (zoneID)

UseHS
* TT (coordinates)

UseGarrisonHS
* TT (coordinates)

Treasure
* TT (coordinates)
* Trigger (coordinates)
* Range

UseFlightPath
* TT (coordinates)
* Name (where to fly to)
* RaidIcon (NPCid of flight master) - optional
* Gossip = 1? Is this specific to the one step I was looking at? Or needed for all?

Optionals:
* ExtraLineText
* RaidIcon - puts a skull icon on npcID
* Fillers
* Button
* ButtonSpellId
* Gossip
* ExtraActionB
* UseGlider
* ETA (afk timer); units=seconds
* SpecialETAHide (hides timer to prevent QuestList from advancing, at least that is my guess; looks like is needed on current step and next step like a toggle on/off, though apparently not always? UGH THIS GUY - maybe he's just a lazy copy/paster and it's only needed on the ETA step)
* PickupDB/QpartDB/DoneDB - these are used when there are multiple questIDs for the same quest (different faction/classes/etc). They accompany a Pickup/Qpart/Done in the same step.

`AAP.QuestStepList["525-DesMephisto-FrostfireRidge-p1"] = {`
	`{`
		`["PickUp"] = {`
			`33815, -- [1]`
		`},`
		`["PickUp"] = {`
			`34592, -- [1]`
			`34375, -- [2]`
		`},`
		`["Done"] = {`
			`33868, -- [1]`
		`},`
		`["Done"] = {`
			`34592, -- [1]`
			`34375, -- [2]`
		`},`
		`["Qpart"] = {`
			`[34364] = {`
				`["1"] = "1",`
			`},`
		`},`
		`["Qpart"] = {`
			`[34592] = {`
				`["1"] = "1",`
			`},`
			`[34375] = {`
				`["1"] = "1",`
			`},`
		`},`
		`["Fillers"] = {`
			`[34822] = {`
				`["1"] = "1",`
			`},`
		`},`
		`["Fillers"] = {`
			`[33119] = {`
				`["1"] = "1",`
			`},`
			`[33898] = {`
				`["1"] = "1",`
			`},`
		`},`
		`["PickUp"] = {`
			`62000, `
		`},`
		`["PickUpDB"] = {`
			`62000,`
			`57879,`
			`57878,`
		`},`
		`["Qpart"] = {`
			`[62000] = {`
				`["1"] = "1",`
				`["2"] = "2",`
				`["3"] = "3",`
				`["4"] = "4",`
			`},`
		`},`
		`["QpartDB"] = {`
			`62000,`
			`57879,`
			`57878,`
		`},`
		`["Done"] = {`
			`62000, `
		`},`
		`["DoneDB"] = {`
			`62000,`
			`57879,`
			`57878,`
		`},`
		`["GetFP"] = 99999,`
		`["SetHS"] = 62707,`
		`["UseHS"] = 34230,`
		`["UseFlightPath"] = 34230,`
		`["ExtraActionB"] = 1,`
		`["Gossip"] = 1,`
		`["ExtraLineText"] = "go West",`
		`["UseGlider"] = 1,`
		`["RaidIcon"] = 44919,`
		`["UseGarrisonHS"] = 34230,`
		`["Button"] = {`
			`["33454-1"] = 106958,`
		`},`
		`["ButtonSpellId"] = {`
			`[161384] = "34461-2",`
		`},`
		`["Trigger"] = {`
			`["y"] = 5524.1,`
			`["x"] = 4967.8,`
		`},`
		`["CRange"] = 33815,`
		`["Range"] = 17.15,`
		`["SpecialETAHide"] = 1,`
		`["ETA"] = 55,`
		`["TT"] = {`
			`["y"] = 5540.3,`
			`["x"] = 5013.1,`
		`},`
`}, -- [1]`