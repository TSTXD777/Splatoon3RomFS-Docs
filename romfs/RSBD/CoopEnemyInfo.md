Brief summary.
# Default Property Table

| Name                 | Type    | Data Options                               | Additional notes |
| -------------------- | ------- | ------------------------------------------ | ---------------- |
| `ActorMax`           | Int32   | Between 1 and 32                           |                  |
| `CalcAppearPriority` | Int32   | `[0, 1, 2]`                                |                  |
| `Category`           | String  | Check list below                           |                  |
| `GraphIdx`           | Int32   | `0`                                        |                  |
| `HitIkuraNum`        | Int32   | Positive Integer                           |                  |
| `IsTest`             | Boolean | `False`                                    |                  |
| `KillIkuraNum`       | Int32   | Positive Integer max of 20                 |                  |
| `Type`               | String  | The Salmonids [[Salmonids\|Internal Name]] |                  |
# Available Properties
## ActorMax
Maximum amount of salmonids of this type that can be at stage at once.

**Data Options:**
- Usually a full integer number between `1` and `32`
## CalcAppearPriority
Salmonid Spawn Priority.
TODO Decipher the correct priority order.
**Data Options:**
- `0`
- `1`
- `2`
## Category
Maximum amount of salmonids of this type that can be at stage at once.

**Data Options:**
- `Zako`
- `Rare`
- `Boss`
- `EventRare`
- `Other`
## GraphIdx
TODO Decipher GraphIdx's purpose (probably has to do with the Navigation Paths.

**Data Options:**
- `0`
## HitIkuraNum
The Salmonid's Health Points.

**Data Examples:**
- `3`
- `60`
- `800`
## IsTest
Some debug leftovers?
TODO get an appropiate IsTest description.

**Data Options:**
- `False`
## KillIkuraNum
How much damage does the salmonid inflict the player.

**Data Examples:**
- `3`
- `10`
- `20`: This being insta death.
## Type
The salmonid type's internal name.
Check [[Salmonids]] for a full list. 

**Data Examples:**
- `SakelienStandard`
- `SakeArtillery`
- `SakeRope`