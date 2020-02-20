:warning: 在使用 GriefPrevention 迁移工具之前，请先备份您的数据（包括 Luckperms ）。    
以防万一，这里建议您在正式迁移数据之前先在测试用服务端上试验迁移功能。    
:warning: 当完成迁移后，所有用户的领地块数量数据都会作为元数据储存在 Luckperms 权限插件里。    
免费获取的领地块数据使用的元键值为 `griefdefender.accrued-blocks`  
自行购买的领地块数据使用的元键值为 `griefdefender.bonus-blocks`  
更多详细信息请参阅 https://github.com/lucko/LuckPerms/wiki/Prefixes,-Suffixes-&-Meta#meta

## Bukkit
 GriefDefender 支持从 GriefPrevention Bukkit 进行完整迁移。如果想迁移到 GriefDefender ，请按照下列步骤进行操作

1. 将 GriefDefender 的 jar 文件放入 plugins 文件夹
2. 从 plugins 文件夹中删除 GriefPrevention 的 jar 文件 
3. 启动服务端生成 GriefDefender 配置文件
4. 停止服务端
5. 在 ./plugins/GriefDefender/ 中找到并修改 global.conf 文件 
6. 找到以下部分
```
# List of migrators that convert old or other protection data into the current GD claim data format.
# Note: It is recommended to backup data before using.
migrator {
    # Set to true to enable the classic migrator.
    # Note: Migrates GP bukkit classic claim data and GPFlags data, if available, to current format.
    # Note: It is recommended to backup data before using.
    classic=false
    # Set to true to enable the legacy playerdata file migrator.
    # Note: Migrates legacy playerdata file format to permissions storage such as LuckPerms json or mysql storage.
    # Note: Before turning this on, make sure you properly set 'context-storage-type' in the the playerdata section of this config.
    # Note: It is HIGHLY recommended to backup your permissions database before running this migrator as all local playerdata files will be migrated to it.
    # Note: Do NOT run this migrator on more than one server if multiple servers share the same permissions database.
    playerdata=false
    # Set to true to enable WorldGuard data migrator.
    # Note: Only cuboid regions are supported.
    # Note: It is recommended to backup data before using.
    worldguard=false
}
```
7. 将 `classic` 设置为 `true`
8. 启动服务端    
如果操作正确，GriefDefender 将会把 `plugins/GriefPreventionData` 的所有数据全部迁移至 `plugins/GriefDefender` 里。  
迁移时会在控制台中显示迁移的详细信息。
9. 将 `classic` 设置为 `false` 以关闭迁移工具

## Sponge

:warning: 由于变动太大，迁移工具不会将原先的 `global.conf` 配置文件复制到 GriefDefender 里。您需要自己对照着 GP 的 `global.conf` 配置文件来修改 GD 中的配置文件。

1. 将 GriefDefender 的 jar 文件放入 mods 或 plugins 文件夹
2. 从 mods 或 plugins 文件夹中删除 GriefPrevention 的 jar 文件
3. 启动服务端生成 GriefDefender 配置文件
4. 停止服务端
5. 在 ./plugins/GriefDefender/ 中找到并修改 global.conf 文件 
6. 找到以下部分
```
# List of migrators that convert old or other protection data into the current GD claim data format.
# Note: It is recommended to backup data before using.
migrator {
    # Set to true to enable the griefprevention bukkit migrator.
    # Note: Migrates GP bukkit classic claim data and GPFlags data, if available, to current format.
    # Note: It is recommended to backup data before using.
    griefprevention-bukkit=false
    # Set to true to enable the griefprevention sponge migrator.
    # Note: Migrates GP sponge claim data to current format.
    # Note: It is recommended to backup data before using.
    griefprevention-sponge=false
    # Set to true to enable the legacy playerdata file migrator.
    # Note: Migrates legacy playerdata file format to permissions storage such as LuckPerms json or mysql storage.
    # Note: Before turning this on, make sure you properly set 'context-storage-type' in the the playerdata section of this config.
    # Note: It is HIGHLY recommended to backup your permissions database before running this migrator as all local playerdata files will be migrated to it.
    # Note: Do NOT run this migrator on more than one server if multiple servers share the same permissions database.
    playerdata=false
    # Set to true to enable RedProtect data migrator.
    # Note: All RedProtect data will be converted into basic claim data.
    red-protect=false
    # Set to true to enable WorldGuard data migrator.
    # Note: Only cuboid regions are supported.
    # Note: It is recommended to backup data before using.
    worldguard=false
}
```
7. 将 `griefprevention-sponge` 设置为 `true`
8. 将 `playerdata` 设置为 `true`
注意：在开启迁移工具之前建议先自行阅读一下注解，因为有些东西需要您了解一下。
9. 找到以下部分
```
playerdata {
    # Determines which claim block system to use for claims. (Default: AREA)
    # If set to VOLUME, claim blocks will use the chunk count system to balance 3d claiming.
    # If set to AREA, the standard 2d block count system will be used.
    claim-block-system=AREA
    # The context type used when storing playerdata within a permissions database.
    # Available types are : global, server, world. (Default: global)
    # Global will store data globally shared by all servers.
    # Server will store data per server. Note: This requires servername to be properly set in permissions config.
    # World will store data per world.
    context-storage-type=global
    ...
}
```
10. `context-storage-type` 需要设置为 `global`, `server`, 或 `world`，详细意思请查看注解。    
译者注：这里的意思是指权限插件在储存玩家数据时所使用的格式类型，没特殊需求的话默认即可。
11. 启动服务端    
如果操作正确，GriefDefender 将会把 `plugins/GriefPreventionData` 的所有数据全部迁移至 `plugins/GriefDefender` 里，包括权限数据。  
迁移时会在控制台中显示迁移的详细信息。
12. 将 `griefprevention-sponge` 设置为 `false` 以关闭迁移工具