# 杂项

## 快捷键

**`F3 + E`**：开关显示当前玩家注视的实体信息的HUD。  

**`F3 + M`**：开关显示客户端玩家信息的HUD。与投影的默认设置冲突，可以手动修改。

**`F3 + S`**：开关显示服务端玩家信息的HUD。

**`Ctrl + Z`**：撤销方块放置/破坏及`/fill`操作（需要`blockPlacementHistory`和`fillHistory`）

**`Ctrl+ Y`**：重做方块放置/破坏及`/fill`操作（需要`blockPlacementHistory`和`fillHistory`）

## 工具物品（Scarpet实现）

#### 红砖

使用/tick freeze暂停服务端游戏刻。 

#### 骨头

在服务端游戏刻被/tick freeze暂停时继续执行一段时间，执行的刻数等于该组骨头的个数。 

#### 下界合金锭

直接移除所有非玩家实体。  

## 实体选择器选项

#### `id`

允许取值：一个整数或区间，和原版的level选项类似

选择数字ID（对应entityId或networkId字段）为指定值或属于指定区间的实体。

#### `side`

允许取值：`client`或`server`

指定从何处选取实体。注意该特性不是线程安全的，所以它只应用于一些简单的没有其他影响（一般为只有读操作）的指令中。

该特性只在单人游戏中可用。

#### `typeRegex`

允许取值：一个在引号内的正则表达式。

指定选取的实体类型ID（含命名空间）满足的正则表达式。

#### `nameRegex`

允许取值：一个在引号内的正则表达式。

指定选取的实体名称满足的正则表达式。

#### `class`

允许取值：一个在引号内的正则表达式。

指定选取的实体类名（包名可选）满足的正则表达式。

## Mapping加载机制

1. 如果Minecraft已经被反混淆为Yarn名（由Entity类判断），则Mapping不会被加载。
2. 在`mapping`文件夹下查找对应的Mapping（`<Minecraft版本>.tiny`，如`1.16.4.tiny`）并加载。
3. 否则，若安装有TIS Carpet Addition，则使用TIS Carpet Addition内置的Mapping。
4. 否则，从Fabric的官方Maven仓库下载对应版本的最新Mapping。
5. 若全部失败，Mapping不会被加载。

## 其他特性

1. 如果未安装Carpet或Carpet版本地狱1.4.25时结构方块的渲染距离被拓宽，可以在很远处被看到。
2. 在未安装Carpet时执行命令遇到未知错误时会输出Stacktrace，在安装Carpet后也可以通过启用`superSecretSetting`规则做到这一点。
3. 在第一次在安装有MessMod时打开某一个生存存档时会弹出一条警告。