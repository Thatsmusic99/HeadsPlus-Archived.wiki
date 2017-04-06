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

## SellHeads
The sellHeads option requires only Vault in order to run properly. If these are not enabled on your server, then HeadsPlus won't be able to use the SellHeads command.

But if you don't want players making easy cash from heads, you can easily disable it:

    sellHeads: false

## CraftHeads
Unlike other plugins, HeadsPlus offers custom recipes. But if you want to disable these recipes, you can disable them here:

    craftHeads: false

## Version
Easiest thing to configure: don't change it. If you do change it, it will break the plugin and prevent you from knowing about config updates.

# Configuring heads.yml
The heads.yml file is what keeps track of all the heads, what they drop, what the chances are of them dropping and what they're called. Here's how to configure it.

## N Value
The "N" value is not like the nth term at all, it stands for "Name". So when changing this value, it will change the head dropped when spawned in, e.g: Here's the default value for dropped zombie heads:

    zombieHeadN: MHF_Zombie

So the head spawned when a zombie dies is a zombie head. Unlike DN, you MUST NOT INCLUDE QUOTES. Since the death event takes strings straight from the config, it won't accept quotes. Who's ever seen quotes in IGNs anyway?

Now let's tweak the plugin and mess around a bit. Let's say we want the option to drop a chicken head. Go into the config and type:
    
    zombieHeadN: MHF_Chicken

After that, reload the config (or start the server), and before you know it zombies will be dropping chicken heads. I mean, who wouldn't want that?
