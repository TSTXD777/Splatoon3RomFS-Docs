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
The time at which the game loads the asset.

**Data Options:**
- `Before`
- `Default`
- `After`
- `Late`
## Category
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
TODO Insert Description for ClassName

**Data Options:**
- `SplActor`
- `SplNpcPlayerActor`
- `GameActor`
## Fmdb
TODO Extend Description for Fmdb
The filepath to the model to load.

**Data Options:**
- `.fmdb` filepath
## InstanceHeapSize
TODO Insert Description for InstanceHeapSize

**Data Options:**
- `Default`
## IsCalcNodePushBack
TODO Insert Description for IsCalcNodePushBack

**Data Options:**
- `True`
- `False`
## IsFarActor
TODO Insert Description for IsFarActor

**Data Options:**
- `True`
- `False`
## ModelAabbMax
TODO Insert Description for ModelAabbMax

**Data Options:**
- `Default`
## ModelAabbMin
TODO Insert Description for ModelAabbMin

**Data Options:**
- `Default`
## `__RowId`
TODO Insert Description for `__RowId`

**Data Options:**
- `Default`
# Optional/Conditional Properties
## Condition: `(Fmdb == null && anotherVar?)`
### IsNotTurnToActor 
This property only exists and it is set to true if `Fmdb` is empty and it doesn't return any Model.

**Data Options:**
- `True`
- `False`
## Condition: `(Category == "SkySphere")`
It is recommended not to change the default values.

### CalcRadius 
TODO Insert Description for CalcRadius

**Data Options:**
- `-1`
### CalcRadiusDistanceType 
TODO Insert Description for CalcRadiusDistanceType

**Data Options:**
- `EuclideanXZ`
### CreateRadiusOffset 
TODO Insert Description for CreateRadiusOffset

**Data Options:**
- `0`
### DeleteRadiusOffset 
TODO Insert Description for DeleteRadiusOffset

**Data Options:**
- `-1`
### DisplayRadius 
TODO Insert Description for DisplayRadius

**Data Options:**
- `1000`
### DisplayRadiusDistanceType 
TODO Insert Description for DisplayRadiusDistanceType

**Data Options:**
- `EuclideanXZ`
### LoadRadius 
TODO Insert Description for LoadRadius

**Data Options:**
- `-1`
### LoadRadiusDistanceType 
TODO Insert Description for LoadRadiusDistanceType

**Data Options:**
- `EuclideanXZ`
### UnloadRadiusOffset 
TODO Insert Description for UnloadRadiusOffset

**Data Options:**
- `100`
