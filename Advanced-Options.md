`选项`是一种配合权限管理系统进行配置修改的方式，这将会让你更加方便的对不同的玩家、权限组甚至世界进行单独控制。

## 内置命令

Options 支持相同格式的 flags  

领地 - `/claimoption <option> <value> [context[key=value]]`  
玩家 - `/cop <player> <option> <value> [context[key=value]]`  
组 - `/cog <group> <option> <value> [context[key=value]]`  

### 例子  

* 当玩家进入领地后从控制台发送欢迎消息。  
`/claimoption player-command-enter "/tellraw %player% [\"\",{\"text\":\"Welcome %player%!\",\"color\":\"gold\"},{\"text\":\"\\nYou are visiting %owner%s claim.\\nEnjoy your stay!\\n\\n-\"}]" context[run_for=member, run_as=console]`  
* 给 vip 组的基础领地 `create-limit` 默认值设为 100 。  
`/cog vip create-limit 100 context[default=basic]`  
* 给玩家 JoeSmith 的基础领地 `expiration` 默认值设为 30 天。
`/cop JoeSmith expiration 30 context[default=basic]`  


不带任何参数输入 `/claimoption` 时将会打开你当前所站在的领地设置 GUI。

## LuckPerms

`/lp user/group <user|group> meta set <option> <value> [contexts]`

示例1: 将所有服务器的 `vip` 组的基础领地创建数量限制设为 50   
`/lp group vip meta set griefdefender.create-limit 50 gd_claim_default=basic server=global`

示例2: 将 mc01 服务器的 `vip` 组的基础领地创建数量限制设为 50   
`/lp group vip meta set griefdefender.create-limit 50 gd_claim_default=basic server=mc01`

## 选项概述

选项                                           | 默认值 | 描述 | 
-------------------------------------------------|---------------|--------------|
```griefdefender.abandon-delay```  | 0 | 玩家需要等待指定的天数才能删除新创建的领地。
```griefdefender.abandon-return-ratio```       |   1.0         | 玩家删除基础领地时，返还领地块数量的倍率。
```griefdefender.accrued-blocks```       |   0        | The total number of claim blocks accrued by a player.  Note: This does not account for bonus blocks, and has no use/effect being set on a group.
```griefdefender.blocks-accrued-per-hour```    |   120         | Blocks earned per hour. By default, each 'active' player should receive 6 blocks every 5 min.  Note: The player must have moved at least 3 blocks since last delivery. If using 'wilderness-cuboids', this value is 30720 by default with 1536 blocks every 5 min to players. Minimum setting is 12 due to 5 minute check interval, setting it lower will result in no blocks accruing.
```griefdefender.bonus-blocks```       |   0        | The total number of bonus claim blocks given to a player, and has no use/effect being set on a group.
```griefdefender.chest-expiration```     |   7           | Number of days of inactivity before an automatic chest claim will be deleted.
```griefdefender.create-mode```    | area | The default claiming mode set for players on login. (area = 2D, volume = 3D)
```griefdefender.create-limit```         |   -1           | Maximum number of basic claims per player. (-1 = unlimited)
```griefdefender.economy-block-cost``` | 0.0 | The economy amount to charge per block of a claim.  Note: If set to 0 or less, the buy block feature will be disabled.
```griefdefender.economy-block-sell-return``` | 0.0 | The return ratio for selling claim blocks. Note: If set to 0 or less, the sell block feature will be disabled.
```griefdefender.expiration```    |   14          | Number of days of inactivity before a basic claim will be deleted.
```griefdefender.initial-blocks```       |   120         | The number of bonus starter claim blocks a player has initially. <br />Note: This number is not counted as part of accrued blocks. <br />Note: If using 'wilderness-cuboids', this value is 25600 by default.
```griefdefender.max-accrued-blocks```   |   80000       | The limit on accrued blocks (over time). doesn't limit purchased or admin-gifted blocks. Note: If using 'wilderness-cuboids', this value is 20480000 by default.
```griefdefender.min-level```<br>```griefdefender.max-level```    |   0/255          | The minimum/maximum level that a claim can be created in.
```griefdefender.min-size-x```<br>```griefdefender.max-size-x```    |   10/5000          | The min/max size in blocks that the x-axis can be.
```griefdefender.min-size-y```<br>```griefdefender.max-size-y```    |   5/256          | The min/max size in blocks that the y-axis can be.
```griefdefender.min-size-z```<br>```griefdefender.max-size-z```    |   10/5000          | The min/max size in blocks that the z-axis can be.
```griefdefender.player-command-enter``` | undefined | Used for executing a command on claim enter with specific contexts. Accepts the following placeholders : %player%, %owner%, %uuid%, %world%, %server%, %location%
```griefdefender.player-command-exit``` | undefined | Used for executing a command on claim exit with specific contexts. Accepts the following placeholders : %player%, %owner%, %uuid%, %world%, %server%, %location%
```griefdefender.player-deny-flight``` | false | Used to determine if a player is unable to fly in a claim.  Note: This does not give players the ability to fly, it merely removes the ability if set. This provides the greatest compatibility with plugins.
```griefdefender.player-deny-godmode``` | false | Used to determine if a player can be in godmode within a claim.  Note: This does not give players the ability to be in godmode, it merely removes the ability if set. This provides the greatest compatibility with plugins.
```griefdefender.player-deny-hunger``` | false | Used to if a player's hunger is denied in a claim.
```griefdefender.player-gamemode``` | undefined | Used to determine the gamemode of a player in a claim. Accepts the following values : ADVENTURE, CREATIVE, SURVIVAL, SPECTATOR, UNDEFINED.
```griefdefender.player-health-regen``` | 0.0 | Used to set the health regen amount for a player in a claim.  Note: If the player is at max health, this will have no effect.
```griefdefender.player-keep-inventory``` | undefined | Used to determine if a player can keep inventory after death in a claim.
```griefdefender.player-keep-level``` | undefined | Used to determine if a player can keep their level after death in a claim.
```griefdefender.player-teleport-delay``` | undefined | Used to determine the delay before teleporting a player to a new location.
```griefdefender.player-walk-speed``` | -1.0 | Used to set a player's walk speed in a claim.  Note: (-1 = undefined)
```griefdefender.player-weather``` | undefined | Used to a player's weather in a claim. Supported types are clear and rain.
```griefdefender.pvp``` | undefined | Used to determine if players can combat each other.
```griefdefender.pvp-combat-command``` | false | Used to determine if a player can use commands during PvP combat.
```griefdefender.pvp-combat-teleport``` | false | Used to determine if a player can teleport during PvP combat.
```griefdefender.pvp-combat-timeout``` | 15 | Used to determine how many seconds PvP combat is considered to continue after the most recent damage.
```griefdefender.radius-inspect``` | 100 | The radius in blocks used to search for nearby claims while inspecting.
```griefdefender.spawn-limit``` | 0 | The limit of entity spawns a claim can have.
```griefdefender.tax-expiration``` | 7		| Number of days after not paying taxes before an automatic chest claim will be frozen.
```griefdefender.tax-expiration-days-keep``` | 7 		| Number of days to keep a basic claim after frozen and before being deleted 
```griefdefender.tax-rate``` | 1.0 | Tax is calculated by the number of claimblocks in the basic claim. ```Number of claimblocks * tax-rate```

## Contexts

Context                                          |     Value     | Description | 
-------------------------------------------------|---------------|--------------|
```gd_claim_default```    |   ```admin```<br>```basic```<br>```subdivision```<br>```town```<br>```wilderness```  | Applies context as a default to all claims of type specified. <br />Note: Use `global` as value to apply to all types.
```gd_claim_override```   |   ```admin```<br>```basic```<br>```subdivision```<br>```town```<br>```wilderness```  | Applies context as an override to all claims of type specified. <br />Note: Use `global` as value to apply to all types.
