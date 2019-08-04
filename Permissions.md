If you want to have a quickstart, there are 2 basic permissions you can give ```griefdefender.user.*``` to your players and ```griefdefender.admin.*``` to your staff.
Obviously these permissions are rather rough and if you want a more fine control read all permissions below and assign accordingly.

### IMPORTANT
- **DO NOT give yourself ```*``` or ```griefdefender.*``` or it will break GD functionality.**

Admins should only have ```griefdefender.admin.*``` and ```griefdefender.user.*```

If you alter any admin permissions while in-game, make sure you run /gdreload as GD caches various permissions for performance gains.

# Claims
| Permission Node | Description |
| --------- | ----------- |
| .user.claim.command.abandon.basic | Allows to abandon basic claims |
| .user.claim.command.abandon.town | Allows to abandon town claims |
| .user.claim.command.abandon-all | Allows to abandon all claims |
| .user.claim.command.abandon-top-level  | Allows to abandon a claim and all its subdivisions |
| .user.claim.command.cuboid | Allows to toggle cuboid claims mode |
| .user.claim.command.list | Allows to list player claims |
| .user.claim.command.basic-mode  | Allows to use basic claim shovel mode |
| .user.claim.command.give.book | Allows players to get a manual about claiming (Not currently implemented) |
| .user.claim.command.give.pet  | Allows a player to give away a pet they tamed |
| .user.claim.command.bank | ??? |
| .user.claim.command.buy | Allows to buy a claim (Requires economy plugin) |
| .user.claim.command.info.others | Allows to get information about others claims |
| .user.claim.command.info.base | Allows to get information about claims |
| .user.claim.command.info.teleport.others | Allows a user to use the teleport feature in claiminfo on other claims |
| .user.claim.command.info.teleport.base | Allows a user to use the teleport feature in claiminfo |
| .user.claim.command.sell | Allows to sell a claim (Requires economy plugin) |
| .user.claim.command.spawn | Allows to use claim spawn |
| .user.claim.command.set-spawn | Allows to set claim spawn |
| .user.claim.command.claim.tax | ??? |
| .user.claim.command.worldedit-claim | ??? |
| .user.claim.command.name | Allows to set a claimname |
| .user.claim.command.farewell | Allows to set a claim farewell |
| .user.claim.command.greeting | Allows to set a claim greeting |
| .user.claim.command.subdivide-mode | Allows to use subdivide shovel mode |
| .user.town.command.bank | ??? |
| .user.town.command.chat | ??? |
| .user.town.command.info.base | Allows to get information about town claims |
| .user.town.command.info.others | Allows to get information about others town claims |
| .user.town.command.info.teleport.others | Allows a user to use the teleport feature in town claiminfo on other claims |
| .user.town.command.info.teleport.base | Allows a user to use the teleport feature in town claiminfo |
| .user.town.command.name | Allows to set a town claimname |
| .user.town.command.tag | ??? |
| .user.town.command.tax | ??? |
| .user.claim.command.town-mode | Allows to use town shovel mode |
| .user.claim.command.transfer  | Allows to transfer own claims |
| .user.claim.command.buy-blocks | Allows to buy claim blocks (Requires economy plugin) |
| .user.claim.command.sell-blocks | Allows to sell claim blocks (Requires economy plugin) |
| .user.claim.command.list-flags | Allows to list claim flags |
| .user.claim.command.ban-item | Allows to ban items in claims |
| .user.claim.command.unban-item | Allows to unban items in claims |
| .user.claim.command.siege | ??? |
| .user.claim.command.inherit | Allows to toggle inheritance from parent claim |
| .user.claim.create.base  | Allows to create a basic claim |
| .user.claim.create.basic | Allows to create/resize basic claims |
| .user.claim.create.subdivision | Allows to create/resize subdivision claims |
| .user.claim.create.town | Allows to create/resize town claims |
| .user.claim.create.cuboid.basic | Allows to create/resize basic claims in 3D mode |
| .user.claim.create.cuboid.subdivision | Allows to create/resize subdivision claims in 3D mode |
| .user.claim.create.cuboid.town | Allows to create/resize town claims in 3D mode |
| .user.claim.resize | Allows to resize claims |
| .user.claim.show-tutorial | Allows to see claim tutorial text when creating/resizing claims |
| .user.claim.list.other | Allows to list other player claims |
| .user.claim.siege.immune | ??? |
| .user.claim.visualize.base | Allows player to visualize their claims |
| .user.claim.visualize.nearby | Allows player to visualize nearby claims |
| .user.command.info.base | Allows to get information about self |
| .user.command.info.others | Allows to get information about another player |
| .user.command.version | Allows to get information about GD, server and LP versions |

# Flags
| Permission Node | Description |
| --------- | ----------- |
| .user.claim.flag | Allows player to edit user-claim-flags in their own claim |
| .user.claim.command.flag.base | Allows to use the claimflag command |
| .user.claim.command.flag.debug | Allows to toggle claim flag debug mode |
| .user.claim.command.flag.player | Allows to use the claimflag for players command |
| .user.claim.command.flag.group | Allows to use the claimflag for groups command |
| .user.claim.command.flag.reset | Allows to use the claimreset command |

_*If you want your users to edit their claim flags, please make sure you've read the Global Config's section on [user claim flags](https://github.com/bloodmc/| /wiki/Global-Config#user-claim-flags)._

#Options
| Permission Node | Description |
| --------- | ----------- |
| .user.claim.command.option.base | Allows to use the claimoption command |
| .user.claim.command.option.group.base | Allows to set group options in claims |
| .user.claim.command.option.group.admin | Allows to set group options in Admin claims |
| .user.claim.command.option.group.basic | Allows to set group options in Basic claims |
| .user.claim.command.option.group.subdivision | Allows to set group options in Subdivision claims |
| .user.claim.command.option.group.town | Allows to set group options in Town claims |
| .user.claim.command.option.player.base | Allows to set player options in claims |
| .user.claim.command.option.player.admin | Allows to set player options in Admin claims |
| .user.claim.command.option.player.basic | Allows to set player options in Basic claims |
| .user.claim.command.option.player.subdivision | Allows to set player options in Subdivision claims |
| .user.claim.command.option.player.town | Allows to set player options in Town claims |

# Admin
| Permission Node | Description |
| --------- | ----------- |
| .admin.claim.command.adjust-claim-blocks | Allows to edit amount of bonus claim blocks |
| .admin.claim.command.admin-mode | Allows to use admin claim shovel mode |
| .admin.claim.command.clear |  |
| .admin.claim.command.permission-group | Allows to use the claim command for group permissions |
| .admin.claim.command.permission-player | Allows to use the claim command for player permissions |
| .admin.claim.command.schematic |  |
| .admin.claim.command.debug |  |
| .admin.claim.command.delete.base | Allows to use the deleteclaim command |
| .admin.claim.command.delete.basic | Allows to delete basic claims |
| .admin.claim.command.delete.admin | Allows to delete admin claims |
| .admin.claim.command.delete-claims | Allows to delete all of another player's claims |
| .admin.command.delete-admin-claims | Allows to delete all admin claims |
| .admin.command.set-accrued-claim-blocks | Allows to edit amount of accrued claim blocks |
| .admin.command.restore-claim.base |  |
| .admin.command.restore-nature.base |  |
| .admin.command.restore-nature.aggressive |  |
| .admin.command.restore-nature.fill |  |
| .admin.command.reload | Allows to reload GP |
| .admin.claim.set-admin-flags | Allows to edit flags in an admin claim |
| .admin.claim.list.admin | Allows to list admin claims |
| .admin.claim.flag | Allows to edit any flag |
| .admin.flag-defaults | Allows to edit flag defaults |
| .admin.flag-overrides | Allows to edit flag overrides |
| .admin.claim.wilderness | Allows to edit wilderness claims |
| .admin.claim.option.global |  |
| .admin.claim.command.ignore.base | Allows to use the ignore claims command |
| .admin.ignore.border-check | Allows to ignore border block radius |
| .admin.claim.command.ignore.basic | Allows to ignore basic claim flags |
| .admin.claim.command.ignore.admin | Allows to ignore admin claim flags |
| .admin.claim.command.ignore.town | Allows to ignore town claim flags |
| .admin.claim.command.ignore.wilderness | Allows to ignore wilderness claim flags |
| .admin.claim.cuboid |  |
| .admin.claim.resize | Allows to resize claims |
| .admin.claim.resize.admin | Allows to resize admin claims |
| .admin.claim.resize.admin.subdivision | Allows to resize admin claim subdivisions |
| .admin.claim.resize.basic | Allows to resize basic claims |
| .admin.claim.resize.basic.subdivision | Allows to resize basic claim subdivisions |
| .admin.claim.resize.town | Allows to resize town claims |
| .admin.claim.override.resize |  |
| .admin.claim.override.limit | Allows to ignore claim block limit |
| .admin.eavesdrop.signs |  |
| .admin.command.unlock-drops |  |
| .admin.no-pvp-immunity |  |

# Chat
| Permission Node | Description |
| --------- | ----------- |
| .user.chat.command.ignore | Allows to ignore players |
| .user.chat.command.unignore | Allows to unignore players |
| .admin.chat.command.list | Allows to list ignored players |
| .admin.chat.command.separate | Allows to seperate players |
| .admin.chat.command.unseparate | Allows to unseperate players |
| .admin.chat.command.softmute | Allows to softmute players |
| .admin.chat.not-ignorable | Player can't be ignored |
| .admin.chat.spam-override | Player isn't affected by spam filter |
| .admin.chat.profanity-override | Player isn't affected by profanity filter |
| .admin.chat.eavesdrop | Player can see softmuted messages |

# Misc
| Permission Node | Description |
| --------- | ----------- |
| .user.command.help | Allows to you the view the help |

# Trust
| Permission Node | Description |
| --------- | ----------- |
| .user.claim.command.trust.group | Allows to grant group trust |
| .user.claim.command.trust.player | Allows to grant player trust |
| .user.claim.command.trust.list | Allows to list trusted players |
| .user.claim.command.trustall.group | Allows to grant group trust to all claims|
| .user.claim.command.trustall.player | Allows to grant player trust to all claims |
| .user.claim.command.untrust.group | Allows to revoke group trust |
| .user.claim.command.untrust.player | Allows to revoke player trust |
| .user.claim.command.untrustall.group | Allows to revoke group trust to all claims|
| .user.claim.command.untrustall.player | Allows to revoke player trust to all claims |
| .user.claim.trust.accessor | Allows to add accessors |
| .user.claim.trust.container | Allows to add containers |
| .user.claim.trust.builder | Allows to add builders |
| .user.claim.trust.manager | Allows to add managers |
| .user.claim.trust.remove | Allows to untrust players |