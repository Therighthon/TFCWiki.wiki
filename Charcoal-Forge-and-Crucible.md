# Overview

Heating items to high temperatures, like required for most metalworking, requires temperatures generally above what logs burned in a firepit can provide.
For this purpose TFC provides the [charcoal forge](https://terrafirmacraft.github.io/Field-Guide/en_us/mechanics/charcoal_forge.html) as an early-game solution, with the [crucible](https://terrafirmacraft.github.io/Field-Guide/en_us/mechanics/crucible.html) as a mid-game upgrade.


# Charcoal Forge

## Setup

![]( https://raw.githubusercontent.com/Therighthon/TFCWiki/refs/heads/main/forge_and_crucible/forge_setup.png)

A charcoal forge can be created by creating a 1-block hole surrounded to the sides and the bottom with anything in the `#tfc:forge_insulation` block tag.
Above the hole must be either air or any element of the `#tfc:forge_invisible_whitelist` block tag, and there must be at least one block with sky access within 2 blocks in a horizontal straight line from the hole.

This hole must then be filled with at least 7 layers of charcoal, which when lit will create a charcoal forge.
While having sky access and a whitelisted block above the charcoal can be undone after creating the forge, this will make it impossible to light the forge until this state is restored.

## Inventory

![]( https://raw.githubusercontent.com/Therighthon/TFCWiki/refs/heads/main/forge_and_crucible/forge_inventory.png)

The charcoal forge has an inventory consisting of 14 slots, of which the bottom 5 are for fuel and require the `#tfc:forge_fuel` item tag, the top 5 are general-purpose heating slots, and the 4 to the right are for heatable fluid containers, like vessels and molds, to catch melting metal.
Furthermore, there is also an indicator for the current temperature of the forge to the left.

Fuel items will automatically cascade downwards towards the lowest slot if possible, with a preference towards the right side of the inventory, but other items do not cascade.

If any fuel item is dropped on the forge, it automatically gets pulled into an open fuel slot if one exists.
This allows players to automate fueling by using droppers and similar means.

## Function

If there is fuel in the charcoal forge, lighting it will cause one piece of fuel to get used up and start heating the forge.
If bellows are used, it will cause the forge to heat at double speed for 200 ticks.
By repeatedly using the bellows, this effect stacks up to 600 ticks.

The speed at which the remaining burn duration of a fuel is used up can be halved by either using bellows or by having rain pouring directly onto the forge, but these effects do not stack.

Any items within the 5 heating slots will have their temperature increased until it matches that of the forge.
This heating process will cause items to heat up at `3°C / heatCapacity` per tick, giving them a net `2.2°C / heatCapacity` per tick when factoring in the cooling that is always actively happening.


# Crucible

## Setup

![]( https://raw.githubusercontent.com/Therighthon/TFCWiki/refs/heads/main/forge_and_crucible/crucible_setup.png)

Placing a crucible on top of a charcoal forge will heat the crucible up to the temperature of that forge instantly, indiscriminate of any contents the crucible may have.
Since the hitbox of the crucible is less than a full block, it will still allow automatic fuel insertion into the charcoal forge below via dropped items.

## Inventory

![]( https://raw.githubusercontent.com/Therighthon/TFCWiki/refs/heads/main/forge_and_crucible/crucible_inventory.png)

The crucible has an inventory consisting of 10 slots, of which 9 are general-purpose heating slots, while the tenth sloth on the right can hold a heatable fluid container, like vessels and molds, to pour molten metal.
Notably, it doesn't have any slots for fuels, instead relying on external heat sources.
Furthermore, there is also an indicator for the current temperature of the forge to the left, just like with the charcoal forge.

Unlike the charcoal forge however, the crucible has a built-in fluid container for molten metal, with a default capacity of 4000mb.
Besides being able to hold liquid, this also makes it possible to create alloys in the crucible.

## Function

Any items within the 9 heating slots will have their temperature increased until it matches that of the forge.
This heating process will cause items to heat up at `(2 + 0.0025 * crucibleTemp)°C / heatCapacity` per tick, giving them a net `(1.2 + 0.0025 * crucibleTemp)°C / heatCapacity` per tick when factoring in the cooling that is always actively happening.
Note that this means a crucible will heat items slower than a charcoal forge as long as it is below 400°C, but faster once it surpasses that temperature.
