This byml file contains the complete list of Salmon Run Stages available in game. 
# Default Property Table

| Name           | Type    | Data Options                        | Additional notes                                                |
| -------------- | ------- | ----------------------------------- | --------------------------------------------------------------- |
| `DisplayOrder` | Int32   | Integer.                            |                                                                 |
| `Id`           | Int32   | Integer Id of.                      |                                                                 |
| `IsBigRun`     | Boolean | `[True, False]`                     |                                                                 |
| `Season`       | Int32   | Check the info below.               | Uses [[Season#**Global Data Options **\|Global Season Options]] |
| `__RowId`      | String  | The String Identifier of the Stage. |                                                                 |
# Available Properties
## DisplayOrder
Order in which the Stage will be displayed at the S.R. Stage Selection Screen.

**Data Options:**
- `-1`: Wont be displayed in the S.R. Stage Selection Screen.
- >=`0`: Will be displayed in the order of the Integer Selected.
## Id
Number Id by which the game internally identifies the stage. 
Some values start from 1 while others start from 100 onwards.

**Data Examples:**
- `6`
- `102`
## IsBigRun
This Flag configures whether the stage is exclusively a Big Run Stage

**Data Options:**
- `True`: Will be detected as a Big Run Stage. 
- `False`: Won't be detected as prior.
## Season
Season in which the stage was added into the game.

**Data Options:** 
- [[Season#**Global Data Options **|See Global Season Options]]
## `__RowId`
The Stage Identifier and Model file to be used at all versus game modes. 

**Data Examples:**
- `Cop_Shakeship`
- `Cop_Upland`