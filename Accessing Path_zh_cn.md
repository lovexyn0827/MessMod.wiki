# Accessing Path

作为该Mod功能最强大但同时又可能是最困难的一个部分，Accessing Path这一特性将被放在这样一个单独的页面中进行讨论。

## I. 概览

An accessing path is a sequence of code, written within a single line, describing how some values like contents of fields are obtained from an given object step by step and ultimately give you a final result. Working with the accessing path, many complex reading (writing is also partly supported) operations are possible to be performed via commands, without any modification to the source code of the game. 

Accessing Path是一串不超过一行的，用于描述如何从一个给定的起始对象中获取一系列像字段内容这样的数据并得到一个最终结果的代码。Accessing Path使得在不对游戏源代码进行进一步修改的前提下通过命令进行复杂的数据读取操作成为了可能。

Here is some simple examples: 

下面是一些例子

- 字段`pistonMovementDelta`的第一个元素
  - `!pistonMovementDelta.[0]`
- 给定实体的第二个乘客的X轴Motion
  - `!passenger.[1].velocity.x`
  - or `!passenger.[1].velocity.getX()`
  - or `!passenger.[1].velocity.!x`
- 从原点到给定实体坐标的距离
  - `!pos.length()`
- **[危险]**关闭服务器
  - `!world.!server.stop(false)`
- 在给定实体的`fluidHeight`字段中与键`net.minecraft.tag.FluidTags.LAVA` 对应的值
  - `!vehicle.!fluidHeight.<S+net/minecraft/tag/FluidTags#LAVA>`
- 将给定实体的所有者的Motion清零
  - `getOwner().setVelocity<3>(0,0,0)`
  - or `getOwner().setVelocity<(DDD)V>(0,0,0)`
  - or `getOwner().setVelocity<1>(S+net/minecraft/util/math/Vec3d#ZERO)`

## II. 节点

Probably, you have noticed that the accessing path in these examples above are composed of several smaller paths, joined by some dots. Yes, you are right, and actually, nearly all accessing paths are composed this way, and these parts are called "nodes" in this page.

可能您已经注意到上面例子中的Accessing Path似乎是由以“.”连接的几个片段组成的，事实正是如此，几乎所有的Accessing Path都有类似的结构，另外，在这里那些片段的正式名称为节点。

Currently, there are 8 types of nodes available in accessing paths, as described below: 

如下表所示，目前可用的节点共有8种：

| 记号                                                         | 描述                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `!fieldName`                                                 | 拥有给定名称的字段的值。如果加载了Mapping，字段名会被映射为正确的名称。 |
| `method<descriptor>(args)` or `method<argNum>(args)` or `method(args)` | 方法的返回值。要告诉游戏您希望调用哪一个方法以及该方法将如何被调用，您可以指定那个方法的名称，方法签名（descriptor，例如`(Ljava/lang/String;IDZZ)V`）或者参数数量，还有实际的方法参数。其中，如果可以唯一确定所需的方法，方法签名或参数数量这一部分可以被省略。如果加载了Mapping，方法名和方法签名会被映射为正确的名称。 |
| `[n]`                                                        | 一个数组，Collection或Map的第n个元素。                       |
| `<key>`                                                      | Map中与给定的key相对应的值。                                 |
| `size`                                                       | 一个数组，字符串，Collection或Map的长度。                    |
| `hash`                                                       | 给定对象的哈希值，由其`hashcode()`方法生成。                 |
| `identityHash`                                               | 给定对象的哈希值，固定以`Object.hashcode()`方法中的规则生成。 |
| `x`, `y`, or `z`                                             | 给定向量（包括`Vec3d`, `Vec3i`, `BlockPos`和`ChunkPos`）的一个分量，或者一个实体或方块实体的坐标。 |

During running, nodes in paths are processed from left to right, that is, the output of a node is the input of its neighbor on its right (if exists).

在运行的过程中，

Each node has a output type and a set of requirements on the input, so based on them, there is a simple validation system. With this system, accessing paths which are likely to fail can fail fast in the parsing phase. However, the system is buggy and rejects some actually valid paths by now, so it is disabled by default. To enable it, please set the option `strictAccessingPathParsing` to true.

## III. Literals

Literals are a string representations of objects used as the key of Maps or the argument of methods.

| Parsed to            | Format                                                       |
| -------------------- | ------------------------------------------------------------ |
| `String`             | `"content"`, some quoted characters                          |
| Enumeration constant | `E+ENUM_NAME`, like `E+MAIN_HAND`                            |
| Static field         | `S+Class#Field`, like `S+net/minecraft/util/math/Vec3d#ZERO` |
| `BlockPos`           | `[x,y,z]`                                                    |
| null                 | `null`                                                       |
| `Integer`            | `123`, `-2022`, etc.                                         |

## IV. Initialization

A newly created accessing path has to be initialized before it is ready to be used. Usually, initialization involves resolving the names of fields and methods into concrete `Member` instances, parsing or capturing literals, and determining the exact output type of each node.

There are there initializing strategies available: 

- **Legacy strategy**: Accessing paths are only initialized once for its first input, then the result, including the resolved `Member` instances, will be used to access all subsequent inputs.
- **Standard strategy**: Accessing paths are parsed for every different inputs , and the parsed copies are cached until the inputs are discarded by the garbage collector.
- **Strict Strategy**: Accessing paths are reinitialized each time they are used.

As you may expect, from the first to the last one, the reliability, flexibility and consistence of the behaviors of accessing paths are increasing, while the performance drops. Depending on the need, you can switch between these strategies via option `accessingPathInitStrategy`.

## V. Exception & Errors

All exceptions arising from using accessing paths are wrapped with an `AccessingFailureException`, along with which node it is from and its cause (if referrable).

If the exception have arose from using commands like `/entityfield`, you will see a descriptive message like this:

> The value associated with the given key is not found! (in node #3, "<E+NEGATIVE>")

But for obvious reasons, the message are shortened in HUDs and entity logs, in the form of `CAUSE@NODE_NUM`, like `NULL@1`, indicating a `NullPointException` was thrown from the second node, possibly because the output of the first node is null.

| Abbreviation            | Cause                                                        |
| ----------------------- | ------------------------------------------------------------ |
| `NO_FIELD`, `NO_METHOD` | The specified member couldn't be found                       |
| `NO_KEY`                | No value has been associated with the given key              |
| `OUT_OF_BOUND`          | The index is out of bound                                    |
| `NULL`                  | Null pointer exception                                       |
| `INVOKE_FAIL`           | The method invocation failed, possibly because it threw an Exception |
| BAD_INPUT               | The output of the last node is not suitable                  |
| ERROR                   | Unexpected error                                             |

