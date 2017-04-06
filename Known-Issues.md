# Issues, and why they're there
Yes, I know, I sound like a lazy plugin dev... but there are known issues you MUST know about the plugin before coming up to me and complaining. I am doing my best to fix them, however I cannot promise anything. Here they are:

* Sellable heads lose their ability to be sold when placed and broken.
Bukkit loses the Metadata and sadly, despite the amount of solutions I've tried, none seem to work. If you want to have your head sold, /sellhead it instead of placing and breaking it...

* crafting.yml doesn't reload when issuing /hp reload.
For some stupid reason, I've included the code which should have edited and reloaded the crafting system, it just doesn't work. For now, you either need to use /reload (NOT RECOMMENDED) or when you first enable the plugin, edit crafting.yml and wait for the next server restart (unless you do it manually). I know it's annoying and I'm trying to do my best to fix it.
