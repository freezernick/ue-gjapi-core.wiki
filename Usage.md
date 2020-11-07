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


## Sessions

Basically you want to create a new session using the "Open Session"-node. If it was created successfuly you want to ping it every 30 to 120 seconds using a timer. Call the "Close Session"-node when you want the session to end.

![](https://user-images.githubusercontent.com/27819706/98440456-15d29580-20f9-11eb-9b3a-decdba4a8718.png)

You can check the session status for the current user with the "Check Session"-node.

![](https://user-images.githubusercontent.com/27819706/98440518-71048800-20f9-11eb-82a8-a0e96f56b83c.png)

## Scoreboards / High-Scores

# Achievements / Trophies

## Data-Storage