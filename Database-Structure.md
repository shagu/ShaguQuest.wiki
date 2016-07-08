# Structure of the data in the database files

## itemDB.lua

### itemData

```lua
itemData = {
    [itemIdInt] = { (pairs)
        { -- itemId.1: NPC drops
            {npcIdInt, dropChanceFloat}, -- 1-x (ipairs)
        },
        { -- itemId.2: Object drops
            {objectIdInt, dropChanceFloat}, -- 1-x
        },
        { -- itemId.3: Item drops
            {itemIdInt, dropChanceFloat}, -- 1-x
        },
        { -- itemId.4: Vendors
            {npcIdInt, maxCountInt, restockTimeSecondsInt}, -- 1-x
        },
        { -- itemId.5: Quest rewards
            questIdInt, -- 1-x
        },
        questNameString -- itemId.6
    },
}
```

### itemLockup

```lua
itemLookup = {
    [itemNameString] = itemIdInt,
}
```

## objectDB.lua

### objData

```lua
objData = {
    [objectIdInt] = {
        objectNameString, -- objId.1
        { -- objId.2: Starts quest
            questIdInt, -- 1-x
        },
        { -- objId.3: Ends quest
            questIdInt, -- 1-x
        },
        { -- objId.4: Spawn points
            [zoneIdInt] = {
                {xCoordinateFloat, yCoordinateFloat}, -- 1-x
            },
        },
        factionIdInt -- objId.5
    },
}
```

## questDB.lua

### qData

```lua
qData = {
    [questIdInt] = {
        questNameString, -- questId.1
        { -- questId.2: Starts
            { -- questId.2.1: Started by NPC
                npcIdInt, -- 1-x
            },
            { -- questId.2.2: Started by object
                objectIdInt, -- 1-x
            },
            { -- questId.2.3: Started by item
                itemIdInt, -- 1-x
            },
        },
        { -- questId.3: Ends
            { -- questId.3.1: Finished by NPC
                npcIdInt, -- 1-x
            },
            { -- questId.3.2: Finished by object
                objectIdInt, -- 1-x
            },
        },
        requiredLevelInt, -- questId.4
        questLevelInt, -- questId.5
        factionString, -- questId.6
        { -- requiredClasses -- questId.7
            classId, -- 1-x
        },
        objectivesString, -- questId.8 -- nil for most quests (those not having other quests with the same name)
        { -- questId.9 -- area triggers
            { -- one area trigger -- 1-x
                objectiveTextString, -- questId.9.x.1
                { -- questId.9.x.2 -- map points
                    [zoneIdInt] = {
                        {xCoordinateFloat, yCoordinateFloat}, -- 1-x
                    },
                },
            },
        },
        { -- questId.10 -- required npc, object or item
            { -- questId.10.1 -- required npcs
                {npcIdInt, objectiveTextString}, -- 1-x
            },
            { -- questId.10.2 -- required objects
                {objectIdInt, objectiveTextString}, -- 1-x
            },
            { -- questId.10.3 -- required items
                {itemIdInt, objectiveTextString}, -- 1-x
            },
        },
        sourceItemId, -- questId.11 -- this is either the same as the item given on quest start or it points to an unmarked item
    },
}
```

### qLookup

```lua
qLookup = {
    [questNameString] = {
        [questIdInt] = objectivesString,
    },
}
```

## spawnDB.lua

### npcData

```lua
npcData = {
    [npcIdInt] = {
        npcNameString, -- npcId.1
        minLevelHealthInt, -- npcId.2
        maxLevelHealthInt, -- npcId.3
        minLevelInt, -- npcId.4
        maxLevelInt, -- npcId.5
        rankInt, -- npcId.6
        { -- npcId.7: NPC spawn points
            [zoneIdInt] = {
                {xCoordinateFloat, yCoordinateFloat}, -- 1-x
            },
        },
        { -- npcId.8: NPC way points
            [zoneIdInt] = {
                {xCoordinateFloat, yCoordinateFloat}, -- 1-x
            },
        },
        bestZoneIdInt, -- npcId.9
        { -- npcId.10: Starts quest
            questIdInt, -- 1-x
        },
        { -- npcId.11: Ends quest
            questIdInt, -- 1-x
        },
    },
}
```

## zoneDB.lua

### zoneData

```lua
zoneData = {
    [zoneIdInt] = zoneNameString,
}
```

### instanceData

```lua
instanceData = {
    [zoneIdInt] = { -- zoneId of the instance
        {zoneIdInt, xCoordinate, yCoordinate}, -- zoneId of the zone the note is being shown in -- 1-x
    },
}
```