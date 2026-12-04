These vary according to the type of object.


TODO Separate this into its own sections

For the sake of hurrying like uploading homework at 11:59pm

# Fld_{stage}.pack.zs

rootfile
- Component (subfolder)
	- ModelInfo (subfolder)
		- Fld_{stage}.engine__component__ModelInfo.bgyml
	- Physics (subfolder)
		- Fld_{stage}.engine__component__PhysicsParam.bgyml
	- MiniMapModel (subfolder)
		- Fld_{stage}.spl__MiniMapModelParam.bgyml
	- ELink (subfolder)
		- Fld_{stage}.engine__component__ELinkParam.bgyml
	- Canola (subfolder)
		- Default.spl__CanolaParam.bgyml
- Phive (subfolder)
	- ShapeParam (subfolder)
		- Fld_{stage}.phive__ShapeParam.bgyml
	- Shape (subfolder)
		- Dcc (subfolder)
			- Fld_{stage}.Nin_NX_NVN.bphsh
	- ControllerSetParam (subfolder)
		- Fld_{stage}.phive__ControllerSetParam.bgyml
- Actor (subfolder)
	- Fld_{stage}.engine__actor__ActorParam.bgyml
## Component
### Fld_{stage}.engine__component__ModelInfo.bgyml

| Name      | Type          | Data Options              | Additional notes |
| --------- | ------------- | ------------------------- | ---------------- |
| Fmdb      | String        | full filepath to the fmdb |                  |
| Submodels | Dictionary\[] | TODO this can vary        |                  |
Example:
- Work/Model/Field/VSGame/Fld_Cross00/output/Fld_Cross00.fmdb

### Fld_{stage}.engine__component__PhysicsParam.bgyml

| Name              | Type   | Data Options                                                               | Additional notes          |
| ----------------- | ------ | -------------------------------------------------------------------------- | ------------------------- |
| \$parent          | String | `Work/Component/Physics/FieldParent.engine__component__PhysicsParam.gyml`  |                           |
| ControllerSetPath | String | `Work/Phive/ControllerSetParam/Fld_{stage}.phive__ControllerSetParam.gyml` | Probably the camera path? |
### Fld_{stage}.spl__MiniMapModelParam.bgyml

Seems to be empty
### Fld_{stage}.engine__component__ELinkParam.bgyml

| Name     | Type   | Data Options  | Additional notes |
| -------- | ------ | ------------- | ---------------- |
| UserName | String | `Fld_{stage}` |                  |
### Default.spl__CanolaParam.bgyml

| Name   | Type    | Data Options    | Additional notes |
| ------ | ------- | --------------- | ---------------- |
| IsFest | Boolean | `[True, False]` |                  |
## Phive

### Fld_{stage}.phive__ShapeParam.bgyml

Inside Fld_{stage}.phive__ShapeParam.bgyml:

| Name         | Type                     | Data Options                            | Additional notes  |
| ------------ | ------------------------ | --------------------------------------- | ----------------- |
| AutoCalc     | Dictionary\[]            |                                         |                   |
| Volume       | Single                   | `0`                                     | Inside AutoCalc   |
| Axis         | {Single, Single, Single} | {X, Y, Z}                               | child of AutoCalc |
| Center       | {Single, Single, Single} | {X, Y, Z}                               | ^                 |
| Max          | {Single, Single, Single} | {X, Y, Z}                               | ^                 |
| Min          | {Single, Single, Single} | {X, Y, Z}                               | ^                 |
| Tensor       | {Single, Single, Single} | {X, Y, Z}                               | ^                 |
| PhshMesh     | Dictionary\[]            |                                         |                   |
| PhshMeshPath | String                   | `Work/Phive/Shape/Dcc/Fld_{stage}.phsh` | child of PhshMesh |
xml example:
```xml
﻿<?xml version="1.0" encoding="utf-16"?>
<Root>
  <isBigEndian Value="False" />
  <BymlFormatVersion Value="7" />
  <SupportPaths Value="False" />
  <BymlRoot>
    <T193>
      <T193 N="AutoCalc">
        <T193 N="Axis">
          <T210 N="X" V="0" />
          <T210 N="Y" V="0" />
          <T210 N="Z" V="0" />
        </T193>
        <T193 N="Center">
          <T210 N="X" V="0" />
          <T210 N="Y" V="0" />
          <T210 N="Z" V="0" />
        </T193>
        <T193 N="Max">
          <T210 N="X" V="111.2871" />
          <T210 N="Y" V="49.25" />
          <T210 N="Z" V="58.5" />
        </T193>
        <T193 N="Min">
          <T210 N="X" V="-111.2871" />
          <T210 N="Y" V="-18.19531" />
          <T210 N="Z" V="-60" />
        </T193>
        <T193 N="Tensor">
          <T210 N="X" V="0" />
          <T210 N="Y" V="0" />
          <T210 N="Z" V="0" />
        </T193>
        <T210 N="Volume" V="0" />
      </T193>
      <T192 N="PhshMesh">
        <T193>
          <T160 N="PhshMeshPath" V="Work/Phive/Shape/Dcc/Fld_Cross00.phsh" />
        </T193>
      </T192>
    </T193>
  </BymlRoot>
</Root>
```

### Fld_{stage}.Nin_NX_NVN.bphsh
Binary file, probably the collision mesh with extra data?
### Fld_{stage}.phive__ControllerSetParam.bgyml

| Name                    | Type          | Data Options                                                               | Additional notes          |
| ----------------------- | ------------- | -------------------------------------------------------------------------- | ------------------------- |
| \$parent                | String        | `Work/Phive/ControllerSetParam/FieldParent.phive__ControllerSetParam.gyml` |                           |
| PathCharacterController | String        | empty                                                                      | Probably the camera path? |
| ShapeNamePathAry        | Dictionary\[] | empty                                                                      |                           |
| FilePath                | String        | `Work/Phive/ShapeParam/Fld_{stage}.phive__ShapeParam.gyml`                 | Child of ShapeNamePathAry |
| Name                    | String        | `Main`                                                                     | ^                         |

xml example:
```xml
﻿<?xml version="1.0" encoding="utf-16"?>
<Root>
  <isBigEndian Value="False" />
  <BymlFormatVersion Value="7" />
  <SupportPaths Value="False" />
  <BymlRoot>
    <T193>
      <T160 N="$parent" V="Work/Phive/ControllerSetParam/FieldParent.phive__ControllerSetParam.gyml" />
      <T160 N="PathCharacterController" V="" />
      <T192 N="ShapeNamePathAry">
        <T193>
          <T160 N="FilePath" V="Work/Phive/ShapeParam/Fld_Cross00.phive__ShapeParam.gyml" />
          <T160 N="Name" V="Main" />
        </T193>
      </T192>
    </T193>
  </BymlRoot>
</Root>
```
## Actor
### Fld_{stage}.engine__actor__ActorParam.bgyml
This data seems to be duplicated intentionally. Maybe it is a "glue"? 

| Name         | Type          | Data Options                                                              | Additional notes    |
| ------------ | ------------- | ------------------------------------------------------------------------- | ------------------- |
| \$parent     | String        | `Work/Actor/FieldParent.engine__actor__ActorParam.gyml`                   |                     |
| Components   | Dictionary\[] |                                                                           |                     |
| Canola       | String        | `Work/Component/Canola/Default.spl__CanolaParam.gyml`                     | Child of Components |
| ELinkRef     | String        | `Work/Component/ELink/Fld_{stage}.engine__component__ELinkParam.gyml`     | ^                   |
| MiniMapModel | String        | `Work/Component/MiniMapModel/Fld_{stage}.spl__MiniMapModelParam.gyml`     | ^                   |
| ModelInfoRef | String        | `Work/Component/ModelInfo/Fld_{stage}.engine__component__ModelInfo.gyml`  | ^                   |
| PhysicsRef   | String        | `Work/Component/Physics/Fld_{stage}.engine__component__PhysicsParam.gyml` | ^                   |
