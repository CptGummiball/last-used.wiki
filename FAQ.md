# FAQ

**Why does cobblestone (or bread, or arrows) show nothing?**
Two stacks with different timestamps never merge in Minecraft. To keep inventories tidy, stackable items are not
tracked by default. Server owners can set `tracking.stackable_items=true`.

**I right-clicked a chest with my sword and the time did not change.**
Opening a chest uses the chest, not the sword. Only actions where the item itself did something count.

**The age is wrong / shows "just now" for an old item.**
Ages use the server's clock; the client corrects its own clock difference at login. If the server's clock was
moved back, items used "in the future" show "just now" until they are used again.

**Does it work if only the server (or only the client) has the mod?**
Install it on both. A client with the mod on a server without it shows existing timestamps but no "never" lines.

**Is this the original Last Use Tooltip?**
No. Last Used is an independent reimplementation of that idea by perusi for Fabric and NeoForge 26.3, with no
official connection to the original author.
