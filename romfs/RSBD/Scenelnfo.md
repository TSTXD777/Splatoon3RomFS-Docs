Brief summary.
# Default Property Table

| Name                | Type             | Data Options                    | Additional notes                                                         |
| ------------------- | ---------------- | ------------------------------- | ------------------------------------------------------------------------ |
| `ClassName`         | String           | null                            | It is always empty, it doesn't contain data.                             |
| `Label`             | String           | Label for the Resource.         | Game files contain them in Japanese, could be for Localization purposes? |
| `PreloadResources`* | System.String\[] | Filepath to the Model Asset.    | Detected as an Array by Toolbox. May contain one or more entries.        |
| `SceneBridgeBgm`    | String           |                                 |                                                                          |
| `SceneSpecificBgm`  | String           |                                 |                                                                          |
| `SequenceName`      | String           |                                 |                                                                          |
| `__RowId`           | String           | The Name of the Row Identifier. | Usually associated with the Asset.                                       |
\* Inside the Arrays, "Name" and "Data" column contain the exact same data.
## Extra Properties Sets
> [!INFO]
> Extra Properties below should be added according to the needed setup.

| Name              | Type   | Data Options          | Additional notes |
| ----------------- | ------ | --------------------- | ---------------- |
| `StageIconBanner` | String | Stage Name Identifier |                  |
| `StageIconL`      | String | Stage Name Identifier |                  |
| `StageIconS`      | String | Stage Name Identifier |                  |
# Available Properties
## ClassName
TODO Insert Description for ClassName

**Data Options:**
- null
## Label
The name Label of the current Scene

**Data Examples:**
- `01_Msn ワールド オルタナ00 (大ワールド)`
- `03_Sdodr 中層 特化 古墳 エリア`
- `カジキ空港`
## PreloadResources
An array of filepaths to the model assets that need to be preloaded before the scene starts.
It can be a single value in the array or more.

**Data Examples:**
- `Model/Fld_BigRunUpland03.bfres`
- `{Model/FldBG_BigRunSection00.bfres, Model/Fld_BigRunSection00.bfres}`
## SceneBridgeBgm
BGM played while changing scenes.

**Data Examples:**
- null
- `BgmLobbySceneBridge`
- `BgmSdodrSceneBridge`
## SceneSpecificBgm
Specific BGM that plays linked to the current scene. This means that no different BGMs or Playlists may play here.

**Data Examples:**
- null
- `BGM_Mission_Stage_Alterna_01`
## SequenceName
The type of Sequence or Scene Category.

**Data Options:**
- `Boot`: Only one scene includes this, do not modify that entry.
- `DayChange`: Only one scene includes this, also do not modify that entry.
- `World`: The Alterna Hubs.
- `Mission`: Alterna Mission Stages.
- `StaffRoll`: Alterna Credits.
- `Versus`: Versus Stages.
- `Coop`: Salmon Run Stages.
- `LobbyVersus`: Versus Lobby.
- `LobbyCoop`: Salmon Run Lobby.
- `LobbyLocal`: The Shoal/Local/LAN Lobby.
- `ShootingRange`: Weapon Testing Shooting Range.
- `Shop`: Shops.
- `SdodrStage`: Side Order Stage.
- `SdodrStageNoElevator`: Side Order Boss Stage.
- `SdodrWorld`: Side Order Hubs.
- `SdodrStaffRoll`: Side Order Credits.
## `__RowId`
Row Id description. 

**Data Examples:**
- `Msn_A01_03`
- `Vss_Scrap01`
- `Sdodr_hills_chase`
# Optional/Conditional Properties
## Condition: `(SequenceName == ("Versus" || "Coop")`
### StageIconBanner 
The Stage's Icon to be displayed as the Stage's Banner.

**Data Examples:**
- `Cop_Shakerail`
- `Vss_Scrap`
### StageIconL 
The Stage's Icon to be displayed as the Stage's Large Icon.

**Data Examples:**
- `Cop_Shakerail`
- `Vss_Scrap`
### StageIconS 
The Stage's Icon to be displayed as the Stage's Small Icon. 

**Data Examples:**
- `Cop_Shakerail`
- `Vss_Scrap`