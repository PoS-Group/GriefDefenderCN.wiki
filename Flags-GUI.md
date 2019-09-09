The flag GUI is designed to allow both users and admins to easily administer their claim flags.

The command to access the flags GUI is `/cf` or `/gd flag claim`

## Admin

When an admin runs the command, they will see the following

![Admin GUI](https://i.imgur.com/qhjURb6.png)

By default, admins have access to 2 modes `PRESET` and `ADVANCED`.
The `PRESET` mode is designed for users that a claim owner can modify to further control his/her claim.
There are 2 delivered groups that GD ships with, `USER` and `ADMIN`.  
By default, ALL `USER` flags start off as `undefined` which simply means it has not been set in the claim.
Both groups are dynamically generated on server startup from config as shown below

<details>
  <summary>Custom Flag Config</summary>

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
        custom-flags {
            groups {
                admin {
                    # Set to true if this flag group is for admin use only.
                    # Note: If admin group, the permission is 'griefdefender.admin.custom.flag.<groupname>
                    # Note: If user group (admin set false), the permission is 'griefdefender.user.custom.flag.<groupname>
                    admin-group=true
                    definitions {
                        block-break {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether blocks can be broken."
                            enabled=true
                            permissions=[
                                "flag=block-break"
                            ]
                        }
                        block-grow {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether blocks can grow."
                            enabled=true
                            permissions=[
                                "flag=block-grow"
                            ]
                        }
                        block-place {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether blocks can be placed."
                            enabled=true
                            permissions=[
                                "flag=block-place"
                            ]
                        }
                        block-spread {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether blocks can spread."
                            enabled=true
                            permissions=[
                                "flag=block-spread"
                            ]
                        }
                        enderpearl {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether enderpearl can be used."
                            enabled=true
                            permissions=[
                                "flag=interact-item-secondary, source=minecraft:enderman"
                            ]
                        }
                        exp-drop {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether experience orbs can drop."
                            enabled=true
                            permissions=[
                                "flag=entity-spawn, target=minecraft:xp_orb"
                            ]
                        }
                        explosion-block {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether explosions affect blocks."
                            enabled=true
                            permissions=[
                                "flag=explosion-block"
                            ]
                        }
                        explosion-entity {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether explosions affect entities."
                            enabled=true
                            permissions=[
                                "flag=explosion-entity"
                            ]
                        }
                        fall-damage {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether players can take fall damage."
                            enabled=true
                            permissions=[
                                "flag=entity-damage, target=minecraft:player, source=minecraft:fall"
                            ]
                        }
                        interact-block {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether players can interact with blocks.\n&bNote&f: This does not include inventory blocks such as chests."
                            enabled=true
                            permissions=[
                                "flag=interact-block-secondary, source=minecraft:player"
                            ]
                        }
                        interact-entity {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether players can interact with entities.\n&bNote&f: This does not include chest access with entities such as horses."
                            enabled=true
                            permissions=[
                                "flag=interact-entity-secondary, source=minecraft:player"
                            ]
                        }
                        interact-inventory {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether players can interact with inventory."
                            enabled=true
                            permissions=[
                                "flag=interact-inventory, source=minecraft:player"
                            ]
                        }
                        invincible {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether players are invincible against damage."
                            enabled=true
                            permissions=[
                                "flag=entity-damage, target=minecraft:player"
                            ]
                        }
                        item-drop {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether players can drop items."
                            enabled=true
                            permissions=[
                                "flag=item-drop, source=minecraft:player"
                            ]
                        }
                        item-pickup {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether players can pickup items."
                            enabled=true
                            permissions=[
                                "flag=item-pickup, source=minecraft:player"
                            ]
                        }
                        monster-damage {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether monsters can deal damage."
                            enabled=true
                            permissions=[
                                "flag=entity-damage, source=#monster"
                            ]
                        }
                        pistons {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether pistons can be used."
                            enabled=true
                            permissions=[
                                "flag=interact-block-secondary, target=minecraft:piston"
                            ]
                        }
                        portal-use {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether portals can be used."
                            enabled=true
                            permissions=[
                                "flag=interact-block-secondary, target=#portal, source=minecraft:player"
                            ]
                        }
                        spawn-ambient {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether ambients, such as bats, can spawn."
                            enabled=true
                            permissions=[
                                "flag=entity-spawn, target=#ambient"
                            ]
                        }
                        spawn-animal {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether animals, such as cows and pigs, can spawn."
                            enabled=true
                            permissions=[
                                "flag=entity-spawn, target=#animal"
                            ]
                        }
                        spawn-aquatic {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether aquatics, such as squids and guardians, can spawn."
                            enabled=true
                            permissions=[
                                "flag=entity-spawn, target=#aquatic"
                            ]
                        }
                        spawn-monster {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether monsters, such as creepers and skeletons, can spawn."
                            enabled=true
                            permissions=[
                                "flag=entity-spawn, target=#monster"
                            ]
                        }
                        teleport-from {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether players can teleport from this claim."
                            enabled=true
                            permissions=[
                                "flag=entity-teleport-from, target=minecraft:player"
                            ]
                        }
                        teleport-to {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether players can teleport to this claim."
                            enabled=true
                            permissions=[
                                "flag=entity-teleport-to, target=minecraft:player"
                            ]
                        }
                        use {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether players can use non-inventory blocks in this claim."
                            enabled=true
                            permissions=[
                                "flag=interact-block-secondary, source=minecraft:player",
                                "flag=interact-entity-secondary, source=minecraft:player"
                            ]
                        }
                        vehicle-destroy {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether vehicles can be destroyed."
                            enabled=true
                            permissions=[
                                "flag=entity-damage, target=#vehicle"
                            ]
                        }
                        wither-damage {
                            contexts=[
                                "gd_claim_default=global"
                            ]
                            description="Controls whether withers can do damage."
                            enabled=true
                            permissions=[
                                "flag=entity-damage, source=minecraft:wither"
                            ]
                        }
                    }
                    enabled=true
                    # The hover text to be displayed when hovering over group name in GUI.
                    hover=""
                    # The title text to be used for TAB display.
                    title=""
                }
                user {
                    # Set to true if this flag group is for admin use only.
                    # Note: If admin group, the permission is 'griefdefender.admin.custom.flag.<groupname>
                    # Note: If user group (admin set false), the permission is 'griefdefender.user.custom.flag.<groupname>
                    admin-group=false
                    definitions {
                        chest-access {
                            description="Controls whether a player can access chest inventories."
                            enabled=true
                            permissions=[
                                "flag=interact-block-secondary, target=minecraft:chest, source=minecraft:player",
                                "flag=interact-inventory, target=minecraft:chest, source=minecraft:player"
                            ]
                        }
                        chorus-fruit-teleport {
                            description="Controls whether a player can use chorus fruit to teleport."
                            enabled=true
                            permissions=[
                                "flag=interact-item-secondary, target=minecraft:chorus_fruit"
                            ]
                        }
                        crop-growth {
                            description="Controls whether crops can grow."
                            enabled=true
                            permissions=[
                                "flag=block-grow, target=#crop"
                            ]
                        }
                        damage-animals {
                            description="Controls whether animals can be damaged."
                            enabled=true
                            permissions=[
                                "flag=entity-damage, target=#animal"
                            ]
                        }
                        enderman-grief {
                            description="Controls whether enderman can grief."
                            enabled=true
                            permissions=[
                                "flag=entity-damage, source=minecraft:enderman"
                            ]
                        }
                        enter-player {
                            description="Controls whether a player can enter this claim."
                            enabled=true
                            permissions=[
                                "flag=enter-claim, source=minecraft:player"
                            ]
                        }
                        explosion-creeper {
                            description="Controls whether a creeper can explode."
                            enabled=true
                            permissions=[
                                "flag=explosion-block, source=minecraft:creeper",
                                "flag=explosion-entity, source=minecraft:creeper"
                            ]
                        }
                        explosion-tnt {
                            description="Controls whether tnt can explode."
                            enabled=true
                            permissions=[
                                "flag=explosion-block, source=minecraft:tnt",
                                "flag=explosion-entity, source=minecraft:tnt"
                            ]
                        }
                        fire-damage {
                            description="Controls whether fire can cause damage."
                            enabled=true
                            permissions=[
                                "flag=block-modify, source=minecraft:fire"
                            ]
                        }
                        fire-spread {
                            description="Controls whether fire can spread."
                            enabled=true
                            permissions=[
                                "flag=block-spread, source=minecraft:fire"
                            ]
                        }
                        grass-growth {
                            description="Controls whether grass can grow."
                            enabled=true
                            permissions=[
                                "flag=block-grow, target=minecraft:grass"
                            ]
                        }
                        ice-form {
                            description="Controls whether ice can form."
                            enabled=true
                            permissions=[
                                "flag=block-modify, target=minecraft:ice"
                            ]
                        }
                        ice-melt {
                            description="Controls whether ice can melt."
                            enabled=true
                            permissions=[
                                "flag=block-modify, target=minecraft:water"
                            ]
                        }
                        lava-flow {
                            description="Controls whether lava can flow."
                            enabled=true
                            permissions=[
                                "flag=liquid-flow, source=minecraft:flowing_lava"
                            ]
                        }
                        leaf-decay {
                            description="Controls whether leaves can decay."
                            enabled=true
                            permissions=[
                                "flag=leaf-decay"
                            ]
                        }
                        lighter {
                            description="Controls whether a player can use flint and steel."
                            enabled=true
                            permissions=[
                                "flag=interact-item-secondary, target=minecraft:flint_and_steel"
                            ]
                        }
                        lightning {
                            description="Controls whether lightning can cause harm."
                            enabled=true
                            permissions=[
                                "flag=entity-damage, source=minecraft:lightning_bolt"
                            ]
                        }
                        mycelium-spread {
                            description="Controls whether mycelium can spread."
                            enabled=true
                            permissions=[
                                "flag=block-spread, target=minecraft:mycelium"
                            ]
                        }
                        pvp {
                            description="Controls whether PvP combat is allowed."
                            enabled=true
                            permissions=[
                                "flag=entity-damage, target=minecraft:player, source=minecraft:player"
                            ]
                        }
                        ride {
                            description="Controls whether vehicles(including animals) can be mounted."
                            enabled=true
                            permissions=[
                                "flag=entity-riding, target=#vehicle, source=minecraft:player"
                            ]
                        }
                        sleep {
                            description="Controls whether players can sleep in beds."
                            enabled=true
                            permissions=[
                                "flag=interact-block-secondary, target=minecraft:bed, source=minecraft:player"
                            ]
                        }
                        snow-fall {
                            description="Controls whether snow can fall."
                            enabled=true
                            permissions=[
                                "flag=block-place, target=minecraft:snow_layer"
                            ]
                        }
                        snow-melt {
                            description="Controls whether snow can melt."
                            enabled=true
                            permissions=[
                                "flag=block-break, target=minecraft:snow_layer"
                            ]
                        }
                        soil-dry {
                            description="Controls whether soil will dry."
                            enabled=true
                            permissions=[
                                "flag=block-modify, state=moisture:0"
                            ]
                        }
                        vehicle-place {
                            description="Controls whether vehicles(boats, minecarts, etc.) can be placed."
                            enabled=true
                            permissions=[
                                "flag=block-place, target=#vehicle"
                            ]
                        }
                        water-flow {
                            description="Controls whether water can flow."
                            enabled=true
                            permissions=[
                                "flag=liquid-flow, source=minecraft:flowing_water"
                            ]
                        }
                    }
                    enabled=true
                    # The hover text to be displayed when hovering over group name in GUI.
                    hover=""
                    # The title text to be used for TAB display.
                    title=""
                }
            }
        }
    ```

</details>

Admins are free to fully customize the delivered flag definitions as they see fit. Read the config comments on how to create your own flag definitions.

The following permission controls access to each user flag `griefdefender.user.custom.flag.<group>.<flagname>`.
As an example, lets assume you want to deny user access to the `damage-animals` flag. You would enter the following in LuckPerms , `/lp group <groupname> set griefdefender.user.custom.flag.user.damage-animals false`

If you want to modify `USER` flag definitions in a claim that you do not own, you must have ignoreclaims permissions and enter `/ignoreclaims` before executing `/cf` command.

The ADMIN tab in GUI will list the delivered admin flag definitions which are designed to be a bit more user friendly for staff members that have control to modify server flags.


## User

As a user, if you enter the `/cf` command, you will see the following

![User GUI](https://i.imgur.com/phLGMou.png)

As shown above, all user flags start off as `undefined` which simply means the owner of claim you are standing in has not set any user flags.
Note: This does NOT mean the claim is not protected, it just means that GD will fallback to default flag permissions to determine if a specific action should be protected or not.

As a claim owner, if you want to test what non-trusted users experience in your claim, use the `/cfd` (claim flag debug) command which will toggle you as a non-trusted user for test purposes. When done testing, simply run `/cfd` again to disable it.