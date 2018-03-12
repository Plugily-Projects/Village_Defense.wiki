# Developer API
#### Full java documentation: https://plajer.github.io/Village_Defense/

## Table of contents
* [API Events](https://github.com/Plajer/Village_Defense/wiki/API#events)
* [Stats storage](https://github.com/Plajer/Village_Defense/wiki/API#stats-storage)
* Kit registry

**Contents may be not up to date! Please use java docs instead. Here you can only get some simple examples.**

# Events
* [VillageGameJoinAttemptEvent](https://github.com/Plajer/Village_Defense/wiki/API#villagegamejoinattemptevent-cancellable)
* [VillageGameLeaveAttemptEvent](https://github.com/Plajer/Village_Defense/wiki/API#villagegameleaveattemptevent)
* [VillageGameStartEvent](https://github.com/Plajer/Village_Defense/wiki/API#villagegamestartevent)
* [VillageGameStopEvent](https://github.com/Plajer/Village_Defense/wiki/API#villagegamestopevent)
* VillagePlayerChooseKitEvent
* VillageWaveEndEvent
* VillageWaveStartEvent


***

### **VillageGameJoinAttemptEvent** (**Cancellable**)

Event is called when player is trying to join an arena.

**Example:**
```java
    @EventHandler
    public void onGameJoin(VillageGameJoinAttemptEvent e){
        e.getPlayer().sendMessage("You have joined " + e.getTargetArena().getID());
        e.setCancelled(true);
        e.getPlayer().sendMessage("Or maybe not? :D");
    }
```

> **event#getPlayer()** - returns player involved in this event

> **event#getTargetArena()** - returns existing arena where player is attempting to join


***


### **VillageGameStartEvent**

Event is called when arena starts.

**Example:**
```java
    @EventHandler
    public void onGameStart(VillageGameStartEvent e){
        for(Player p : e.getArena().getPlayers()){
            p.sendMessage("Game has started!");
        }
    }
```

> **event#getArena()** - returns event arena

***


### **VillageGameLeaveAttemptEvent**

Event is called when player is trying to leave an arena.

**Example:**
```java
    @EventHandler
    public void onGameQuit(VillageGameLeaveAttemptEvent e){
        e.getPlayer().sendMessage("You have quitted" + e.getArena().getID());
    }
```

> **event#getPlayer()** - returns player involved in this event

> **event#getArena()** - returns existing arena what player is attempting to leave


***


### **VillageGameStopEvent**

Event is called when game is stopped.

**Example:**
```java
    @EventHandler
    public void onGamestop(VillageGameStopEvent e){
        for(Player p : e.getArena().getPlayers()){
            p.sendMessage("You've lost the game! Maybe play again?");
        }
    }
```

> **event#getArena()** - returns existing arena that is stopped


# Stats storage

## Table of contents
* [Retrieving online players stats](https://github.com/Plajer/Village_Defense/wiki/API#retrieving-online-players-stats)
* Retrieving offline players stats (soon)
* [Statistic types](https://github.com/Plajer/Village_Defense/wiki/API#available-statistic-types)

### **Retrieving online players stats**

You can easily get online players stats using VD3 API - Stats Storage class.

**Example:**
```java
    public int getZombieKills(Player p){
        return StatsStorage.getUserStats(p, StatsStorage.StatisticType.KILLS);
    }
```

Very easy, right?


***


### **Available statistic types**
| Statistic name (enum) | Statistic identifier (string) (for advanced things) | Type |
|-----------------------|-----------------------------------------------------|------|
| KILLS                 | kills                                               | int  |
| DEATHS                | deaths                                              | int  |
| GAMES_PLAYED          | gamesplayed                                         | int  |
| HIGHEST_WAVE          | highestwave                                         | int  |
| LEVEL                 | level                                               | int  |
| XP                    | xp                                                  | int  |