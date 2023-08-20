# Renderers

## Entity information HUD

![](media/HUD-demo.png)

There are four types of entity information HUD, that is: 

- Targeted entity information HUD
- Server-side player information HUD
- Client-side player information HUD
- Entity information sidebar

By default, the data in the HUDs is updated every tick, to be exact, for the client-side player information HUD, the data update is performed at the end of the `MinecraftClient.tick()` method, and for the other two HUDs, the update is performed at the end of `MinecraftServer.tick()`. It is also possible to use `/hud` to add custom lines with a configurable updating phase to the HUDs.

Entity information sidebar is a HUD binding with a concrete field of a specified entity. You may add lines to the sidebar with command `/entitysidebar`, where specifing a time to update the sidebar and using accessing paths are also supported.

#### Key Binds

**F3 + E**: Toggle the targeted entity information HUD.

**F3 + M**: Toggle the client-side player information HUD. The key bind conflicts with the default configurationof Liteschema, so setting it to another key manually is required.

**F3 + S**: Toggle the server-side player information HUD.

#### Predefined Data

**`Header line`**: Include the ID(equals to the number of Entity instances created before the entity is loaded), name(custom name or the type in /summon), and age(ticks since the entity is loaded).  

**`Pos`**: The position of the entity.

**`Motion`**: The value of field motion (MCP), velocity(Yarn), or deltaMovement (Offical) in the entity's object. 

**`Delta`**: The distance the entity moved in the last update. It can be treated as velocity.

**`Yaw, Pitch`**: Nothing, but the facing of the entity.

**`Fall Distance`**: The distance the entity has fallen since the entity left the ground, but may be influenced by various factors like updating in lava.

**`General State`**: Some boolean states that all are available in all entities. More information can be found below.

**`Living State`**: Some boolean states that only exist in LivingEntity. More information can be found below.

**`Health`**: LivingEntity(including players, armor stands, and mobs)'s health.

**`Forward, Sideways, Upward`**: Some values related to mob's AI or player's input.

**`Speed`**: Two values representing how fast a LivingEntity moves.

**`Fuse`**: The length of a TNT's fuse, or the number of ticks before the explosion.

**`Power`**: The acceleration of a fireball. Note: A fireball has a drag of 0.05gt^-1, so the fireball won't accelerate forever.

**`Velocity Decay`**: The value of a boat's drag, which can be a different value when the boat is on different grounds. 

#### Shorten States

##### General

**`Gl`**: Rendered with a glowing outline.

**`Inv`**: Won't be affected by most damages.

**`Col`**: Can collide with blocks and other entities than has the state.

**`NG`**: Won't be influenced by gravity.

**`HC`**: Collided with a block horizontally.

**`VC`**: Collided with a block vertically.

**`Wet`**: Some parts of the entity are in the water.

**`Sbm`**: The entity is seen as fully submerged in water by the game. 

**`Sp`**: Sprinting.

**`Sn`**: Sneaking. 

**`De`**: Descending (like sneaking).

**`Sw`**: Swimming.

**`Og`**: On the ground.

##### Living Entity Only

**`Hurt`**: Represents the entity has taken any damage(including 0 and negative amounts) in the last tick.  

**`Fly`**: The entity is fall flying, using an elytra.

**`Slp`**: The entity is sleeping.

**`Dead`**: The entity's health is zero or lower, meaning the entity is dead. 

#### Listened Fields

<font color=#FF0000>**[WIP]**</font>

## Explosion rays

It renders the lines between the center of an explosion and some chosen points in the hitbox of entities affected by the explosion, which determines how much damage the entities will take, how much the velocity of the entity will change, etc. 

![](media/explosion-ray-demo.png)

## Server-side hitboxes

A tool which lets you know where entities actually are.

Don't always believe the rendered entity or the hitboxes provided by F3 + B because they are adjusted by the client to make movements smoother and don't "keep up with" the server-side when the entity is moving. The faster the entity is moving, the more significant problem will be. For example, TNT entities that have just come out from a cannon could fly at a very high speed, usually more than 50 meters per gametick, then the distance between the rendered TNT entities and the real ones could be more than tens of meters.

Sometimes vanilla hitboxes of TNT entities could even be missing if the server has experienced a very long tick but the client hasn't. Maybe you have tried to fill 10000 TNTs and then ignite one of them, then, after the great FPS drop, you may see the explosions come from nothing but the air. But actually, on the server, the TNTs did exist in the place where their explosions take place.

In one word, the rendering glitch is happing everywhere in Minecraft. In most situations, the glitch doesn't matter at all, but in redstone machine making, especially in TNT compressors designing, it could be quite annoying. When you try to place a block when the ticking is frozen, the attempt may be refused by the server for seemingly no reason, because a TNT entity is there but it is rendered a few blocks away. Or even worse, if the TNT duplicator array is so large that a single server-side tick can take seconds to complete, the TNT may lose synchronization and be removed by the client earlier than supposed, you may see TNTs fall straight and then disappear, and then, explosions come from nothing.

![](media/server-synced-box-demo-0.png)

![](media/server-synced-box-demo-1.png)

## Data of fluid blocks

Display the bounding box, height, level, and a vector describing the flowing direction of the targeted fluid block.

![](media/fluid-info-demo.png)

## Bounding boxes of blocks

Display the bounding box of the targeted block.

![](media/block-box-demo.png)

There are five types of bounding boxes (or block shapes) of blocks, they are: 

- OUTLINE shape, the same as the vanilla bounding box displayed when a block is targeted. Used to determine which block the player is looking at.
- COLLISION shape, the one used in collision checks and movement restrictions.
- SIDES shape, used in calculations like if a button can stay on the upper surface of a block. Most blocks have a SIDES shape that is exactly the same as the collision shape, but there are three exceptions:

  - Leave, SIDES shapes of them are empty;

  - Snow layers, their SIDES shapes are the same as their OUTLINE shapes;

  - Soul sand, their SIDES shape is a full one block by one block by one block cube.
- VISUAL shape, just used in rendering. Most blocks have a VISUAL Shape that is exactly the same as the collision shape, but there are five exceptions:
  - Fence, their VISUAL shapes are the same as their OUTLINE shape;
  - Snow layers, their VISUAL shapes are the same as their OUTLINE shapes, too;
  - Soul sand, their VISUAL shapes are full one block by one block by one block cube;
  - Glass pane, their VISUAL shapes are empty;
  - Grass, their VISUAL shapes are empty, too.
- RAYCAST shape, used in raycasts to perform some extra checks for an unknown purpose. Only hoppers, cauldrons, composters, and scaffoldings have a non-empty RAYCAST shape.

You can select which bounding box to be displayed via setting option `blockInfoRendererUpdateInFrozenTicks`, but note that when the SIDES shape or RAYCAST shape is selected, the renderer may work wrongly because the block shape used in determining which block is targeted is not the same as the rendered one.

## The output level of redstone gates

Display the redstone signal level of the targeted redstone gate (i.e. repeaters and comparators).

![](media/redstone-gate-demo.png)

If there is no redstone dust in a comparator chain, it is not so easy to check the output of comparators, especially when the arrangement of the wire is complicated, so this tool was introduced.

## Chunk loading states

Display the loading state of chunks. Entity processing chunks, lazy load chunks and other chunks have a cube, with a color of red, green and grey, displayed on the top of its center. Requires enabling `chunkLoadingInfoRenderer` and holding a nautilus shell.

![](media/chunk-loading-status.png)