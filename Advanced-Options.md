Options are a way to configure plugins using player/group contexts through your permission system, this gives you the benefit of being able to set different settings for different players, groups, worlds etc.

### LuckPerms

`/lp user/group <user|group> meta set <option> <value> [contexts]`

Ex1. Set create basic claim limit of 50 for a group called `vip`  
`/lp group vip meta set griefdefender.create-limit 50 gd_claim_type=basic`

Ex1. Set create basic claim limit of 50 for a group called `vip` on server mc01  
`/lp group vip meta set griefdefender.create-limit 50 gd_claim_type=basic server=mc01`

## Options Overview

Option                                           | Default Value | Description | 
-------------------------------------------------|---------------|--------------|
```griefdefender.abandon-return-ratio```       |   1.0         | The portion of basic claim blocks returned to a player when a basic claim is abandoned.
```griefdefender.blocks-accrued-per-hour```    |   120         | Blocks earned per hour. By default, each 'active' player should receive 6 blocks every 5 min. Note: The player must have moved at least 3 blocks since last delivery. If using 'wilderness-cuboids', this value is 30720 by default with 1536 blocks every 5 min to players. Minimum setting is 12 due to 5 minute check interval, setting it lower will result in no blocks accruing.
```griefdefender.create-mode```    | 0 | The default claiming mode set for players on login. (0 = 2D, 1 = 3D)
```griefdefender.create-limit```         |   20           | Maximum number of basic claims per player. (0 = unlimited)
```griefdefender.initial-blocks```       |   100         | The number of claim blocks a player has initially, by default. Note: If using 'wilderness-cuboids', this value is 25600 by default.
```griefdefender.max-accrued-blocks```   |   80000       | The limit on accrued blocks (over time). doesn't limit purchased or admin-gifted blocks. Note: If using 'wilderness-cuboids', this value is 20480000 by default.
```griefdefender.chest-expiration```     |   7           | Number of days of inactivity before an automatic chest claim will be deleted.
```griefdefender.expiration```    |   14          | Number of days of inactivity before a basic claim will be deleted.
```griefdefender.tax-expiration``` | 7		| Number of days after not paying taxes before an automatic chest claim will be frozen.
```griefdefender.tax-expiration-days-keep``` | 7 		| Number of days to keep a basic claim after frozen and before being deleted 
```griefdefender.tax-rate``` | 1.0 | Tax is calculated by the number of claimblocks in the basic claim. ```Number of claimblocks * tax-rate```
```griefdefender.min-level```<br>```griefdefender.max-level```    |   0/255          | The minimum/maximum level that a claim can be created in.
```griefdefender.min-size-x```<br>```griefdefender.max-size-x```    |   10/5000          | The min/max size in blocks that the x-axis can be.
```griefdefender.min-size-y```<br>```griefdefender.max-size-y```    |   5/256          | The min/max size in blocks that the y-axis can be.
```griefdefender.min-size-z```<br>```griefdefender.max-size-z```    |   10/5000          | The min/max size in blocks that the z-axis can be.

## Contexts

Context                                          |     Value     | Description | 
-------------------------------------------------|---------------|--------------|
```gd_claim_type```       |   ```admin```<br>```basic```<br>```subdivision```<br>```town```<br>```wilderness```  | Applies context to all claims of type specified.
```gd_claim_default```    |   ```admin```<br>```basic```<br>```subdivision```<br>```town```<br>```wilderness```  | Applies context as a default to all claims of type specified.
```gd_claim_override```   |   ```admin```<br>```basic```<br>```subdivision```<br>```town```<br>```wilderness```  | Applies context as an override to all claims of type specified.
