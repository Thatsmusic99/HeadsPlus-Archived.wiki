So I clearly should've done this a while ago.

# HeadsPlus API
Believe it or not, HeadsPlus does have an API available to developers of which they are able to use. The API can grant a lot of information to you, such as:

- When a mob drops a head
- When a player crafts a head
- When a player purchases a head
- When a player's score on the leaderboard increments
- When a player drops a head (after death)
- Information about a challenge
- Information about a level
- Show whether a head is sellable or not
- Being able to create your own head from a texture and display name
- Get a player's score in the leaderboards
- Get plugin information about a player

## Implementing the plugin

First things first, you have to check if the plugin actually exists... so to do that, just add this into your onEnable() method:

    if (getServer().getPluginManager().getPlugin("HeadsPlus") != null) {
        HeadsPlusAPI headsPlusAPI = ((HeadsPlus) getServer().getPluginManager().getPlugin("HeadsPlus")).getAPI();
        getLogger.info("Hooked into HeadsPlus!");
    } else {
        getLogger.severe("HeadsPlus was not found!")
    }

This will give you the API instance.

## Using the API class
None of these methods are static, so you need an actual instance of the API like above.

### ItemStack getHead(String option)
Description: Gets a head from headsx.yml. 

String option - The unique name given to the heads in the file, e.g "rose_bush".

Returns the requested head.

### boolean isSellable(ItemStack is)
Description: Checks if a head can be sold.

ItemStack is - The itemstack being checked.

Returns true if the head can be sold.

### ItemStack createSkull(String texture, String displayname)
Description: Creates a custom head from a texture.

String texture - The texture being applied to the head.
String displayname - The displayed name on the head.

Returns a new skull.

### String getTexture(String owner)
Description: Gets the texture of a player.

String owner - the player's name.

Returns the player texture.

### String getSkullType(ItemStack is)
Description: Gets the skull type 

ItemStack is - The head that is going to be checked.

Returns the type of mob that the head comes from, or "invalid" if none of them.

### int getPlayerInLeaderboards(OfflinePlayer p, String section, String database)
Description: Gets the score a player has in the leaderboards.

OfflinePlayer p - The player being quieried.
String section - Either "total" to get all mobs or a specific mob name.
String database - Either "headspluslb" for hunting, "headsplussh" for selling, or "headspluscraft" for crafting.

Returns the score the player has, or -1 if an error occured.

###  List<Challenge> getChallenges()
Description: Gets every single challenge.

Returns a list of, well, every challenge in the plugin.

### Challenge getChallenge(String challengeName)
Description: Gets a challenge by its display name.

String challengeName - The display name of a challenge.

Returns the actual challenge.

### Challenge getChallengeByConfigName(String name)
Description: Gets a challenge by its actual name in the challenges.yml config.

String name - The configuration name of the challenge, e.g "first_heads_sold".

Returns the requested challenge.

# Events

## EntityDropHeadEvent
Description: Fires when an entity's head is dropped.

### boolean isCancelled()
Description: Returns whether the event is cancelled or not.

Returns true if the event is cancelled.

### void setCancelled(boolean b)
Description: Sets whether the event is cancelled or not.

boolean b - If set to true, the event is cancelled.