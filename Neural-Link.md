# Neural Link

> The mod is in development: numbers and recipes may still change.

* **Neurosynchronizer** — a neural headset worn instead of a helmet; can be combined with a leather cap and dyed.
* **Quantum Neural Helmet** — the IC2 Quantum Helmet crafted with a neural link in a crafting table. It keeps its charge and all its quantum properties.

Both move your mind into a clone when you die (see [[Death and rebirth|Death-and-Rebirth]]).

![Neural Link](https://raw.githubusercontent.com/DLAnton/MatterRebirth/main/docs/images/wiki/hud_en.png)

## Alerts

Both bring short alerts when one of your clones is in trouble: it is losing health, its growth rolls back, it has died,
or the link to it is lost. An alert says why (no UU, no EU, the replicator is unpowered);
troubles that happen together share one card ("3 clones are losing health"). Cards keep clear of the helmet HUD, boss bars,
potion icons, the hotbar and the Hwyla tooltip. Their place and duration are in the config.

## Quantum Neural Helmet HUD

The helmet HUD (armor, the **Neural Link** row, the item in hand) is drawn in the Matter Rebirth style instead of the IC2 HUD.
The Neural Link row shows your clones by group: Ready, Growing, Paused, Stalled, Trouble, Dead, No link.
When an alert comes in, its group's slot in the row flashes first, then the card appears.

The HUD key is the same as in IC2 (Alt+X by default):
* a **short press** switches the HUD mode as in IC2: off, basic, full;
* **holding** it (1 second, configurable) opens the **full-screen Neural Link**.

## Full-screen Neural Link

![Full-screen Neural Link](https://raw.githubusercontent.com/DLAnton/MatterRebirth/main/docs/images/wiki/fullscreen_en.png)

All your clones on one screen, in columns by group. On the right is a read-only details panel:
* with nothing selected — the **summary**: how many clones, how much EU/t and UU per day they take in total, which one is closest to ready, which ones need attention;
* click a clone — **details of the clone and its replicator**: donor and operator, stage and time to ready, health and time to death,
  energy and UU-Matter, and if growth has stopped, why and what to do.

![Clone details](https://raw.githubusercontent.com/DLAnton/MatterRebirth/main/docs/images/wiki/details_en.png)

Clicking a group's caption folds it. The first Esc clears the selection, the second closes the screen.

## Look

![Look](https://raw.githubusercontent.com/DLAnton/MatterRebirth/main/docs/images/wiki/looks_en.png)

The config lets you pick the look of the HUD, the alerts and the full-screen Neural Link: **GLASS** (tinted glass)
or **MINECRAFT** (made of the game's own parts: hotbar slots, scoreboard, boss bars, advancement toasts).
It also has the HUD scale, the screen side and the offset from the edge. With the IC2 HUD unification off, IC2 draws its own HUD,
and the Neural Link row stands apart: under the IC2 HUD, top right, bottom right or in a place of your own.
