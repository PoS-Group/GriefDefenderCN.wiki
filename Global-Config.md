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


```
# Used to define a group of custom flags for players/admins.
# Each group defined will be displayed in the flag GUI for users.
# Groups can have the following settings : 
#    enabled=<true|false>: Whether the group is enabled.
#    admin-group=<true|false>: Whether this group is considered for admin use only.
#    hover=<text>: The hover text to be displayed when hovering over group name in GUI.
#    title=<text>: The title text to be used for TAB display.
#    value=<true|false>: This is used to set a default value for the flag definition. It is only used in conjunction with 'override=<type>, default=<type> settings.
#    contexts=["key=value"]: A list of optional definition contexts that will be applied to all permissions.
# Note: This is primary used with 'default' and 'override' contexts. Ex. contexts=["default=global"]
# Each group will have an associated permission in order to be viewable.
# The 'user' group will use the permission : 'griefdefender.custom.flag.group.user'
# The 'admin' group will use the permission : 'griefdefender.custom.flag.group.admin'
# Within each group, you can define flag definitions.
# Each flag definition must be defined in the following format:
# enabled: Controls whether the definition is enabled. Accepts a value of 'true' or 'false'
# description: The flag description to display on hover. Uses the legacy text format.
# permissions: The list of permissions to link to definition. Each permission accepts the following contexts :
#    flag=<linked-flag>: This context is used to link the permission to a GD specific flag. Ex. 'flag=block-break' would link permission to GD's block-break flag
#    source=<id>: This context is used to specify a source id such as 'minecraft:creeper'.
#    target=<id>: This context is used to specify a target id such as 'minecraft:chest'.
#    state=<properties>: This context is used to specify a blockstate property such as 'state=lit:true'.
# Note: Required if no source or target context is specified, the permission will default to ALL.
# Note: Available contexts are : flag, source, target, state, used_item, item_name
# These contexts may change, See https://github.com/bloodmc/GriefDefender/wiki for latest information.
```


# Default Permissions
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| default-claim-flags | The default flag settings used by claims. The group name represents the claim type.<br />Ex: The group admin will ONLY affect admin claims.<br />Supported groups are : global, admin, basic, subdivision, town, and wilderness.<br />Note: Global represents all claim types.<br />Note: Specific types, such as wilderness, have higher priority than global.<br />Note: Defaults do not force flags onto user claims. A newly created claim will have no flags set and use these default settings until a claim owner sets flags. | [ ] |
| default-user-options | The default user options for all players. <br />Note: Setting default claim type options will override this. | [ ] |
| default-user-basic-options | The default options applied to users for basic claims. <br />Note: These options override default global options. | [ ] |
| default-user-subdivision-options | The default options applied to users for subdivisions. <br />Note: These options override default global options. | [ ] |
| default-user-town-options | The default options applied to users for towns. <br />Note: These options override default global options. | [ ] |

# Economy
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| economy-mode | Uses economy instead of player claim blocks for claim creation. If true, disables the claim block system in favor of economy. <br />Note: Using this mode disables the '/buyblocks' command as claim creation will pull funds directly from a player's economy balance. <br />Note: If players have existing claimblocks from past configurations, they can use the '/sellblocks' command to convert remainder to currency. | FALSE |
| use-claim-block-task | Claim blocks earned will be converted to economy based on 'claim-block-cost'. <br />Note: This setting can only be used if 'economy-mode' is true. | FALSE |

# General
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| max-claim-inspection-distance | The max claim inspection block distance. | 100 |

# Message
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| locale | Set the locale to use for GP messages. Available languages: de_DE, en_US, fr_FR, ru_RU. The data is stored under assets in jar. <br />Note: The language code must be lowercase and the country code must be uppercase. | "en_US" |
| enter-exit-show-gd-prefix | Whether GD prefix should be shown in enter/exit claim messages. | true |
| enter-exit-chat-type | The default chat type to use when sending enter/claim messages to a player. (0 = Chat, 1 = ActionBar, 2 = Title) | 0 |

# Migrators
## Bukkit
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| classic | Set to true to enable the classic migrator. <br />Note: Migrates GP bukkit classic claim data and GPFlags data, if available, to current format.<br />Note: It is recommended to backup data before using. | FALSE | 
| worldguard | Set to true to enable WorldGuard data migrator. <br />Note: Only cuboid regions are supported. <br />Note: It is recommended to backup data before using. | FALSE |

## Sponge
| Variable | Description | Default Value |
| --------- | ----------- | ----------- |
| griefprevention-bukkit | Set to true to enable the griefprevention bukkit migrator. <br />Note: Migrates GP bukkit classic claim data and GPFlags data, if available, to current format. <br />Note: It is recommended to backup data before using. | FALSE |
| griefprevention-sponge | Set to true to enable the griefprevention sponge migrator. <br />Note: Migrates GP sponge claim data to current format. <br />Note: It is recommended to backup data before using. | FALSE |
| red-protect | Set to true to enable RedProtect data migrator. <br />Note: All RedProtect data will be converted into basic claim data. | FALSE |
| worldguard | Set to true to enable WorldGuard data migrator. <br />Note: Only cuboid regions are supported. <br />Note: It is recommended to backup data before using. | FALSE |


# Player Data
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