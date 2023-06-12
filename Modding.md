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

<details>
<summary>:information_source: <i>View sample material definition</i></summary>

</details>

    <Material xsi:type="DiffuseColorMask" Id="EMDSD9">
      <Texture>Vehicles\Textures\EMD_SD9_diff.png</Texture>
      <Mask>Vehicles\Textures\EMD_SD9_mask.png</Mask>
    </Material>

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

### Prefabs

### Sounds
