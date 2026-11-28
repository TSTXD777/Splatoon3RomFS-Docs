This byml file contains the complete list of background music that play in game. 
# Default Property Table

| Name                   | Type                             | Data Options                           | Additional notes                                                  |
| ---------------------- | -------------------------------- | -------------------------------------- | ----------------------------------------------------------------- |
| `Artist`               | String                           | 3 Digit Artist ID [000-066]            |                                                                   |
| `AssetNames`\*         | System.String\[]                 | BGM Filename                           | Detected as an Array by Toolbox. May contain one or more entries. |
| `BgmHash`              | UInt32                           | Digit Only Hash                        |                                                                   |
| `Category`             | String                           | Check list below.                      |                                                                   |
| `JacketImage`          | String                           | Filepath to the Image Asset.           |                                                                   |
| `JukeboxAssetIndex`    | Int32                            | `0`                                    | Has a single time exception of `1`                                |
| `Order`                | Single                           | See examples below.                    |                                                                   |
| `UnlockConditionHash`  | UInt32                           | Digit Only Hash                        |                                                                   |
| `UnlockConditionParam` | String                           | Version Number                         | Probably the game version?                                        |
| `__RowId`              | String                           | The String Identifier of the BGM/Song. |                                                                   |
| `JukeboxTrackMask`\*   | {System.Boolean, System.Boolean} | `[{Boolean}, {Boolean}]`               | Detected as an Array by Toolbox.                                  |
\* Inside the Arrays, "Name" and "Data" column contain the exact same data.
# Available Properties
## Artist
TODO Insert Description for Artist

**Data Options:**
- `Default`
## BgmHash
TODO Insert Description for BgmHash

**Data Options:**
- `Default`
## Category
Category in the Lobby Jukebox under which it will be shown.

**Data Options:**
- `Versus`
- `Mission`
- `Coop` 
- `Plaza`
- `SideOrder`
- `Other`
## JacketImage
TODO Insert Description for JacketImage

**Data Options:**
- `Default`
## JukeboxAssetIndex
TODO Insert Description for JukeboxAssetIndex

**Data Options:**
- `0`
## Order
Number by which the song is ordered in the Jukebox.
Order number can be any decimal up to 3 decimal points.

**Data Examples:**
- `0`
- `14`
- `102.02`
- `73.1`
- `14.001`
## UnlockConditionHash
TODO Insert Description for UnlockConditionHash

**Data Options:**
- `Default`
## UnlockConditionParam
TODO Insert Description for UnlockConditionParam

**Data Examples:**
- null
- `9.0.0`
## `__RowId`
The entry or row Identifier. It usually contains a String with text related to the Asset it refers to. 

**Data Examples:**
- `Blitz_ABXY_01`
- `Coop_Menu_BigRun`
- `Mission_Stage_Alterna_03`
