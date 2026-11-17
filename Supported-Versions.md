# Supported Versions

| Minecraft | Fabric | NeoForge |
|---|---|---|
| 26.3 | `lastused-<version>+mc26.3-fabric.jar` | `lastused-<version>+mc26.3-neoforge.jar` |

Install the file for your loader on the **client and the server**.

## What "tested" means

For each file: the automated game tests (16 server-side scenarios), a dedicated-server start, a client start that
joins a fresh world and checks the tooltip, a restart check (data written, server process restarted, data read
back) and multiplayer join checks over the network. In addition, all 27 manual tests (tool, weapon, food, bow and
shield, placing, armor and elytra, chests, death, shulker boxes, anvil, restarts, multiplayer hand-over, clock
offset, server without the mod, every config option) were played by hand on both loaders before 1.0.0.

## Exact versions used in testing

| Minecraft | Fabric Loader | Fabric API | NeoForge |
|---|---|---|---|
| 26.3 | 0.20.1 | 0.166.2+26.3 | 26.3.0.109 |

## Integrations

None needed: the line is added through the standard tooltip events of Fabric and NeoForge, so other mods' tooltip
lines stay untouched.
