# 标签设置
标签设置 (Flags) 可以让您非常详细具体地控制玩家或用户组对领地内外的各种行为。  
你可以更改覆盖默认的标签设置，或者根据需求使用特定的标签。

使用 `/cf` 命令可以让您用 UI 界面更方便的编辑你所在领地的标签设置。

标签设置不会对领地的主人生效，同时也不会对拥有权限的管理员生效。    
如果你想强制修改所有玩家的标签设置应使用 overrides 。在领地外使用 overrides 将会影响所有类型的领地。

注意：标签命令只不过是包装在 LuckPerm API 里的。所有通过 GD 设置的标签也都可以通过 LP 来进行设置。详见 [与 LuckPerms 配合使用](https://github.com/PoS-Group/GriefDefenderCN/wiki/%E6%A0%87%E7%AD%BE%EF%BC%88Flags%EF%BC%89#%E4%B8%8E-luckperms-%E9%85%8D%E5%90%88%E4%BD%BF%E7%94%A8)

## 索引
* [命令](https://github.com/PoS-Group/GriefDefenderCN/wiki/%E6%A0%87%E7%AD%BE%EF%BC%88Flags%EF%BC%89#%E5%91%BD%E4%BB%A4)
  * [参数](https://github.com/PoS-Group/GriefDefenderCN/wiki/%E6%A0%87%E7%AD%BE%EF%BC%88Flags%EF%BC%89#%E5%8F%82%E6%95%B0)
  * [命令列表](https://github.com/PoS-Group/GriefDefenderCN/wiki/%E6%A0%87%E7%AD%BE%EF%BC%88Flags%EF%BC%89#%E5%91%BD%E4%BB%A4%E5%88%97%E8%A1%A8)
* [使用示例](https://github.com/PoS-Group/GriefDefenderCN/wiki/%E6%A0%87%E7%AD%BE%EF%BC%88Flags%EF%BC%89#%E4%BD%BF%E7%94%A8%E7%A4%BA%E4%BE%8B)
* [与 LuckPerms 配合使用](https://github.com/PoS-Group/GriefDefenderCN/wiki/%E6%A0%87%E7%AD%BE%EF%BC%88Flags%EF%BC%89#%E4%B8%8E-luckperms-%E9%85%8D%E5%90%88%E4%BD%BF%E7%94%A8)
* [可用标签](https://github.com/PoS-Group/GriefDefenderCN/wiki/%E6%A0%87%E7%AD%BE%EF%BC%88Flags%EF%BC%89#%E5%8F%AF%E7%94%A8%E7%9A%84%E6%A0%87%E7%AD%BE-flag)

## 命令

### 参数

`<必填> [选填]`

| 参数 | 描述 |
| --------- | ----------- |
| `<flag>` | 要管理的动作或时间 [`flag`](#available-flags) |
| `<target>` | 被影响的目标，例如 `minecraft:dirt` 。 使用 `any` 或者 `modid:any` 作为通配符。提示：如果你指定了一个被影响目标，你将不能使用 `any` 通配符，你必须指定一个ModID。|
| `<value>` | 是否允许、禁止或移除这个标签（flag） `true\|false\|undefined` ，你也可以输入`0` 来表示 `undefined` |
| `context[key=value]`| 选填的参数:<br>`override=type` 将会应用在该类型的所有领地<br>注意：在领地外使用 override 将会应用于所有该类型的领地。<br>`default` 会将你所站的领地类型设为默认，因此所有新建的领地将会获得该标签<br>`source` 事件或者动作的触发者 例如  `minecraft:player`<br>`used_item` 玩家使用的物品<br>示例: `/cf entity-damage pig false context[used_item=diamond_sword, override=basic]` 这将会阻止在基础领地里使用钻石剑砍猪的行为|


## Contexts

Context                                          |     参数     | 描述 | 
-------------------------------------------------|---------------|--------------|
```default```    |   ```admin```<br>```basic```<br>```subdivision```<br>```town```<br>```wilderness```  | 将 flag 作用于指定类型的所有领地的默认设定。 <br />注意：使用 `global` 参数会作用于所有类型。
```override```   |   ```admin```<br>```basic```<br>```subdivision```<br>```town```<br>```wilderness```  | 将 flag 作用于指定类型的所有领地。 <br />注意：使用 `global` 参数会作用于所有类型。
```source```   |   `<source_id>`  | 将 flag 作用于指定的触发来源。 <br />例如：`minecraft:creeper`
```state```   |   `<state>`  | 将 flag 作用于指定的方块状态。 <br />例如：`powered:true` <br /> 可在下面链接中查看所有原版方块状态列表 https://minecraft.gamepedia.com/Block_states
```used_item``` |   `<item_id>`  | 将 flag 作用于指定的物品。 <br />例如：`minecraft:diamond_sword`
```server```   |   `<server_name>`  | 将 flag 作用于指定的服务器。<br />注意：服务器名用的是 Luckperms 里设定的名字，如果指令里没有指定服务器名则默认使用 `global` 全局。
```world```   |   `<world_name>`  | 将 flag 作用于指定的世界。


### 命令列表
___
#### `/gd claim debug`
**别称**: `cfd|claimflagdebug`

切换为领地标志 debug 模式。以无权限身份测试领地里的标签。

___
#### `/gd flag claim [<flag> <target> <value> [context[key=value]]]`
**别称**: `cf|claimflag`

编辑标签，可用于指定的领地或指定类型的领地。

___
#### `/gd flag group <group> [<flag> <target> <value> [context[key=value]]]`
**别称**: `cfg|claimflaggroup`

编辑用户组的标签。

___
#### `/gd flag player <player> [<flag> <target> <value> [context[key=value]]]`
**别称**: `cfp|claimflagplayer`

编辑玩家的标签。

___
#### `/gd flag reset`
**别称**: `cfr|claimflagreset`

将领地的标签重置为默认值，默认值可在配置文件中设定。

## 使用示例

标签可用于指定的玩家或组里，也可以直接用在所有的 基础|野外|管理 类型的领地里。更多的示例可以在游戏中输入 `/cf` 后，鼠标悬停相关文字段进行查看！

### 示例 1

阻止任何东西破坏你领地内的黄绿色羊毛，须站在领地内运行该命令。
`/cf block-break minecraft:wool.5 false`

方块ID的格式为 `modid:blockid.meta` ，若不指定 modid 则默认为 minecraft，若不指定 meta 值则输入 0 。


### 示例 2

允许 Pixelmon 模组的精灵球同基础领地里的任何方块交互，须站在基础领地里运行该命令。

`/cf projectile-impact-block any true context[source=pixelmon:occupiedpokeball, override=basic]`

### 示例 3

阻止 "Jailed" 组的玩家在所有管理员领地内使用地狱传送门，须站在管理员领地里运行该命令。

`/cfg Jailed portal-use any false context[source=minecraft:player, override=admin]`

### 示例 4

阻止一位叫 "DIM" 的玩家在你所站的区域里右键任何床。

`/cfp DIM interact-block-secondary minecraft:bed false`

### 示例 5
阻止玩家在你所站的区域里运行 Pixelmon 模组的命令 '/shop select' 。

`/cf command-execute pixelmon:shop[select] false`

### 示例 6
阻止玩家用指定的物品右键实体。

`/cf interact-entity-secondary item_id entity_id false`

注意：使用 `interact-entity-primary` 则是左键

### 示例 7
阻止玩家用指定的物品右键方块。

`/cf interact-block-secondary item_id block_id false`

注意：使用 `interact-block-primary` 则是左键

## 与 LuckPerms 配合使用

### 示例 1
阻止 `starters` 组的玩家在所有的基础领地里伤害动物

GD:  `/cfg starters entity-damage animal false context[type=basic]`

LP: `/lp group starters set permission griefdefender.flag.entity-damage.minecraft.animal.* false gd_claim_type=basic`


## 可用的标签 Flag
（）括号里的是例子

**_最新的标签列表在 [这里](https://github.com/bloodmc/GriefDefenderAPI/blob/master/src/main/java/com/griefdefender/api/permission/flag/Flags.java)._**
- **block-break** - 用于管理方块破坏（允许破坏泥土方块）
- **block-grow** - 用于管理方块生长（允许小麦生长）
- **block-place** - 用于管理方块放置（允许放置泥土方块）
- **block-spread** - 用于管理传播物在方块与方块之间的传播（火焰传播、藤蔓生长等等）
- **command-execute** - 用于管理命令执行（使用命令 /msg 海螺tql）
- **enter-claim** - 用于管理进入领地（不允许其他玩家进入领地）
- **collide-block** - 用于管理同方块触碰 (与压力板触碰)
- **collide-entity** - 用于管理同实体触碰 (与宝可梦触碰)
- **entity-damage**[<sup>1</sup>](#note1) - 用于管理来自实体的伤害（僵尸攻击玩家）
- **entity-riding**[<sup>1</sup>](#note1) - 用于管理骑乘实体（骑马、骑宝可梦、坐船、坐矿车等等）
- **entity-spawn**[<sup>1</sup>](#note1) - 用于管理实体生成（任何方式生成的实体，甚至是自然生成的）
- **entity-teleport-from**[<sup>1</sup>](#note1) - 用于管理领地内生物传送出去（末影人从领地传送出去）
- **entity-teleport-to**[<sup>1</sup>](#note1) - 用于管理外面生物传送进来（末影人从外面传送进来）
- **exit-claim** - 用于管理离开领地（不允许玩家离开领地）
- **explosion-block** - 用于管理来自方块的爆炸（TNT爆炸）
- **explosion-entity** - 用于管理来自实体的爆炸（苦力怕爆炸）
- **interact-block-primary** - 用于管理同方块左键交互（左键敲龙蛋）
- **interact-block-secondary** - 用于管理同方块右键交互（右键打开各种机器）
- **interact-entity-primary**[<sup>1</sup>](#note1) - 用于管理同实体左键交互（打鸡）
- **interact-entity-secondary**[<sup>1</sup>](#note1) - 用于管理同实体右键交互（喂鸡）
- **interact-inventory** - 用于管理打开容器（打开箱子）
- **interact-inventory-click** - 用于管理点击容器内的格子（使用工作台合成东西）
- **interact-item-primary** - 用于管理同物品左键交互 (左键开枪)
- **interact-item-secondary** - 用于管理同物品右键交互（丢出精灵球）
- **item-drop** - 用于管理玩家丢弃物品（禁止其他玩家丢弃东西）
- **item-pickup** - 用于管理玩家拾取物品（禁止其他玩家拾取东西）
- **item-spawn** - 用于管理地图上从方块或物品中生成的物品（例如宝可梦的礼物箱）
- **item-use** - 用于管理物品使用（玩家使用药水瓶、末影珍珠、经验瓶等等）
- **liquid-flow** - 用于管理液体流动（控制水或岩浆流动）
- **portal-use** - 用于管理传送门使用（控制使用地狱传送门）
- **projectile-impact-block** - 用于管理弹射物射击方块（禁止用弓箭射击泥土块）
- **projectile-impact-entity**[<sup>1</sup>](#note1) - 用于管理弹射物射击实体（禁止用弓箭射击怪物或宝可梦）

## Context 组键值

Context 组键值可用来指定某种类型的所有事物，比如所有的怪物。

### 可用键值

- #ambient
- #animal
- #aquatic
- #food
- #monster
- #vehicle

### 示例 1

默认情况下防止所有怪物进入管理员领地。 
`/cf enter-claim #monster false context[default=admin]`  
或  
`/cf enter-claim false context[default=admin target=#monster]`

### 注意
<a name="note1"><sup>1</sup></a> 实体类型 (`modid:monster|aquatic|ambient|animal`) 也可以用于指定某个模组里的所有该类型的实体。