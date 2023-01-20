This guide is how to run an Art of the Rail dedicated server. Currently only deployed for Windows, but Linux support is being tested and is planned. All commands will work the same within the executable.
<details>
<summary>:camera: <i>View sample image of Dedicated Server Running</i></summary>

![](https://github.com/rocket2guns/aotr/blob/main/dedicated-server-example.png)
</details>

## Starting a Client Install as a Dedicated Server

By adding ```-batchmode``` as a startup parameter and a client install will run as a dedicated server.

## Installation

> :warning: **If using prior to release**: The dedicated server files have been pre-released by Valve on steam for anonymous clients, but the itch store is not live yet. Prior to itch release the files are only available via steamCMD or install

You have the following options to run a server as a host:

<details>
<summary>:camera: <i>View sample SteamCMD installation or update method</i></summary>

![](https://github.com/rocket2guns/aotr/blob/main/steam-cmd-install-or-update.png)
</details>

1. Download dedicated server files from the Itch.Io Store Page
2. Install via Steam Client, under Tools, as ```Art of the Rail Dedicated Server```
3. Install via [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD)
   1. Run SteamCMD
   2. Set the desired install directory 
      ```force_install_dir C:\aotrserver```
   4. Login as anonymous client 
      ```login anonymous```
   4. Download the files 
      ```app_update 1699670 validate```

## Using Startup Parameters

<details>
<summary>:camera: <i>View sample shortcut parameters</i></summary>

![](https://github.com/rocket2guns/aotr/blob/main/shortcut-parameters.png)
</details>

There are a variety of [[Startup Parameters]] that you can assign to help you operate the dedicated server. See the list for more details.

### Quick Start Parameter Example

A quick startup parameter to create a new world, or load one if it exists, and host a game looks as follows:

`aotr.exe -play "my world" -host`

This will try and load "my world", and if that can't be found, it will create a default world and use "my world" as a save name. The next time the game runs, it will find a world called "my world" and will load it, instead of making a new one.

## Using Console Commands

See [[Console Commands]] for a list of commands you can use. These are entered directly into the console.

## Configuration

You can edit settings directly in the [[settings.ini|Settings File]], or using the ```set {settingname} {settingvalue}``` command in the console. Note that some settings are only applied on starting of hosting, or restarting the game. Most settings will be applied when ```starthost``` is running, so you can use ```stophost```, apply the setting, and then start again.

It is important to set ```FragmentSize``` and ```VehicleWorkerThreads``` in [[settings.ini|Settings File]] correctly for your server. See the page for more information.

## Starting a game

> :warning: **Local file locations**: by default the game uses the same local file location, inside documents, whether a client or dedicated server. To override this, use the ```-localFolder "{path}"``` startup parameter to locate all local data in a specific location. This is especially important if you want to run multiple instances of the game from the same install

1. Install the dedicated server as above
2. Wait until the console says ```ready``` in green text
3. Use ```play {worldname}``` or ```load {worldname}``` or ```new {sizex} {sizey}``` commands (replace ```{..}``` with relevant values) to load or start a new game
4. Wait until game has finished loading, when you see ```game started``` in the console
5. Begin hosting using the ```starthost``` command

## FPS Limit

To reduce excessive usage, the dedicated server is hardcoded to operated at a maximum of 24 frames per second (FPS) currently. This may be adjusted in future to coincide with the NetworkTick.

## Port Forwarding

### Host Port (UDP)

You will need to ensure you have enabled the UDP host port your server intends to use, both in any firewalls and on your router. This can be done either by forwarding the port, or activating Universal Plug and Play (UPnP) on your router and configuring the server to use this. Without this port being open nobody will be able to connect and play on your server.

### Query Port (TCP)

> :information_source: **Optional**: this setting is not required to run a server but will help players measure how far away the server is.

This port is option, but enabling it will allow users to ping your server and measure the response time. This is useful for players to sort and find servers that are close to them. In order for this to work, you need to ensure this port is open using TCP on any firewalls and your router. UPnP is not enabled for this, so you will only be able to do this you can ensure it is port forwarded correctly. It is not essential to host.

### Universal Plug and Play (UPnP)

> :warning: **Defaulted on**: by default the game will attempt to register the host port via UPnP and will show an error if it cannot do this. This is a non-critical error, but if you intend not use (or allow) UPnP you should default it to off.

If UPnP is enabled on your router, and you have set ```UPnP = true``` in the [[Settings File]], then the server will attempt to register the selected port through UPnP. This happens asynchronously. You can query the UPnP state within the game using the ```upnp``` command to see the current state.

## Discord Integration

Native discord integration is available for dedicated servers and client installs when hosting. Inside the [[Settings File]] (```settings.ini```) under the ```[DISCORD]``` heading, you will find a variety of important settings for managing discord integration. Full integration is made using both a discord webhook, and discord bot. The webhook is used to handle outbound information, and covers most activities, whereas the discord bot is used for RCON and chat integration.

### Creating a Webhook

> :information_source: **Use for Webhooks**: Bots are used to _write_ to discord channels. If you want to read the chat in the game or a status, and print it a discord channel you will need a webhook.

On the channel settings, select integrations and proceed to make a webhook. Copy this webhook URL to the settings file and run the server, and the webhook will be used for posting from the game to that discord channel.

<details>
<summary>:camera: <i>View example of discord webhook creation</i></summary>

![](
https://github.com/rocket2guns/aotr/blob/main/discord-webhook.PNG)
</details>

### Creating a Bot

> :information_source: **Use for Bots**: Bots are used to _read_ from discord channels. If you want to read the chat in a discord channel, and print it in the game, or setup a discord remote console - you will need to create a discord bot and set its token.

1. Turn on ```Developer mode``` in your Discord account.
1. Click on ```Discord API```.
1. In the Developer portal, click on ```Applications``` and make a bot.
1. Collect the Bot Token and add to the ```BotToken``` in [[Settings File]] (```settings.ini```)
1. Add permissions for the bot.
1. Name the bot and then click ```Create```.
1. Select your server to add your bot to it, ensuring permissions are set correctly.

### Event Settings Format

> :warning: **Formatting for Variables**: variables used in event messages are contained within two brackets and in capitals, such as ```{NAME}``` and must not be translated or changed in order to work. Use the ```parsedvariables``` command to see a list of all variables you can use.

Inside the game client you can change the settings easily, inside the INI file you can also make changes if you follow the format. Each setting contains a key name and its setting, such as ```OnConnected``` also contains a list delimetered with ```,```. Specifically ```Message``` by default, and then a string ```:satellite_orbital: **{NAME}** connected```. The last item (text) can be configured as needed, using discord emoji settings in whatever language is desired. Format is the native discord formatting.

#### Off

No message will be displayed.

#### Message

> ![](https://github.com/rocket2guns/aotr/blob/main/discord-message.PNG)

One line of text will be displayed.

#### Embed

> ![](https://github.com/rocket2guns/aotr/blob/main/discord-embed.PNG)

The message will be displayed wrapped in a full discord embed.