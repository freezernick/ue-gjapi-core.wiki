# API Reference

- [API Reference](#api-reference)
  * [Async Actions](#async-actions)
    + [Data Store](#datastore)
    + [Misc](#misc)
    + [Scores](#scores)
    + [Sessions](#sessions)
    + [Trophies](#trophies)
    + [Users](#users)
      + [Auto Login](#autologin)
      + [Fetch Users](#fetchusers)
      + [Login](#login)
  * [Classes](#classes)
    + [UGameJolt](#ugamejolt)
  * [Enums](#enums)
    + [EGJAchievedTrophies](#egjachievedtrophies)
    + [EGJSessionStatus](#egjsessionstatus)
    + [EGJDataStore](#egjdatastore)
    + [EGJDataOperation](#egjdataoperation)
    + [EGJScoreFilter](#egjscorefilter)
    + [EGJTrophyDifficulty](#egjtrophydifficulty)
    + [EGJUserType](#egjusertype)
    + [EGJErrors](#egjerrors)
  * [Structs](#structs)
    + [FUserInfo](#fuserinfo)
    + [FTrophyInfo](#ftrophyinfo)
    + [FScoreInfo](#fscoreinfo)
    + [FScoreTableInfo](#fscoretableinfo)
    + [FServerTime](#fservertime)


## Async Actions

### Users

#### Auto-Login

Looks for a .gj-credentials created by the GameJolt Client in order to login the user automatically.

![](images/api/autologin.jpg)

##### Inputs

*None*

##### Outputs

|Name|Type|Description|
|----|----|-----|
|Error|[EGJErrors](#egjerrors)|Can return:
- [Default Cases](#remarks)
- CredentialsInvalid

#### Fetch Users

@todo: description

![](images/api/fetchusers.jpg)

##### Inputs

@todo: inputs

##### Outputs

@todo: outputs

#### Login

Tries to authentificate a user with the specified credentials.

![](images/api/login.jpg)

##### Inputs

*None*

##### Outputs

|Name|Type|Description|
|----|----|-----|
|Error|[EGJErrors](#egjerrors)|Can return:
- [Default Cases](#remarks)
- CredentialsInvalid
