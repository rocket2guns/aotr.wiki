You can use startup parameters in a batch file or shortcut to control how the game executes, note these also apply to both the game client and the server.

## Assigning Parameters

These can be done in the windows console app, a BAT file, or including them in shortcut properties under ```target```.

<details>
<summary>:camera: <i>View sample shortcut parameters</i></summary>

![](https://github.com/rocket2guns/aotr/blob/main/shortcut-parameters.png)
</details>

## List of Startup Parameters

> :information_source: **Wrap text in quote marks**: text containing spaces should be wrapped in ```"``` quote marks to allow parsing, but quote marks are not required for content not containing spaces. So ```-load mysave``` will work just as well as ```-load "mysave"```

| Parameter | Build | Description |
| ------------------------------ |:-----------------:|-----------------------------------------------------------------------------------|
| ```-batchmode``` | Client | Forces game client to run as a dedicated server |
| ```-nosplash``` | Client | Disables startup logo screens |
| ```-new {x} {y}``` | Client, Server | Generates a new world of dimensions ```{x}``` and ```{y}``` |
| ```-play {filename}``` | Client, Server | Loads the given filename ```{filename}``` if exists, otherwise will make a world based on default world size with the provided filename |
| ```-load {filename}``` | Client, Server | Loads the given filename ```{filename}``` |
| ```-editor``` | Client | Enters the ingame prefab editor immediately on startup, bypassing the main menu |
| ```-host {?port}``` | Client, Server | Attempts to start as host immediately after starting, will be executed after any load parameters regardless of order. If provided will use the provided ```{?port}``` regardless of what is in the settings file |
| ```-join "{address}" "{?port}"``` | Client, Server | Attempts to join a game at the given ```{address}``` and (optional) ```{port}``` |
| ```-noauth``` | Client | Disables any authentication methods, such as steam authentication |
| ```-localfolder "{path}"``` | Client, Server | Executes using the provided ```{path}``` for all local files such as saves, mods, and settings files |
| ```-name "{name}"``` | Client, Server | Forces the host name to be the provided name, regardless of what is set in the settings file |
| ```-mods "{modid}" ...``` | Client, Server | Disables all mods and then lods on the names of the provided mods. Mod names should be wrapped in quote marks if containing spaces, and each mod name separated by spaces. Such as ```-mods "myfirstmod" "my second mod"``` |
| ```-nosound``` | Client | Disables all sounds, useful mainly for testing. Sounds will not be loaded into memory or executed |
| ```-noimagegen``` | Client | Disables all image generation. UI images will be empty instead |
| ```-debug``` | Client, Server | Full logs during game execution, useful for testing and debugging but not recommended during normal game execution as can have an impact on performance |
| ```-info``` | Client, Server | Logs system information automatically into console during startup |
| ```-nomenuscene``` | Client | Menu scene will not be loaded. The menu itself will be loaded, but background will be blank. Speeds up loading times slightly |
| ```-developer``` | Client | Enables developer systems such as the ingame prefab editor. Note that these may contain bugs and don't always have a lot of documentation |
