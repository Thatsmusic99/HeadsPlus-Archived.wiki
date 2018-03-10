# The section regarding heads.yml is outdated. Please wait until it is updated.

# Editing config.yml

Because the plugin has so many features that can be changed to your liking, the config can look scary and make absolutely no sense whatsoever. For example, what's the difference between N and DN? Here's a small guide to the config files:

## The blacklist
One pleasant thing about this plugin is that it allows you to blacklist commonly used heads found on sites such as freshcoal, or even racist/inappropriate heads raiders/griefers could spam. The blacklist can be easily modified IG, using the following command:

    /headsplus blacklistadd <IGN>

This command will NOT log capital letters due to the way the plugin processes the blacklist, so don't worry about inserting any caps. However, if you do this:

    blacklist:
        Thatsmusic99

This is nothing to worry about. The plugin still takes in the IGN and blacklists it, whether it has a capital letter or not. 

To remove heads, you can manually remove them from the config or use this command:

    /headsplus blacklistdel <IGN>

Any letters that cannot be read in the config will not be processed (this is automatic, so it wasn't my magic or anything), so it doesn't break the plugin.

## Turning the blacklist on and off
Time to take some pressure off everyone. The config and IG command for enabling/disabling is simple, for the config just do:

    blacklistOn: false

to disable, and the IG command:

    /hp blacklist [On|Off]

The [On|Off] parameters are optional. Without them, if the blacklist is enabled, it is disabled, if disabled, it is re-enabled.

## The World blacklist
Are there worlds where you don't want mobs and the such to drop heads? Where you don't want players to craft heads and make easy money? Easy fix. In the config, you'll find blacklistw (blacklist world):

    blacklistw: []

To add onto it in game, you can use the command:
 
    /hp blacklistwadd <World>

And to just remove, do:

    /hp blacklistwdel <World>

## The whitelist
Why blacklist every single head in the world when you can just use this simplistic tool? That's right. We have whitelists now!

This works in the same manner as blacklists, but will override them. So if you have a blacklisted head that isn't whitelisted, then you'll get told that the head isn't whitelisted. But if that head was whitelisted, it would still be blacklisted.

## SellHeads
The sellHeads option requires only Vault in order to run properly. If these are not enabled on your server, then HeadsPlus won't be able to use the SellHeads command.

But if you don't want players making easy cash from heads, you can easily disable it:

    sellHeads: false

## CraftHeads
Unlike other plugins, HeadsPlus offers custom recipes. But if you want to disable these recipes, you can disable them here:

    craftHeads: false

## Auto reload on first join
What the config's talking about here is that after the server starts up, the first player that joins will trigger the reload command. This is an option because some servers may have issues with head textures and sometimes lore not showing up when someone tries to craft a skull. If you don't have craftHeads on or your server loads head textures just fine, you can disable it, however I would recommend keeping it on for best experience:
    
    autoReloadOnFirstJoin: true

## World blacklist
Unlike the blacklist of heads, this blacklists worlds where you don't want mobs to drop their heads and players to craft heads. Take for example creative worlds - you don't want everyone crafting heads and making easy money from Creative, which is why craftHeads is disabled by default. To add a world, you just have to add the world name to the blacklistw option:

    blacklistw:
    - creative

Or use the command to add a world:

    /hp blacklistwadd <World>

Or to remove:

    /hp blacklistwdel <World>

## Toggling the world blacklist
Sometimes we just need a change, don't we? To disable the world blacklist, tweak the option:

    blacklistwOn: true

to false. Or you can use the command:

    /hp blacklistw [On|Off]

## Theme colors
### Added in 1.1.0
A recent new feature came out, introducing the theme colors. This can be modified in the config - but what does it do? It allows you to change the colors on the help menu. It's pretty self-explanatory - all Minecraft colors are accepted, however you can't used the color codes, e.g &5, &7 etc. You'll have to use the official names.

### Other themes
Or alternatively, there's the custom themes. How to get those themes though? It's easier said than done; find the value theme (DON'T CHANGE pTheme!!), and include one of the following values:

- Classic
- Coal
- Iron
- Ruby
- Diamond
- Emerald
- Amethyst
- Ocean
- Beehive
- Sapphire

## Update checker and notifier
This is pretty self-explanatory. The update checker checks for plugin updates, so if you turn it off, it won't check for updates. If it is turned on, it will search for a new update and post a response in console.

The notifier meanwhile is used to notify admins in game of the update (the permission node is headsplus.notify). This won't change anything in the console.

## Stopping the placement of sellable heads.
If you place a sellable head and break it again, you'll notice it loses the ability to be sold. Why is this? I don't know either - it's something to do with Spigot or similar. Anyways, let's get to the point.

This option makes it so that sellable heads can't be placed for them to lose their sellable ability. This can always be bypassed:

    stop-placement-of-sellable-heads: false

# Configuring heads.yml
The heads.yml file is what keeps track of all the heads, what they drop, what the chances are of them dropping and what they're called. Here's how to configure it.

Remember if you don't want to edit heads.yml yourself, I have made a public pre-made "pro" version: https://github.com/Thatsmusic99/HeadsPlus/blob/master/heads.yml

## N Value
The "N" value is not like the nth term at all, it stands for "Name". So when changing this value, it will change the head dropped when spawned in, e.g: Here's the default value for dropped zombie heads:

    zombieHeadN: MHF_Zombie

So the head spawned when a zombie dies is a zombie head. Unlike DN, you MUST NOT INCLUDE QUOTES. Since the death event takes strings straight from the config, it won't accept quotes. Who's ever seen quotes in IGNs anyway?

Now let's tweak the plugin and mess around a bit. Let's say we want the option to drop a chicken head. Go into the config and type:
    
    zombieHeadN: MHF_Chicken

After that, reload the config (or start the server), and before you know it zombies will be dropping chicken heads. I mean, who wouldn't want that?

## C Value
The "C" value stands for chance, which means the chances of a head being dropped. 100 means every time, 0 means not at all. Here's an example:

    zombieHeadC: 25

So what if we want zombie heads to have a 1 in 2 chance of dropping? 1 in 2 also means 50 in 100, so we change zombieHeadC to 50:

    zombieHeadC: 50

So now zombie heads are now fairly common.

## DN Value
The "DN" stands for display name, which is simply the displayed name of a head when you hover over the head or hold it. The DN value is the only value that can accept colour and format codes. 

Seeing that DN is pretty self-explanatory, there's a small twist when it comes to playerHeadDN: it uses a placeholder, %d. But what does %d do?

%d means the player head's name, so for example, say I killed Basher372 (just FYI, I know him, he's just not a Minecraft player anymore) and this was playerHeadDN's value:

    playerHeadDN: '%d''s head'

Remember when including apostrophes, you have to use two of them - one would simply mess up the config and throw errors, which you don't want. Not to mention the config likes to have apostrophes at the beginning and end of the HeadDN value, so if you forget those, the config one again won't be happy.

The display name of the skull will end up being Basher372's head - %d is replaced with Basher372.

## P value
If you're selling heads and want to give them a specific price, you can easily toggle this. Say for example I wanted to sell a sellable llama head for $50.00, but then again, the config is scary and all I see is this:

    llamaHeadP: 0.0

The reason the 0.0 is there is because the value is a double, not an int, so in other words you have to put a decimal place unless you want the plugin to start yelling at you.

However, we can easily set it to:

    llamaHeadP: 50.0

So now you earn $50 from selling a llama head. Woohoo!

## EN Value
The EN value is an odd one, and usually, it's left untouched. But here's how to edit it anyway: When you click on a head, you usually get a message saying "That is [Someone]'s head!" or in this case, "That is a [Whatever]'s head!". With the EN value, you get to change whatever's being clicked. Say for example we want to change "That is a Blaze's head!" to "That is a heavenly human on fire's head!" - first, we need to find the EN value for the blaze:

    blazeHeadEN: Blaze

Then simply change it to:

    blazeHeadEN: heavenly human on fire

And et voila, you've got a heavenly human on fire!

# Editing messages.yml 
Simply, all messages support color and format codes. However, there are two placeholders you must know of:

## The %w placeholder
The %w placeholder stands for "world", which will return the name of a world. However, this is only available in the following message options:

    world-added
    world-removed

## The %p placeholder
The %p placeholder stands for "player", which returns the name of a player. Once again, it can only be used in the following options:

    head-added
    head-removed

Or otherwise, it means the owner's head in:

    head-interact-message
    head-mhf-interact-message
    head-mhf-interact-message-2
    
## The %m placeholder
This is a weird placeholder, because it doesn't even show up in the config. But when you interact with a head, you can actually get the name of the player interacting with the head - for example, if I (Thatsmusic99) interacted with a head and the config option was set to this:

    head-interact-message: %m, that is %p''s head!

I would get the message "Thatsmusic99, that is someone's head!" - it can be used in the following options:

    head-interact-message
    head-mhf-interact-message
    head-mhf-interact-message2

## %h placeholder
### Added in 1.1.1
This placeholder is for the plugin prefix, which is at the top of messages.yml and commonly seen at the beginning of some options. Simply adding this placeholder will plop the prefix wherever you like - the %h placeholder supports all options.

## The %l and %b placeholders
I've put these two placeholders under the same title because they can be used in one option only, and the same option:

    sell-success

The %l placeholder is used to show the amount given to a player when they sell their head, and %b is the total balance afterwards.

# Editing crafting.yml
Time for the scariest of them all, and personally my least favourite - crafting.yml. The reason being simply because it can't be reloaded when you issue /hp reload (true fact, and I apologise - this is why when I mention the startup, you have to reload or restart the server. However I recently discovered you can do /hp reload after you've set up the config, NOT modified).

Here's how to edit crafting.yml: You can only add a maximum of 8 items to the list, or the plugin will either: 1. Reset the config, 2. Throw angry errors at you.
You can only add item IDs, which can be found here: http://minecraft-ids.grahamedgecombe.com/ (without the minecraft: part).

Here's an example - say I wanted to add a blaze rod to the blaze recipe. The current config looks like this:

    blazeI:
    BLAZE_POWDER

I would go to the link above and find the blaze rod ID, I'd find it's minecraft:blaze_rod. We'd take out the minecraft: to be left with blaze_rod. We simply then add this to the config:

    blazeI:
    BLAZE_POWDER
    BLAZE_ROD

Now when we restart or reload the server (remember - NOT /hp reload), we can now craft a blaze head using a skull, blaze powder and a blaze rod! However please remember that the skull cannot be removed, this is not a custom recipe plugin (just for skulls).