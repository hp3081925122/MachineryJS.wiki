**Language:** **English** | [简体中文](Multiblock-Blueprints-zh)

# Multiblock Blueprints & Structure Rules

All multiblock blueprints are defined in `kubejs/server_scripts/` via `MachineryEvents.multiblock(event => ...)` and support full hot-reloading with `/reload` (including automatic client sync to holograms, UIs, JEI, and EMI).

---

## 1. Pattern Orientation & Coordinates

- Layers are ordered **bottom-to-top** (`index 0` = lowest Y layer).
- Each layer is a top-down grid of equal-length strings:
  - **First row** = back of the machine.
  - **Last row** = front of the machine (controller side).
  - **`@`** = the controller block (customize with `.controllerSymbol('M')`).
- Horizontal facing rotation (`NORTH` / `SOUTH` / `EAST` / `WEST`) is automatic and determinant `+1` (no mirroring).
- Unmapped `' '` (space) and `'_'` characters default to **any block**; explicitly call `.where(' ', 'air')` when an interior must be empty air.

You can use either `.pattern([[...], [...]])` or chained `.aisle(...)`:

```js
MachineryEvents.multiblock(event => {
  event.create('kubejs:electric_blast_furnace')
    .controller('kubejs:electric_blast_furnace') // Defaults to machine ID if omitted
    .displayName('Electric Blast Furnace')
    .pattern([
      ['CCC', 'CCC', 'C@C'], // Layer 0 (bottom)
      ['KKK', 'K K', 'KKK'], // Layer 1 (middle)
      ['CCC', 'CCC', 'CCC']  // Layer 2 (top)
    ])
    // ...
})
```

---

## 2. Symbol Matching (`.where`)

### String Shorthand

```js
.where('B', 'minecraft:stone_bricks')
.where('T', '#c:storage_blocks/iron') // '#forge:storage_blocks/iron' on 1.20.1
.where('F', 'minecraft:furnace[lit=true]')
.where(' ', 'air')
.where('*', 'any')
```

### Callback Builder

```js
.where('C', p => p
  .block('kubejs:steel_casing')
  .block('minecraft:iron_block')           // Multiple candidate blocks allowed
  .tag('#minecraft:stone_bricks')          // Or block tags
  .property('axis', 'y')                   // Optional required blockstate property
  .allowPorts(['item_input', 'item_output', 'fluid_input', 'energy_input'])
  .allowPortTiers(['steel', 'titanium'])   // Restrict which port tiers fit this symbol
  .predicate(state => state.lightEmission > 0, 'Glowing Block') // Custom predicate
  .description('Steel Casing or Port')     // Custom error diagnosis label
)
```

---

## 3. Port Constraints & Sharing

```js
.portLimit('item_input', 1, 4)    // min 1, max 4
.portLimit('item_output', 1, 4)
.portLimit('energy_input', 1, 2)
.portTier('energy_input', ['steel', 'hv']) // Global tier rule for a role
.allowSharedPorts(false)          // Default false: prevents two controllers from claiming the same port
```

---

## 4. Repeatable Layers (`.repeatableLayer`)

Build vertically expandable structures (Blast Furnaces, Distillation Towers, Reactors):

```js
.repeatableLayer(1, 1, 4) // Layer index 1 can repeat 1..4 times (max 32; cannot be controller layer)
```

- The matcher greedily matches from `maxRepeat` down to `minRepeat`.
- The spatial index automatically registers the full max-height world bounds, so adding or breaking blocks in upper layers immediately triggers re-validation.
- Access the actual matched repeat count inside any hook or dynamic text via `ctx.repeatCount`.
- JEI & EMI structure previews automatically show the repeatable range (`Layers: 1~4`).

---

## 5. Energy Loss Policy & Working Sound

```js
.onEnergyLoss('pause') // Default: pauses progress when power runs out without losing inputs
.onEnergyLoss('decay') // Loses 2 progress ticks per unpowered tick (clamped at 0), no item loss
.onEnergyLoss('reset') // Resets progress to 0 on power loss, no item loss

.workingSound('minecraft:block.blastfurnace.fire_crackle')           // Default vol 0.6, pitch 1.0, every 20 ticks
.workingSound('minecraft:block.blastfurnace.fire_crackle', 0.6, 1.0, 20)
```

---

## 6. Performance & Cross-Chunk `SUSPENDED` Protection

- **Zero per-tick 3D matrix scanning**: Every controller registers its world bounding box into a dimension/chunk spatial index (`MultiblockSpatialIndex`). Validation only runs when a block inside the bounding box changes (plus a configurable slow fallback interval via `.fallbackCheckInterval(100)`).
- **Cross-chunk safety**: Before validating, MachineryJS verifies all covered chunks are loaded and ticking without ever force-loading chunks. If a neighboring chunk unloads, a formed controller enters `SUSPENDED`:
  - Recipe progress and active recipe are frozen intact.
  - `onBreak` is **not** fired and proxy blocks / ports are **not** torn down.
  - Once the chunk reloads, the controller seamlessly returns to `FORMED` and resumes the recipe.
