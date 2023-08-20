# MessMod

![](https://raw.githubusercontent.com/wiki/lovexyn0827/MessMod/media/MessMod.png)

![](https://img.shields.io/modrinth/dt/messmod?label=Total%20Modrinth%20Downloads)

一个用于提供额外的世界访问能力及一些增强功能的Minecraft Mod  

正如其名字中所说，这个Mod包含了很多方面的功能（世界控制，信息显示，特性更改以及一些Bug修复等），有些还是随便写的，非常乱，就连代码风格也很乱。

其他语言： 
[English](/Home.md)  

## 特色功能

- 更准确的实体碰撞箱显示；
- 使/tick更简捷的工具物品；
- 实体信息实时显示与记录（导出为表格）；
- 从代码层面控制游戏运作；
- 功能多样的Accessing Path；
- 六种直观易用的渲染器（详见下文）；
- 导出指定区域为存档（尚在完善中）；
- 使用Ctrl + Z / Ctrl + U撤销/重做方块放置与破坏；
- 区块网格生成；
- 以及更多。

## 需求

1. Fabric Loader 0.8.0+  
2. gnembon的地毯Mod（fabric-carpet）（部分功能需要，所以强烈推荐，但并非必需）  
3. Minecraft 1.16.4/1.16.5/1.17.1/1.18.2
4. Minecraft需要的所有事项

## 完整特性列表

### [命令](Commands_zh_cn.md)

### [选项](Options_zh_cn.md)

### [渲染器](Renderers_zh_cn.md)

### [Accessing Path](Accessing Path_zh_cn.md)

### [杂项](Misc_zh_cn.md)

## 注意事项

1. 该Mod仍在开发中，一些功能可能不可用或存在bug，若发现欢迎反馈。  
2. 该版本对专用服务器的支持很弱，存在大量稳定性问题，一般情况下请只在单人游戏或局域网（仅房主所在客户端）中使用该Mod。  
3. 一些命令，像/explode \~ \~ \~ 2147483647 true可能造成服务端卡死，请注意。
4. 该模组不是为生存模式设计的，因为它可能会破坏原版机制或允许玩家意外作弊，尤其是当一些选项被修改后。为确保这一点，可以启用选项`hideSurvivalSaves`。

## 关于

这个Mod最初是我在2021年2月为了研究实体运动而开发的，因此HUD、碰撞箱、工具物品与`/entityfield`是这个Mod最早的一批特性。后来，更多的特性在它们被用到时被引入

在2022年4月后我加快了Mod的开发进度，添加了很多新特性并对一些旧特性进行了彻底的重构。截止到2023年8月20日，该Mod共添加了28条指令，68个选项和9个渲染器。