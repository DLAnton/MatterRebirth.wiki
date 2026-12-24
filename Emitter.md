The **emitter** is the heart of each half of the Replicator. A core of resonating crystal creates the field, the bowl and
the petals gather it, the membrane meters it and the lens sends it into the chamber. All sizes below are in texture pixels: 1 = 1/16 of a block.

![Four states](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/states_en.png)

## The bowl

The bowl does not move. Its nearly vertical wall and narrow floor act as a light guide: reflected core light goes up to the
membrane, or returns to the core and is emitted again. The profile was found by ray tracing and then built from flat parts:
twelve panels on each of the three levels, a one-piece floor and a flat rim.

![The bowl, level by level](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/bowl_en.png)

## The petals

The bowl gathers light but cannot control the field. The petals do: two tiers of ten, each tier in two overlapping layers.
The tiers rotate against each other.

* **Ready.** The petals close around the core as a sphere, no light escapes.
* **Pause.** The core is raised a little, the field is narrowed, and the machine holds what has grown while saving energy.
* **Growth.** The core sits right under the membrane, the upper tier opens to the pupil edge, the lower tier gathers light into the beam.
* **Destructor.** The petals retreat to the wall and nothing restrains the core.

A petal is flexible. It is always a true arc, but its radius is different in every state, because the core sits at a
different height each time. Across, the petal is rigid: it is made of lamellae on a common spring spine.

![Flexible petal and bending drive](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/petal_drive_en.png)

## How a petal bends

![Bending drive](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/drive_render_en.png)

The spring spine tends to bend the petal towards the core. A cable runs through a rib of vertebrae: a winch in the cage pulls
it, the vertebrae close up and the petal straightens. Past the rib the cable lies in low clips and the spine is thinner there,
so the arc stays true from edge to edge. The motor works only while the shape changes; holding a pose takes no energy.

## Suspension

The cage is held by three telescopes that start from carriages on ring rails. Three support points set both the position of
the petal and its tilt. The rails are fixed to the bowl, and the carriages travel along them with the tier. A carriage is open
towards the wall, so it passes the rail brackets freely.

![Petal suspension](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/suspension_en.png)

## Light

![Light](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/light_en.png)

## How it was checked

* Light: 100,000 rays per state, 95 % reflectance, light returned to the core counted with a 10 % loss.
* Mechanism: every transition between states and any mutual rotation of the tiers, all pairs of parts in 3D. No
  intersections, the smallest gap is 0.016.
* The rails, lugs and petal shapes in every state come from optimisation: clearances first, light second.

How the emitter arrived at this design: [[Emitter development history|Emitter-Development-History]].
