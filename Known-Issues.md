# Issues, and why they're there
Yes, I know, I sound like a lazy plugin dev... but there are known issues you MUST know about the plugin before coming up to me and complaining. I am doing my best to fix them, however I cannot promise anything. Here they are:

* On reload or restart, heads with their sellable setting can no longer be sold.
I have known about this ever since I set up the /sellhead command. Because Bukkit loses Metadata after a restart or reload, the settings required for sellable heads are wiped out and cannot be brought back. I am working on a fix for this right now though.

* Sellable heads lose their ability to be sold when placed and broken.
The same above happens - Bukkit loses the Metadata and sadly, despite the amount of solutions I've tried, none seem to work so I'm having to use a dangerous backup plan for it.