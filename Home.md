# Installation

You can   
#### a: Compile from Source

You can either clone the repository directly, as a [submdoule](https://git-scm.com/book/de/v2/Git-Tools-Submodule) if you are using git for your project or download the repository as a zip. To compile a plugin you have to put the files in a folder inside your project's plugin folder.

Load your projects and go to the plugin browser. You'll find the plugin in the "GameJolt"-Category. Enable it and restart the editor. At startup you should be asked to recompile the plugin.

#### b: Use Precompiled Binaries

If you have a Blueprint-only project or just doesn't want to compile the plugin yourself, you can find binaries for every build either on the [GameJolt Page](https://gamejolt.com/games/gjapi-bp/318270) or here on GitHub in the [Releases section](https://github.com/Free2Play-Entertainment/ue-gjapi-core/releases).

Extract the archive in a folder inside
 - a) your project's plugins folder 
 - b) your engine's plugins folder

Load your projects and go to the plugin browser. You'll find the plugin in the "GameJolt"-Category. Enable it and restart the editor. You are good to go.

# Usage

You can find a list of all enums, structs and functions defined by the plugin in the [API](https://github.com/Free2Play-Entertainment/ue-gjapi-core/wiki/API) section of the wiki.

## Initialization & Authentification

Before you call any other node of the plugin you want to call the "Initialize"-node. There you can set your game's ID and private key.
Optionally you can overwrite the API-version (default is v1_2) used and the address of the API (default is https://api.gamejolt.com/api/game/).   
![](https://user-images.githubusercontent.com/27819706/98440576-d35d8880-20f9-11eb-8601-1fd1330098db.png)

### Auto-Login

The GameJolt-Client places a file with the user's credentials in the game directory on launch. If you want to utilize this feature, you can call the "Auto Login"-node directly after the initialization node.

![](https://user-images.githubusercontent.com/27819706/98440661-3fd88780-20fa-11eb-9835-d4223ba1a5d4.png)

### Login

If you don't want the user to be logged-in automatically or the user doesn't use the GameJolt-Client, you'll have to use the default username/token-based login.

To do this, you should call the "Login"-node.

![](https://user-images.githubusercontent.com/27819706/98440705-7d3d1500-20fa-11eb-832b-85d8481ff5b5.png)

## Sessions

Basically you want to create a new session using the "Open Session"-node. If it was created successfuly you want to ping it every 30 to 120 seconds using a timer. Call the "Close Session"-node when you want the session to end.

![](https://user-images.githubusercontent.com/27819706/98440456-15d29580-20f9-11eb-9b3a-decdba4a8718.png)

You can check the session status for the current user with the "Check Session"-node.

![](https://user-images.githubusercontent.com/27819706/98440518-71048800-20f9-11eb-82a8-a0e96f56b83c.png)

## Scoreboards / High-Scores

# Achievements / Trophies

## Data-Storage