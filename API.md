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
PlayerKillEvent (Player get a kill) (Type none)

PlayerDeathEvent (Player get a death) (Type none) (getEntity may return null)

PlayerLevelDownEvent (Player level down) (Type none)

PlayerLevelUPEvent (Player level up) (Type none)

PlayerLoseXPEvent (Player lose xp) (Type none)

PlayerXPEvent (Player get xp) (Type BLOCK, ENTITY)

In some events you can check with Type.BLOCK, ENTITY
```