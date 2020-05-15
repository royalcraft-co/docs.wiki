# RoyalEvents (v2.0-STABLE)

## Developed/Coded by Gusuu - RoyalCraftLLC, March 2020

## Main Idea

RoyalEvents is a plugin originally created for Skyblock. It has several events/minigames to play within a server. After hosting an event there is a 24-hour cooldown. (For the player that hosted)

## Index
1. Getting familiar with config files.
2. FeatherBoard Support
3. WorldGuard & WorldEdit Dependency
4. Setting up Events
5. Understanding errors
6. Commands
7. Permissions
8. Events

# 1. Getting familiar with config files
## Located in _plugins/RoyalEvents_ there are several files you might need to understand.

### Config.yml

The config.yml is where all setup events are stored, you are not meant to change these values unless you know what you’re doing. When changing these values, a complete server restart is required.

### Messages.yml

Most messages of this plugin have been stored inside the messages.yml. Click here to see a preview. These messages can be changed and most support ChatColor formatting. After changing something you must run /e reload or restart the server to update the changes.

### Stats.yml

~This file contains all player statistics. Do not change these values unless you know what you are doing. When changing these values, a complete server restart is required.~ **Moved to MySQL Database.**


# 2. FeatherBoard Support
## FeatherBoard support has been removed, although the plugins don't conflict with each other anymore when both installed.

# 3. WorldGuard & WorldEdit
## RoyalEvents requires WorldGuard (v6.1.x) & WorldEdit (v6.1.x) to be installed.

**Please note that any version(s) above these are not and will not be supported.**
RoyalEvents uses these dependencies to listen to several events and check for player updates. Eg. in the Maze Event WorldGuard is used to check if a player is inside a region starting with “finish-”.

# 4. Setting up Events
## Coming soon.

# 5. Understanding Errors
## Coming soon, for now, report all errors to Gusuu. (Gusuu#0001)

# 6. Commands

**Commands**

* `/e` or `/events`

**Subcommands**
* `e join` - Join an event.
* `e spec,spectate` - Spectate the currently active event.
* `e leave` - Leave the event.
* `e host` - Open a GUI to host an event.
* `e info` - Information about the currently running event.
* `e reload` - Reload the plugin.
* `e forceend` - Forcefully end the current event.
* `e kick` - Kick someone from the event

* `/eventstats` or `/estats`

**Subcommands**
* No subcommands.

* `/eventsconfig`

**Subcommands**
* Moved to _**4. Setting up events.**_

# 7. Permissions

* `events.join` - Access to join events.
* `events.spectate` - Access to spectate events.
* `events.host.<eventmode>` - Access to host a particular event.
* `events.admin` - Access to all admin commands. (forceend, kick, reload etc.)

# 7. Events

**Valid eventmode types:**
* Brackets
* LMS (Last Man Standing)
* Maze
* Node (Nodebuff)
* RedRover (currently disabled)
* RoD (Race of Death)
* Spleef
* Sumo
* Waterdrop (currently disabled)

### Brackets
**Short Description:** “Beat your opponents in a head to head battle!”

**Long Description:** Every match 2 players will be spawned in 2 different positions. After the match started they will be able to move and hit each other. Killer gets to stay in the event, loser gets eliminated.

**Information:**
Min_Players = 2

**Gear:** 

Iron Sword (Sharpness I, Unbreakable=True)
15x Arrows
8x Golden Apples
Iron Chestplate, Iron Leggings, Iron Boots
Iron Helmet (Protection 1)

### Last Man Standing
**Short Description:** “Be the last man standing! Kill all your opponents!”

**Long Description:** Every player in the event will be spawned in the map, the last person to stay alive wins. This is an FFA event. Teaming is NOT allowed.

**Information:**
Min_Players = 2

**Gear:** 

Iron Sword (Sharpness I, Unbreakable=True) 
15x Arrows 
8x Golden Apples 
Iron Helmet, Iron Chestplate, Iron Leggings, Iron Boots (Protection 1) 

### Maze
**Short Description:** “The first player to make it to the end of the maze wins!”

**Long Description:** All players start at once, the first player to make it to the finish wins. Only 1 player is able to win. If no one made it to the finish after X minutes, the event will end and no one will receive any rewards.

**Information:**
Min_Players = 2

**Gear:**
Eyes

### Nodebuff
**Short Description:** “Beat your opponent in a head to head battle with potions!”

**Long Description:** Every match 2 players will be spawned in 2 different positions. After the match started they will be able to move and hit each other. Killer gets to stay in the event, loser gets eliminated.

**Information:**
Min_Players = 2
Enderpearl cooldown of 15 seconds.

**Gear:**
Diamond Sword (Sharpness III, Unbreaking III, Fire Aspect 2)
16x Enderpearls
64x Steak
Diamond Helmet (Protection II, Unbreaking III)
Diamond Chestplate (Protection II, Unbreaking III)
Diamond Leggins (Protection II, Unbreaking III)
Diamond Boots (Protection II, Unbreaking III, Feather Falling IV)

**Race of Death (RoD)**
**Short Description:** “The first player to make it to the end of the parkour wins!”

**Long Description:** All players start at once, first player to make it to the finish wins. Only 1 player is able to win. If no one made it to the finish after X minutes, the event will end and no one will receive any rewards.

**Information:**
Min_Players = 2

**Gear:**
Parkour Skills

### Spleef
**Short Description:** “Try and break the blocks under other players!”

**Long Description:** All players start at once, everyone gets a shovel. Players can be eliminated if they go under a setup Y level (Most likely 3-4 blocks under the snow). To prevent camping, every time players break snow they will receive snowballs. Snowballs can be used to break blocks or hit people. 

**Information:**
Min_Players = 2

**Gear:** 
Diamond Shovel (Dig Speed: 5)
Snowballs (obtainable)

### Sumo
**Short Description:** “Knock your opponent off the platform!”

**Long Description:** Every match 2 players will be spawned in 2 different positions. After the match started they will be able to move and hit each other. The first one to get hit off the platform loses, the winner gets to stay in the event.

**Information:**
Min_Players = 2

**Gear:**
Fist





