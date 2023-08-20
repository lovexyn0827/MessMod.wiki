# 渲染器

## 实体信息HUD

![](https://raw.githubusercontent.com/wiki/lovexyn0827/MessMod/media/HUD-demo.png)

现在有四种实体信息HUD可用：

- 目标实体信息HUD
- 服务端玩家信息HUD
- 客户端玩家信息HUD
- 实体信息侧边栏

默认情况下，HUD中的数据在每个游戏刻会更新一次，确切来讲，客户端实体信息HUD数据的更新在`MinecraftClient.tick()` 方法末尾进行，而另外两个HUD的数据在`MinecraftServer.tick()`结尾处更新。也可以使用`/hud`指令为HUD添加自定义字段，并指定字段的更新时机。

实体信息侧边栏是一个与具体实体的具体字段绑定的HUD，由`/entitysidebar`管理，也支持指定更新时机和使用Accessing Path。

### 快捷键

**`F3 + E`**：开关显示当前玩家注视的实体信息的HUD。  

**`F3 + M`**：开关显示客户端玩家信息的HUD。与投影的默认设置冲突，可以手动修改。

**`F3 + S`**：开关显示服务端玩家信息的HUD。

### 内置HUD信息项

首行包含实体ID（等于该实体对象创建前创建的Entity实例总数），名称（`/summon`中使用的实体类型或自定义名称），年龄（实体最近一次被加载后存在的刻数）。 
`Pos`：实体的坐标。 

`Motion`：Entity类中域变量`motion`（MCP），`velocity`（Yarn）或`deltaMovement`（官方）的值,一般接近或等于实体的速度。 

`Delta`：实体上一刻的位移，可视为速度。 

`Yaw,Pitch`：实体的水平方向角和仰角。 

`Fall Distance`：实体自上一次着陆以来的向下移动的长度，但也可能受到一些其他因素的影响，如落入岩浆。 

`General State`：所有实体共有的一些布尔（非真即假）属性，详见下文。 

`Health`：LivingEntity（生物、玩家和盔甲架）的生命值。 

`Forward,Sideways,Upward`：与实体运动AI有关。 

`Speed`：与实体运动速度（分别是路上和空中）正相关。 

`Living State`：`LivingEntity`共有的一些布尔（非真即假）属性，详见下文。 

`Fuse`：TNT的引线长度，单位为刻。人工点燃的TNT中值总为80。 

`Power`：火球的加速度。注意，火球有0.05gt^-1的阻力，所以不会一直加速。 

`Velocity Decay`：船的阻力系数，在不同地面上不同。  

### 缩写的状态（state）

#### 通用

`Gl` :拥有该状态的实体有一个发光的轮廓。 

`Inv` :拥有该状态的实体免疫大部分伤害。 

`Col` :拥有该状态的实体毁于其他实体发生碰撞。 

`NG` :拥有该状态的实体不受重力影响。 

`HC` :表示实体在上一次移动中发生了水平方向的碰撞。 

`VC` :表示实体在上一次移动中发生了竖直方向的碰撞。 

`Wet` :表示实体的一部分处于水中。

`Sbm`：实体浸没于水中

`Sp` :表示实体在疾跑。 

`Sn` :表示实体在潜行。 

`De` :表示实体在下蹲（类似于潜行)。 

`Sw` :表示实体在游泳。 

`Og` :表示实体已经着地。

#### Living

`Hurt` :表示实体在上一刻中受到了伤害。 

`Fly` :表示实体在使用鞘翅飞行。 

`Slp` :表示实体在睡觉 

`Dead` :表示实体的生命值是0或更低，或者说已经死亡。

## 实体爆炸射线

显示爆炸中心与实体碰撞箱内一些选中的点间的用于决定实体内爆炸影响的程度的线段。射线中被阻挡的部分显示为红色，否则为绿色。   

![](https://raw.githubusercontent.com/wiki/lovexyn0827/MessMod/media/explosion-ray-demo.png)

## 服务端实体碰撞箱

一个给出实体真实位置的小工具。

![](https://raw.githubusercontent.com/wiki/lovexyn0827/MessMod/media/server-synced-box-demo-0.png)

![](https://raw.githubusercontent.com/wiki/lovexyn0827/MessMod/media/server-synced-box-demo-1.png)

不要总是相信渲实体贴图与F3 + B提供的碰撞箱，因为它们是经客户端为使运动更平滑调整过后的。通常而言，它们的位置是滞后的，而且实体的速度越大，这个问题越明显。例如，刚从TNT炮中飞出的TNT实体可能会拥有每游戏刻数十米的速度，这时TNT实体的真实位置和贴图与碰撞箱的位置可能也会相隔数十米。

有时，原版的TNT实体碰撞箱甚至可能会在服务端严重掉刻后消失。举一个例子，也许您曾试过填充一万个TNT并将其点燃，在剧烈的掉帧后，您可能会看到爆炸凭空发生，但实际上，在服务端中爆炸发生的位置确实是有一个TNT实体的。

简而言之，这个渲染问题在Minecraft中几乎随处可见。大多数情况下，这一问题无关紧要，但在设计红石机器时，尤其是在制作TNT归中阵列时，它就会显得非常烦人。在您冻结游戏刻并试着放置一个方块时，这个尝试可能会被莫名其妙地撤回，因为那里有一个被渲染到一格外的TNT实体。更糟糕的是，如果TNT复制阵列是如此之大以至于服务端上的一个游戏刻就能耗费数秒来完成，那么那些TNT实体可能会失去同步并提前被移除，这看起来就是，TNT开始自由落体然后被移除，紧接着，爆炸凭空发生。

## 流体方块数据

显示玩家对准的流体的等级、高度、范围和流向向量。

![](https://raw.githubusercontent.com/wiki/lovexyn0827/MessMod/media/fluid-info-demo.png)

## 方块边界箱

显示玩家对准的方块的边界箱。

![](https://raw.githubusercontent.com/wiki/lovexyn0827/MessMod/media/block-box-demo.png)

Minecraft中共有五种边界箱，它们是：

- OUTLINE Shape：与原版Minecraft中玩家直视的方块周围显示的黑框一致，用于确定玩家所对准的方块，1.16.1及之前的一些版本中也用于弹射物的碰撞检查和爆炸接触率计算等机制（MC-73844）。
- COLLISION Shape：也就是通常意义上的碰撞箱，用于实体和粒子的碰撞检查和爆炸接触率计算。
- SIDES Shape：在类似于确定一个按钮是否可以附着在方块顶部的计算中被用到。大部分方块的SIDES Shape与其COLLISION Shape完全相同，但也有以下三个例外：
  - 树叶，其SIDES Shape为空；
  - 雪层，其SIDES Shape与其OUTLINE Shapes一致；
  - 灵魂沙，其SIDES Shape是一个完整方块。
- VISUAL Shape：仅在渲染中被用到。大部分方块的VISUAL Shape与其COLLISION Shape完全相同，但也有以下五个例外：
  - 栅栏，其VISUAL Shape与其OUTLINE Shape一致；
  - 雪层，其SIDES Shape与其OUTLINE Shapes一致；
  - 灵魂沙，其SIDES Shape是一个完整方块；
  - 玻璃板，其VISUAL Shape为空；
  - 玻璃，其VISUAL Shape也为空；
- RAYCAST Shape，在Raycast过程中用于执行一些目的未知的额外检查。只有下面的几种结构复杂的方块的RAYCAST Shape不为空：
  - 漏斗
  - 炼药锅
  - 堆肥桶
  - 脚手架

## 红石装置信号输出等级

显示玩家对准的中继器和比较器的输出等级。

![](https://raw.githubusercontent.com/wiki/lovexyn0827/MessMod/media/redstone-gate-demo.png)

如果一个比较器链中没有红石粉，那么查看比较器的输出信号等级将不是特别容易，在布线繁杂时更是如此，所以就有了这么一个小工具。

## 区块加载状态显示

显示区块的加载状态，分强加载、弱加载与边界加载与以下三级，分别在区块中心最高处显示为红色、绿色与灰色的半透明色块。

![](media/chunk-loading-status.png)