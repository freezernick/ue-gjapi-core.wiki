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


## Classes

### UGameJolt

#### Initialize

**Modifiers:** static

Sets required information for all API requests

##### Inputs

@todo: inputs

##### Outputs

*None*

#### GetUsername

Returns the username of the currently authentificated user.

*Modifiers:* static

##### Inputs

*None*

##### Outputs

@todo: outputs


#### GetPrivateKey

Returns the private key.

**Modifiers:** static

##### Inputs

*None*

##### Outputs

@todo: outputs

#### GetGameID

Returns the GameID.

**Modifiers:** static

##### Inputs

*None*

##### Outputs

@todo: outputs

#### IsLoggedIn

Returns whether a user is currently authentificated or not.

**Modifiers:** static

##### Inputs

*None*

##### Outputs

@todo: outputs

#### Logout

*This node does not actually interact with the API and is only used to remove any data associated to an authentificated user from the UGameJolt Plugin Singleton.*

##### Inputs

*None*

#####

*None*

## Enums

### EGJAchievedTrophies

A filter used to fetch trophies.

|Value|DisplayName|
|-----|-----------|
|all|All Trophies|
|achieved|User Achieved Trophies|
|unachieved|Unachieved Trophies|

### EGJSessionStatus

Represents the state of a session.

|Value|DisplayName|
|-----|-----------|
|active|Active|
|idle|Idle|

### EGJDataStore

Represents the scope of a data-store action.

|Value|DisplayName|
|-----|-----------|
|global|Global|
|user|User|

### EGJDataOperation

Represents possible operations to perform with stored data

|Value|DisplayName|
|-----|-----------|
|add|Add|
|substract|Substract|
|multiply|Multiply|
|divide|Divide|
|append|Append|
|prepend|Prepend|

### EGJScoreFilter

A filter used to fetch high-scores.

|Value|DisplayName|
|-----|-----------|
|all|All Scores|
|guest|Scores of a guest|
|user|Scores of the current user|

### EGJUserType

Represents the type of a user.

|Value / DisplayName|
|-----|
|User|
|Developer|
|Moderator|
|Administrator|

### EGJTrophyDifficulty

Represents the difficulty of a trophy.

|Value / DisplayName|
|-----|
|Bronze|
|Silver|
|Gold|
|Platinum|

### EGJErrors

All errors that could occur at runtime.

*You don't have to check every case (or any) for every node. Each node can only ever return a subset of these cases. Check the corresponing API-Reference.*

|Value|DisplayName|
|-----|-----------|
|None| / |
|UnknownError|An unknown error on the plugin's side has occured.|
|UnknownError_Server|An unknown error on GameJolt's side has occured.|
|GameIDUnset| / |
|GameIDInvalid| / |
|PrivateKeyUnset| / |
|ParametersInvalidOrUnset| / |
|ResponseInvalid|/|
|RequestFailed|/|
|CredentialsInvalid|/|
|RestrictedKey|/|
|KeyNotFound|/|
|OperationFailed|/|
|SignatureInvalid|/|
|InvalidTrophyID|/|
|TrophyNotAchieved|/|
|TrophyAlreadyAchieved|/|
|GuestsNotAllowed|/|
|NoSession|/|
|CredentialsNotFound|/|


##### Remarks

**All** nodes *can* return the following cases:

- None (Success)
- UnknownError
- UnknownError_Server
- GameIDUnset
- GameIDInvalid
- PrivateKeyUnset
- ResponseInvalid
- RequestFailed
- SignatureInvalid

Additionally each node *can* return *some* other cases. 
