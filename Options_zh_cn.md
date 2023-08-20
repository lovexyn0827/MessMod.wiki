# 选项

以下选项均通过`/messcfg`命令设置，格式均为`/messcfg <选项名> <值>`，如启用实体碰撞箱显示可使用`/messcfg serverSyncedBox true`

##### `accessingPathInitStrategy`

共有3种初始化策略： 

- 旧版本模式：每个Accessing Path只在第一次被使用时进行初始化，然后这一结果用于访问后续的所有输入对象 
- 标准模式：Accessing Path会对每个不同对象进行初始化，然后结果会被缓存直到相应对象被清理。
- 严格模式：Accessing Path每次被使用时都会重新进行初始化。

可能取值：

- `LEGACY`
- `STANDARD`
- `STRICT`

默认值：`STANDARD`

##### `allowSelectingDeadEntities`

允许目标选择器`@e`选中死亡的实体

可能取值：`true`或`false`

默认值：`false`

##### `allowTargetingSpecialEntities`

允许玩家将光标对准物品、雪球和箭矢等实体以获取相应的指令建议

可能取值：`true`或`false`

默认值：`false`

##### `antiHostCheating`

对局域网游戏的房主启用反作弊

可能取值：`true`或`false`

默认值：`false`

##### `attackableTnt`

TNT可以被玩家的攻击杀死

可能取值：`true`或`false`

默认值：`false`

##### `blameThreshold`

事件原因可以被相信并记录时的最小置信度。不要将其设为`IMPOSSIBLE`。

可能取值：

- `IMPOSSIBLE`
- `UNLIKELY`
- `POSSIBLE`
- `PROBABLE`
- `DEFINITE`

默认值：`POSSIBLE`

##### `blamingMode`

指定区块加载等事件的原因的记录方式。

- `DISABLED`：完全禁用原因记录。
- `SIMPLE_TRACE`：记录事件发生位置的堆栈踪迹而不进行反混淆。
- `DEOBFUSCATED_TRACE`：记录反混淆后的堆栈踪迹。输出质量最好，但会增大日志文件大小与性能开销。
- `ANALYZED`：使用堆栈踪迹计算出几个标签。这时日志文件会明显减小，但性能消耗却可能更大。

可能取值：

- `DISABLED`
- `SIMPLE_TRACE`
- `DEOBFUSCATED_TRACE`
- `ANALYZED`

默认值：`DISABLED`

##### `blockInfoRendererUpdateInFrozenTicks`

游戏运算被地毯端中/tick指令暂停时方块信息渲染器的行为

可能取值：

- `NORMALLY`
- `PAUSE`
- `NO_REMOVAL`

默认值：`NORMALLY`

##### `blockPlacementHistory`

记录玩家最近放置的方块用于撤销/重做。如果期间方块被玩家以外的事物更改，那么撤销操作可能会引起不可预料的后果。

可能取值：`true`或`false`

默认值：`false`

##### `blockShapeToBeRendered`

选项`renderBlockShape`为`true`时被渲染的方块轮廓类型。`COLLIDER`对应方块的碰撞箱，`OUTLINE`对应方块在玩家对准时显示的边界。详见Github中Wiki。

可能取值：

- `OUTLINE`
- `SIDES`
- `VISUAL`
- `RAYCAST`
- `COLLISION`

默认值：`COLLISION`

##### `chunkLoadingInfoRenderRadius`

区块加载状态显示半径，以区块计。

可能取值：任意非负整数

默认值：`4`

##### `chunkLoadingInfoRenderer`

手持鹦鹉螺壳时显示区块加载状态。可能会被移至区块加载小地图（ChunkMap）中。

可能取值：`true`或`false`

默认值：`false`

##### `chunkLogAutoArchiving`

自动存档一个会话内产生的区块行为记录，存档文件可在`世界文件夹/chunklog/archives`找到

可能取值：`true`或`false`

默认值：`true`

##### `commandExecutionRequirment`

该Mod中定义的命令是否需要OP权限。

可能取值：`true`或`false`

默认值：`false`

##### `craftingTableBUD`

监听工作台收到的方块更新。

可能取值：`true`或`false`

默认值：`false`

##### `creativeUpwardsSpeed`

调节创造模式下玩家向上飞行（加）速度大小。

可能取值：任意正实数

默认值：`0.05`

##### `debugStickSkipsInvaildState`

防止调试棒将方块调整到非法状态。目前这个选项在一些情况下不能正常工作，例如调整铁轨的shape属性时仍可以将其调整到非法状态使其掉落。

可能取值：`true`或`false`

默认值：`false`

##### `dedicatedServerCommands`

在单人游戏中启用专用于服务器的指令

可能取值：`true`或`false`

默认值：`false`

##### `disableChunkLoadingCheckInCommands`

禁用指令中对方块是否被加载的检查

可能取值：`true`或`false`

默认值：`false`

##### `disableEnchantCommandRestriction`

移除`/enchant`中对附魔等级与附魔兼容性的检查

可能取值：`true`或`false`

默认值：`false`

##### `disableExplosionExposureCalculation`

禁用爆炸接触率计算以缩短堆叠TNT的爆炸卡顿时间。这会使方块无法防止其后方实体被爆炸影响。
在安装Lithium后可能不能正常工作。

可能取值：`true`或`false`

默认值：`false`

##### `disableProjectileRandomness`

取消弹射物的随机速度，用于部分测试，不过不要忘记关闭。

可能取值：`true`或`false`

默认值：`false`

##### `enabledTools`

启用或禁用工具物品。

- 骨头：`/tick step <骨头数目>` 
- 红砖：`/tick freeze` 
- 下界合金锭：`/kill @e[type!=player]`

可能取值：`true`或`false`

默认值：`false`

##### `endEyeTeleport`

在使用末影之眼时将玩家传送到玩家注视的地方。

可能取值：`true`或`false`

默认值：`false`

##### `entityExplosionInfluence`

爆炸影响到实体时在聊天栏输出实体被影响的情况。在测试TNT复制阵列时请禁用该选项，否则游戏可能会被卡死。
与Lithium不兼容。

可能取值：`true`或`false`

默认值：`false`

##### `entityExplosionRaysLifetime`

设置实体爆炸射线的显示时长，单位为刻。

可能取值：任意整数

默认值：`300`

##### `entityExplosionRaysVisiblity`

启用或禁用实体爆炸射线渲染。在测试TNT复制阵列时请禁用该选项，否则游戏可能会被卡死。

可能取值：`true`或`false`

默认值：`false`

##### `entityLogAutoArchiving`

自动存档一个会话内产生的实体数据记录，存档文件可在`世界文件夹/entitylog/archives`找到

可能取值：`true`或`false`

默认值：`true`

##### `fillHistory`

记录`/fill`产生的方块变更以便在将来撤销或重做

可能取值：`true`或`false`

默认值：`false`

##### `fletchingTablePulseDetectingMode`

指定被记录的脉冲类型

可能取值：

- `POSITIVE`
- `NEGATIVE`
- `BOTH`

默认值：`POSITIVE`

##### `fletchingTablePulseDetector`

记录制箭台接收到的红石脉冲的长度

可能取值：`true`或`false`

默认值：`false`

##### `generateChunkGrid`

在地表生层一层玻璃来标记区块

可能取值：`true`或`false`

默认值：`false`

##### `getEntityRangeExpansion`

在原版的`getEntity()`方法中，只有与给定AABB的切比雪夫距离小于2m的区段中的实体会被“看到” ，有时这会导致一些较大实体与外界的交互出现问题。将该选项改为一个较大值可以修复这一Bug。

可能取值：任意正实数

默认值：`2.0`

##### `hideSurvivalSaves`

隐藏可能的生存存档以防止其被意外地打开。只能在全局范围内设置。

可能取值：`true`或`false`

默认值：`false`

##### `hotbarLength`

物品栏可包含的物品堆叠数量。目前该功能并未完全完成，如物品栏的保存等特性暂不可用。

可能取值：1至36间的一个整数（含两端）

默认值：`9`

##### `hudAlignMode`

设置实体信息HUD的位置。

可能取值：

- `TOP_LEFT`
- `TOP_RIGHT`
- `BOTTIM_LEFT`
- `BOTTOM_RIGHT`

默认值：`TOP_RIGHT`

##### `hudStyles`

HUD的渲染样式, 包括了下面的零个至多个标志: 

- B：渲染背景
- L：左对齐行标题并右对齐数据
- R：将行标题改为红色

可能取值：任意字符串

默认值：`(BL)^2/(mR)`

##### `hudTextSize`

调节HUD字体大小。

可能取值：任意正实数

默认值：`1.0`

##### `interactableB36`

允许玩家破坏36号方块或对准它放置物品

可能取值：`true`或`false`

默认值：`false`

##### `language`

该Mod的主要语言

可能取值：

- `-FOLLOW_SYSTEM_SETTINGS-`
- `zh_cn`
- `zh_cn_FORCELOAD`
- `en_us`
- `en_us_FORCELOAD`

默认值：`-FOLLOW_SYSTEM_SETTINGS-`

##### `maxClientTicksPerFrame`

FPS低于20时每帧客户端可以运行多少个游戏刻

可能取值：任意正整数

默认值：`10`

##### `maxEndEyeTpRadius`

设置endEyeTeleport功能的最远传送距离。

可能取值：任意正实数

默认值：`180`

##### `minecartPlacementOnNonRailBlocks`

允许玩家在地面上直接放置矿车。

可能取值：`true`或`false`

默认值：`false`

##### `mobFastKill`

在生物被`/kill`杀死时被直接移除而非承受伤害。

可能取值：`true`或`false`

默认值：`false`

##### `optimizedEntityPushing`

跳过不会被推动的实体的挤压运算。实体挤压伤害会被影响。

可能取值：`true`或`false`

默认值：`false`

##### `projectileChunkLoading`

允许弹射物在其运算过程中自动加载区块，在制作珍珠炮时可能会有所帮助。注意该功能可能会在弹射物以极高的速度飞行时造成极大的卡顿。

可能取值：`true`或`false`

默认值：`false`

##### `projectileChunkLoadingPermanence`

弹射物在`projectileChunkLoading`启用时永久加载区块。

可能取值：`true`或`false`

默认值：`false`

##### `projectileChunkLoadingRange`

`projectileChunkLoading`功能中创建的强加载范围半径。

可能取值：任意非负整数

默认值：`3`

##### `projectileRandomnessScale`

弹射物随机性大小

可能取值：任意实数

默认值：`1.0`

##### `quickMobMounting`

潜行时用刷怪蛋向载具中放置生物

可能取值：`true`或`false`

默认值：`false`

##### `railNoAutoConnection`

防止铁轨的形态被邻近的铁轨影响。

可能取值：`true`或`false`

默认值：`false`

##### `rejectChunkTicket`

防止区块被以某种形式加载。

可能取值：`[]`（空列表）或一个`a,b,c`形式的列表，包含一些下方的一些项目：

- `start`
- `dragon`
- `player`
- `forced`
- `light`
- `portal`
- `post_teleport`
- `unknown`

默认值：`[]`

##### `renderBlockShape`

方块轮廓渲染。

可能取值：`true`或`false`

默认值：`false`

##### `renderFluidShape`

流体轮廓、高度和流向向量渲染。

可能取值：`true`或`false`

默认值：`false`

##### `renderRedstoneGateInfo`

显示玩家注视的红石中继器或红石比较器的信号等级。

可能取值：`true`或`false`

默认值：`false`

##### `serverSyncedBox`

服务端碰撞箱显示。

可能取值：`true`或`false`

默认值：`false`

##### `serverSyncedBoxRenderRange`

服务端碰撞箱的渲染范围（以m为单位的切比雪夫距离）。任何非负值会被认为是无穷大。

可能取值：任意实数

默认值：`-1`

##### `skipUnloadedChunkInRaycasting`

忽略未加载区块中的潜在碰撞，可以降低远距离raycast的卡顿。

可能取值：`true`或`false`

默认值：`false`

##### `skippedGenerationStages`

跳过一些世界生成阶段。不支持跳过`biome`和`full`，它们的缺失会使服务端崩溃。

可能取值：`[]`（空列表）或一个`a,b,c`形式的列表，包含一些下方的一些项目或`...`：

- `empty`
- `structure_starts`
- `structure_references`
- `noise`
- `surface`
- `carvers`
- `liquid_carvers`
- `features`
- `light`
- `spawn`
- `heightmaps`

默认值：`[]`

##### `stableHudLocation`

使HUD的位置在数据长度频繁变化是更加稳定。

可能取值：`true`或`false`

默认值：`true`

##### `strictAccessingPathParsing`

解释阶段严格检查Accessing Path。目前这一严格检查系统尚未完善，不建议启用该选项。

可能取值：`true`或`false`

默认值：`false`

##### `superSuperSecretSetting`

wlujkgfdhlqcmyfdhj...千万不要打开！

可能取值：`true`或`false`

默认值：`false`

##### `tntChunkLoading`

允许TNT实体在其运算过程中自动加载区块

可能取值：`true`或`false`

默认值：`false`

##### `tntChunkLoadingPermanence`

TNT在`tntChunkLoading`启用时永久加载区块。

可能取值：`true`或`false`

默认值：`false`

##### `tntChunkLoadingRange`

设置`tntChunkLoading`功能中创建的强加载范围的半径。

可能取值：任意非负整数

默认值：`3`

##### `vanillaDebugRenderers`

启用一些原版调试渲染器。

可能取值：`[]`（空列表）或一个`a,b,c`形式的列表，包含一些下方的一些项目：

- `pathfindingDebugRenderer`
- `waterDebugRenderer`
- `chunkBorderDebugRenderer`
- `heightmapDebugRenderer`
- `collisionDebugRenderer`
- `neighborUpdateDebugRenderer`
- `caveDebugRenderer`
- `structureDebugRenderer`
- `skyLightDebugRenderer`
- `worldGenAttemptDebugRenderer`
- `blockOutlineDebugRenderer`
- `chunkLoadingDebugRenderer`
- `villageDebugRenderer`
- `villageSectionsDebugRenderer`
- `beeDebugRenderer`
- `raidCenterDebugRenderer`
- `goalSelectorDebugRenderer`
- `gameTestDebugRenderer`

默认值：`[]`