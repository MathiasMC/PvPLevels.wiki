# API

You can access the api with ```PvPLevelsAPI pvplevels = new PvPLevelsAPI();```

```
public Long kills(String uuid)

PlayerConnect playerConnect = pvplevels.getPlayerConnect(uuid); # Current player class

Set<String> getPlayerConnect() # Returns list of uuid (all loaded players)

loadPlayerConnect(uuid) # Load an player

unloadPlayerConnect(uuid) #Unload an player

```