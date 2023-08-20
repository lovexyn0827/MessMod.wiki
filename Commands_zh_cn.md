# 命令

参数名称用尖括号括住，方括号中为可选部分。

### Accessing Path设置

##### `/accessingpath compile <name> <inputType>`

将名为`<name>`的自定义节点编译为字节码以提高执行效率。目前该功能可能存在一些问题。

##### `/accessingpath defineNode <name> <temproary> <backend>`

将`<backend>`指定的Accessing Path定义为一个名为`<name>`的自定义Accessing Path节点。如果 `<temproary>`属性为`false`， 该自定义节点会被存储到存档文件夹中。

##### `/accessingpath list`

获取自定义节点列表。

##### `/accessingpath undefineNode <name>`

删除名为`<name>`的自定义节点。

### 实体计数

##### `/countentities [<selector>]`

获取可由`<selector>`选取的实体的数量。

##### `/countentities <selector> <stackedWith>`

获取可由`<selector>`选取且坐标与实体`<stackedWith>`完全相同的实体的数量。

##### `/countentities <selector> <stackedWith> <maxDistanceVec>`

获取可由`<selector>`选取且坐标与实体`<stackedWith>`的坐标的向量差各轴分量均小于`<maxDistanceVec>`对应轴上分量的实体的数量。

##### `/countentities <selector> <stackedWith> <maxDistance>`

获取可由`<selector>`选取且坐标与实体`<stackedWith>`的坐标间距离小于`<maxDistance>`的实体的数量。

### 方块状态校验

##### `/ensure <pos>`

获取`<pos>`处的方块以及方块实体（若有）信息，用以确认某个方块是否存在渲染错误或是幽灵方块。

### 实体行为设置

##### `/entityconfig <targets> enableStepHeight|disableStepHeight`

允许或禁止`<targets>`指定的实体直接走上方块。  

##### `/entityconfig localPlayer enableStepHeight|disableStepHeight`

允许或禁止客户端玩家直接走上方块。  

### 实体字段读写

##### `/entityfield <target> get <fieldName> [<path>]`

获取`<target>`指定的实体的对象中名为`<fieldName>`的字段，可以指定Accessing Path。如果没有加载混淆映射表，此处的名称是类似于`field_827`的intermediary names，需要人工查阅以便理解。  

##### `/entityfield <target> listAvailableFields`

获取`<target>`指定的实体的对象中所有字段的名称列表。  

##### `/entityfield <target> set <fieldName> <newValue> [<path>]`

将`<target>`指定的实体的对象中名为`<fieldName>`的字段的值设为`<newValue>`。支持的类型与相应的格式与Accessing Path字面值相似。 也可以给出一个AccessingPath来使新值写入到对应字段中的某个具体位置。

### 实体信息记录

##### `/entitylog sub <target> [<policy>]`

开始监视`<target>`所指定的实体并将其每一游戏刻的坐标与Motion以及被监视的字段存储到一个CSV表格文件中。注意部分记录会被临时保存到一个缓冲区而不是立即写入到文件当中，可以使用`/entitylog flush`将那些内容立即写入。

记录文件会被保存到世界文件夹中的`entitylog`文件夹中，文件名格式类似：

`2023-08-19_17-12-21@12-C-villager.csv`

其中“@”前为开始记录的时间，此后分别是实体数字ID、记录时机（“C”、“S”与“M”分别对应客户端，服务段与两端共存）和实体名称或者是类型ID。

也可以在参数`<policy>`指定一个存储策略，可能的取值与含义如下：

- `SERVER_ONLY`：只存储服务端的运算中记录的数据；
- `CLIENT_ONLY`：只存储客户端的运算中记录的数据；
- `SEPARATED`：同时记录服务端与客户端产生的数据，并存储到两个文件中；
- `MIXED`：同时记录服务端与客户端产生的数据，并存储到一个文件中（不推荐使用）。

##### `/entitylog unsub <target>`

停止监视`<target>`所指定的实体并将缓冲区中内容立即写入到文件。在停止后重新开始对一个实体监视会重新创建一个日志文件而非继续原文件。

##### `/entitylog listenField <type> <field> [<name> [<path>]]`

监视指定的实体的一个字段，可指定自定义名称和AccessingPath。`<type>`暂时不会将该指令的影响范围限制到其对应的实体类型。

执行该指令会使当前所有对特定实体的监视重新开始。

##### `/entitylog flush`

将缓冲区中内容立即写入到文件而不停止监视。

##### `/entitylog stopListenField <field>`

停止监视一个字段。

##### `/entitylog listListenedFields`

列出被监听的所有字段。

##### `/entitylog autoSub <entityType>`

开始自动监视某一类型的实体。被监视实体的存储策略与默认存储策略相同。

##### `/entitylog stopAutoSub <entityType>`

停止自动监视某一类型的实体。

##### `/entitylog autoSubName <name>`

开始自动监视名为`<name>`所指定名称的实体。被监视实体的存储策略与默认存储策略相同。

##### `/entitylog stopAutoSubName <name>`

停止自动监视名为`<name>`所指定名称的实体。

##### `/entitylog countLoggedEntities`

获取目前正在被记录数据的实体数目。

##### `/entitylog setDefaultStoragePolicy <policy>`

设置默认的存储策略，未设置时为`SERVER_ONLY`。

### 实体信息侧边栏

##### `/entitysidebar add <target> <field> <name> [<whereToUpdate> [<path>]]`

向实体信息侧边栏中增加由实体`<target>`提供的一行信息，可以指定更新时机和AccessingPath。

支持的服务端更新时机（按时间排序）：

- `WEATHER_CYCLE`：天气和时间运算开始时；
- `CHUNK`：区块加载卸载和区块刻运算开始时；
- `SCHEDULED_TICK`：计划刻运算开始时；
- `VILLAGE`：袭击运算开始时；
- `BLOCK_EVENT`：方块事件运算开始时；
- `ENTITY`：实体运算开始时；
- `TILE_ENTITY`：方块实体运算开始时；
- `TICKED_ALL_WORLDS`：所有维度运算完成且玩家输入等异步处理未开始时；
- `SERVER_TASKS`：玩家输入等异步处理开始时；
- `REST`：异步处理结束时。

支持的客户端更新时机（按时间排序）：

- `CLIENT_TICK_START`：客户端游戏刻运算开始时；
- `CLIENT_TICK_END`：客户端游戏刻运算结束时。

##### `/entitysidebar remove <name>`

从实体信息侧边栏中移除一行。

### 产生爆炸

##### `/explode <pos> <power> [<fire>]`

在`<pos>`处产生一个威力为`<power>`的爆炸，可以指定`<fire>`为`true`使爆炸生成火焰。爆炸威力可以是任意单精度浮点数，包括无穷大甚至NaN。

### 导出区域为存档

##### `/exportsave addComponent <comp>`

添加一个将被保存的存档组件。可用的组件类型有：

- `REGION`：区域文件，包括方块、方块实体与实体（仅1.16）等；

- `POI`：POI数据；
- `ENTITY`：实体数据（仅1.17及以上）；
- `RAID`：袭击数据；
- `MAP_LOCAL`：与选区相交的地图数据；
- `MAP_OTHER`：与选区不相交的地图数据；
- `ICON`：存档图标；
- `ADVANCEMENTS_SELF`：导出者（若导出者不是玩家，则可以为所有玩家）的进度信息；
- `ADVANCEMENT_OTHER`：导出者以外玩家的进度信息；
- `PLAYER_SELF`：导出者（若导出者不是玩家，则可以为所有玩家）的玩家数据；
- `PLAYER_OTHER`：导出者以外玩家的玩家数据；
- `STAT_SELF`：导出者（若导出者不是玩家，则可以为所有玩家）的统计信息；

- `STAT_OTHER`：导出者以外玩家的统计信息；

- `SCOREBOARD`：记分板数据；
- `FORCE_CHUNKS_LOCAL`：选区内的强制加载区块数据；
- `FORCE_CHUNKS_OTHER`：选取外的强制加载区块数据；
- `DATA_COMMAND_STORAGE`：`/data`指令数据存储；
- `CARPET`：Carpet配置文件；
- `MESSMOD`：MessMod配置文件与自定义节点信息。

也可以使用类似于DOS文件名通配符的格式选取多个项目。

##### `/exportsave addRegion <name> <corner1> <corner2> <dimension>`

添加一个选区，选取的区域会被按区块对齐以便保存。

##### ` /exportsave deleteRegion <name>`

删除一个选区。

##### `/exportsave export <name> <worldgen>`

开始导出存档，导出的存档会保存在`存档文件夹/exported_saves`下。

##### `/exportsave listComponents`

获取目前准备导出的所有存档组件。

##### `/exportsave listRegions`

获取已创建的所有选区。

##### `/exportsave preview <name> <ticks>`

预览一个选区，显示时长由`<ticks>`指定。

##### `/exportsave removeComponent <comp>`

排除一个存档组件。

##### `/exportsave reset`

恢复至初始状态。

### 冻结实体运算

##### `/freezentity freeze|resume <entities>`

冻结或恢复被选中的实体的运算。此命令现已弃用，建议改用`/lazyload`模拟弱加载区块。

### HUD配置

##### `/hud subField target <entityType> <field> [<name> [<path>]]`

向目标实体信息HUD加入一个被监听字段，可指定自定义名称和AccessingPath。实体类型参数目前除参与提供对field参数的建议和获取对应字段（Field实例）外无其他作用。

##### `/hud subField client|server <field> [<name> [<path>]]`

向客户端或服务端玩家信息HUD加入一个被监听字段，可指定自定义名称和AccessingPath。

##### `/hud unsubField target|client|server <name>`

从一个HUD中移除一个字段监听项。

##### `/hud setHudTarget <profile>`

设置多人环境下服务端玩家信息HUD和目标实体信息HUD的数据获取中所用的玩家。

##### `/hud listFields target|client|server`

获取一个HUD中的自定义字段。

### 制造卡顿

##### `/lag nanoseconds [<thread>]`

让游戏的某一线程`<thread>`卡死`<nonoseconds>`纳秒，可用于某些测试。如未指定线程则卡死服务端线程。

### 模拟弱加载区块

##### `/lazyload add <corner1>`

将方块坐标`<corner1>`所在的区块标记为弱加载。标记后区块中的实体将不会被运算。

##### `/lazyload remove <corner1>`

移除方块坐标`<corner1>`所在的区块的弱加载标记。

##### `/lazyload add <corner1> <corner2>`

将以方块坐标`<corner1>`所在的区块和方块坐标`<corner2>`所在的区块为两个相对顶点的矩形区域中区块标记为弱加载。

##### `/lazyload remove <corner1> <corner2>`

移除以方块坐标`<corner1>`所在的区块和方块坐标`<corner2>`所在的区块为两个相对顶点的矩形区域中区块的弱加载标记。

### 记录区块行为

##### ` /logchunkbehavior listSubscribed`

获取监听的区块加载事件列表。

##### `/logchunkbehavior start`

开始监听区块事件。记录的信息会被写入`世界文件夹/chunklog`下的一个CSV文件中。

文件中7列数据的意义如下：

- `Event`：事件的名称；
- `Pos`：对应的区块坐标；
- `Dimension`：事件发生的维度ID；
- `GameTime`：事件发生的游戏内时间（以游戏刻计）；
- `RealTime`：事件发生的真实时间（以纳秒计，具体起点未定义）；
- `Thread`：事件发生的线程，其中“Server Thread”为服务端主线程；
- `Cause`：事件发生的原因；
- `Addition`：事件的附加信息。

##### `/logchunkbehavior stop`

停止监听区块事件。

##### `/logchunkbehavior subscribe <events>`

关注一个区块事件。支持的区块事件列表：

- `LOADING`：开始加载区块；
- `UNLOADING`：开始卸载区块；
- `GENERATION`：开始或继续生成区块；
- `UPGARDE`：开始一个区块生成阶段；
- `END_LOADING`：一个区块加载完成；
- `END_UNLOADING`：一个区块卸载完成；
- `END_GENERATION`：一个区块生成完成或暂停；
- `END_UPGARDE`：一个区块的一个生成阶段完成；
- `SCHEDULER_LOADING`：计划加载一个区块；
- `SCHEDULER_UNLOADING`：计划卸载一个区块；
- `SCHEDULER_GENERATION`：计划生成一个区块；
- `SCHEDULER_UPGARDE`：计划开始一个区块生成阶段；
- `TICKET_ADDITION`：添加区块加载票；
- `TICKET_REMOVAL`：移除区块加载票（不含过期）。

也可以使用类似于DOS文件名通配符的格式选取多个项目。

##### `/logchunkbehavior unsubscribe <events>`

取消关注一个区块事件。

### 监视活塞推动实体

##### `/logmovement sub <target>`

监听实体受活塞，潜影盒以及潜影贝的推动影响的情况。

##### `/logmovement unsub <target>`

停止监听实体受推动影响的情况。

##### `/logpacket sub|unsub <type>`

监听|取消监听客户端和服务端之间传输的数据包。因为一些原因，结果只会被输出到日志中。

### MessMod配置

##### `/messcfg`

获取当前Mod版本和配置情况。  

##### `/messcfg reloadConfig`

从`mcwmem.prop`获取最新的配置信息。

##### `/messcfg setGlobal <option> <value>`

将选项`<option>`的对于新打开的存档的默认值及当前存档的局部取值设为`<value>`。

##### `/messcfg <option>`

查看选项`<option>`的值以及相关帮助信息。

##### `/messcfg <option> <value>`

在当前存档范围内将选项`<option>`的值设为`<value>`，详见文档的下一节。

### 修改实体属性

##### `/modify <targets> <key> <val>`

修改`<targets>`指定的实体的属性，是部分`/entityfield`的简便用法。  

##### `/modify <target> remove`

移除`<targets>`指定的实体。  

### 模拟实体移动

##### `/moventity <targets> <delta> entity self|piston|shulkerBox|player|shulker`

使用`Entity.move()`移动`<targets>`指定的实体，距离由`<delta>`指定，通常选择“self”作为最后一个参数。执行完成后输出实际位移。  

##### `/moventity <targets> <delta> projectile`

使用弹射物移动的方式移动`<target>`指定的实体，距离由`<delta>`指定。目前似乎存在一些Bug。

### 为实体命名  

##### `/namentity <entities> <name>`

为选定的实体进行命名。

### 杀死部分实体

##### `/partlykill <entities> <possibility>`

### POI检索

##### `/poi get <pos>`

取`<pos>`处的POI（兴趣点）。 

##### `/poi getDistanceToNearestOccupied <pos>`

返回最近的村民工作站点在某种尺度下的距离（可能是以区段为单位的曼哈顿距离）。

##### `/poi scan <center> <radius> <type>`

寻找以`<center>`为中心，半径为`<radius>`的球中类型为`<type>`的POI，并输出所在方块坐标。

##### `/poi scanCobic <corner1> <corner2> <type>`

寻找给定的两个角落间长方体区域内类型为`<type>`的POI。

##### `/poi set <pos> <type> <replace>`

将`<pos>`处设为`<type>`指定的POI，若已有POI且`<replace>`为false则不会设置。

##### `/poi visualize <center> <radius> <type>` 

可视化到`<center>`的距离在`<radius>`（m）内且类型为`<type>`的POI。

### 模拟Raycast

##### `/raycast blocks <from> <to> [visual]`

检查从`<from>`到`<to>`的有向线段是否被方块阻挡，方式类似于弹射物的碰撞检查和爆炸接触率计算中的raycast。执行后输出检查过的所有方块坐标（会有重复），如果发生了阻挡就输出阻挡线段的方块的坐标及其阻挡线段的面以及交点的坐标，否则输出Missed。如果给出了visual，检查过程会被可视化，即可能检查的方块网格被显示为浅绿色，阻挡线段的方块碰撞箱会被显示橙色，所在网格会被显示为紫色，线段的被阻挡前后的部分分别为青色和红色。

![](https://raw.githubusercontent.com/wiki/lovexyn0827/MessMod/media/raycast-block.png)

##### `/raycast entities <from> <to> <expand> <excludeSender> [visual]`

检查`<from>`到`<to>`的有向线段是否被方块阻挡，方式类似于弹射物的碰撞检查。执行后输出阻挡线段的实体类型（或自定义名称）及其ID和碰撞点坐标，否则输出Missed。`<expand>`可以影响获取实体的范围，模拟弹射物的碰撞检查时可以指定为弹射物碰撞箱宽度的一半加上1。

### 重复执行指令

##### `/repeat <times> <feedbacks> ...`

重复执行某个命令`<times>`次，可以在`<feedback>`中指定是否输出命令的输出。

### 实体骑乘

##### `/ride <passengers> <vehicle> <force>`

让`<passengers>`指定的实体骑乘`<vehicle>`。

### RNG控制

##### `/rng world setSeed <seed>`

设置当前维度的RNG（随机数生成器）种子为`<seed>`。  

##### `/rng world next int <bounds>`

取当前维度的随机数生成器生成的下一个在区间[0,`<bounds>`)内的整数。

##### `/rng world next int|float|double|boolean`

取当前维度的随机数生成器生成的下一个随机数。 

##### `/rng <target> ...`

和前三条命令类似，只是RNG来自`<target>`指定的实体而非该维度。  

### 设置爆炸产生的方块

##### `/setexplosionblock <blockState> [<fireState>]`

使爆炸在破坏方块时放置`<blockState>`指定的方块而不是空气，并将爆炸将要放置的火全部替换成`<fireState>`指定的方块。  

### 方块实体读写

##### `/tileentity get <pos>`

取`<pos>`处的方块实体信息。  

##### `/tileentity set <pos> <type> [<tag>]`

设置`<pos>`处的为`<type>`指定的方块实体。可以指定`<tag>`作为方块实体的初始数据（此时，若`<pos>`处的方块不支持该方块实体，设置会失败）。  

##### `/tileentity remove <pos>`

移除`<pos>`处的方块实体。在目前版本中，如果该处存在一个需要方块实体的方块，在移除后该处方块实体会被该方块重新设置（一个Bug）。  