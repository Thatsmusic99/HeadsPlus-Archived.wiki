# Configuring headsx.yml

As of 3.0.0-BETA, headsx.yml is now a config. But what is it? In some cases it looks like heads.yml but with an x on it. I'll explain the main features of it, and why it's a thing.

## Why do we have headsx.yml?

The basic function of headsx is to provide heads to players that cannot be provided by player, but by texture. In other words, you can make your own custom head.

However, there are multiple risks when using headsx. This includes crashing your Minecraft client, but not the server. In other words, if you can't understand headsx, then don't attempt to use it; just leave it as it is.

## Configuring headsx.yml

So say we want to add a custom head to the heads database without using someone's IGN. How do we do that?

Firstly you need a unique name. Take for example a bush with purple flowers. Keep it simple, and add this as a line, if you want to the top of the heads section:

     heads:
         bush_purple_flowers:
      
         wood_a:
         ...

This will be the base of the head. The main name ("bush_purple_flowers") will not be used itself in the plugin, or at least visibly. But if you want to use it easily in configuration such as using headsx in heads.yml, you'd want to give it a memorable name.

### Price 

Next to add is the price. In most options you'll find that the option set for price is default. Default is the value set at the top of the config:

    options:
        default-price: 10.0

In other words, if you set the price to default on an individual head, it will automatically set that price to 10.0:

    heads:
        bush_purple_flowers:
            price: default

Although if you want the head to be free, you can just use the free option: 

    heads:
        bush_purple_flowers:
            price: free

Or just set the price to a double value, for example 20.0 if you want to be a bit pricey.

### Section

Next if you want the head to appear in the heads selector, you have to assign it to a section. Valid sections are listed at the bottom of the config, under heads:

    sections:
        ...

For example, if we have the decoration section in sections and want to set bush_purple_flowers' section to that, we just add (ignore the price):

    heads:
        bush_purple_flowers:
            price: default
            section: decoration

See? Easy!

You can always add your own custom sections if there aren't enough. Make them in this format:

    alphabet:
        display-name: '&8[&6Alphabet&8]'
        texture: HP#wood_a

"alphabet" is the section ID and is used in the "section" option for heads.

### Database value

So if you want the head to show up in the selector, you can just set this option to true. Or if you just want it for configuration purposes, just set it to false. In this case we do want it in the selector, why else would we give it a section?

    heads:
        bush_purple_flowers:
            price: default
            section: decoration
            database: true

### Encode

Encode is an untested feature in the plugin and does hold the potential to crash a Minecraft client. For now, just set it to false for this tutorial:

    heads:
        bush_purple_flowers:
            price: default
            section: decoration
            database: true
            encode: false

### Display name

So if you're using the head in the selector, then it needs a display name. Colour is all translated to its needed codes automatically, so if you use colour codes then they will work just fine.

For example, say we want '&8[&aBush with &5Purple Flowers&8]'. This keeps it attractive, but you can always set it to what you like. If you're happy, just add the option onto the bush_purple_flowers:

    heads:
        bush_purple_flowers:
            price: default
            section: decoration
            database: true
            encode: false
            displayname: '&8[&aBush with &5Purple Flowers&8]'

### The texture

Now that we have all of the mechanism sorted, we want the actual texture. For the texture, we can go to several websites including freshcoal. The website we'll use here is minecraft-heads.com.

Do this in a number of steps:

1. Go to "Custom Heads"
2. Type in a term in the search bar, in this case "bush with purple flowers":

![](https://i.imgur.com/8PXDpol.png)

(Please excuse my MS Paint skills I know they're fab but I want to make this as easy as possible)

3. If your wanted results come up, click on the head you like and that matches the requirements you want.
4. Click "copy" on the Give-Code (honestly, it's optional, but the Give-Code is the easiest to take apart here):

![](https://i.imgur.com/rwS1U09.png)

Once you've done that, add a texture option to your head and paste in the give-code:

    heads:
        bush_purple_flowers:
            price: default
            section: decoration
            database: true
            encode: false
            displayname: '&8[&aBush with &5Purple Flowers&8]'
            texture: /give @p skull 1 3 {display:{Name:"Bush with Purple Flowers"},SkullOwner:{Id:"9d5fd2f4-e1f8-4307-a42e-e0e2f631a256",Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNGU3NTc1YmQyOTJlZTk4MDE4YzUyNjg0ZmJkMmYzMTg5YjI0ZTUyNDE2YjIwZTM4MDI1NGNhZmEzZDM5MCJ9fX0="}]}}}

Now there's quite a lot of rubbish we don't want there. What we want is the gibberish in the middle, the "Value" option. So delete everything up to the quote marks (after Value:), and delete everything, starting from an equal signs, that come after and finish the job:

    heads:
        bush_purple_flowers:
            price: default
            section: decoration
            database: true
            encode: false
            displayname: '&8[&aBush with &5Purple Flowers&8]'
            texture: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNGU3NTc1YmQyOTJlZTk4MDE4YzUyNjg0ZmJkMmYzMTg5YjI0ZTUyNDE2YjIwZTM4MDI1NGNhZmEzZDM5MCJ9fX0

And that should do it! You have your own custom head! If your server's already running, use /hp reload to see if it comes up.

## Using heads.yml

If you want to use custom heads in heads.yml, then it's never been easier. Take for example you want parrots to drop parrot heads, take the head in question from headsx.yml:

    heads:
        parrot:
            price: default
            ...

Take the "parrot" value under the "heads" section. Then, go to heads.yml and add this to the parrot name list:

     parrot:
         name:
         - HP#parrot

The HP# prefix says it comes from headsx.yml. Now just reload the config and watch the magic happen!

# Configuring challenges.yml

# Configuring levels.yml

# Configuring inventories.yml