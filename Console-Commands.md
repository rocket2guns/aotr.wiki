You can use a variety of commands using either the ingame console in the game client, or the console when running the game as a dedicated server.

> :information_source: **Generating a Help File**: If new commands are added and this is not updated, you can generate a helpfile using the ```helpfile``` command

## Bringing up the Console

As a client, you can bring up the console by pressing the designated key. By default this is assigned to the ```/``` key. You can configure which key this is set to in the settings menu.

## List of Commands

> :information_source: **Question Marks Indicate Optional Variables** 
> If you see a question mark before a command variable it designates that variable as being optional, and does not need to be included for the command to work

> :information_source: **Wrapped multi-word strings** 
> If a variable will contain multiple words as part of a string, make sure you wrap it with quotation marks. For example, ```new "my world"```.

| Command | Description |
| ------- | ----------- |
| ```addcargo {id} {cargotype} {quantity}``` | adds the provided cargo to the object specified in the id |
| ```addfunds {?companyid} {quantity}``` | adds funds to the provided company, or current company if no id provided |
| ```audiopool {?begin} {?limit} {?contains}``` | prints all 'audiopool' to the console |
| ```audiosources {?begin} {?limit} {?contains}``` | prints all 'audiosources' to the console |
| ```cargotypes {?begin} {?limit} {?contains}``` | prints all 'cargotypes' to the console |
| ```checksum ``` | returns the game data checksum allowing the comparison of game data between clients |
| ```cities {?sortby} {?count}``` | lists all cities in current game; sort by id, name, area |
| ```citytemplates {?begin} {?limit} {?contains}``` | prints all 'citytemplates' to the console |
| ```cleanuproads {id}``` | forces road cleanup for provided city |
| ```clear ``` | clears all console text |
| ```clearcargo {id} {cargotype}``` | clears the provided cargo type |
| ```clearreports ``` | clears all financial reports |
| ```clients {?begin} {?limit} {?contains}``` | prints all 'clients' to the console |
| ```companies {?begin} {?limit} {?sortby}``` | lists all companies in current game; sort by id, name, funds, founded |
| ```compositions {?begin} {?limit} {?contains}``` | prints all 'compositions' to the console |
| ```connect {address} {?port}``` | attempts to connect to the provided address; no port entered will use default port |
| ```couplertypes {?begin} {?limit} {?contains}``` | prints all 'couplertypes' to the console |
| ```date {?date}``` | if provided, sets game date to that provided, if none then displays the current game date |
| ```debug {?scope}``` | sets debug mode to scope: none, audio, signal, block, vehicle, line, node, segment, structure, terrain, fps, report, city |
| ```delete {id} {?force}``` | deletes object with given Id |
| ```disconnect ``` | closes the current network connection to a host, if any |
| ```discord {?action}``` | if no action provided prints discord state, otherwise runs action; being start, stop, resume |
| ```enablecheats {?true/false}``` | sets cheats on or off |
| ```expand {id} {?count}``` | tries to force the provided thing to expand, repeated by count if provided |
| ```expandat {id} {x} {y}``` | tries to force the provided thing to expand at a specific location |
| ```files {?begin} {?limit} {?contains}``` | prints all 'files' to the console |
| ```find {id}``` | centers the camera on the found thing |
| ```flushupnp {port}``` | flushes universal plug and play (upnp) mappings for the provided port |
| ```follow {id}``` | sets the camera to follow the found thing |
| ```freelandscaping {?true/false}``` | sets zero cost landscaping on or off |
| ```gamestrings {?begin} {?limit} {?contains}``` | prints all 'gamestrings' to the console |
| ```generatelanguage {locale}``` | creates a blank language file for provided locale |
| ```help {?begin} {?limit} {?contains}``` | prints all 'help' to the console |
| ```helpfile ``` | generates a help file in markdown format |
| ```imguidebugframe ``` | enables verbose imgui debugging for one frame |
| ```kick {clientId}``` | disconnects the client from the game |
| ```languages {?begin} {?limit} {?contains}``` | prints all 'languages' to the console |
| ```load {?savename}``` | loads the world with the provided save name; if none uses quick or last save name |
| ```loadsettings ``` | loads the current settings to file |
| ```logictags {?begin} {?limit} {?contains}``` | prints all 'logictags' to the console |
| ```logtoclipboard ``` | copies the content of the console buffer to the system clipboard buffer |
| ```logtofile {?logname}``` | exports the content of the console buffer to a log file, using the filename if specified |
| ```materials {?begin} {?limit} {?contains}``` | prints all 'materials' to the console |
| ```meshes {?begin} {?limit} {?contains}``` | prints all 'meshes' to the console |
| ```modinfo {modname}``` | outputs information for the provided mod |
| ```mods {?begin} {?limit}``` | returns the currently loaded mods, including core game data |
| ```movetodepot {vehicleid} {depotid}``` | moves vehicle and its children to depot |
| ```network ``` | returns the current network status |
| ```new {x} {y}``` | creates a new world of x and y chunks |
| ```nextmusic ``` | plays the next music track |
| ```parsedvariables {?begin} {?limit} {?contains}``` | prints all 'parsedvariables' to the console |
| ```pause ``` | will pause the game (including for clients) |
| ```prefabs {?begin} {?limit} {?contains}``` | prints all 'prefabs' to the console |
| ```previousmusic ``` | plays the previous music track |
| ```quit ``` | immediately quits the game without any prompts |
| ```recover {vehicleId}``` | moves the vehicle to the nears vehicle depot |
| ```resetaudiopool ``` | resets state of audio pool |
| ```resetprofiler ``` | resets statistics used in debuggers and threads |
| ```restart ``` | restarts the game completely |
| ```save {?savename}``` | saves the current game using the provided save name; if none uses quick or last save name |
| ```savesettings ``` | saves the current settings to file |
| ```say {message}``` | sends a message to all connected players |
| ```set {setting} {value}``` | sets a game setting and applies it |
| ```setcargo {id} {cargotype} {quantity}``` | set the provided cargo to the object specified in the id |
| ```setfilter {true/false}``` | sets audio filter state |
| ```setfunds {?companyid} {quantity}``` | set funds for the provided company, or current company if no id provided |
| ```showfps {?true/false}``` | sets frames per second display |
| ```showgrid {?true/false}``` | sets game grid state |
| ```showprofiler {?true/false}``` | sets render info state |
| ```splineclasses {?begin} {?limit} {?contains}``` | prints all 'splineclasses' to the console |
| ```starthost {?port}``` | begins hosting the game on the provided port, or the default if none entered |
| ```stations {?sortby} {?count}``` | lists all stations in current game; sort by id, name, company, revenue |
| ```stophost ``` | stops hosting |
| ```systeminfo ``` | prints system information to console |
| ```threads {?begin} {?limit} {?contains}``` | prints all 'threads' to the console |
| ```throwexception {?exceptionType}``` | throws an exception for testing error handling |
| ```timescale {?value}``` | sets the game speed scale; no entered value returns current speed |
| ```toggleimguidebug ``` | toggles verbose imgui debugging |
| ```unpause ``` | will unpause the game (including for clients) |
| ```upnp ``` | returns universal plug and play (upnp) state |
| ```vehicles {?sortby} {?count}``` | lists all vehicles in current game; sort by id, name, company, revenue |
| ```version ``` | returns the game version |



