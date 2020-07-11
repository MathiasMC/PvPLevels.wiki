# API

You can access the api with ```PvPLevelsAPI pvplevels = new PvPLevelsAPI();```

```
public Long kills(String uuid)

public void kills(String uuid, Long set)

public Long deaths(String uuid)

public void deaths(String uuid, Long set)

public Long xp(String uuid)

public void xp(String uuid, Long set)

public Long level(String uuid)

public void level(String uuid, Long set)

public Long killstreak(String uuid)

public void killstreak(String uuid, Long set)

public Long killstreak_top(String uuid) (Coming in version 1.3.8)

public void killstreak_top(String uuid, Long set) (Coming in version 1.3.8)

public Long coins(String uuid)

public void coins(String uuid, Long set)

public String kdr(String uuid)

public String kill_factor(String uuid)

public double xp_progress(String uuid)

public Long xp_required(String uuid, boolean next)

public String xp_progress_style(String uuid)

public String group(Player player)

public String group_to(Player player)

public void save(String uuid)

public Set<String> list()

public String getTopValue(String type, int number, boolean key, boolean reverse)

public LinkedHashMap getTopMap(String type, boolean reverse)

public Double getPersonalBooster(String uuid)

public boolean hasGlobalActive()

public OfflinePlayer getGlobalOfflinePlayer()

public Double getGlobalBooster()

public int getGlobalSeconds()

public String getTimeFormat(int seconds)

public List<String> getGlobalQueue()

public int getGlobalQueueNumber(String uuid)

public int getGlobalQueueSize(String uuid)

public String getGlobalNamePlaceholder()

public String getGlobalPlaceholder()

public String getGlobalTimePlaceholder()

public String getGlobalTimeLeftPlaceholder()

public String getGlobalTimePrefixPlaceholder()

public String getGlobalTimeLeftPrefixPlaceholder()

public String getPersonalPlaceholder(String uuid)

public String getPersonalTimePlaceholder(String uuid)

public String getPersonalTimeLeftPlaceholder(String uuid)

public String getPersonalTimePrefixPlaceholder(String uuid)

public String getPersonalTimeLeftPrefixPlaceholder(String uuid)
```