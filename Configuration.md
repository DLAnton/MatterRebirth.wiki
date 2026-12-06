# Configuration

*Mods → Matter Rebirth → Config* in the main menu, or `config/matterrebirth.cfg`.

## Balance

On a server the server's values apply; players see them in the machine window and in HEI. Prices and clone life change after re-entering the world.

| Option | Default | Range |
|---|---|---|
| UU-matter per clone, mB | 2000 | 500–16000 |
| Clone growth time, min | 20 | 5–120 |
| Growth, EU/t | 512 | 128–2048 |
| Layer keeping, EU/t — while growth stops | 16 | 4–512 |
| Clone life, EU/t | 32 | 8–2048 |
| Clone life, mB UU per in-game day | 24 | 6–1000 |
| UU returned on death, % — also on rollback and trash | 25 | 0–50 |
| Life without power, min — health from full to zero | 20 | 5–60 |
| Experience kept: synchronizer, % | 50 | 0–100 |
| Experience kept: quantum helmet, % | 100 | 0–100 |
| Awakening effects, % — of the normal length | 100 | 50–200 |
| Blood sample value, mB — pattern value for the IC2 Scanner and Replicator | 10 | 1–1000 |
| Replicators per player — 0 for no limit | 0 | 0–1000 |

## General

* **Soulbound enchantments** — enchantment ids that keep an item with the player on mind transfer.

## HUD

Each player has their own.

* **Unify with the IC2 HUD** — the helmet HUD in the Matter Rebirth style instead of the IC2 HUD.
* **Look** — GLASS or MINECRAFT.
* **HUD scale** — Auto (same as the game's GUI) or your own.
* **Helmet HUD side**, **HUD shift from the edge**, **HUD shift down**.
* **Neural Link place apart from IC2** — under the IC2 HUD, top right, bottom right or a place of your own (**Custom place: across** and **down**, in % of the screen).
* **Alert place** — top left, top center, top right or bottom right; **Alert time** — 2–15 s.
* **Hold to open Neural Link** — 0.5–2 s.

## Performance

Eye candy that noticeably adds to rendering; each player has their own.

* **Laser projectors**, **LED print**, **Hologram while printing**
* **Detail distance** — farther away only the plain print is drawn (0 = full detail at any distance)
* **Unfolding on assembly**, **Replicator ring glow**
* **Clone shadows with shaders** — off by default: the machine takes about twice as long to draw
