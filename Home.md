# Introducing HeadsPlus, the next step for server owners wanting to implement the use of skulls in their server!

In short, HeadsPlus is a heads plugin made to replace all outdated head plugins that may not be maintained for newer server versions such as 1.13 and future versions like 1.14. Summary of features according to SpigotMC:

- A head command (of course ;) - only in some cases, it loads head textures quicker*)
- Head blacklist to avoid heads either being spammed in or inappropriate ones that need to stop being used.
- Entities dropping their heads when they die - not to mention the chances and the head are completely configurable!
- Shapeless recipes that can create heads, which can too be edited - and if you like, disabled.**
- Most of the messages in the plugin are completely configurable!
- Sellable heads **(requires Vault to work)**
- Complete heads selector
- Leaderboards for competing against other players!
- Themes for the help menu!
- Challenges with gainable XP, rewards, and all sorts of excitement!
- Despite having a native version of 1.13, it supports backwards compatibility of up to 1.8.x - probably the scariest thing I've achieved so far in development.
- Much more!

\* Does not apply if your server is in offline mode, and I can't guarantee this will happen every time.

** This is to avoid heavy exploits that could be abused. Read below on how to set crafting up properly.

## What HeadsPlus needs you to do when installing to a server
When you first use the plugin, HeadsPlus has a few things it needs you to set up, only if you want the shapeless recipes to work:

1. Start up the server with the plugin, same as you usually would do with the plugin.
2. For worlds like minigame worlds or creative worlds, add them to the world blacklist in config.yml. This will prevent the players from making easy money out of crafting heads. (Check the full list of commands and config file).
3. Change "craft-heads" (under "perks" in config.yml) to true.
4. Run the command /hp reload.
5. Happy crafting!

But if you want it to be shut down entirely, set "disable-crafting" (under "perks" in config.yml) to true and restart/reload the server, /hp reload has no effect currently.

Any issues, contact me on Spigot ( https://www.spigotmc.org/members/thatsmusic99.318719/ ) or on the issue tracker.