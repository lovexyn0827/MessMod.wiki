# Options

The following options could be set with the command `/messcfg`, and the format of the command is `/messcfg <option> <value>`. For example, to enable the entity boundary box renderer, the command `/messcfg serverSyncedBox true` could be used.

##### `blockInfoRendererUpdateInFrozenTicks`

<font color=#FF0000>**[TODO]**</font>What the block information renderers will do in ticks frozen by the Carpet. Hope it works.

Possible values: NORMALLY|PAUSE|NO_REMOVAL

Default value: NORMALLY

##### `blockShapeToBeRendered` 

Specify the type of block shape rendered when `renderBlockShape` is enabled. The `COLLIDER` shape is the shape used to do calculations about collisions, while the `OUTLINE` shape is the shape used to determine which block the player is looking at.

Possible values: COLLIDER|OUTLINE|RAYSAST|SIDES|VISUAL

Default value: COLLIDER

##### `commandExecutionRequirment` 

Whether or not the execution of commands defined by this mod requires OP permission.

Possible values: true or false

Default value: false

##### `creativeUpwardsSpeed` 

Set the speed at which the player is flying upwards in the creative mode.

Possible values: Real number between 0 and 1024

Default value: 0.05

##### `debugStickSkipsInvaildState` 

Prevent debug sticks change blocks to an invalid state. By now, the option *doesn't work* in some cases, like changing the shape property of a rail can still turn the rail into an illegal state and get broken. 

Possible values: true or false

Default value: false

##### `disableExplosionExposureCalculation` 

Disable the calculation of explosion exposure to reduce the lag caused by stacked TNT explosions. This will also mean that blocks cannot prevent entities from being influenced by explosions.

Possible values: true or false

Default value: false

##### `disableProjectileRandomness` 

Remove the random speed of projectiles. It could be used in testing, but don't forget to disable it if not needed.

Possible values: true or false

Default value: false

##### `enabledTools` 

Enable or disable item tools (See below). 

Possible values: true or false

Default value: false

##### `endEyeTeleport` 

When the player uses ender eyes, teleport it to where it looks at.

Possible values: true or false

Default value: false

##### `entityExplosionInfluence` 

Send how entities are affected by explosions. This feature may not work properly if Lithium is loaded.

Possible values: true or false

Default value: false

##### `entityExplosionRaysLifetime` 

Set how many ticks the rendered rays remain. 

Possible values: Any positive integer.

Default value: 300

##### `entityExplosionRaysVisiblity` 

Enable or disable explosion ray (used to calculate the exposure of entities) renderer. 

Possible values: true or false

Default value: false

##### `entityLogAutoArchiving`

Archive the entity log produced within a single session automatically.

Possible values: true or false

Default value: false

##### `hudAlignMode` 

Move the HUDs to the given location. 

Possible values: BOTTOM_LEFT|BOTTOM_RIGHT|TOP_LEFT|TOP_RIGHT

Default value: TOP_RIGHT

##### `hudTextSize` 

Set the size of the text in the HUDs.

Possible values: Any real number between 0 and 10.

Default value: 1

##### `maxClientTicksPerFrame` 

Set the maximum number of ticks that can be processed within a single frame when the FPS is lower than 20, setting it to a low value may fix the bug which makes players cannot toggle the flying state when the FPS is too low. 

Possible values: Any positive integer.

Default value: 10

##### `maxEndEyeTpRadius` 

Set the maximum range of teleporting with `endEyeTeleport`. 

Possible values: Any positive real number.

Default value: 180

##### `mobFastKill` 

`/kill` removes mobs directly instead of damaging them. In other words, the death amination of mobs killed by the command will be disabled.

Possible values: true or false

Default value: false

##### `projectileChunkLoading` 

Projectiles load chunks in their processing. It may be helpful in testing pearl canons. Note that if a projectile flies at an extremely high speed when the option is set to true.

Possible values: true or false

Default value: false

##### `projectileChunkLoadingPermanentence` 

Projectiles load the chunks they are in permanently when `projectileChunkLoading` is enabled.

Possible values: true or false

Default value: false

##### `projectileChunkLoadingRange` 

Set the radius of entity processing chunks created by `projectileChunkLoading`.

Possible values: Any integer.

Default value: 3

##### `railNoAutoConnection`

<font color=#FF0000>**[TODO]**</font>Prevent the shape of rails from being changed by surrounding blocks.

Possible values: true or false

Default value: false

##### `renderBlockShape` 

Enable or disable block outline rendering.

Possible values: true or false

Default value: false

##### `renderFluidShape` 

Enable or disable the renderer of outlines, heights, and vectors of flowing directions of target fluids.

Possible values: true or false

Default value: false

##### `renderRedstoneGateInfo` 

Display the output level of repeaters and comparators the player looks at.

Possible values: true or false

Default value: false

##### `serverSyncedBox` 

Enable or disable the server-side hitbox renderer. 

Possible values: true or false

Default value: false

##### `superSuperSecretSetting` 

<font color=#FF0000>**[TODO]**</font>wlujkgfdhlqcmyfdhj...Anyway, never turn this on!

Possible values: true or false

Default value: false

##### `tntChunkLoading` 

TNT entities load chunks in their processing. It may help make some kind of TNT canons. Note that if a TNT entity flies at an extremely high speed when the option is set to true.

Possible values: true or false

Default value: false

##### `tntChunkLoadingPermanence` 

TNT entities load the chunks they are in permanently when `tntChunkLoading` is enabled.

Possible values: Any non-negative integer.

Default value: false

##### `tntChunkLoadingRange` 

Set the radius of entity processing chunks created by `tntChunkLoading`.

Possible values: Any integer.

Default value: 3