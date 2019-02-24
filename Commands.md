# List of commands with their permissions

## Standalone commands
- The standalone commands in HeadsPlus are what usually run the individual features of the plugin if required via command.

### Head granting
Usage: /head <IGN> [Player name that the head is being given to] 
Description: Gives you a head based on a player name.
Permission: headsplus.head
Permission to give heads to others: headsplus.head.others

### Head Selector
Usage: /heads
Description: Displays a selection of heads.
Permission: headsplus.heads

### Selling heads
Usage: /sellhead [All|Entity|#]
Description: Sells the head(s) in your hand.
Permission: headsplus.sellhead

### Granting your own head
Usage: /myhead
Description: Gives yourself your own head.
Permission: headsplus.myhead

### Leaderboard command
Usage: /hplb [Total|Entity|Page #] [Page #] [Hunting|Selling|Crafting]
Description: Displays the leaderboards.
Permission: headsplus.leaderboards

### Challenges
Usage: /hpc 
Description Displays your challenges.
Permission: headsplus.challenges

## Blacklist/Whitelist commands
- The blacklist in HeadsPlus (the main one) is what stops players from grabbing specific heads from /head that could be inappropriate or you just don't want them to be spawned in.
- The whitelist (main one again) is what limits players to only the heads put in the whitelist.
- The World-Blacklist stops heads dropping or being crafted in a specific world.
- The World-Whitelist restricts heads dropping or being crafted in provided worlds.

### Blacklist addition
Usage: /headsplus blacklistadd <IGN> 
Description: Adds a player name to the blacklist for /head.
Permission: headsplus.maincommand.blacklist.add

### Blacklist removal
Usage: /headsplus blacklistdel <IGN> 
Description: Removes a player name from the /head blacklist.
Permission: headsplus.maincommand.blacklist.delete

### Enabling/disabling the blacklist
Usage: /headsplus blacklist [On|Off] 
Description: Toggles the blacklist on and off.
Permission: headsplus.maincommand.blacklist.toggle

### Listing the blacklist contents
Usage: /headsplus blacklistl [Page no.] 
Description: Lists all the blacklisted heads from the config.
Permission: headsplus.maincommand.blacklist.list

### World-Blacklist addition
Usage: /headsplus blacklistwadd <World> 
Description: Adds a world to the world blacklist.
Permission: headsplus.maincommand.blacklistw.add

### World-Blacklist removal
Usage: /headsplus blacklistwdel <World> 
Description: Removes a world from the world blacklist.
Permission: headsplus.maincommand.blacklistw.delete

### Enabling/Disabling the World-Blacklist 
Usage: /headsplus blacklistw [On|Off] 
Description: Toggles the world blacklist.
Permission: headsplus.maincommand.blacklistw.toggle

### Listing the World-Blacklist contents
Usage: /headsplus blacklistwl [Page no.] 
Description: Lists blacklisted worlds.
Permission: headsplus.maincommand.blacklistw.list

### Whitelist addition
Usage: /headsplus whitelistadd <IGN> 
Description: Adds a player name to the /head whitelist.
Permission: headsplus.maincommand.whitelist.add

### Whitelist removal
Usage: /headsplus whitelistdel <IGN> 
Description: Removes a player name from the /head whitelist.
Permission: headsplus.maincommand.whitelist.delete

### Enabling/disabling the whitelist
Usage: /headsplus whitelist [On|Off] 
Description: Toggles the whitelist on and off.
Permission: headsplus.maincommand.whitelist.toggle

### Listing the whitelist contents
Usage: /headsplus whitelistl [Page no.] 
Description: Lists all the whitelisted heads from the config.
Permission: headsplus.maincommand.whitelist.list

### World-Whitelist addition
Usage: /headsplus whitelistwadd <World> 
Description: Adds a world to the world whitelist.
Permission: headsplus.maincommand.whitelistw.add

### World-Whitelist Removal
Usage: /headsplus whitelistwdel <World> 
Description: Removes a world from the world whitelist.
Permission: headsplus.maincommand.whitelistw.delete

### Enabling/Disabling the World-Whitelist
Usage: /headsplus whitelistw [On|Off] 
Description: Toggles the world whitelist.
Permission: headsplus.maincommand.whitelistw.toggle

### Listing the contents of the world whitelist
Usage: /headsplus whitelistwl [Page no.] 
Description: Lists whitelisted worlds.
Permission: headsplus.maincommand.whitelistw.list

## Debug commands
- All of these commands below require the same permission: headsplus.maincommand.debug.
### Dump
Usage: /headsplus debug dump 
Description: Dumps a debug file.

### Head
Usage: /headsplus debug head
Description: Dumps a debug file for a head (be sure to hold the head you want to debug in your main head).

### Player
Usage: /headsplus debug player <Player name>
Description: Dumps a debug file about a player.

### Clear Inventory cache
Usage: /headsplus debug clearim
Description: Clears the inventory cache for /heads. This is used if you're experiencing a bug with the heads not working correctly.

   

## Misc commands

### Main Command
Usage: /headsplus
Description: Main command with some sub-commands.
Permission: headsplus.maincommand
Alias: /hp

### Reload command
Usage: /headsplus reload 
Description: Reloads configs.
Permission: headsplus.maincommand.reload

### Information command
Usage: /headsplus info 
Description: Displays plugin info.
Permission: headsplus.maincommand.info

### Profile command
Usage: /headsplus profile [Player] 
Description: Displays your own or another player's profile.
Permission: headsplus.maincommand.profile
Permission to view other profiles: headsplus.maincommand.profile.others

### Conjure command
Usage: /headsplus conjure <Entity> [Amount] [Index] [Colour]
Description: Retreives a head of a specific type.
Permission: headsplus.maincommand.conjure

### Head information command
Permission: headsplus.maincommand.headinfo

Usage (view): /headsplus headinfo view <Entity Type> [Name|Lore|Mask] [Page] 
Description: Displays information about a specific head.

Usage (set): /headsplus headinfo set <Entity Type> <Chance|Price|Display-name|Interact-name> <Value>
Description: Sets a specified value about the head.

Usage (add): /headsplus headinfo add <Entity Type> <Name|Mask|Lore> <Value|Effect> [Colour|Amplifier]
Description: Adds a value to lore/name for a head.

Usage (remove): /headinfo remove <Entity Type> <Name|Mask|Lore> <Index> [Colour]
Description: Removes a value from the lore/name for a head.