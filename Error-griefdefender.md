[17:39:51] [Server thread/INFO]: [GriefDefender] Enabling GriefDefender v1.2.5
[17:39:51] [Server thread/INFO]: [GriefDefender] Loading libraries...
[17:39:51] [Server thread/INFO]: [GriefDefender] GriefDefender boot start.
[17:39:52] [Server thread/INFO]: [GriefDefender] Loading configuration...
[17:39:52] [Server thread/ERROR]: [GriefDefender] Failed to load configuration at path /home/container/./plugins/GriefDefender/global.conf
[17:39:52] [Server thread/WARN]: com.griefdefender.lib.configurate.objectmapping.ObjectMappingException: Unable to create instance of target class class com.griefdefender.configuration.type.GlobalConfig
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.lib.configurate.objectmapping.ObjectMapper.constructObject(ObjectMapper.java:236)
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.lib.configurate.objectmapping.ObjectMapper.bindToNew(ObjectMapper.java:268)
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.configuration.GriefDefenderConfig.<init>(GriefDefenderConfig.java:91)
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.GriefDefenderPlugin.loadConfig(GriefDefenderPlugin.java:841)
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.GriefDefenderPlugin.onEnable(GriefDefenderPlugin.java:434)
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.GDBootstrap.onEnable(GDBootstrap.java:122)
[17:39:52] [Server thread/WARN]: 	at org.bukkit.plugin.java.JavaPlugin.setEnabled(JavaPlugin.java:263)
[17:39:52] [Server thread/WARN]: 	at org.bukkit.plugin.java.JavaPluginLoader.enablePlugin(JavaPluginLoader.java:338)
[17:39:52] [Server thread/WARN]: 	at org.bukkit.plugin.SimplePluginManager.enablePlugin(SimplePluginManager.java:420)
[17:39:52] [Server thread/WARN]: 	at org.bukkit.craftbukkit.v1_15_R1.CraftServer.enablePlugin(CraftServer.java:468)
[17:39:52] [Server thread/WARN]: 	at org.bukkit.craftbukkit.v1_15_R1.CraftServer.enablePlugins(CraftServer.java:382)
[17:39:52] [Server thread/WARN]: 	at net.minecraft.server.v1_15_R1.DedicatedServer.init(DedicatedServer.java:227)
[17:39:52] [Server thread/WARN]: 	at net.minecraft.server.v1_15_R1.MinecraftServer.run(MinecraftServer.java:884)
[17:39:52] [Server thread/WARN]: 	at java.lang.Thread.run(Thread.java:748)
[17:39:52] [Server thread/WARN]: Caused by: java.lang.reflect.InvocationTargetException
[17:39:52] [Server thread/WARN]: 	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
[17:39:52] [Server thread/WARN]: 	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
[17:39:52] [Server thread/WARN]: 	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
[17:39:52] [Server thread/WARN]: 	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.lib.configurate.objectmapping.ObjectMapper.constructObject(ObjectMapper.java:234)
[17:39:52] [Server thread/WARN]: 	... 13 more
[17:39:52] [Server thread/WARN]: Caused by: java.lang.NoSuchFieldError: ACCRUED_BLOCKS
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.configuration.category.DefaultPermissionCategory.<init>(DefaultPermissionCategory.java:80)
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.configuration.type.GlobalConfig.<init>(GlobalConfig.java:84)
[17:39:52] [Server thread/WARN]: 	... 18 more
[17:39:52] [Server thread/WARN]: java.lang.NullPointerException
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.configuration.GriefDefenderConfig.getConfig(GriefDefenderConfig.java:109)
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.GriefDefenderPlugin.loadConfig(GriefDefenderPlugin.java:842)
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.GriefDefenderPlugin.onEnable(GriefDefenderPlugin.java:434)
[17:39:52] [Server thread/WARN]: 	at com.griefdefender.GDBootstrap.onEnable(GDBootstrap.java:122)
[17:39:52] [Server thread/WARN]: 	at org.bukkit.plugin.java.JavaPlugin.setEnabled(JavaPlugin.java:263)
[17:39:52] [Server thread/WARN]: 	at org.bukkit.plugin.java.JavaPluginLoader.enablePlugin(JavaPluginLoader.java:338)
[17:39:52] [Server thread/WARN]: 	at org.bukkit.plugin.SimplePluginManager.enablePlugin(SimplePluginManager.java:420)
[17:39:52] [Server thread/WARN]: 	at org.bukkit.craftbukkit.v1_15_R1.CraftServer.enablePlugin(CraftServer.java:468)
[17:39:52] [Server thread/WARN]: 	at org.bukkit.craftbukkit.v1_15_R1.CraftServer.enablePlugins(CraftServer.java:382)
[17:39:52] [Server thread/WARN]: 	at net.minecraft.server.v1_15_R1.DedicatedServer.init(DedicatedServer.java:227)
[17:39:52] [Server thread/WARN]: 	at net.minecraft.server.v1_15_R1.MinecraftServer.run(MinecraftServer.java:884)
[17:39:52] [Server thread/WARN]: 	at java.lang.Thread.run(Thread.java:748)
[17:39:52] [Server thread/ERROR]: Error occurred while enabling GriefDefender v1.2.5 (Is it up to date?)
java.lang.NullPointerException: null
	at com.griefdefender.configuration.GriefDefenderConfig.getConfig(GriefDefenderConfig.java:109) ~[?:?]
	at com.griefdefender.GriefDefenderPlugin.onEnable(GriefDefenderPlugin.java:436) ~[?:?]
	at com.griefdefender.GDBootstrap.onEnable(GDBootstrap.java:122) ~[?:?]
	at org.bukkit.plugin.java.JavaPlugin.setEnabled(JavaPlugin.java:263) ~[patched_1.15.1.jar:git-Paper-50]
	at org.bukkit.plugin.java.JavaPluginLoader.enablePlugin(JavaPluginLoader.java:338) ~[patched_1.15.1.jar:git-Paper-50]
	at org.bukkit.plugin.SimplePluginManager.enablePlugin(SimplePluginManager.java:420) ~[patched_1.15.1.jar:git-Paper-50]
	at org.bukkit.craftbukkit.v1_15_R1.CraftServer.enablePlugin(CraftServer.java:468) ~[patched_1.15.1.jar:git-Paper-50]
	at org.bukkit.craftbukkit.v1_15_R1.CraftServer.enablePlugins(CraftServer.java:382) ~[patched_1.15.1.jar:git-Paper-50]
	at net.minecraft.server.v1_15_R1.DedicatedServer.init(DedicatedServer.java:227) ~[patched_1.15.1.jar:git-Paper-50]
	at net.minecraft.server.v1_15_R1.MinecraftServer.run(MinecraftServer.java:884) ~[patched_1.15.1.jar:git-Paper-50]
	at java.lang.Thread.run(Thread.java:748) [?:1.8.0_212]
[17:39:52] [Server thread/INFO]: [GriefDefender] Disabling GriefDefender v1.2.5
[17:39:52] [Server thread/INFO]: [ProtocolLib] Enabling ProtocolLib v4.5.0
[17:39:52] [Server thread/INFO]: [ProtocolLib] Started structure compiler thread.
[17:39:52] [Server thread/INFO]: [React] Enabling React v6.617*
[17:39:53] [Server thread/INFO]: [React] Selected R1_15
[17:39:53] [Server thread/INFO]: React: Language: enUS
[17:39:53] [Server thread/INFO]: 1.15.1