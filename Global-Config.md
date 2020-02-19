GriefDefender 默认配置为服务器提供许多客制化能力。为方便起见，以下是所有的默认配置的变量值。

> :warning: 部分选项会对你的数据造成不可逆的影响。请务必保证你阅读了生成的 `global.conf` 中选项上方的文字。**所有有关迁移的选项都应该在进行备份后使用。** :warning:

---

## 插件依赖
请注意，部分有关消费的选项（比如 Town 的 `creation-cost`）**需要**一个经济插件。相同的，MCClans 仅在你计划使用其插件之间的集成功能时才需要安装，但这个插件并**不**需要 GriefDefender 的城镇领地。

## 默认的领地标签
每种领地类型都可以自定义不同的默认标签。目前来说，GriefDenfender 支持管理员领地、基础领地、城镇领地和野外的默认标签。`global.conf` 中包含所有默认标签。

## 用户领地标签
`global.conf` 也可以设置拥有 `griefdefender.user.claim.flag` 权限的用户可以编辑的标签列表。注意，该权限将以 `griefdefender.user.flag.[标签名]` 的形式进行权限检查。如果你想加上一个新的标签，按照格式填上一行就可以了，最后重启服务器或者使用 `/gdreload`。

比如说，添加 block-break 到这个列表后，如果用户拥有 `griefdefender.user.flag.block-break` 权限，那么用户就被允许以 `/cf`, `/cfg`, 和 `/cfp` 对他的领地的 block-break 标签进行编辑。

## 模块化配置
GriefDefender 允许分模块启用。对于默认的配置文件，所有的模块都是默认启用的。关闭一个模块将会造成其中的所有标签不可用，因此如果你不计划使用 GriefDenfender 对对应标签的管理功能，你才需要关闭对应的模块。你可以选择关闭以下模块：
* 方块更改: block-break（方块破坏）, block-grow（生长）, block-modify（更改）, block-place（放置）, block-pre, block-spread（传播）
* 碰撞: collide-block（方块）, collide-entity（实体）
* 命令: command-execute
* 移动: enter-claim（进入领地）, exit-claim（离开领地）
* 实体: entity-damage（伤害）, entity-riding（骑乘）, entity-spawn（生成）, entity-teleport-from（从领地传送离开）, entity-teleport-to（传送至领地）
* 爆炸: explosion-block（方块爆炸）, explosion-entity（实体爆炸）
* 交互: interact-block-primary（左键方块）, interact-block-secondary（右键方块）, interact-entity-primary（左键实体）, interact-entity-secondary（右键方块）, interact-inventory（背包）, interact-inventory-click（背包点击）, interact-item-primary（拿着物品左键）, interact-item-secondary（拿着物品右键）
* 物品: item-drop（掉落）, item-pickup（捡起）, item-spawn（生成）, item-use（使用）
* 液体: liquid-flow（流动）
* 传送门: portal-use
* 弹射物: projectile-impact-block（击中方块）, projectile-impact-entity（击中实体）

# 禁止
| 变量 | 描述 | 默认值 |
| --------- | ----------- | ----------- |
| blocks | 包括禁止的方块 id 和相应的提示信息 | [ ] |
| entities | 包括禁止的实体 id  和相应的提示信息 | [ ] |
| items | 包括禁止的物品 id 和相应的提示信息 | [ ] |

用于存储全局禁止的方块、实体和物品，使用 `/claimban` 命令设置该选项。

# 黑名单
| 变量 | 描述 | 默认值 |
| --------- | ----------- | ----------- |
| flag-id-blacklist | 标签忽略的 id | [ ] |
| global-source | 当事件的来源的 id 为其中的值时，忽略这个事件 | [ ] |
| global-target | 当事件的目标的 id 为其中的值时，忽略这个事件 | [ ] |

基于每个领地的设置或者全局设置，该黑名单控制与物品、方块和实体交互的所有事件。

支持 `?` 和 `*` 通配符，其中 `?` 代表单个字符，`*` 代表零个或多个字符。
更多关于通配符的用法可以去 [Apache 的通配符匹配器](https://commons.apache.org/proper/commons-io/javadocs/api-2.5/org/apache/commons/io/FilenameUtils.html#wildcardMatch(java.lang.String,%20java.lang.String)) 看看。

添加物品的 id，简单的加上引号就可以了。

以下是让 GriefDefender 忽略检查某个物品的简单样例：

`block-break=["modID:itemID"]`

# 领地
| 变量 | 描述 | 默认值 |
| --------- | ----------- | ----------- |
| auto-chest-claim-block-radius | 当放下一个箱子时，半径（方块）内将会自动创建一个领地，设置为 -1 关闭自动创建箱子领地的功能。 | 4 |
| auto-nature-restore | 生存模式下领地被自动删除时是否自动恢复至自然状态（世界默认生成） | FALSE |
| auto-schematic-restore | 生存模式下领地到期或废弃后是否自动恢复至领地创建前的状态 <br />启用此特性将会让所有新创建的领地自动创建一个特殊的模板文件，用于到期或废弃后自动恢复<br />启用此特性将会关闭重新设置领地大小的功能<br />非常推荐在启用此特性前禁止玩家在野外建筑的能力，以免玩家利用此特性刷物品<br />同时建议此特性仅在刚刚建立的、还没有玩家数据的世界中启用<br />该选项并不影响删除，如果管理员想要恢复该领地至原始状态，选择 '__restore__' 使用 `/claimschematic` 命令即可。 | FALSE |
| bank-tax-system | 启用领地的银行、税收系统 | FALSE |
| bank-transaction-log-limit | 限制领地银行的交易日志数量 | 60 |
| border-block-radius | 设置领地的边界，以领地为中心，方块为半径。如果设置为 1，则在领地周围增加额外的一格领地保护区域。<br />并不建议将此选项设置太高，因为更多的领地搜索会降低性能。 | 0 |
| claims-enabled | 是否启用领地系统 (0 = 关闭, 1 = 启用). | 1 |
| claim-list-max | 控制使用 `/claimlist` 指令显示的最大领地数量 | 200 |
| expiration-cleanup-interval | 控制到期领地清理前的间隔事件，设置为 0 关闭此功能 | 0 |
| investigation-tool | 右键以检查领地的工具物品 <br />如果你想关闭物品检测的功能而使用 `/claim` 命令，则设置为两个引号 | "minecraft:stick" |
| modification-tool | 右键以创建领地、更改领地大小的工具物品 <br />如果你想关闭物品检测的功能而使用 `/claim` 命令，则设置为两个引号 | "minecraft:golden_shovel" |
| tax-apply-hour | 一天中的几点向所有领地征税 | 12 |

# 自定义标签
| 变量 | 描述 | 默认值 |
| --------- | ----------- | ----------- |
| custom-flags | 见下 | 见 https://github.com/PoS-Group/GriefDefenderCN/wiki/Flags-GUI |


```yaml
# 用于为玩家和管理员定义一组自定义标签
# 定义的每个组都会在标签 GUI 上显示
# 组可以有以下设置：
#    enabled=<true|false>: 是否启用这个组
#    admin-group=<true|false>: 这个组是否仅用于管理
#    hover=<text>: 在 GUI 上鼠标停留在组名上显示的悬浮文字
#    title=<text>: TAB 显示的头衔文本
#    value=<true|false>: 设置标签的默认值，这个设置项与 'override=<type>', 'default=<type>' 的设置组合使用
#    contexts=["key=value"]: 应用于所有权限检查的可选 context 定义，详见 Flags 章节
# 注意，这个设置主要使用 'default' 和 'override' 的 context，比如 contexts=["default=global"]
# 每个组需要拥有对应权限才是可见的
# 'user' 组使用 'griefdefender.custom.flag.group.user' 权限
# 'admin' 组使用 'griefdefender.custom.flag.group.admin' 权限
# 对于每个组，你都可以定义标签。每个标签需要按照以下格式定义：
# enabled: 控制是否启用这个标签，可以使用 'true' 或者 'false'
# description: 鼠标悬停时的标签描述信息，使用颜色代码的文本格式
# permissions: 与这个标签相关的权限列表，每个权限接受以下 context：
#    flag=<相关的标签>: 此 context 用于将权限连接到 GD 自身的标签，比如 'flag=block-break' 将会同时判断是否有 GD 的 block-break 标签权限
#    source=<id>: 此 context 用于判断事件来源，比如 'minecraft:creeper'.
#    target=<id>: 此 context 用于指定事件目标，比如 'minecraft:chest'.
#    state=<properties>: 此 context 用于指定方块的 blockstate 属性，比如 'state=lit:true'
# 如果来源和目标都没有指定，权限默认是 ALL
# 可以用的 context 有 flag, source, target, state, used_item, item_name
```


# 默认权限
| 变量 | 描述 | 默认值 |
| --------- | ----------- | ----------- |
| default-claim-flags | 默认的领地标签设置，组名代表领地类型<br />比如，admin 组的设置只会影响管理员领地<br />支持的组有 global, admin, basic, subdivision, town, 和 wilderness<br />global 代表所有的领地类型<br />特定的类型比如 wilderness 拥有比 global 更高的优先级<br />默认情况下，用户领地不会被强制设置标签，新创建的领地没有任何标签，使用默认的设置，直到领地拥有者手动设置一个 | [ ] |
| default-user-options | 默认应用至所有玩家的用户选项 <br />设置特定领地类型的默认选项将会覆盖这里的设定 | [ ] |
| default-user-basic-options | 基础领地中应用到玩家的默认选项<br />这些选项覆盖默认的全局选项 | [ ] |
| default-user-subdivision-options | 子领地中应用到玩家的默认选项<br />这些选项覆盖默认的全局选项 | [ ] |
| default-user-town-options | 城镇领地中应用到玩家的默认选项<br />这些选项覆盖默认的全局选项 | [ ] |

# 经济
| 变量 | 描述 | 默认值 |
| --------- | ----------- | ----------- |
| economy-mode | 使用经济插件而不是玩家可用的领地方块来创建领地。设置为 true 时，关闭领地方块数量系统<br />使用经济插件模式将会停用 '/buyblocks' 指令，因为领地创建直接从玩家的余额中扣钱<br />如果玩家因为之前的配置而拥有一定的领地方块，他们可以使用 '/sellblocks' 指令将领地方块转换为货币 | FALSE |
| use-claim-block-task | 领地方块将会被转换为对应的货币，基于 'claim-block-cost' 中的设置 <br />只有启用了 `economy-mode` 才能使用这个选项 | FALSE |

# 通用
| 变量 | 描述 | 默认值 |
| --------- | ----------- | ----------- |
| max-claim-inspection-distance | 最大的领地检查距离 | 100 |

# 消息
| 变量 | 描述 | 默认值 |
| --------- | ----------- | ----------- |
| locale | 设置语言，可用的语言有 de_DE, en_US, fr_FR, ru_RU，语言文本存储于 jar 文件的 assets 中<br />语言代码必须是小写的，国家必须是大写的 | "en_US" |
| enter-exit-show-gd-prefix | 进出领地时是否显示 GD 的消息前缀 | true |
| enter-exit-chat-type | 发送进出领地消息的聊天类型 (0 = 聊天栏, 1 = ActionBar, 2 = Title) | 0 |

# 迁移
## Bukkit
| 变量 | 描述 | 默认值 |
| --------- | ----------- | ----------- |
| classic | 设置为 true 启用经典迁移系统。<br />将 GP Bukkit 的领地数据和 GP 标签数据迁移到当前的数据格式<br />建议在使用前对数据进行备份 | FALSE | 
| worldguard | 设置为 true 启用 WorldGuard 的数据迁移<br />只有方形的选区支持迁移<br />建议在使用前对数据进行备份 | FALSE |

## Sponge
| 变量 | 描述 | 默认值 |
| --------- | ----------- | ----------- |
| griefprevention-bukkit | 设置为 true 启用 GriefPrevention Bukkit 的数据迁移系统。<br />将 GP Bukkit 的领地数据和 GP 标签数据迁移到当前的数据格式<br />建议在使用前对数据进行备份 | FALSE |
| griefprevention-sponge | 设置为 true 启用 GriefPrevention Sponge 的数据迁移系统。<br />将 GP Sponge 的领地数据和 GP 标签数据迁移到当前的数据格式<br />建议在使用前对数据进行备份 | FALSE |
| red-protect |设置为 true 启用 RedProtect 的数据迁移系统。<br />所有的 RedProtect 数据将会被转换为基础领地 | FALSE |
| worldguard | 设置为 true 启用 WorldGuard 的数据迁移<br />只有方形的选区支持迁移<br />建议在使用前对数据进行备份 | FALSE |


# 玩家数据
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| claim-block-system | Determines which claim block system to use for claims. <br />Note: If set to VOLUME, claim blocks will use the chunk count system to balance 3d claiming. <br />Note: If set to AREA, the standard 2d block count system will be used. | AREA |
| migrate-area-rate | The rate to divide each accrued claim blocks total by. Set to a value greater than -1 to enable. <br />Note: This should only be used when migrating from volume (3D system) to area (2D system). <br />In this system, a chunk costs 256 blocks. <br />This requires 'claim-block-system' to be set to AREA.| -1 |
| migrate-volume-rate | The rate to divide each accrued claim blocks total by. Set to a value greater than -1 to enable. <br />Note: This should only be used when migrating from area (2D system) to volume (3D system). <br />Each chunk is worth 65,536 blocks in the new system compared to 256 in old. <br />This requires 'claim-block-system' to be set to VOLUME. | -1 |
| reset-accrued-claim-blocks | If enabled, resets all playerdata accrued claim blocks to match total cost of claims owned. <br />Example: If a player has 5 basic claims with a total cost of 1000, this will set their accrued claim blocks to 1000. <br />Note: This will also reset all bonus claim blocks to 0. It is highly recommended to backup before using. | FALSE |
| reset-migrations | If enabled, resets all playerdata migration flags to allow for another migration. <br />Note: Use this with caution as it can easily mess up claim block data. It is highly recommended to backup before using. | FALSE |
| use-global-storage | Whether player data should be stored globally. | TRUE |

# PvP
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| combat-timeout | How long combat is considered to continue after the most recent damage. | 15 |

# Thread
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| executor-threads | The number of threads to use for GP's executor. | -1 |

# Town
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| auto-nature-restore | Whether survival towns will be automatically restored to nature when auto-deleted. | FALSE |
| clan-require-town | Requires a town to be owned for MCClans. <br />Note: This is for Sponge only. | TRUE |
| cleanup-task-interval | The interval in minutes for restoring blocks in an expired town. | 5 |
| creation-cost | The required amount of funds to create a town. <br />Note: This requires an Economy plugin. | 0.0 |

# Visual
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| hide-borders-when-using-wecui | Whether to hide the glowstone/gold block borders when using WECUI. | FALSE |
| hide-wecui-drag-visuals-2d | Whether drag visuals should be shown while creating a claim in 2D mode. | TRUE |
| claim-create-block | The visual block used during claim creation. | minecraft:diamond_block |
| admin-accent-block | The visual accent block used for admin claims. | minecraft:pumpkin |
| admin-corner-block | The visual corner block used for admin claims. | minecraft:glowstone |
| admin-filler-block | The visual filler block used for admin claims. | minecraft:pumpkin |
| basic-accent-block | The visual accent block used for basic claims. | minecraft:gold_block |
| basic-corner-block | The visual corner block used for basic claims. | minecraft:glowstone |
| basic-filler-block | The visual filler block used for basic claims. | minecraft:gold_block |
| error-accent-block | The visual accent block used to visualize an error in a claim. | minecraft:netherrack |
| error-corner-block | The visual corner block used to visualize an error in a claim. | minecraft:redstone_ore |
| error-filler-block | The visual filler block used to visualize an error in a claim. | minecraft:diamond_block |
| subdivision-accent-block | The visual accent block used for subdivision claims. | minecraft:white_wool or minecraft:wool for legacy versions |