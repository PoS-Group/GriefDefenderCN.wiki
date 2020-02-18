:warning: 在这个页面，我们会一步一步解释如何在你的Bukkit/Sponge服务端上使用GriefDefender. :warning: 

## 准备开始

### 需求

* [LuckPerms](https://luckperms.github.io/) 权限插件.  
> **注意: GD 只支持 LuckPerms 5.**

##### Sponge
* 最新的[Sponge]服务端.

##### Bukkit
* 最新的[Paper]或者[Spigot]服务端.

### 安装

:warning: 如果你使用`spark`插件, 请从 https://ci.lucko.me/job/spark/ 获取最新版本:warning: 

从spigot的插件网站下载最新版本的GriefDefender的jar文件. 确保你选择了正确的MineCraft版本, 并且注意保持检查更新! 下载完成后，将它放到你的服务器的plugins文件夹中.

现在启动你的服务器一次以便生成所有的配置文件，如果GriefDefender成功加载，你会在终端看到`[GriefDefender] Loaded successfully`。之后请关闭你的服务器并开始进行配置。

### 配置

> **注意: 这里有一些选项被设置为使用你的权限系统，你可以在[选项百科页面](https://github.com/bloodmc/GriefDefender/wiki/Advanced-Options)了解更多.**

所有的配置文件都可以在你的服务器的config或者plugins目录中的`GriefDefender`文件夹中找到。

```
config/
└── GriefDefender/
    ├── GlobalPlayerData/
    ├── Logs/
    ├── worlds/
    │   ├── minecraft/
    │   │   ├── normal/
    │   │   │   ├── world/
    │   │   │   │   ├── ClaimData/
    │   │   │   │   └── world.conf
    │   │   │   └── dimension.conf
    │   │   └── other...
    │   └── 
    ├── global.conf
    └── messages.conf
```

你可以在[配置文件](https://github.com/bloodmc/GriefDefender/wiki/Global-Config)中改变一系列的设定. 该文件含有详细的注解以解释每一个选项的作用. 这里有三种类型的设置:

* 全局
* 维度
* 世界

全局设置会影响服务器所有的维度和世界。 这是设置的默认等级。 维度设置文件只影响特定的维度或者相同维度的一组世界。这些类型的设置会覆盖全局设置文件。世界配置文件仅用于修改一个特定的世界。世界配置文件覆盖维度设置和全局设置。 

领地数据可以在该领地所在维度的文件夹里找到，例如，所有主世界的领地将保存在`config/GriefDefender/worlds/minecraft/overworld/world/ClaimData`里。

默认情况下，所有世界的玩家数据都可以在`GlobalPlayerData`文件夹中找到，该文件夹位于GriefDefender配置文件的根目录。如果你在`global.conf`文件中设置了`use-global-storage=false`，那么每个维度会单独存放它的玩家数据，这将会改变一些东西，例如在该维度自然获得的方块数量以及在特定维度经历的时间。  

### 权限

正确安装GriefDefender之后， 你需要给你的玩家权限以便他们能够圈地， 这些权限不会被默认给予。 对GD进行基础的设置，唯一需要给予玩家的权限是 `griefdefender.user.*`。 而对于管理员权限设置, 请使用 `griefdefender.admin.*`权限。

如果你想更加细微地调整权限，你可以在这里找到所有权限 [这里](https://github.com/bloodmc/GriefDefender/wiki/Permissions) 以及一个包含了所有指令权限和使用的列表[这里](https://github.com/bloodmc/GriefDefender/wiki/Commands-Usage-&-Permissions). 

要应用以上权限到LuckPerms，请执行以下指令

```
/lp group <defaultgroup> permission set griefdefender.user.*
```

请将´defaultgroup´替换为你自己的默认组, 如果你没有默认组请使用"default"。

[Paper]: https://github.com/PaperMC/Paper.git
[Spigot]: https://www.spigotmc.org/wiki/buildtools/
[Sponge]: https://www.spongepowered.org/downloads