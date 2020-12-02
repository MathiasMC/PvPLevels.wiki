# API

```java
PvPLevelsAPI.getInstance().getPlayerConnect(uuid); # Get a PlayerConnect for that uuid if not found will create one

PvPLevelsAPI.getInstance().unloadPlayerConnect(uuid); # Will remove PlayerConnect and create new one when requesting

PvPLevelsAPI.getInstance().updatePlayerConnect(uuid); # Will remove and create new cached PlayerConnect with data from database

PvPLevelsAPI.getInstance().deletePlayerConnect(uuid); # Will delete the data from the database (remember to unload the PlayerConnect)

PvPLevelsAPI.getInstance().listPlayerConnect(); # List of PlayerConnect

PvPLevelsAPI.getInstance().getFileUtils(); # File Utils

PvPLevelsAPI.getInstance().getXPManager(); # XP Manager

PvPLevelsAPI.getInstance().getKillSessionManager(); # KillSession Manager

PvPLevelsAPI.getInstance().getStatsManager(); # Stats Manager get stats with PlayerConnect

PvPLevelsAPI.getInstance().getPlaceholderManager(); # Placeholder Manager

PvPLevelsAPI.getInstance().getCalculateManager(); # Calculate Manager

PvPLevelsAPI.getInstance().getStartLevel(); # Returns start level

PvPLevelsAPI.getInstance().isDebug(); # Returns boolean (if debug enabled)
```

## Events
```java
PlayerDeathEvent (Player get a death) (getEntity may return null)

PlayerGetXPEvent (Player get xp)

PlayerKillEvent (Player get a kill)

PlayerKillStreakEvent (Player get killstreak)

PlayerKillStreakTopEvent (Player get killstreak top)

PlayerLevelDownEvent (Player level down) (getEntity may return null)

PlayerLevelUPEvent (Player level up) (getEntity may return null)

PlayerLostKillStreakEvent (Player lost killstreak if > 0)

playerLostXPEvent (Player lose xp) (getEntity may return null)

```