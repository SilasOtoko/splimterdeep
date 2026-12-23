# Splinterdeep

A text-based incremental game about gathering, crafting and machines. You start by punching a tree and work your way up to a powered quarry that digs by itself.

## Play

Open `index.html` in a browser. There is no build step and nothing to install.

## What's in it

- **Surface:** chop trees, hunt, fish and grow crops. Food restores the energy that chopping and mining use.
- **Underground:** each pickaxe breaks new ores and digs deeper: wood 50 m, stone 100 m, iron 200 m, steel 400 m, diamond 800 m. Tunnels need wood supports every 10 blocks.
- **Processing:** furnace, coke oven and blast furnace for ingots, coal coke and steel, then a crusher and an electric furnace.
- **Machines:** wire, coils, circuits and casings, powered by heat generators, wind turbines and solar panels. They run a quarry and a tree cutter.
- **Storage:** a limit per item, raised with chests and crates.

Machines, crafting, fishing and crops keep going while the game is closed, for up to 8 hours.

## Code

Everything is in `index.html`: styles, markup and one plain script, with no dependencies. The script is in sections marked by comments:

| Section | What it holds |
| --- | --- |
| Balance | Speeds, costs, drop rates, tools, recipes (`ITEMS`), blocks (`BLOCKS`) and machines (`MACH`) |
| State | The save format, loading and checks on loaded saves |
| Rules | Swinging, crafting, machines, power and time away |
| Interface | Drawing the page from the state |
| Input | Buttons, keyboard and touch |
| Run | Starting up, the game loop and autosave |

To change the game's balance, start with the Balance section.

## Saves

The game saves to the browser's `localStorage` under `splinterdeep-v1`. Settings has a save code for moving progress to another browser or device. When you change the save format, update `fix()` so older saves still load.

## Ideas for later

- A quarry filter, or a use for spare stone
- Batteries, which would give lead a use
- Uses for obsidian, and something new between 400 and 800 m
- A prestige system
