:warning: 在使用 WorldGuard 迁移工具之前，请先备份您的数据（包括 Luckperms ）。    以防万一，这里建议您在正式迁移数据之前先在测试用服务端上试验迁移功能。

### GriefDefender 支持从 WorldGuard 迁移矩形区域。如果想迁移到 GriefDefender ，请按照下列步骤进行操作

### 目前的局限
* 仅支持矩形区域。
* 不支持重叠的区域。
* 不支持自定义 flags 。(将在未来的版本中支持)

当前支持下列 WG 的 flags 属性的迁移:
```
allowed-cmds
block-break
block-place
block-trampling
blocked-cmds
build
chest-access
chorus-fruit-teleport
creeper-explosion
crop-growth
damage-animals
deny-spawn
enderdragon-block-damage
enderman-grief
enderpearl
entity-item-frame-destroy
entity-painting-destroy
entry
exit
exp-drop
fall-damage
farewell
fire-spread
firework-damage
ghast-fireball
grass-growth
greeting
interact
invincible
item-drop
item-pickup
lava-fire
lava-flow
leaf-decay
lighter
lightning
mob-damage
mob-spawning
mushroom-growth
other-explosion
pvp
ride
sleep
snowman-trail
tnt
use
vehicle-place
vine-growth
water-flow
wither-damage
```

### 不支持下列 flags 的迁移但是可以通过 GD 的 API 进行处理
```
deny-message
entry-deny-message
exit-deny-message
exit-override
notify-enter
notify-exit
```

## 迁移步骤
1. 将 GriefDefender 的 jar 文件放入 plugins 文件夹
2. 从 plugins 文件夹中删除 WorldGuard 的 jar 文件
3. 启动服务端生成 GriefDefender 配置文件
4. 停止服务端
5. 在 ./plugins/GriefDefender/ 中找到并修改 global.conf 文件
6. 找到以下部分
```
# Set to true to enable WorldGuard data migrator.
# Note: Only cuboid regions are supported.
# Note: It is recommended to backup data before using.
worldguard=false
```
7. 将 `worldguard` 设置为 `true`
8. 启动服务端    
如果操作正确，GriefDefender 将会把 `plugins/WorldGuard/data/<worldname>` 中每个世界的数据都迁移至 `plugins/GriefDefender` 里。
迁移时会在控制台中显示迁移的详细信息。