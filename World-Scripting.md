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
```
INDEX GenerateSyncSafeInt()
FLOAT GenerateSyncSafeFloat()
```

### Events
```
void SendEEventToEntity(EntityID, INDEX, EntityID)
```