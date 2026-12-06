The **Clone Replicator** grows a clone of you from UU-Matter, layer by layer: nerves and brain, blood vessels and heart,
organs, bones, muscle and skin. The numbers below are the defaults; they can be changed in the [[Configuration]].

![Growth stages](https://raw.githubusercontent.com/DLAnton/MatterRebirth/main/docs/images/growth_stages.png)

## Getting started

![Getting started](https://raw.githubusercontent.com/DLAnton/MatterRebirth/main/docs/images/wiki/start_en.png)

1. **Vacuum Syringe.** Right-click to draw your own blood, and the syringe turns into a Blood Sample. The sample remembers whose blood it is; you can hand it to another player.
2. **IC2 Scanner.** The Scanner records the sample as a pattern that keeps its owner too. Press *Save* in the Scanner window:
   the pattern goes to the **IC2 Pattern Storage** or to a Crystal Memory, as usual.
3. **Clone Replicator.** Place two Replicator Construction Blocks on top of each other and they unfold into the machine.
   The Pattern Storage goes right next to the machine: behind, below or above it. Pick your blood with the arrows and press *Start growing*.
4. **Growth.** The clone grows in six stages from liquid UU-Matter and EU. Each stage takes its UU from the tank at the start.
5. **Upkeep.** A ready clone needs a little UU-Matter and EU to stay alive.
6. **Neurosynchronizer** or **Quantum Neural Helmet** on your head. Without one, the mind is not transferred and you die as usual. See [[Neural Link|Neural-Link]].

All of this is in the game too: the **"i"** button in the machine window opens the HEI/JEI *Clone Replicator* section
(assembly, growing, the clone's life, mind transfer, how the machine works) with your server's numbers.

![In-game help](https://raw.githubusercontent.com/DLAnton/MatterRebirth/main/docs/images/wiki/hei_en.png)

## The machine

* **Ports** are the back face of both halves, the bottom and the top: energy, UU-Matter and automation. IC2 cables and pipes, or UU-Matter cells.
* **Input** is high voltage (HV, packets up to 512 EU). Each IC2 transformer upgrade raises it by one tier.
* **Upgrades:** IC2 overclockers, transformers, energy storage and ejector (pushes out empty cells).
* **Reserve slot** for an energy storage item of level 3 and up (not above the machine's tier: a Lapotron Crystal needs a transformer): it powers the machine when the grid is down.
* **Interdimensional Anchor** goes into its own slot, and the clone in this machine catches your mind from other dimensions.
* The machine keeps its own chunk loaded, no chunk loader needed. The number of machines per player can be limited in the config.

| Stage | UU-Matter | Time |
|---|---|---|
| Nerves and brain | 400 mB | 4 min |
| Vessels and heart | 300 mB | 3 min |
| Organs | 300 mB | 3 min |
| Skeleton | 300 mB | 3 min |
| Muscles | 500 mB | 5 min |
| Skin | 200 mB | 2 min |
| **Clone** | **2000 mB** | **20 min (one in-game day)** |

* **Growth** uses 512 EU/t. IC2 overclockers speed it up, but each growth step costs more: EU/t goes up with every overclocker.
  When growth stops (pause, no UU, low energy), the grown layers are held for 16 EU/t.
  Without any energy the grown layers roll back, half as fast as they grew.
* **Upkeep** of a ready clone: 32 EU/t and 24 mB of UU-Matter per in-game day. Pipes never take the last 10 days of UU from the tank.
  Without UU or energy the clone loses health: from full to zero in 20 minutes. With power its health recovers.
  At zero the clone dies and decays within a minute.
* **UU refund:** death, rollback and the trash button return 25 % of the grown clone's UU to the tank.
* **Grow again:** a new clone starts growing by itself right after the previous one has taken your mind or has died.
* **Protection:** from the start of growth until the chamber is empty, only the blood donor (and server operators) can open, control and break the machine.
* **Comparator:** 0 empty, 1–6 growth stage, 10–15 health of a ready clone, 9 dead.
* **Nickname.** The clone and the machine know the player by UUID. The sample, the machine window and the Neural Link show the current nickname, even if it changed after the blood was drawn.
