# Getting Started

1. Download the file for your loader (Fabric needs Fabric API) and put it into the `mods` folder of your game –
   and of your server, if you play on one. Every player on that server needs it too.
2. Start the game. Hover a tool, weapon or armor piece: new items say **Last used: never**.
3. Use the item – mine a block, hit a mob, block with the shield – and the line changes to **Last used: just now**.

Settings are in `config/lastused.properties` (created on first start; restart after changes).
Stackable items (blocks, food, arrows) are not tracked by default, so your stacks keep merging.
