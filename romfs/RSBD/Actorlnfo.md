This byml file contains the complete list of assets/actors that are loaded in game. 

# Default Property Table

| Name                 | Type                     | Data Options                     | Additional notes                   |
| -------------------- | ------------------------ | -------------------------------- | ---------------------------------- |
| `CalcPriority`       | String                   | `[Before, Default, After, Late]` |                                    |
| `Category`           | String                   | Check extensive list below.      |                                    |
| `ClassName`          | String                   | `[SplActor, SplNpcPlayerActor]`  |                                    |
| `Fmdb`               | String                   | Filepath to the Model Asset.     |                                    |
| `InstanceHeapSize`   | Int32                    | MemorySize.                      | Could it be in Bytes?              |
| `IsCalcNodePushBack` | Boolean                  | `[True, False]`                  |                                    |
| `IsFarActor`         | Boolean                  | `[True, False]`                  |                                    |
| `ModelAabbMax`       | {Single, Single, Single} | {X, Y, Z}                        |                                    |
| `ModelAabbMin`       | {Single, Single, Single} | {X, Y, Z}                        |                                    |
| `__RowId`            | String                   | The Name of the Row Identifier.  | Usually associated with the Asset. |
## Extra Properties Sets
> [!INFO]
> Extra Properties below should be added according to the needed setup.

| Name               | Type    | Data Options    | Additional notes |
| ------------------ | ------- | --------------- | ---------------- |
| `IsNotTurnToActor` | Boolean | `[True, False]` |                  |

| Name                        | Type   | Data Options  | Additional notes |
| --------------------------- | ------ | ------------- | ---------------- |
| `CalcRadius`                | Single | `-1`          |                  |
| `CalcRadiusDistanceType`    | String | `EuclideanXZ` |                  |
| `CreateRadiusOffset`        | Single | `0`           |                  |
| `DeleteRadiusOffset`        | Single | `-1`          |                  |
| `DisplayRadius`             | Single | `1000`        |                  |
| `DisplayRadiusDistanceType` | String | `EuclideanXZ` |                  |
| `LoadRadius`                | Single | `-1`          |                  |
| `LoadRadiusDistanceType`    | String | `EuclideanXZ` |                  |
| `UnloadRadiusOffset`        | Single | `100`         |                  |

# Available Properties
## CalcPriority
#Speculation
The time at which the game loads the asset.

**Data Options:**
- `Before`
- `Default`
- `After`
- `Late`
## Category
#Speculation
Asset Category.

**Data Options:**
- `Obj`
- `System`
- `Locator`
- `Npc`
- `Field`
- `GearBottom`
- `Bullet`
- `GearCloth`
- `CoopEnemy`
- `Item`
- `DesignerObj`
- `DemoObj`
- `SignageObj`
- `Enemy`
- `MissionEnemy`
- `SdodrEnemy`
- `Gear`
- `GearHair`
- `GearHead`
- `LockerObj`
- `Lift`
- `MapPart`
- `GearShoes`
- `SkySphere`
- `SubWeapon`
- `MainWeapon`
- `SpecialWeapon`
## ClassName
#todo
[Placeholder].

**Data Options:**
- `SplActor`
- `SplNpcPlayerActor`
- `GameActor`
## Fmdb
#todo
The filepath to the model to load.

**Data Options:**
- `.fmdb` filepath
## InstanceHeapSize
#todo
[Placeholder].

**Data Options:**
- `Default`
## IsCalcNodePushBack
#todo
[Placeholder].

**Data Options:**
- `True`
- `False`
## IsFarActor
#todo
[Placeholder].

**Data Options:**
- `True`
- `False`
## ModelAabbMax
#todo
[Placeholder].

**Data Options:**
- `Default`
## ModelAabbMin
#todo
[Placeholder].

**Data Options:**
- `Default`
## `__RowId`
#todo
[Placeholder].

**Data Options:**
- `Default`
# Optional/Conditional Properties
## Condition: `(Fmdb == null && anotherVar?)`
### IsNotTurnToActor 
#Speculation
This property only exists and it is set to true if `Fmdb` is empty and it doesn't return any Model.

**Data Options:**
- `True`
- `False`
## Condition: `(Category == "SkySphere")`
It is recommended not to change the default values.

### CalcRadius 
#todo
[Placeholder]

**Data Options:**
- `-1`
### CalcRadiusDistanceType 
#todo
[Placeholder]

**Data Options:**
- `EuclideanXZ`
### CreateRadiusOffset 
#todo
[Placeholder]

**Data Options:**
- `0`
### DeleteRadiusOffset 
#todo
[Placeholder]

**Data Options:**
- `-1`
### DisplayRadius 
#todo
[Placeholder]

**Data Options:**
- `1000`
### DisplayRadiusDistanceType 
#todo
[Placeholder]

**Data Options:**
- `EuclideanXZ`
### LoadRadius 
#todo
[Placeholder]

**Data Options:**
- `-1`
### LoadRadiusDistanceType 
#todo
[Placeholder]

**Data Options:**
- `EuclideanXZ`
### UnloadRadiusOffset 
#todo
[Placeholder]

**Data Options:**
- `100`
