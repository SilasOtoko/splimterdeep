# Splinterdeep

A text-based incremental game about gathering, crafting and machines. You start by punching a tree and work your way up to a powered quarry that digs by itself.

## This branch

`factories` is an experiment. `main` has the version without it.

1. Done: machines are built separately, each with its own queue, plus the mechanical press
2. Done: pipes, so a machine can pull a set number of items from storage
3. Next: factories, named groups of linked machines
4. Machines that triple and quadruple ore

It saves under `splinterdeep-factories-v1`, so it never changes a save from `main`.

## Play

Open `index.html` in a browser. There is no build step and nothing to install.

## What's in it

- **Surface:** chop trees, hunt, fish and grow crops. Food restores the energy that chopping and mining use. One task (chop, mine or fish) can run by itself, slower than by hand. Hunting is always by hand.
- **Underground:** each pickaxe breaks new ores and digs deeper: wood 50 m, stone 200 m, iron 500 m, steel 800 m, diamond 1400 m. Tunnels need wood supports every 10 blocks. Each pickaxe opens a depth level with its own mix of ores (`LEVELS` in the code), and you choose which level to mine.
- **Processing:** furnace, coke oven and blast furnace for ingots, coal coke and steel, then crushers, electric furnaces and mechanical presses. Advanced crushers also get nuggets, flint, redstone and dusts from plain stone, gravel and sand.
- **Machines:** wire, coils, circuits and casings, powered by heat generators, wind turbines and solar panels. They run a quarry and a tree cutter.
- **Storage:** a small shared backpack, cheap barrels that each hold a lot of one item and upgrade to iron, gold and diamond, and chests, upgraded through the same tiers, that hold a mix from one group of items (`GROUPS` in the code).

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

## Endgame

One of the endgame goals is to go to space. What happens there is still undecided:

- Space travel and space battles, or
- Only mining Earth from orbit with space lasers

## Ideas for later

- A quarry filter
- Batteries
- Uses for obsidian, and something new between 800 and 1400 m
- A prestige system
