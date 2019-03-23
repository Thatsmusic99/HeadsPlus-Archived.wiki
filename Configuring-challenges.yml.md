# Post-v6.0.0

Some changes have been made to challenges.yml since 6.0.0 was released - although, I'll mention what is post-v6.0.0 and what isn't.

## Challenge layout

### Choosing the difficulty

HeadsPlus has ten different challenge difficulties to go under - or five if you're using a version dated before v6.0.0. These include:

- EASY
- EASY_MEDIUM
- MEDIUM
- MEDIUM_HARD
- HARD
- TEDIOUS (v6.0.0)
- TEDIOUS_PAINFUL (v6.0.0)
- PAINFUL (v6.0.0)
- PAINFUL_DEADLY (v6.0.0)
- DEADLY (v6.0.0)

Firstly, choose a challenge difficulty to write underneath. Once you have one - let us begin! In this example, we'll set it to EASY_MEDIUM.

### Setting the challenge ID

Like in headsx.yml, you need a unique name for your challenge. For our example, let's call it "my_challenge". We'll add it here:

    EASY_MEDIUM:
        my_challenge:
  
        broken_bones:
        ...

### Setting the name

The name itself is the simple English (or Spanish or German or whatever) name of the challenge. For example:

   
    EASY_MEDIUM:
        my_challenge:
            name: My Challenge

This will be used when the plugin broadcasts that a player has completed said challenge, e.g "Thatsmusic99 has just completed the My Challenge challenge!"

### Setting the header

When the challenge is displayed in the challenges menu, it'll have a display name, otherwise known as the header, or challenge title. You can set it like this:


    EASY_MEDIUM:
        my_challenge:
            name: My Challenge
            header: '&8[&c&lMy Challenge!&8]'
        broken_bones:
        ...

Now, when you hover over one of the challenges to have the lore appear, that will be the title displayed.

### Setting the description

The description of the challenge speaks for itself. This will be displayed in the lore of the challenge. An example would be:

    EASY_MEDIUM:
        my_challenge:
            name: My Challenge
            header: '&8[&c&lMy Challenge!&8]'
            description: 
            - "&7Sell 20 heads!"
        broken_bones:
        ...

In case the description becomes too long, you can separate it into separate lines.

### Setting the challenge type

There are currently four different challenge types in HeadsPlus: getting heads from mobs, crafting them, selling them, or just "misc" (basically just click it and it'll complete itself). These can go by the names:

- LEADERBOARD
- CRAFTING
- SELLHEAD
- MISC

So in our little custom challenge, we want to sell the heads. In this case, we want the "SELLHEAD" type:

    EASY_MEDIUM:
        my_challenge:
            name: My Challenge
            header: '&8[&c&lMy Challenge!&8]'
            description: 
            - "&7Sell 20 heads!"
            type: SELLHEAD
        broken_bones:
        ...

### Setting a head minimum

So next we need a minimum amount of heads to complete the challenge - these heads won't be removed nor do they need to be in your inventory, as the plugin already tracks the amount of heads acquired by a player at a time.

For example, in this challenge, we want 20 heads to be sold, so 20 heads is the minimum amount of heads we want. So, this is the option we add:

    EASY_MEDIUM:
        my_challenge:
            name: My Challenge
            header: '&8[&c&lMy Challenge!&8]'
            description: 
            - "&7Sell 20 heads!"
            type: SELLHEAD
            min: 20
        broken_bones:
        ...

### Setting the reward type (and amount)

After that, we want to reward the player for completing the challenge. But how do we do that? Well, it is pretty simple...

Firstly we want a reward type. There are five different reward types to choose from:

- ECO (gives money)
- ADD_GROUP (adds a group if you're using a permissions plugin like PEX)
- REMOVE_GROUP (removes a group - I mean... it is a way to reward people, right??)
- GIVE_ITEM (gives an item or items)
- RUN_COMMAND (runs a command via console or via player)

For each example, we also want a value. Here are the values we could use for each reward type:

### ECO

So let's say we want to give players money - this is just a simple example. The reward-value as a result will be let's say $300. No problem - so the challenge will look like this as a result:


    EASY_MEDIUM:
        my_challenge:
            name: My Challenge
            header: '&8[&c&lMy Challenge!&8]'
            description: 
            - "&7Sell 20 heads!"
            type: SELLHEAD
            min: 20
            reward-type: ECO
            reward-value: 300
        broken_bones:
        ...

### ADD_GROUP and REMOVE_GROUP

Adding - let alone removing - a group to a player is just as simple as handing out cash. For the reward-value, you just need the group name - that's it. Literally. So as a result, it will look like this:

    EASY_MEDIUM:
        my_challenge:
            name: My Challenge
            header: '&8[&c&lMy Challenge!&8]'
            description: 
            - "&7Sell 20 heads!"
            type: SELLHEAD
            min: 20
            reward-type: ADD_GROUP
            reward-value: VIP
        broken_bones:
        ...

If you are removing a group though, change ADD_GROUP to REMOVE_GROUP.

### GIVE_ITEM

Unlike ECO and ADD/REMOVE_GROUP, GIVE_ITEM is a little more tricksy. But to make it simple, let's give out 5 diamonds to the player who completes this challenge in question. The reward-value itself will be DIAMOND. However, we have an extra option to add called item-amount, which will decide the amount of the said item we're giving - in this case, 5. So, the challenge will look like this:

    EASY_MEDIUM:
        my_challenge:
            name: My Challenge
            header: '&8[&c&lMy Challenge!&8]'
            description: 
            - "&7Sell 20 heads!"
            type: SELLHEAD
            min: 20
            reward-type: GIVE_ITEM
            reward-value: DIAMOND
            item-amount: 5
        broken_bones:
        ...

Now does it look any less tedious?

### RUN_COMMAND

I'd say to an extent that RUN_COMMAND is in between being easy and being a little hard to handle - but no worries, that can be explained fine.

Firstly, we want the command you're going to run itself. If you want to use the player's name at any point, just type {player}. Let's say for example /god Thatsmusic99 when I finish the challenge - the command is going to be "god {player}". Remember, do not add the slash!

Now do we want to run the command from the player or the console? We add a new option called "command-sender", and have two options to set it to: "player" or "console". If this option isn't added, it will automatically make the player send the command. But in this case, we want the console to run it - so we use "console".

So in the end, our challenge looks like this:

    EASY_MEDIUM:
        my_challenge:
            name: My Challenge
            header: '&8[&c&lMy Challenge!&8]'
            description: 
            - "&7Sell 20 heads!"
            type: SELLHEAD
            min: 20
            reward-type: RUN_COMMAND
            reward-value: 'god {player}'
            command-sender: console
        broken_bones:
        ...

There we go - it was tough, but we did it!

### Setting the head type

Now we want to sell a specific type of heads - how can we manage that? No problem: there are several head types to choose from, including every mob in your MC version. Examples can include "creeper", "ocelot", "zombie" and so on.

But to sell every head? There's an option for that - "total", which we want to use in our case!

So let's add it in - the option name for this being head-type:

    EASY_MEDIUM:
        my_challenge:
            name: My Challenge
            header: '&8[&c&lMy Challenge!&8]'
            description: 
            - "&7Sell 20 heads!"
            type: SELLHEAD
            min: 20
            reward-type: ECO
            reward-value: 300
            head-type: total
        broken_bones:
        ...

We're almost there! Just two more options to go - one of them required, the other optional to make your life easier.

### XP

HeadsPlus has a leveling system which you can tailor to your taste as much as you like now - and to earn those levels, you gain XP, which can be earned from challenges as an example. But how much XP you want to give for an individual challenge can be controlled easily!

Let's say we want to add 100 XP (remember this can't be stored as decimals/doubles). We simply add a new option called xp:

    EASY_MEDIUM:
        my_challenge:
            name: My Challenge
            header: '&8[&c&lMy Challenge!&8]'
            description: 
            - "&7Sell 20 heads!"
            type: SELLHEAD
            min: 20
            reward-type: ECO
            reward-value: 300
            head-type: total
            xp: 100
        broken_bones:
        ...

And then it's done! Unless of course you want to check the last feature out.

### Reward String

When you hover your cursor over the challenge, you'll see a description and a reward - the reward description can be managed by the plugin itself... but why can't we?

Don't worry, we sure can change it - just by overriding it with an option called reward-string.

For example, if I want the reward to display as "A lot of money and a free hug!", it can simply be added with:

    EASY_MEDIUM:
        my_challenge:
            name: My Challenge
            header: '&8[&c&lMy Challenge!&8]'
            description: 
            - "&7Sell 20 heads!"
            type: SELLHEAD
            min: 20
            reward-type: ECO
            reward-value: 300
            head-type: total
            xp: 100
            reward-string: 'A lot of money and a free hug!'
        broken_bones:
        ...

How sweet, a free hug... and that's it! It's over. Thank God. 

Any questions regarding challenges, feel free to ask me on Spigot or Discord.