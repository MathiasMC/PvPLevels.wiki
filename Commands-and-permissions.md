# Command permissions

**Main plugin command:** `/pvplevels`, `/pvpl`.

`<>` - required, `()` - optional.

> `pvplevels`<br>
> Description: Main command permission node.<br>
> **Note:** Without this node, there will be no access to any command.

> `pvplevels.*`<br>
> Description: Full access.

## Player commands

> `pvplevels.player.*`<br>
> Description: Access to all player commands.

> `/pvplevels help`<br>
> `pvplevels.player.help`<br>
> Description: Opens help page.

> `/pvplevels profiles`<br>
> `pvplevels.player.profiles`<br>
> Description: Opens GUI with player statistics.

> `/pvplevels stats (player)`<br>
> `pvplevels.player.stats`<br>
> Description: Displays own or other player statistics.

> `/pvplevels top kills/deaths/level/xp/killstreak/killstreak_top/kill_factor`<br>
> `pvplevels.player.top`<br>
> Description: Displays TOP players.

## Admin commands

> `pvplevels.admin.*`<br>
> Description: Access to all admin commands.

> `/pvplevels reload`<br>
> `pvplevels.admin.reload`<br>
> Description: Reload plugin configuration.

> `/pvplevels save`<br>
> `pvplevels.admin.save`<br>
> Description: Saves cached data to the database.

> `/pvplevels admin`<br>
> `pvplevels.admin.admin`<br>
> Description: Opens admin GUI.

> `/pvplevels xp <player> (+/-)<amount>`<br>
> `pvplevels.admin.xp`<br>
> Description: Adds/removes/sets XP to a player.

> `/pvplevels level <player> (+/-)<amount>`<br>
> `pvplevels.admin.xp`<br>
> Description: Adds/removes/sets level to a player.

> `/pvplevels group set/reset <player> <group> `<br>
> `pvplevels.admin.group`<br>
> Description: Assigns/resets a player group.<br>
**Note:** The group must be preconfigured in `config.yml` and `levels.yml`.

> `/pvplevels message <player> <message>`<br>
> `pvplevels.admin.message`<br>
> Description: Sends a message to a player.

> `/pvplevels actionbar <player> <time> <text>`<br>
> `pvplevels.admin.actionbar`<br>
> Description: Sends a actionbar message to a player.<br>
> `time` - defines display time in seconds.

> `/pvplevels broadcast null/<permission> <message>`<br>
> `pvplevels.admin.broadcast`<br>
> Description: Sends a broadcast message.<br>
> `null` - for all players.<br>
> `permission` - only players with a specific permission node will see the message.

```
/pvplevels item set <slot> <true, false override> <player> <item> <amount> <name\nlore\nlore2>
/pvplevels boosters give <player> <global-personal> <booster 0.0> <time>
/pvplevels set/add/remove kills/deaths/xp/level <player> <amount>
/pvplevels item add <player> <item> <amount> <name\nlore\nlore2>
/pvplevels coins set/add/remove <player> <amount>
/pvplevels broadcast <null/permission> <text>
/pvplevels zone set <typeName> <zoneName>
/pvplevels gui open <fileName> <player>
/pvplevels player get <xpType> <player>
/pvplevels player lose <xpType> <player>
/pvptop kills/deaths/xp/level <player>
/pvplevels actionbar <player> <text>
/pvplevels message <player> <text>
/pvpboosters <player>
/pvpprofile <player>
/pvpadmin <player>
/pvpstats <player>
/pvpshop <player>
/pvplevels reload
/pvplevels save
/pvplevels wand
/pvplevels help

Permissions:
PvPLevels:
pvplevels.command
pvplevels.command.help
pvplevels.command.wand
pvplevels.wand.use
pvplevels.command.zone
pvplevels.command.zone.set
pvplevels.command.reload
pvplevels.command.broadcast
pvplevels.command.message
pvplevels.command.actionbar
pvplevels.command.save
pvplevels.command.set
pvplevels.command.add
pvplevels.command.remove
pvplevels.command.coins
pvplevels.command.coins.set
pvplevels.command.coins.add
pvplevels.command.coins.remove
pvplevels.command.item
pvplevels.command.item.add
pvplevels.command.item.set
pvplevels.command.boosters
pvplevels.command.boosters.give
pvplevels.command.gui
pvplevels.command.gui.open.fileName.yml
pvplevels.command.player
pvplevels.command.entityName

PvPAdmin:
pvplevels.command.pvpadmin
pvplevels.command.pvpadmin.target
pvplevels.gui.admin.delete

PvPProfile:
pvplevels.command.pvpprofile
pvplevels.command.pvpprofile.target

PvPBoosters:
pvplevels.command.pvpboosters
pvplevels.command.pvpboosters.target

PvPStats:
pvplevels.command.pvpstats
pvplevels.command.pvpstats.target

PvPShop:
pvplevels.command.pvpshop
pvplevels.command.pvpshop.target

PvPTop:
pvplevels.command.pvptop
pvplevels.command.pvptop.kills
pvplevels.command.pvptop.deaths
pvplevels.command.pvptop.xp
pvplevels.command.pvptop.level
pvplevels.command.pvptop.killstreak
pvplevels.command.pvptop.killstreak_top
```