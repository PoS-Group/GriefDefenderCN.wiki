
# 指令总览

附加参数: \<必须的\> [可选的]

### 领地

* [/gd abandon claim](https://github.com/PoS-Group/GriefDefenderCN/wiki/Commands#gd-abandon-claim)
* [/gd abandon all](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-abandon-all)
* [/gd abandon top](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-abandon-top)
* [/gd buy blocks [numberOfBlocks]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-buy-blocks)
* [/gd buy claim](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-buy-claim)
* [/gd claim contract \<amount\> [direction]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-contract)
* [/gd claim create \<radius\> [type] [player]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-create)
* [/gd claim expand \<amount\> [direction]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-expand)
* [/gd claim farewell \<message\>](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-farewell)
* [/gd claim greeting \<message\>](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-greeting)
* [/gd claim info [id]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-info)
* [/gd claim inherit](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-inherit)
* [/gd claim list [\<player\> [world]]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-list)
* [/gd claim name [name]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-name)
* [/gd claim setspawn](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-setspawn)
* [/gd claim spawn](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-spawn)
* [/gd claim transfer [player]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-transfer)
* [/gd claim we](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-we)
* [/gd cuboid](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-cuboid)
* [/gd mode basic](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-mode-basic)
* [/gd mode subdivide](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-mode-subdivide)
* [/gd mode town](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-mode-town)
* [/gd player info \<player\> \<world\>|\<player\>|[\<world\>]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-player-info-player-worldplayerworld)
* [/gd sell blocks [numberOfBlocks]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-sell-blocks)
* [/gd sell claim \<price\>](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-sell-claim-price)

### 权限
* [/gd flag debug](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-flag-debug)
* [/gd flag claim [\<flag\> \<target\> \<value\> [context[key=value]]]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-flag-claim)
* [/gd flag group \<group\> [\<flag\> \<target\> \<value\> [context[key=value]]]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-flag-group)
* [/gd flag player \<player\> [\<flag\> \<target\> \<value\> [context[key=value]]]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-flag-player)
* [/gd flag reset](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-flag-reset)

### Options
* [/gd option [\<option\> \<value\>]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-option-claim)
* [/gd option group \<group\> [\<option\> \<value\>]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-option-group)
* [/gd option player \<player\> [\<option\> \<value\>]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-option-player)

### 信任 

注意：如果你想信任所有玩家请使用`public`。

* [/gd trust player \<player\>|public <accessor|container|builder|manager> ](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-trust-player)
* [/gd trust group \<group\>|public <accessor|container|builder|manager> ](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-trust-group)
* [/gd trustall player \<player\>|public](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-trustall-player)
* [/gd trustall group \<group\>|public](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-trustall-group)
* [/gd untrust player \<player\>|public ](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-untrust-player)
* [/gd untrust group \<group\>|public ](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-untrust-group)
* [/gd untrustall player \<player\>|public](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-untrustall-player)
* [/gd untrustall group \<group\>|public](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-untrustall-group)
* [/gd trust list](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-trust-list)

### 管理

* [/gd ban [hand | \<type\> \<target\> [\<message\>]]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-ban)
* [/gd claim clear \<target\> [\<claim\> [\<world\>]]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-clear)
* [/gd claim ignore](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-ignore)
* [/gd claim restore](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-restore)
* [/gd claim schematic \<create|delete\> <name>](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-claim-schematic)
* [/gd delete claim](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-delete-claim)
* [/gd delete all [player]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-delete-all)
* [/gd delete alladmin](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-delete-alladmin)
* [/gd mode admin](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-mode-admin)
* [/gd mode nature](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-mode-nature)
* [/gd permission group \<group\> [\<permission\> \<value\>]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-permission-group)
* [/gd permission player \<player\> [\<permission\> \<value\>]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-permission-player)
* [/gd player setbonusblocks \<player\> \<amount\> [world]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-player-setbonusblocks)
* [/gd player setaccruedblocks \<player\> \<amount\> [\<world\>]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-player-setaccruedblocks)
* [/gd debug \<on\>\<off\>\<record\>\<paste\> [\<player\>]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gp-debug)
* [/gd reload](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-reload)
* [/gd unban [hand | \<type\> \<target\>]](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-unban)

### 核心指令

* [/gd](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd)

### 杂项

* [/gd version](https://github.com/bloodmc/GriefDefender/wiki/Commands#gd-version)


# 指令详述

### 领地
___
#### `/gd abandon claim`
放弃一个领地

___
#### `/gd abandon all`
放弃你的所有领地

___
#### `/gd abandon top`
放弃一个领地以及该领地所有子领地

___
#### `/gd buy blocks`
**别名**: `buyblocks`  
**参数**: `<方块数量>`  

使用服务器货币购买额外的领地方块。如果服务器没有安装经济插件将不会起作用。

___
#### `/gd buy claim`

查看待出售领地列表。点击[Buy]以购买领地。

___
#### `/gd claim contract`
**别名**: `claimcontract`, `contractclaim`  
**参数**: `<数量> [方向]`  

根据你所面对的方向收缩领地的大小。   

___
#### `/gd claim create`
**别名**: `claimcreate`  
**参数**: `<半径> [类型] [玩家]`  

围绕玩家所在位置创建一个领地 

___
#### `/gd claim expand`
**别名**: `claimexpand`, `expandclaim`  
**参数**: `<数量> [方向]`  
根据你所面对的方向扩展领地。  

___
#### `/gd claim farewell`
**参数**: `<消息>`  
为你的领地设置告别信息

要清除它请使用 `/gd claim farewell clear`

___
#### `/gd claim greeting`
**参数**: `<消息>`  
为你的领地设置问候信息

要清除它请使用 `/gd claim greeting clear`

___
#### `/gd claim info`
**别名**: `claiminfo`  
**参数**: `[id]`  

根据你所处的领地或者根据领地id获取领地的信息。

___
#### `/gd claim inherit`
**别名**: `inherit`  

切换父领地继承模式

___
#### `/gd claim list`
**别名**: `claimlist`  
**参数**: `[<玩家> [世界]]`  

列出一个玩家的领地信息

___
#### `/gd claim name`
**参数**: `<名字>`  
为你的领地设置名字

___
#### `/gd claim setspawn`
**别名**: `claimsetspawn`  

将你目前所站的位置设置为领地出生点。

___
#### `/gd claim spawn`
**别名**: `claimspawn`  

传送到你的领地出生点，如果存在的话。

___
#### `/gd claim transfer`
**别名**: `transferclaim`  
**参数**: `<玩家>`  

转让你当前所站着的领地给一个玩家。

___
#### `/gd claim we`
将使用WorldEdit插件选定的范围圈为领地。
注意：如果服务器没有安装WorldEdit该指令将不会生效。

___
#### `/gd cuboid`
**别名**: `cuboid`  

切换3D领地模式。

___
#### `/gd mode basic`
**别名**: `modebasic`

将铲子工具切换为基础领地模式。

___
#### `/gd mode subdivide`
**别名**: `modesubdivide`  

将铲子工具切换为子领地模式，用于创建你的子领地。

___
#### `/gd player info`
**参数**: `<玩家> <世界>|<玩家>|[<世界>]`  
获取一个玩家以及他的领地方块数信息。

___
#### `/gd sell blocks`
**别名**: `sellblocks`  
**参数**: `<方块数量>`  

出售你的领地方块以获取服务器货币。如果服务器没有安装经济插件将不会工作。

___
#### `/gd sell claim`
**参数**: `<价格>`  
将你的领地按指定价格出售。要禁用出售，请将价格设置为-1或者在/claiminfo中将ForSale（用于出售）设置为false。


### Flags

___
#### `/gd flag debug`
**别名**: `cfd`

切换领地flag调试模式

___
#### `/gd flag claim`
**别名**: `cf`  
**参数**: `[<flag> <目标对象> <值> context[key=value]]`  

获取/设置你当前所在领地的flags。

___
#### `/gd flag group`
**别名**: `cfg`  
**参数**: `<组> <flag> <目标对象> <值> context[key=value]]`  

获取/设置你当前所在领地的flags，针对用户组。

___
#### `/gd flag player`
**别名**: `cfp`  
**参数**: `<玩家> <flag> <目标对象> <值> context[key=value]]`  

为玩家添加flag权限。

___
#### `/gd flag reset`
**别名**: `cfr`

重设一个领地为初始值。


### 选项
___
#### `/gd option claim `
**别名**: `co`  
**参数**: `[<选项> <值>]`  

获取/设置你所在领地的选项。

___
#### `/gd option group`
**别名**: `cog`  
**参数**: `<组> [<选项> <值>]`  

获取/设置你所在领地的选项，针对用户组。

___
#### `/gd option player`
**别名**: `cop`  
**参数**: `<玩家> [<选项> <值>]`  

获取/设置你所在领地的选项，针对单个玩家。


### 信任
注意: `public` 意味着所有玩家.
___
#### `/gd trust player`
*Accessor*: `允许一个玩家进入你的领地并使用你的床`  
*Container*: `允许一个玩家与你领地中的容器、作物、动物、床、按钮和拉杆交互`  
*Builder*: `允许一个玩家修改你的领地的禁足设置`  
*Manager*: `允许一个玩家修改以上所有权限以及领地设置`  
**别名**: `trust`  
**参数**: `<玩家>|public <信任类型>`  

允许一个玩家使用你的领地。

___
#### `/gd trust group`
*Accessor*: `允许一个组的玩家进入你的领地并使用你的床`  
*Container*: `允许一个组的玩家与你领地中的容器、作物、动物、床、按钮和拉杆交互`  
*Builder*: `允许一个组的玩家修改你的领地的禁足设置`  
*Manager*: `允许一个组的玩家修改以上所有权限以及领地设置`  
**别名**: `trustgroup`  
**参数**: `<组>|public <信任类型>`  

允许一个组的玩家使用你的领地

___
#### `/gd trustall player`
*Accessor*: `允许一个玩家进入你所有领地并使用你的床`  
*Container*: `允许一个玩家与你所有领地中的容器、作物、动物、床、按钮和拉杆交互`  
*Builder*: `允许一个玩家修改你所有领地的禁足设置`  
*Manager*: `允许一个玩家修改你所有领地的以上权限以及领地设置`   
**别名**: `trust`  
**参数**: `<玩家>|public <信任类型>`  

允许一个玩家使用你的***所有***领地。

___
#### `/gd trustall group`
*Accessor*: `允许一个组的玩家进入你所有领地并使用你的床`  
*Container*: `允许一个组的玩家与你所有领地中的容器、作物、动物、床、按钮和拉杆交互`  
*Builder*: `允许一个组的玩家修改你所有领地的禁足设置`  
*Manager*: `允许一个组的玩家修改你所有领地的以上权限以及领地设置`   
**别名**: `trustallgroup`  
**参数**: `<组>|public <信任类型>`  

允许一个组的玩家使用你的***所有***领地。

___
#### `/gd untrust player`
**别名**: `untrust`  
**参数**: `<玩家>|public`  

撤销一个玩家对你的领地的使用（访问）权限。

___
#### `/gd untrust group`
**别名**: `untrustgroup`  
**参数**: `<组>|public`  

撤销一个用户组对你的领地的使用（访问）权限。

___
#### `/gd untrustall player`  
**别名**: `untrustall`  
**参数**: `<玩家>|public`  

撤销一个玩家对你***所有***的领地的使用（访问）权限。

___
#### `/untrustall group`
**别名**: `untrustallgroup`  
**参数**: `<组>|public`  

撤销一个用户组对你***所有***的领地的使用（访问）权限。
___
#### `/gd trust list`
列出当前所在领地的所有权限
Lists permissions for the claim you're standing in


### 管理

___
#### `/gd ban`  
**别名**: `claimban`  
**参数**: `hand | <类型> <目标对象> [<信息>]`  
注意: 有效类型为 `entity`（实体）， `item`（物品）， `block`（方块）  
禁用目标对象或者手中持有的物品。

___
#### `/gd player adjustbonusblocks`
**别名**: `adjustbonusblocks`  
**参数**: `<玩家> <数量> [世界]`  

增加或者扣减一个玩家的奖励领地方块

___
#### `/gd player setaccruedblocks`
**别名**: `setaccruedblocks`  
**参数**: `<玩家> <数量> [<世界>]`  

更新（设置）一个玩家自然增长（获得）的领地方块的总数。

___
#### `/gd mode admin`
**别名**: `modeadmin`  

切换铲子工具为管理员领地模式

___
#### `/gd delete claim`
**别名**: `deleteclaim`  

删除你当前所在的领地，即便该领地不属于你。

___
#### `/gd delete all`
**别名**: `deleteall`  
**参数**: `[玩家]`  

删除一个玩家的所有领地。

___
#### `/gd delete alladmin`
删除所有管理员领地

___
#### `/gd claim ignore`
**别名**: `ignoreclaims`  

切换领地忽略模式

___
#### `/gd claim clear`
**参数**: `<目标对象> [<领地> [<世界>]]`  
允许清理一个或多个领地的实体。

___
#### `/gd permission group`
**别名**: `cpg`  
**参数**: `<组> [<权限> <值>]`  

基于领地设置一个用户组的权限。

___
#### `/gd permission player`
**别名**: `cpp`  
**参数**: `<玩家> [<权限> <值>]`  

基于领地设置一个玩家的权限。

___
#### `/gd mode nature`   
**别名**: `rn`  

切换铲子工具为修复模式。

___
#### `/gd debug`   
**参数**: `<on>|<off>|<record>|<paste> [<玩家>]`  
切换调试模式

___
#### `/gd reload`  
重载GriefDefender的配置

___
#### `/gd schematic`  
**别名**: `claimschematic`  
**参数**: `<create|delete> <名字>`  
管理领地schemetics（图形样式，参考创世神）。使用'/claimschematic create <样式名称>'以建立一个领地的在线备份。

___
#### `/gd unban`  
**别名**: `claimunban`  
**参数**: `hand | <类型> <目标对象> [<消息>]`   
注意：有效的类型为`entity`， `item`， `block`   
解除目标物品的禁用，使其可以被使用。


### 杂项

___
#### `/gd`  
列出每个指令的详细信息。

