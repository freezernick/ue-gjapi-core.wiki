## Initialization

To start using the plugin you have to enter your game's ID and the private key for authentication. Both values can be found in the GameJolt API section of your game's dashboard.

![](images/usage/dashboard.jpg)

To enter the values you have to call the Initialization Node, that's it.

// Init node

## Login

### Autologin

If the player has downloaded your game through the GameJolt Client, the game can authenticate the player by using a special file created by the client. For this to trigger, you have to call the AutoLogin node.

// AutoLogin node

If the file was found and the user was successfully authenticated the 'Success' pin will trigger. If there was no file or the login details were wrong, the 'Failure' pin will trigger.

### Normal login

For a credential-based authentication, you can use the Login node.

// Login

## Sessions

### Open Session

To open a session you have to call the Open Session node. In order to keep the session alive, you'll have to ping the session regularly.

// Open Session

### Ping Session

To tell the server that the session is still alive use the ping session node.

// Ping Session

From the official documentation:

> "If the session hasn't been pinged within 120 seconds, the system will close the session and you will have to open another one. It's recommended that you ping about every 30 seconds or so to keep the system from clearing out your session."

To achieve this you can create a timer when opening the session that triggers every x seconds.

// Timer

### Check Session

With this node you can check whether the session is still open or not.

// Check session

### Close Session

You can close the session by calling the Close Session node.

// Close Session

## Trophies

## Highscores

## Data Store