**World Scripting** - is one of key features. It gives you way to write some hard logic into one file and use it instead placing and setting up of thousands of triggers.

__Engine uses Lua scripting language.__

Every script have 6 global variables i.e. 5 slots and **_penCausedID**

Every slot contains ID of entity suitable to **Slot N** in the **Script Holder** entity.
```
_slot1
_slot2
_slot3
_slot4
_slot5
```

**_penCausedID** contains ID of trigger chain initiator - **penCaused**.

Scripting API divided into two libraries:
 - **Entities** - contains set of functions for getting data. Any of these functions can't affect data inside of entity.
 - **EntitiesEd** - contains set of functions for editing data stored inside of entities. 

## Entities Library
### Common Entity Checks
Designed for entity type recognition.
```
BOOL IsEntityValid(EntityID)
BOOL IsLiveEntity(EntityID)
BOOL IsRationalEntity(EntityID)
BOOL IsMovableEntity(EntityID)
BOOL IsPlayerEntity(EntityID)

BOOL IsMarkerEntity(EntityID)
BOOL IsInteractionProvider(EntityID)
BOOL IsInteractionRelay(EntityID)

BOOL IsEntityAlive(EntityID)
BOOL IsEntityDead(EntityID)

BOOL IsEntityActive(EntityID)
```

### Exact Class Checks
```
BOOL IsEntityOfClass(EntityID, CTString)
BOOL IsEntityDerivedFromClass(EntityID, CTString)
```

### CEntity Utilities
```
EntityID GetEntityParent(EntityID)
INDEX GetEntityChildCount(EntityID)
CTString GetEntityName(EntityID)
CTString GetEntityClassName(EntityID)
```
### CLiveEntity Getters
```
FLOAT GetEntityArmor(EntityID)
FLOAT GetEntityHealth(EntityID)
FLOAT GetEntityShields(EntityID)
INDEX GetEntityLevel(EntityID)
INDEX GetEntityMoney(EntityID)
INDEX GetEntitySupplies(EntityID)
```

### Properties Getter
```
<Type> GetEntityPropByName(EntityID, ULONG)
```

### Getters for Position and Orientation
```
FLOAT GetEntityPosX(EntityID)
FLOAT GetEntityPosY(EntityID)
FLOAT GetEntityPosZ(EntityID)

FLOAT GetEntityRotH(EntityID)
FLOAT GetEntityRotP(EntityID)
FLOAT GetEntityRotB(EntityID)
```

### Distance Utils
```
FLOAT DistanceBetweenEntities(EntityID, EntityID)
FLOAT DistanceBetweenPoints(FLOAT, FLOAT, FLOAT, FLOAT, FLOAT, FLOAT)
```

### Players Utils
```
EntityID GetPlayerEntityByPLID(INDEX)
INDEX GetPlayerID(EntityID)
INDEX GetPlayersCount()
INDEX GetMaxPlayers()
```

## EntitiesEd Library
### CEntity Setters
```
void SetEntityParent(EntityID, EntityID)
```

### CLiveEntity Setters
```
void SetEntityHealth(EntityID, FLOAT)
void SetEntityArmor(EntityID, FLOAT)
void SetEntityShields(EntityID, FLOAT)
void SetEntityLevel(EntityID, INDEX)
void SetEntityMoney(EntityID, INDEX)
void SetEntitySupplies(EntityID, INDEX)
```
### Setter for Properties
```
void SetEntityPropByName(EntityID, CTString, <Type>)
```

### Setters for Position and Orientation
```
void SetEntityRotation(EntityID, FLOAT, FLOAT, FLOAT)
void TeleportEntityToPosition(EntityID, X, Y, Z)
void TeleportEntityToPlacement(EntityID, X, Y, Z, H, P, B)
void TeleportEntityToEntity(EntityID, EntityID)
```

### Random Value Generators
Actually even random value generation will change world state (random seed for next value).
It is the reason why these functions are in **EntitiesEd** library.
```
INDEX GenerateSyncSafeInt()
FLOAT GenerateSyncSafeFloat()
```

### Events Sending
First entity is a target. Second one is **penCaused** argument.
```
void SendEEventToEntity(EntityID, INDEX, EntityID)
```