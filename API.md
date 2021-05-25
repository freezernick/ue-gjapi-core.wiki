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

## Structs

### FUserInfo

Contains all available information about a user.

|Type|Name|Description|
|-----|-----|------|
|int32|UserID|The ID of the user.|
|EGJUserType|UserType|The type of user. Can be 'User', 'Developer', 'Moderator', or 'Administrator'.|
|FString|UserName|The user's username.|
|FString|AvatarURL|The URL of the user's avatar.|
|FString|SignedUp|How long ago the user signed up.|
|FString|LastLoggedIn|How long ago the user was last logged in. Will be Online Now if the user is currently online.|
|FString|Status|Active if the user is still a member of the site. Banned if they've been banned.|
|FString|DisplayName|The user's display name.|
|FString|Website|The user's website (or empty string if not specified).|
|FString|Description|The user's profile markdown description.|

### FTrophyInfo

Contains all information about a trophy.

|Type|Name|Description|
|-----|-----|------|
|int32|ID|The ID of the trophy.|
|FString|Name|The title of the trophy on the site.|
|FString|Description|The trophy description text.|
|FString|Difficulty|Bronze, Silver, Gold, or Platinum.|
|FString|ImageURL|The URL of the trophy's thumbnail image.|
|bool|bAchieved|Whether the current user has achieved the trophy.|
|FString|Timestamp|Date/time when the trophy was achieved by the user.|

### FScoreInfo

Contains all information about an entry in a scoreboard.

|Type|Name|Description|
|-----|-----|------|
|FString|ScoreString|The score srting.|
|int32|ScoreSort|The score's numerical sort value.|
|FString|ExtraData|Any extra data associated with the score.|
|FString|UserName|If this is a user score, this is the display name for the user.|
|int32|UserID|If this is a user score, this is the user's ID.|
|FString|Guest|If this is a guest score, this is the guest's submitted name.|
|FString|Stored|When the score was logged by the user / guest.|
|int32|ScoredTimestamp|The unix timestamp of when the score was logged.|

### FScoreTableInfo

Contains all information about a scoreboard.

|Type|Name|Description|
|-----|-----|------|
|int32|ID|The ID of the scoreboard table.|
|FString|Name|The developer-defined name of the scoreboard table.|
|FString|Description|The developer-defined description of the scoreboard table.|
|bool|Primary|Whether this is the default scoreboard table. Scores are submitted to the primary table by default.|

### FServerTime

Contains Server-Time information.

|Type|Name|Description|
|-----|-----|------|
|int32|UnixTimestamp|/|
|FString|Timezone|/|
|int32|Year|/|
|int32|Month|/|
|int32|Day|/|
|int32|Hour|/|
|int32|Minute|/|
|int32|Second|/|