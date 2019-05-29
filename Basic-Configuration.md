# config.yml
**The wiki is going under a rewrite. Any questions please ask on Spigot, or on the public Discord.**

Because the plugin has so many features that can be changed to your liking, the config has so many options that *may* break the plugin in one click BUUUUUUUUT let's make sure that doesn't happen!

## Section 1: blacklist
This is what handles the blocking of heads or events.

Section "default" is what stops specific heads being given. For example:

    blacklist:
        default:
            enabled: true
            list: 
            - Thatmusic99

Whilst "enabled" (meaning the blacklist is on) is true, the head of player "Thatsmusic99" can't be retrieved from /head.

Section "world" stops heads from dropping and being dropped in that specified world.

    blacklist:
        world:
            enabled: true
            list: 
            - pvp

In the world called "pvp", heads cannot be dropped or crafted.

## Section 2: whitelist

This is the part of the plugin that restricts players to certain heads only they can use. You simply set it up in the same way you would as the blacklist, e.g:

    whitelist:
        default:
            enabled: true
            list: 
            - Thatmusic99

Whilst "enabled" is true, the head of player "Thatsmusic99" is the only head that can be retreived from /head.

Similarly for the world section:

    whitelist:
        world:
            enabled: true
            list: 
            - pvp

The world "pvp" is the only world that can drop heads and allow them to be crafted.

## Section 3: mysql

If you're familiar with MySQL, you're capable of storing data that HeadsPlus uses in your server's database(s). This will be able to store the data the plugin stores in a database other than the files that data is saved to by default.

It's pretty straightfoward overall:

Option "host": The name of the database's host, e.g "localhost".
Option "port": The port for the database, e.g 3306.
Option "database": The name of the database that the data is being saved to.
Option "username": The name of the user that will allow the plugin to access the server database.
Option "password": The password that grants access to the user mentioned above.
Option "enabled": Decides whether the plugin should use MySQL or not.

## Section 4: theme-colours

Theme colours change the colours that come up in the help menu or head info menu and such. You shouldn't change the "plugin-theme-dont-change" option, otherwise your theme won't change!

You can either customise the themes yourself, or choose from the pre-made themes made:

- Classic
- Coal
- Iron 
- Ruby
- Diamond
- Emerald
- Amethyst
- Ocean
- Beehive
- Nether
- Sapphire

Please note there is a possibility these will be removed after version 6.0.0.

## Section 5: Perks

Just before I get onto the boring mechanics - let's have some fun with the perks!

### sell-heads

Allows heads to be sold. If disabled, /sellhead will be disabled too.

### drop-heads

Allows heads to be dropped from all mobs that have the option enabled. Chances/head options are configured in heads.yml.

### ignore-players

If players are added to this list, that means their head won't be dropped regardless of chance.

### craft-heads

Allows heads to be crafted, and to avoid heavy exploiting, it is disabled by default. Just to give you an idea of what these exploits are, here they include crafting the heads in creative mode and then selling them.

Remember this DOESN'T DISABLE CRAFTING! The recipes will still be loaded.

### disable-crafting

Decides whether the plugin will load head recipes or not. If this is set to true, recipes won't load until the server restarts and the option is set to false by default.

### heads-selector

This will either enable or disable the use of /heads, but not ignore headsx.yml if you use custom heads in heads.yml or similar.

### challenges

Enables and disables /hpc (challenges). 

### leaderboards

Enables and disables /hplb (leaderboards). This will not stop the plugin from counting up plugin activity, however, such as head drops, crafting and selling.

### levels

Enables and disables the plugin leveling system. Levels are based on how much XP you receive for using the plugin's features.

### player-death-messages

Enables and disables death messages being posted when a player drops their head after death.

### death-messages

The actual messages used for death messages when a player loses their head. Use {player} as a placeholder for the dead player, and {killer} for the player who killed them.

### smite-player-if-they-get-a-head

This was an April Fool's joke but the name says it all. I'm being serious. It does work. Trust me. For some reason I never got rid of it.

### mask-powerups

Allows mask effects to be applied when you place a specific mob's head on your head. Effects can be modified in heads.yml.

## Section 6: Mechanics

### theme

Sets the theme for the plugin, aka changing the colours of things such as the help menu.

Available themes include:

- CLASSIC
- COAL
- IRON
- RUBY
- DIAMOND
- EMERALD
- AMETHYST
- OCEAN
- BEEHIVE
- NETHER
- SAPPHIRE

### update

Manages the update checker. "Check" will check for an update in general and send a notification in console when an update is available. "Notify" will actually notify players in game who have the permission "headsplus.notify".

### allow-looting-enchantment

Decides whether to allow the looting enchantment to affect how many heads an entity drops on death.

### looting: ignored-entities

If the looting enchantment is enabled, you can choose some entities to ignore, e.g player heads.

### stop-placement-of-sellable-heads

Stops players from placing sellable/HeadsPlus heads. If you place a head and break it again, it is no longer sellable.

### sellhead-gui

Decides whether to use the sellhead GUI when typing /sellhead or to just sell the heads in your hand.

### debug: create-debug-files

When an error is thrown, it decides whether to create a debug file that can be sent to the author of the plugin. You can submit debug reports in the plugin discussion or Discord (NOT REVIEWS)

### debug: print-stacktraces-in-console

If true, all stacktraces caused by errors will be printed in the console.

### debug: console - debugging

Decides whether to enable debugger mode in the console, which will display information about the plugin's general activity as the server is running.

### debug: console - level

The level at which the debugging is enabled - level 1 being the least detailed, level 3 being the most.

### anvil-menu-search

Decides whether to enable the anvil GUI when searching for heads in the heads selector. This can cause issues, so it is disabled by default and replaced with the currently more reliable option: using the chat box.

### mythicmobs

Decides whether to not drop heads if an entity comes from MythicMobs - meaning that if it is a MM mob, it won't drop heads.

WIP still

# Configuring heads.yml
The heads.yml file is what keeps track of all the heads, what they drop, what the chances are of them dropping and what they're called. Here's how to configure it.

Remember if you don't want to edit heads.yml yourself, I have made a public pre-made "pro" version: https://github.com/Thatsmusic99/HeadsPlus/blob/master/heads.yml

## Name
When changing this value, it will change the head dropped when spawned in, e.g: Here's the default value for dropped zombie heads:

    zombie:
        name: MHF_Zombie

So the head spawned when a zombie dies is a zombie head. 

Now let's tweak the plugin and mess around a bit. Let's say we want the option to drop a chicken head. Go into the config and type:
    
    zombie
        name: MHF_Chicken

After that, reload the config (or start the server), and before you know it zombies will be dropping chicken heads. I mean, who wouldn't want that?

## Chance
This option means the chances of a head being dropped. 100 means every time, 0 means not at all. Here's an example:

    zombie:
        chance: 25

So what if we want zombie heads to have a 1 in 2 chance of dropping? 1 in 2 also means 50 in 100, so we change chance to 50:

    zombie:
        chance: 50

So now zombie heads are now fairly common.

## Display Name
This option is simply the displayed name of a head when you hover over the head or hold it. It is the only option that can accept colour and format codes. 

Seeing that it's pretty self-explanatory, there's a small twist when it comes to changing the display name of player heads: it uses a placeholder, {player}.

For example, say I killed Basher372 and this was the player display name value:

    player:
        display-name: '{player}''s head'

Remember when including apostrophes, you have to use two of them - one would simply mess up the config and throw errors, which you don't want. Not to mention the config likes to have apostrophes at the beginning and end of the HeadDN value, so if you forget those, the config one again won't be happy.

The display name of the skull will end up being Basher372's head - {player} is replaced with Basher372.

## Price
If you're selling heads and want to give them a specific price, you can easily toggle this. Say for example I wanted to sell a sellable llama head for $50.00, but then again, the config is scary and all I see is this:

    llama:
        price: 0.0

However, we can easily set it to:

    llama
        price: 50.0

So now you earn $50 from selling a llama head. Woohoo!

## Interact name
This option is an odd one, and usually, it's left untouched. But here's how to edit it anyway: When you click on a head, you usually get a message saying "That is [Someone]'s head!" or in this case, "That is a [Whatever]'s head!". With this option, you get to change whatever's being clicked. Say for example we want to change "That is a Blaze's head!" to "That is a heavenly human on fire's head!" - first, we need to find this option for the blaze:

    blaze:
        interact-name: Blaze

Then simply change it to:

    blaze:
        interact-name: heavenly human on fire

And et voila, you've got a heavenly human on fire!

22/01/19 - I'm looking back at this entry and wondering what the hell I was on when typing this.

# Editing messages.yml 
Simply, all messages support color and format codes. However, there are some placeholders to take note of:

## The {name} placeholder
Name of either a head or name being added to the blacklist. Can be added in:

    world-added
    world-removed
    head-added
    head-removed
    head-interact-message
    head-mhf-interact-message
    head-mhf-interact-message-2
    
## The {player} placeholder in interact messages
This is a weird placeholder, because it doesn't even show up in the config. But when you interact with a head, you can actually get the name of the player interacting with the head - for example, if I (Thatsmusic99) interacted with a head and the config option was set to this:

    head-interact-message: {player}, that is {name}''s head!

I would get the message "Thatsmusic99, that is someone's head!" - it can be used in this form in the following options:

    head-interact-message
    head-mhf-interact-message
    head-mhf-interact-message2

## the {header} placeholder
This placeholder is for the plugin prefix, which is at the top of messages.yml and commonly seen at the beginning of some options. Simply adding this placeholder will plop the prefix wherever you like - the placeholder supports all options.

## The {price} and {balance} placeholders
I've put these two placeholders under the same title because they can be used in two options only, and the same option:

    sell-success
    buy-success

## Changing the language of the plugin

HeadsPlus supports several languages currently, and to change the messages to the desired language yourself isn't too hard.

There is an option called "locale" and that's all you change in the config - job done. DON'T touch pLocale though, since that's what the plugin uses when it picks up a new language to translate each message to.

The following languages available currently include:

- Romanian (Română) by DariusTK (code: ro_ro)
- Hungarian (Magyar) by Toldi (hu_hu)
- Spanish (Español) by AlansS53 (es_es)
- German (Deutsch) by Niestrat99 (de_de)
- LOLCat (lolcat)
- English, UK (en_uk)
- French (Français) by Alexisparis007 (fr_fr)

The codes in the brackets are what you put into locale, so for example:

    locale: es_es
    pLocale: en_uk

Will change the plugin's language to Spanish after reload.

# Editing crafting.yml
Time for the scariest of them all, and personally my least favourite - crafting.yml. The reason being simply that it can't be reloaded when you issue /hp reload (true fact, and I apologize - this is why when I mention the startup, you have to reload or restart the server. However, I recently discovered you can do /hp reload after you've set up the config, NOT modified).

## Adding ingredients

Here's how to edit crafting.yml: You can only add a maximum of 8 items to the list, or the plugin will either: 1. Reset the config, 2. Throw angry errors at you.
You can only add item IDs, which can be found here: http://minecraft-ids.grahamedgecombe.com/ (without the minecraft: part).

Here's an example - say I wanted to add a blaze rod to the blaze recipe. The current config looks like this:

    blaze:
        ingredients:
        - BLAZE_POWDER

I would go to the link above and find the blaze rod ID, I'd find it's minecraft:blaze_rod. We'd take out the minecraft: to be left with blaze_rod. We simply then add this to the config:

    blaze:
        ingredients:
        - BLAZE_POWDER
        - BLAZE_ROD

Now when we restart or reload the server (remember - NOT /hp reload), we can now craft a blaze head using a skull, blaze powder, and a blaze rod! However please remember that the skull cannot be removed, this is not a custom recipe plugin (just for skulls).

## Changing the base item
Recently, I added a new feature that lets you change the base ingredient for making skulls, which used to just be a skull.

If you use 1.13 or newer versions, the material part is all you need to concentrate on.

    base-item:
        material: SKELETON_SKULL

You can change "material" to whatever item you like.

If you use 1.12.2 or older, you also have to look at the data value too. Say for example you want orange wool as a base item, you'll have to do it like this:

    base-item:
        material: WOOL
        data: 1

You can check items' data values by pressing F3+H in game.