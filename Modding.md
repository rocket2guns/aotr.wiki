## Data Structure
Game data for mods and the core game are the same effectively. Core data is (currently) always loaded, being data located in the ```aotr_Data\StreamingAssets\Data``` folder. Everything from the ```My Documents\My Games\Art of the Rail\Mods``` folder or via steam subscription will be loaded as a mod. This data can be either loaded as a ```ModPack``` or a ```ModFolder```.

### How to Unpack Game Data
To get started modding, it is easiest to look at the existing game data. Navigate to the install location of *Art of the Rail* and find the ```aotr_Data\StreamingAssets\Data\``` folder. Inside here you will see a bunch of ```*.modpack``` files. Copy the ones you want to your ```My Documents\Art of the Rail\mods\``` folder, and then using your favorite zipping tool, unzip the file to a folder.

### ModFolders
These are uncompressed mods. Any folder inside ```Mods``` or ```Data``` that has a ```define.mod``` file will be treated as a mod. Ideally, mods will be loaded as a ```ModPack```, but ```ModFolders``` are useful because you can edit the data easily without having to pack the file. Publishing your mod on the steam workshop, or packing it, will turn it into a ```ModPack``` for easy release to the community.

### ModPacks
These are packed mod folders. They are packed using the standard ```Zip``` libraries. You can update the ```ModPacks``` yourself or peak into them using any zipping tools. The game loads these at runtime and most data is processed and stored in memory, only large audio files may be streamed directly from the zip during runtime.

## define.mod File
| Setting| Description |
| ------- | ----------- |
| ```name``` | The name of the mod |
| ```description``` | A brief description of the mod, to be used in steam workshop. |
| ```default_prefab``` | used to generate a thumbnail if non provided, the default item to represent the mod. May be null. |
| ```preview``` | Used for thumbnail, if provided. |

## Xml Data files
Data for the game is loaded from XML files located within the mod folder. This data is wrapped within ```GameData```. During mod loading all these XML files will be loaded, so you can have as many different XML files as you want. It might be advantageous to use different XML files to include different data, such as having meshes in one and prefabs in the other, but it makes little difference in the end.

### Materials
These are defined under ```<Materials>``` tags. Here you define the material you want to use later on a mesh and can choose from predefined shader types in the game. Depending on the type of material there can be additional data to define as well, such as links to textures. The ```Id``` value in the definition is a unique key that can be used to reference that material later.

#### Sample Material Definition
    <Material xsi:type="DiffuseColorMask" Id="EMDSD9">
      <Texture>Vehicles\Textures\EMD_SD9_diff.png</Texture>
      <Mask>Vehicles\Textures\EMD_SD9_mask.png</Mask>
    </Material>

### Material Types
You can define the material type as an ```xsi:type``` attribute on the definition, from the following:
| Material Type | Description | Settings |
| ------- | ----------- | -------- |
| ```Diffuse``` | Standard material drawing a texture on a mesh | ```<Texture>``` path to diffuse texture |
| ```DiffuseColorMask``` | Uses a base texture with custom coloring using the provided mask | ```<Texture>``` path to diffuse texture <br/> ```<Mask>``` path to mask texture, with each channel used for a color mask (primary, secondary, stripes) |
| ```DiffuseArray``` | Uses a texture array and draws using the provided index | ```<Texture>``` each one is a path to diffuse texture, and there can be as many items in this array as you would like to use |
| ```DiffuseBlended``` | Uses an alpha channel to blend with the terrain | ```<Texture>``` path to diffuse texture |
| ```Depth``` | Writes mesh to depth buffer, used to cut holes in terrain visually | |
| ```Tree``` | Used for rendering trees, swaying them on the GPU to simulate wind | ```<Texture>``` path to diffuse texture |
| ```Atlas``` | Legacy and not recommended. Allows a single texture to be used as a texture atlas. Recommend use of ```DiffuseArray``` instead. | |

### Meshes
These are defined within ```Meshes``` tags or defined inline within a Prefab definition. They can be defined with an ```Id``` attribute that adds them to a database, allowing you to reference them throughout any files. Inline definitions do not need the Id, and will be a "one time" use. Generally it is preferable to define the mesh directly so you can look it up later, if need be. Best practice is to do this within ```Meshes``` rather than inline, as then all the mesh definitions are in one place.

> :warning: **Bug currently flips an axis**: A current bug with the mesh import flips the x axis. This will be solved in future and a flipping value will be included in the definition, set to default. So this means for now, you may need to flip the x-axis in your model for it to look right.

### Sample Mesh Definition
    <Mesh Id="EMDSD9Details">
      <Path>Vehicles\Meshes\emd_sd9_details.obj</Path>
      <Scale>0.5000</Scale>
      <SmoothAngle>50</SmoothAngle>
      <RenderDistance>40</RenderDistance>
      <Material Id="EMDSD9" />
    </Mesh>

### Setting Types
The following values can be set. Note they are either attributes or elements:
| Setting | Value Type | Description |
| --- | -------- | ------------------------ |
| ```Type``` | Attribute | Special definition of what type of mesh it is, mostly only relevant for specialist Prefab definitions, being ```Default```, ```Entrance```, ```Pillar```, ```Connector```, or ```FlatSpline```. Certain Prefab types will allow specialist definitions, for example Tunnel and Bridge prefabs allow ```Entrance``` mesh definitions. |
| ```Shadows``` | Attribute | When false, disables mesh from drawing shadows. Good optimization for smaller meshes. Can all be disabled directly on the visualizer as well. Only turn off in the mesh definition if you never want that mesh casting shadows when used, otherwise you can define this per instance on the visualizer definition itself |
| ```Path``` | Element | Path to OBJ mesh file |
| ```Scale``` | Element | Scale value applied to the model during import |
| ```SmoothAngle``` | Element | Smoothing does not currently import correctly from the OBJ, so you need to define a smooth value. Set to 0 to disable smoothing completely during import and preserve hard edges |
| ```Material``` | Element | Reference to the material to be used with the mesh |
| ```RenderDistance``` | Element | The maximum distance which the mesh will be rendered, use this to ensure the mesh is turned off when it is too far from the camera to be seen |


### Prefabs

> :information_source: Visit [[Prefabs]] for more information.

Prefabs are assets loaded into the game. There are a variety of dummy prefabs, and you choose which one to instantiate with based on it's type. What kind of prefab it is greatly alters what values can be loaded with it, therefore see the main [[Prefabs]] page for the outline of how to define these.

### Sounds
