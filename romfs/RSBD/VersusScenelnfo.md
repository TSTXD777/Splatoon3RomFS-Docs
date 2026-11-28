This byml file contains the complete list of Versus Stages available in game. 
# Default Property Table

| Name                   | Type    | Data Options                                           | Additional notes                                                |
| ---------------------- | ------- | ------------------------------------------------------ | --------------------------------------------------------------- |
| `DisplayOrder`         | Int32   | Positive Integer.                                      |                                                                 |
| `Id`                   | Int32   | Positive Integer.                                      |                                                                 |
| `IsDisplayInStageList` | Boolean | `[True, False]`                                        |                                                                 |
| `Season`               | Int32   | Check the info below.                                  | Uses [[Season#**Global Data Options **\|Global Season Options]] |
| `TclSceneName`         | String  | The String Identifier of the Tricolor Stage Variation. | Optional field, otherwise empty/null                            |
| `__RowId`              | String  | The String Identifier of the Stage.                    |                                                                 |
# Available Properties
## DisplayOrder
Order in which the Stage will be displayed at the Stage Selection Screen.

**Data Options:**
- From Integer `1` onwards.
## Id
Number Id by which the game internally identifies the stage. 

**Data Options:**
- From Integer `1` onwards.
## IsDisplayInStageList
This Flag configures whether the stage is available in the Stage Selection Screen.

**Data Options:**
- `True`: Will show up in the Stage Selection Screen. 
- `False`: Will remain hidden from said screen.
## Season
Season in which the stage was added into the game.

**Data Options:** 
- [[Season#**Global Data Options **|See Global Season Options]]
## TclSceneName
The Stage Identifier to be used as a Tricolor Variation when loading the stage, instead of loading the default Model file. May be empty to load the default Model file from `__RowId`

**Data Examples:**
- null
- `Vss_Temple00`
- `Vss_Scrap00`
## `__RowId`
The Stage Identifier and Model file to be used at all versus game modes. 

**Data Examples:**
- `Vss_Temple01`
- `Vss_Scrap01`
- `Vss_Nagasaki03`