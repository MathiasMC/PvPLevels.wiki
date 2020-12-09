 * [PlayerConnect](#PlayerConnect) 
 * [Events](#Events)
 * [PlayerDeathEvent](#PlayerDeathEvent)
 * [PlayerLevelUPEvent](#PlayerLevelUPEvent)
 * [PlayerLevelDownEvent](#PlayerLevelDownEvent)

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

# PlayerConnect

This class holds all information about the player and can be created or get by using

```java
PlayerConnect playerConnect = PvPLevelsAPI.getInstance().getPlayerConnect(uuid);

getGroup();
getKills();
getDeaths();
getXp();
getLevel();
getKillstreak();
getKillstreakTop();
getMultiplier();
getMultiplierTime();
getMultiplierTimeLeft();
getTime();
getXpType();
getXpLast();
getXpLost();
getXpItem();
getSave();

setGroup(String);
setKills(long);
setDeaths(long);
setXp(long);
setLevel(long);
setKillstreak(long);
setKillstreakTop(long);
setMultiplier(double);
setMultiplierTime(long);
setMultiplierTimeLeft(long);
setTime();
setSave(long);
setXpType(String);
setXpLast(long);
setXpLost(long);
setXpItem(long);
save();
```

# Events

```java
PlayerDeathEvent
PlayerGetXPEvent
PlayerKillEvent
PlayerKillStreakEvent
PlayerKillStreakTopEvent
PlayerLevelDownEvent
PlayerLevelUPEvent
PlayerLostKillStreakEvent
playerLostXPEvent
```

Every event created you must use the execute(); to execute the event (dont do that if you listen on the event)


# PlayerDeathEvent

```java

## Create
PlayerDeathEvent playerDeathEvent = new PlayerDeathEvent(player, entity or null, playerConnect, deathsToSet);

//You can run your own commands
final ArrayList<String> list = new ArrayList<>();
list.add("pvplevels message {player} Hey");
e.setCommands(list);

playerDeathEvent.execute();


## Listen
@EventHandler
public void onEvent(PlayerDeathEvent e) {
    final long deaths = e.getDeaths();
    if (deaths == 10) {
        final Player player = e.getPlayer();
        final PlayerConnect playerConnect = e.getPlayerConnect();

        //You can run your own commands
        final ArrayList<String> list = new ArrayList<>();
        list.add("pvplevels message {player} Hey");
        e.setCommands(list);

        final Entity entity = e.getEntity(); //Will return null if not death by an entity

        //You can change the deaths by using if you want to make it 11 e.setDeaths(11);

        player.sendMessage("You have 10 deaths now");
      }
  }
```

# PlayerLevelUPEvent

You can listen or create your own level up event by using

Every event created you must use the execute(); to execute the event (dont do that if you listen on the event)

```java

## Create
PlayerLevelUPEvent playerLevelUPEvent = new PlayerLevelUPEvent(player, entity or null, playerConnect, levelToSet);

//You can run your own commands
final ArrayList<String> list = new ArrayList<>();
list.add("pvplevels message {player} Hey");
e.setCommands(list);

playerLevelUPEvent.execute();


## Listen
@EventHandler
  public void onEvent(PlayerLevelUPEvent e) {
      final long level = e.getLevel();
      if (level == 10) {
          final Player player = e.getPlayer();
          final PlayerConnect playerConnect = e.getPlayerConnect();

          //You can run your own commands
          final ArrayList<String> list = new ArrayList<>();
          list.add("pvplevels message {player} HEY");
          e.setCommands(list);

          player.sendMessage("You have got to level " + level); // return 10

          player.sendMessage("Last level was " + playerConnect.getLevel()); // return 9
      }
  }

```

# PlayerLevelDownEvent

This event works the same as PlayerLevelUPEvent
```java
e.getLevel(); return the level you have got to
```