### Commands

Names of arguments are wrapped by pointy semicolons, and optional components are wrapped by squared semicolons.

##### `/ensure <pos>` 

Obtain the information of block state and block entity data (if exists) at `<pos>` to check if the block is rendered wrongly or is a ghost block.

##### `/entityconfig <targets> enableStepHeight|disableStepHeight` 

Make `<targets>` can/cannot step on blocks directly.

##### `/entityconfig localPlayer enableStepHeight|disableStepHeight` 

Similar to the last, but the target is always the local player. 

##### `/entityfield <target> get <fieldName>` 

Get the value of `<field>` in the object which corresponds to `<target>`. Note that the names are intermediary names like `field_18276`, please use a mapping to translate them. 

##### `/entityfield <target> listAvailableFields` 

List all fields defined or inherited by the class of `<target>`. 

##### `/entityfield <target> set <fieldName> <newValue>` 

Set the value of `<field>` in the object which represents `<target>` to `<newValue>`.Supported types : int, float, double, boolean(may fail to be set now),String, Vec3d(use "," as delimiter between components).

##### `/entitylog sub <target>` 

Start recording the Motion, position, and listened fields of `<target>` every tick and save them to a CSV file. Note that some of the records will temporarily be saved to a buffer rather than being written to the file immediately, `/entity flush` could be used instead. 
Logs are saved to the entitylog folder in the world folder. 

##### `/entitylog unsub <target>` 

Stop monitoring `<target>` and save the records in the buffer to the disk.

##### `/entitylog listenfield <type> <field>` 

Mark `<field>` 'listened' so that its value will be recorded if any entity containing this field is subscribed by using `/entitylog sub <target>`, execution of this command will restart all recording processes. Currently, `<type>` wouldn't restrict the scope of influence of this command.

##### `/entitylog flush` 

Save the records in the buffer to the disk without stopping recording.

##### `/explode <pos> <power> <fire>` 

Create an explosion with the power of `<power>` at `<pos>`, and create fire if the optional argument `<fire>` is true. The power of explosions can be any single preciseness floating-point number, including Infinities and even `NaN`.

##### `/messcfg` 

Display the version and current config of the mod.

##### `/messcfg <option>` 

Get the current value of `<option>` and related helping information about it.

##### `/messcfg <option> <value>` 

Set the value of `<option>` to `<value>`. See the next section of the document.

##### `/messcfg reloadConfig` 

Update options from `mcwmem.prop`. 

##### `/modify <targets> <key> <val>` 

Change the value `<key>` in the entities with to `<val>`. Much simpler than using `/entityfield`. 

##### `/modify <target> remove` 

Remove `<target>` from the world. 

##### `/moventity <targets> <delta> entity self|piston|shulkerBox|player|shulker` 

Move the entity using `Entity.move()`. The displacement  is determined by `<delta>`. Usually, "self" should be used as the last argument. After the execution, the actual displacement of the entity is outputted.

##### `/moventity <targets> <delta> projectile`

Move the entity in the way projectile entities moves. The distance is determined by `<delta>`. The command seems to be buggy now.

##### `/poi get <pos>` 

Get the type of the POI at `<pos>`. 

##### `/poi getDistanceToNearestOccupied <pos>` 

Get the distance (Maybe the Manhattan distance, and the unit may be a subchunk) to the nearest working station.

##### `/poi scan <center> <radius> <type>` 

Find POIs with the given type in a sphere whose center and radius are given in the command.

##### `/poi scanCobic <corner1> <corner2> <type>` 

Find POIs with the given type in a Cube whose two opposite corners are given in the command. 

##### `/poi set <pos> <type> <replace>` 

Set the POI(Point of Interest) at `<pos>`to `<type>` if there is not a POI at `<pos>` or `<replace>` is true. 

##### `/raycast blocks <from> <to> [visual]` 

Check if the direction-ed segment whose two vertexes are given in the command is blocked by any block, just like the collision checking of projectiles and the raycasts in the calculations of exposure of explosions. After execution, the coordination of checked blocks will be output (there may be duplication), and if the line was blocked, the coordination of the block that blocked the line, the face that blocked the line, and the coordination of the point where the line was blocked is output. If visual is present, the process of the checking will be visualized, that is, all grids which checked blocks are in is displayed in light green, the colliding shape of the block which blocked the line is displayed in orange, while the grid the block is in is displayed in purple, the part of the unblocked line is displayed in magenta while the blocked part is displayed in red.

Here is an example: 

![1650340758353](O:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\1650340758353.png)

##### `/raycast entities <from> <to> <expand> <excludeSender> [visual]` 

Check if the direction-ed line segment whose two vertexes are given in the command is blocked by any entity, just like the collision checking of projectiles. After the execution, if the line was blocked, the type or the custom name of the entity which blocked the line and the coordination of the point where the line was blocked will be output. The argument `<expand>` determines the range of checking, which should be one-half of the width of the bounding box of the projectile add 1 in projectile collision checking simulations.

Example: 

![1650341159537](O:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\1650341159537.png)

##### `/repeat <times> <feedbacks> ...` 

Repeat executing a command for given times, the argument can be used to indicate if the feedback of the command is output.

##### `/rng world setSeed <seed>` 

Get the current seed of the RNG of the dimension. 

##### `/rng world next int <bounds>` 

Get the next integer in the range [0, bounds) generated by the RNG of the dimension.

##### `/rng world next int|float|double|boolean|gaussian` 

Get the next value generated by the RNG of the dimension.

##### `/rng <target> ...` 

Do something on the RNG of `<target>` (some entities), just like the last two commands. 

##### `/setexplosionblock <blockState> <fireState>` 

Make explosions place `<blockState>` instead of air, `<fireState>` instead of fire. 

##### `/tileentity get <pos>` 

Get the information of the block entity at `<pos>`.

##### `/tileentity set <pos> <type> <tag>` 

Set the block entity at `<pos>` to `<type>`. Optionally, you can specify a `<tag>` as the initial data. (It may fail to execute when the block at `<pos>` is not suitable.) 

##### `/tileentity remove <pos>` 

Remove the block entity at <pos>.In the current version of the mod, if a block needs a block entity, the block entity will be reset after removing(that is a bug). 