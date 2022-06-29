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

## Using Console Commands

See [[Console Commands]] for a list of commands you can use. These are entered directly into the console.

## Starting a game

> :warning: **Local file locations**: by default the game uses the same local file location, inside documents, whether a client or dedicated server. To override this, use the ```-localFolder "{path}"``` startup parameter to locate all local data in a specific location. This is especially important if you want to run multiple instances of the game from the same install

1. Install the dedicated server as above
2. Wait until the console says ```ready``` in green text
3. Use ```load``` or ```new``` command (with arguments) to load or start a new game
4. Wait until game has finished loading, when you see ```game started``` in the console
5. Begin hosting using the ```starthost``` command

## FPS Limit

To reduce excessive usage, the dedicated server is hardcoded to operated at a maximum of 24 frames per second (FPS) currently. This may be adjusted in future to coincide with the NetworkTick.

## Port Forwarding

You will need to ensure you have enabled the UDP port your server intends to use, both in any firewalls and on your router. This can be done either by forwarding the port, or activating Universal Plug and Play (UPnP) on your router and configuring the server to use this.

### Universal Plug and Play (UPnP)

> :warning: **Defaulted on**: by default the game will attempt to register the port via UPnP and will show an error if it cannot do this. This is a non-critical error, but if you intend not use (or allow) UPnP you should default it to off.

If UPnP is enabled on your router, and you have set ```UPnP = true``` in the [[Settings File]], then the server will attempt to register the selected port through UPnP. This happens asynchronously. You can query the UPnP state within the game using the ```upnp``` command to see the current state.

## Discord Integration

Native discord integration is available for dedicated servers and client installs when hosting. Inside the [[Settings File]] (```settings.ini```) under the ```[DISCORD]``` heading, you will find a variety of important settings for managing discord integration. Full integration is made using both a discord webhook, and discord bot. The webhook is used to handle outbound information, and covers most activities, whereas the discord bot is used for RCON and chat integration.

### Creating a Webhook

On the channel settings, select integrations and proceed to make a webhook. Copy this webhook URL to the settings file and run the server, and the webhook will be used for posting from the game to that discord channel.

<details>
<summary>:camera: <i>View example of discord webhook creation</i></summary>

![](
https://github.com/rocket2guns/aotr/blob/main/discord-webhook.PNG)
</details>

### Event Settings Format

> :warning: **Formatting for Variables**: variables used in event messages are contained within two percent symbols and in capitals, such as ```%NAME%``` and must not be translated or changed in order to work

Inside the game client you can change the settings easily, inside the INI file you can also make changes if you follow the format. Each setting contains a key name and its setting, such as ```OnConnected``` also contains a list delimetered with ```,```. Specifically ```Message``` by default, and then a string ```:satellite_orbital: **%NAME%** connected```. The last item (text) can be configured as needed, using discord emoji settings in whatever language is desired. Format is the native discord formatting.

#### Off

No message will be displayed.

#### Message

> ![](https://github.com/rocket2guns/aotr/blob/main/discord-message.PNG)

One line of text will be displayed.

#### Embed

> ![](https://github.com/rocket2guns/aotr/blob/main/discord-embed.PNG)

The message will be displayed wrapped in a full discord embed.

## Key Server Settings

### HostName

Name of the host, and can be overwritten or directly set instead using a provided startup parameter. This is shown in the server browser.

### HostAddress

The address where the server will be connected. If blank, the master server will use the address it receives messages from. This can be a url or Ip Address. For now it must be resolvable as an ipV4

### HostPort

The external port, utilizing UDP, which the server will communicate with. All messages are set using UDP.

### NetworkTick

The time between packaging and sending of server state to clients, in miliseconds. So if set to ```100``` then the server will send the packaged state update every 100ms, in other words ten times per second. Lower numbers have an impact on bandwidth. There is little use in values below 50ms, above 100ms players may notice lag. The network update is heavily compressed and optimized in an attempt to send as little information as possible, but the amount of data will steadily increase over time as more vehicles are made in the world.

### FragmentSize

> :no_entry: **Do not exceed 1024 bytes**: Under most circumstances you will not want to exceed 1024 bytes as you run the risk of providing a connecting router with a UDP packet that is too large to handle, and causing an error

The maximum size of a fragment the server will send in bytes, minus any addressing information. Typically you would never want to exceed ```1024```, as UDP fragments should generally not exceed a total of ```1300``` bytes and additional header information is usually around 250 bytes. For safety with less reliable connections or routers, this value may be set lower.  The server attempts to package as much information into every network message before sending, setting this value smaller may help less robust routers, but substantially increases message overhead.