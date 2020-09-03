# API

You can access the api with ```PvPLevelsAPI pvplevels = new PvPLevelsAPI();```

```

PlayerConnect playerConnect = pvplevels.getPlayerConnect(uuid); # Current player class

Set<String> getPlayerConnect() # Returns list of uuid (all loaded players)

loadPlayerConnect(uuid) # Load an player

unloadPlayerConnect(uuid) #Unload an player

getStatsManager() # Gets the stats class you can pass the playerConnect to get values

getXPManager() # The xp system class
```