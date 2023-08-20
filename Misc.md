# Miscellaneous

## Key Binds

**F3 + E**: Toggle the HUD containing the information of the entity which the player is looking at. 

**F3 + M** : Toggle the HUD containing the information of the local player. 

**F3 + S**: Toggle the HUD containing the information of the server-side player. 

**Ctrl + Z**: Undo block placement or breaking. (Requires `blockPlacementHistory`)

**Ctrl+ Y**: Redo block placement or breaking. (Requires `blockPlacementHistory`)

## Tool Items (requires fabric-carpet and enabledTools)

***Brick***: Pause or continue ticking using /tick freeze provided by the Carpet

***Bone***: Continue ticking for some ticks when ticking is paused by /tick freeze. The number of the ticks equals the count of the stack of bones.

***Netherite Ingot***: Remove all non-player entities. 

## Options In Entity Selectors

#### `id`

Possible values: An integer or a range, just like the `level` option in the vanilla entity selector.

Select entities with numeric IDs (field `entityId`, `networkId`) that match the given one or are within the given range.

#### `side`

Possible values: `client` or `server`

Where the entities are selected from. Note that this feature is not thread-safe, so it should be used in some simple commands without side-effects (in other words, commands that only reads something but doesn't writes).

Only available in single player games.

#### `typeRegex`

Possible values: A quoted regular expression.

Specify a regular expression matching the ID (including the namespace) of selected entities.

#### `nameRegex`

Possible values: A quoted regular expression.

Specify a regular expression matching the name of selected entities.

#### `class`

Possible values: A quoted regular expression.

Specify a regular expression matching the class (package name is optional) of selected entities.

## Mapping Loading

1. If the minecraft is deobfuscated, the mapping won't be loaded.
2. Check `mapping` folder for corresponding mapping (i.e.`<mcversion>.ting`, like `1.16.4.tiny`).
3. Otherwise, if the TIS Carpet Addition is loaded, try to load its bundled mapping.
4. Otherwise, try to download the latest compatible mapping form fabric's official maven repository.
5. Otherwise, the mapping won't be loaded.

## Other Features

- Structure blocks can be seen when the player is very far from them, if the version of fabric-carpet is lower than 1.4.25.
- Stacktrace will be printed when the Carpet Mod is not loaded. If the Carpet Mod is loaded, enabling the `superSecretSetting` has the same effect.
- A warning screen is poped when trying to open a survival with MessMod installed for the firse time.