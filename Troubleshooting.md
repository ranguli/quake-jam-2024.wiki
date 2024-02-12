## `Could not load texture collection 'gfx/base.wad': Cannot open file` 
This means your paths for your Quake game files (pak0.pak and pak1.pak) aren't right, or maybe your .pak files are corrupted, but there's a 99.9% chance it's your paths and not corruption.


## `Could not spawn server maps/yourmap.bsp`
This error occurs when you try to launch a map in Quake that either isn't in a directory where Quake can find it (such as ~/yourquakestuff/id1/maps/yourmap.bsp`, or your map exists but it is missing critical like a player spawn point. Quake will refuse to load certain maps if they're missing required entities like player spawns, because they're essentially broken without them. 