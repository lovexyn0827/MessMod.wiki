# Accessing Path

作为该Mod功能最强大但同时又可能是最困难的一个部分，Accessing Path这一特性将被放在这样一个单独的页面中进行讨论。

## I. 概览

Accessing Path是一串不超过一行的，用于描述如何从一个给定的起始对象中获取一系列像字段内容这样的数据并得到一个最终结果的代码。Accessing Path使得在不对游戏源代码进行进一步修改的前提下通过命令进行复杂的数据读取操作成为了可能。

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

可能您已经注意到上面例子中的Accessing Path似乎是由以“.”连接的几个片段组成的，事实正是如此，几乎所有的Accessing Path都有类似这样的结构，另外，在这里那些片段的正式名称为节点。

如下表所示，目前可用的节点共有13种：

| 记号                                                         | 描述                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `!fieldName`                                                 | 拥有给定名称的字段的值。如果加载了Mapping，字段名会被映射为正确的名称。 |
| `method<descriptor>(args)`、  `method<argNum>(args)`或  `method(args)` | 方法的返回值。要告诉游戏您希望调用哪一个方法以及该方法将如何被调用，您可以指定那个方法的名称，方法签名（descriptor，例如`(Ljava/lang/String;IDZZ)V`）或者参数数量，还有实际的方法参数。其中，如果可以唯一确定所需的方法，方法签名或参数数量这一部分可以被省略。部分参数需要被包含在“`'`”内部。如果加载了Mapping，方法名和方法签名会被映射为正确的名称。 |
| `[n]`                                                        | 一个数组，Collection或Map的第n个元素。                       |
| `<key>`                                                      | Map中与给定的key相对应的值。                                 |
| `size`                                                       | 一个数组，字符串，Collection或Map的长度。                    |
| `hash`                                                       | 给定对象的哈希值，由其`hashcode()`方法生成。                 |
| `identityHash`                                               | 给定对象的哈希值，固定以`Object.hashcode()`方法中的规则生成。 |
| `x`, `y`, or `z`                                             | 给定向量（包括`Vec3d`, `Vec3i`, `BlockPos`和`ChunkPos`）的一个分量，或者一个实体或方块实体的坐标。 |
| `class`                                                      | 表示上一个输出类型的`Class`对象                              |
| `(package/Class)`                                            | 将上一个输出强制转换为`package/Class`                        |
| `>package/Class::method`、 `>package/Class::method<argNum>(args)`或 `>package/Class::method<desc>(args)` | 方法的返回值，但不一定使用上一个输出自身定义的方法。第一种格式下，具有给定名称且接受一个参数的方法会被选中；在调用时，上一个节点的输出会被传入，且非静态方法会在上一个节点的输出上调用。后两种格式意义与方法节点类似，但是允许在参数列表中使用字面值“`_`”指代输入对象本身。 |
| `nodeName`                                                   | 一个自定义节点的输出。自定义节点是一个被命名的Accessing Path，可以在指令`/accessingpath`中定义。 |
| `*字面值`                                                    | 一个字面值的值。需要注意的是，如果在某处使用了该节点，则靠前的其他节点的输出将会被完全忽略。 |

在运行的过程中，各节点会以从左到右的顺序被处理，即，一个节点的输出会被作为其右边紧邻的节点的输入（若有）。

每个节点都有一个输出类型和对输入的一系列要求，基于这一点可以构建一个简单的Accessing Path校验系统。这样，实际上很有可能无效的Accessing Path在解析阶段就会被检验出来而不会进一步执行。但是，目前这一系统存在一些Bug且可能驳回一些实际上有效的Accessing Path，所以它目前默认被禁用，如果要启用它，可以将选项 `strictAccessingPathParsing` 设为true。

## III. 字面值

字面值是一个用做Map的键或方法参数的对象的字符串表示。

| Parsed to                 | 格式                                                     |
| ------------------------- | -------------------------------------------------------- |
| `String`（字符串）        | 一个被括起来的字符串，如`"内容"`                         |
| 枚举常量                  | `E+常量名`，如 `E+MAIN_HAND`                             |
| 静态字段值                | `S+类名#字段`，如 `S+net/minecraft/util/math/Vec3d#ZERO` |
| `BlockPos`（方块坐标）    | `[x,y,z]`                                                |
| null                      | `null`                                                   |
| `Integer`（32位整数）     | 如`123`和 `-2022`                                        |
| `Long`（64位整数）        | 如`123L`和`-20230820L`                                   |
| `Float`（单精度浮点数）   | 如`-123F`、`2023.0820F`、`+Infinity`、`NaN`              |
| `Double`（双精度浮点数）  | 如`-123D`、`2023.0820D`、`+Infinity`、`NaN`              |
| `Class`（类）             | `C+包名/类名`，如`C+java/lang/Object`                    |
| `Vec3d`（三维双精度向量） | `(x,y,z)`                                                |
| 变量的值                  | `V+变量名`，如`V+TACS`                                   |
| 数组                      | `V+类名[维度1][维度2]...`，如`A+int[16]`                 |

## IV. 初始化

一个新创建的Accessing Path必须经过初始化才可以被使用。通常，初始化包括将字段名和方法解析为具体的`Member`实例、解析并捕获静态字段以及确定每个节点的确切输出类型。

目前共有三种初始化策略：

- 旧版本模式（LEGACY）：每个Accessing Path只在第一次被使用时进行初始化，然后这一结果用于访问后续的所有输入对象 
- 标准模式（STANDARD）：Accessing Path会对每个不同对象进行初始化，然后结果会被缓存直到相应对象被清理
- 严格模式（STRICT）：Accessing Path每次被使用时都会重新进行初始化。

正如您可能预料到的，从前往后，这三种策略的可靠性，灵活性和Accessing Path行为的一致性逐渐提高，同时性能也在下降。根据您的需求，您可以通过选项 `accessingPathInitStrategy`来设定合适的策略。

## V. 异常处理

所有在使用Accessing Path的过程中直接产生的异常都会被`AccessingFailureException`再次或多次封装，同时问题所在的节点和问题的大致原因（如果可以推测）也会被保存。

如果问题发生在执行像`/entityfield`这样的指令的过程中，您会看到类似于下面的一条描述性的错误提示：

> The value associated with the given key is not found! (in node #3, "<E+NEGATIVE>")

或者（如果设置了语言的话）

> 与给定的键关联的值未被找到(in node #3, "<E+NEGATIVE>")

处于一些明显的原因，这种消息在HUD和实体数据日志中会被简化为`原因@节点序号`的格式，像`NULL@1`表示处理第二个节点时出现了空指针异常（可能是由于第一个节点输出为null）。

| 缩写                    | 错误原因                                         |
| ----------------------- | ------------------------------------------------ |
| `NO_FIELD`, `NO_METHOD` | 指定的字段或方法无法被找到                       |
| `NO_KEY`                | 没有与给定的键相关联的值                         |
| `OUT_OF_BOUND`          | 索引越界                                         |
| `NULL`                  | 空指针异常                                       |
| `INVOKE_FAIL`           | 方法调用失败，很可能是目标方法抛出了异常         |
| `BAD_INPUT`             | 上一个节点的输出不合适                           |
| `INVOKE_FAIL`           | 节点调用的方法抛出异常                           |
| `INV_LAST`              | 上一个节点输出的类型与该节点不兼容               |
| `UNCERTAIN_CLASS`       | 无法确定需要的字面值类型                         |
| `NO_CLASS`              | 找不到需要的类                                   |
| `NOT_MAP`               | 上一个节点的输出不是`Map`                        |
| `BAD_ARG`               | 给定的方法参数不合适                             |
| `MULTI_TARGET`          | 找到了多个目标，通常是因为给定的方法限制条件不足 |
| `INV_STATIC`            | 静态字段字面值格式有误                           |
| `CAST`                  | 类型强制转换失败                                 |
| `NOT_WRITTABLE`         | 最后一个节点不允许写入                           |
| `ERROR`                 | 意外错误，很可能是Bug                            |

