TODO Separate this into its own sections

Ditto the other comments

# Vss_{stage}.pack.zs

rootfile
- Scene (subfolder)
	- VersusRcParent.engine__scene__SceneParam.bgyml
	- Vss_{stage}.engine__scene__SceneParam.bgyml
- Banc (subfolder)
	- Vss_{stage}.bcett.byml
- SceneComponent (subfolder)
	- VersusMapInfo (subfolder)
		- Vss_{stage}.spl__VersusMapInfo.bgyml
	- VersusCamera (subfolder)
		- Vss_{stage}.spl__VersusCameraParam.bgyml
	- SoundEnv (subfolder)
		- Vss_{stage}.game__SceneSoundEnvParam.bgyml
	- SceneBgm (subfolder)
		- Versus.spl__SceneBgmParam.bgyml
- Spectator (subfolder)
	- CameraInfo_Vss_{stage}.byml
- Gyml (subfolder) TODO this
	- Vss_{stage}.game__gfx__parameter__SceneBake.bgyml
	- Vss_{stage}.game__gfx__parameter__RenderingNight.bgyml
	- Vss_{stage}.game__gfx__parameter__FieldEnv.bgyml
	- Vss_{stage}.game__gfx__parameter__RenderingDay.bgyml
	- Vss_{stage}.game__CameraPoserFixedParam.bgyml
	- Vss_{stage}\_result.game__CameraPoserFixedParam.bgyml

## Scene
### VersusRcParent.engine__scene__SceneParam.bgyml

| Name       | Type          | Data Options                                                            | Additional notes    |
| ---------- | ------------- | ----------------------------------------------------------------------- | ------------------- |
| Category   | String        | `VersusTest`                                                            |                     |
| Components | Dictionary\[] |                                                                         |                     |
| SceneBgm   | String        | `Work/SceneComponent/SceneBgm/Versus.spl__SceneBgmParam.gyml`           | Child of Components |
| Sequence   | String        | `Work/SceneComponent/Sequence/Versus.game__SequenceComponentParam.gyml` |                     |
| StartupMap | String        | `Work/Banc/Scene/Empty.bcett.json`                                      |                     |
### Vss_{stage}.engine__scene__SceneParam.bgyml

| Name             | Type          | Data Options                                                               | Additional notes    |
| ---------------- | ------------- | -------------------------------------------------------------------------- | ------------------- |
| \$parent         | String        | `Work/Scene/VersusRcParent.engine__scene__SceneParam.gyml`                 |                     |
| Category         | String        | `VersusRc`                                                                 |                     |
| Components       | Dictionary\[] |                                                                            |                     |
| SceneBake        | String        | `Work/Gyml/Vss_{stage}.game__gfx__parameter__SceneBake.gyml`               | Child of Components |
| SceneGfxFieldEnv | String        | `Work/Gyml/Vss_{stage}.game__gfx__parameter__FieldEnv.gyml`                | ^                   |
| SceneSoundEnv    | String        | `Work/SceneComponent/SoundEnv/Vss_{stage}.game__SceneSoundEnvParam.gyml`   | ^                   |
| StartupMap       | String        | `Work/Banc/Scene/Vss_{stage}.bcett.json`                                   | ^                   |
| VersusCamera     | String        | `Work/SceneComponent/VersusCamera/Vss_{stage}.spl__VersusCameraParam.gyml` | ^                   |
| VersusMapInfo    | String        | `Work/SceneComponent/VersusMapInfo/Vss_{stage}.spl__VersusMapInfo.gyml`    | ^                   |
xml example:
```xml﻿<?xml version="1.0" encoding="utf-16"?>
<Root>
  <isBigEndian Value="False" />
  <BymlFormatVersion Value="7" />
  <SupportPaths Value="False" />
  <BymlRoot>
    <T193>
      <T160 N="$parent" V="Work/Scene/VersusRcParent.engine__scene__SceneParam.gyml" />
      <T160 N="Category" V="VersusRc" />
      <T193 N="Components">
        <T160 N="SceneBake" V="Work/Gyml/Vss_Wave03.game__gfx__parameter__SceneBake.gyml" />
        <T160 N="SceneGfxFieldEnv" V="Work/Gyml/Vss_Wave03.game__gfx__parameter__FieldEnv.gyml" />
        <T160 N="SceneSoundEnv" V="Work/SceneComponent/SoundEnv/Vss_Wave03.game__SceneSoundEnvParam.gyml" />
        <T160 N="StartupMap" V="Work/Banc/Scene/Vss_Wave03.bcett.json" />
        <T160 N="VersusCamera" V="Work/SceneComponent/VersusCamera/Vss_Wave03.spl__VersusCameraParam.gyml" />
        <T160 N="VersusMapInfo" V="Work/SceneComponent/VersusMapInfo/Vss_Wave03.spl__VersusMapInfo.gyml" />
      </T193>
    </T193>
  </BymlRoot>
</Root>
```
## Banc
### Vss_{stage}.bcett.byml

| Name       | Type          | Data Options                                | Additional notes |
| ---------- | ------------- | ------------------------------------------- | ---------------- |
| FilePath   | String        | `Work/Banc/Scene/Vss_{stage}.bcett.json`    |                  |
| Actors     | Dictionary\[] |                                             |                  |
| Bakeable   | Boolean       | Optional field `[True]`                     | Child of Actors  |
| Gyaml      | String        | Name of the actor                           | ^                |
| Hash       | UInt64        | Hash                                        | ^                |
| InstanceID | String        | an UUID?                                    | ^                |
| Layer      | String        | Gamemode Codes, Time Codes or `sound`       | ^                |
| Name       | String        | Same as Gyaml                               | ^                |
| SRTHash    | UInt32        | Hash                                        | ^                |
| Rails      | Dictionary\[] |                                             | Child of Rails   |
| Gyaml      | String        | Name of the actor                           | ^                |
| Hash       | UInt64        | Hash                                        | ^                |
| InstanceID | String        | an UUID?                                    | ^                |
| IsClosed   | Boolean       | End of rail or not.                         | ^                |
| Layer      | String        | Gamemode Codes`                             | ^                |
| Name       | String        | Same as Gyaml                               | ^                |
| Points     | Array\[]      | TODO later as it has its own inherited data | ^                |
#### Gamemode Codes
- `Cmn`: Common (all gamemodes)
- `Pnt`: TurfWar
- `Var`:
- `Vgl`:
- `Vlf`:
- `Vcl`:
- `Tcl`: Tricolor
#### Time Codes
- `Day`
- `Night`
## SceneComponent
### Vss_{stage}.spl__VersusMapInfo.bgyml
Seems to be partially duplicated data from 

| Name         | Type  | Data Options | Additional notes |
| ------------ | ----- | ------------ | ---------------- |
| DisplayOrder | Int32 |              |                  |
| Id           | Int32 |              |                  |
| Season       | Int32 | [[Season]]]  |                  |
### Vss_{stage}.spl__VersusCameraParam.bgyml

| Name                    | Type                     | Data Options                                                    | Additional notes    |
| ----------------------- | ------------------------ | --------------------------------------------------------------- | ------------------- |
| IsAutoPaintResultCamera | Boolean                  |                                                                 |                     |
| MiniMapCamera           | String                   | `Work/Gyml/Vss_{stage}.game__CameraPoserFixedParam.gyml`        |                     |
| PaintResultCamera       | String                   | `Work/Gyml/Vss_{stage}_result.game__CameraPoserFixedParam.gyml` | Child of Components |
| SpectatorCameraInfo     | String                   | `Work/Spectator/CameraInfo_Vss_{stage}.byml`                    |                     |
| StageViewCamera         | String                   | `Work/Model/Etc/DemoCamera/output/StartCam{id}_VS.camera.fsnb`  |                     |
| StageViewCameraOffset   | {Single, Single, Single} | {X, Y, Z}                                                       |                     |
### Vss_{stage}.game__SceneSoundEnvParam.bgyml

| Name                 | Type          | Data Options                                      | Additional notes    |
| -------------------- | ------------- | ------------------------------------------------- | ------------------- |
| BusRoutingPresetPath | String        | `Work/Sound/Bus/Root/VS_Cmn.root.bus.xml`         |                     |
| SLinkUser            | String        | `Work/SLink2/UserFile/Amb_Vss_{stage}.slink2.xml` |                     |
| EffectParamAssign    | Dictionary\[] |                                                   | Child of Components |
| FarFx_Reverb_VsCmn   | String        | `Room`                                            |                     |
### Versus.spl__SceneBgmParam.bgyml

TODO create table


Exact xml:
```xml
﻿<?xml version="1.0" encoding="utf-16"?>
<Root>
  <isBigEndian Value="False" />
  <BymlFormatVersion Value="7" />
  <SupportPaths Value="False" />
  <BymlRoot>
    <T193>
      <T193 N="MainController" />
      <T193 N="SceneBridgeController">
        <T160 N="ClassName" V="spl__BgmLobbySceneBridge" />
        <T160 N="SLinkUserName" V="BgmLobbySceneBridge" />
      </T193>
      <T192 N="SubControllers">
        <T193>
          <T160 N="ClassName" V="spl__BgmVersus" />
          <T160 N="SLinkUserName" V="BgmVersus" />
        </T193>
        <T193>
          <T160 N="ClassName" V="spl__BgmVersus" />
          <T160 N="SLinkUserName" V="BgmVersusFest" />
        </T193>
      </T192>
    </T193>
  </BymlRoot>
</Root>
```
## Spectator
### CameraInfo_Vss_{stage}.byml
TODO A whole Table setup I wont do rn 



TODO the rest