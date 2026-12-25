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

## Inside the block

This is how the emitter sits in the four-block replicator, which is in development: the bowl takes the upper half of the block, and everything that feeds it stands below.

![Emitter block with two walls removed](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_open_en.png)

* **Energy** comes from the ports to the HV windings and is kept in a 1,000,000 EU store. The core works in pulses, so capacitors stand before it: they release their charge in a burst, and a coil under the bowl floor passes it to the core by field.
* **The core** hangs in the field of twelve coils, nothing is connected to it. The bowl stands on a load ring and seven columns.
* **Matter** comes by pipe or from capsules into a 16,000 mB tank, and a pump drives it through the feed focus to the rim nozzles. Each nozzle has its own doser. When a clone dissolves, matter returns from the absorbers through the return focus, the condenser and the filters back to the tank.
* **Capsules**: a full one goes into the drum, a needle drains it into the tank, the empty one leaves the block.
* **Projectors**: the lasers sit on the block walls, and light guides carry the beam into the chamber posts. Motors in the corners move the carriages: the lower block drives the lower ones, the upper block the upper ones.
* **Cooling** runs on the liquid matter itself, there is no separate coolant. A pump drives it from the tank through the hot units into eight coils on the walls and back to the tank. Fans take air in through the lower grilles of the hull and blow the heat out through the upper ones. In the upper block it is the other way round, so the grilles on the side are symmetrical.
* **Teleporters and transformers** from the recipe do not fit inside whole, each of them is a block in its own right. Their working parts are used: the rings and the diamond of a teleporter, the cores and windings of a transformer.

![Section of the lower block](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_cut_lower_en.png)
*Section of the lower block, back half.*

![Section of the upper block](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_cut_upper_en.png)
*Section of the upper block, front half. It is the same block turned bowl down.*

### Circuits

Each system of the block on its own, without its neighbours.

![Load-bearing frame](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_circuit_karkas_en.jpg)
*Load-bearing frame. The floor and deck carry the columns, the load ring stands on them, and its brackets hold the bowl. The core touches nothing: the field of twelve coils holds it.*

![Energy](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_circuit_energiya_en.jpg)
*Energy. Port, ring bus, lower transformer, energy store, upper transformer, converter, pulse capacitors, exciter, core.*

![Matter feed](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_circuit_materiya_en.jpg)
*Matter feed. Port, valve, tank, pump, focus, feed ring, nozzles. Pressure pulse: accumulators, valve station, load ring, dosers.*

![Matter return](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_circuit_vozvrat_en.jpg)
*Matter return. Absorbers in the rim plate, return ring, focus, condenser, filters, tank.*

![Capsules](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_circuit_kapsuly_en.jpg)
*Capsules. A full capsule goes from the port to the station, the needle opens it and the matter goes to the tank. The ejector drives the empty one back to a port.*

![Control](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_circuit_upravlenie_en.jpg)
*Control. Port, data ring, cabinet with the computer. It commands the focuses, valves and drives, and through the wall harnesses the boards, amplifiers, lasers and fans.*

![Projectors](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_circuit_proektory_en.jpg)
*Projectors. The laser sends light into the chamber post, which carries it to the projector head in the block above. The carriage is moved along its rack by the amplifier, motor, belt and lead screw.*

![Cooling](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_circuit_ohlazhdenie_en.jpg)
*Cooling. Matter from the tank is pumped to the hot units (light blue), hot matter goes to the coils (red) and cooled matter back to the tank (blue). Air: lower grilles, fan, coil, upper grilles.*

### Block drawings

The unit numbers are the same on every sheet and in the pictures above.

![Section A–A](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_section_a_en.png)
*A–A, section on the axis.*

![Section B–B](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_section_b_en.png)
*B–B, tank and matter return.*

![Section C–C](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_section_c_en.png)
*C–C, capsules and control.*

![Views by level](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_levels_en.png)
*Top views at four levels.*

![Load-bearing frame and energy](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_circuits_1_en.png)
*Load-bearing frame and energy.*

![Matter feed and return](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_circuits_2_en.png)
*Matter feed and return.*

![Capsules and control](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_circuits_3_en.png)
*Capsules and control.*

![Projectors and cooling](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_circuits_4_en.png)
*Projectors and cooling.*

![Flow diagram](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_flows_en.png)
*Flows of energy, matter, capsules, heat and data.*

![Parts list](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/block_parts_en.png)
*Parts list.*

## Gallery

![Growth](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/gallery_grow.png)
*Growth. The petals are open around the core, with the lid lens on top.*

![Growth, seen from above](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/gallery_grow_top.png)
*Growth, seen from above.*

![Pause](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/gallery_pause.png)
*Pause. The core is raised and the pupil is narrowed.*

![Destructor](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/gallery_destructor.png)
*Destructor. The core is boiling, the petals are pulled back to the bowl wall.*

![Cutaway, growth](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/gallery_cut_grow.png)
*Cutaway, growth. Rails, carriages and telescopic arms are visible behind the petals.*

![Cutaway, destructor](https://raw.githubusercontent.com/wiki/DLAnton/MatterRebirth/images/emitter/gallery_cut_destructor.png)
*Cutaway, destructor.*

## How it was checked

* Light: 100,000 rays per state, 95 % reflectance, light returned to the core counted with a 10 % loss.
* Mechanism: every transition between states and any mutual rotation of the tiers, all pairs of parts in 3D. No
  intersections, the smallest gap is 0.016.
* The rails, lugs and petal shapes in every state come from optimisation: clearances first, light second.

How the emitter arrived at this design: [[Emitter development history|Emitter-Development-History]].
