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

> `/pvplevels top kills/deaths/level/xp/killstreak/killstreak_top`<br>
> `pvplevels.player.top`<br>
> Description: Displays TOP players.

## Admin commands

> `pvplevels.admin.*`<br>
> Description: Access to all admin commands.

> `/pvplevels help`<br>
> `pvplevels.admin.help`<br>
> Description: Opens help page.

> `/pvplevels reload`<br>
> `pvplevels.admin.reload`<br>
> Description: Reload plugin configuration.

> `/pvplevels save`<br>
> `pvplevels.admin.save`<br>
> Description: Saves cached data to the database.

> `/pvplevels admin`<br>
> `pvplevels.admin.admin`<br>
> Description: Opens admin GUI.

> `/pvplevels multiplier <player> <multiplier value> <time>`<br>
> `pvplevels.admin.multiplier`<br>
> Description: Sets XP multiplier to a player.<br>
> `multiplier value` - must be >0, one decimal can be used. If <1 then XP gain will be reduced.<br>
> `time` - time in second.<br>
> **Note:** The timer is stopped and saved when a player is disconnected or the server is turned off.

> `/pvplevels xp <player> (+/-)<amount>`<br>
> `pvplevels.admin.xp`<br>
> Description: Adds/removes/sets XP to a player.

> `/pvplevels level <player> (+/-)<amount>`<br>
> `pvplevels.admin.level`<br>
> Description: Adds/removes/sets level to a player.

> `/pvplevels reset deaths/kills/killstreak/level/stats <player> <true/false>`<br>
> `pvplevels.admin.reset`<br>
> Description: Resets player's certain or all stats.<br>
> `true/false` can be used with `stats` only. If `true` then also player's groups will be reset to default.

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

> `/pvplevels generate <group> <amount>`<br>
> `pvplevels.admin.generate`<br>
> Description: Generate levels using config.yml.<br>
> `group` - defines group name.<br>
> `amount` - defines amount of levels to generate.

# Group permission

> `pvplevels.group.<group>`<br>
> Description: Access to specific group.<br>
> **Note:** The `group` must be preconfigured in `config.yml` and `levels.yml`.<br>
> The group can be assigned/reset using `/pvplevels group set/reset <player> <group>`
