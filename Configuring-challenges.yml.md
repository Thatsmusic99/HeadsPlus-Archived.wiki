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
            header: "&8[&c&lMy Challenge!&8]
        broken_bones:
        ...

Now, when you hover over one of the challenges to have the lore appear, that will be the title displayed.

### Setting the description

The description of the challenge speaks for itself. This will be displayed in the lore of the challenge. An example would be:

    EASY_MEDIUM:
        my_challenge:
            name: My Challenge
            header: "&8[&c&lMy Challenge!&8]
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
            header: "&8[&c&lMy Challenge!&8]
            description: 
            - "&7Sell 20 heads!"
            type: SELLHEAD
        broken_bones:
        ...